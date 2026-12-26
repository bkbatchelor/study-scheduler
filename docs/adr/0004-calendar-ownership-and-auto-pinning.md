# Calendar ownership tagging and auto-pinning of manual edits

Managed Work Sessions written to Google Calendar are tagged via `extendedProperties.private` (`schedulerManaged`, `taskId`, `sessionId`, `syncedHash`) and default to a dedicated secondary calendar. If a user manually moves or resizes a managed Work Session in Google Calendar, the sync engine detects the hash mismatch and converts it into a Pinned Session rather than overwriting it.

## Considered Options

- **Engine as sole authority (overwrite manual edits)**: Simpler sync logic, but hostile to users who drag a study block in Google Calendar expecting it to stick.
- **Secondary calendar without per-event metadata**: Cannot reliably track which event corresponds to which Work Session across edits or support primary-calendar writes.

## Consequences

- Users retain final control in their native calendar app without breaking engine state.
- The sync layer must compute a deterministic hash of `(start, end, location)` to distinguish user edits from engine-authored writes.
