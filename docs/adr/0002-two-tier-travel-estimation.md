# Two-tier travel estimation with spatial and time-bucketed caching

The travel engine uses a two-tier lookup during scheduling: first a fast Haversine distance check (plus cached durations) to prune impossible candidate slots, followed by batched, departure-time-aware Google Routes API calls cached by `(originCell, destCell, mode, timeBucket)` for final slotting. For slots beyond the live-traffic horizon, the engine falls back to typical historical traffic estimates.

## Considered Options

- **Direct Routing API calls per candidate**: Calling Google Routes API for every slot evaluated during reshuffling. Rejected because combinatorial reshuffling evaluates dozens of candidate placements per run, causing high API costs, latency spikes, and rate-limit failures.
- **Static Haversine-only estimation**: Fast and free, but inaccurate for real-world urban transit, one-way road networks, and rush-hour traffic.

## Consequences

- Candidate pruning must use a conservative (optimistic) speed bound so Haversine never falsely eliminates a valid slot.
- Cache keys quantize coordinates into spatial cells and departure times into buckets (e.g., 15-minute windows by day-of-week) to maximize hit rates across recurring class/work routes.
