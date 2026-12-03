# Scripts Tests

## Overview

The Scripts Tests module is an end-to-end SaaS test suite for script lifecycle management, script dispatch, command execution, and execution cancellation. It is implemented by `com.openframe.test.tests.ScriptsTest` in the OpenFrame OSS Library test service and runs through this repository's `openframe-test` service.

The suite exercises the system through `ScriptApi` and `CommandApi`, using generated GraphQL inputs and DTOs rather than calling persistence or service internals directly. It verifies both successful workflows and important refusal behavior, including unknown-device validation and all-or-nothing batch dispatch.

Source implementation: [ScriptsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptsTest.java).

## Module Role

Scripts Tests belongs to the script scheduling and execution test area of the OpenFrame test service. The class is tagged `saas`, so it targets an environment with the SaaS API, an enrolled agent, and execution-result reporting available.

The test class extends `BaseTest` and uses ordered JUnit 5 methods. The order is significant because later tests reuse the script and execution context created by earlier tests:

- Script CRUD tests establish baseline script behavior.
- The echo-script test creates the shared script used by dispatch assertions.
- Device-dependent tests dispatch the script or commands to a known online Windows machine.
- Cleanup removes the shared echo script while preserving its execution rows as history.

The suite is therefore a workflow test, not a collection of fully isolated unit tests.

## Architecture Overview

The test coordinates API clients, data generators, asynchronous result polling, and a real enrolled device.

```mermaid
flowchart LR
    Test["ScriptsTest workflow"] --> ScriptApi["ScriptApi"]
    Test --> CommandApi["CommandApi"]
    Test --> Generators["Script and command generators"]
    Test --> FleetWait["FleetWait polling"]
    ScriptApi --> GraphQL["SaaS GraphQL API"]
    CommandApi --> GraphQL
    GraphQL --> ScriptService["Script and execution services"]
    ScriptService --> Agent["Online Windows agent"]
    Agent --> Results["Execution history"]
    Results --> ScriptApi
```

### Primary Collaborators

| Collaborator | Responsibility in this module |
| --- | --- |
| `ScriptApi` | Creates, lists, retrieves, updates, archives, restores, deletes, runs, and queries scripts and execution history. |
| `CommandApi` | Dispatches ad-hoc commands, batch commands, and cancellation requests. |
| `ScriptGenerator` | Produces create, update, and echo-script requests and environment-variable values. |
| `CommandGenerator` | Produces echo, batch-echo, and sleep-then-echo command requests. |
| `DeviceApi` | Finds devices matching the Windows and online filters. |
| `FleetWait` | Polls execution history until a terminal status is visible or the timeout expires. |
| `RelayIds` | Converts the GraphQL relay-form script identifier to the raw identifier expected in an execution record. |
| `RunId` | Provides a unique per-run marker to reduce collisions with other test activity. |
| `BaseTest` | Supplies the shared test-service setup and inherited test context. |

## Test State And Preconditions

The class selects a fixed target device before any test runs:

- Required hostname: `vm115982`.
- Required operating system: Windows.
- Required status: online.
- Tests requiring the device are tagged `needs-device` and use JUnit assumptions. If the target is unavailable, those cases are skipped rather than reported as product failures.

The suite uses a generated `RunId` to build unique script names and marker values. The echo script stores one marker in its environment and prints it. Individual dispatches can replace that value with a run-time override, allowing the test to distinguish persisted configuration from request-time configuration.

The result wait is intentionally generous: terminal execution status may take up to 300 seconds because several agents can dispatch work to the same QA machine. Cancellation uses a 30-second sleeping command so the request is made while work is expected to be in flight.

## Execution Flow

```mermaid
flowchart TD
    Start["BeforeAll: find online Windows device"] --> Crud["Run ordered script CRUD tests"]
    Crud --> Echo["Create marker echo script"]
    Echo --> Dispatch["Run saved script and batch script"]
    Dispatch --> Negative["Validate unknown-device refusal"]
    Negative --> Commands["Run command and batch command"]
    Commands --> Cancel["Cancel in-flight command"]
    Cancel --> Cleanup["AfterAll: delete echo script"]
    Cleanup --> Finish["Execution rows remain as history"]
```

JUnit ordering is explicit through `@Order`, and the class is method-ordered with `MethodOrderer.OrderAnnotation`. The sequence is:

1. Add a script.
2. List scripts.
3. Get a listed script.
4. Edit a listed script and verify persistence.
5. Archive a listed script.
6. Unarchive a temporary script and verify idempotence.
7. Create the shared echo script.
8. Run that script on the selected device with an environment override.
9. Run it as a batch, including a duplicate machine identifier.
10. Verify unknown-device rejection for script and command dispatch.
11. Run an ad-hoc command.
12. Run a batch command.
13. Cancel an in-flight command.

## Script Lifecycle Coverage

### Add, List, And Get

The add test creates a script with `ScriptGenerator.createScriptRequest()` and checks that the response contains an identifier and preserves the submitted name, shell, body, and supported platforms.

The list test requires at least one script and checks the mandatory fields of every returned item:

- Identifier is present.
- Name is non-empty.
- Shell is non-empty.

The get test selects the first listed script, retrieves it by identifier, and compares its identifier, name, and shell with the list response. It also verifies that the returned body is non-empty. Together, these cases cover collection visibility and item retrieval without assuming a particular pre-existing script name.

### Edit And Persistence

The edit test obtains a script, builds an update request with the generated update helper, and changes the description to `Updated description`. It verifies the returned identifier and description, then fetches the script again to prove that the change was persisted rather than only reflected in the mutation response.

### Archive And Unarchive

The archive test changes a script's status to `ARCHIVED` and verifies that the response retains the original identifier.

The unarchive test creates its own temporary script and uses a `try/finally` block to delete it. It verifies that:

1. Archiving changes the status to `ARCHIVED`.
2. Archived scripts are absent from the active list.
3. Unarchiving changes the status to `ACTIVE`.
4. A subsequent get persists the active status.
5. The script returns to the active list.
6. Unarchiving an already active script is idempotent.

## Script Dispatch Coverage

### Echo Script And Environment Variables

The shared echo script is generated with a unique name and a stored marker environment variable. Creation verifies the script body, confirms that the marker variable is stored, and checks that its execution history initially has a filtered count of zero.

The single-device run supplies a different environment value at dispatch time. The test verifies that:

- A UUID-shaped execution identifier is returned.
- The execution row belongs to the saved script.
- The source is `MANUAL`.
- No schedule identifier is attached to an ad-hoc run.
- The requested privilege level is `ADMIN`.
- The row identifies the selected machine.
- The run finishes successfully with exit code zero.
- Standard output contains the override and not the stored marker.
- A completion timestamp is present.

The batch run sends the same machine identifier twice. It verifies that the batch receives a distinct execution identifier and produces only one execution row for the duplicated target. The stored environment marker is used when no override is supplied.

### Terminal Result Polling

Script execution is asynchronous. `finishedExecution` calls `FleetWait.until` and repeatedly queries execution history until at least one row has a terminal status. The accepted terminal statuses are `SUCCESS` and `FAILED`.

After polling, the helper asserts that rows exist and that every returned row has a terminal status. This prevents the test from passing merely because a non-terminal record was created. The helper then returns the first row for detailed assertions.

```mermaid
stateDiagram-v2
    [*] --> Dispatched
    Dispatched --> Running: execution row appears
    Running --> Success: status is SUCCESS
    Running --> Failed: status is FAILED
    Success --> [*]
    Failed --> [*]
```

## Command And Error Coverage

### Unknown-Device Atomicity

The negative dispatch test combines the valid target with a generated unknown machine identifier. It expects a `DEVICE_NOT_FOUND` GraphQL error and verifies that the known machine was not dispatched as a side effect. This establishes that a mixed batch is refused as a whole.

The same error code is checked for:

- A single unknown-device command.
- A batch command containing a valid and an unknown device.
- A batch script request containing a valid and an unknown device.

The helper `codes` extracts the GraphQL extension code while tolerating an absent extensions map.

### Ad-Hoc Commands

The command tests verify that single and batch command dispatches return UUID-shaped identifiers. Each identifier must be distinct from the saved-script execution identifiers and from earlier command dispatches. The test does not assert command result contents because command results are not readable through the exercised API contract.

### Cancellation

The cancellation test dispatches a sleeping command and immediately calls `CommandApi.cancelExecution` with the target machine and execution identifier. It asserts that the cancellation response echoes the requested identifier.

The test intentionally verifies the cancellation dispatch rather than eventual agent behavior. The target QA agent did not reliably honor cancellation for sleeping scripts, so asserting a final cancelled state would make this integration test depend on behavior outside the API operation being exercised.

## Cleanup And Data Retention

`@AfterAll` attempts to delete the shared echo script if creation succeeded. Deletion is attempted through `attemptDeleteScript`, allowing cleanup to remain best effort after a preceding failure.

The source comment documents an important retention rule: deleting the script does not delete its execution rows. Those rows remain available as execution history, which is why result assertions must complete before cleanup and why cleanup is performed only after all ordered cases finish.

The temporary script used by the unarchive test is deleted in its own `finally` block, independent of assertion success.

## Reliability Considerations

- The fixed hostname makes the device-dependent tests environment-specific. Provisioning or naming changes can cause those tests to be skipped.
- The suite is stateful and must preserve JUnit method ordering.
- Shared execution history is queried by the generated execution identifier to avoid confusing concurrent dispatches.
- The 300-second wait accounts for asynchronous agent processing and concurrent activity on the QA device.
- Assertions include execution stderr and error text in failure descriptions for unsuccessful script runs, improving diagnosis from CI logs.
- Duplicate machine identifiers in the batch test intentionally verify server-side deduplication.
- The suite tests API-level contracts and selected agent outcomes; it does not directly test internal scheduling, persistence, or agent implementation classes.

## Traceability Summary

| Area | Main assertions |
| --- | --- |
| Script creation | Fields are returned unchanged and an identifier is assigned. |
| Script listing | At least one script is visible and mandatory fields are populated. |
| Script retrieval | Retrieved data matches the listed entity. |
| Script editing | Mutation response and subsequent retrieval contain the updated description. |
| Archive lifecycle | Archived scripts leave the active list and can be restored idempotently. |
| Script execution | UUID, source, privilege, target, terminal status, exit code, output, and timestamp are validated. |
| Batch execution | Duplicate targets are dispatched once and receive a separate execution identifier. |
| Error handling | Unknown devices produce `DEVICE_NOT_FOUND` without partial dispatch. |
| Command execution | Single and batch commands return distinct execution identifiers. |
| Cancellation | The cancellation operation acknowledges the requested execution identifier. |
| Cleanup | The created echo script is removed while execution history remains. |
