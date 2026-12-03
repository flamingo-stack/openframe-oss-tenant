# Services Tool Restart

## Overview

The Services Tool Restart module provides the OpenFrame client’s guarded restart operation for an installed tool identified by its tool-agent ID. It coordinates registry lookup, operation locking, process or service shutdown, and startup while preserving the client’s tool-operation state.

The module is implemented in the OpenFrame OSS Library and runs in this repository through the `openframe_agent_lib` client artifact. Its source is [`tool_restart_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_restart_service.rs).

A restart is deliberately treated as a guarded operation rather than a simple stop followed by start:

- The tool operation lock prevents concurrent tool work from racing with the restart.
- The updating or busy marker remains held for the complete operation.
- A configured timeout prevents a wedged operating-system call from holding the guard indefinitely.
- Panics and cancellation are converted into errors while the guard is dropped by Rust’s ownership rules.
- Service installations are started explicitly, while supervised non-service installations are handed back to the tool run manager.

## Responsibilities

The Services Tool Restart module owns the orchestration boundary for restarting an already-installed tool. It does not define the tool registry, process termination primitives, service-manager integration, or supervision loop. Those responsibilities are supplied through constructor dependencies.

### Primary Responsibilities

1. Acquire exclusive tool-operation access for a tool-agent ID.
2. Return a non-error busy result when another operation already owns the tool lock.
3. Resolve the tool-agent ID through the installed-tools registry.
4. Return a non-error not-installed result when no registry entry exists.
5. Stop the installed tool through the tool-kill service.
6. Start service installations through the service-aware kill service.
7. Re-submit non-service installations to the tool run manager for supervision.
8. Bound the restart duration with `TOOL_RESTART_TIMEOUT_SECS`.
9. Convert panics into contextual errors instead of allowing them to escape the restart boundary.

### Non-Responsibilities

The module does not:

- Install or uninstall tools.
- Decide whether a tool update is needed.
- Implement the operating-system service manager.
- Directly launch every tool process.
- Persist tool records or restart results.
- Expose an HTTP, NATS, or command-line endpoint.

Callers obtain these behaviors through the client services that invoke `ToolRestartService`.

## Architecture

`ToolRestartService` is a small orchestration service with four injected collaborators. The collaborator boundaries allow restart policy to remain independent from platform-specific process and service mechanics.

```mermaid
flowchart LR
    Caller["Restart caller"] --> RestartService["ToolRestartService"]
    RestartService --> ToolOps["ToolOps lock and busy marker"]
    RestartService --> InstalledTools["InstalledToolsService registry lookup"]
    RestartService --> ToolKill["ToolKillService stop and start"]
    RestartService --> RunManager["ToolRunManager supervision"]
    ToolKill --> ServiceManager["Operating system service or process controls"]
    RunManager --> ToolProcess["Supervised tool process"]
```

### Constructor Dependencies

The `new` function accepts and stores these dependencies:

| Dependency | Role During Restart |
|---|---|
| `InstalledToolsService` | Finds an `InstalledTool` by `tool_agent_id`. |
| `ToolKillService` | Stops installed tools and explicitly starts service installations. |
| `ToolRunManager` | Re-establishes supervision for non-service installations. |
| `ToolOps` | Provides the per-tool lock and busy or updating guard. |

The service derives `Clone`, allowing it to be moved into asynchronous tasks without rebuilding its collaborators.

## Public Types And Operations

### `RestartOutcome`

`RestartOutcome` is the non-error result of a restart request:

| Variant | Meaning |
|---|---|
| `Restarted` | The tool was found, stopped successfully, and a restart was triggered. |
| `NotInstalled` | No installed-tool record exists for the supplied tool-agent ID. No stop or start is attempted. |
| `Busy` | The tool-operation lock could not be acquired because another operation is already active. |

Operational failures, timeouts, and panics are returned as `anyhow::Result` errors rather than as additional outcome variants.

### `ToolRestartService::new`

`new` constructs the service from the four collaborators listed above. It performs no I/O and does not validate a tool-agent ID.

### `ToolRestartService::restart_guarded`

`restart_guarded` is the module’s public asynchronous entry point. It accepts a string slice containing a tool-agent ID and returns `Result<RestartOutcome>`.

The method performs these outer-guard steps:

1. Calls `ToolOps::try_lock` for the requested ID.
2. Returns `Ok(RestartOutcome::Busy)` when the lock is unavailable.
3. Marks the acquired operation as busy or updating.
4. Runs the internal restart workflow under the configured timeout.
5. Catches a panic from the workflow and converts it to an error.
6. Lets the guard drop on normal return, error, panic, or cancellation.

The lock and busy marker are intentionally held until the restart future finishes or is terminated by the timeout. This prevents another operation from observing the tool as available while the original stop or start sequence is still unwinding.

## Restart Workflow

The internal workflow first resolves the tool record. If the record is absent, the operation logs that there is nothing to restart and returns `NotInstalled` without invoking process controls.

For a present record, the workflow delegates to `restart_tool`, then maps successful completion to `Restarted`.

```mermaid
flowchart TD
    Start["Restart request"] --> Lock["Try to acquire tool lock"]
    Lock --> Busy{"Lock available?"}
    Busy -->|"No"| BusyResult["Return Busy"]
    Busy -->|"Yes"| Guard["Mark operation busy"]
    Guard --> Timeout["Run restart under timeout and panic boundary"]
    Timeout --> Lookup["Look up installed tool"]
    Lookup --> Present{"Tool record present?"}
    Present -->|"No"| Missing["Return NotInstalled"]
    Present -->|"Yes"| Stop["Stop installed tool"]
    Stop --> StopOk{"Stop succeeded?"}
    StopOk -->|"No"| Recovery["Attempt service recovery when applicable"]
    Recovery --> Error["Return contextual error"]
    StopOk -->|"Yes"| Kind{"Installation is a service?"}
    Kind -->|"Yes"| StartService["Start service explicitly"]
    Kind -->|"No"| Resume["Run new tool through run manager"]
    StartService --> Success["Return Restarted"]
    Resume --> Success
    Timeout --> Error
    Success --> Release["Release guard"]
    Missing --> Release
    BusyResult --> Done["Complete"]
    Error --> Release
    Release --> Done
```

## Installation-Specific Behavior

### Service Installations

For an `Installation::Service` record, stopping is delegated to `ToolKillService::stop_installed_tool`. The stop operation is expected to stop the operating-system service and terminate detached child processes as appropriate.

After a successful stop, the module calls `ToolKillService::start_service_tool` with the service name. Service installations are not supervised by `ToolRunManager`, so an explicit service start is required to bring them back.

If the stop operation fails, the module makes a best-effort recovery attempt for service installations. This accounts for a failed stop that may have left the service stopped with its restart actions disabled. A failure of this recovery attempt is logged as a warning, and the original stop error remains the operation’s returned error.

### Non-Service Installations

For all other installation forms, the module does not directly start a process after stopping it. Instead, it calls `ToolRunManager::run_new_tool` with a clone of the installed-tool record. The run manager’s supervision loop is responsible for relaunching the tool after the busy or updating flag is cleared.

This distinction prevents two independent supervisors from launching the same process and keeps restart behavior aligned with the tool’s installation model.

## Failure, Timeout, And Panic Handling

### Lock Contention

Lock contention is expected control flow. It produces `Ok(RestartOutcome::Busy)` rather than an error, allowing callers to distinguish an operation already in progress from an infrastructure failure.

### Missing Registry Entry

A missing installed-tool record produces `Ok(RestartOutcome::NotInstalled)`. The module does not attempt to infer an executable, service name, or installation path when the registry has no matching record.

### Stop Or Start Failure

Stop and start operations receive contextual error messages containing the relevant tool-agent ID or service name. A stop failure is returned after the service recovery attempt, if applicable. A service-start or supervision failure is returned directly with context describing the failed phase.

### Timeout

The complete internal restart operation is wrapped in `tokio::time::timeout` using `TOOL_RESTART_TIMEOUT_SECS` from the client’s service-stop configuration. The source code does not define the constant’s numeric value in this module, so deployments should treat the configuration module as the authority for the effective limit.

When the timeout expires, the method returns an error stating that the restart timed out. The implementation explicitly documents that the tool may remain stopped in this situation; mesh self-healing or a later server-sent restart can recover it.

### Panic

The restart future is wrapped with `AssertUnwindSafe` and `catch_unwind`. A panic is converted to an error identifying the affected tool-agent ID. This protects callers from an uncontrolled panic while retaining the guard’s drop-based cleanup behavior.

### Cancellation

Because the lock and busy marker are held by a local guard, cancellation drops that guard when the future is cancelled. The documented contract is that the busy flag is cleared exactly once on return, panic, or cancellation, and that the lock remains held until that cleanup occurs.

## State And Concurrency Model

The restart operation has two coordination layers:

1. `ToolOps` provides exclusive access for the specific tool-agent ID.
2. The returned operation guard marks the tool as busy or updating while the restart is active.

The sequence is important. The lock is acquired before the busy marker is set, and both remain in force across lookup, stop, and restart handoff. This protects against concurrent installation, update, kill, run, or self-healing work that uses the same operation coordination.

```mermaid
sequenceDiagram
    participant Caller as Restart caller
    participant Service as ToolRestartService
    participant Ops as ToolOps
    participant Registry as InstalledToolsService
    participant Kill as ToolKillService
    participant Runner as ToolRunManager

    Caller->>Service: restart_guarded(tool_agent_id)
    Service->>Ops: try_lock(tool_agent_id)
    Ops-->>Service: operation guard
    Service->>Ops: mark_busy()
    Service->>Registry: get_by_tool_agent_id(tool_agent_id)
    Registry-->>Service: InstalledTool or none
    alt tool is missing
        Service-->>Caller: NotInstalled
    else tool is installed
        Service->>Kill: stop_installed_tool(tool, false)
        alt service installation
            Service->>Kill: start_service_tool(tool, service_name)
        else supervised installation
            Service->>Runner: run_new_tool(tool)
        end
        Service-->>Caller: Restarted
    end
    Service->>Ops: drop guard and clear busy state
```

## Logging And Observability

The module emits informational logs for the main lifecycle events:

- A missing registry entry, including the tool-agent ID.
- The beginning of a stop operation.
- The beginning of a service restart, including the service name.
- Completion of the restart trigger, including the tool-agent ID.

When service recovery after a failed stop also fails, the module emits a warning with the service name and recovery error. Timeout and panic errors are returned to the caller; the surrounding client logging policy determines how those returned errors are recorded.

## Integration With Neighboring Client Services

The Services Tool Restart module is part of the OpenFrame client service layer and works with neighboring responsibilities in the supplied module tree:

- `Services Tool Ops` supplies the per-tool operation lock and busy state.
- `Services Installed Tools` supplies the installed-tool registry record.
- `Services Tool Kill` performs process and service stop or start operations.
- `Services Tool Run Manager` supervises non-service tools and relaunches them after the guarded operation.
- `Config Core` supplies the restart timeout through the service-stop configuration.
- `Platform System Service` and the service adapter provide lower-level operating-system service controls behind the kill and service layers.

These modules are described here by responsibility only. The current documentation run generates this module document and does not assume separate sibling documentation files exist.

## Operational Considerations

### A Restart Can Leave A Tool Stopped

A timeout, panic, or failed start can leave the tool unavailable. The implementation treats recovery as an asynchronous operational concern: service recovery is attempted immediately after a failed stop, while later self-healing or server-sent restart activity may recover a tool after a timeout.

### Service And Supervised Modes Must Stay Distinct

A service installation must be started through the service-aware path. A non-service installation must be returned to the run manager. Calling both paths could create duplicate processes or conflict with operating-system service supervision.

### Tool-Agent ID Is The Coordination Key

All lock, registry lookup, logging, and error-context behavior is keyed by the supplied tool-agent ID. Callers should use the canonical ID stored in the installed-tool record.

### Timeout Configuration Is External To This Module

Changing the restart duration requires changing the service-stop configuration that defines `TOOL_RESTART_TIMEOUT_SECS`; this module consumes that value and does not override it.

## Testing Focus

The source file declares a companion test module in `tool_restart_service_tests.rs`. Based on the implementation contract, tests for this module should cover:

- Successful restart of a service installation.
- Successful restart of a supervised non-service installation.
- `Busy` when `ToolOps::try_lock` fails.
- `NotInstalled` when the registry lookup returns no record.
- Stop failure and best-effort service recovery.
- Service start failure after a successful stop.
- Run-manager failure for a non-service tool.
- Timeout behavior using the configured restart limit.
- Panic conversion to an error.
- Guard cleanup on success, error, panic, and cancellation.

The exact test cases and fixtures are not included in the provided core component code, so this document describes the observable contracts rather than asserting implementation details not shown here.

## Source Components

| Component | Role |
|---|---|
| `RestartOutcome` | Represents successful control-flow outcomes: restarted, not installed, or busy. |
| `ToolRestartService` | Owns restart orchestration and collaborator references. |
| `new` | Constructs the restart service from its dependencies. |
| `restart_guarded` | Public guarded asynchronous restart entry point with timeout and panic handling. |

## Summary

The Services Tool Restart module is the client-side coordination point for safely restarting installed tools. It serializes tool operations, distinguishes missing and busy tools from operational errors, applies a hard restart deadline, and delegates the final startup action according to installation type. Its design keeps platform-specific process control and supervision outside the restart policy while ensuring that operation state is cleaned up across normal completion, failure, panic, and cancellation.
