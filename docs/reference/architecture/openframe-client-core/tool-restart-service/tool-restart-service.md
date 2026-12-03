# Tool Restart Service

The Tool Restart Service coordinates a safe restart of an installed OpenFrame tool. It serializes the operation per tool, marks the tool as busy while the restart is in progress, stops the existing installation, and starts it again using the correct lifecycle mechanism for the installation type.

The module is implemented in the OpenFrame OSS Library and consumed by this repository's OpenFrame client. Its source is [`tool_restart_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_restart_service.rs).

## Purpose and Scope

The Tool Restart Service provides one guarded restart operation identified by a tool agent ID:

- It finds the tool in the installed-tool registry.
- It prevents overlapping operations for the same tool.
- It bounds the duration of the stop-and-start operation.
- It converts panics from the restart body into ordinary errors.
- It restarts service installations through the operating-system service manager.
- It asks the tool run manager to relaunch non-service installations.
- It reports whether the tool was restarted, was not installed, or was already busy.

The service does not implement tool installation, update orchestration, or process supervision itself. It delegates those responsibilities to the installed-tools registry, tool kill service, tool run manager, and tool-operation coordinator.

## Module Context

This module belongs to the Rust OpenFrame client core supplied by the `openframe_agent_lib` artifact. The tenant consumes the related OpenFrame OSS Library client implementation at the pinned Cargo version recorded for this repository. At runtime, the service is part of the client-side lifecycle that responds to operational events such as self-healing or restart requests.

The restart operation is deliberately narrow: it receives a tool agent ID and uses the persisted installation record to determine how the tool must be restarted. No HTTP endpoint or public route is defined by this module.

## Architecture Overview

```mermaid
flowchart LR
    Requester["Restart requester"] --> RestartService["Tool Restart Service"]
    RestartService --> ToolOps["Tool operation lock"]
    RestartService --> Registry["Installed tools service"]
    RestartService --> KillService["Tool kill service"]
    RestartService --> RunManager["Tool run manager"]
    KillService --> ServiceManager["Operating system service manager"]
    RunManager --> SupervisedProcess["Supervised tool process"]
```

### Component Responsibilities

| Component | Responsibility in a Restart |
| --- | --- |
| `ToolRestartService` | Coordinates the complete guarded restart and selects the restart path. |
| `ToolOps` | Acquires the per-tool operation lock and marks the operation as busy. |
| `InstalledToolsService` | Looks up the persisted `InstalledTool` record by tool agent ID. |
| `ToolKillService` | Stops installed tools and starts service-based tools. |
| `ToolRunManager` | Relaunches non-service tools that are supervised by the client. |
| `TOOL_RESTART_TIMEOUT_SECS` | Supplies the hard upper bound for the guarded restart. |

The supporting component definitions are supplied by the same OpenFrame client library. The Tool Restart Service depends on their behavior but does not own their persistence, process discovery, service-manager integration, or supervision loops.

## Core Types and Operations

### `RestartOutcome`

`RestartOutcome` describes the normal, non-error result of a guarded restart:

| Variant | Meaning |
| --- | --- |
| `Restarted` | The installed tool was stopped and a restart was triggered successfully. |
| `NotInstalled` | No installed-tool record exists for the supplied tool agent ID. |
| `Busy` | Another tool operation already holds the lock for that tool. |

Timeouts, panics, lookup failures, stop failures, and start failures are returned as errors rather than as `RestartOutcome` variants.

### `ToolRestartService`

`ToolRestartService` is cloneable and stores four collaborators:

- `installed_tools_service: InstalledToolsService`
- `tool_kill_service: ToolKillService`
- `tool_run_manager: ToolRunManager`
- `tool_ops: ToolOps`

The constructor, `new`, receives those collaborators and stores them without adding additional configuration or global state. This makes the service suitable for dependency injection and allows its lifecycle dependencies to be shared with other client services.

### `restart_guarded`

`restart_guarded` is the public asynchronous entry point. Its guard covers both the operation lock and the busy state. The guard remains held until the restart completes, times out, panics, or is cancelled.

Its behavior is:

1. Call `ToolOps::try_lock` with the tool agent ID.
2. Return `RestartOutcome::Busy` immediately if the lock cannot be acquired.
3. Mark the acquired operation as busy.
4. Run the restart body under the configured timeout.
5. Catch a panic from the restart body and return an error.
6. Allow the operation guard to clear the busy state exactly once as it leaves the function.

The timeout is important because a blocked operating-system call must not hold the operation state indefinitely. If the timeout expires, the result is an error. The implementation explicitly notes that the tool may remain stopped in this case; later self-healing or a server-sent restart can recover it.

## Restart Lifecycle

```mermaid
flowchart TD
    Start["Receive tool agent ID"] --> Lock["Try to acquire tool lock"]
    Lock -->|"Lock unavailable"| Busy["Return Busy"]
    Lock -->|"Lock acquired"| Mark["Mark operation busy"]
    Mark --> Deadline["Run restart under timeout"]
    Deadline --> Lookup["Look up installed tool"]
    Lookup -->|"No record"| Missing["Return NotInstalled"]
    Lookup -->|"Record found"| Stop["Stop installed tool"]
    Stop -->|"Stop fails"| RecoverService["Attempt service recovery when applicable"]
    RecoverService --> StopError["Return stop error"]
    Stop -->|"Stop succeeds"| Kind{"Service installation?"}
    Kind -->|"Yes"| StartService["Start operating-system service"]
    Kind -->|"No"| Relaunch["Ask run manager to relaunch tool"]
    StartService --> Success["Return Restarted"]
    Relaunch --> Success
    Deadline -->|"Timeout"| Timeout["Return timeout error"]
    Deadline -->|"Panic"| Panic["Return panic error"]
```

### Lookup and Missing Tools

The private restart path first calls `InstalledToolsService::get_by_tool_agent_id`. If the registry returns no record, the service logs that the tool is not present and returns `NotInstalled`. This is a normal result rather than a failure because there is no installation to restart.

If a record is found, the service passes the complete `InstalledTool` value to the stop and restart logic. This preserves installation metadata, including the installation kind and, for service installations, the service name.

### Stop Phase

The service calls `ToolKillService::stop_installed_tool` with the tool record and a `false` flag for the stop mode used by this restart path.

If stopping fails, the service adds tool-specific context to the error. For a service installation, it also makes a best-effort attempt to start the service again. This compensates for a failed stop that may have left service restart actions disabled or the service in a stopped state. A failure in that recovery attempt is logged as a warning, while the original stop error remains the operation's result.

### Start Phase for Service Installations

For `Installation::Service`, the service explicitly calls `ToolKillService::start_service_tool` with the recorded service name. Service installations are not supervised by `ToolRunManager`, so they must be started through the service-management path after the stop completes.

A failure to start the service is returned with context containing the service name.

### Start Phase for Non-Service Installations

For all other installation kinds, the service calls `ToolRunManager::run_new_tool` with a clone of the installed-tool record. The run manager owns supervision and relaunch behavior for these tools, so the restart service does not spawn or monitor the process directly.

A failure to establish supervision is returned with context containing the tool agent ID.

## Concurrency and Safety

### Per-Tool Serialization

`ToolOps::try_lock` provides the first safety boundary. A restart does not wait for another operation to finish; it returns `Busy` when the tool is already locked. This avoids stacking restart, installation, update, or stop operations for the same tool.

The returned operation guard is immediately marked busy. The guard is intentionally kept in scope for the whole asynchronous restart, including timeout and panic handling. Consequently, callers cannot observe the tool as available while the restart operation still owns its lifecycle state.

### Timeout Protection

The restart body is wrapped with `tokio::time::timeout` using `TOOL_RESTART_TIMEOUT_SECS`. The source does not hard-code the duration in this service; the shared service-stop configuration supplies it.

The timeout protects the caller from a wedged operating-system operation, but it cannot guarantee that an external process has reached a particular state at the instant the timeout returns. The documented recovery model is that self-healing or a later server-sent restart can retry recovery if the tool was left stopped.

### Panic and Cancellation Handling

The restart future is wrapped in `AssertUnwindSafe` and `catch_unwind`. A panic becomes an error with the tool agent ID in its message instead of unwinding through the client service layer.

The operation guard is also designed to clean up on cancellation. Whether the body completes normally, times out, panics, or the task is cancelled, the busy flag is cleared once the guard is dropped.

## Error Behavior

The service distinguishes normal outcomes from operational errors:

| Situation | Result |
| --- | --- |
| Another operation owns the tool lock | `Ok(RestartOutcome::Busy)` |
| Tool agent ID is absent from the registry | `Ok(RestartOutcome::NotInstalled)` |
| Tool stops and restart is triggered | `Ok(RestartOutcome::Restarted)` |
| Restart exceeds the configured timeout | Error describing the timeout |
| Restart body panics | Error describing the panic |
| Registry lookup fails | Propagated error |
| Tool stop fails | Propagated error with restart context |
| Service restart fails | Propagated error with service context |
| Non-service supervision fails | Propagated error with supervision context |

The service uses `anyhow` context to retain the high-level operation and identify the affected tool. This gives callers and logs a useful failure boundary without exposing the internal collaborator implementation.

## Data And Control Flow

```mermaid
sequenceDiagram
    participant Caller as Restart requester
    participant Restart as Tool Restart Service
    participant Ops as Tool operation coordinator
    participant Registry as Installed tools registry
    participant Kill as Tool kill service
    participant Run as Tool run manager

    Caller->>Restart: restart_guarded(tool agent ID)
    Restart->>Ops: try_lock(tool agent ID)
    alt Tool is busy
        Ops-->>Restart: lock rejected
        Restart-->>Caller: Busy
    else Lock acquired
        Restart->>Ops: mark operation busy
        Restart->>Registry: get_by_tool_agent_id
        alt Tool is not installed
            Registry-->>Restart: no record
            Restart-->>Caller: NotInstalled
        else Tool record found
            Restart->>Kill: stop_installed_tool
            alt Service installation
                Restart->>Kill: start_service_tool
            else Other installation
                Restart->>Run: run_new_tool
            end
            Restart-->>Caller: Restarted or error
        end
    end
```

## Integration with the Client

The service is one part of the OpenFrame client tool lifecycle. Its immediate integration points are:

- **Tool operations:** The operation coordinator prevents restart from racing with other tool mutations.
- **Installed-tool state:** The registry supplies the installation record and installation kind.
- **Process and service control:** The kill service performs the platform-specific stop and service start actions.
- **Supervision:** The run manager relaunches non-service tools after the stop phase.
- **Recovery:** Client self-healing or a later restart request can recover a tool that was left stopped after a timeout.

The module therefore acts as a lifecycle coordinator rather than a standalone process manager. Platform-specific behavior remains behind the tool kill service and run manager abstractions.

## Operational Considerations

### Service Installations

Service installations require an explicit start after a successful stop because they are managed outside the run manager's supervised-process loop. The recorded service name is the authoritative identifier used for the start operation.

### Supervised Installations

Non-service installations are restarted by re-entering the run manager through `run_new_tool`. The Tool Restart Service does not duplicate supervision logic or maintain a second running-process registry.

### Partial Restarts

A timeout or failed start can produce a partial restart: the old process may already be stopped while the new process has not started. Callers should treat errors as requiring recovery or retry rather than assuming that the original process remains available.

### Logging

The service logs the major lifecycle transitions: a missing registry record, stopping a tool, starting a service, and completing the restart. Failed service recovery after a stop error is logged as a warning. Detailed error propagation remains available through the returned `anyhow::Result`.

## Testing Focus

The source declares a dedicated test module in `tool_restart_service_tests.rs`. Tests for this service should preserve the behavioral boundaries visible in the implementation:

- A lock conflict returns `Busy` without looking up or stopping the tool.
- A missing registry record returns `NotInstalled`.
- A service installation stops and then starts through the service path.
- A non-service installation stops and then goes through `ToolRunManager::run_new_tool`.
- A failed service stop attempts best-effort service recovery.
- Timeout and panic paths return errors and release the operation guard.
- Failures retain the affected tool agent ID or service name in their context.

## Source Reference

The implementation and its colocated tests are maintained in the OpenFrame OSS Library:

- [Tool Restart Service source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_restart_service.rs)

This repository consumes the library implementation; it does not duplicate the Rust source locally.
