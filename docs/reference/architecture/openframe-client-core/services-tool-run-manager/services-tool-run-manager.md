# Services Tool Run Manager

The Services Tool Run Manager is the supervision layer for installed OpenFrame client tools. It starts eligible tools, keeps them running, prevents duplicate supervisors, coordinates tool updates, and stops or resumes supervision during client shutdown, deactivation, and recovery flows.

The implementation runs in the `openframe_agent_lib` artifact supplied by OpenFrame OSS Library. The source file is [`tool_run_manager.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_run_manager.rs).

## Responsibilities

The Services Tool Run Manager has five primary responsibilities:

- Load installed-tool records and reconcile records left in the `Installing` state.
- Maintain one asynchronous supervision loop per managed standard tool or GUI application.
- Start processes with resolved command parameters and platform-appropriate launch behavior.
- Restart tools after unexpected exits, while applying backoff and avoiding duplicate launches.
- Coordinate lifecycle boundaries such as client updates, deactivation, tool updates, and service-managed tools.

It does not directly install or uninstall tools. Installation and removal are handled by neighboring services, while this module consumes the resulting `InstalledTool` records and delegates process termination to `ToolKillService`.

## Module Context

The module belongs to the client-side service layer of `openframe-client-core`. Its dependencies divide into four groups:

| Dependency | Role in supervision |
| --- | --- |
| `InstalledToolsService` | Reads installed tools, refreshes installation metadata, and changes records from `Installing` to `Installed` when startup validation permits it. |
| `ToolCommandParamsResolver` | Resolves command arguments and identifies required command assets before a process is launched. |
| `ToolKillService` | Stops leftover or currently running tool processes and checks whether a GUI application is already running. |
| `ToolOps` | Serializes tool operations and identifies update activity so an update is not mistaken for a failed start. |
| `system_service` | Starts tools registered as operating-system services during a full resume. |
| Directory and helper facilities | Verify executable artifacts and reap helper processes that can outlive their parent tool. |

The manager also uses Tokio tasks and synchronization primitives. A read-write lock protects the set of supervised tool identifiers, atomic flags coordinate shutdown and deactivation, and a short-lived mutex-backed flag represents a pending client update.

```mermaid
flowchart LR
    Registry["Installed Tools Service"] --> Manager["Services Tool Run Manager"]
    Resolver["Tool Command Params Resolver"] --> Manager
    Ops["Tool Ops"] --> Manager
    Killer["Tool Kill Service"] --> Manager
    Manager --> Standard["Standard Process"]
    Manager --> Gui["GUI Application"]
    Manager --> Service["Operating-System Service"]
    Manager --> Logs["Tracing Logs"]
```

## Architecture Overview

`ToolRunManager` is a cloneable coordinator. Clones share the running-tool set, shutdown state, deactivation stop state, and client-update flag through `Arc`-backed state. The public methods perform coordination; each non-service tool is supervised by a Tokio task created by `run_tool`.

```mermaid
flowchart TD
    Entry["Client Lifecycle or Tool Event"] --> Manager["ToolRunManager"]
    Manager --> Registry["InstalledToolsService"]
    Manager --> Busy["ToolOps"]
    Manager --> Params["ToolCommandParamsResolver"]
    Manager --> Kill["ToolKillService"]
    Manager --> State["Shared Supervision State"]
    State --> Running["Running Tool IDs"]
    State --> Shutdown["Shutdown Flag"]
    State --> Stopped["Tools Stopped Flag"]
    State --> Pending["Client Update Pending Flag"]
    Params --> Process["Managed Process Launch"]
    Kill --> Process
    Process --> Backoff["Failure Backoff and Retry"]
    Backoff --> Manager
```

### Shared Supervision State

- **Running tool IDs:** A `HashSet<String>` records which tool identifiers currently have a supervisor. `try_mark_running` prevents duplicate supervisors, and `clear_running_tool` releases the identifier.
- **Shutdown flag:** `signal_shutdown` sets an atomic flag that causes active loops to stop before launching another process.
- **Tools-stopped flag:** `stop_all` sets this flag so an aborted client update cannot accidentally resume tools that were intentionally stopped because the tenant was unavailable or deactivated.
- **Client-update flag:** `ClientUpdatePendingFlag` stores the time at which an update became pending. Its public view expires after `CLIENT_UPDATE_PENDING_TTL_SECS`, allowing callers to reject new tool operations only for the configured pending interval.

## Startup And Reconciliation

`run` first retrieves all installed tools. If none exist, it returns successfully without spawning work. Before starting supervisors, it checks every record still marked `Installing`:

1. Resolve the expected executable path.
2. Verify that the binary artifact exists and is non-empty, including GUI bundle handling where applicable.
3. Verify that a required command asset is available.
4. Leave service installations in `Installing` because service registration cannot be proven from disk alone.
5. Mark non-service records as `Installed` when the binary and command assets are present.
6. Leave records awaiting reinstall when required artifacts are missing.

After reconciliation, `run` attempts to mark every tool as supervised. Already-supervised tools are skipped. Service installations are represented in the registry but are not launched by the manager's process loop; they are expected to be managed by the operating system.

```mermaid
flowchart TD
    Start["Run Manager"] --> Load["Load Installed Tools"]
    Load --> Empty{{"Tools Present?"}}
    Empty -->|"No"| Done["Return Successfully"]
    Empty -->|"Yes"| Inspect["Inspect Installing Records"]
    Inspect --> Artifact{{"Binary and Command Asset Present?"}}
    Artifact -->|"No"| Await["Leave Awaiting Reinstall"]
    Artifact -->|"Yes"| Service{{"Operating-System Service?"}}
    Service -->|"Yes"| AwaitService["Leave Installing for Verified Repair"]
    Service -->|"No"| Mark["Mark Installed"]
    Await --> Launch["Start Eligible Supervisors"]
    AwaitService --> Launch
    Mark --> Launch
    Launch --> End["Supervisors Running"]
```

## Tool Supervision Loop

Each standard tool has a long-lived loop. The loop repeatedly performs these stages:

1. Stop if client shutdown has been signalled.
2. Wait while the tool is busy with an update or another serialized tool operation.
3. Refresh installation and command arguments from the current registry record.
4. Stop if the tool is no longer in the shared supervision set.
5. Stop leftover processes before the first launch, except for Windows GUI applications whose lifecycle is owned by HKLM Run.
6. Resolve command parameters and retry if resolution fails.
7. Select a platform-specific GUI path or the standard managed-process path.
8. Capture process output and wait for the process to exit.
9. Classify the result as a healthy long-running process, an expected operation stop, or a failed start.
10. Sleep using a retry delay that can be interrupted by shutdown, unsupervision, or a completed tool operation.

A process that exits within the 60-second `QUICK_EXIT_WINDOW` is considered a failed start unless a tool operation was active. A process that remains alive beyond the window records a successful start and enables normal output forwarding.

```mermaid
flowchart TD
    Loop["Supervisor Loop"] --> Stop{{"Shutdown Signalled?"}}
    Stop -->|"Yes"| Exit["Remove Tool From Supervision and Exit"]
    Stop -->|"No"| Update{{"Tool Operation Busy?"}}
    Update -->|"Yes"| Wait["Wait and Recheck"]
    Wait --> Update
    Update -->|"No"| Refresh["Refresh Tool Metadata"]
    Refresh --> Leftover["Stop Leftover Processes"]
    Leftover --> Resolve["Resolve Command Parameters"]
    Resolve --> Launch["Launch Tool"]
    Launch --> Window["Observe Startup Window"]
    Window --> Running{{"Stayed Up for 60 Seconds?"}}
    Running -->|"Yes"| Monitor["Wait for Process Exit"]
    Running -->|"No"| Failed["Record Failed Start"]
    Monitor --> Restart["Schedule Restart"]
    Failed --> Restart
    Restart --> Loop
```

## Installation Modes

### Standard Tools

A standard tool is launched with `tokio::process::Command`. Its arguments come from `ToolCommandParamsResolver`, and both standard output and standard error are read asynchronously line by line. The output is forwarded through tracing once the launch attempt should be logged.

The manager restarts a standard tool whether it exits successfully or unsuccessfully, because a supervised tool is expected to remain available. Successful completion is therefore logged as an abnormal lifecycle event rather than treated as a terminal state.

### GUI Applications

GUI applications use platform-specific behavior:

- **Windows:** A fresh install or explicit relaunch can launch the application once in the user session. Otherwise, HKLM Run autorun owns launch at logon. Existing processes are not duplicated, and Windows GUI applications are not killed as leftover processes by the supervisor.
- **macOS:** The manager waits for a console user and a ready GUI session, checks whether the executable is already running, writes bundle preferences when a bundle identifier is available, and launches as the console user. It verifies that the process remains running after launch.
- **Linux and other Unix targets:** GUI applications fall back to the standard process-spawn path.

Only a fully installed GUI application is eligible for `ensure_gui_app_running`. A record still in the installation phase is not launched by that method.

### Operating-System Services

An `Installation::Service` is self-managed. `run_tool` immediately releases its supervision marker instead of launching a child process. `restart_all` separately starts registered services through `system_service::start_service` before restarting standard and GUI supervision.

## Retry And Failure Handling

The manager uses several distinct retry policies:

| Situation | Behavior |
| --- | --- |
| Command argument resolution or ordinary launch failure | Retry after five seconds. |
| Failure to stop leftover processes | Increase the delay with the failure count, capped at five minutes. |
| Failed standard-tool start | Use five, thirty, 120, 300, and 900 seconds, repeating the final delay for later failures. |
| GUI launch failure or GUI process disappearance | Retry after five seconds. |
| Tool operation deliberately stops a process | Do not classify the short exit as a failed start. |

`FailureLogBackoff` reduces repetitive error logging while preserving full logging for significant attempts and explicitly requested relaunches. Once a process survives the startup window, the failure streak is recorded as recovered and normal output forwarding is enabled.

## Lifecycle Coordination

### Client Update

A self-update calls `signal_shutdown` before the updater kills the client service. Existing loops finish their current work but check the flag before starting another process. `resume_after_update_failure` clears the shutdown state if the update failed without stopping the service, then relaunches non-service tools whose supervisors are no longer active.

The resume operation first checks `tools_stopped`. This prevents an aborted update from undoing a deliberate deactivation stop.

### Deactivation And Tenant Loss

`stop_all` is a reversible stop. Under the supervision lock it marks tools as stopped, signals shutdown, and clears the running set. It then loads all installed tools, asks `ToolKillService` to stop each one without uninstalling it, and reaps known orphaned helpers.

`restart_all` clears the stop and shutdown flags, starts operating-system service tools, and calls `run` to restore standard and GUI supervisors.

```mermaid
flowchart LR
    Stop["Stop All"] --> Flags["Set Stopped and Shutdown Flags"]
    Flags --> Kill["Stop Installed Tools"]
    Kill --> Resume["Restart All"]
    Resume --> Services["Start Service Installations"]
    Services --> Supervise["Start Standard and GUI Supervisors"]
```

### Tool Updates

The loop checks `ToolOps` before launching and waits while a tool is busy. When an update releases the tool, the loop can perform a fresh launch attempt. A tool operation's deliberate stop is distinguished from a crash by checking whether the operation is still busy when the child exits.

`ensure_gui_app_running` also checks `ToolOps`. If the GUI application is being updated, it leaves relaunch responsibility to the updater rather than starting a competing process.

## Public API

| API | Purpose |
| --- | --- |
| `new` | Constructs a manager with shared supervision state and its collaborating services. |
| `run` | Reconciles installed records and starts supervisors for all eligible tools. |
| `run_new_tool` | Starts supervision for one newly installed tool if it is not already supervised. |
| `ensure_gui_app_running` | Relaunches an installed GUI application unless it is busy or not launchable. |
| `stop_all` | Stops all installed tools without uninstalling them and pauses supervision. |
| `restart_all` | Resumes supervision and starts operating-system service tools. |
| `signal_shutdown` | Prevents active loops from launching new processes. |
| `resume_after_update_failure` | Re-enables supervision after an unsuccessful client update when tools were not intentionally stopped. |
| `clear_running_tool` | Removes one tool identifier from the supervision set. |
| `mark_client_update_pending` | Marks the beginning of a client-update pending window. |
| `is_client_update_pending` | Reports whether the pending flag is still within its configured TTL. |
| `client_update_pending` | Returns a cloneable view of the pending flag. |
| `clear_client_update_pending` | Allows tool operations again by clearing the pending marker. |
| `is_pending` | Reports whether the returned pending view is active. |

## Concurrency And Safety Invariants

- At most one supervisor is registered for a given tool identifier at a time.
- Shutdown checks occur before launches and while restart delays are being slept.
- A deactivation stop takes precedence over update-failure recovery.
- Service installations are never launched as ordinary child processes.
- Tool metadata is refreshed before each launch attempt, so updates to installation paths or command arguments can take effect.
- A tool operation can interrupt the wait before a relaunch and prevents intentional stops from being counted as failed starts.
- GUI launch paths check for an existing process before starting another instance.
- Orphaned helper processes are reaped after leftover cleanup and full stops.

## Operational Observability

The manager emits structured tracing events for startup, skipped launches, update waits, process launches, process exits, retry counts, shutdown, and recovery. Standard-process output is tagged with the tool identifier and either `[stdout]` or `[stderr]`. Repeated failures are rate-limited by `FailureLogBackoff`, while a successful recovery reports the prior failure streak and duration.

When diagnosing a tool that will not remain running, inspect the sequence of events in this order:

1. Whether the tool record is `Installed` and has a valid executable or GUI artifact.
2. Whether command parameter resolution succeeds.
3. Whether a tool operation is holding the tool busy.
4. Whether leftover processes can be stopped.
5. Whether the process exits within the 60-second startup window.
6. Whether shutdown, deactivation, or unsupervision interrupts the retry loop.

## Source And Ownership

The module is implemented by OpenFrame OSS Library and consumed at runtime by the OpenFrame client. Refer to the [verified source implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_run_manager.rs) for exact Rust signatures, conditional compilation branches, constants, and test coverage.
