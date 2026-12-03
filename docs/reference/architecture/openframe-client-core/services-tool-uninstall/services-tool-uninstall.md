# Services Tool Uninstall

The Services Tool Uninstall module removes managed tools from an OpenFrame client host. It coordinates process shutdown, tool-provided uninstall commands, service deregistration, filesystem cleanup, platform-specific GUI cleanup, and removal of the client-side records that describe the tool.

The implementation is supplied by the OpenFrame OSS Library `openframe_agent_lib` and is executed by the OpenFrame client in this repository. The implementation source is available in [tool_uninstall_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_uninstall_service.rs).

## Module Role

Services Tool Uninstall is an orchestration service rather than a package manager. It does not determine which tools should be removed or define the tool-specific uninstall syntax. Instead, it consumes an `InstalledTool` record, resolves the configured command arguments, invokes the installed executable when appropriate, and removes the local state associated with the tool.

The service supports two operating modes:

- **Reserved-tool uninstall** removes one identified tool and then removes its local directory, connection record, installed-tool record, and running-tool state.
- **Bulk uninstall** enumerates every installed tool and attempts each uninstall independently, allowing later tools to continue when an earlier tool fails.

The service is constructed with collaborators for installed-tool persistence, command parameter expansion, process termination, directory management, and tool-connection persistence.

## Architecture Overview

```mermaid
flowchart LR
    Request["Uninstall Request"] --> Service["ToolUninstallService"]
    Service --> Records["InstalledToolsService"]
    Service --> Resolver["ToolCommandParamsResolver"]
    Service --> Kill["ToolKillService"]
    Service --> Directories["DirectoryManager"]
    Service --> Connections["ToolConnectionService"]
    Service --> Runner["Installed Tool Executable"]
    Service --> Platform["Platform Cleanup"]
    Service --> RunManager["ToolRunManager"]
```

### Collaborator Responsibilities

| Collaborator or component | Responsibility in uninstall processing |
| --- | --- |
| `ToolUninstallService` | Coordinates the complete uninstall lifecycle and applies failure policy. |
| `InstalledToolsService` | Reads installed-tool records and deletes the record after reserved-tool cleanup. |
| `ToolCommandParamsResolver` | Replaces command placeholders before the uninstall executable is launched. |
| `ToolKillService` | Stops the managed tool, its child processes, assets such as `osqueryd`, and processes holding tool paths. |
| `DirectoryManager` | Resolves the tool executable and tool directory used during command execution and cleanup. |
| `ToolConnectionService` | Removes the persisted connection associated with a reserved tool. |
| `ToolRunManager` | Clears the client-side running-tool marker after a reserved uninstall completes. |
| `system_service` | Removes a leftover operating-system service for service-installed tools. |
| Platform cleanup helpers | Remove macOS application bundles and Windows GUI autorun registration when applicable. |

## Data And State Boundaries

The primary input is an `InstalledTool`. Its installation variant determines cleanup behavior:

- A standard installation supplies an executable path used to launch the uninstall command.
- A service installation additionally carries a service name. The service is removed after the tool uninstall attempt, even when that removal only produces a warning.
- A GUI application installation may require removal of a macOS `.app` bundle and, on Windows, removal from autorun.

The `tool_agent_id` is the correlation key for logs, persisted records, process cleanup, command parameter resolution, and tool-directory lookup. Fleet-related identifiers receive additional cleanup for the Orbit directory and `osqueryd`.

```mermaid
flowchart TD
    Tool["InstalledTool"] --> Kind{{"Installation Kind?"}}
    Kind -->|"Standard"| Standard["Executable And Tool Directory"]
    Kind -->|"Service"| Service["Executable And Operating-System Service"]
    Kind -->|"GUI App"| Gui["Executable And Platform GUI State"]
    Standard --> Cleanup["Process And Filesystem Cleanup"]
    Service --> Cleanup
    Gui --> Cleanup
    Cleanup --> Record["Local Tool Records"]
```

## Reserved-Tool Uninstall

`uninstall_reserved` is the complete path for removing one tool identified by `tool_agent_id`.

1. The service looks up the installed-tool record.
2. If no record exists, it logs that the tool is not installed and returns success. This makes repeated removal requests idempotent at the record lookup boundary.
3. It calls the shared tool-and-service uninstall routine.
4. It resolves the tool directory and stops processes beneath that directory.
5. It removes the directory with retry behavior.
6. For Fleet-related tools, it attempts to stop `osqueryd` and removes the leftover Orbit state directory when present.
7. It attempts to delete the tool connection. A connection deletion failure is logged as a warning and does not abort the operation.
8. It deletes the installed-tool record. Failure here is returned to the caller because the local inventory must not silently claim a completed removal.
9. It clears the running-tool state through `ToolRunManager`.
10. It logs successful completion.

The directory removal and installed-tool record deletion are stricter than connection deletion. This distinction preserves the ability to retry or diagnose an incomplete local removal while treating a missing connection as recoverable cleanup.

## Bulk Uninstall

`uninstall_all` performs a best-effort sweep:

1. It retrieves all installed tools.
2. An empty inventory is treated as a successful no-op.
3. It processes tools in the order returned by `InstalledToolsService`.
4. For each tool, it runs the tool command and service cleanup routine.
5. If one tool fails, it logs the error and continues with the remaining tools.
6. After the loop, it returns success unless inventory retrieval itself failed.

Bulk uninstall deliberately does not perform the complete reserved-tool bookkeeping sequence. In particular, the shown implementation does not delete each tool connection or installed-tool record, clear each running-tool marker, or remove each tool directory after the command phase. Those stronger local-state and directory operations belong to `uninstall_reserved`.

```mermaid
flowchart TD
    Start["Start Bulk Uninstall"] --> Load["Load Installed Tools"]
    Load --> Empty{{"Any Tools?"}}
    Empty -->|"No"| Done["Return Success"]
    Empty -->|"Yes"| Next["Select Next Tool"]
    Next --> Attempt["Stop, Uninstall, And Remove Service"]
    Attempt --> Result{{"Succeeded?"}}
    Result -->|"Yes"| Continue["Log Success"]
    Result -->|"No"| Warn["Log Warning And Continue"]
    Continue --> More{{"More Tools?"}}
    Warn --> More
    More -->|"Yes"| Next
    More -->|"No"| Done
```

## Single-Tool Execution Flow

The shared `uninstall_tool` method enforces the tool-level sequence.

### Stop Running Processes

The service first calls `ToolKillService::stop_installed_tool` with forced stopping enabled. Failure to stop the primary tool process aborts the single-tool uninstall attempt.

For tool identifiers containing `fleet`, the service also stops the `osqueryd` asset. This is a targeted compatibility path for Fleet-related installations. Non-Fleet tools do not receive this extra asset operation.

### Resolve The Uninstall Command

The configured `uninstallation_command_args` are inspected next. If the list is absent or empty, no command is launched. The service still performs GUI bundle and autorun cleanup before returning success.

When arguments exist, `ToolCommandParamsResolver` expands placeholders using the tool identifier and related client context. Failure to resolve parameters aborts the operation before a process is started.

### Locate The Executable

The executable path is derived from `DirectoryManager` and the installation's executable path. If the executable does not exist, the service logs a warning, skips command execution, performs GUI cleanup, and returns success. This treats a missing executable as a cleanup-compatible state rather than a command failure.

### Launch And Monitor The Command

The executable is launched with the processed arguments and with both standard output and standard error piped. The child process is configured with kill-on-drop behavior.

Output is consumed asynchronously in chunks. Lines are emitted at newline or carriage-return boundaries with a tool-specific prefix, allowing command output to be correlated with the uninstall operation without buffering the entire process output in memory.

The command has a 90-second wait timeout. The outcomes are:

- A successful exit code continues to post-command cleanup.
- A non-zero exit code returns an error immediately.
- A wait error returns an error after output-drain handling.
- A timeout attempts to kill the child, drains remaining output, and returns a timeout error containing the configured limit.

After the child exits, each output reader is given up to five seconds to finish. If a descendant keeps a pipe open, the reader task is abandoned after that limit and a warning is logged.

### Post-Command Cleanup

After a successful command, the service:

1. Stops remaining processes associated with the executable path.
2. Removes a macOS GUI application bundle when the installation is a GUI app.
3. Unregisters Windows GUI autorun when the installation is a GUI app.
4. Returns success to the caller.

The post-command process cleanup is best effort: a failure is logged, but it does not change the command's successful result.

## Service And Platform Cleanup

`uninstall_tool_and_service` always evaluates the installation variant after the tool-level uninstall attempt. For service installations, it calls `system_service::remove_service` using the configured service name. A failure to remove a leftover service is logged as a warning, while the original tool-uninstall result is preserved.

Platform-specific behavior is compiled conditionally:

- **macOS:** GUI application installations can have their `.app` bundle removed.
- **Windows:** GUI application installations can be removed from autorun, and failed process launches can include file-lock diagnostics.
- **Other platforms:** GUI bundle cleanup is a no-op, while common executable and directory cleanup remains available.

Fleet-related reserved-tool cleanup additionally targets the Orbit directory. Before removing that directory, the service attempts to stop `osqueryd` and processes running beneath the Orbit path. The directory is removed with retries, but failures are warnings because Orbit cleanup is ancillary to the main record and tool cleanup path.

## Failure And Idempotency Semantics

The module distinguishes between fatal and recoverable failures.

### Fatal For The Current Operation

- Installed-tool inventory cannot be loaded for bulk uninstall.
- The primary tool process cannot be stopped.
- Uninstall command arguments cannot be resolved.
- The uninstall executable cannot be started.
- The uninstall command cannot be awaited.
- The uninstall command times out.
- The uninstall command exits unsuccessfully.
- Reserved-tool directory removal fails.
- Reserved-tool installed-record deletion fails.

### Logged And Recoverable

- No installed record exists for a reserved uninstall.
- No uninstall command is configured.
- The executable is already absent.
- A service cannot be removed after the main uninstall attempt.
- A tool connection cannot be deleted.
- Detached processes remain after command completion.
- GUI bundle or autorun cleanup fails.
- Fleet Orbit state cleanup fails.

A reserved uninstall is safe to repeat when the installed record has already been deleted: the operation returns success without attempting further work. A bulk uninstall is resilient across tools because one tool's error does not stop the sweep.

## Observability

The service uses structured tracing with the tool identifier attached to instrumented operations. Important events include:

- inventory size and empty-inventory decisions;
- process-stop and Fleet `osqueryd` handling;
- resolved uninstall arguments and executable path;
- command output from standard output and standard error;
- command duration and exit status;
- timeout and pipe-drain warnings;
- service, process, directory, connection, and record cleanup outcomes.

Command arguments are included in debug and informational messages after parameter processing. Operators should treat those logs as potentially sensitive when uninstall arguments contain environment-specific values.

## Operational Summary

Services Tool Uninstall provides the client-side removal boundary for managed tools. Its central invariant is that a tool command must not run while the managed process is still active. Once that invariant is satisfied, the module delegates tool-specific removal to the installed executable and performs platform-aware cleanup around it.

For a single reserved tool, use the complete `uninstall_reserved` path when local inventory, connections, directories, and running state must be reconciled. For shutdown or broad cleanup workflows, `uninstall_all` provides a continuing best-effort command sweep, with per-tool failures recorded in logs rather than stopping the entire operation.
