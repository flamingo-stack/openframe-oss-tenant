# Services Tool Kill

The Services Tool Kill module provides the OpenFrame client’s process and service shutdown boundary for installed tools. It identifies processes associated with a tool, agent, asset, or executable path, requests termination, verifies that each process exits, and retries when necessary. For service-based installations, it coordinates with the operating system service manager and temporarily suspends automatic restart while detached processes are being stopped.

The module is implemented by `ToolKillService` in the OpenFrame OSS Library and is consumed at runtime by the OpenFrame client included in OpenFrame OSS Tenant. The implementation source is [tool_kill_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_kill_service.rs).

## Purpose And Scope

Services Tool Kill centralizes shutdown behavior needed by tool installation, update, restart, and uninstall workflows. Its responsibilities are:

- Locate processes by normalized executable path.
- Match both directly targeted binaries and their aside copies.
- Support relative tool and asset paths as well as absolute executable paths.
- Stop GUI applications, standard tools, and service-backed tools according to their installation model.
- Wait for process exit and retry termination when a process remains alive.
- Treat an already exited process as successfully stopped.
- Start a service and verify the process when the service manager reports an error.
- Avoid stopping the current OpenFrame client process during process discovery.

The module does not install tools, persist installed-tool records, or decide whether a tool operation should begin. Those policies belong to the surrounding client services. Services Tool Kill executes the shutdown portion once a caller has selected the target and installation type.

## Position In The Client

Services Tool Kill belongs to the `openframe-client-core` Rust client library supplied by the OpenFrame OSS Library at version `7.0.11`. OpenFrame OSS Tenant publishes the `openframe_client` Cargo artifact at version `0.1.0` and runs this client as part of its tenant deployment.

```mermaid
flowchart LR
    Caller["Tool installation, update, restart, or uninstall workflow"] --> Kill["ToolKillService"]
    Kill --> Discovery["Process discovery"]
    Kill --> ServiceManager["System service manager"]
    Kill --> ProcessKill["Platform process termination"]
    Discovery --> Verification["Process exit verification"]
    ProcessKill --> Verification
    ServiceManager --> Verification
    Verification --> Outcome["Result or retry error"]
```

The implementation depends on platform abstractions rather than embedding operating-system-specific commands in the service:

- `system_service` starts, stops, and temporarily suspends service restart behavior.
- `process_kill` sends the platform-specific termination request.
- `DirectoryManager` supplies the platform-specific agent and executable filenames.
- `normalize_exe` provides executable-path normalization.
- `aside_path` identifies the updater or replacement copy that may also be running.
- `sysinfo` supplies process IDs, executable paths, and command-line fallback data.

## Architecture Overview

`ToolKillService` is a stateless, clonable façade. Its public methods translate a tool identity or installation record into one or more process targets. Private helpers then perform discovery, termination, waiting, and retry handling.

```mermaid
flowchart TD
    Identity["Tool, asset, process ID, or executable path"] --> Strategy["Target selection"]
    Strategy --> Match["Collect matching processes"]
    Match --> Exclude["Exclude current client process"]
    Exclude --> Normalize["Normalize executable and target paths"]
    Normalize --> Terminate["Terminate each matching process"]
    Terminate --> Wait["Wait for process exit"]
    Wait --> Retry{{"Exited?"}}
    Retry -->|"Yes"| Success["Successful stop"]
    Retry -->|"No"| Force["Retry termination"]
    Force --> Wait
    Force --> Failure["Return failure after retry limit"]
```

## Public API

### `new`

Creates a stateless `ToolKillService`. The type also implements `Default` by delegating to `new`.

### `stop_tool`

Stops processes running the agent binary for a tool. The target is the tool directory plus the platform-specific agent filename, such as an agent executable beneath the tool directory. It delegates to the common path-matching and retry pipeline.

### `stop_asset`

Stops processes running an asset binary within a tool directory. The target is built from the tool identifier and the platform-specific executable filename for the asset.

### `stop_process`

Stops one process identified by a numeric process ID. It uses the same retry and exit-verification behavior as path-based shutdown.

### `stop_tool_by_path`

Stops every process whose executable image matches a supplied executable path. This is used when an `InstalledTool` record contains a concrete executable path and is also useful for detached child processes.

### `stop_installed_tool`

Convenience method that derives the shutdown strategy from an `InstalledTool` record and delegates to `stop_for_installation`. The `allow_delete` flag is passed to service-manager shutdown for service installations.

### `stop_for_installation`

Selects behavior by `Installation` variant:

| Installation type | Shutdown strategy |
| --- | --- |
| `GuiApp` | Stop processes by the recorded executable path. |
| `Standard` | Stop by the recorded executable path when present, then stop processes from the tool’s agent path. |
| `Service` | Suspend service restart, ask the system service manager to stop the service, kill remaining processes by executable path when available, then restore restart behavior. |

For a service installation, a failure from the service manager is logged and does not prevent the fallback process-path cleanup. The result of the fallback cleanup is returned after restart suspension is restored.

### `start_service_tool`

Starts a service through the system service manager. If the start request fails, the method checks whether the installed tool process is nevertheless running. A running process is treated as a successful start because a service-control operation can report an error after the operating-system supervisor has already started the process. If no matching process is running, the original start error is returned.

### `is_installed_tool_running`

Builds the same effective target set used by installation shutdown and performs process discovery in a blocking task. It returns `true` when at least one matching process exists. For service installations without a recorded executable path, it falls back to the tool agent path rather than returning a blind negative result.

## Process Discovery And Matching

Process discovery is performed by `collect_matching_processes`:

1. Each requested target is normalized.
2. A second normalized target is created from the target’s resolved symlink path.
3. The current OpenFrame client process ID is excluded.
4. The process table is refreshed with command and executable information.
5. The executable image is taken from the process executable path, or from `argv[0]` when the executable path cannot be read.
6. A process is selected when its image matches the target according to `runs_from`.

Matching supports two forms:

- Absolute targets match an image that starts with the target path. This allows child binaries below an application or service directory to be found.
- Relative targets match the final path components. This supports tool-relative targets such as a tool directory and its agent executable.

Both the target and its `aside_path` are tested. This is important during replacement or update operations, where an aside copy can remain active while the primary executable is being swapped.

```mermaid
sequenceDiagram
    participant Request as Caller
    participant Kill as ToolKillService
    participant System as Process table
    participant Process as Target process
    Request->>Kill: stop_tool, stop_asset, or stop_tool_by_path
    Kill->>System: Refresh executable and command data
    System-->>Kill: Candidate processes
    Kill->>Kill: Normalize targets and exclude own PID
    Kill->>Kill: Match absolute, relative, and aside paths
    Kill->>Process: Request termination
    Kill->>System: Poll for process exit
    System-->>Kill: Exited or still present
    Kill-->>Request: Success or retry-limit error
```

## Termination And Retry Behavior

The common path is `stop_process_with_retry`:

1. `try_first_kill` refreshes the process table and checks whether the PID exists.
2. If present, it calls the platform `process_kill::terminate` operation.
3. The service polls for exit using `wait_for_process_exit` and the graceful-shutdown timeout from `config::service_stop`.
4. If the process remains, the service performs up to `MAX_KILL_RETRIES` additional attempts.
5. Each retry sends the same platform termination operation, but uses the force-kill timeout for verification.
6. A missing process during a retry is considered success because it may have exited between refreshes.
7. After the configured retry count is exhausted, the method returns an error identifying the process, description, and attempt count.

The polling interval, graceful timeout, force-kill timeout, and maximum retry count are configuration constants imported from `config::service_stop`:

- `PROCESS_CHECK_INTERVAL_MS`
- `GRACEFUL_SHUTDOWN_TIMEOUT_SECS`
- `FORCE_KILL_TIMEOUT_SECS`
- `MAX_KILL_RETRIES`

The source file calls the platform operation `terminate` for both the initial and retry phases. The distinction between phases is the waiting policy and retry handling, not a separate process-kill API in this module.

## Installation-Specific Flows

### GUI Application

A GUI application is stopped by its recorded executable path. This avoids relying on a conventional agent location and also allows the matching logic to include processes launched beneath an absolute application directory.

### Standard Tool

A standard tool can have both an explicit executable path and a conventional agent binary. Services Tool Kill first stops processes found at the explicit path, when one is recorded, and then stops processes found at the tool-relative agent path.

### Service Tool

Service shutdown is ordered to prevent automatic restart from racing with cleanup:

```mermaid
flowchart TD
    Begin["Begin service shutdown"] --> Suspend["Suspend service restart"]
    Suspend --> StopService["Request service-manager stop"]
    StopService --> PathKnown{{"Executable path recorded?"}}
    PathKnown -->|"Yes"| KillPath["Stop processes by executable path"]
    PathKnown -->|"No"| Restore["Restore restart behavior"]
    KillPath --> Restore
    Restore --> Result["Return cleanup result"]
```

If the service manager cannot stop the service, the failure is logged and cleanup continues. When an executable path is available, the module then searches for and stops detached processes that the service manager did not remove. Restart suspension is restored only after that process-path cleanup attempt.

## Start Verification

Starting a service uses a deliberately tolerant consistency check:

```mermaid
flowchart TD
    Start["Request service start"] --> Started{{"Start request succeeded?"}}
    Started -->|"Yes"| StartedOk["Return success"]
    Started -->|"No"| Running["Check installed-tool process targets"]
    Running --> ProcessFound{ "Process running?" }
    ProcessFound -->|"Yes"| TreatStarted["Treat service as started"]
    ProcessFound -->|"No"| ReturnError["Return start error"]
```

This avoids reporting a false failure when the service-control manager returns an error even though the service supervisor has brought the tool process up.

## Concurrency And Runtime Behavior

Process-table inspection is synchronous from the perspective of the `sysinfo` API, so discovery is moved into `tokio::task::spawn_blocking`. The asynchronous service methods remain responsive while process enumeration and refresh operations execute. Termination waits use Tokio sleeps rather than blocking the runtime thread.

The service itself contains no mutable state. Callers can clone it and use it from concurrent workflows, although higher-level tool-operation coordination is expected to prevent conflicting install, update, restart, and uninstall actions from racing with one another.

## Logging And Failure Semantics

The module uses structured tracing at these levels:

- `info` records target selection, discovered processes, termination attempts, successful exits, and completed cleanup.
- `warn` records failed termination requests, timeout observations, service-manager stop failures, and a service start error that is recovered by process verification.
- `error` records exhaustion of the configured retry count.

Path discovery returning no matching processes is successful and logged as such. A process that disappears before a retry is also successful. Errors are reserved for cases where a process remains active after all configured attempts, or where service start fails and no corresponding process is detected.

## Operational Considerations

- Process matching is path-based, not name-based. Renamed binaries or processes whose executable and `argv[0]` do not match the selected target are not selected by this module.
- Relative targets depend on the normalized trailing path components supplied by the tool layout.
- Service installations without an executable path can still be checked and stopped through the conventional agent path where that path is available.
- Service restart suspension is particularly important for uninstall and replacement workflows; without it, a supervisor could immediately recreate a process that the cleanup step just terminated.
- The module does not force deletion of files. The `allow_delete` option is passed to the system service adapter, while file and directory cleanup remain outside this module.

## Related Runtime Boundaries

Services Tool Kill is the shutdown boundary between higher-level client lifecycle workflows and platform-specific process or service controls. Its direct implementation source is maintained in the OpenFrame OSS Library, while the OpenFrame OSS Tenant supplies the client runtime and its surrounding configuration. For exact signatures and implementation changes, consult the [version-pinned source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_kill_service.rs).
