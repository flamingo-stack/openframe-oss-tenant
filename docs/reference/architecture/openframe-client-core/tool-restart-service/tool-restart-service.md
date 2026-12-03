# Tool Restart Service

The Tool Restart Service coordinates a safe restart of an installed OpenFrame tool. It is part of the Rust `openframe-client` implementation in the OpenFrame OSS Library and runs in this repository through the `openframe-client` client artifact. The service combines per-tool operation locking, installed-tool lookup, process or service termination, and supervised relaunch behavior.

The implementation is defined in [`tool_restart_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_restart_service.rs). This tenant consumes the library's `openframe_agent_lib` artifact at version `v0.0.5`.

## Purpose And Scope

A restart is a coordinated stop-and-start operation rather than a simple process launch. The Tool Restart Service:

- Finds a tool by its tool-agent identifier.
- Rejects concurrent restart work for the same tool when an operation lock is already held.
- Marks the operation as busy while the restart is in progress.
- Applies a hard timeout to prevent a wedged operating-system call from holding the lock indefinitely.
- Converts panics into errors rather than allowing them to escape the restart boundary.
- Stops the installed tool before starting it again.
- Starts service-based installations explicitly.
- Hands non-service installations back to the tool run manager for supervised relaunch.
- Ensures the operation guard is released when the operation returns, panics, or is cancelled.

The service does not install, update, or register tools. It operates on the installed-tool registry and delegates platform-specific lifecycle work to the tool kill service and the tool run manager.

## Architectural Position

The service belongs to the `openframe-client` service layer. It is supplied with collaborators at construction time, which keeps restart orchestration separate from persistence, operating-system integration, and process supervision.

```mermaid
flowchart LR
    Requester["Restart Requester"] --> RestartService["Tool Restart Service"]
    RestartService --> ToolOps["Tool Operations Lock"]
    RestartService --> InstalledTools["Installed Tools Service"]
    RestartService --> KillService["Tool Kill Service"]
    RestartService --> RunManager["Tool Run Manager"]
    KillService --> ServiceManager["Operating System Service"]
    KillService --> Processes["Tool Processes"]
    RunManager --> Processes
```

### Dependency Responsibilities

| Collaborator | Responsibility In The Restart Flow |
| --- | --- |
| `ToolOps` | Provides the per-tool lock and marks the operation busy. |
| `InstalledToolsService` | Resolves the persisted `InstalledTool` record from a tool-agent identifier. |
| `ToolKillService` | Stops installed tools, kills detached children where applicable, and starts service installations. |
| `ToolRunManager` | Relaunches non-service tools under normal supervision. |
| `TOOL_RESTART_TIMEOUT_SECS` | Defines the maximum duration allowed for the guarded restart operation. |

The surrounding client also contains related tool lifecycle services, including tool installation, uninstallation, connection processing, and tool operations. Those services are separate responsibilities; this module only coordinates a restart once a tool identity is known.

## Core Types And Construction

### `RestartOutcome`

`RestartOutcome` describes the normal, non-error result of a guarded restart:

| Variant | Meaning |
| --- | --- |
| `Restarted` | The tool was found, stopped, and a restart was triggered successfully. |
| `NotInstalled` | No installed-tool record exists for the supplied tool-agent identifier. |
| `Busy` | Another operation already holds the tool's operation lock. |

Operational failures, timeouts, and panics are returned as `anyhow::Result` errors rather than as `RestartOutcome` variants.

### `ToolRestartService`

`ToolRestartService` is cloneable and stores four collaborators:

```rust
pub struct ToolRestartService {
    installed_tools_service: InstalledToolsService,
    tool_kill_service: ToolKillService,
    tool_run_manager: ToolRunManager,
    tool_ops: ToolOps,
}
```

The constructor accepts each dependency explicitly:

```rust
pub fn new(
    installed_tools_service: InstalledToolsService,
    tool_kill_service: ToolKillService,
    tool_run_manager: ToolRunManager,
    tool_ops: ToolOps,
) -> Self
```

This construction pattern makes the lifecycle policy visible and allows the service to share the same tool registry, kill implementation, supervision manager, and operation state used by the rest of the client.

## Guarded Restart Flow

The public operation is `restart_guarded(tool_agent_id)`. It is asynchronous and returns `Result<RestartOutcome>`.

```mermaid
flowchart TD
    Start["Receive Tool-Agent Identifier"] --> Lock{"Acquire Tool Lock?"}
    Lock -->|"No"| Busy["Return Busy"]
    Lock -->|"Yes"| Mark["Mark Operation Busy"]
    Mark --> Timeout["Run Restart Under Hard Timeout"]
    Timeout --> Panic{"Panicked?"}
    Panic -->|"Yes"| Error["Return Restart Error"]
    Panic -->|"No"| TimedOut{"Timed Out?"}
    TimedOut -->|"Yes"| Error
    TimedOut -->|"No"| Lookup["Look Up Installed Tool"]
    Lookup --> Found{"Installed Record Exists?"}
    Found -->|"No"| Missing["Return Not Installed"]
    Found -->|"Yes"| Stop["Stop Tool"]
    Stop --> StopOk{"Stop Succeeded?"}
    StopOk -->|"No"| Recovery["Attempt Service Recovery, Then Return Error"]
    StopOk -->|"Yes"| Kind{"Service Installation?"}
    Kind -->|"Yes"| StartService["Start Service Explicitly"]
    Kind -->|"No"| Supervise["Ask Run Manager To Relaunch"]
    StartService --> Success["Return Restarted"]
    Supervise --> Success
```

### Lock Acquisition And Busy State

`restart_guarded` first calls `ToolOps::try_lock` with the tool-agent identifier. If acquisition fails, the method immediately returns `Ok(RestartOutcome::Busy)` and does not stop or alter the tool.

When the lock is acquired, the returned operation guard is marked busy. The guard remains in scope across the complete restart operation. This ensures that another tool operation cannot interleave with the stop and start sequence for the same tool.

The implementation comment specifies that the updating or busy flag is cleared exactly once on normal return, panic, or cancellation. The lock is held until that cleanup occurs.

### Timeout And Panic Boundary

The restart is wrapped in two safety boundaries:

1. `tokio::time::timeout` limits the operation to `TOOL_RESTART_TIMEOUT_SECS`.
2. `AssertUnwindSafe(...).catch_unwind()` converts a panic into an error result.

A timeout returns an error stating that the restart exceeded the configured number of seconds. A panic returns an error stating that the restart panicked. A timeout can leave the tool stopped; the implementation explicitly relies on later self-healing or server-sent restart processing to recover it.

### Installed-Tool Lookup

After the guard is established, the service calls `InstalledToolsService::get_by_tool_agent_id`.

- If the lookup returns no record, the service logs that the tool is absent from the registry and returns `NotInstalled`.
- If a record is found, the service passes the complete `InstalledTool` value to the internal restart operation.
- Lookup failures are propagated as errors.

The lookup occurs after lock acquisition so that the restart decision and subsequent lifecycle operation share the same per-tool coordination boundary.

## Installation-Specific Restart Behavior

The internal restart operation first calls `ToolKillService::stop_installed_tool(tool, false)`. The boolean argument selects the normal restart stop behavior used by the client.

```mermaid
flowchart LR
    Tool["Installed Tool"] --> Stop["Stop Installed Tool"]
    Stop --> ServiceCheck{"Installation Is A Service?"}
    ServiceCheck -->|"Yes"| ExplicitStart["Start OS Service"]
    ServiceCheck -->|"No"| ManagedStart["Run New Tool Through Supervisor"]
    ExplicitStart --> Running["Restart Triggered"]
    ManagedStart --> Running
```

### Service Installation

For `Installation::Service`, stopping is expected to stop the operating-system service and kill detached children associated with the tool. Once the stop succeeds, the service calls `start_service_tool` explicitly because service installations are not supervised by `ToolRunManager`.

If stopping a service fails, the implementation makes a best-effort recovery attempt by starting the service again. This protects against a failed stop that may have left the service's restart actions disabled. The recovery error is logged as a warning, while the original stop error remains the operation's failure.

If the stop succeeds but the explicit service start fails, the start error is returned with service-specific context.

### Non-Service Installation

For all other installation kinds, the service does not launch the process directly. It calls `ToolRunManager::run_new_tool` with a clone of the installed-tool record. The run manager is responsible for restoring supervision and relaunching the tool according to the normal client lifecycle policy.

If supervision cannot be established, the error includes the tool-agent identifier and is returned to the caller.

## Error And Recovery Semantics

The following table summarizes the observable outcomes:

| Situation | Result | Recovery Or Follow-Up |
| --- | --- | --- |
| Lock is already held | `Ok(Busy)` | Caller can retry after the current operation completes. |
| Tool is absent from the registry | `Ok(NotInstalled)` | No lifecycle action is taken. |
| Tool lookup fails | Error | Caller receives the persistence or lookup failure. |
| Stop fails for a service | Error after best-effort service start | Warning is logged if recovery start also fails. |
| Stop times out | Error | The tool may remain stopped; self-heal or a later restart request may recover it. |
| Restart panics | Error | Panic is contained by the guarded boundary. |
| Service start fails | Error | The service may remain stopped and requires later recovery. |
| Supervised relaunch fails | Error | The run manager's normal recovery mechanisms can be invoked by the surrounding client. |

Errors are enriched with operation context using `anyhow::Context`, including the tool-agent identifier and, for service starts, the operating-system service name.

## State And Concurrency Model

The service is asynchronous and designed for concurrent client activity, but restart work for an individual tool is serialized by `ToolOps`. The guard covers both the stop and start phases, not merely the lookup or process termination call.

```mermaid
sequenceDiagram
    participant Caller as Restart Caller
    participant Restart as Tool Restart Service
    participant Ops as Tool Operations
    participant Registry as Installed Tools Service
    participant Kill as Tool Kill Service
    participant Runner as Tool Run Manager

    Caller->>Restart: restart_guarded(tool-agent-id)
    Restart->>Ops: try_lock(tool-agent-id)
    Ops-->>Restart: operation guard
    Restart->>Ops: mark busy
    Restart->>Registry: get_by_tool_agent_id(tool-agent-id)
    Registry-->>Restart: installed tool or none
    alt no installed record
        Restart-->>Caller: NotInstalled
    else installed record
        Restart->>Kill: stop_installed_tool(tool, false)
        alt service installation
            Restart->>Kill: start_service_tool(tool, service-name)
        else supervised installation
            Restart->>Runner: run_new_tool(tool)
        end
        Restart-->>Caller: Restarted
    end
```

The timeout and unwind boundary surrounds the inner restart operation while the guard remains held. This is important for correctness: cancellation, timeout, or panic must not leave the busy state or lock permanently retained.

## Logging And Diagnostics

The module emits informational logs for the main lifecycle milestones:

- A missing registry entry is logged as an informational event.
- The stop phase is logged with the tool-agent identifier.
- Service starts include the service name.
- Successful restart triggering is logged with the tool-agent identifier.

A failed recovery start after a failed service stop is logged as a warning. The error returned to callers remains the failure from the stop operation, preserving the primary cause.

## Operational Considerations

### Restart May Be Disruptive

The stop occurs before the relaunch path is selected. Callers should expect a short availability gap and should not treat `Restarted` as proof that the tool has completed all post-start initialization; it means the restart was triggered successfully through the selected lifecycle mechanism.

### Timeout Is A Safety Cap

The timeout prevents a blocked operating-system call from freezing callers such as mesh self-healing. It is not a rollback mechanism. If the operation exceeds the cap, the tool can remain stopped and must be recovered by a later lifecycle cycle or restart request.

### Service And Supervised Tools Differ

Service installations are restarted directly through the operating-system service adapter. Non-service installations return to the run manager, preserving the client's supervision and relaunch policy. Any troubleshooting should therefore inspect the service manager for service installations and the run manager's process state for other installations.

### Lock Contention Is Normal

`Busy` is a normal control-flow outcome, not an internal failure. It indicates that another operation currently owns the tool's operation lock, such as installation, update, stop, or another restart-related action.

## Related Responsibilities In The Client

The Tool Restart Service relies on adjacent `openframe-client` responsibilities without duplicating them:

- Installed-tool persistence is owned by the installed-tools service.
- Process and service termination is owned by the tool kill service.
- Relaunch and supervision are owned by the tool run manager.
- Operation serialization and busy tracking are owned by tool operations.
- Restart-triggering command handling is part of the listener and service orchestration layers.

These responsibilities are represented as sibling modules in the supplied module tree. Their implementation details should remain in their respective module documentation rather than being repeated here.

## Source Reference

- [Tool Restart Service source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_restart_service.rs)
