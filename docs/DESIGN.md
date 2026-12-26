# Study Scheduler — TypeScript Architecture & Design Specification

> **Vocabulary**: All domain terms in **bold** follow [GLOSSARY.md](../GLOSSARY.md).  
> **Key Decisions**: [ADR-0001](./adr/0001-deterministic-core-scheduling-engine.md) · [ADR-0002](./adr/0002-two-tier-travel-estimation.md) · [ADR-0003](./adr/0003-heuristic-edf-local-search-solver.md) · [ADR-0004](./adr/0004-calendar-ownership-and-auto-pinning.md)

---

## 1. System Architecture

The system is a **deterministic TypeScript scheduling engine** behind clean adapter and repository interfaces. An optional, thin LLM layer can wrap the engine's typed API for natural-language task intake and conversational previews without ever performing interval math or constraint solving itself ([ADR-0001](./adr/0001-deterministic-core-scheduling-engine.md)).

```mermaid
flowchart LR
    Trigger["Triggers\n(Task CRUD / Webhook / Current Location)"] --> Orchestrator["Scheduling Orchestrator"]
    LLM["Optional LLM Wrapper\n(Tool Calls Only)"] -.-> Orchestrator

    Orchestrator --> CalAdapter["CalendarAdapter\n(Google Calendar / ICS)"]
    Orchestrator --> LocResolver["Location Resolver\n(Virtual -> Alias -> Geocode)"]
    Orchestrator --> AvailEngine["Availability Engine\n(Active Hours + Buffers)"]
    Orchestrator --> Solver["Heuristic Solver\n(EDF + Local Search)"]
    Orchestrator --> DiffEngine["Schedule Diff & Commit"]

    AvailEngine --> TravelEngine["Two-Tier Travel Engine\n(Haversine -> Cache -> Routes API)"]
    Solver --> TravelEngine
    LocResolver --> Repo["SQLite Repositories\n(Tasks, Caches, Sync State)"]
    TravelEngine --> Repo
    Orchestrator --> Repo
    DiffEngine --> CalAdapter
```

### Module Boundaries
- **Ingestion & Sync (`CalendarAdapter`)**: Pulls external events over the **Scheduling Horizon**, separates immovable **Commitments** from managed **Work Sessions**, detects manual user edits (auto-pinning them), and applies committed **Schedule Diffs**.
- **Location Resolver**: Normalizes free-text calendar locations into structured coordinates or `remote` anchors using virtual-event detection, user **Location Aliases**, and cached geocoding.
- **Two-Tier Travel Engine (`TravelProvider`)**: Estimates **Travel Legs** using Haversine lower-bound pruning followed by batched, spatially and time-bucketed cached **Google Routes API** calls.
- **Availability Engine**: Projects **Active Hours** in the user's IANA timezone, subtracts **Commitments**, **Pinned Sessions**, baseline **Travel Legs**, and **Transition Buffers**, and emits usable gaps ≥ **Minimum Usable Gap**.
- **Heuristic Solver**: Validates `blockedBy` DAGs, orders **Tasks** via priority-weighted EDF, slots splittable **Work Sessions** using detour-aware placement, runs a bounded local-search pass, and emits partial schedules + **Conflict Reports** when infeasible.
- **Diff & Commit Engine**: Produces a previewable **Schedule Diff** (dry-run by default) and applies minimal idempotent writes to the calendar adapter.

---

## 2. Core TypeScript Data Structures

All internal timestamps are UTC epoch milliseconds (`EpochMs`) to eliminate local-time bugs and DST drift. Daily boundaries (**Active Hours**, daily effort caps) are projected from the user's IANA timezone (`TimeZoneId`, e.g., `"America/New_York"`) using `luxon` or `Temporal`.

```ts
// --- Branded Primitives ---
export type EpochMs = number & { readonly __brand: 'EpochMs' };
export type Minutes = number & { readonly __brand: 'Minutes' };
export type TimeZoneId = string & { readonly __brand: 'TimeZoneId' };
export type TaskId = string & { readonly __brand: 'TaskId' };
export type SessionId = string & { readonly __brand: 'SessionId' };
export type CommitmentId = string & { readonly __brand: 'CommitmentId' };
export type ExternalEventId = string & { readonly __brand: 'ExternalEventId' };

export interface TimeInterval {
  readonly start: EpochMs;
  readonly end: EpochMs; // invariant: end > start
}

// --- Locations & Travel ---
export interface Coordinates {
  readonly lat: number;
  readonly lng: number;
}

export type TransportMode = 'DRIVE' | 'TRANSIT' | 'WALK' | 'BICYCLE';

export type ResolvedLocation =
  | { readonly kind: 'physical'; readonly coords: Coordinates; readonly label: string; readonly source: 'alias' | 'geocode' | 'explicit' }
  | { readonly kind: 'remote'; readonly label?: string }
  | { readonly kind: 'fallback_home'; readonly coords: Coordinates; readonly rawInput: string; readonly warning: string };

export type TaskLocation =
  | { readonly kind: 'fixed'; readonly coords: Coordinates; readonly label: string }
  | { readonly kind: 'anywhere' };

export interface LocationAlias {
  readonly id: string;
  readonly pattern: string; // e.g. "SCI", "Engineering Hall"
  readonly coords: Coordinates;
  readonly label: string;
}

export interface TravelLeg {
  readonly origin: Coordinates;
  readonly destination: Coordinates;
  readonly departureTime: EpochMs;
  readonly mode: TransportMode;
  readonly durationMinutes: Minutes;
  readonly distanceMeters: number;
  readonly source: 'cache' | 'routes_api' | 'haversine_fallback';
  readonly trafficModel: 'live' | 'historical' | 'none';
}

// --- Calendar Commitments ---
export interface Commitment {
  readonly id: CommitmentId;
  readonly externalId: ExternalEventId;
  readonly calendarId: string;
  readonly title: string;
  readonly interval: TimeInterval;
  readonly location: ResolvedLocation;
  readonly isAllDay: boolean;
  readonly transparency: 'opaque' | 'transparent';
}

// --- Tasks & Work Sessions ---
export type TaskPriority = 1 | 2 | 3 | 4; // 4 = urgent, 1 = low

export interface SplittingPolicy {
  readonly splittable: boolean;
  readonly minSessionMinutes: Minutes; // e.g. 30
  readonly maxSessionMinutes: Minutes; // e.g. 120
}

export interface Task {
  readonly id: TaskId;
  readonly title: string;
  readonly deadline: EpochMs;
  readonly earliestStart?: EpochMs;
  readonly estimatedMinutes: Minutes;
  readonly remainingMinutes: Minutes; // tracks partial completion
  readonly priority: TaskPriority;
  readonly location: TaskLocation;
  readonly splitting: SplittingPolicy;
  readonly blockedBy: readonly TaskId[]; // DAG prerequisites
  readonly status: 'pending' | 'in_progress' | 'completed' | 'archived';
}

export interface WorkSession {
  readonly id: SessionId;
  readonly taskId: TaskId;
  readonly externalEventId?: ExternalEventId;
  readonly interval: TimeInterval;
  readonly effectiveLocation: Coordinates; // resolved anchor (task fixed loc or inherited)
  readonly pinned: boolean;
  readonly pinReason?: 'user_explicit' | 'manual_calendar_edit' | 'in_progress';
  readonly syncedHash?: string; // hash of (start, end, effectiveLocation)
  readonly inboundTravel?: TravelLeg;
  readonly outboundTravel?: TravelLeg;
}

// --- User Preferences & Availability ---
export interface DailyWindow {
  readonly dayOfWeek: 0 | 1 | 2 | 3 | 4 | 5 | 6; // 0 = Sun
  readonly startLocalTime: string; // "08:00"
  readonly endLocalTime: string;   // "22:00"
}

export interface UserPreferences {
  readonly timeZone: TimeZoneId;
  readonly homeBase: { readonly coords: Coordinates; readonly label: string };
  readonly activeHours: readonly DailyWindow[];
  readonly transitionBufferMinutes: Minutes; // e.g. 10
  readonly minimumUsableGapMinutes: Minutes; // e.g. 25
  readonly defaultTransportMode: TransportMode;
  readonly autoWalkThresholdMeters?: number; // e.g. 1000
  readonly defaultHorizonDays: number;       // default: 14
  readonly maxDailyStudyMinutes?: Minutes;
  readonly publishTravelBlocks: boolean;     // default: false
  readonly managedCalendarId: string;        // dedicated secondary calendar
}

export interface CurrentLocationOverride {
  readonly coords: Coordinates;
  readonly capturedAt: EpochMs;
  readonly validUntil: EpochMs; // expires automatically so stale GPS never corrupts future days
}

// --- Solver Outputs ---
export interface ScheduleDiff {
  readonly runId: string;
  readonly generatedAt: EpochMs;
  readonly horizon: TimeInterval;
  readonly added: readonly WorkSession[];
  readonly moved: readonly { readonly before: WorkSession; readonly after: WorkSession }[];
  readonly removed: readonly WorkSession[];
  readonly unchangedCount: number;
  readonly travelBlocksToPublish?: readonly {
    readonly title: string;
    readonly interval: TimeInterval;
    readonly leg: TravelLeg;
  }[];
  readonly warnings: readonly string[];
  readonly conflictReport?: ConflictReport;
}

export interface TaskShortfall {
  readonly taskId: TaskId;
  readonly deadline: EpochMs;
  readonly requiredMinutes: Minutes;
  readonly scheduledMinutes: Minutes;
  readonly shortfallMinutes: Minutes;
  readonly blockingCommitments: readonly CommitmentId[];
  readonly travelOverheadMinutes: Minutes;
  readonly suggestions: readonly string[];
}

export interface ConflictReport {
  readonly feasible: boolean;
  readonly totalShortfallMinutes: Minutes;
  readonly shortfalls: readonly TaskShortfall[];
}
```

---

## 3. API Integrations

### 3.1 Calendar Adapter & Two-Way Google Calendar Sync

```ts
export interface CalendarSyncResult {
  readonly commitments: readonly Commitment[];
  readonly managedSessions: readonly {
    readonly externalEventId: ExternalEventId;
    readonly taskId: TaskId;
    readonly sessionId: SessionId;
    readonly interval: TimeInterval;
    readonly syncedHash: string;
    readonly rawLocation?: string;
  }[];
  readonly nextSyncToken: string;
}

export interface CalendarAdapter {
  pullEvents(horizon: TimeInterval, syncToken?: string): Promise<CalendarSyncResult>;
  applyDiff(diff: ScheduleDiff): Promise<{
    readonly createdEventIds: ReadonlyMap<SessionId, ExternalEventId>;
  }>;
}
```

**Google Calendar Implementation Rules ([ADR-0004](./adr/0004-calendar-ownership-and-auto-pinning.md)):**
1. **Incremental Sync**: Use `events.list` with `singleEvents: true` (expands recurring classes/shifts) and `syncToken` for delta pulls. On HTTP `410 Gone`, perform a full resync over the **Scheduling Horizon**.
2. **Filtering Rules**:
   - Ignore all events where `transparency === "transparent"` ("Free").
   - Treat all-day events (`start.date` present instead of `start.dateTime`) as non-blocking unless explicitly marked `transparency === "opaque"` ("Busy").
3. **Ownership Tagging**: Every managed **Work Session** (and optional travel block) is written to `preferences.managedCalendarId` with:
   ```json
   "extendedProperties": {
     "private": {
       "schedulerManaged": "true",
       "kind": "work_session",
       "taskId": "task_123",
       "sessionId": "sess_456",
       "syncedHash": "sha256(start|end|lat|lng)"
     }
   }
   ```
4. **Auto-Pinning on Manual Edits**: On pull, recompute `currentHash = sha256(start|end|lat|lng)` for each managed event. If `currentHash !== syncedHash`, update the local **Work Session** to the user's new time and mark `pinned: true, pinReason: 'manual_calendar_edit'`. If the user deleted a managed event in Google Calendar, remove the session locally and leave the remaining minutes unscheduled (or mark cancelled per trigger).
5. **Optional Travel Blocks**: When `publishTravelBlocks` is `true`, emit `"Travel to <Destination>"` events tagged with `kind: "travel_block"` and replace them atomically with each committed **Schedule Diff**.

---

### 3.2 Location Resolver Pipeline

Every incoming **Commitment**'s raw `location` string passes through a 4-stage pipeline:
1. **Virtual / Empty Detection**: If blank or matches virtual patterns (`zoom.us`, `meet.google.com`, `teams.microsoft.com`, `"online"`, `"remote"`, `"virtual"`), return `{ kind: 'remote' }`.
2. **User Location Aliases**: Case-insensitive exact/prefix match against SQLite `location_aliases` (e.g., `"SCI 204"` → matches alias `"SCI"` → Science Hall coordinates).
3. **Cached Geocoding**: Normalize string (`trim().toLowerCase()`), check `geocode_cache` in SQLite. On miss, call **Google Geocoding API** (`geocode/json`) and persist the result (TTL: 90 days).
4. **Graceful Fallback**: If geocoding fails or returns zero results, return `{ kind: 'fallback_home', coords: homeBase.coords, warning }` so scheduling never crashes on a typo like `"TBD"`.

---

### 3.3 Mapping & Routing Integration (`TravelProvider` + Google Routes API)

```ts
export interface TravelQuery {
  readonly origin: Coordinates;
  readonly destination: Coordinates;
  readonly departureTime: EpochMs;
  readonly mode: TransportMode;
}

export interface TravelProvider {
  estimateLeg(query: TravelQuery): Promise<TravelLeg>;
  estimateBatch(queries: readonly TravelQuery[]): Promise<readonly TravelLeg[]>;
}
```

**Two-Tier Lookup & Caching Strategy ([ADR-0002](./adr/0002-two-tier-travel-estimation.md)):**
- **Auto-Walk Mode Selection**: Before querying, compute Haversine distance `d`. If `autoWalkThresholdMeters` is configured and `d <= autoWalkThresholdMeters`, override `mode` to `'WALK'`.
- **Tier 1 — Fast Pruning (Zero API Cost)**:
  1. If `origin` and `destination` are within 50m, return `0 min` immediately.
  2. Check SQLite `travel_cache` using quantized key:
     - `originCell` / `destCell`: coordinates rounded to 4 decimal places (~11m precision) or H3 resolution 9.
     - `timeBucket`: `(dayOfWeek, floor(localMinutes / 15))` for traffic-sensitive modes (`DRIVE`, `TRANSIT`), or `'static'` for `WALK`/`BICYCLE`.
  3. On cache miss during candidate-slot pruning, compute a **conservative Haversine lower bound** (`distance / maxOptimisticSpeed(mode)`). If even this optimistic bound cannot fit the slot, prune the candidate without calling the API.
- **Tier 2 — Batched Google Routes API v2 Verification**:
  - Call `POST https://routes.googleapis.com/distanceMatrix/v2:computeRouteMatrix` (up to 625 elements per batch for `DRIVE`/`WALK`/`BICYCLE`; fallback to `directions/v2:computeRoutes` for `TRANSIT` legs when needed).
  - Request minimal field mask (`X-Goog-FieldMask: originIndex,destinationIndex,duration,distanceMeters,condition`) to stay on the lowest pricing tier.
  - **Traffic Horizon Handling**:
    - `departureTime` within live-traffic horizon (now → +7 days) for `DRIVE`: use `routingPreference: "TRAFFIC_AWARE_OPTIMAL"`.
    - Beyond +7 days: omit live departure time or project to the equivalent weekday/time-of-day within the next 7 days for historical traffic estimation, tagging `trafficModel: 'historical'`.
  - **Resilience**: Exponential backoff on `429`/`5xx`, per-run API budget cap, and automatic degradation to `Haversine * modeCongestionFactor` (`source: 'haversine_fallback'`) with a warning in `ScheduleDiff.warnings` if the API is unreachable.

---

## 4. Dynamic Scheduling Engine Logic

### Step 1: Horizon & Fixed Timeline Construction
1. Compute `horizonEnd = max(now + defaultHorizonDays, maxActiveTaskDeadline)`.
2. Merge all opaque **Commitments**, all **Pinned Sessions**, and any currently in-progress **Work Sessions** into a sorted `fixedTimeline`.
3. Resolve overlapping **Commitments** (if any exist in the user's calendar) by merging their busy intervals and using the latest-ending event's physical location as the exit anchor.
4. Determine the starting anchor at `now`:
   - If a valid `CurrentLocationOverride` exists (`capturedAt <= now <= validUntil`), inject a zero-duration synthetic anchor at `(now, currentLocation.coords)`.
   - Otherwise, inherit the location of the active/most recent physical **Commitment** today, or fall back to **Home Base**.

### Step 2: Availability Windows & Baseline Anchor Chaining
1. Generate daily **Active Hours** intervals across `[now, horizonEnd]` in `preferences.timeZone` (handling DST spring-forward/fall-back cleanly via IANA timezone rules).
2. Subtract `fixedTimeline` intervals to produce raw free gaps `G = [gapStart, gapEnd]`.
3. For each raw gap `G`, identify its bounding physical anchors:
   - `prevAnchor`: last physical **Commitment** / **Pinned Session** ending at or before `gapStart` (on the same day), else `CurrentLocation` (if `gapStart === now`), else **Home Base**.
   - `nextAnchor`: next physical **Commitment** / **Pinned Session** starting at or after `gapEnd` (on the same day), else **Home Base** (if the day ends).
   - Note: `remote` **Commitments** do not change the physical anchor—they inherit `prevAnchor`.
4. Compute baseline travel `T_base = travel(prevAnchor, nextAnchor, departAt)` so the solver knows the baseline commute already required between fixed events.

### Step 3: Task Graph Validation & Ordering
1. Filter tasks with `status !== 'completed' && remainingMinutes > 0`.
2. Run Kahn's algorithm on `blockedBy` edges:
   - If a cycle is detected, fail fast with a structured validation error naming the cycle.
   - Propagate effective earliest start: `effEarliestStart(T) = max(T.earliestStart ?? now, max(effEarliestStart(dep) + remainingMinutes(dep)))`.
3. Sort eligible tasks by **priority-weighted EDF**:
   - Primary key: topological readiness (all `blockedBy` tasks scheduled first).
   - Secondary key: `urgencyScore = deadline - (priorityWeight[priority] * slackBonus)` (urgent/near-deadline tasks placed first; tie-break by `location.kind === 'fixed'` before `'anywhere'` because fixed-location tasks are harder to place).

### Step 4: Detour-Aware Slot Placement Math
To place a **Work Session** of duration `D` for Task `T` inside a gap `[gapStart, gapEnd]` bounded by `(prevAnchor, nextAnchor)` with buffer `B = transitionBufferMinutes`:

- **Case A — `T.location.kind === 'anywhere'`**:
  - Inherits `prevAnchor` (zero detour).
  - Earliest start: `s = max(gapStart + B_prev, effEarliestStart(T))` (where `B_prev = B` if a prior event exists, else `0`).
  - Latest finish: `e_max = min(gapEnd - travel(prevAnchor, nextAnchor) - B_next, T.deadline)`.
  - Usable duration: `U = e_max - s`.
  - Added travel cost: `Δtravel = 0`.

- **Case B — `T.location.kind === 'fixed'` (at coordinates `L`)**:
  - Inbound leg: `t_in = travel(prevAnchor, L, departAt = gapStart)` (Tier 1 Haversine prune first, then Tier 2 Routes API).
  - Outbound leg: `t_out = travel(L, nextAnchor, departAt = s + D)`.
  - Earliest start: `s = max(gapStart + t_in + B_prev, effEarliestStart(T))`.
  - Latest finish: `e_max = min(gapEnd - t_out - B_next, T.deadline)`.
  - Usable duration: `U = e_max - s`.
  - Added travel cost (detour): `Δtravel = (t_in + t_out) - T_base`.

- **Acceptance & Splitting**:
  - Reject if `U < max(minimumUsableGapMinutes, T.splitting.minSessionMinutes)` (or `U < T.remainingMinutes` if `!T.splitting.splittable`).
  - Allocate `D = min(T.remainingMinutes, T.splitting.maxSessionMinutes, U)`.
  - When a gap is split by placing a session, update the remaining sub-gaps' bounding anchors (`L` becomes the new `prevAnchor` for the trailing sub-gap, and `nextAnchor` for the leading sub-gap) and subtract `D` from any `maxDailyStudyMinutes` cap for that local date.

### Step 5: Bounded Local-Search Improvement Pass ([ADR-0003](./adr/0003-heuristic-edf-local-search-solver.md))
After initial greedy EDF placement, run a bounded local-search pass (e.g., max 200 iterations or 150ms budget) using lexicographic objective scoring:
1. **Minimize total deadline shortfall minutes** (hard priority #1).
2. **Minimize total added travel minutes** (`Σ Δtravel`, favoring co-locating fixed tasks near same-campus Commitments).
3. **Minimize session fragmentation** (penalize total number of **Work Sessions** and small sessions).

Candidate neighborhood moves:
- **Relocate**: Move an unpinned **Work Session** to a gap with lower `Δtravel` or where it merges with another session of the same **Task**.
- **Swap**: Swap two unpinned **Work Sessions** if both remain before their deadlines and total `Δtravel` decreases.
- **Displace & Reinsert**: If a high-priority or near-deadline task has shortfall, temporarily unslot lower-priority/later-deadline unpinned sessions, place the urgent task, and re-slot displaced sessions into later gaps.

### Step 6: Partial Slotting & `ConflictReport`
If any **Task** still has `unscheduledMinutes > 0` after local search:
- Keep the best partial schedule found (never drop already-valid placements).
- Build a `ConflictReport` entry per short task:
  - Identify **Commitments** overlapping `[effEarliestStart, deadline]` that consumed the most **Active Hours**.
  - Sum `travelOverheadMinutes` lost to **Travel Legs** and **Transition Buffers** in that window.
  - Generate concrete suggestions (e.g., *"Extending Active Hours by 60 min/day on Tue–Thu covers the 90 min shortfall"* or *"Moving Task X deadline by 1 day resolves the conflict"*).

### Step 7: `ScheduleDiff` Generation & Commit
1. Match newly planned **Work Sessions** against existing unpinned sessions by `(taskId, interval)` to minimize unnecessary Google Calendar churn (prefer `unchanged` over `delete + create`).
2. Emit `ScheduleDiff` (`added`, `moved`, `removed`, `warnings`, `conflictReport`).
3. In **dry-run / preview mode**, return `ScheduleDiff` to the caller (CLI, UI, or optional LLM wrapper).
4. On **commit**, call `CalendarAdapter.applyDiff(diff)` and persist updated `WorkSession` records and `syncedHash` values in SQLite inside a transaction.

---

## 5. Persistence Schema (SQLite Default)

```sql
-- Core domain tables (accessed via repository interfaces)
tasks            (id PK, title, deadline_ms, earliest_start_ms, estimated_min, remaining_min,
                  priority, location_json, splitting_json, status, updated_at_ms)
task_deps        (task_id FK, blocked_by_task_id FK, PK(task_id, blocked_by_task_id))
work_sessions    (id PK, task_id FK, external_event_id, start_ms, end_ms,
                  lat, lng, pinned, pin_reason, synced_hash)
location_aliases (id PK, pattern UNIQUE, lat, lng, label)
geocode_cache    (normalized_query PK, lat, lng, formatted_label, cached_at_ms, expires_at_ms)
travel_cache     (origin_cell, dest_cell, mode, time_bucket, duration_min, distance_m,
                  traffic_model, cached_at_ms, expires_at_ms,
                  PK(origin_cell, dest_cell, mode, time_bucket))
sync_state       (calendar_id PK, sync_token, last_synced_at_ms)
user_preferences (id PK, config_json, updated_at_ms)
```

---

## 6. Key Edge Cases & Failure Modes

| Scenario | Engine Behavior |
| :--- | :--- |
| **DST Spring-Forward / Fall-Back** | All intervals are UTC `EpochMs`; **Active Hours** are projected per local calendar date via IANA timezone rules so 23-hour and 25-hour days never misalign slots. |
| **User drags a Work Session in Google Calendar** | `syncedHash` mismatch detected on pull → session becomes a **Pinned Session** (`manual_calendar_edit`) and triggers a reshuffle of remaining unpinned sessions if needed. |
| **Running 20 min late (same-day)** | Caller submits updated `CurrentLocationOverride` (and/or extends current block); engine recalculates remaining today's **Travel Legs** from `now` and emits a **Schedule Diff** shifting impacted sessions. |
| **Google Routes API outage / quota hit** | Circuit breaker degrades to `Haversine × modeCongestionFactor` (`haversine_fallback`) and attaches a warning to `ScheduleDiff.warnings`. |
| **Circular `blockedBy` dependencies** | Rejected before solving via topological sort cycle detection; returns the exact cycle of `TaskId`s. |
| **Unresolvable calendar location (`"Room TBD"`)** | **Location Resolver** falls back to **Home Base** (`fallback_home`) and surfaces a warning prompting the user to add a **Location Alias**. |
