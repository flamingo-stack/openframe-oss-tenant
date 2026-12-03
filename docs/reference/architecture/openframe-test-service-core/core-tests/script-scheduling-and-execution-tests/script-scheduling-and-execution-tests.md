# Script Scheduling And Execution Tests

## Purpose

The Script Scheduling And Execution Tests module is an end-to-end GraphQL/API validation suite for script authoring, dispatch, scheduling, device targeting, and execution-history read paths. It is implemented in the OpenFrame OSS Library test service and executed by this repository's `openframe/services/openframe-test` service.

The module validates both ordinary lifecycle behavior and negative contracts: invalid schedule timing, incompatible device platforms, unknown devices, empty execution histories, and idempotent operations. Tests create their own scripts and schedules where possible, use run-specific names, wait for asynchronous agent results, and clean up tenant resources after execution.

The four test classes are maintained in the upstream library:

- [ScriptsTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptsTest.java)
- [ScriptScheduleTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptScheduleTest.java)
- [ScriptScheduleDevicesTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptScheduleDevicesTest.java)
- [ScriptExecutionHistoryTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptExecutionHistoryTest.java)

Detailed class documentation is available here:

- [Scripts Tests](scripts-tests.md)
- [Script Schedule Tests](script-schedule-tests.md)
- [Script Schedule Devices Tests](script-schedule-devices-tests.md)
- [Script Execution History Tests](script-execution-history-tests.md)

## Module Position

The module belongs to `openframe-test-service-core` under the `core-tests` test group. It exercises the tenant APIs through test-side clients rather than calling persistence or service implementation classes directly.

```mermaid
flowchart LR
    Runner["OpenFrame Test Runner"] --> Suite["Script Scheduling And Execution Tests"]
    Suite --> ScriptApi["Script API Client"]
    Suite --> ScheduleApi["Script Schedule API Client"]
    Suite --> DeviceApi["Device API Client"]
    Suite --> CommandApi["Command API Client"]
    ScriptApi --> GraphQL["Tenant GraphQL API"]
    ScheduleApi --> GraphQL
    DeviceApi --> GraphQL
    CommandApi --> GraphQL
    GraphQL --> Services["Script, Schedule, Device, and Execution Services"]
    Services --> Agent["Enrolled Agent"]
    Agent --> Services
```

The tests therefore cover a distributed path: a request is sent to the tenant API, a dispatch is delivered to an enrolled agent, the agent reports execution state, and the resulting history is queried again.

## Test Classes

### Scripts Test

`ScriptsTest` covers the script resource and ad-hoc execution paths.

#### Script Lifecycle

The lifecycle cases create, list, retrieve, update, archive, and unarchive scripts. They verify that the API preserves the script name, shell, body, supported platforms, description, identifier, and status. Archive and unarchive operations are checked for persistence and idempotency. A newly created echo script also establishes the empty-history contract before it is dispatched.

#### Ad-Hoc Dispatch

The test creates an echo script with a stored marker environment variable and targets the enrolled, online Windows machine `vm115982`. It verifies:

- A single dispatch returns a UUID execution identifier.
- A runtime environment-variable override takes precedence over the stored value.
- The execution is recorded as `MANUAL`, has no schedule identifier, records the requested `ADMIN` privilege, and names the target machine.
- A successful execution has exit code zero, output containing the expected marker, and a completion timestamp.
- Batch dispatch de-duplicates repeated machine identifiers and uses the stored environment variable when no override is provided.

The class also exercises command dispatch and cancellation. Unknown-machine requests are rejected as a whole, including mixed batches that contain both a known and an unknown machine. The test checks the `DEVICE_NOT_FOUND` GraphQL error code and confirms that the known machine was not partially dispatched.

### Script Schedule Test

`ScriptScheduleTest` validates the schedule lifecycle and schedule-level validation rules.

#### Creation Defaults

A script is created first, then scheduled on the nearest valid 30-minute slot. The test verifies the generated `DATE_TIME` schedule, including these defaults and derived values:

- New schedules are `ACTIVE`.
- The time reference defaults to `SERVER`.
- Offline behavior defaults to `SKIP`.
- Device selection defaults to `SPECIFIC`.
- The requested start time is preserved.
- The next run is present and is not earlier than the requested start.
- No last run exists before the schedule fires.
- The schedule initially has no assigned devices.

#### Read, Update, and Status Transitions

The class retrieves the schedule directly and lists it using the run-specific name. It verifies connection metadata and platform facets. An update uses full-replacement semantics: a null recurrence clears the existing recurrence while unrelated fields, including the start time, trigger, and scripts, remain unchanged.

Archive and unarchive checks confirm that archived schedules are excluded from an `ACTIVE` filter, included when `ARCHIVED` is requested, and restored to `ACTIVE`. Repeating an archive or unarchive operation is expected to be safe.

#### Invalid Timing

The negative cases assert that:

- A start time off the 30-minute grid is rejected.
- A recurrence that is not a whole number of 30-minute slots is rejected.
- A `DEVICE_ONLINE` schedule cannot include a `startAt` value.
- Rejected creates do not leave an additional schedule in the tenant.

### Script Schedule Devices Test

`ScriptScheduleDevicesTest` validates explicit and criteria-based device targeting without allowing the schedule to fire during the test. The schedule is created one day in the future and is configured for the selected device platform.

#### Picker and Incremental Assignment

The test reads assigned and available device connections before assignment. An eligible device is offered with `assigned=false`. Adding it changes `deviceCount`, places it in the assigned connection, and changes the picker edge to `assigned=true`. Re-adding the same device is idempotent.

Removing the device reverses those assertions. Removing an already-unassigned device is a no-op.

#### Bulk and Replacement Semantics

The class checks two additional assignment models:

- Add all devices matching a hostname search, followed by removal of all devices without a filter.
- Replace the complete device set with `setDevices`, including the PUT-style behavior where an empty set clears every assignment.

#### Criteria Selection and Platform Rejection

Criteria selection stores an OS rule, optionally constrained by organization, changes the selection mode to `CRITERIA`, and resolves the selected device through the schedule device connection.

A second schedule is created for the opposite platform. Assigning the original device must produce a GraphQL error, must not change the schedule's device count, and must not offer the incompatible device in the picker.

### Script Execution History Test

`ScriptExecutionHistoryTest` covers execution connections, facets, schedule runs, and asynchronous dispatch visibility.

#### Script Execution History

The test creates and dispatches a script of its own to an online Windows machine. Because dispatch is asynchronous, it polls until an execution row appears. It then validates page metadata, a positive filtered count, script ownership, nonblank identifiers and dispatch times, and a status drawn from `QUEUED`, `RUNNING`, `SUCCESS`, or `FAILED`.

The initiator, status, and machine facets must always be present. When history exists, the status facet must be populated and its counts must sum to the connection total.

#### Empty Schedule History

A schedule created for a future slot has not fired. Its execution connection, execution facets, run connection, and run facets must all return empty results with valid connection metadata rather than null values or errors. This verifies the empty-state contract for both per-device executions and schedule-level runs.

## End-To-End Flows

### Script Dispatch Flow

```mermaid
sequenceDiagram
    participant Test as Test Case
    participant API as Script API
    participant Agent as Enrolled Agent
    participant History as Execution History

    Test->>API: Create script
    Test->>API: Dispatch script to online device
    API-->>Test: Return execution identifier
    API->>Agent: Deliver execution request
    Agent-->>API: Report execution state
    Test->>History: Poll execution connection
    History-->>Test: Return execution row and facets
    Test->>API: Delete test script
```

### Schedule Targeting Flow

```mermaid
flowchart TD
    Start["Create script"] --> Schedule["Create future schedule"]
    Schedule --> Picker["Read assigned and available devices"]
    Picker --> Mode{"Selection mode?"}
    Mode -->|"SPECIFIC"| Explicit["Add, remove, or replace device IDs"]
    Mode -->|"CRITERIA"| Criteria["Store OS and organization criteria"]
    Explicit --> Validate["Validate platform compatibility"]
    Criteria --> Validate
    Validate --> Persist["Verify device count and picker state"]
    Persist --> Cleanup["Remove assignments and delete resources"]
```

## Shared Test Design

### Test Data Isolation

Tests use `RunId` values in names and markers so that concurrent or repeated runs can identify their own resources. The schedule and execution-history classes create owned scripts rather than relying on pre-existing tenant state. This is especially important for history tests because assistant flows may delete the scripts they create.

### Asynchronous Waiting

Dispatch returns when the request is accepted, not when the agent has reported the result. `FleetWait` is used for the two asynchronous checkpoints:

- Waiting for a script execution row to appear in history.
- Waiting for an execution to reach `SUCCESS` or `FAILED`.

The tests use bounded timeouts and follow the wait with an assertion that explains which machine, script, or execution did not converge.

### Conditional Execution

Tests that require an enrolled device use JUnit assumptions. A missing online device causes a clear skipped case rather than a misleading API failure. The suite uses `saas`, `feature`, `read`, `negative`, `post-mingo`, and `needs-device` tags to separate lifecycle, read, negative, and environment-dependent coverage.

### Cleanup

Each class tracks resources it creates and deletes them in `@AfterAll`. Cleanup is defensive: failures are logged and do not hide the original test result. Schedule tests clear device assignments before deleting schedules. Execution rows may remain after a script is deleted because they represent historical activity; this behavior is intentionally documented by the script tests.

## Contracts Covered

| Area | Verified contract |
| --- | --- |
| Script resource | Create, list, retrieve, update, archive, unarchive, and idempotent status operations |
| Script dispatch | Single and batch execution identifiers, privilege, source, machine association, output, and completion |
| Environment variables | Runtime overrides supersede stored values; stored values are used by default |
| Command dispatch | Single and batch commands, cancellation response, and unknown-device rejection |
| Schedule lifecycle | Creation defaults, retrieval, filtering, full replacement, archive, and unarchive |
| Schedule validation | 30-minute timing grid, valid recurrence units, and trigger-specific fields |
| Device targeting | Picker state, incremental assignment, bulk assignment, replacement, criteria, and idempotency |
| Platform safety | Devices outside the schedule's supported platforms are rejected and not offered |
| Execution history | Pagination metadata, execution ownership, status values, timestamps, and facets |
| Schedule history | Empty executions, runs, and facets before the first scheduled firing |

## Operational Preconditions

The environment must expose the tenant APIs used by the test clients and, for dispatch-dependent cases, provide an enrolled online Windows device. The schedule-only lifecycle cases do not need a device because their schedules have no assigned targets. Device targeting and dispatch cases may be skipped when the required machine is absent.

The execution-history and script-dispatch tests use bounded waits of up to 180 or 300 seconds. These limits account for agent reporting latency and concurrent activity on the shared test machine; they are not intended to define production scheduling latency.

## Source And Ownership

The test implementations are owned by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-test-service-core`. This repository consumes that test-service functionality and runs it through the OpenFrame test service. The source links above are pinned to the library revision represented by the module tree, so they should be used when inspecting implementation details or reviewing changes to the test contracts.
