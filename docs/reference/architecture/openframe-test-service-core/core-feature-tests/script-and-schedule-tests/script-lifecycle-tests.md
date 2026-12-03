# Script Lifecycle Tests

## Overview

The Script Lifecycle Tests module is an end-to-end feature-test suite for script management and ad-hoc execution in OpenFrame. It is implemented by `ScriptsTest` in the OpenFrame OSS Library and executed by this repository's `openframe-test` service.

The suite validates the following journey:

- Create, list, retrieve, edit, archive, and unarchive scripts.
- Persist environment variables and override them at dispatch time.
- Dispatch a saved script to an enrolled Windows device.
- Dispatch to one or more devices while preventing partial dispatch for invalid targets.
- Run and cancel ad-hoc commands.
- Record and query execution history.

The source component is `ScriptsTest` in `com.openframe.oss:openframe-test-service-core`. The repository consumes that library at version `7.0.11`. The supplied implementation is available in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptsTest.java).

## Module Context

Script Lifecycle Tests belongs to the script-and-schedule feature-test area of the OpenFrame test service. It focuses on direct script lifecycle and dispatch behavior. Schedule lifecycle, schedule device targeting, and execution-history-specific scenarios are separate concerns.

The class is tagged `saas`. Feature cases use `feature`; cases that require the shared enrolled device use `needs-device`; inventory cases use `read`; and validation cases use `negative`.

## Architecture Overview

The test coordinates three layers:

1. **Test orchestration** — JUnit lifecycle hooks and ordered test methods create state, execute scenarios, and clean up.
2. **API clients and generators** — `ScriptApi` and `CommandApi` perform operations, while `ScriptGenerator`, `CommandGenerator`, and `DeviceGenerator` build requests and filters.
3. **OpenFrame runtime** — the service persists scripts and execution rows, dispatches work through the fleet, and exposes results for polling.

```mermaid
flowchart LR
    Test["ScriptsTest"] --> Clients["ScriptApi and CommandApi"]
    Test --> Generators["Request and device generators"]
    Test --> Helpers["FleetWait and RelayIds"]
    Clients --> Service["OpenFrame test service"]
    Service --> Fleet["Fleet and enrolled device"]
    Service --> History["Script execution history"]
    History --> Clients
```

## Test State And Fixtures

The test uses class-level state so the ordered cases can build on one another:

| State | Purpose |
| --- | --- |
| `device` | The online Windows device whose hostname is `vm115982`. |
| `echoScript` | A generated script that prints a marker from an environment variable. |
| `runExecutionId` | Execution identifier returned by a single-device script dispatch. |
| `batchExecutionId` | Execution identifier returned by a batch script dispatch. |
| `commandExecutionId` | Execution identifier returned by a single ad-hoc command. |
| `RUN_ID` | Unique run suffix used to avoid collisions between test runs. |
| `STORED_MARKER` | Value persisted in the generated script's environment variables. |
| `FINISHED` | Terminal execution states, `SUCCESS` and `FAILED`. |

`@BeforeAll` searches for an online Windows device and stores it when the expected hostname is present. Device-dependent tests call `requireDevice`, which uses a JUnit assumption. Therefore, an unavailable shared device causes those cases to be skipped rather than reported as product failures.

## Ordered Test Flow

The class uses `MethodOrderer.OrderAnnotation`. The order is significant because later cases use the script created by the echo-script case and the execution identifiers produced by earlier dispatch cases.

```mermaid
flowchart TD
    Start["BeforeAll: select online Windows device"] --> Create["1 to 6: CRUD and archive lifecycle"]
    Create --> Echo["7: create marker echo script"]
    Echo --> Run["8: run script with environment override"]
    Run --> Batch["9: batch run script"]
    Batch --> Reject["10: reject unknown-device batch"]
    Reject --> Command["11 to 12: run commands"]
    Command --> Cancel["13: cancel in-flight command"]
    Cancel --> Cleanup["AfterAll: delete echo script"]
```

## Script CRUD Lifecycle

### Create And Read

`testAddScript` builds a request with `ScriptGenerator.createScriptRequest`, calls `ScriptApi.createScript`, and verifies the generated identifier plus the name, shell, script body, and supported platforms.

`testListScripts` calls `ScriptApi.listScripts` and requires a non-empty result. Every returned script must have a non-null identifier, a non-empty name, and a non-empty shell. The per-field assertion descriptions preserve which script field failed, which is useful when response bodies are not included in request logs.

`testGetScript` lists scripts, retrieves the first identifier with `ScriptApi.getScript`, and compares its identifier, name, and shell with the listed record. It also requires a non-empty script body.

### Edit And Archive

`testEditScript` retrieves an existing script, creates an update request with `ScriptGenerator.updateScriptRequest`, and changes its description to `Updated description`. It validates both the immediate update response and a subsequent fetch, proving that the new description was persisted.

`testArchiveScript` archives an existing script and verifies that the response retains the same identifier and has status `ARCHIVED`.

### Unarchive

`testUnarchiveScript` creates an isolated script so it can verify the full inactive-to-active transition without changing a pre-existing fixture. It verifies that:

- Archiving changes the status to `ARCHIVED`.
- Archived scripts are absent from the active list.
- Unarchiving returns status `ACTIVE`.
- A subsequent fetch persists the `ACTIVE` status.
- The script returns to the active list.
- Repeating unarchive on an active script is idempotent.

The isolated script is deleted in a `finally` block, so cleanup occurs even when an assertion fails.

## Script Dispatch Lifecycle

### Echo Script Creation

`testCreateEchoScript` creates a uniquely named script with `ScriptGenerator.echoScriptRequest`. The script stores `MARKER_VAR` with `STORED_MARKER`. The test verifies the identifier, body, stored environment-variable name, and an empty initial execution history.

### Single-Device Dispatch

`testRunScript` sends a `RunScriptInput` containing the target machine, script identifier, `ADMIN` privilege level, and an environment override. The returned execution identifier must match the UUID pattern.

The helper `finishedExecution` polls execution history with `FleetWait` for up to 300 seconds. Once terminal, the test verifies that the execution row:

- Belongs to the echo script.
- Is marked `MANUAL` and has no schedule identifier.
- Records the requested privilege level and target machine.
- Ends successfully with exit code zero.
- Contains the override marker and excludes the stored marker.
- Contains a finish timestamp.

```mermaid
sequenceDiagram
    participant T as Test
    participant A as ScriptApi
    participant S as Script service
    participant D as Windows device
    T->>A: runScript with override
    A->>S: Dispatch saved script
    S->>D: Execute script
    D-->>S: Execution result
    T->>A: Poll execution history
    A-->>T: Terminal execution row
    T->>T: Assert status, output, target, and metadata
```

### Batch Dispatch

`testBatchRunScript` calls `ScriptApi.batchRunScript` with the same machine identifier twice. It verifies that the batch receives a new execution identifier, that duplicate machine identifiers produce one execution row, and that the stored environment value is used when no runtime override is supplied.

The duplicate-target assertion documents an important dispatch invariant: a repeated machine in one batch must not create duplicate work for that machine.

### Unknown-Device Rejection

`testDispatchToUnknownDeviceRefused` combines the known machine with a generated unknown machine identifier. It captures the execution count before dispatch, submits the batch through `attemptBatchRunScriptErrors`, and requires the `DEVICE_NOT_FOUND` error code. The count must remain unchanged, proving that the known machine was not dispatched as a partial side effect.

The same error contract is checked for both single and batch command dispatch through `CommandApi`. Error codes are extracted from `GraphqlError.extensions` by the `codes` helper.

```mermaid
flowchart TD
    Request["Batch contains known and unknown devices"] --> Validate["Service validates every target"]
    Validate --> Decision{{"All devices exist?"}}
    Decision -->|"No"| Error["Return DEVICE_NOT_FOUND"]
    Error --> None["Create no execution rows"]
    Decision -->|"Yes"| Dispatch["Dispatch each unique device"]
```

## Ad-Hoc Command Lifecycle

`testRunCommand` uses `CommandGenerator.echoCommand` and verifies that `CommandApi.runCommand` returns a UUID distinct from the script execution identifiers.

`testBatchRunCommand` uses `CommandGenerator.batchEchoCommand` with a duplicated machine identifier and verifies that the batch command receives another unique UUID.

`testCancelExecution` starts a sleeping command with `CommandGenerator.sleepThenEchoCommand`, verifies the returned UUID, and calls `CommandApi.cancelExecution`. The test asserts the cancellation response identifier. It deliberately does not assert the eventual command result because the environment did not honor cancellation for the sleeping script and command results are not readable through the API used by this test.

## Execution History Polling

The `finishedExecution` helper centralizes asynchronous result handling:

1. Call `FleetWait.until` with a description containing the execution identifier and hostname.
2. Load up to 20 execution rows for the echo script.
3. Filter rows by the requested execution identifier.
4. Continue until at least one row has status `SUCCESS` or `FAILED`.
5. Assert that all matching rows are terminal and return the first row.

The timeout is 300 seconds because other agents may dispatch work to the same shared device. A test failure after the timeout indicates that the execution did not become terminal within the suite's allowed window; it does not by itself distinguish dispatch, agent, or result-publication failure.

## Cleanup And Isolation

The generated echo script is deleted in `@AfterAll` with `ScriptApi.attemptDeleteScript`. Its execution rows intentionally remain as historical evidence of a deleted script. The unarchive case performs stronger local cleanup by deleting its temporary script in a `finally` block.

Unique values derived from `RunId.next()` reduce collisions between concurrent or repeated test runs. The shared hostname remains an external fixture, so device-dependent cases are conditional rather than fully isolated.

## Behavioral Contract Covered

| Area | Verified behavior |
| --- | --- |
| Script persistence | Created fields are returned and editable fields survive refetch. |
| Active filtering | Archived scripts are excluded from the active list. |
| State transitions | Archive and unarchive produce `ARCHIVED` and `ACTIVE` states. |
| Idempotency | Unarchiving an active script remains `ACTIVE`. |
| Environment precedence | A dispatch override takes precedence over the stored value. |
| Execution metadata | Manual source, privilege, machine, schedule absence, status, exit code, and finish time are recorded. |
| Batch semantics | Duplicate targets are dispatched once. |
| Atomic validation | An unknown target rejects the whole batch without dispatching valid targets. |
| Identifier uniqueness | Separate script and command dispatches receive distinct UUID execution identifiers. |
| Cancellation request | Cancellation returns the identifier requested for cancellation. |

## Operational Considerations

- Run the suite in an environment where the `openframe-test` service can reach the OpenFrame APIs and where the fleet contains the expected online Windows device.
- Allow at least five minutes for asynchronous script execution before classifying a terminal-state timeout as a failure.
- Treat skipped `needs-device` cases as an environment-readiness signal, not as evidence that dispatch behavior passed.
- Preserve the generated run identifier and execution identifiers when diagnosing failures; they connect API requests, execution rows, and device output.
- When a failure concerns `DEVICE_NOT_FOUND`, inspect both the GraphQL error extension code and the execution count before and after the request to distinguish validation rejection from partial dispatch.
