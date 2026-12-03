# Tool Run Manager

The Tool Run Manager is the OpenFrame client service responsible for supervising installed, non-service tools. It starts tools, prevents duplicate supervisors, detects failed launches, restarts processes, coordinates tool updates, and stops or resumes supervision during client shutdown, deactivation, and recovery workflows.

The implementation is supplied by the OpenFrame OSS Library and runs as part of the OpenFrame client. The source file for this module is [`tool_run_manager.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_run_manager.rs).

## Module Scope

Tool Run Manager operates at the boundary between installed-tool state and operating-system processes. It does not install or uninstall tools, decide whether a tool update is valid, or persist the complete installed-tool record. Instead, it consumes those services and maintains the runtime supervision state needed to keep eligible tools available.

Its responsibilities are:

- Load installed tools and recover records left in an intermediate installation state.
- Supervise standard managed processes and GUI applications.
- Leave service installations to the operating system service manager.
- Prevent concurrent launch loops for the same tool.
- Stop stale processes before launching a standard tool.
- Wait for tool operations to release a tool before relaunching it.
- Classify quick exits as failed starts and apply escalating retry delays.
- Coordinate shutdown and recovery around client self-updates.
- Stop, restart, or relaunch tools during deactivation and update recovery.
- Forward managed-process output to the client logger while reducing repeated failure noise.

## Position in the Client

The module belongs to the Rust OpenFrame client service layer. The repository consumes this implementation from the OpenFrame OSS Library's client artifact. Its immediate collaborators are the installed-tool registry, command-parameter resolver, process-kill service, per-tool operation coordinator, and platform service and process utilities.

```mermaid
flowchart LR
    Registry["Installed Tools Service"] --> Manager["Tool Run Manager"]
    Resolver["Tool Command Parameters Resolver"] --> Manager
    Ops["Tool Operations"] --> Manager
    Killer["Tool Kill Service"] --> Manager
    Manager --> Process["Managed Tool Process"]
    Manager --> Gui["User Session GUI Application"]
    Manager --> Service["Operating System Service Manager"]
    Manager --> Logs["Client Logging"]
```

The manager receives an `InstalledTool` record and uses its installation type, executable path, command arguments, and record state to choose the runtime behavior. A service installation is not spawned directly. A standard installation is launched as a child process. A GUI application is launched using platform-specific user-session behavior where supported.

## Core Types And State

### `ToolRunManager`

`ToolRunManager` is cloneable and keeps shared supervision state so its asynchronous methods can coordinate with independently spawned run loops. Its principal fields are:

| State or dependency | Purpose |
| --- | --- |
| `InstalledToolsService` | Lists tools, refreshes current installation data, and changes records from `Installing` to `Installed` when recovery checks succeed. |
| `ToolCommandParamsResolver` | Resolves dynamic command parameters and exposes directory and asset checks. |
| `ToolKillService` | Stops stale processes, checks whether a tool is running, and supports installation-related process cleanup. |
| `ToolOps` | Indicates whether an update or other tool operation currently owns a tool and can request a relaunch. |
| `running_tools` | An asynchronous set of tool-agent identifiers with an active supervision loop. |
| `shutting_down` | An atomic flag that prevents new launches and terminates run loops during client shutdown or self-update. |
| `tools_stopped` | Records that a deactivation stop is authoritative and must not be undone by update-failure recovery. |
| `client_update_pending` | A time-limited flag that tells callers to reject new tool operations while a client update is pending. |

### `ClientUpdatePendingFlag`

`ClientUpdatePendingFlag` stores the time at which a client update became pending. `mark` records the current time, `clear` removes it, and `is_pending` checks whether the elapsed time is less than the configured client-update pending time-to-live. The public `ClientUpdatePending` view exposes the TTL-aware `is_pending` query without exposing mutation.

This design prevents an old pending marker from blocking tool operations forever if a later recovery path fails to clear it.

### Supervision Set

`try_mark_running` acquires the write lock for `running_tools` and inserts a tool identifier only when it is not already present. This makes `run` and `run_new_tool` idempotent with respect to concurrent callers. `clear_running_tool` removes the identifier so a later request can create a new supervisor.

The set represents supervision ownership rather than proof that a process is currently alive. A supervisor can be present while it is waiting for an update operation, retrying a failed start, or waiting for a GUI session.

## Startup And Recovery

`run` performs the normal startup sequence:

1. Retrieve all installed tools.
2. Return successfully when no tools are registered.
3. Reconcile records left in `Installing`.
4. For recoverable non-service records, verify that the executable and required command asset exist.
5. Mark a recoverable record as `Installed`.
6. Attempt to claim supervision for every tool.
7. Start a run loop for each tool claimed by this manager.

An `Installing` record is not automatically repaired when its executable or command asset is absent. Such a record remains pending a reinstall. Service records are also left in `Installing` because disk presence cannot verify service registration.

```mermaid
flowchart TD
    Start["Start supervision"] --> Load["Load installed tools"]
    Load --> Empty{"No tools?"}
    Empty -->|"Yes"| Done["Return successfully"]
    Empty -->|"No"| Reconcile["Check Installing records"]
    Reconcile --> Binary{"Executable and asset present?"}
    Binary -->|"No"| Await["Leave record awaiting reinstall"]
    Binary -->|"Yes"| Service{"Service installation?"}
    Service -->|"Yes"| AwaitService["Leave state for verified repair"]
    Service -->|"No"| Mark["Mark record Installed"]
    Mark --> Claim["Claim supervision"]
    Await --> Claim
    AwaitService --> Claim
    Claim --> Loop["Start run loop"]
    Loop --> Done
```

`run_new_tool` performs the same duplicate-supervision protection for one supplied record. It is intended for a newly installed tool or an explicit relaunch request.

## Run Loop Lifecycle

Each non-service tool is handled by an asynchronous loop created by `run_tool`. The loop follows this order on every iteration:

1. Stop if shutdown has been signalled. The shutdown check removes the tool from the supervision set while holding the same lock used by resume operations.
2. Wait while the tool is busy with an update or another exclusive operation.
3. Refresh installation data and command arguments from the registry.
4. Stop if the tool is no longer supervised.
5. Decide whether this attempt should emit detailed failure logs using `FailureLogBackoff`.
6. Stop leftover processes when the installation type permits it.
7. Reap orphaned helper processes left by tools such as Orbit.
8. Resolve command parameters.
9. Launch the tool according to its installation type.
10. Monitor the process, record its result, and choose the next retry delay.
11. Sleep in one-second slices so shutdown, unsupervision, or a released tool operation can interrupt the delay.

```mermaid
sequenceDiagram
    participant M as Tool Run Manager
    participant O as Tool Operations
    participant R as Installed Tools Service
    participant K as Tool Kill Service
    participant P as Tool Process
    M->>M: Check shutdown and supervision flags
    M->>O: Wait while the tool is busy
    M->>R: Refresh installation and command arguments
    M->>K: Stop leftover processes when allowed
    M->>M: Resolve command parameters
    M->>P: Launch the tool
    P-->>M: Exit or remain running
    M->>M: Record success or failed start
    M->>M: Sleep with an interruptible retry delay
```

## Installation Modes

### Standard Installations

A standard tool is spawned with `tokio::process::Command`. The manager passes the resolved arguments and pipes both standard output and standard error. Each stream is read asynchronously line by line and forwarded to the client logger when the current attempt is eligible for detailed logging.

A process is considered a failed start when it exits before the 60-second `QUICK_EXIT_WINDOW`, unless a tool operation is actively stopping it. A process that remains alive beyond that window counts as a successful start. After that point, the supervisor waits for the process to exit and then restarts it because standard tools are expected to remain available.

The configured failed-start delay sequence is five seconds, 30 seconds, 120 seconds, 300 seconds, and 900 seconds. The final delay is reused for subsequent failures. Ordinary retry work uses a five-second delay, while failure to kill a leftover process uses an escalating delay capped at 300 seconds.

### GUI Applications

GUI applications are launched differently from standard processes:

- On Windows, a GUI application is launched in the user session only when an immediate launch is requested. Normal service startup leaves later launches to the HKLM Run autorun mechanism. The manager avoids killing Windows GUI applications because they are owned by that autorun path.
- On macOS, the manager waits for a console user and a ready GUI session, writes bundle preferences when a bundle identifier is available, launches as the console user, and verifies that the process is running.
- On Linux, the code falls back to the standard child-process path after logging that a GUI-specific launch is unavailable.

`ensure_gui_app_running` first checks whether the tool is busy. If an update owns the tool, the method does nothing because the updater controls the relaunch. Otherwise, it loads the record and launches it only when it is a fully installed `GuiApp`. The helper `launchable_gui_app` rejects records that are still installing.

### Service Installations

Service installations are managed by the operating system service manager. `run_tool` deliberately does not spawn them and releases their supervision claim immediately. `restart_all` explicitly calls `system_service::start_service` for registered service tools before starting supervision for standard and GUI tools.

## Process Safety And Concurrency

The manager uses several independent controls because no single flag describes every lifecycle state:

- `running_tools` prevents duplicate supervisors.
- `ToolOps` prevents launches during updates and distinguishes an intentional stop from a failed start.
- `shutting_down` prevents a self-update or client shutdown from being undone by a run loop.
- `tools_stopped` ensures deactivation remains authoritative when update recovery is attempted.
- `RwLock` protects the supervision set across asynchronous tasks.
- Atomic ordering ensures shutdown and stop decisions are visible across spawned tasks.

Before a standard launch, the manager attempts to stop old processes. After a stop, it reaps known orphaned helpers. When the process exits, the retry wait is broken into short intervals rather than one long sleep, allowing lifecycle changes to take effect promptly.

## Update And Deactivation Coordination

### Client Update Pending

`mark_client_update_pending` records that a client update is pending and logs that new tool operations should be treated as busy. Callers can use either `is_client_update_pending` or the public `client_update_pending` view to query the TTL-controlled state. `clear_client_update_pending` reopens the operation window.

This flag is separate from `shutting_down`: an update can be pending before the service is asked to stop launching tools.

### Self-Update Shutdown

`signal_shutdown` sets the shutdown flag. Existing run loops observe it before launching and terminate after removing their tool identifier from the supervision set. This gives the updater a stable point at which no new child process will be launched.

### Reversible Stop

`stop_all` is used when the client must pause tool activity without uninstalling tools. It marks `tools_stopped`, signals shutdown, clears the supervision set under the write lock, stops every installed tool, and reaps orphaned helpers. Errors stopping individual tools are logged and do not prevent remaining tools from being processed.

### Restart After Deactivation

`restart_all` clears the stopped and shutdown flags, clears the supervision set, starts service installations through the operating system service manager, and invokes `run` for standard and GUI tools.

### Aborted Update Recovery

`resume_after_update_failure` clears shutdown only when a deactivation stop has not been recorded. It then reloads installed tools and relaunches supervisors that are not services and are not already claimed. This prevents an aborted self-update from leaving tools permanently unsupervised while also preventing it from reviving tools intentionally stopped by deactivation.

```mermaid
stateDiagram-v2
    [*] --> Supervising
    Supervising --> ShutdownSignalled: signal_shutdown
    ShutdownSignalled --> Stopped: stop_all
    ShutdownSignalled --> Supervising: resume_after_update_failure
    Stopped --> Supervising: restart_all
    Supervising --> PendingUpdate: mark_client_update_pending
    PendingUpdate --> Supervising: clear_client_update_pending
    PendingUpdate --> ShutdownSignalled: update begins
```

## Failure Handling And Observability

The manager uses `FailureLogBackoff` to avoid repeating identical failure messages on every retry while preserving detailed logs for the first failure, selected later failures, and explicit relaunch requests. It records:

- Failure to stop leftover processes.
- Failure to resolve command arguments.
- Missing executables.
- Failure to spawn a process.
- Non-success exit statuses.
- Failure to wait for a process.
- GUI-session readiness and launch failures.
- Successful recovery after a streak of failed starts.

Standard-process output is streamed through the client logger. Output forwarding starts according to the current logging decision and is enabled after a process has stayed up beyond the quick-exit window. GUI application child output on macOS is drained asynchronously so pipes do not block the launch path.

## Public Operations

| Operation | Behavior |
| --- | --- |
| `new` | Builds a manager with the installed-tool, parameter, kill, and operation dependencies. |
| `run` | Loads and reconciles all installed tools, then starts eligible supervisors. |
| `run_new_tool` | Claims and supervises one newly installed tool. |
| `ensure_gui_app_running` | Relaunches a fully installed GUI application unless it is busy or already running. |
| `stop_all` | Stops all installed tools and prevents relaunch during a reversible pause. |
| `restart_all` | Restores supervision and starts service installations before relaunching managed tools. |
| `signal_shutdown` | Prevents new launches and causes active run loops to exit. |
| `resume_after_update_failure` | Restores supervision after an update abort unless deactivation owns the stop. |
| `clear_running_tool` | Releases one supervision claim. |
| `mark_client_update_pending` | Starts the TTL window during which new tool operations are refused as busy. |
| `is_client_update_pending` | Returns whether the update-pending window is active. |
| `client_update_pending` | Returns a read-only query view of the update-pending flag. |
| `clear_client_update_pending` | Clears the update-pending marker. |
| `is_pending` | Checks whether the client update marker is active for its configured TTL. |

## Operational Invariants

Maintainers should preserve these invariants when changing the module:

1. A tool has at most one active run loop per `ToolRunManager` instance.
2. Service installations are started through the platform service manager rather than spawned as ordinary child processes.
3. A tool operation can intentionally stop a process without causing the run loop to classify that stop as a failed start.
4. A shutdown signal prevents launches that race with the signal.
5. A deactivation stop cannot be undone by aborted-update recovery.
6. An installing record is promoted only when the required executable and command asset are present, and service records remain conservative.
7. Retry waits remain interruptible by shutdown, unsupervision, and released tool operations.
8. GUI applications are launched in the appropriate user context and are not duplicated when an instance is already running.

## Testing Considerations

The source includes a test-only supervision surface with `supervise` and `supervises`. These helpers allow tests to claim a tool and verify that the running set reflects the claim without starting an operating-system process. Tests should also cover duplicate claims, shutdown races, update-operation stops, quick exits, service exclusions, installing-record reconciliation, and deactivation recovery behavior.

## Related Runtime Boundaries

Tool Run Manager depends on the surrounding OpenFrame client services for installation records, command-parameter resolution, process termination, tool-operation locks, directory and asset checks, and platform-specific launch behavior. Those services remain separate so process supervision can be changed without duplicating installation, update, or persistence rules.
