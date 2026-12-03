# Script Schedule Tests

## Overview

The Script Schedule Tests module is an end-to-end GraphQL test suite for the script-schedule lifecycle in the OpenFrame test service. It verifies that a script schedule can be created, read, listed, edited, archived, restored, and rejected when supplied with invalid timing or trigger data.

The module is implemented by `ScriptScheduleTest`, a JUnit 5 test class in the `com.openframe.oss:openframe-test-service-core` artifact. The test runs against the tenant's GraphQL API through the shared test API clients and uses generated data so each run can identify and clean up its own records.

The source implementation is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptScheduleTest.java).

## Purpose And Scope

Script Schedule Tests covers the schedule-management portion of the script scheduling and execution test area. Its scope is deliberately limited to schedule lifecycle behavior:

- Creating a `DATE_TIME` schedule for a generated script.
- Verifying server defaults and calculated schedule fields.
- Fetching one schedule and listing schedules through connection-based pagination.
- Reading schedule filter facets.
- Updating a schedule with full-replacement semantics.
- Clearing recurrence by sending a null repeat value.
- Archiving, listing by status, restoring, and checking idempotency.
- Rejecting off-grid start times, invalid recurrence values, and incompatible trigger fields.
- Ensuring rejected creations do not leave persisted schedules behind.
- Removing the generated schedule and script after the test class completes.

Device assignment and dispatch behavior are outside this module's direct assertions. The class documentation identifies those behaviors as a separate coverage-plan area because this test creates schedules with no assigned devices.

## Position In The Test Architecture

The test class belongs to the `openframe-test-service-core` library and is executed by the OpenFrame test service. It uses the test framework's base class and API abstractions rather than issuing raw GraphQL requests in each test method.

```mermaid
flowchart LR
    Runner["JUnit 5 Runner"] --> Test["ScriptScheduleTest"]
    Test --> Base["BaseTest"]
    Test --> ScriptApi["ScriptApi"]
    Test --> ScheduleApi["ScriptScheduleApi"]
    Test --> Generators["Script And Schedule Generators"]
    ScriptApi --> GraphQL["GraphQL API"]
    ScheduleApi --> GraphQL
    GraphQL --> Tenant["OpenFrame Tenant"]
```

### Main Collaborators

| Collaborator | Responsibility in Script Schedule Tests |
| --- | --- |
| `ScriptScheduleTest` | Orders the lifecycle tests, performs assertions, and coordinates cleanup. |
| `BaseTest` | Supplies the shared test-service foundation inherited by the test class. |
| `ScriptApi` | Creates and deletes the prerequisite script used by the schedule. |
| `ScriptScheduleApi` | Encapsulates schedule creation, retrieval, listing, filtering, updating, archiving, restoring, deletion, and error-returning operations. |
| `ScriptGenerator` | Produces the script creation request. |
| `ScriptScheduleGenerator` | Produces valid and invalid schedule inputs and calculates the next valid timing slot. |
| `RunId` | Creates a unique run identifier used in names and list searches. |
| JUnit 5 | Provides lifecycle hooks, ordering, tags, display names, and test execution. |
| AssertJ | Provides fluent value, collection, and field assertions. |

## Test Class Configuration

`ScriptScheduleTest` is configured with the following JUnit metadata:

- `@Tag("saas")` marks the class as a SaaS-oriented test.
- `@TestMethodOrder(MethodOrderer.OrderAnnotation.class)` makes the lifecycle order explicit.
- `@DisplayName("Script schedules")` supplies the human-readable class name.
- Individual tests use `@Tag("feature")`; the invalid-input case also uses `@Tag("negative")`, and the read/list case uses `@Tag("read")`.
- `@AfterAll` performs best-effort deletion of the schedule and prerequisite script.

The ordered design is intentional. The create test establishes shared static state, later tests reuse that state, and `requireSchedule()` skips dependent tests when creation did not succeed.

## State And Data Isolation

The class keeps the following static state for the ordered lifecycle:

| State | Meaning |
| --- | --- |
| `RUN_ID` | Unique identifier generated once for the test class. |
| `NAME` | Schedule name derived from the run identifier. |
| `script` | The generated script scheduled by the test. |
| `created` | The schedule created during the first test and refreshed after editing. |
| `startAt` | The valid nearest half-hour slot used by the schedule. |

The run identifier provides an isolation boundary for list assertions. For example, the list test searches for `RUN_ID.value()` and expects exactly one matching schedule, rather than depending on the tenant's full pre-existing dataset.

```mermaid
flowchart TD
    RunId["Generate Run ID"] --> Name["Build Unique Schedule Name"]
    Name --> Script["Create Test Script"]
    Script --> Slot["Calculate Next 30-Minute Slot"]
    Slot --> Schedule["Create Test Schedule"]
    Schedule --> Shared["Store Script And Schedule State"]
    Shared --> Ordered["Run Ordered Lifecycle Assertions"]
    Ordered --> Cleanup["Delete Schedule Then Script"]
```

## Lifecycle And Data Flow

The complete test lifecycle is ordered from creation through cleanup.

```mermaid
sequenceDiagram
    participant Test as ScriptScheduleTest
    participant Gen as Generators
    participant Script as ScriptApi
    participant Schedule as ScriptScheduleApi
    participant API as GraphQL API
    participant Tenant as Tenant Data

    Test->>Gen: Generate script request
    Test->>Script: Create script
    Script->>API: Submit script mutation
    API->>Tenant: Persist script
    API-->>Script: Return script
    Test->>Gen: Calculate next 30-minute slot
    Test->>Gen: Build DATE_TIME schedule input
    Test->>Schedule: Create schedule
    Schedule->>API: Submit schedule mutation
    API->>Tenant: Persist schedule
    API-->>Schedule: Return schedule
    Test->>Schedule: Fetch, list, update, archive, restore
    Schedule->>API: Submit queries and mutations
    API->>Tenant: Read or update schedule
    Test->>Schedule: Delete schedule
    Schedule->>API: Submit delete mutation
    API->>Tenant: Remove schedule
    Test->>Script: Delete script
    Script->>API: Submit delete mutation
    API->>Tenant: Remove script
```

## Test Cases

### Create A Schedule On A Valid Slot

`testCreateSchedule()` establishes the fixture and validates the server response.

1. It creates a script using `ScriptGenerator.createScriptRequest()`.
2. It asserts that the script has an identifier before attempting scheduling.
3. It obtains the nearest valid slot from `ScriptScheduleGenerator.nextSlot()`.
4. It verifies that the slot's epoch seconds are divisible by `SLOT_SECONDS`, which represents the 30-minute scheduling grid.
5. It builds a date-time schedule with the generated script, unique name, start time, and `HOURLY` recurrence.
6. It creates the schedule through `ScriptScheduleApi.createSchedule()`.
7. It stores the returned schedule for subsequent ordered tests.

The response assertions establish the expected creation contract:

- An identifier is assigned.
- The name, trigger, start time, and hourly repeat value are preserved.
- The initial status is `ACTIVE`.
- `timeReference` defaults to `SERVER`.
- `offlineBehavior` defaults to `SKIP`.
- `selectionMode` defaults to `SPECIFIC`.
- `nextRunAt` exists and is not before `startAt`.
- `lastRunAt` is null because the schedule has not run.
- The device count is zero.
- Exactly the generated script is attached.

### Get, List, And Filter Schedules

`testGetAndListSchedules()` validates individual retrieval and connection-based collection behavior.

- `getSchedule()` returns the created identifier, name, and start time.
- `listSchedules()` searches by the run identifier and must find exactly one schedule.
- The returned node set must contain the created identifier.
- The returned connection must include `pageInfo`.
- `getFilters()` must report at least one schedule and include `WINDOWS` in the platform facet.

This test verifies both the schedule record and the query metadata used by clients to build filtered and paginated views.

### Replace Schedule Fields And Clear Recurrence

`testEditSchedule()` calls `ScriptScheduleGenerator.updateRequest()` with a new name and a null repeat value. The assertions document PUT-style full-replacement behavior:

- The identifier remains unchanged.
- The name is replaced.
- A null repeat value clears recurrence rather than preserving the old hourly value.
- The start time, trigger, and attached script remain unchanged because the generated update request carries those values forward.
- A second retrieval confirms that the changed name and cleared recurrence are persisted.

The refreshed record replaces the original static `created` value so later tests operate on the persisted representation.

### Archive And Restore

`testArchiveAndUnarchiveSchedule()` validates status transitions and status-aware listing.

1. Archiving changes the status to `ARCHIVED`.
2. Listing with an `ACTIVE` status filter excludes the schedule.
3. Listing with an `ARCHIVED` status filter includes the schedule.
4. Archiving an already archived schedule is idempotent.
5. Unarchiving changes the status back to `ACTIVE`.
6. A final retrieval confirms that the restored status is persisted.

The test therefore covers both mutation responses and the visibility rules applied by schedule list filters.

### Reject Invalid Timing And Trigger Combinations

`testRejectsOffGridTiming()` exercises negative paths without creating durable invalid records.

| Invalid input | Expected result |
| --- | --- |
| `startAt` seven minutes after a valid slot | GraphQL errors are returned and the error message is non-blank. |
| Repeat value of `1000L` | GraphQL errors are returned because the repeat is not a whole number of 30-minute slots. |
| `DEVICE_ONLINE` trigger with `startAt` populated | GraphQL errors are returned because the trigger and start-time fields are incompatible. |

The test records the matching schedule count before attempting invalid creates and verifies that the count is unchanged afterward. This protects against partially persisted invalid requests.

## Process Flow

The ordered execution path can be summarized as follows.

```mermaid
flowchart TD
    Start["Start Test Class"] --> Create["Create Script And Schedule"]
    Create --> CreatedValid{{"Creation Successful?"}}
    CreatedValid -->|"No"| Skip["Skip Dependent Tests"]
    CreatedValid -->|"Yes"| Read["Fetch, List, And Filter"]
    Read --> Edit["Replace Name And Clear Recurrence"]
    Edit --> Archive["Archive Schedule"]
    Archive --> Status["Verify Status-Based Listings"]
    Status --> Restore["Unarchive Schedule"]
    Restore --> Negative["Attempt Invalid Creates"]
    Negative --> Count["Verify No Invalid Records Persist"]
    Count --> Cleanup["Delete Schedule And Script"]
    Skip --> Cleanup
    Cleanup --> Finish["Finish Test Class"]
```

## Scheduling Semantics Covered

The assertions expose several scheduling rules expected by the API:

- Date-time schedules use a 30-minute timing grid.
- The generator's `nextSlot()` is the source of valid start times for this test.
- Hourly recurrence is accepted when it is aligned to the scheduling grid.
- A newly created date-time schedule receives a calculated next run time.
- A schedule with no assigned devices reports a device count of zero.
- A `DEVICE_ONLINE` trigger cannot be combined with an explicit `startAt`.
- A null repeat value removes recurrence under update semantics.
- Archived schedules are excluded from active-only results but remain queryable by archived status.

## Failure Handling And Assumptions

The helper `requireSchedule()` uses JUnit's `assumeTrue` to guard tests that depend on successful creation. If the first test cannot create a schedule, dependent tests are marked skipped with a message pointing to the creation failure instead of producing misleading assertion failures.

Cleanup is deliberately defensive:

- Schedule deletion is attempted only when `created` is non-null.
- Script deletion is attempted only when `script` is non-null.
- Each deletion is isolated in its own `try` block.
- A cleanup failure is logged as a warning and does not mask the original test result.

Because the test uses a shared static fixture and ordered methods, running an individual dependent method without the create method is not equivalent to running the class. The class should normally be executed as an ordered lifecycle.

## Dependencies And Boundaries

The module depends on the following logical layers:

```mermaid
flowchart LR
    Test["Script Schedule Tests"] --> DTO["Schedule And Script DTOs"]
    Test --> API["GraphQL Test API Clients"]
    Test --> Data["Data Generators"]
    Test --> JUnit["JUnit 5 And AssertJ"]
    API --> Service["OpenFrame Test Service"]
    Service --> GraphQL["Tenant GraphQL API"]
```

The test does not directly manage device assignment, schedule dispatch, or execution history. Those concerns are represented by neighboring coverage-plan areas in the test service and should be validated by their dedicated tests rather than inferred from this module's zero-device assertions.

## Maintenance Guidance

When changing the schedule API or its defaults, update the assertions in the corresponding contract area:

- Creation defaults: status, trigger, time reference, offline behavior, selection mode, and run timestamps.
- Query contract: connection pagination metadata, filtered count, and platform facets.
- Update contract: full replacement and null recurrence behavior.
- Status contract: archive, active/archived filtering, idempotency, and restoration.
- Validation contract: grid alignment, repeat divisibility, trigger compatibility, and rollback behavior.

Keep generated names tied to `RunId` so list assertions remain isolated from schedules created by other tests or users. If the scheduling grid changes, update both the generator contract and the epoch-divisibility assertion together.

## Source Reference

- [ScriptScheduleTest.java in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptScheduleTest.java)
