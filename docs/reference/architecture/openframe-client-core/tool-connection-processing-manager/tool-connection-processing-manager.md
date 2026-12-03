# Tool Connection Processing Manager

The Tool Connection Processing Manager maintains the association between an installed OpenFrame tool and the machine on which the client runs. It resolves a tool-specific agent identifier, publishes the resulting connection to the backend, persists the latest local record, and periodically re-resolves the identifier so changes are eventually reflected.

The module is implemented by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is run by the OpenFrame client in this repository. Its implementation is [`tool_connection_processing_manager.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_connection_processing_manager.rs).

## Responsibilities

The Tool Connection Processing Manager is responsible for:

- Discovering all currently installed tools when processing starts.
- Starting at most one connection-processing loop per tool identifier.
- Resolving tool command parameters before running an agent-identifier command.
- Executing the command with captured standard output and standard error.
- Enforcing a 15-second command timeout and killing the complete child process tree when necessary.
- Publishing a `ToolConnection` message containing the machine identifier, resolved tool identifier, and tool type.
- Saving the successfully published association through the local connection service.
- Re-resolving and re-publishing at startup, after a reinstall request, and on the hourly refresh cadence.
- Deferring resolution while a tool is busy with another operation.
- Detecting uninstalled tools and stopping their processing loops.
- Removing orphaned helper processes for tools that launch the `osqueryd` asset.
- Increasing the retry delay when agent-identifier resolution remains unhealthy.

It does not install, update, or uninstall tools itself. Those operations are coordinated by adjacent client services; this manager observes their state and maintains connection metadata.

## Position in the Client

The manager sits between installed-tool state, command execution, local connection persistence, and backend messaging.

```mermaid
flowchart LR
    InstalledTools["Installed Tools Service"] --> Manager["Tool Connection Processing Manager"]
    Params["Tool Command Params Resolver"] --> Manager
    Config["Agent Configuration Service"] --> Manager
    Manager --> Publisher["Tool Connection Message Publisher"]
    Manager --> ConnectionStore["Tool Connection Service"]
    Ops["Tool Operations State"] --> Manager
    Manager --> ProcessTree["Process Tree And Orphan Reaper"]
```

The implementation is part of the OpenFrame client core supplied by OpenFrame OSS Library. The host application constructs the manager with its dependent services and invokes `run` for the existing installation set or `run_new_tool` when a newly installed tool must be processed immediately.

## Core Types And Operations

### `ToolConnectionProcessingManager`

`ToolConnectionProcessingManager` is cloneable and stores the service dependencies needed by every processing loop. Its shared coordination state is held in asynchronous synchronization primitives:

- `running_tools` is a set of tool identifiers currently being processed.
- `wake_signals` maps a tool identifier to a `Notify` handle used to request immediate re-publication.
- `RwLock` protects both maps from concurrent startup, reinstall, and cleanup operations.

### `new`

`new` receives the installed-tool registry, parameter resolver, message publisher, configuration service, connection service, and tool-operation tracker. It initializes empty running and wake collections. Construction does not perform I/O or start a task.

### `run`

`run` retrieves all installed tools. If the registry is empty, it returns successfully without starting background work. For each tool, it:

1. Rejects records without a tool type because the backend rejects empty tool types.
2. Calls the internal running guard.
3. Starts processing only when no loop already exists for that tool.

The method returns after scheduling the per-tool tasks. The long-lived retry and publication work occurs in those spawned tasks.

### `run_new_tool`

`run_new_tool` applies the same tool-type validation and running guard to one `InstalledTool` record. If the tool already has a loop, it signals that loop through its `Notify` handle. This is important during reinstall or re-keying: the existing loop can immediately re-read the registry and publish the new identifier instead of waiting for the normal hourly interval.

### Internal Running Guard

`try_mark_running` atomically checks and records a tool identifier, then registers its wake handle while the coordination state is still protected. This ordering prevents a race in which `run_new_tool` sees a running marker but cannot find the corresponding wake handle.

When a loop exits, it removes the wake entry before removing the running marker. A successor loop therefore cannot have its newly registered wake handle accidentally removed by the previous loop's cleanup.

## Processing Lifecycle

Each accepted tool is handled by a detached asynchronous task. The task continues until the tool disappears from the installed-tool registry or the task itself is cancelled.

```mermaid
flowchart TD
    Start["Start Tool Loop"] --> Sweep["Reap Orphaned Helpers"]
    Sweep --> Registry["Read Installed Tool Registry"]
    Registry -->|"Missing"| Stop["Stop And Remove Coordination State"]
    Registry -->|"Read Error"| RegistryWait["Wait 15 Seconds"]
    RegistryWait --> Registry
    Registry -->|"Present"| Busy{"Tool Busy?"}
    Busy -->|"Yes"| BusyWait["Wait 15 Seconds"]
    BusyWait --> Registry
    Busy -->|"No"| Resolve["Resolve Agent Identifier"]
    Resolve --> Publish["Publish Tool Connection"]
    Publish --> Save["Save Local Connection Record"]
    Save --> Cleanup["Reap Orphaned Helpers"]
    Cleanup --> Cadence{"Hourly Refresh Or Wake Signal?"}
    Cadence -->|"Hourly"| Registry
    Cadence -->|"Wake Signal"| Registry
```

## Registry Refresh And Stale State Protection

Before every resolution attempt, the task calls `InstalledToolsService::get_by_tool_agent_id`. This serves two purposes:

- An uninstall is noticed while the task is sleeping or retrying, so the manager does not continue operating on a removed tool.
- A reinstall or update can replace the in-memory record with a fresh record, including a changed command, installation mode, or tool metadata.

A registry read failure is treated as temporary. The loop logs the failure, waits 15 seconds, and retries rather than assuming that the tool was removed.

If the record exists but still has an empty tool type, the loop retains its current record and continues. The public entry points prevent new work for empty tool types, while the loop remains tolerant of a transient or incomplete registry state.

## Agent Identifier Resolution

A tool can provide command arguments for resolving its external agent identifier. The resolution path is:

1. If no identifier command arguments are configured, use an empty `agent_tool_id`.
2. Otherwise, pass the configured arguments and tool identifier to `ToolCommandParamsResolver`.
3. Resolve placeholders and construct the executable path through `DirectoryManager`.
4. Run the executable with the processed arguments.
5. Trim standard output and use the non-empty result as the resolved identifier.

The manager currently treats the command output as authoritative. The source includes a future validation note, so it does not independently verify the identifier's format or ownership.

```mermaid
sequenceDiagram
    participant AgentLoop as Tool Loop
    participant Resolver as Parameter Resolver
    participant Directory as Directory Manager
    participant Process as Agent Identifier Process
    participant Config as Configuration Service
    participant Publisher as Connection Publisher
    AgentLoop->>Resolver: Resolve command arguments
    Resolver-->>AgentLoop: Processed arguments
    AgentLoop->>Directory: Resolve executable path
    Directory-->>AgentLoop: Executable path
    AgentLoop->>Process: Execute with timeout
    Process-->>AgentLoop: Exit status and output
    AgentLoop->>Config: Read machine identifier
    Config-->>AgentLoop: Machine identifier
    AgentLoop->>Publisher: Publish machine, tool, and type
    Publisher-->>AgentLoop: Publish result
```

### Command Isolation And Timeout

The command is started with:

- No standard input.
- Piped standard output and standard error.
- `kill_on_drop` enabled on the child process.
- A 15-second timeout.

The implementation reads both output streams concurrently before waiting for the process. This avoids leaving a child blocked because one pipe is full. If the timeout expires, the manager invokes the platform process-tree killer in a blocking task and returns a timeout result to the retry logic.

A command can fail in several distinct ways:

- Parameter substitution fails.
- The executable cannot be spawned.
- The process exits unsuccessfully.
- The process succeeds with empty output.
- The process exceeds the timeout.

All of these cases trigger retry handling. Spawn failures and timeouts also trigger orphan cleanup.

## Retry And Degraded Operation

Normal retry cadence is 15 seconds. Consecutive identifier-resolution failures are counted per tool loop:

- The first five failures use the 15-second delay.
- The sixth failure logs that the tool connection is degraded.
- Later failures use a five-minute delay.
- A successful non-empty identifier resets the failure counter.

The degraded state is not terminal. The manager continues retrying so that a tool can recover after its service, node identity, or installation state becomes healthy. This prevents a hung identifier command from creating a tight loop while preserving eventual recovery.

Publication failures use the normal 15-second retry delay and do not enter the identifier-resolution degraded counter. A machine-identifier lookup failure is also retried at the normal cadence.

## Publishing And Local Persistence

After resolving the identifier, the manager obtains the machine identifier from `AgentConfigurationService`. It then calls `ToolConnectionMessagePublisher::publish` with:

- The machine identifier.
- The resolved `agent_tool_id`, which can be empty when no resolution command is configured.
- The installed tool's `tool_type`.

Only after the publish succeeds does it save a `ToolConnection` record through `ToolConnectionService`. The saved record contains the installed tool's stable agent identifier, the resolved external identifier, and `published: true`.

A local save failure is logged but does not cause an immediate retry. The message has already reached the backend, and the local record is not read by this processing loop. The next scheduled refresh provides another opportunity to persist the record.

## Refresh And Wake Semantics

After a successful publish and local-save attempt, the task waits for whichever occurs first:

- A one-hour refresh interval.
- A notification from `run_new_tool`.

The hourly refresh handles server-side re-keying, database replacement, and other changes that occur without a local installation event. The wake path handles immediate changes such as reinstalling a tool while its previous processing loop is still alive.

A wake signal does not directly publish the old in-memory record. It returns the loop to the registry-read phase, where the latest installed-tool record is adopted before identifier resolution.

## Tool Operation Coordination

`ToolOps::is_busy` is checked before identifier resolution. When a tool is being installed, updated, or otherwise held by another operation, the manager waits and retries instead of invoking the tool executable. This reduces conflicts with files, services, and processes that may be temporarily unavailable during a tool operation.

The manager is therefore a consumer of tool-operation state rather than the owner of that state. Installation and update workflows remain responsible for acquiring and releasing their operation guards.

## Orphaned Helper Cleanup

Some tool commands launch the `osqueryd` asset. The manager detects this by looking for the tool's asset-path placeholder in both identifier-command arguments and normal run-command arguments. For matching tools, it:

1. Resolves the tool-specific `osqueryd` asset path.
2. Runs the platform orphan reaper in a blocking task.
3. Limits one sweep to 30 seconds.
4. Logs failures or timeouts and continues processing.

Cleanup occurs before the first resolution attempt, after command failures and timeouts, and after a successful publication. Tools that do not reference the asset are unaffected.

## Failure Behavior

| Failure or condition | Behavior |
| --- | --- |
| No installed tools | Return successfully without spawning loops. |
| Empty tool type at entry | Log and skip publication. |
| Installed-tool registry read fails | Wait 15 seconds and retry. |
| Tool no longer exists | Exit the loop and remove coordination state. |
| Tool is busy | Wait 15 seconds before checking again. |
| Parameter resolution fails | Count an identifier failure and retry. |
| Identifier executable is missing or cannot start | Log, clean up helpers, and retry. |
| Identifier command times out | Kill its process tree, clean up helpers, and retry. |
| Identifier command exits unsuccessfully | Log output, clean up helpers, and retry. |
| Identifier command returns empty output | Clean up helpers and retry. |
| Machine identifier lookup fails | Wait 15 seconds and retry. |
| Connection publication fails | Wait 15 seconds and retry. |
| Local connection save fails after publish | Log the inconsistency and continue to the refresh wait. |
| Orphan sweep fails or times out | Log a warning and continue. |

## Concurrency And Invariants

The manager maintains several important invariants:

- There is no more than one active processing loop for a given `tool_id`.
- Every marked running tool has a corresponding wake handle while its loop is active.
- A reinstall request wakes the existing loop rather than spawning a duplicate loop.
- Registry state is refreshed before each resolution attempt.
- A successful backend publish precedes the local connection save.
- A timeout cannot leave the identifier command's process tree running intentionally.
- Loop cleanup removes only the coordination entries associated with that loop.

The task is detached with `tokio::spawn`, so callers receive the scheduling result rather than the eventual result of every retry cycle. Operational diagnosis is therefore performed through structured tracing logs emitted during registry reads, command execution, retries, publication, persistence, and cleanup.

## Configuration And Timing Constants

| Constant | Value | Purpose |
| --- | ---: | --- |
| Retry delay | 15 seconds | Normal retry cadence. |
| Identifier command timeout | 15 seconds | Maximum command execution time. |
| Fast retry limit | 5 failures | Number of normal retries before degraded back-off. |
| Degraded back-off | 300 seconds | Retry delay for sustained identifier failures. |
| Re-publish interval | 3600 seconds | Periodic identifier re-resolution and publication. |
| Orphan sweep timeout | 30 seconds | Maximum duration of one helper-process sweep. |
| Orphan target | `osqueryd` | Asset whose orphaned processes may be reaped. |

## Operational Observability

The manager uses structured tracing at the following decision points:

- Manager startup and empty-installation handling.
- Duplicate-loop suppression and immediate wake requests.
- Registry read failures and tool removal.
- Busy-tool deferral.
- Parameter resolution and identifier command execution.
- Command timeout, exit status, standard output, and standard error.
- Degraded identifier resolution.
- Machine-identifier lookup and publication failures.
- Successful publication and local persistence.
- Orphan cleanup failures and timeouts.

Useful diagnostic fields include `tool_id`, `tool_agent_id`, `command_path`, `agent_tool_id`, exit status, and consecutive failure count. Sensitive command arguments and command output should be handled according to the client logging policy when investigating production failures.

## Source Scope

This documentation describes the provided implementation of `ToolConnectionProcessingManager`, including its constructor, public entry points, spawned processing loop, command timeout helper, orphan cleanup, service-state check, and retry back-off behavior. The surrounding services are treated as integration boundaries: their detailed contracts belong to their respective implementations in OpenFrame OSS Library.
