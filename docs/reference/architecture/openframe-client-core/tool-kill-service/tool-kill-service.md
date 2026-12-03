# Tool Kill Service

The Tool Kill Service is the process-lifecycle component used by the OpenFrame client to stop tool agents, assets, GUI applications, and service-backed tools. It belongs to the `openframe_agent_lib` client library in the OpenFrame OSS Library and runs inside this repository's OpenFrame client application.

The service provides a single, asynchronous stopping strategy across supported operating systems. It discovers processes by executable path, attempts a normal termination, verifies that each process exits, retries when necessary, and coordinates with the operating system service manager for service installations.

Source implementation: [Tool Kill Service in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_kill_service.rs)

## Purpose And Scope

The Tool Kill Service protects installation, update, restart, and uninstall workflows from files or processes that remain active. It handles these installation forms:

- **GUI applications:** stops the executable registered for the application.
- **Standard tools:** stops an explicitly registered executable when available, then stops the tool agent binary under the tool directory.
- **Service tools:** suspends service restart behavior, asks the system service manager to stop the service, kills remaining processes by executable path, and restores restart behavior.

The service does not own tool installation metadata or process execution. It consumes `InstalledTool` and `Installation` models, uses platform process and service adapters, and reports failures through `anyhow::Result`.

## Architectural Position

The implementation is supplied by the OpenFrame OSS Library artifact `openframe_agent_lib` and assembled into the OpenFrame client. Its direct collaborators are platform abstractions and client models.

```mermaid
flowchart LR
    Caller["Client Lifecycle Caller"] --> Kill["Tool Kill Service"]
    Kill --> Models["Installed Tool And Installation Models"]
    Kill --> Process["Process Discovery And Termination"]
    Kill --> Service["Operating System Service Manager"]
    Kill --> Paths["Tool Directory And Binary Naming"]
    Process --> OS["Operating System Processes"]
    Service --> Services["Managed Tool Services"]
```

### Library Ownership

The module is defined in the OpenFrame OSS Library at version `7.0.11` for the Maven-facing tenant dependency graph, while the client code identifies the Rust library artifact as `openframe_agent_lib`. The source file is therefore library-owned, but its runtime behavior is part of the client application assembled by OpenFrame OSS Tenant.

### Main Components

| Component | Responsibility |
| --- | --- |
| `ToolKillService` | Public facade for stopping tools, assets, paths, and individual processes. |
| `InstalledTool` | Describes a tool and its installation variant. |
| `Installation` | Selects GUI application, standard, or service behavior. |
| `system_service` | Starts, stops, suspends, and restores operating system service behavior. |
| `process_kill` | Sends the platform-specific termination operation. |
| `DirectoryManager` | Supplies platform-specific agent and executable names. |
| `sysinfo` | Enumerates processes and refreshes process state during verification. |
| `aside_path` and `normalize_exe` | Support matching staged, copied, symlinked, and platform-normalized executable paths. |

## Public API

### Construction

`new` creates the stateless `ToolKillService`. The type implements `Default` by delegating to `new`, and it is `Clone`, allowing callers to place a service handle into asynchronous workflows without shared mutable state.

### Tool And Asset Operations

- `stop_tool(tool_id)` derives the tool's agent path and stops every matching process.
- `stop_asset(asset_id, tool_id)` derives the asset executable path inside the tool directory and stops every matching process.
- `stop_tool_by_path(executable_path)` stops processes identified by an explicit executable path.
- `stop_process(pid, description)` applies the retrying termination procedure to one process ID.

### Installation-Aware Operations

- `stop_installed_tool(tool, allow_delete)` delegates to `stop_for_installation` using the tool's identifier and installation metadata.
- `stop_for_installation(tool_agent_id, installation, allow_delete)` selects the correct stopping strategy for the installation variant.
- `is_installed_tool_running(tool)` checks whether any process matches the same target set used by installation stopping.
- `start_service_tool(tool, service_name)` starts a service and treats an already-running process as success when the service-manager call reports an error.

## Process Discovery And Matching

Process discovery is performed in a blocking task so that process enumeration does not block the asynchronous runtime. The service requests command-line and executable information from `sysinfo`, excludes its own process ID, and converts each process into an executable image.

If the operating system does not expose the executable path, the first command-line argument is used as a fallback. Both the target and discovered image are normalized before comparison. For each target, the service also considers the resolved target path when symlink resolution is possible.

Matching supports three important cases:

1. An absolute target matches the executable itself or any executable below that target path.
2. A relative target matches the final path components, which supports tool-directory-relative agent and asset paths.
3. An executable staged beside the target through `aside_path` is also considered a match.

```mermaid
flowchart TD
    Start["Start Process Discovery"] --> Targets["Normalize Target Paths"]
    Targets --> Refresh["Refresh Executable And Command Data"]
    Refresh --> Exclude["Exclude Current Client Process"]
    Exclude --> Image["Read Executable Or argv[0]"]
    Image --> Normalize["Normalize Process Image"]
    Normalize --> Match{{"Matches Target Or Aside Copy?"}}
    Match -->|"Yes"| Collect["Collect PID And Image"]
    Match -->|"No"| Next["Inspect Next Process"]
    Collect --> Next
    Next --> More{{"More Processes?"}}
    More -->|"Yes"| Image
    More -->|"No"| Finish["Return Matching Processes"]
```

## Installation Strategies

### GUI Application

For `Installation::GuiApp`, the service uses the registered executable path. It does not derive an agent path because the GUI application's executable is the authoritative process target.

### Standard Tool

For `Installation::Standard`, the service first stops processes from the optional registered executable path. It then stops processes from the tool-relative agent path. This two-stage approach covers both a separately registered executable and the standard agent binary.

### Service Tool

For `Installation::Service`, the service performs an ordered shutdown:

1. Request restart suspension from the system service adapter.
2. Ask the service manager to stop the named service, passing through `allow_delete`.
3. Continue even if the service-manager stop reports an error.
4. Stop remaining detached processes by executable path when a path is registered.
5. Restore the service's restart behavior only after process cleanup finishes.

The final process-kill result is returned. A service-manager failure is logged and does not by itself abort the cleanup sequence, because a detached child may still be running and the service manager may be unavailable or inaccurate.

```mermaid
sequenceDiagram
    participant Caller as Client Lifecycle Caller
    participant Kill as Tool Kill Service
    participant Manager as Service Manager
    participant Process as Process Operations
    Caller->>Kill: stop_installed_tool(tool, allow_delete)
    Kill->>Kill: Select installation strategy
    Kill->>Manager: suspend_restart(service)
    Kill->>Manager: stop_service(service, allow_delete)
    Manager-->>Kill: Success or error
    Kill->>Process: Stop remaining processes by path
    Process-->>Kill: Verified result
    Kill->>Manager: restore restart behavior
    Kill-->>Caller: Result
```

## Termination And Retry Workflow

Every selected process is stopped independently. The service first checks whether the process is still present, then calls the platform termination adapter and waits for the process to disappear. If the process does not exit within the graceful timeout, the service repeats termination attempts using the force-kill timeout and the configured retry limit.

A process that is already absent during a force attempt is treated as successfully stopped. If all attempts fail, the operation returns an error containing the process ID, description, and retry count.

```mermaid
stateDiagram-v2
    [*] --> Discovered
    Discovered --> GracefulTermination
    GracefulTermination --> Stopped: Process exits
    GracefulTermination --> ForceTermination: Timeout or kill error
    ForceTermination --> Stopped: Process exits or is absent
    ForceTermination --> RetryWait: Still running
    RetryWait --> ForceTermination: Retry remains
    RetryWait --> Failed: Retry limit reached
    Stopped --> [*]
    Failed --> [*]
```

### Verification Timing

The service uses configuration constants from `config::service_stop`:

- `GRACEFUL_SHUTDOWN_TIMEOUT_SECS` limits the initial termination wait.
- `FORCE_KILL_TIMEOUT_SECS` limits each force-termination wait.
- `MAX_KILL_RETRIES` bounds repeated force attempts.
- `PROCESS_CHECK_INTERVAL_MS` controls how often process existence is refreshed.

The exact values are intentionally kept in configuration rather than embedded in the service, allowing lifecycle timing to be tuned without changing the stopping algorithm.

## Running-State Checks

`is_installed_tool_running` mirrors the target selection used by `stop_for_installation`:

| Installation | Running-state targets |
| --- | --- |
| GUI application | Registered executable path. |
| Standard tool | Optional registered executable path and tool-relative agent path. |
| Service tool | Registered executable path, or the tool-relative agent path when no path is registered. |

The check runs process enumeration in `spawn_blocking` and returns `false` if the blocking task cannot be joined successfully. This makes the method safe for callers that need a conservative boolean health check without propagating a task-join failure.

## Service Start Semantics

`start_service_tool` first delegates to the platform service manager. If that call succeeds, the operation succeeds immediately. If it fails, the service checks whether the installed tool process is already running. A running process is treated as a successful start because a service-control-manager error can occur after the operating system has already launched the service. Only when the start call fails and no matching process is running does the method return the original error.

This behavior avoids false negatives during service startup while retaining a verifiable failure path when the tool is not actually running.

## Error Handling And Observability

The service uses structured and human-readable tracing at each lifecycle stage:

- `info` records discovery, selected processes, termination attempts, waits, and successful completion.
- `warn` records failed termination calls, timeout transitions, service-manager failures, and retry activity.
- `error` records exhaustion of all configured termination attempts.

Process-level stopping returns `anyhow::Result<()>`. Discovery of no matching processes is successful and logged as a no-op. A failure is returned when an identified process remains alive after all retry attempts or when a required process operation cannot complete.

## Concurrency And Safety Considerations

- Process enumeration and refresh operations run in blocking tasks because they interact with system process state.
- The service excludes its own process ID, preventing accidental self-termination when paths overlap.
- Each process is handled sequentially after discovery, simplifying verification and reducing competing termination operations.
- Service restart suspension remains active while remaining processes are killed, preventing an operating system supervisor from immediately recreating a process during cleanup.
- Path normalization and symlink-aware matching reduce misses caused by platform-specific executable spelling or staged binaries.

## Integration Flow

The Tool Kill Service is typically involved at lifecycle boundaries rather than during steady-state tool execution. Installation, update, restart, and uninstall workflows can use the installation-aware methods, while lower-level process management can use path- or PID-based methods.

```mermaid
flowchart TD
    Lifecycle["Tool Lifecycle Operation"] --> Metadata["Read Installed Tool Metadata"]
    Metadata --> Select["Select Installation Strategy"]
    Select --> Discover["Discover Matching Processes"]
    Discover --> None{{"Any Matches?"}}
    None -->|"No"| Complete["Complete Successfully"]
    None -->|"Yes"| Stop["Terminate Each Process"]
    Stop --> Verify{{"Process Exited?"}}
    Verify -->|"Yes"| More{{"More Matches?"}}
    Verify -->|"No"| Retry["Retry Force Termination"]
    Retry --> Verify
    More -->|"Yes"| Stop
    More -->|"No"| Complete
```

## Testing Considerations

The source file declares a companion test module at `tool_kill_service_tests.rs`. A complete test strategy should cover:

- Relative agent and asset path construction.
- Absolute, relative, symlink-resolved, and aside-copy process matching.
- Exclusion of the current client process.
- Missing executable metadata for service installations.
- Graceful termination followed by force retries.
- Processes that exit before a retry begins.
- Service-manager failure followed by successful process detection.
- Restoration of suspended service restart behavior after path cleanup.
- Correct propagation of a final process-stop failure.

## Operational Summary

The Tool Kill Service is a focused, stateless coordination layer. Its central guarantee is not merely that a termination signal was sent, but that targeted processes are repeatedly checked until they exit or the configured retry policy is exhausted. By combining installation-aware target selection, platform service control, normalized path matching, and explicit post-kill verification, it provides a reliable foundation for safe tool updates, replacements, restarts, and removals.
