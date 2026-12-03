# Execution History Tests

The Execution History Tests module validates the read paths for script execution history in the OpenFrame test service. It verifies that a dispatched script exposes execution rows and filter facets, and that a schedule exposes consistent empty responses before its first firing.

The module is implemented by [`ScriptExecutionHistoryTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptExecutionHistoryTest.java) from the `com.openframe.oss:openframe-test-service-core` library. In this repository, the test runs through the `openframe-test` service.

## Purpose And Scope

Execution History Tests provide end-to-end coverage for two related read models:

- **Script execution history:** A script is created and dispatched to an enrolled online Windows machine. The test waits for the resulting execution record, then validates the paginated connection and its initiator, status, and machine facets.
- **Schedule execution history:** A future schedule is created without allowing it to fire. The test validates that execution rows, run rows, and their facets return empty but well-formed responses.

The class is tagged with `saas`, `post-mingo`, and `needs-device`. The device-related tags document an environmental dependency: dispatch requires an enrolled online machine, and the test is intended to run after the phase that makes such a machine available.

## Module Context

The module is a child of the script-and-schedule feature tests. It uses the test service's script and schedule APIs, DTOs, generators, relay-ID utilities, and polling helper rather than calling application endpoints directly.

```mermaid
flowchart TD
    Test["Script Execution History Test"] --> ScriptApi["Script API"]
    Test --> ScheduleApi["Script Schedule API"]
    Test --> DeviceApi["Device API"]
    Test --> Wait["Fleet Wait"]
    ScriptApi --> ScriptService["Script Execution Read Paths"]
    ScheduleApi --> ScheduleService["Schedule Execution And Run Read Paths"]
    DeviceApi --> DeviceState["Enrolled Online Windows Device"]
    Wait --> ScriptService
```

## Core Component

The module contains one core component:

| Component | Responsibility |
| --- | --- |
| `ScriptExecutionHistoryTest` | Creates test-owned scripts and schedules, dispatches a script, reads execution and run connections, validates facets and schema values, and cleans up created resources. |

The component is a JUnit 5 test class extending `BaseTest`. Lombok logging is used for cleanup warnings, while AssertJ provides fluent assertions and JUnit assumptions provide conditional skipping when the required device is unavailable.

## Dependencies And Data Model

The test imports the following functional areas:

- `DeviceApi` and `DeviceStatus` to locate an online Windows machine.
- `ScriptApi` to create, dispatch, read, and delete scripts.
- `ScriptScheduleApi` to create, read, and delete schedules.
- `FleetWait` to poll for an asynchronously reported execution.
- `ScriptGenerator` and `ScriptScheduleGenerator` to construct requests.
- `ScriptExecutionConnection` and `ScriptExecutionFilters` for script and schedule execution responses.
- `ScheduleRunConnection` and `ScheduleRunFilters` for schedule firing responses.
- `FilterOption` for facet entries and counts.
- `RelayIds` to decode the script identifier used in an execution ownership assertion.
- `RunId` to make the schedule name unique for the test run.

The test recognizes the execution statuses `QUEUED`, `RUNNING`, `SUCCESS`, and `FAILED`. These are treated as schema values rather than as an assertion that a particular execution outcome must occur.

```mermaid
flowchart LR
    Device["Online Windows Device"] --> Dispatch["Dispatch Script"]
    Script["Owned Script"] --> Dispatch
    Dispatch --> Execution["Script Execution"]
    Schedule["Owned Future Schedule"] --> Runs["Schedule Runs"]
    Schedule --> ScheduledExecutions["Schedule Executions"]
    Execution --> ExecutionFacets["Execution Facets"]
    Runs --> RunFacets["Run Facets"]
```

## Script Execution History Flow

The `testScriptExecutions` case follows this sequence:

1. `dispatchedScript()` queries for Windows devices with `DeviceStatus.ONLINE`.
2. If no suitable device exists, the case is skipped with an explicit assumption message.
3. The test creates a script owned by the current test run.
4. The script is dispatched with the `ADMIN` privilege level.
5. Because dispatch returns before the agent necessarily reports, `FleetWait.until` polls the script execution connection for up to 180 seconds.
6. The test reads the first page of executions and the execution facets.
7. The test checks connection metadata, totals, row ownership, status values, dispatch timestamps, and facet consistency.

```mermaid
sequenceDiagram
    participant Test as Test
    participant Device as Device API
    participant Script as Script API
    participant Agent as Online Agent
    participant History as Execution History

    Test->>Device: Find online Windows device
    Device-->>Test: Device list
    Test->>Script: Create owned script
    Script-->>Test: Script identifier
    Test->>Script: Dispatch script with ADMIN privilege
    Script-->>Test: Dispatch accepted
    Script->>Agent: Deliver script
    Agent-->>History: Report execution
    loop Until history row appears or timeout
        Test->>History: Read script execution connection
        History-->>Test: Count and execution rows
    end
    Test->>History: Read execution facets
    History-->>Test: Initiator, status, and machine facets
```

### Script Connection Assertions

The script history case verifies that:

- The connection contains non-null `pageInfo`.
- The filtered total is positive after a successful dispatch and wait.
- The facet total equals the connection total.
- The returned page contains the smaller of the total number of rows and the page size of 20.
- Every execution has a non-blank identifier.
- Every execution belongs to the script under test. The assertion compares the decoded script relay identifier with the execution's script identifier.
- Every execution status belongs to the accepted schema set.
- Every execution has a non-blank dispatch time.
- Initiator, status, and machine facet lists are present.
- The status facet is populated and its non-null counts sum to the filtered execution total.

The assertions deliberately validate read-model integrity without requiring a specific terminal state. Depending on agent timing and execution behavior, the observed row may still be queued, running, successful, or failed.

## Schedule Execution And Run Flow

The `testScheduleExecutionsAndRuns` case validates the not-yet-fired schedule contract:

1. It creates a test-owned script.
2. It creates a date-time schedule for the next available slot one day in the future.
3. It reads schedule executions and confirms an empty connection with valid page information.
4. It reads execution facets and confirms no status facet exists without executions.
5. It reads schedule runs and confirms no run rows.
6. It reads run facets and confirms no status or initiator facet exists without runs.

A schedule run represents one firing across the schedule's target devices. A schedule execution represents an individual device leg of that run. This distinction explains why the test reads both execution and run collections even though the schedule has not fired.

```mermaid
flowchart TD
    Create["Create Future Schedule"] --> ExecutionList["Read Schedule Executions"]
    Create --> RunList["Read Schedule Runs"]
    ExecutionList --> ExecutionEmpty["Zero Rows And Empty Status Facet"]
    RunList --> RunEmpty["Zero Rows And Empty Status And Initiator Facets"]
    ExecutionEmpty --> PageInfo["Page Information Still Present"]
```

### Empty-State Assertions

For a schedule that has never fired, the test requires:

- Execution filtered count is zero.
- Execution nodes are empty.
- Execution connection page information is non-null.
- Execution facet filtered count is zero.
- Execution status facets are empty.
- Run filtered count is zero.
- Run nodes are empty.
- Run facet filtered count is zero.
- Run status facets are empty.
- Run initiator facets are empty.

These checks protect the API contract against returning null collections, malformed connections, or facets that imply nonexistent activity.

## Lifecycle And Cleanup

The test owns the resources it creates through static fields:

- `ownDispatched` stores the script used for dispatch and execution-history assertions.
- `ownScript` stores the script referenced by the future schedule.
- `ownSchedule` stores the schedule itself.

The `@AfterAll` method deletes the schedule first, then the dispatched script, then the schedule's script. Each deletion is guarded by a null check. Cleanup failures are logged as warnings and do not replace the original test result; the warning identifies the resource that remains in the tenant.

```mermaid
flowchart TD
    Start["Test Class Completes"] --> ScheduleCheck{"Schedule Exists?"}
    ScheduleCheck -->|"Yes"| DeleteSchedule["Delete Schedule"]
    ScheduleCheck -->|"No"| DispatchCheck{"Dispatched Script Exists?"}
    DeleteSchedule --> DispatchCheck
    DispatchCheck -->|"Yes"| DeleteDispatched["Delete Dispatched Script"]
    DispatchCheck -->|"No"| ScriptCheck{"Owned Script Exists?"}
    DeleteDispatched --> ScriptCheck
    ScriptCheck -->|"Yes"| DeleteScript["Delete Owned Script"]
    ScriptCheck -->|"No"| Complete["Cleanup Complete"]
    DeleteScript --> Complete
```

## Environment Requirements

The dispatching case requires an enrolled Windows machine whose status is `ONLINE`. Without such a device, it cannot produce execution history and therefore skips through `assumeTrue` rather than reporting a false functional failure.

The test also depends on the asynchronous reporting path completing within `DISPATCH_TIMEOUT_SECONDS`, which is 180 seconds. A dispatch request being accepted is not sufficient: the execution row must become visible in the history read path.

The schedule case does not require a device because its schedule is deliberately placed in the future and is tested before firing. Both cases require the script and schedule APIs and a tenant in which the test can create and delete its own resources.

## Test Tags And Execution Phases

The class-level tags are:

| Tag | Meaning |
| --- | --- |
| `saas` | Includes the test in the SaaS-oriented test grouping. |
| `post-mingo` | Places the test after the phase that supplies an enrolled online device. |
| `needs-device` | Documents the device prerequisite for non-pipeline runs. |

Each test method is additionally tagged `feature` and `read`, identifying feature-level read-path coverage. The class-level phase tags intentionally keep both methods in one phase because splitting a class across phases can cause lifecycle and teardown interactions in the broader test pipeline.

## Failure And Skip Semantics

The module distinguishes environmental unavailability from functional failure:

- **Skipped:** No online Windows device is available, so dispatch-dependent history cannot be produced.
- **Failed:** Dispatch was attempted but no execution row appeared within 180 seconds.
- **Failed:** A returned connection, row, facet, status, ownership relationship, or count violates the expected contract.
- **Warned during cleanup:** A resource cannot be deleted after the test. The resource identifier and exception message are logged so the tenant can be repaired separately.

## Coverage Boundaries

The module focuses on read behavior and response consistency. It does not assert a particular script result, test a schedule after it fires, or validate pagination beyond the first page of 20 rows. It also does not directly test the underlying persistence implementation. Those behaviors are exercised indirectly through the APIs and the asynchronous agent reporting path used by the test.

## Source Reference

The authoritative implementation is [`ScriptExecutionHistoryTest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptExecutionHistoryTest.java) in the OpenFrame OSS Library at commit `7a569d782b661df3a80986fb78063b66ec1c244b`.
