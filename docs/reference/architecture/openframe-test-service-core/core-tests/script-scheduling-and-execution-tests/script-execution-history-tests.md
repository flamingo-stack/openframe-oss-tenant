# Script Execution History Tests

## Overview

The Script Execution History Tests module verifies the read contracts for script execution history in the OpenFrame test service. It is implemented by `ScriptExecutionHistoryTest`, a JUnit 5 integration-test class from the `com.openframe.oss:openframe-test-service-core` artifact. The test artifact is consumed at runtime by this repository's `openframe/services/openframe-test` service.

The module covers two related views:

- A script's execution connection and its execution facets.
- A schedule's execution connection, run connection, and the facets for both collections.

The test class creates the data it needs instead of relying on scripts left by another test. This makes the assertions deterministic while preserving the real system dependency that a script must be dispatched to an enrolled, online Windows machine before execution history can appear.

The implementation source is [ScriptExecutionHistoryTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptExecutionHistoryTest.java).

## Module Context

The module belongs to the `core-tests` area of `openframe-test-service-core`, under script scheduling and execution coverage. It is a read-focused integration test, but it also provisions temporary scripts and a future schedule so that the read paths can be exercised against controlled state.

The class is tagged with `saas`, `post-mingo`, and `needs-device`. These tags describe its execution environment rather than changing the assertions:

- `saas` includes the class in the SaaS-oriented test selection.
- `post-mingo` places it after the assistant phase, where the pipeline can provide an enrolled device.
- `needs-device` documents that an installed, online agent is required. Runs that do not provide such a device skip the dispatch-dependent test through a JUnit assumption.

The class extends `BaseTest`, uses JUnit 5 lifecycle and test annotations, and uses AssertJ for contract assertions. The APIs and data objects are supplied by the shared test-service library.

## Architecture Overview

The test is an orchestration layer over test APIs, generated data, and polling helpers. It does not implement the script or schedule APIs itself. Instead, it creates test data, invokes the service-facing API wrappers, waits for eventually consistent execution history, and validates the returned GraphQL-style connection and facet structures.

```mermaid
flowchart LR
    TestClass["ScriptExecutionHistoryTest"] --> DeviceApi["DeviceApi"]
    TestClass --> ScriptApi["ScriptApi"]
    TestClass --> ScheduleApi["ScriptScheduleApi"]
    TestClass --> Generators["Script and schedule generators"]
    TestClass --> FleetWait["FleetWait"]
    DeviceApi --> Tenant["OpenFrame tenant"]
    ScriptApi --> Tenant
    ScheduleApi --> Tenant
    FleetWait --> ScriptApi
```

The class maintains three static resources:

- `ownScript` is used by the schedule test.
- `ownDispatched` is created and dispatched by the script-history test.
- `ownSchedule` is created by the schedule-history test.

Static ownership allows the `@AfterAll` method to remove resources after the class completes, including resources created by separate test methods.

## Covered Read Contracts

### Script Execution History

`testScriptExecutions` creates and dispatches a script through `dispatchedScript()`, then reads:

- `ScriptApi.getExecutions(scriptId, 20)` for the execution connection.
- `ScriptApi.getExecutionFilters(scriptId)` for execution facets.

The test verifies that:

1. The connection contains non-null page information.
2. The dispatched script has at least one execution.
3. The facet total equals the connection's filtered total.
4. The returned page contains the complete result when there are at most 20 rows, or the first 20 rows otherwise.
5. Every execution has a non-blank identifier.
6. Every execution belongs to the requested script. The assertion compares the decoded Relay identifier with the execution's raw script identifier.
7. Every execution status is one of `QUEUED`, `RUNNING`, `SUCCESS`, or `FAILED`.
8. Every execution has a dispatch timestamp.
9. Initiator, status, and machine facet lists are present.
10. A script with history exposes a non-empty status facet.
11. The counts in the status facet sum to the connection total.

The test therefore checks both row-level schema expectations and aggregate consistency between the list and its filter metadata.

### Schedule Execution History

`testScheduleExecutionsAndRuns` creates a script and a date-time schedule whose next slot is one day in the future. Because the schedule has not fired, the expected state is an explicit empty result rather than an error, null connection, or fabricated facet data.

The test reads:

- `ScriptScheduleApi.getScheduleExecutions(scheduleId, 20)`.
- `ScriptScheduleApi.getScheduleExecutionFilters(scheduleId)`.
- `ScriptScheduleApi.getScheduleRuns(scheduleId, 20)`.
- `ScriptScheduleApi.getScheduleRunFilters(scheduleId)`.

It verifies that both execution and run collections have a filtered count of zero and no rows. It also verifies that execution page information remains present for an empty connection. For facets, it expects:

- Zero execution-facet results.
- An empty execution status facet.
- Zero run-facet results.
- An empty run status facet.
- An empty run initiator facet.

This distinguishes an empty but valid schedule history from an unavailable or malformed response.

## Data And Domain Objects

The class uses the following shared test-service data types:

| Type | Purpose |
| --- | --- |
| `Script` | Represents the script created for a test case. |
| `ScriptSchedule` | Represents the future schedule created for the schedule-history case. |
| `Machine` | Identifies an enrolled device that can receive a script dispatch. |
| `ScriptExecution` | Represents one execution-history row for a script. |
| `ScriptExecutionConnection` | Carries execution rows, count, and page information. |
| `ScriptExecutionFilters` | Carries execution totals and initiator, status, and machine facets. |
| `ScheduleRunConnection` | Carries schedule-run rows, count, and page information. |
| `ScheduleRunFilters` | Carries schedule-run totals and status and initiator facets. |
| `FilterOption` | Represents a facet value and its count. |
| `DeviceStatus` | Supplies the `ONLINE` device state used for dispatch eligibility. |

`ScriptGenerator.createScriptRequest()` supplies script creation input. `ScriptScheduleGenerator.dateTimeSchedule()` supplies a schedule request, and `nextSlot(Duration.ofDays(1))` places its first firing in the future so the empty-history contract remains stable during the test.

## Script Dispatch And Eventual Consistency

A dispatch request does not guarantee that the execution-history row is immediately readable. The request can return once it has been sent, while the agent reports the resulting execution later. The module handles this with an explicit polling sequence:

```mermaid
sequenceDiagram
    participant Test as Script history test
    participant Device as Device API
    participant Script as Script API
    participant Agent as Online Windows agent
    participant Wait as Fleet wait helper

    Test->>Device: Find online Windows machines
    Device-->>Test: Candidate machine list
    Test->>Script: Create owned script
    Script-->>Test: Script identifier
    Test->>Script: Dispatch script with ADMIN privilege
    Script-->>Test: Dispatch accepted
    loop Until history appears or timeout
        Wait->>Script: Read execution connection
        Script-->>Wait: Connection and filtered count
    end
    Wait-->>Test: Execution history available
    Test->>Script: Read execution facets
    Script-->>Test: Facets and counts
```

`dispatchedScript()` first queries devices with `osAndStatusDevicesFilter("WINDOWS", DeviceStatus.ONLINE)`. If no matching machine exists, `assumeTrue` skips the dispatch-dependent test with an explanatory message. If a machine is available, the method creates an owned script and dispatches it with the `ADMIN` privilege level.

`FleetWait.until` polls `ScriptApi.getExecutions` until the filtered count is positive, with a timeout of 180 seconds. After polling, an AssertJ assertion makes a timeout failure explicit and identifies the machine and configured wait duration.

## Process Flow

```mermaid
flowchart TD
    Start["Start test class"] --> Select["Select online Windows device"]
    Select --> DeviceFound{"Device available?"}
    DeviceFound -->|"No"| Skip["Skip with JUnit assumption"]
    DeviceFound -->|"Yes"| CreateScript["Create owned script"]
    CreateScript --> Dispatch["Dispatch with ADMIN privilege"]
    Dispatch --> Poll["Poll execution history"]
    Poll --> HistoryFound{"History appears?"}
    HistoryFound -->|"No before timeout"| Fail["Fail with timeout assertion"]
    HistoryFound -->|"Yes"| AssertScript["Assert rows and facets"]
    AssertScript --> ScheduleSetup["Create future schedule"]
    ScheduleSetup --> AssertEmpty["Assert empty executions, runs, and facets"]
    AssertEmpty --> Cleanup["Delete owned resources"]
    Skip --> Cleanup
    Fail --> Cleanup
```

The two test methods are independent in their assertions. The schedule case creates its own script and schedule, while the script case creates a separately owned dispatched script. This avoids coupling the test to leftover tenant state or to resources created by assistant tests.

## Cleanup And Failure Handling

`cleanup()` runs once after all tests in the class. It attempts deletion in this order:

1. Delete the owned schedule, if one was created.
2. Delete the dispatched script, if one was created.
3. Delete the script used by the schedule case, if one was created.

Each deletion is guarded against both `RuntimeException` and `AssertionError`. A cleanup failure is logged as a warning and does not hide the original test failure. The warning includes the resource identifier and states that the resource remains in the tenant, giving maintainers a concrete cleanup target.

The cleanup method checks each static field for null before deletion, so a skipped test or a failure during setup does not cause a null-resource cleanup error.

## Preconditions And Operational Notes

The module requires an environment in which the following conditions are true:

- The OpenFrame test service can reach the tenant APIs.
- A Windows machine is enrolled and reports `ONLINE` for the dispatch-dependent case.
- The test identity can create and delete scripts and schedules.
- The identity can dispatch a script with the `ADMIN` privilege level.
- The execution-history read models become visible within the 180-second polling window.

A long-lived tenant without an installed agent will skip the dispatch-dependent case because the device assumption cannot be satisfied. This is expected behavior for the documented test selection, not evidence that the execution-history API is broken.

The schedule case does not require a schedule to fire. Its purpose is to validate the empty state for a newly created future schedule, so moving the first slot into the future is intentional.

## Failure Interpretation

Common failures map to distinct system concerns:

| Failure | Likely concern |
| --- | --- |
| No online Windows device | Test environment lacks the enrolled agent required for dispatch. |
| No execution before 180 seconds | Agent reporting, dispatch routing, execution ingestion, or history projection is delayed or unavailable. |
| Non-positive script history total | The script dispatch did not produce a readable execution record. |
| Facet total differs from connection total | List and filter resolver paths disagree on the underlying result set. |
| Unexpected status value | API schema or execution-state mapping changed without updating the test contract. |
| Missing page information | Connection shape is inconsistent, especially for empty results. |
| Non-empty facets for an unfired schedule | Empty-state filtering or facet generation is incorrect. |
| Cleanup warning | Resource deletion failed; the test may have left tenant data behind. |

## Source And Ownership

The implementation is supplied by the OpenFrame OSS Library's `openframe-test-service-core` artifact and is used by the tenant repository's OpenFrame test service. The class source is versioned at the commit referenced by the source link above. Changes to the test's API wrappers, DTOs, generators, polling helper, or base test contract should be reviewed together with this module because those shared components define the behavior that the assertions observe.
