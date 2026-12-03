# Tool Run Manager

The Tool Run Manager is the OpenFrame client’s process-supervision service for installed tools. It launches eligible tools, prevents duplicate supervisors, restarts unexpected exits, coordinates tool updates and deactivation, and handles platform-specific GUI application startup. The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and is used by the client runtime in this repository.

Source implementation: [Tool Run Manager in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_run_manager.rs).

## Purpose and Scope

Tool Run Manager provides a single supervision boundary for installed tools. Its responsibilities are to:

- Discover installed tool records at startup.
- Repair recoverable records left in the `Installing` state.
- Start standard tools as managed child processes.
- Start GUI applications in the appropriate user session where supported.
- Leave service installations to the operating-system service manager.
- Ensure that only one supervision loop exists for a tool agent.
- Stop tools during deactivation or client self-update.
- Resume supervision after an aborted client update.
- Restart tools after failures, short-lived starts, and unexpected exits.
- Avoid interfering with tool operations that deliberately stop or update a tool.

The module does not implement tool installation, command-argument resolution, process termination, or persistent installed-tool storage itself. Those responsibilities are delegated to collaborating services injected into `ToolRunManager`.

## Architecture Overview

`ToolRunManager` is part of the Rust client runtime assembled by the OpenFrame OSS Library at version `0.0.5` of the `openframe_agent_lib` Cargo artifact. The tenant repository consumes that library through its OpenFrame client application.

```mermaid
flowchart LR
    Runtime["OpenFrame Client Runtime"] --> Manager["Tool Run Manager"]
    Manager --> Registry["Installed Tools Service"]
    Manager --> Resolver["Tool Command Params Resolver"]
    Manager --> Killer["Tool Kill Service"]
    Manager --> Ops["Tool Operations"]
    Manager --> System["System Service Adapter"]
    Manager --> Process["Managed Tool Processes"]
    Manager --> Gui["GUI User Session"]
    Registry --> Records["Installed Tool Records"]
    Resolver --> Commands["Executable Path and Arguments"]
    Ops --> Updates["Install or Update Operations"]
```

### Collaborating Components

| Collaborator | Role in supervision |
| --- | --- |
| `InstalledToolsService` | Lists tools, refreshes installation metadata, looks up individual records, and changes a recovered record to `Installed`. |
| `ToolCommandParamsResolver` | Resolves command arguments and supplies executable and asset-path checks through its directory manager. |
| `ToolKillService` | Stops leftover processes, checks whether a GUI tool is already running, and stops installed tools during a coordinated shutdown. |
| `ToolOps` | Reports whether an installation or update is busy and signals when an operation has released a tool for relaunch. |
| `system_service` | Starts operating-system-managed service tools during `restart_all`. |
| `reap_orphaned_helpers` | Cleans up helper processes that may outlive a stopped tool. |
| `FailureLogBackoff` | Controls failure logging and tracks repeated launch failures. |

## State and Concurrency Model

The manager uses shared state so lifecycle requests and per-tool supervision loops can coordinate safely:

- `running_tools` is an asynchronous read-write protected set of tool-agent identifiers. Membership means that a tool currently has a supervisor loop.
- `shutting_down` is an atomic flag that prevents new launches and causes active loops to exit.
- `tools_stopped` records that tools were stopped by deactivation. This prevents an aborted update from accidentally restarting tools that must remain stopped.
- `client_update_pending` stores the time at which a client update became pending. Its public view applies the configured client-update TTL.
- `ToolOps` provides an independent busy state for installation and update operations.

The `try_mark_running` operation is the duplicate-launch guard. A caller must add a tool to `running_tools` before starting its supervisor. A loop removes itself from the set when it exits, when a GUI application is handed off to platform-specific startup, or when supervision is explicitly cleared.

```mermaid
stateDiagram-v2
    [*] --> Unsupervised
    Unsupervised --> Supervising: run or run_new_tool
    Supervising --> WaitingForOperation: tool operation busy
    WaitingForOperation --> Supervising: operation released
    Supervising --> Launching: launch permitted
    Launching --> Supervising: process exits or launch fails
    Launching --> Running: process survives quick-exit window
    Running --> Supervising: process exits
    Supervising --> Stopped: shutdown or supervision cleared
    Stopped --> Supervising: restart_all or resume_after_update_failure
    Supervising --> Unsupervised: GUI handoff completes
```

## Startup and Supervision

### `new`

`new` constructs a manager from the installed-tool registry, command-parameter resolver, kill service, and tool-operation tracker. It initializes all coordination state empty and inactive.

### `run`

`run` performs a complete startup pass:

1. Loads all installed tools.
2. Returns without launching anything when the registry is empty.
3. Rechecks records in the `Installing` state.
4. Verifies that a binary exists and that required command assets are present.
5. Marks recoverable non-service records as `Installed` when their artifacts are complete.
6. Leaves service records in `Installing` when service registration cannot be verified from disk.
7. Attempts to claim each tool with `try_mark_running`.
8. Starts a supervisor for every successfully claimed tool.

A tool already claimed by another invocation is skipped rather than receiving a second process or supervisor.

### `run_new_tool`

`run_new_tool` claims and supervises one newly installed tool. If another supervisor already owns the tool, it logs the condition and returns successfully without launching a duplicate.

### Supervisor Loop

Each non-service tool receives an asynchronous loop. The loop refreshes installation details, waits for busy operations, resolves command arguments, launches the process, observes its lifetime, and applies restart policy.

```mermaid
flowchart TD
    Start["Supervisor starts"] --> Shutdown{{"Shutdown signalled?"}}
    Shutdown -->|"Yes"| Stop["Remove supervision and stop"]
    Shutdown -->|"No"| Busy{{"Tool operation busy?"}}
    Busy -->|"Yes"| Wait["Wait and recheck"]
    Wait --> Shutdown
    Busy -->|"No"| Refresh["Refresh tool record"]
    Refresh --> Resolve["Resolve command arguments"]
    Resolve --> Leftovers["Stop leftover processes when required"]
    Leftovers --> Launch["Launch tool"]
    Launch --> Observe["Observe process lifetime"]
    Observe --> Quick{{"Exited before 60 seconds?"}}
    Quick -->|"Yes"| Backoff["Record failed start and back off"]
    Quick -->|"No"| Healthy["Record successful start"]
    Healthy --> Exit["Wait for process exit"]
    Exit --> Backoff
    Backoff --> Shutdown
```

## Installation Modes

The `Installation` variant determines who owns process startup:

### Standard Tools

A standard tool is launched directly with `tokio::process::Command`. Standard output and standard error are piped into asynchronous line readers. Output forwarding is initially controlled by the failure-log decision and becomes active after the process survives the quick-exit window.

A standard process that exits within 60 seconds is considered a failed start unless a tool operation was deliberately stopping it. Restart delays escalate through 5 seconds, 30 seconds, 120 seconds, 300 seconds, and 900 seconds, with the final delay repeated for later failures.

A process that survives the quick-exit window is considered successfully started. If it later exits, the manager restarts it after the normal retry delay and reports whether the exit was successful, abnormal, or impossible to await.

### GUI Applications

GUI startup is platform-aware:

- **Windows:** A GUI application is normally owned by HKLM Run autorun. A fresh installation may be launched once in the user session, but an already-running instance is not duplicated. Existing GUI processes are not killed as leftover processes.
- **macOS:** The manager waits for a console user and a ready GUI session, writes bundle preferences when a bundle identifier is available, launches as that user, drains child output, and verifies that the process remains running.
- **Linux and other Unix targets:** GUI applications fall back to standard process spawning.

`ensure_gui_app_running` only launches records that are fully installed GUI applications. A GUI application that is busy with an update is left to the updater, and a non-GUI installation is ignored.

### Service Tools

Service installations are intentionally not launched by the supervisor loop. `run` and `run_new_tool` may encounter them, but `run_tool` releases their supervision claim and returns. `restart_all` explicitly starts service tools through `system_service::start_service` before creating standard and GUI supervisors.

## Update and Deactivation Coordination

Tool updates and client updates require the manager to avoid racing an installer or updater.

### Tool-Level Operations

While `ToolOps` reports a tool as busy, its supervisor waits. When the operation releases the tool, the loop can relaunch it. A deliberate stop caused by a tool operation is not classified as a failed start, which prevents unnecessary failure backoff and misleading error logs.

### Client Update Pending

The following methods manage a time-limited client-update gate:

- `mark_client_update_pending` records the current time and causes new tool operations to be treated as busy.
- `is_client_update_pending` evaluates the flag against `CLIENT_UPDATE_PENDING_TTL_SECS`.
- `client_update_pending` returns a read-only view for consumers that need to query the state.
- `clear_client_update_pending` accepts tool operations again.

The flag is timestamp-based rather than permanently latched, so an abandoned update does not block operations indefinitely.

### Shutdown Before Self-Update

`signal_shutdown` sets the shutdown flag. Active loops check it before waiting, before launching, and during restart delays. This prevents a tool from being relaunched while the client updater is preparing to replace the client process.

### Reversible Stop and Resume

`stop_all` is used when the client is paused, such as after deactivation or loss of tenant access. It marks tools as stopped, signals shutdown, clears the running set, stops each installed tool without uninstalling it, and reaps orphaned helpers.

`restart_all` reverses this state. It clears shutdown and stopped flags, starts service tools, and invokes `run` to restore supervision for standard and GUI tools.

`resume_after_update_failure` is narrower. It clears shutdown only when tools were not stopped by deactivation, then relaunches supervisors for eligible tools whose loops exited during the failed update. This distinction prevents an update failure from undoing a deliberate deactivation stop.

```mermaid
sequenceDiagram
    participant Update as Client Updater
    participant Manager as Tool Run Manager
    participant Ops as Tool Operations
    participant Tool as Tool Process
    Update->>Manager: signal_shutdown()
    Manager-->>Tool: Stop launching and exit supervisor loop
    Update->>Manager: stop_all() when client is deactivated
    Manager->>Tool: Stop without uninstalling
    Manager->>Manager: Reap orphaned helpers
    alt Update succeeds
        Update-->>Manager: Client process replaced
    else Update fails
        Update->>Manager: resume_after_update_failure()
        Manager->>Ops: Check deactivation stop state
        Ops-->>Manager: Resume only when tools were not deliberately stopped
        Manager->>Tool: Relaunch missing supervisors
    end
```

## Failure Handling and Backoff

The manager distinguishes several failure classes:

| Condition | Behavior |
| --- | --- |
| Duplicate supervision claim | Skip the new launch. |
| Missing executable or command asset during startup recovery | Leave the record awaiting reinstall. |
| Service record left in `Installing` | Do not mark it installed without verified service registration. |
| Failure to stop leftover processes | Do not launch; retry with an escalating delay capped at 300 seconds. |
| Command-argument resolution failure | Log according to failure backoff and retry after 5 seconds. |
| Process spawn failure | Record a failed launch and retry after 5 seconds. |
| Exit within 60 seconds | Treat as a failed start unless a tool operation deliberately stopped it. |
| Exit after a healthy run | Restart after the normal retry delay. |
| Shutdown during a retry delay | Cut the delay short and exit the supervisor. |
| Tool removed from supervision | Stop the loop without relaunching. |

`FailureLogBackoff` reduces repetitive logs while retaining full detail for the first failure, later diagnostic points, and operation-requested relaunches. The manager continues retrying even when logging is suppressed.

## Data and Process Flow

```mermaid
flowchart LR
    Registry["Installed Tool Registry"] --> Record["InstalledTool"]
    Record --> Mode{{"Installation mode"}}
    Mode --> Standard["Standard process"]
    Mode --> Gui["GUI session process"]
    Mode --> Service["Operating-system service"]
    Standard --> Output["Piped stdout and stderr"]
    Gui --> Verify["Process-running verification"]
    Service --> ServiceManager["System service manager"]
    Output --> Observe["Quick-exit and exit observation"]
    Verify --> Observe
    Observe --> Result{{"Healthy or failed?"}}
    Result -->|"Healthy"| Running["Supervised process"]
    Result -->|"Failed"| Retry["Backoff and relaunch"]
    Running --> Result
    Retry --> Mode
```

## Public and Internal API Surface

The principal methods and their intent are:

| Method | Responsibility |
| --- | --- |
| `new` | Construct shared supervision state and dependencies. |
| `run` | Scan and supervise all installed tools. |
| `run_new_tool` | Supervise one newly installed tool. |
| `ensure_gui_app_running` | Relaunch an eligible GUI application when it is not busy. |
| `stop_all` | Stop all managed tools while retaining installation records. |
| `restart_all` | Restore tool supervision after a reversible stop. |
| `signal_shutdown` | Prevent new launches during client shutdown or update. |
| `resume_after_update_failure` | Recover supervision after an aborted client update. |
| `clear_running_tool` | Remove a tool from the supervision set. |
| `mark_client_update_pending` | Start the client-update pending window. |
| `is_client_update_pending` | Test whether that window is still active. |
| `client_update_pending` | Obtain the query-only pending-state view. |
| `clear_client_update_pending` | End the client-update pending window. |
| `is_pending` | Internal timed-state evaluation used by the pending view. |

The `run_tool`, `try_mark_running`, and shutdown coordination helpers are implementation details. Tests additionally use supervision inspection helpers to verify ownership of a tool’s run loop.

## Operational Invariants

Maintainers should preserve these invariants when changing the module:

1. A tool must be claimed in `running_tools` before its supervisor starts.
2. A service tool must not be launched as a child process by `run_tool`.
3. A busy tool operation must not be mistaken for a failed tool start.
4. A shutdown signal must prevent launches that have not yet occurred.
5. Deactivation state must survive an aborted client update.
6. GUI startup must not create a second process when the application is already running.
7. A short-lived process must not be treated as healthy merely because it spawned successfully.
8. Leftover helper processes must be considered when stopping tools.
9. Startup recovery must not mark a service installation as complete based only on a binary on disk.
10. Restart delays must remain interruptible by shutdown, unsupervision, and operation release.

## Troubleshooting Signals

When diagnosing behavior, inspect structured logs for:

- `already running` or `already supervised`, which indicates duplicate-launch prevention.
- `Tool is being updated, waiting`, which indicates a tool-level operation gate.
- `Shutdown signalled`, which indicates that the client update or lifecycle controller owns the stop.
- `Failed to stop leftover tool processes`, which indicates the manager is refusing to launch until cleanup succeeds.
- `Tool process stayed up after repeated launch failures`, which indicates recovery from a launch-failure streak.
- `Tool completed successfully but should keep running`, which indicates an unexpected clean exit.
- `Tool failed with exit status`, which indicates an abnormal process exit.
- `GuiApp verified running`, which confirms successful macOS GUI startup verification.

The source implementation is maintained in the OpenFrame OSS Library; changes to these behaviors should be reviewed there together with the client services that own installation records, tool operations, process termination, and update lifecycle state.
