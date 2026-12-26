# Study Scheduler

A location-aware scheduling domain that ingests fixed class and work calendars and slots flexible tasks into realistic, travel-adjusted availability windows.

## Language

**Commitment**:
An immovable, fixed calendar entry—such as a class lecture or work shift—that the scheduler must never move or delete.
_Avoid_: Fixed event, busy block, event

**Task**:
A unit of flexible work with a deadline and estimated effort that must be scheduled into available time.
_Avoid_: To-do, assignment, job

**Work Session**:
A scheduled time block allocated to all or part of a **Task**. A **Task** may be fulfilled by one or more **Work Sessions** unless marked unsplittable.
_Avoid_: Study block, slot, chunk, task event

**Home Base**:
The user's default physical location used as the origin or destination anchor when no adjacent **Commitment** or located **Work Session** establishes where the user is.
_Avoid_: Default address, fallback location

**Current Location**:
A real-time physical coordinate override representing where the user is right now, used for same-day scheduling and delay recovery.
_Avoid_: Live GPS, user position

**Active Hours**:
The daily time windows during which **Work Sessions** may be scheduled, excluding sleep and personal downtime.
_Avoid_: Working hours, awake time

**Transition Buffer**:
Extra time padding added on top of raw travel duration to account for parking, walking to a room, or settling in around a **Commitment** or **Work Session**.
_Avoid_: Padding, slack, travel margin

**Minimum Usable Gap**:
The shortest net free interval—after subtracting travel time and **Transition Buffers**—that is worth allocating to a **Work Session**.
_Avoid_: Min slot, fragment threshold

**Location Alias**:
A user-defined mapping from a short label or building code (such as `"SCI"`) to exact geographic coordinates, checked before external geocoding.
_Avoid_: Shortcut, saved place

**Travel Leg**:
A directed journey between an origin and destination at a specific departure time and transport mode, producing an estimated travel duration.
_Avoid_: Trip, route, commute

**Pinned Session**:
A **Work Session** locked to its current time slot—either explicitly by the user or automatically after a manual calendar edit—so reshuffling will not move it.
_Avoid_: Locked block, fixed task

**Schedule Diff**:
A previewable set of added, moved, and removed **Work Sessions** produced by a scheduling run before changes are committed to an external calendar.
_Avoid_: Patch, calendar delta, changeset

**Conflict Report**:
A structured diagnostic returned when the scheduler cannot satisfy all **Tasks** before their deadlines, detailing shortfall minutes and the **Commitments** or travel constraints causing the bottleneck.
_Avoid_: Error report, failure log

**Scheduling Horizon**:
The forward time window—defaulting to 14 rolling days and extending to the furthest active **Task** deadline—over which **Commitments** are ingested and **Work Sessions** are planned.
_Avoid_: Lookahead, planning window
