# Time Tracking Test

## Responsibility

The Time Tracking Test class is an ordered JUnit 5 integration suite for timer and manual time-entry behavior exposed by the GraphQL API. It verifies state transitions, validation errors, employee-scoped queries, statistics, and deletion while ensuring that timers and entries do not remain active after the run.

Source: [TimeTrackingTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TimeTrackingTest.java)

## Dependencies And Data Flow

```mermaid
flowchart LR
    Test["Time Tracking Test"] --> API["Time Tracking API"]
    API --> GraphQL["GraphQL Time Tracking Operations"]
    GraphQL --> Entries["Time Entries"]
    GraphQL --> Employee["Employee Identity and Stats"]
    Test --> DTO["Time Entry DTOs and Inputs"]
    DTO --> API
```

The test uses `TimeTrackingApi` for timer operations, manual-entry mutations, list queries, statistics, and error-capturing calls. `RelayIds` converts the raw user identifier returned on a time entry into the global identifier required by manual-entry inputs.

## Coverage Matrix

| Area | Verified behavior |
|---|---|
| Timer lifecycle | Start, pause, resume, stop, current timer, and elapsed-time accounting |
| Timer guards | No active timer, duplicate active timer, and editing while running |
| Manual entries | Create, update, list by employee and date range, and delete |
| Statistics | Count and total duration for an employee and period |
| Validation | Missing content rejection and a disabled non-positive-duration contract case |
| Cleanup | Cancel active timer and delete entries created by the class |

## Timer Lifecycle

Before all tests, the class cancels a leftover timer. The first ordered test then performs the complete lifecycle:

```mermaid
stateDiagram-v2
    [*] --> RUNNING: startTimer
    RUNNING --> PAUSED: pauseTimer
    PAUSED --> RUNNING: resumeTimer
    RUNNING --> COMPLETED: stopTimer
    RUNNING --> [*]: cancelTimer
    PAUSED --> [*]: cancelTimer
    COMPLETED --> [*]
```

The assertions establish these invariants:

- A started entry is `RUNNING`, has `startedAt`, and has no `endedAt` or `pausedAt`.
- A paused entry is `PAUSED` and records `pausedAt`.
- Pause and resume are idempotent when repeated.
- Resuming clears `pausedAt` and reports at least one second of break time.
- Stopping produces `COMPLETED`, sets `endedAt`, and preserves break time.
- Stop-time notes replace the original timer notes.
- After stopping, `currentTimer` is empty and the completed entry is available by date range and identifier.

The test waits between operations because duration is calculated from the server clock. It checks that worked duration plus break duration approximately equals wall-clock elapsed time, allowing a one-second tolerance for truncation and round trips.

## Timer Guards

The guard case verifies that invalid operations produce GraphQL errors rather than silent state changes:

- Cancelling without an active timer returns false.
- Pausing without an active timer returns an error mentioning that no active timer exists.
- Starting a second timer returns an error mentioning the active timer.
- Updating a running timer is rejected and instructs the caller to stop it first.
- Cancelling the guarded timer removes it so a lookup returns no entry.

The guarded timer is cancelled in a `finally` block, which keeps cleanup local even if one of the negative assertions fails.

## Manual Entries

The manual-entry case creates a completed entry one hour in the past with a one-hour duration. It verifies that:

- The source is `MANUAL`.
- The state is `COMPLETED`.
- The calculated end time equals start time plus duration.
- The entry belongs to the selected user.
- A partial update changes notes and duration while preserving `startedAt`.
- The recalculated end time follows the new duration.
- Employee-scoped listing returns the entry for the requested employee and period.
- Employee statistics include the entry and at least its updated duration.
- The first delete succeeds, the second delete returns false, and a subsequent lookup is empty.

## Validation And Known Disabled Contract

A manual entry without a ticket or notes is rejected, and the returned error should identify the notes/content rule.

The non-positive-duration test is intentionally disabled. Its intended contract is that a zero duration returns a GraphQL validation error mentioning a positive duration. The source comment records that the server currently converts the underlying constraint violation into a generic unexpected error because the exception handler does not map that validation type. The test remains as a specification marker rather than weakening the expected behavior.

## Identity And Date Handling

The timer response provides a raw user identifier. The test stores both forms:

- `userRawId` is used when comparing the time entry's persisted owner.
- `userGlobalId` is produced through `RelayIds.userId` for GraphQL input and employee filters.

Date-range queries use UTC dates and ISO-8601 instants. The range for the timer lifecycle spans the current UTC day, while the manual-entry range is bounded around the entry's start time.

## Cleanup Contract

`@AfterAll` first attempts to cancel any active timer. It then deletes every entry recorded in `createdEntryIds`, ignoring cleanup exceptions so that cleanup cannot hide the original assertion failure. This prevents active timers from blocking future runs and prevents generated entries from skewing employee statistics.
