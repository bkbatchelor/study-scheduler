# Priority-weighted EDF with local search over exact MILP/CP-SAT

The scheduler uses a pure TypeScript heuristic solver—priority-weighted Earliest Deadline First (EDF) followed by a bounded local-search improvement pass—optimizing deadlines first, then total added travel time, then session fragmentation. When no fully feasible schedule exists, it returns a partial schedule alongside a structured Conflict Report.

## Considered Options

- **Exact constraint solver (CP-SAT / MILP)**: Can find globally optimal schedules, but requires native/WASM solver bindings, is harder to debug, and typically fails all-or-nothing without custom slack variables to explain partial shortfalls.
- **Pure greedy EDF**: Simple, but ignores travel co-location and fragments tasks unnecessarily when minor swaps would save commute time.

## Consequences

- Runs in-process in TypeScript with zero native dependencies and predictable sub-second latency.
- Schedules are near-optimal rather than mathematically proven optimal, which is an acceptable trade-off for personal calendar scale (tens of tasks and commitments per week).
