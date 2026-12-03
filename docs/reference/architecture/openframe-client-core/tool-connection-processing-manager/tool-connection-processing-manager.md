# Tool Connection Processing Manager

The Tool Connection Processing Manager is a background coordination service in the OpenFrame client. It resolves the identity that a locally installed tool reports, publishes that identity together with the machine identity and tool type, and periodically repeats the operation so backend connection mappings remain current.

The implementation is supplied by the `openframe_agent_lib` artifact in OpenFrame OSS Library and runs as part of the client packaged by OpenFrame OSS Tenant. The authoritative implementation is [`tool_connection_processing_manager.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_connection_processing_manager.rs).

## Purpose and Scope

The manager exists at the boundary between installed-tool state and the OpenFrame control plane. Its responsibilities are to:

- Discover installed tools at startup.
- Start at most one connection-processing loop for each tool.
- Resolve a tool-specific `agent_tool_id` by executing the configured command.
- Support command-argument placeholders through `ToolCommandParamsResolver`.
- Publish a `ToolConnection` message containing the machine ID, resolved tool ID, and tool type.
- Persist the published connection through `ToolConnectionService`.
- Re-resolve and republish hourly, or immediately when a reinstall requests a wake-up.
- Stop processing when the installed-tool registry no longer contains the tool.
- Prevent command hangs and clean up orphaned helper processes.

The manager does not install, uninstall, or update tools. Those operations are handled by neighboring client services such as `ToolInstallationService`, `ToolUninstallService`, `ToolRunManager`, and `ToolOps`; this manager observes their results and coordinates connection publication.

## Position in the Client

The manager is part of the Rust client service layer in OpenFrame OSS Library. OpenFrame OSS Tenant consumes the library's `openframe_agent_lib` Cargo artifact at version `v0.0.5` and packages the client application that runs this service.

```mermaid
flowchart LR
    InstalledTools["Installed Tools Registry"] --> Manager["Tool Connection Processing Manager"]
    Resolver["Tool Command Params Resolver"] --> Manager
    Config["Agent Configuration Service"] --> Manager
    Ops["Tool Operations State"] --> Manager
    Manager --> Publisher["Tool Connection Message Publisher"]
    Manager --> ConnectionStore["Tool Connection Service"]
    Publisher --> ControlPlane["OpenFrame Control Plane"]
    Manager --> LocalProcess["Tool agentId Command"]
```

The manager is therefore a consumer of local client state and a producer of connection updates. The control-plane transport is encapsulated by `ToolConnectionMessagePublisher`; this file does not define the transport subject or wire protocol.

## Core Components

### `ToolConnectionProcessingManager`

`ToolConnectionProcessingManager` owns the dependencies required to process a tool and the shared coordination state used to prevent duplicate loops:

- `installed_tools_service`: reads the installed-tool registry.
- `params_processor`: resolves command arguments and tool executable paths.
- `tool_connection_publisher`: publishes connection messages.
- `config_service`: supplies the machine ID.
- `tool_connection_service`: saves the latest locally known connection.
- `tool_ops`: reports whether a tool is busy with another operation.
- `running_tools`: an asynchronous set of tool IDs currently being processed.
- `wake_signals`: a map from tool ID to `Notify`, allowing an existing loop to republish immediately.

The manager is cloneable. Its mutable coordination state is shared through `Arc`, `RwLock`, and per-tool `Notify` values.

### `new`

`new` receives the six service dependencies and initializes empty running-tool and wake-signal registries. It does not start work or inspect the installed-tool registry.

### `run`

`run` performs startup reconciliation:

1. Reads all installed tools.
2. Returns successfully when the registry is empty.
3. Skips tools whose `tool_type` is empty because the backend rejects such connection messages.
4. Atomically marks each eligible tool as running and registers its wake handle.
5. Starts processing for tools that are not already running.
6. Skips a tool when another invocation already owns its processing loop.

The actual long-lived work is spawned asynchronously by `process_tool`, so `run` schedules processing rather than waiting for every periodic loop to finish.

### `run_new_tool`

`run_new_tool` handles an installation or reinstall event for one `InstalledTool`:

- It ignores records without a `tool_type`.
- It starts a new loop when the tool is not currently processed.
- If a loop already exists, it calls that loop's `Notify` handle so the tool ID is resolved and published immediately instead of waiting for the hourly interval.
- It safely handles a race in which a loop is marked running while its wake handle is being registered.

This method is the fast path for newly installed or reinstalled tools.

## Processing Lifecycle

Each tool has one long-lived task. The task first sweeps orphaned helper processes when applicable, then repeatedly refreshes the installed-tool record, waits out conflicting operations, resolves the tool identity, publishes the connection, and waits for either a scheduled or requested republish.

```mermaid
flowchart TD
    Start["Start Tool Loop"] --> Sweep["Sweep Orphaned Helpers"]
    Sweep --> Registry["Read Installed Tool Record"]
    Registry --> Exists{"Tool Still Installed?"}
    Exists -->|"No"| Cleanup["Remove Running And Wake State"]
    Exists -->|"Read Error"| RegistryWait["Wait 15 Seconds"]
    RegistryWait --> Registry
    Exists -->|"Yes"| Busy{"Tool Operation Busy?"}
    Busy -->|"Yes"| BusyWait["Wait 15 Seconds"]
    BusyWait --> Registry
    Busy -->|"No"| Resolve["Resolve agent_tool_id"]
    Resolve --> Publish["Publish Tool Connection"]
    Publish --> Save["Save Local Connection Record"]
    Save --> Republish{"Hourly Timer Or Wake Signal"}
    Republish --> Registry
    Cleanup --> Finish["End"]
```

### Installed-Tool Refresh

Before every resolution attempt, the task calls `get_by_tool_agent_id`. This serves two purposes:

- An uninstall stops the loop instead of allowing a stale record to continue publishing.
- A reinstall or update replaces the task's local `InstalledTool` value with the fresh registry record when the replacement has a non-empty `tool_type`.

A registry read failure is treated as transient. The task logs a warning, waits `15` seconds, and retries.

### Busy-Tool Deferral

When `ToolOps` reports that the tool is busy, the manager defers identity resolution for `15` seconds. This avoids invoking a tool while installation, update, or another protected tool operation may be changing its executable or state. The loop returns to the registry check after the delay so an uninstall is noticed promptly.

## Agent ID Resolution

The manager resolves `agent_tool_id` in one of two ways:

1. If `tool_agent_id_command_args` is empty, it uses an empty string. This supports tools that do not expose a separate agent-ID command.
2. Otherwise, it resolves placeholders, computes the installed executable path, and executes the configured command with captured standard output and standard error.

The command output is trimmed and used as the `agent_tool_id` only when the process succeeds and produces non-empty output. The implementation currently does not independently validate that the returned value has the expected identity format.

```mermaid
sequenceDiagram
    participant AgentLoop as Tool Loop
    participant ParamSvc as Parameter Resolver
    participant ToolExec as Tool Executable
    participant ConfigSvc as Configuration Service
    participant PubSvc as Connection Publisher
    AgentLoop->>ParamSvc: Resolve command arguments
    ParamSvc-->>AgentLoop: Processed arguments
    AgentLoop->>ToolExec: Run agentId command
    ToolExec-->>AgentLoop: stdout, stderr, exit status
    AgentLoop->>ConfigSvc: Read machine ID
    ConfigSvc-->>AgentLoop: Machine ID
    AgentLoop->>PubSvc: Publish machine ID, agent tool ID, tool type
    PubSvc-->>AgentLoop: Publish result
```

### Command Safety and Timeout

The command runner:

- Uses Tokio's asynchronous process API.
- Provides no standard input.
- Captures standard output and standard error.
- Enables `kill_on_drop`.
- Attaches a `ProcessTree` to the child process.
- Waits at most `15` seconds.
- Kills the whole process tree after a timeout.
- Reads both output pipes before reaping the root process, reducing the risk of a reused process ID during cleanup.

A command failure, non-success exit status, empty output, argument-resolution error, or timeout causes a retry. The manager also invokes orphan cleanup after command failures and timeouts.

### Adaptive Retry Backoff

The normal retry delay is `15` seconds. Consecutive identity-resolution failures are counted per tool:

- The first five failures use the normal retry cadence.
- Starting with the sixth consecutive failure, the manager logs a degraded-state error.
- Later failures wait `300` seconds between attempts.
- A successful non-empty resolution resets the failure counter.

This prevents a hung or missing tool identity implementation from creating a tight retry loop while preserving eventual self-recovery.

## Connection Publication and Persistence

After identity resolution, the manager reads the machine ID from `AgentConfigurationService` and calls `ToolConnectionMessagePublisher.publish` with:

- The machine ID.
- The resolved `agent_tool_id`.
- The installed tool's `tool_type`.

If machine-ID lookup fails, the manager waits `15` seconds and retries. If publication fails, it also waits `15` seconds and retries without advancing to the republish wait.

After a successful publication, the manager saves this local record through `ToolConnectionService`:

- `tool_agent_id`: the stable local/server-side tool-agent identifier.
- `agent_tool_id`: the identity returned by the tool command.
- `published`: `true`.

Publication and persistence are intentionally not treated as one atomic operation. If publication succeeds but local saving fails, the manager logs the persistence error and continues on the normal republish cadence because the remote message has already been sent.

```mermaid
flowchart LR
    Identity["Resolved agent_tool_id"] --> Machine["Machine ID"]
    Type["Tool Type"] --> Message["Tool Connection Message"]
    Machine --> Message
    Identity --> Message
    Message --> Publish["Publish To Control Plane"]
    Publish --> Save["Save Local Connection Record"]
    Publish --> Retry["Retry After 15 Seconds On Failure"]
    Save --> Hourly["Wait Up To 1 Hour"]
```

## Scheduling and Wake-Up Behavior

A successful cycle waits for the first of two events:

- `3,600` seconds elapse, triggering periodic re-resolution and republishing.
- The per-tool `Notify` receives a wake-up from `run_new_tool`, triggering immediate re-resolution.

Periodic re-resolution is important because an agent identity can change after a server-side reinstall, tool re-key, or local database reset. The immediate path ensures a reinstall does not wait for the hourly timer.

## Orphaned Helper Cleanup

Some tools launch the `osqueryd` asset through the placeholder `${client.assetPath.osqueryd}`. For those tools, the manager calls `reap_orphaned_helpers`:

1. Detect whether the placeholder appears in either the identity-command arguments or normal run-command arguments.
2. Resolve the tool-specific `osqueryd` asset path.
3. Run the orphan sweep on a blocking worker.
4. Stop waiting after `30` seconds and continue processing.

The sweep is a no-op for tools that do not launch this asset. Cleanup failures and timeouts are warnings rather than fatal errors, so an orphaned helper cannot permanently wedge connection processing.

## Concurrency and Lifecycle Guarantees

The manager coordinates multiple callers through two shared structures:

- `running_tools` prevents two long-lived loops for the same `tool_id`.
- `wake_signals` stores the notification handle needed to nudge the existing loop.

`try_mark_running` acquires the running-tool write lock, checks for an existing entry, inserts the tool ID, creates a notification, and registers that notification before returning. This ordering ensures a racing `run_new_tool` can find the wake handle after it observes the tool as running.

When a task exits, it removes its wake entry before removing its running marker. This ordering prevents a successor loop from having its newly registered wake handle removed by the previous task's cleanup.

## Failure Handling Summary

| Failure or condition | Manager behavior |
| --- | --- |
| No installed tools | Log and return successfully |
| Empty `tool_type` | Skip publication for that tool |
| Tool is already running | Skip duplicate startup, or wake the existing loop for a new-tool request |
| Installed-tool registry read fails | Log, wait 15 seconds, retry |
| Tool is busy | Defer resolution for 15 seconds |
| Argument resolution fails | Count a resolution failure and retry with adaptive backoff |
| Executable is missing | Log a warning, attempt execution, then retry if it fails |
| agentId command times out | Kill the process tree, reap helpers, and retry |
| agentId command exits unsuccessfully | Log output, reap helpers, and retry |
| agentId output is empty | Reap helpers and retry |
| Machine ID lookup fails | Wait 15 seconds and retry |
| Message publication fails | Wait 15 seconds and retry |
| Local connection save fails after publication | Log the error and continue on the normal cadence |
| Tool is uninstalled | Stop the loop and clear coordination state |
| Orphan sweep fails or times out | Warn and continue |

## Configuration Constants

| Constant | Value | Role |
| --- | ---: | --- |
| `RETRY_DELAY_SECONDS` | 15 seconds | Standard retry and busy-tool delay |
| `AGENT_ID_COMMAND_TIMEOUT_SECONDS` | 15 seconds | Maximum identity-command runtime |
| `AGENT_ID_MAX_FAST_RETRIES` | 5 failures | Fast retries tolerated before degraded backoff |
| `AGENT_ID_DEGRADED_BACKOFF_SECONDS` | 300 seconds | Retry delay while identity resolution is degraded |
| `REPUBLISH_INTERVAL_SECONDS` | 3,600 seconds | Periodic re-resolution and publication interval |
| `ORPHAN_SWEEP_TIMEOUT_SECONDS` | 30 seconds | Maximum orphan-helper sweep duration |
| `OSQUERYD_ASSET_ID` | `osqueryd` | Asset recognized for orphan cleanup |

## Operational Observability

The implementation uses structured tracing at the `info`, `warn`, and `error` levels. Useful events include:

- Manager startup and empty-registry detection.
- Per-tool processing and duplicate-loop suppression.
- Registry read failures and uninstall detection.
- Busy-tool deferral.
- Command execution, output, failures, and timeouts.
- Degraded identity-resolution state.
- Publication and local-save outcomes.
- Immediate republish requests.
- Orphan-helper cleanup failures and timeouts.

A persistent degraded message indicates that the tool's identity command is repeatedly failing, commonly because the agent is hung or its node identity is unavailable. The loop continues retrying so that recovery does not require a client restart.

## Testing Boundary

The source file declares a colocated test module at `tool_connection_processing_manager_tests.rs`. The manager's externally relevant test surface should cover duplicate-loop prevention, wake-up behavior, registry removal, command timeout and process-tree cleanup, adaptive backoff, empty output, publication failures, and orphan-helper detection. The detailed test implementation is not included in the supplied component source.

## Dependency Summary

The module is implemented in the OpenFrame OSS Library and assembled into the OpenFrame client runtime through the following local service abstractions:

- `InstalledToolsService` supplies current `InstalledTool` records.
- `ToolCommandParamsResolver` resolves placeholders and executable paths.
- `AgentConfigurationService` supplies the machine ID.
- `ToolConnectionMessagePublisher` sends the connection message to the control plane.
- `ToolConnectionService` stores the last published connection locally.
- `ToolOps` protects resolution while tool operations are in progress.
- `DirectoryManager`, `ProcessTree`, and the platform orphan reaper provide process and filesystem integration.

Together, these dependencies make the manager a resilient reconciliation loop rather than a one-shot command runner: local tool state is repeatedly converted into a current remote connection mapping, with bounded retries, duplicate suppression, and cleanup around external processes.
