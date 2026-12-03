# Time Tracking Test

## Overview

The Time Tracking Test module is an end-to-end JUnit 5 test suite for the time-tracking GraphQL API. It is implemented in the OpenFrame OSS Library's `openframe-test-service-core` artifact and runs as part of this repository's `openframe-test` service.

The suite validates the caller's timer lifecycle, timer-state guards, manual time-entry management, employee-scoped queries, aggregate statistics, and selected validation failures. It uses the shared `TimeTrackingApi` test client and the time-tracking DTOs supplied by the test service. The implementation is maintained in the [TimeTrackingTest source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TimeTrackingTest.java).

The test class is tagged `saas`, while each supported scenario is tagged `feature`. Negative cases additionally carry the `negative` tag.

## Purpose And Scope

Time Tracking Test provides behavioral coverage for the following contract areas:

- Starting, observing, pausing, resuming, and stopping a timer.
- Persisting timer state, timestamps, notes, source, user identity, worked duration, and break duration.
- Refusing invalid timer operations, including pausing without an active timer, starting a second timer, and editing a running timer.
- Creating a completed manual entry for a user.
- Updating notes and duration while preserving the original start time.
- Listing entries and calculating employee time statistics over a filter period.
- Rejecting manual entries without notes or ticket content.
- Deleting entries and confirming that deletion is idempotent.
- Cleaning up timers and entries so test data does not distort later statistics.

The non-positive-duration scenario documents an intended validation contract but is currently disabled because the server's GraphQL exception handling does not expose the underlying constraint violation correctly.

## Module Placement And Ownership

The module is the `time-tracking-test` child under the tickets-and-time-tracking feature tests in `openframe-test-service-core`:

```text
openframe-test-service-core
└── core-feature-tests
    └── tickets-and-timetracking-tests
        └── time-tracking-test
            └── TimeTrackingTest.java
```

Although the test executes in the tenant service, its implementation belongs to the upstream `com.openframe.oss:openframe-test-service-core` library. The tenant repository consumes that library at version `7.0.11` and supplies the deployed environment against which the test client operates.

## Architecture Overview

The class is an orchestration layer rather than a domain implementation. It creates inputs, invokes the API facade, and asserts the returned DTOs and GraphQL errors. Server-side timer persistence, validation, authorization, and statistics calculation remain outside this module.

```mermaid
flowchart LR
    TestRunner["JUnit 5 Test Runner"] --> TimeTrackingTest["Time Tracking Test"]
    TimeTrackingTest --> ApiFacade["TimeTrackingApi"]
    ApiFacade --> GraphQL["Time Tracking GraphQL API"]
    GraphQL --> TimeService["Server Time Tracking Logic"]
    TimeService --> TimeStore["Time Entry Persistence"]
    TimeTrackingTest --> DtoModels["Time Tracking DTOs"]
    TimeTrackingTest --> Assertions["AssertJ Assertions"]
    TimeTrackingTest --> Cleanup["AfterAll Cleanup"]
    Cleanup --> ApiFacade
```

### Primary Components

| Component | Responsibility in the module |
|---|---|
| `TimeTrackingTest` | Defines ordered lifecycle, guard, manual-entry, and validation scenarios. |
| `TimeTrackingApi` | Encapsulates GraphQL operations such as `startTimer`, `pauseTimer`, `employeeTimeStats`, and deletion. |
| `TimerInput` | Carries timer-start and timer-stop notes. |
| `CreateTimeEntryInput` | Carries the target user, start timestamp, notes, and duration for manual entries. |
| `UpdateTimeEntryInput` | Carries partial updates to an existing time entry. |
| `TimeEntry` | Represents timer and manual-entry state returned by the API. |
| `TimeEntryFilterInput` | Defines employee and time-window filters for list and statistics queries. |
| `DateRangeInput` | Defines the UTC day window used to find the completed timer. |
| `EmployeeTimeStats` | Represents count and total-duration aggregates for a filtered period. |
| `GraphqlError` | Captures expected failures for negative cases without making the test fail through an exception before assertions run. |
| `RelayIds` | Converts the raw user identifier returned by a timer into the global identifier required by manual-entry operations. |
| `RunId` | Makes notes unique for each test run, which helps isolate created records during cleanup. |

## Test Lifecycle And Isolation

JUnit orders the tests explicitly with `OrderAnnotation`. The order is significant because the first test discovers the authenticated user's raw identifier and its Relay-style global identifier. Later manual-entry tests use those values.

```mermaid
flowchart TD
    BeforeAll["BeforeAll: Cancel Leftover Timer"] --> Lifecycle["Order 1: Timer Lifecycle"]
    Lifecycle --> Guards["Order 2: Timer Guards"]
    Guards --> Manual["Order 3: Manual Entry"]
    Manual --> Content["Order 4: Content Validation"]
    Content --> Duration["Order 5: Duration Validation Disabled"]
    Lifecycle --> SharedIds["Store User Identifiers"]
    SharedIds --> Manual
    Duration --> AfterAll["AfterAll: Cancel And Delete Test Data"]
```

The class-level state supports this sequence:

- `RUN_ID` and `NOTES` make test-created notes identifiable.
- `createdEntryIds` records entries that require deletion.
- `userRawId` is taken from a timer response.
- `userGlobalId` is derived with `RelayIds.userId` for manual-entry input.
- `timerEntry` retains the completed lifecycle entry for the class, although the assertions primarily use the local `stopped` value.
- `requireUser()` skips dependent tests when the first lifecycle case did not provide a user identifier.

Cleanup is best effort. It first cancels any active timer, then attempts to delete every recorded entry. Runtime exceptions during cleanup are ignored deliberately so cleanup failures do not replace the assertion failure that caused a test to fail.

## Timer Lifecycle Flow

`testTimerLifecycle` is the principal happy-path scenario. It verifies both the state transitions and the time arithmetic exposed by the API.

```mermaid
stateDiagram-v2
    [*] --> RUNNING: startTimer
    RUNNING --> PAUSED: pauseTimer
    PAUSED --> RUNNING: resumeTimer
    RUNNING --> COMPLETED: stopTimer
    COMPLETED --> [*]
```

The scenario performs these checks:

1. `startTimer` returns an entry with an ID, `RUNNING` state, `TIMER` source, a start timestamp, no end timestamp, no pause timestamp, the requested notes, and a resolved user.
2. `currentTimer` returns the same entry while it is running.
3. After a real-time wait, `pauseTimer` changes the state to `PAUSED` and sets `pausedAt`. Calling pause again remains safe and returns `PAUSED`.
4. After another wait, `resumeTimer` returns the entry to `RUNNING`, clears `pausedAt`, and reports at least one second of break time. Calling resume again remains safe.
5. After a final wait, `stopTimer` changes the state to `COMPLETED`, sets `endedAt`, replaces the notes with the stop input, and reports worked and break durations.
6. The test checks that worked seconds plus break seconds are approximately the elapsed wall-clock seconds, allowing a one-second truncation boundary.
7. `currentTimer` is empty after stopping, and the completed entry is returned by both the current-day list and ID lookup.

The three two-second sleeps are intentional. The service measures time using its own clock, and the test needs enough real elapsed time for whole-second duration and break assertions to remain stable.

## Timer Guard Behavior

`testTimerGuards` exercises invalid transitions and verifies both refusal and cleanup behavior.

| Operation | Expected result |
|---|---|
| Cancel with no active timer | Returns `false`. |
| Pause with no active timer | Returns a GraphQL error mentioning no active timer. |
| Start while another timer is active | Returns a GraphQL error mentioning an active timer. |
| Update a running timer | Returns a GraphQL error indicating that the timer must be stopped or is still running. |
| Cancel an active timer | Returns `true`. |
| Fetch the cancelled entry | Returns no entry. |
| Query the current timer after cancellation | Returns no active timer. |

The active timer is cancelled in a `finally` block, ensuring that the guard test does not leak a running timer if one of its assertions fails.

## Manual Entry Flow

`testManualEntry` covers a completed, non-timer entry and its subsequent management.

```mermaid
sequenceDiagram
    participant Test as Time Tracking Test
    participant API as TimeTrackingApi
    participant Server as GraphQL Time Service
    Test->>API: createTimeEntry(user, start, notes, duration)
    API->>Server: Create manual entry
    Server-->>API: COMPLETED MANUAL entry
    API-->>Test: TimeEntry
    Test->>API: updateTimeEntry(notes, duration)
    API->>Server: Update existing entry
    Server-->>API: Updated entry
    API-->>Test: TimeEntry
    Test->>API: employeeTimeEntries(filter)
    API->>Server: Query employee entries
    Server-->>API: Matching entries
    Test->>API: employeeTimeStats(filter)
    API->>Server: Aggregate count and duration
    Server-->>API: EmployeeTimeStats
    Test->>API: deleteTimeEntry(id)
    API->>Server: Delete entry
    Server-->>API: true
```

The test creates an entry starting one hour in the past with a duration of 3,600 seconds. It verifies that:

- The source is `MANUAL` and the state is `COMPLETED`.
- The duration is persisted.
- `endedAt` equals `startedAt` plus the duration.
- The entry is assigned to the user selected from the lifecycle test.
- A partial update changes notes and duration but leaves `startedAt` unchanged.
- The filtered employee list contains the entry.
- The filtered statistics report at least one entry and at least 1,800 seconds after the update.
- The first deletion returns `true`, the second returns `false`, and ID lookup returns no entry.

The filter uses the employee's global ID and a start-time interval that surrounds the created entry. This tests both identity filtering and temporal filtering in one request.

## Validation Coverage

### Missing Content

`testManualEntryRequiresContent` submits a manual entry with a user, start time, and positive duration but no notes or ticket content. The API must return a GraphQL error whose message mentions notes. This establishes that a manual entry cannot be content-free.

### Non-Positive Duration

`testManualEntryRejectsZeroDuration` is marked `@Disabled("Wait for bug fix")`. Its intended contract is that a zero duration produces a GraphQL error mentioning a positive duration requirement. It remains disabled because the server's `GraphQLExceptionHandler` does not currently map `ConstraintViolationException`; the caller receives a generic unexpected-error response instead of the validation message.

Keeping the test disabled preserves the desired contract in executable form without weakening the assertion to match the implementation defect. It should be re-enabled after validation exceptions are mapped to GraphQL errors.

## Data And Time Semantics

The module relies on several API-level conventions:

- Timer entries use `TIMER` as their source; manual entries use `MANUAL`.
- Active timer states are `RUNNING` and `PAUSED`; stopped entries are `COMPLETED`.
- `startedAt`, `endedAt`, and `pausedAt` are represented as ISO-8601 strings in the DTO layer.
- The timer's worked duration excludes the pause interval.
- The timer's break duration survives the transition to `COMPLETED`.
- Manual-entry end time is derived from start time plus duration.
- Timer ownership is returned as a raw user ID, while manual-entry input expects a Relay-style global user ID.
- The current-day query uses a UTC date boundary: today through the next UTC day.
- Duration assertions allow for whole-second truncation and network round trips rather than requiring millisecond precision.

## Execution Characteristics

The class uses JUnit 5 and AssertJ. Its annotations provide the following execution metadata:

- `@Tag("saas")` identifies the suite as SaaS-facing.
- `@Tag("feature")` identifies supported feature coverage.
- `@Tag("negative")` identifies refusal and validation cases.
- `@TestMethodOrder(MethodOrderer.OrderAnnotation.class)` makes shared setup data deterministic.
- `@BeforeAll` removes a possible timer left by an earlier run.
- `@AfterAll` removes timers and entries created by this class.

Because the suite makes live API calls and deliberately waits for elapsed time, it is an integration or end-to-end test rather than a unit test. It requires a reachable test environment with an authenticated caller, a functioning time-tracking API, and persistence capable of returning consistent timer and statistics data.

## Failure Diagnosis

When the suite fails, the assertion usually identifies one of four categories:

1. **Lifecycle state failure**: inspect timer state transitions, timestamps, and current-timer resolution.
2. **Duration failure**: inspect server-clock behavior, pause accounting, truncation, and API latency.
3. **Identity or filtering failure**: inspect raw-to-global user ID conversion and employee/date filters.
4. **Validation or cleanup failure**: inspect GraphQL error mapping, deletion semantics, and leaked active timers.

A failure in the first ordered test can cause later manual-entry tests to be skipped because `requireUser()` cannot establish the user identity. That skip is intentional and prevents later tests from issuing requests with an unknown owner.

## Maintenance Guidance

When changing this module:

- Preserve the unique note prefix so cleanup and test-run diagnosis remain straightforward.
- Keep timer cleanup in both `@BeforeAll` and `@AfterAll`; a previous run may leave an active timer.
- Update the duration tolerances only when the API's time precision contract changes.
- Preserve the distinction between raw user IDs returned by timer operations and global user IDs accepted by manual-entry operations.
- Re-enable the zero-duration test only when the server returns a specific GraphQL validation error.
- Add new entries to `createdEntryIds` immediately after creation so later failures still allow cleanup.
- Keep negative assertions based on GraphQL errors rather than expecting client-side exceptions when the API is designed to return structured errors.
