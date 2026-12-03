# Schedule Lifecycle Tests

## Overview

The Schedule Lifecycle Tests module verifies the lifecycle of script schedules through the GraphQL API. It is implemented by `ScriptScheduleTest` in the OpenFrame OSS Library's `openframe-test-service-core` artifact and runs as part of the tenant's OpenFrame test service.

The test covers the primary schedule-management contract:

- Creating a date-time schedule for a generated script.
- Validating server defaults and calculated execution metadata.
- Fetching and listing schedules with search and filter information.
- Updating a schedule with full-replacement semantics.
- Archiving and restoring a schedule.
- Rejecting invalid timing, recurrence, and trigger combinations.
- Removing test data after the suite completes.

The test is tagged `saas` and uses feature-oriented tags such as `feature`, `read`, and `negative`. The ordered test methods intentionally build on one another, so the create operation establishes the schedule used by the read, update, archive, and validation scenarios.

## Module Context

Schedule Lifecycle Tests is a child of the script-and-schedule test area in `openframe-test-service-core`. It is adjacent to tests for script lifecycle, device targeting, and execution history. Those areas represent separate coverage concerns: this module verifies schedule definition and state transitions, while device targeting and execution history validate dispatch scope and runtime results.

The implementation is supplied by the `com.openframe.oss:openframe-test-service-core` library at version `7.0.11`. The tenant service runs the library's test code; the test itself communicates with the tenant GraphQL API through library-provided API clients and data models.

The implementation source is available in the upstream library repository at [ScriptScheduleTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptScheduleTest.java).

## Architecture Overview

The test is an orchestration layer rather than a schedule implementation. It creates inputs through generators, sends requests through API clients, and verifies the returned DTOs and GraphQL errors with AssertJ assertions.

```mermaid
flowchart LR
    Runner["JUnit 5 Runner"] --> Test["ScriptScheduleTest"]
    Test --> ScriptApi["ScriptApi"]
    Test --> ScheduleApi["ScriptScheduleApi"]
    Test --> Generators["Script and Schedule Generators"]
    Test --> Assertions["AssertJ Assertions"]
    ScriptApi --> GraphQL["Tenant GraphQL API"]
    ScheduleApi --> GraphQL
    GraphQL --> ScheduleData["Script Schedule DTOs"]
    GraphQL --> Errors["GraphQL Error DTOs"]
    Test --> Cleanup["AfterAll Cleanup"]
    Cleanup --> ScriptApi
    Cleanup --> ScheduleApi
```

### Main Components

| Component | Responsibility |
| --- | --- |
| `ScriptScheduleTest` | Defines the ordered lifecycle scenarios and holds state shared by the scenarios. |
| `ScriptApi` | Creates and deletes the script required by the schedule and its cleanup. |
| `ScriptScheduleApi` | Creates, reads, lists, updates, archives, restores, and deletes schedules. It also exposes error-capturing operations for negative cases. |
| `ScriptGenerator` | Produces the script creation request used as the schedule's executable payload. |
| `ScriptScheduleGenerator` | Produces schedule requests, calculates the next valid time slot, and supplies the hourly recurrence constant. |
| Schedule DTOs | Represent schedule inputs, returned schedules, paginated connections, filters, and filter options. |
| `RunId` | Provides a unique run identifier used in the schedule name and list query, isolating this test's data from other runs. |
| JUnit 5 and AssertJ | Provide lifecycle hooks, ordering, tags, assumptions, and readable assertions. |

## Test State and Isolation

The class creates a unique `RunId` once per test class and derives the schedule name from it:

- `RUN_ID` identifies the test execution.
- `NAME` becomes the schedule name prefix.
- `script` stores the generated script.
- `created` stores the schedule under test.
- `startAt` stores the calculated start slot.

List operations search by `RUN_ID.value()`. This makes the assertions specific to the schedule created by the current execution rather than to every schedule already present in the tenant.

The test class uses `MethodOrderer.OrderAnnotation`. The execution order is therefore part of the design:

```mermaid
flowchart TD
    Create["Create Schedule"] --> Read["Get and List Schedule"]
    Read --> Edit["Replace Schedule Fields"]
    Edit --> Archive["Archive and Unarchive"]
    Archive --> Negative["Reject Invalid Requests"]
    Negative --> Cleanup["Delete Schedule and Script"]
```

If creation does not produce a usable schedule, later scenarios call `requireSchedule()`. That helper uses `assumeTrue` to mark dependent tests as skipped with an explanation instead of producing misleading assertion failures.

## Create Workflow

`testCreateSchedule` first creates a script because a schedule must reference an executable script. It verifies that the script has an identifier before constructing the schedule request.

The start time comes from `ScriptScheduleGenerator.nextSlot()`. The test checks that the returned epoch is aligned to the generator's 30-minute grid, whose size is exposed as `SLOT_SECONDS`. It then creates a date-time schedule with hourly recurrence through `dateTimeSchedule`.

The response assertions establish the schedule creation contract:

- An identifier is assigned.
- The name matches the unique test name.
- A new schedule has `ACTIVE` status.
- The trigger is `DATE_TIME`.
- `timeReference` defaults to `SERVER`.
- `offlineBehavior` defaults to `SKIP`.
- `selectionMode` defaults to `SPECIFIC`.
- The requested `startAt` is echoed by the API.
- The recurrence is hourly.
- A future or current `nextRunAt` is calculated.
- `lastRunAt` is initially absent.
- No devices are assigned.
- Exactly the generated script is associated with the schedule.

This test validates both explicit input and server-side defaults, making it the baseline for the remaining lifecycle scenarios.

## Read, List, and Filter Workflow

`testGetAndListSchedules` validates both item retrieval and collection behavior.

The single-item request uses the schedule identifier and checks that the returned identifier, name, and start time match the created object. The list request searches for the current run identifier and limits the page size to 20. It verifies that:

- The filtered count is exactly one for this run.
- The returned node is the schedule created by this test.
- The connection includes page information.

The test also requests schedule filters and checks that the tenant has at least the test schedule. The platform facet must contain `WINDOWS`, reflecting the platform represented by the generated schedule data. This confirms that filtering metadata is available independently of the schedule list itself.

## Update Workflow

`testEditSchedule` exercises replacement semantics through `ScriptScheduleApi.updateSchedule`. The generated update request changes the name and passes a null recurrence.

The test expects the update to behave like a full replacement for the supplied schedule representation:

- The identifier remains unchanged.
- The name is replaced.
- A null recurrence clears the prior hourly recurrence.
- The start time remains unchanged.
- The trigger remains `DATE_TIME`.
- The associated script remains unchanged.

The schedule is fetched again after the update. This second read verifies persistence rather than relying only on the mutation response. The refreshed object replaces the class-level `created` value so subsequent cleanup uses the latest state.

## Archive and Restore Workflow

`testArchiveAndUnarchiveSchedule` verifies the schedule status lifecycle.

Archiving changes the status to `ARCHIVED`. A list filtered to `ACTIVE` must exclude the schedule, while a list filtered to `ARCHIVED` must include it. Calling archive a second time must remain safe and return `ARCHIVED`, which verifies idempotent archive behavior.

Unarchiving changes the status back to `ACTIVE`. A final get operation confirms that the restored state is persisted by the service rather than existing only in the mutation response.

```mermaid
stateDiagram-v2
    [*] --> ACTIVE
    ACTIVE --> ACTIVE: Create
    ACTIVE --> ARCHIVED: Archive
    ARCHIVED --> ARCHIVED: Archive again
    ARCHIVED --> ACTIVE: Unarchive
    ACTIVE --> [*]: Delete during cleanup
    ARCHIVED --> [*]: Delete during cleanup
```

## Negative Validation Workflow

`testRejectsOffGridTiming` validates that invalid schedule requests fail without creating persistent records. It captures the schedule count before the invalid requests and compares it with the count afterward.

The test submits three invalid combinations:

1. A date-time start seven minutes after a valid slot. The API must return at least one GraphQL error and a non-blank message.
2. A recurrence value of `1000` seconds. The value does not represent a whole number of 30-minute slots and must be rejected.
3. A `DEVICE_ONLINE` schedule that also has a `startAt`. The trigger combination is invalid because an online-triggered schedule does not accept a date-time start.

The final count must equal the initial count. This verifies the important atomicity property that rejected creates leave no schedule behind.

```mermaid
flowchart TD
    InvalidRequest["Build Invalid Schedule Request"] --> Send["Submit Through GraphQL Client"]
    Send --> Decision{{"Validation Error Returned?"}}
    Decision -->|"No"| Fail["Test Failure"]
    Decision -->|"Yes"| Count["Compare Schedule Count"]
    Count --> CountDecision{{"Count Unchanged?"}}
    CountDecision -->|"No"| Persisted["Test Failure: Record Persisted"]
    CountDecision -->|"Yes"| Pass["Validation and Atomicity Verified"]
```

## Cleanup and Failure Handling

The `@AfterAll` method deletes the schedule first and the script second. Deleting the schedule before its referenced script avoids leaving a schedule that points to test-only data during cleanup.

Each deletion is guarded by a null check and its own `try` block. If deletion fails, the test logs a warning containing the object identifier and error message instead of masking the test result with a cleanup exception. The warning explicitly indicates that the object remains in the tenant, which gives operators enough information to investigate residual test data.

Because the schedule may have been replaced during the update scenario, cleanup uses the current value of `created`. If creation never completed, no schedule deletion is attempted. The same pattern applies to the generated script.

## Coverage Boundaries

This module covers schedule definition and lifecycle state, not every aspect of schedule execution:

- It verifies that a schedule can reference a script and expose recurrence metadata.
- It verifies list filtering, facets, and status visibility.
- It verifies update, archive, restore, and validation behavior.
- It confirms that no devices are assigned at creation time.

Device targeting and dispatch behavior are separate coverage concerns. In particular, the class-level description identifies device assignment as CP-2 and notes that a schedule with no assigned devices must not dispatch when its slot arrives. That runtime behavior belongs with the schedule-device targeting and execution-related test areas rather than this lifecycle test.

## Operational Considerations

The test depends on a functioning tenant GraphQL API and the schedule-related API client contract supplied by `openframe-test-service-core`. It also assumes that the test tenant supports the platform and schedule defaults asserted by the test, including the `WINDOWS` platform facet.

The schedule is created on a future or current half-hour boundary and uses hourly recurrence. This avoids nondeterministic arbitrary timestamps while still exercising calculated `nextRunAt` behavior. The unique run identifier is essential when multiple test runs share a tenant.

The class is tagged `saas`, so the test runner can select it with other SaaS integration coverage. Feature and negative tags allow targeted execution when debugging creation, read, update, lifecycle, or validation behavior.

## Summary

Schedule Lifecycle Tests provides an end-to-end contract for script schedule management. It uses generated, isolated test data; exercises the schedule through GraphQL mutations and queries; checks defaults and derived fields; verifies replacement and status-transition semantics; and proves that invalid requests are rejected without persistence. Its cleanup logic reduces tenant pollution while preserving warnings when external cleanup fails.
