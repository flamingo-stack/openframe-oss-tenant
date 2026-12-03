# Script And Schedule Tests

## Purpose

The Script And Schedule Tests module is an end-to-end GraphQL contract and behavior test suite for script authoring, script dispatch, schedule lifecycle management, schedule device targeting, and execution-history read paths.

The module is implemented in the upstream `openframe-test-service-core` artifact and is executed by this repository's `openframe-test` service. The artifact is consumed at version `7.0.11` through the `com.openframe.oss:openframe-test-service-core` dependency. The four test classes are therefore executable documentation of the tenant-facing behavior rather than production request handlers.

The source files are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests):

- [ScriptsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptsTest.java) covers script CRUD, ad-hoc execution, batch execution, command dispatch, and cancellation.
- [ScriptScheduleTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptScheduleTest.java) covers schedule creation, querying, update semantics, archive state, and timing validation.
- [ScriptScheduleDevicesTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptScheduleDevicesTest.java) covers device assignment and criteria-based targeting.
- [ScriptExecutionHistoryTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptExecutionHistoryTest.java) covers script and schedule execution connections, facets, and empty-history contracts.

## Detailed Test-Class Documentation

The module is split into focused child documents so each behavior area can be maintained alongside its corresponding test class:

- [Script Lifecycle Tests](script-lifecycle-tests.md) — script CRUD, dispatch, batch behavior, command execution, and cancellation.
- [Schedule Lifecycle Tests](schedule-lifecycle-tests.md) — schedule creation, querying, updates, archival, and timing validation.
- [Schedule Device Targeting Tests](schedule-device-targeting-tests.md) — explicit assignment, bulk operations, criteria selection, and platform rejection.
- [Execution History Tests](execution-history-tests.md) — script and schedule execution connections, facets, polling, and empty states.

## Architecture Overview

The tests exercise the API boundary through typed test clients and DTOs. They create tenant-scoped resources, invoke GraphQL operations, poll asynchronous agent work where necessary, and assert both successful responses and validation failures.

```mermaid
flowchart LR
    TestClasses["Script And Schedule Tests"] --> ApiClients["ScriptApi, ScriptScheduleApi, DeviceApi, CommandApi"]
    ApiClients --> GraphQL["Tenant GraphQL API"]
    GraphQL --> Resources["Scripts and Schedules"]
    GraphQL --> Devices["Enrolled Devices"]
    Resources --> Dispatch["Dispatch and Schedule Processing"]
    Dispatch --> Agent["Online Agent"]
    Agent --> History["Execution History"]
    History --> ApiClients
    TestClasses --> Helpers["Generators, FleetWait, RelayIds"]
```

### Runtime Boundaries

- **Test classes:** Define scenarios, ordering, assumptions, assertions, and cleanup.
- **API clients:** `ScriptApi`, `ScriptScheduleApi`, `DeviceApi`, and `CommandApi` translate test operations into GraphQL requests.
- **Generators:** Build deterministic script, schedule, device-filter, and command inputs. Run-specific identifiers prevent collisions with other test executions.
- **Tenant services:** Validate input, persist resources, resolve device targets, dispatch work, and expose connection-based history.
- **Agent path:** Only scenarios requiring a real execution need an enrolled online device. The tests wait for the agent-reported history row before asserting terminal state.

## Functional Coverage

### Script Authoring and Dispatch

`ScriptsTest` validates the complete script path:

1. Create a script and verify its identifier, name, shell, body, and supported platforms.
2. List scripts and verify mandatory fields on every returned item.
3. Fetch a listed script and compare the returned resource with the list result.
4. Update a script and verify that the change is persisted after refetching.
5. Archive and unarchive scripts, including active-list visibility and idempotent unarchive behavior.
6. Create an environment-variable-driven echo script with a run-specific marker.
7. Dispatch the script to an online Windows device with a runtime environment-variable override.
8. Dispatch to a batch of device identifiers and verify duplicate device identifiers produce one execution row.
9. Reject a batch containing an unknown device as a whole, without dispatching to the valid device in that batch.
10. Dispatch ad-hoc commands to one or more devices and request cancellation for an in-flight command.

The dispatch assertions distinguish stored environment variables from runtime overrides, record manual dispatch metadata, verify privilege level and target machine, and validate terminal `SUCCESS` or `FAILED` states. Execution identifiers are expected to be UUID-shaped values.

### Schedule Lifecycle

`ScriptScheduleTest` validates date-time schedule behavior:

- New schedules use a nearest 30-minute slot generated by `ScriptScheduleGenerator`.
- Defaults are asserted explicitly: `ACTIVE` status, `DATE_TIME` trigger, `SERVER` time reference, `SKIP` offline behavior, and `SPECIFIC` device selection.
- The schedule exposes a next run while it has not fired, has no last run, and initially has no devices.
- Fetch and list operations return the created schedule, including run-id filtering and platform facets.
- Updates use full-replacement semantics for the submitted fields; a null recurrence clears `repeat`.
- Archive and unarchive transitions are persisted, reflected in status filters, and idempotent when repeated.
- Invalid start times off the 30-minute grid, invalid recurrence values, and a `DEVICE_ONLINE` trigger carrying `startAt` are rejected with GraphQL errors and leave no created resource behind.

A schedule created by this class has no assigned devices, so its slot does not dispatch work. Device assignment is intentionally covered separately by `ScriptScheduleDevicesTest`.

### Schedule Device Targeting

`ScriptScheduleDevicesTest` exercises both explicit and criteria-based targeting:

- The available-device picker initially offers a compatible unassigned machine.
- Adding a device persists the assignment and is idempotent when repeated.
- Removing a device clears the assignment and is a no-op when the device is already absent.
- Add-all and remove-all operations support search filters and can clear the complete assignment.
- Setting a device list replaces the previous set, including clearing it with an empty list.
- Criteria selection stores operating-system and optional organization constraints, changes the selection mode to `CRITERIA`, and resolves matching devices.
- Assigning a device whose platform is not supported by the schedule returns a GraphQL error, does not mutate the schedule, and does not expose the device in the compatible picker.

The schedule is created one day in the future so assignment tests do not accidentally trigger an execution while they inspect targeting state.

### Execution History

`ScriptExecutionHistoryTest` validates connection and facet contracts for both scripts and schedules.

For a dispatched script, the test verifies that:

- The execution connection has `pageInfo` and a positive filtered count.
- Each row has an identifier, dispatch timestamp, recognized status, and a script relationship.
- The status facet is populated and its counts add up to the connection total.
- Initiator, status, and machine facet lists are present.

For a schedule that has never fired, the test verifies the intentional empty state:

- Execution and run connections have zero totals, empty node lists, and non-null page information.
- Execution and run facets have zero totals.
- Status facets are empty when there are no rows.
- Run initiator facets are empty when there are no runs.

The script-history case creates and dispatches its own script rather than searching for shared tenant state. This makes the test independent of cleanup performed by other assistant or feature phases.

## Data And State Model

The principal resources and relationships are shown below.

```mermaid
classDiagram
    class Script {
        id
        name
        shell
        scriptBody
        supportedPlatforms
        status
        envVars
    }
    class ScriptSchedule {
        id
        name
        trigger
        startAt
        repeat
        status
        selectionMode
        deviceCount
    }
    class Device {
        id
        machineId
        hostname
        osType
        status
    }
    class ScriptExecution {
        id
        executionId
        scriptId
        scheduleId
        status
        dispatchedAt
        finishedAt
    }
    class ScheduleRun {
        id
        status
        initiator
    }
    ScriptSchedule --> Script : runs
    ScriptSchedule --> Device : targets
    Script --> ScriptExecution : produces
    ScriptSchedule --> ScriptExecution : aggregates
    ScriptSchedule --> ScheduleRun : fires
    Device --> ScriptExecution : receives
```

### Resource Ownership

Each test class owns the resources it creates and removes them in `@AfterAll` cleanup:

- `ScriptsTest` deletes its echo script while preserving execution history as historical data.
- `ScriptScheduleTest` deletes its schedule and backing script.
- `ScriptScheduleDevicesTest` clears assignments, deletes schedules, and then deletes backing scripts.
- `ScriptExecutionHistoryTest` deletes its schedule, dispatched script, and history-test script.

Cleanup is defensive. Failures are logged and do not hide the primary assertion failure. A cleanup failure can leave a resource in the tenant, so test operators should inspect the warning and remove the resource before rerunning against a shared environment.

## Execution Flow

The normal scenario flow combines synchronous resource assertions with asynchronous dispatch polling.

```mermaid
sequenceDiagram
    participant Test as Test Class
    participant API as GraphQL Test Client
    participant Tenant as Tenant Services
    participant Agent as Online Agent
    participant Store as Execution History

    Test->>API: Create script or schedule
    API->>Tenant: Submit GraphQL mutation
    Tenant-->>API: Return resource and identifier
    Test->>API: Assign device or dispatch script
    API->>Tenant: Submit targeting or dispatch mutation
    Tenant-->>API: Return assignment or execution identifier
    Tenant->>Agent: Deliver execution
    Agent->>Store: Report execution result
    Test->>API: Poll execution connection
    API->>Store: Read execution history
    Store-->>API: Return connection and facets
    API-->>Test: Return terminal row or empty contract
    Test->>Test: Assert state and cleanup
```

## Ordering And Environment Requirements

### Ordered Scenarios

`ScriptScheduleTest`, `ScriptScheduleDevicesTest`, and `ScriptsTest` use JUnit method ordering because later cases rely on resources created by earlier cases in the same class. A failed prerequisite causes dependent cases to be skipped through assumptions rather than producing misleading secondary failures.

The relevant prerequisites are:

- Schedule read, update, archive, and validation cases require the schedule created by the first lifecycle case.
- Schedule device cases require the selected device and schedule.
- Script dispatch cases require the echo script and the selected online device.
- Execution-history dispatch requires an enrolled online Windows device and waits up to 180 seconds for the history row.
- Script result assertions wait up to 300 seconds for a terminal execution state.

### Tags And Assumptions

The module uses tags such as `saas`, `feature`, `read`, `negative`, `needs-device`, and `post-mingo` to separate ordinary API coverage, negative validation, and scenarios that require an enrolled machine. Device-dependent cases use JUnit assumptions when the target machine is absent, allowing suites that intentionally have no agent to skip those cases cleanly.

The device-targeting tests prefer an enrolled Windows device but can fall back to another listed device. The script dispatch test uses a specific online Windows hostname, so that environment must provide the expected machine for dispatch coverage.

## Contract Invariants

The tests establish the following externally visible invariants:

- Resource creation returns non-null identifiers and echoes requested fields.
- Active resources appear in ordinary lists; archived resources require an explicit archived status filter.
- Repeating an archive, unarchive, add, or remove operation is safe and idempotent.
- Schedule timing is aligned to the 30-minute grid.
- A schedule with no assigned devices has empty execution and run history even when its future slot exists.
- A rejected mutation does not partially create or mutate a resource.
- Device targeting respects schedule-supported platforms before assignment.
- Batch dispatch validates all device identifiers before dispatching any member.
- A dispatch records its execution identifier and eventually becomes a terminal history row when the agent reports.
- Connection responses include page information even for empty result sets.
- Facet totals agree with their corresponding connection totals.

## Maintenance Guidance

When extending this module:

1. Use `RunId` in names and markers so concurrent runs do not collide.
2. Create resources locally in the test class instead of relying on tenant residue from another test class.
3. Use the existing generators for valid schedule slots, scripts, commands, and filters.
4. Use `FleetWait` for agent-reported state rather than fixed sleeps.
5. Assert both the successful response and the persisted state after refetching.
6. For negative cases, assert an error message or code and verify that no partial mutation occurred.
7. Keep cleanup null-safe and best-effort, especially when a test fails midway.
8. Preserve device and platform assumptions so environments without an enrolled agent skip only the dependent scenarios.

For implementation details, use the linked upstream source files above. This documentation describes the behavior verified by the current test classes; it does not introduce additional API routes or undocumented endpoints.
