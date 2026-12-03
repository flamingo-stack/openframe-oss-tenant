# Services Tool Connection Processing Manager

The Services Tool Connection Processing Manager maintains the relationship between an installed endpoint tool and its backend-visible agent identity. It runs in the OpenFrame client process, resolves the tool-specific identity when necessary, publishes a connection message, persists the last published mapping, and periodically repeats the operation so that server-side re-keying can converge.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is used by this repository's OpenFrame client. The source file is [tool_connection_processing_manager.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_connection_processing_manager.rs).

## Purpose and Scope

The manager addresses a distinction between two identities:

- `tool_agent_id` identifies the installed tool record known to the client.
- `agent_tool_id` identifies the tool instance returned by the tool's configured identity command, or an empty string when no identity command is configured.

After resolving those values, the manager publishes the machine identity, resolved tool identity, and tool type through the tool-connection message publisher. It also stores the successful mapping in the local tool-connection service.

The manager is deliberately long-lived. A successful connection is republished every hour, while transient failures are retried after 15 seconds. A newly installed or reinstalled tool can also request an immediate re-resolution without creating a second processing loop.

## Architectural Position

The manager sits between local tool state and the messaging layer. It depends on services that provide installed-tool records, placeholder expansion, machine configuration, local connection persistence, operation-state checks, and NATS-backed publication.

```mermaid
flowchart LR
    InstalledTools["Installed tools registry"] --> Manager["Tool Connection Processing Manager"]
    Params["Tool command parameter resolver"] --> Manager
    Ops["Tool operation state"] --> Manager
    Config["Agent configuration service"] --> Manager
    Manager --> Publisher["Tool connection message publisher"]
    Manager --> ConnectionStore["Tool connection service"]
    Publisher --> Nats["NATS message publisher"]
    Manager --> ProcessTree["Process tree and orphan reaper"]
    Manager --> ToolExecutable["Installed tool executable"]
```

The implementation is part of the client-side service layer rather than the API or gateway layer. The backend receives the resulting connection message through the client messaging infrastructure; this module does not define an HTTP endpoint or a gateway route.

## Main Components

### ToolConnectionProcessingManager

`ToolConnectionProcessingManager` owns the lifecycle of connection-processing loops. Its state contains:

- `InstalledToolsService` for reading the installed-tool registry.
- `ToolCommandParamsResolver` for resolving command arguments and locating executables.
- `ToolConnectionMessagePublisher` for publishing connection messages.
- `AgentConfigurationService` for obtaining the machine ID.
- `ToolConnectionService` for saving the local connection record.
- `ToolOps` for deferring identity resolution while a tool is busy.
- `running_tools`, a shared set that prevents duplicate loops per `tool_id`.
- `wake_signals`, a per-tool `Notify` handle used to trigger immediate republishing.

### Installed Tool Model

The manager consumes `InstalledTool` records. The fields most relevant to this module are:

| Field | Role |
| --- | --- |
| `tool_agent_id` | Stable local record key and lookup key during retries. |
| `tool_id` | Per-tool loop and wake-signal key. |
| `tool_type` | Backend-facing tool type. An empty value causes processing to be skipped. |
| `tool_agent_id_command_args` | Arguments for the command that resolves `agent_tool_id`. |
| `run_command_args` | Tool run arguments, also inspected for helper-asset usage. |
| `installation` | Provides the executable path and service metadata. |

### Tool Command Parameter Resolver

The resolver expands placeholders in `tool_agent_id_command_args`. The manager passes the tool's `tool_agent_id` and then uses the resolved arguments to invoke the installed executable. The resolver's directory manager also supplies the executable and helper-asset paths.

### Tool Connection Message Publisher

The publisher sends the connection payload through the client's NATS messaging abstraction. The manager treats publication as the externally meaningful operation: persistence is attempted afterward and does not invalidate an already published message.

### Tool Connection Service

The local connection service stores a `ToolConnection` record containing `tool_agent_id`, `agent_tool_id`, and a `published` flag. This record is informational for this manager's flow; a save failure is logged and the periodic cycle continues.

### Tool Operations

`ToolOps` reports whether a tool is currently busy, such as during installation or update. A busy tool is not queried for its identity. The manager waits for the normal retry interval and rechecks the installed-tool registry before attempting again.

## Public Operations

### `new`

`new` assembles the manager's dependencies and initializes empty running-loop and wake-signal maps. It does not inspect the installed-tool registry or start background work.

### `run`

`run` performs startup processing for every currently installed tool:

1. Read all installed tools.
2. Return successfully when the registry is empty.
3. Skip records with an empty `tool_type` because the backend rejects those messages.
4. Atomically reserve a processing loop with `try_mark_running`.
5. Start processing for each tool that was successfully reserved.
6. Skip tools that already have a loop.

The method returns after the processing tasks have been spawned. The per-tool loops continue asynchronously.

### `run_new_tool`

`run_new_tool` handles an installation or reinstall event. It skips an empty `tool_type`, starts a loop for a tool that is not already running, or wakes the existing loop when the tool is already being processed. Waking is important after a reinstall because the tool's identity may have changed and waiting for the hourly interval would delay convergence.

### `run_agent_id_command`

The private command runner starts the installed executable with piped standard output and standard error. It reads both pipes before waiting for the child process, preventing pipe-buffer deadlocks. A 15-second timeout applies to the complete operation. On timeout, the attached process tree is killed and the caller receives `None` as the timeout result.

### `reap_orphaned_helpers`

The helper examines both identity-command and run-command arguments for the `${client.assetPath.osqueryd}` placeholder. If the tool launches that asset, it runs an orphan sweep against the resolved asset path. The sweep is isolated in a blocking task and capped at 30 seconds so a stuck process snapshot cannot wedge connection processing.

## Processing Lifecycle

```mermaid
flowchart TD
    Start["Start processing"] --> Registry["Read installed-tool registry"]
    Registry --> Present{{"Tool still installed?"}}
    Present -->|"No"| Stop["Stop loop"]
    Present -->|"Read error"| RegistryRetry["Wait 15 seconds"]
    RegistryRetry --> Registry
    Present -->|"Yes"| Busy{{"Tool operation busy?"}}
    Busy -->|"Yes"| BusyWait["Wait 15 seconds"]
    BusyWait --> Registry
    Busy -->|"No"| ResolveArgs["Resolve identity-command arguments"]
    ResolveArgs --> IdentityCommand{{"Identity command configured?"}}
    IdentityCommand -->|"No"| EmptyId["Use empty agent_tool_id"]
    IdentityCommand -->|"Yes"| Execute["Execute command with 15-second timeout"]
    Execute --> CommandResult{{"Successful non-empty output?"}}
    CommandResult -->|"No"| FailureBackoff["Reap helpers and back off"]
    FailureBackoff --> Registry
    CommandResult -->|"Yes"| Resolved["Trim command output"]
    EmptyId --> Machine["Read machine ID"]
    Resolved --> Machine
    Machine --> MachineResult{{"Machine ID available?"}}
    MachineResult -->|"No"| MachineWait["Wait 15 seconds"]
    MachineWait --> Registry
    MachineResult -->|"Yes"| Publish["Publish tool connection"]
    Publish --> PublishResult{{"Publish succeeded?"}}
    PublishResult -->|"No"| PublishWait["Wait 15 seconds"]
    PublishWait --> Registry
    PublishResult -->|"Yes"| Save["Save local connection record"]
    Save --> Reap["Reap helper processes when applicable"]
    Reap --> Wait["Wait one hour or until woken"]
    Wait --> Registry
```

## Identity Resolution

The identity command is optional:

- When `tool_agent_id_command_args` is empty, the manager uses an empty `agent_tool_id` and proceeds to publication.
- Otherwise, placeholders are resolved before execution.
- The executable path is derived from the installed tool's `tool_agent_id` and installation metadata.
- Standard output is trimmed and used as the resolved identity only when the process exits successfully and produces non-empty output.
- Non-zero exit status, empty output, argument-resolution failure, spawn failure, and timeout all follow the retry path.

The implementation does not validate the semantic format of the command output. The source contains a follow-up note indicating that identity verification could be added later.

## Retry and Degraded Behavior

Normal retry behavior uses a 15-second delay for registry read failures, busy tools, machine-ID failures, publish failures, and identity-resolution failures. Identity-resolution failures have an additional degraded mode:

1. The first five consecutive failures use the normal 15-second cadence.
2. The sixth consecutive failure logs that the connection is degraded.
3. Subsequent failures use a five-minute delay.
4. The loop continues retrying, allowing recovery after a repaired or reinstalled agent.
5. A successful non-empty identity resets the consecutive-failure counter.

This prevents a hung identity command from producing an effectively tight retry loop while preserving self-recovery.

## Concurrency and Reinstallation Behavior

The manager has two protections against duplicate work:

- `running_tools` ensures only one background loop exists for a given `tool_id`.
- `wake_signals` lets an installation event notify the existing loop immediately.

Reservation and wake-handle registration occur under the same state transition. This means a concurrent `run_new_tool` call can find the wake handle after the tool has been marked as running. When the loop exits, it removes its wake entry before removing the running marker, preventing an exiting loop from deleting a successor loop's newly registered wake handle.

Each iteration refreshes the installed-tool record by `tool_agent_id`. This allows an update or reinstall to replace stale configuration while retries are in progress. If the record disappears, the loop stops. If the registry cannot be read, the manager waits and retries instead of treating the failed read as an uninstall.

## Publication and Persistence Flow

```mermaid
sequenceDiagram
    participant Proc as "Processing loop"
    participant Config as "Agent configuration"
    participant Publisher as "Connection publisher"
    participant Nats as "NATS publisher"
    participant Store as "Connection service"
    Proc->>Config: Get machine ID
    Config-->>Proc: Machine ID or error
    Proc->>Publisher: Publish machine ID, agent tool ID, tool type
    Publisher->>Nats: Send connection message
    Nats-->>Publisher: Publish result
    Publisher-->>Proc: Success or failure
    Proc->>Store: Save published connection mapping
    Store-->>Proc: Save result
    Proc->>Proc: Wait one hour or immediate wake signal
```

Publication must succeed before the local mapping is saved. If publication succeeds but saving fails, the manager logs the inconsistency and continues to the normal republish wait. Because the message has already reached the publisher, it does not immediately publish again solely because local persistence failed.

## Process Safety

Identity commands are external processes and are handled defensively:

- Standard input is disconnected.
- Standard output and error are collected asynchronously.
- The process is configured to be killed when dropped.
- The process tree is attached so a timeout can terminate descendants as well as the root process.
- The timeout result is distinguishable from an ordinary command failure.
- For Windows service installations, a timeout log may include whether the associated service is running.
- Helper processes associated with `osqueryd` are swept after failures and after successful publication when the tool's arguments reference that asset.

## State and Timing Reference

| Constant | Value | Meaning |
| --- | ---: | --- |
| `RETRY_DELAY_SECONDS` | 15 seconds | Normal retry and busy-tool delay. |
| `AGENT_ID_COMMAND_TIMEOUT_SECONDS` | 15 seconds | Maximum identity-command duration. |
| `AGENT_ID_MAX_FAST_RETRIES` | 5 failures | Fast retries before degraded mode. |
| `AGENT_ID_DEGRADED_BACKOFF_SECONDS` | 300 seconds | Degraded identity-resolution delay. |
| `REPUBLISH_INTERVAL_SECONDS` | 3600 seconds | Periodic re-resolution and republish interval. |
| `ORPHAN_SWEEP_TIMEOUT_SECONDS` | 30 seconds | Maximum helper-process sweep duration. |

## Operational Outcomes

### No Installed Tools

The startup operation logs that there is nothing to process and returns successfully. No background loop is created.

### Invalid Tool Type

A tool with an empty `tool_type` is skipped. This avoids publishing a message that the backend would reject.

### Tool Removed During Retry

The next registry check detects that the record no longer exists, logs the condition, and exits the loop. Cleanup removes the wake handle and running marker.

### Tool Updated While Processing

The loop waits while `ToolOps` reports the tool as busy. On the next iteration it refreshes the installed record, so an updated executable path or identity-command configuration can take effect.

### Identity Command Timeout

The process tree is killed, applicable helper processes are reaped, and the manager retries. After sustained failures it enters degraded backoff and continues attempting recovery.

### Publish Failure

The local connection record is not saved. The manager waits 15 seconds and retries the full cycle, including machine-ID retrieval and identity resolution.

### Local Save Failure After Publish

The manager logs that publication succeeded but local persistence failed. It does not discard the published message and resumes the normal hourly cadence.

## Boundaries and Non-Responsibilities

This module does not install, uninstall, update, or execute the tool's normal workload. It only invokes the configured identity command and performs helper cleanup required around that command. Installation and update orchestration remain in their respective client services. Likewise, message transport details are delegated to the connection publisher and its NATS dependency.

The manager also does not own the canonical installed-tool registry. It reads and refreshes records through `InstalledToolsService`, which allows lifecycle changes elsewhere in the client to be observed safely.

## Source and Version Context

The documented implementation comes from OpenFrame OSS Library source revision `7a569d782b661df3a80986fb78063b66ec1c244b`. This repository consumes the corresponding OpenFrame client library family at the pinned library release described by the repository ecosystem metadata. The source link above is the authoritative implementation reference for the types and behavior described here.
