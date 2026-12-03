# Tool Kill Service

The Tool Kill Service is the process-lifecycle safety component used by the OpenFrame client to stop tool agents, assets, GUI applications, and service-backed tools. It discovers processes from executable paths, excludes the client process itself, attempts a normal termination, verifies that the process exits, and retries termination when necessary.

The module is implemented in the OpenFrame OSS Library and runs as part of the OpenFrame client supplied by this tenant. Its implementation is available in [`tool_kill_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_kill_service.rs). The tenant consumes the related client artifact through the `openframe_agent_lib` Cargo dependency.

## Purpose And Scope

The Tool Kill Service provides a single, installation-aware stopping policy for tools managed by the client. It handles three installation shapes:

- **GUI applications**, stopped by their registered executable path.
- **Standard tools**, stopped by both an optional registered executable path and the tool agent path.
- **Service tools**, stopped through the operating-system service manager and then checked for detached processes that remain alive.

The service does not own installation records, tool downloads, or tool registration. Instead, it receives an `InstalledTool` or an `Installation` value and coordinates process discovery, process termination, and service-manager operations.

Its central guarantees are:

1. The client process is never selected as a termination target.
2. Relative tool paths and absolute executable paths are matched differently to avoid accidental matches.
3. Symlink-resolved and normalized paths are considered during discovery.
4. A successful kill is verified by polling the process table.
5. Service restart behavior is suspended while a service process is being stopped.
6. A process that has already exited is treated as successfully stopped.

## Architectural Position

The Tool Kill Service sits between higher-level tool lifecycle operations and platform-specific process and service primitives. Tool installation, uninstallation, update, and restart workflows can use the service without needing to know how Windows, macOS, or Linux process termination is performed.

```mermaid
flowchart LR
    Lifecycle["Tool lifecycle workflows"] --> Kill["Tool Kill Service"]
    Kill --> Models["InstalledTool and Installation models"]
    Kill --> Discovery["sysinfo process discovery"]
    Kill --> Process["Platform process termination"]
    Kill --> Services["Platform service manager"]
    Kill --> Paths["Path normalization and aside-copy handling"]
    Process --> Result["Verified stopped or error"]
    Services --> Result
    Discovery --> Result
```

The implementation belongs to the `openframe-client-core` portion of the client library. The surrounding client contains related lifecycle services such as tool installation, tool restart, tool uninstallation, tool operations, and the tool run manager. This module supplies the stopping primitive those workflows need; it does not duplicate their state management or scheduling responsibilities.

## Public API

`ToolKillService` is a stateless, cloneable service. `new` constructs the service and `Default` delegates to it, so callers can create it directly or use the standard default-construction mechanism.

| Operation | Input | Behavior |
| --- | --- | --- |
| `new` | None | Creates a service instance. |
| `stop_tool` | Tool agent identifier | Stops processes running from the tool's agent path. |
| `stop_asset` | Asset identifier and tool identifier | Stops processes running from the asset executable path. |
| `is_installed_tool_running` | `InstalledTool` | Checks whether a process matches the installation's effective target set. |
| `start_service_tool` | `InstalledTool`, service name | Starts a service and accepts a start error when the tool is demonstrably running. |
| `stop_process` | Numeric process identifier and description | Stops one process using the normal-then-retry policy. |
| `stop_tool_by_path` | Executable path | Stops every matching process for that path. |
| `stop_installed_tool` | `InstalledTool`, deletion policy | Delegates to installation-specific stopping behavior. |
| `stop_for_installation` | Tool identifier, `Installation`, deletion policy | Applies the GUI, standard, or service stopping strategy. |

The internal helpers `stop_processes_running_from`, `stop_process_with_retry`, `try_first_kill`, `try_force_kill`, and `wait_for_process_exit` implement the shared termination algorithm.

## Installation-Specific Behavior

### GUI Applications

For `Installation::GuiApp`, the service uses the registered executable path as the authoritative target. This avoids relying on a conventional agent path for applications whose main process is the GUI executable.

### Standard Tools

For `Installation::Standard`, the service first stops processes found at the optional registered executable path. It then stops processes from the conventional agent path derived from the tool agent identifier. This two-target strategy covers both a known executable and the tool's managed agent process.

### Service Tools

For `Installation::Service`, the service performs the following sequence:

1. Suspends service restart behavior.
2. Requests that the operating-system service manager stop the service.
3. Continues even when the service-manager stop reports an error, because detached child processes may still need to be terminated.
4. Stops remaining processes by executable path when a path is registered.
5. Restores the service restart behavior after process cleanup.
6. Returns the result of the executable-path cleanup.

The restart suspension is important: killing a service process while its supervisor is still configured to restart it can result in an immediate respawn. The implementation therefore keeps the suspension active until path-based cleanup has completed.

```mermaid
flowchart TD
    Start["Stop installed tool"] --> Kind{"Installation kind?"}
    Kind -->|"GUI application"| Gui["Stop by executable path"]
    Kind -->|"Standard"| StandardPath["Stop registered executable when present"]
    StandardPath --> StandardAgent["Stop conventional agent path"]
    Kind -->|"Service"| Suspend["Suspend service restart"]
    Suspend --> StopService["Request service stop"]
    StopService --> ServicePath["Stop remaining processes by path"]
    ServicePath --> Restore["Restore service restart"]
    Gui --> Done["Return result"]
    StandardAgent --> Done
    Restore --> Done
```

## Process Discovery

Process discovery is performed by `collect_matching_processes`. The helper receives one or more target paths and creates a comparison set containing:

- Each normalized target.
- The normalized result of resolving symlinks for each target.

The current client process identifier is excluded explicitly. The process table is refreshed with command-line and executable information. For each process, the service uses the executable path when available and falls back to the first command-line argument when the executable path cannot be read.

A process is selected when `runs_from` reports a match. Absolute targets match when the process image starts with the target path. Relative targets match when the process image ends with the target's path components. The matcher also considers the target's aside copy, which supports update and replacement workflows that temporarily preserve an executable beside its primary path.

```mermaid
flowchart TD
    Targets["Target paths"] --> Normalize["Normalize paths"]
    Normalize --> Symlinks["Add symlink-resolved paths"]
    Symlinks --> Refresh["Refresh process table"]
    Refresh --> Image["Read executable or argv[0]"]
    Image --> Self{"Own process?"}
    Self -->|"Yes"| Ignore["Ignore process"]
    Self -->|"No"| Match{"Matches target or aside copy?"}
    Match -->|"No"| Ignore
    Match -->|"Yes"| Found["Collect PID and image"]
```

This approach is deliberately broader than comparing a single string. It accounts for executable aliases, symlinks, platform executable suffix normalization, and detached child processes that remain associated with a tool's installation directory.

## Termination And Verification

Each selected process is stopped independently. The termination algorithm is:

1. Refresh the process table.
2. If the process is absent, report success for that process because it has already exited.
3. Send the platform termination request through `process_kill::terminate`.
4. Poll for process disappearance for `GRACEFUL_SHUTDOWN_TIMEOUT_SECS`.
5. If the process exits, report success.
6. If it remains, perform up to `MAX_KILL_RETRIES` additional termination attempts.
7. After each retry, poll for up to `FORCE_KILL_TIMEOUT_SECS`.
8. Wait one second between retries when another attempt remains.
9. Return an error after all configured attempts fail.

The service uses `PROCESS_CHECK_INTERVAL_MS` to control the polling interval. These values are supplied by the client configuration module rather than hard-coded in the service, allowing the lifecycle policy to be configured centrally.

```mermaid
sequenceDiagram
    participant Caller
    participant Kill as Tool Kill Service
    participant Table as Process Table
    participant OS as Platform Kill API

    Caller->>Kill: stop_process or stop by target
    Kill->>Table: Find matching process
    Table-->>Kill: PID and executable image
    Kill->>OS: Send termination request
    Kill->>Table: Poll for process exit
    alt Process exits within graceful timeout
        Table-->>Kill: Process absent
        Kill-->>Caller: Success
    else Process remains active
        loop Configured retry count
            Kill->>OS: Send retry termination request
            Kill->>Table: Poll for process exit
            Table-->>Kill: Exit or still present
        end
        alt Process exits after retry
            Kill-->>Caller: Success
        else Process remains active
            Kill-->>Caller: Error
        end
    end
```

Although the implementation uses the same platform termination primitive for the initial and retry phases, the phases have different timeout and logging semantics. The first attempt is treated as a graceful shutdown opportunity, while subsequent attempts are recorded as force-kill attempts.

## Running-State Checks

`is_installed_tool_running` mirrors the target selection used by `stop_for_installation`:

- GUI applications use their registered executable path.
- Standard tools use the registered executable path when present and always include the conventional agent path.
- Service tools use their registered executable path when present. If no path is registered, the conventional agent path is used instead of returning a blind negative result.

The process scan runs inside `tokio::task::spawn_blocking` because process-table inspection and path operations are blocking work. A task-join failure is converted to `false`, making the check conservative from the caller's perspective without propagating a runtime task error.

## Service Start Semantics

`start_service_tool` first delegates to the platform service manager. If the start operation succeeds, it returns success immediately. If the service manager reports an error, the service performs an independent running-state check:

- If the tool process is running, the start is treated as successful. This covers cases where the service manager returns an error even though the operating-system supervisor started the process.
- If the tool process is not running, the original start error is returned.

This behavior prevents a false failure when the observable outcome is correct while still surfacing a genuine failed start.

## Asynchronous Execution Model

The public stopping methods are asynchronous because they wait for process termination and interact with asynchronous platform service operations. Process discovery is moved to a blocking worker, while timeout waits use Tokio timers. The design therefore avoids blocking the async runtime during potentially expensive process-table refreshes.

A single `ToolKillService` instance contains no mutable lifecycle state. The service can be cloned and shared by higher-level workflows. Process-specific state, including the PID being retried and its description, remains local to each operation.

## Dependencies And Collaboration

The module collaborates with the following components shown in the client module tree:

- **Client configuration** supplies `FORCE_KILL_TIMEOUT_SECS`, `GRACEFUL_SHUTDOWN_TIMEOUT_SECS`, `MAX_KILL_RETRIES`, and `PROCESS_CHECK_INTERVAL_MS`.
- **Installed tool models** provide `InstalledTool` and the `Installation` variants used to choose targets.
- **Directory management** supplies platform-specific agent and executable filenames.
- **Process-kill support** abstracts the operating-system termination operation.
- **System-service support** starts, stops, suspends, and restores service-manager behavior.
- **Executable normalization** standardizes image paths before matching.
- **Aside-path support** identifies temporary or replacement executable copies.
- **`sysinfo`** provides process enumeration, executable paths, command-line arguments, and process existence checks.
- **Tokio** supplies asynchronous timers and blocking-task execution.
- **Tracing** records discovery, retry, success, and failure events.

The module is therefore a coordination layer rather than a platform implementation. Platform-specific behavior remains behind the process and system-service abstractions.

## Error Handling And Observability

A stop operation succeeds when no matching process exists, when a process exits after the initial termination request, or when it exits after a retry. It returns an error when a termination request repeatedly fails or a process remains present after all configured retries.

The service logs:

- The target description and path.
- Each discovered process, including PID and executable image.
- The number of processes selected for stopping.
- Whether a process exited during each wait phase.
- Failed termination requests and retry attempts.
- Service-manager failures that are being bypassed in favor of process cleanup.
- Final failure after the retry budget is exhausted.

Descriptions such as `tool: <id>`, `asset: <id> (tool: <id>)`, and `path: <path>` make process-level messages attributable to the originating lifecycle operation.

## Operational Considerations

### Relative And Absolute Paths

Relative targets are matched by their trailing path components, which is appropriate for conventional tool paths under the client tools directory. Absolute targets use prefix matching, allowing child processes launched beneath an installation directory to be found. Callers should provide a sufficiently specific absolute executable or installation path to avoid selecting unrelated descendants.

### Detached Children

Stopping a parent service process does not guarantee that all child processes exit. Service installations therefore perform a second path-based scan after the service-manager request. The same path-based operation can be used directly through `stop_tool_by_path` when a lifecycle workflow has a known executable path.

### Already-Exited Processes

A process can disappear between discovery and termination. The retry logic treats a missing process as success, avoiding unnecessary failures caused by normal races between process enumeration and termination.

### Service Restart Races

Service installations suspend restart behavior before stopping and restore it only after remaining executable-path processes have been handled. If the service-manager stop itself fails, the process cleanup still runs, and the suspension remains part of the guarded sequence.

## Integration Flow

A typical update or uninstall workflow uses the service as a bounded operation inside a larger lifecycle transaction:

```mermaid
flowchart LR
    Request["Update or uninstall request"] --> Load["Load installed tool"]
    Load --> Stop["Tool Kill Service"]
    Stop --> Verify["Verify process absence"]
    Verify --> Operation["Continue lifecycle operation"]
    Stop --> Failure["Return termination error"]
    Failure --> Recovery["Caller decides retry or recovery"]
```

The Tool Kill Service does not delete files, alter installed-tool records, or restart tools after stopping them. Those responsibilities belong to the surrounding installation, uninstallation, restart, and run-management services. Keeping those concerns separate lets callers choose whether stopping is preparatory to replacement, removal, migration, or a controlled restart.

## Source And Version Context

The documented implementation is supplied by the OpenFrame OSS Library at the pinned library revision shown in the source link above. The tenant's ecosystem metadata records the OpenFrame OSS Library Maven dependencies at version `7.0.11` and the client-side Rust artifact as `openframe_agent_lib` version `v0.0.5`. The Tool Kill Service code itself is the Rust client-library component used at runtime by the tenant's OpenFrame client.
