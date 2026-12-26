# Deterministic core scheduling engine with optional LLM wrapper

Although the system is described as a "scheduling agent," all availability math, travel-time chaining, constraint validation, and task slotting will live in a deterministic TypeScript engine rather than inside an LLM prompt. An optional, thin LLM layer can sit on top for natural-language task intake and conversational previews by calling the engine's typed API.

## Considered Options

- **LLM-driven scheduling**: Letting an LLM directly read calendar events and choose time slots. Rejected because LLMs are unreliable at multi-step interval arithmetic, travel-time chaining, and deterministic constraint satisfaction, while adding latency and token cost on every reshuffle.
- **Purely deterministic engine with no LLM path**: Simpler, but keeping the engine's API clean and tool-friendly costs nothing and preserves the option to add conversational intake later.

## Consequences

- Scheduling outcomes are reproducible, unit-testable, and auditable.
- Conflict explanations and rescheduling diffs must be produced as structured data by the engine so either a UI/CLI or an LLM wrapper can present them cleanly.
