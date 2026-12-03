# Tool Uninstall Service

The Tool Uninstall Service coordinates removal of an installed tool from an OpenFrame client. It stops the tool and related processes, resolves and runs the tool's uninstall command when one is configured, removes platform-specific leftovers, and cleans up local tool state.

The implementation belongs to the OpenFrame OSS Library and is consumed at runtime by the OpenFrame client. The documented source is [`tool_uninstall_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_uninstall_service.rs).

## Responsibilities

The Tool Uninstall Service has two public workflows:

- `uninstall_reserved` performs a complete removal for one tool identified by its tool agent ID. It also removes the tool directory, connection record, installed-tool record, and active run state.
- `uninstall_all` processes every installed tool and runs the uninstall workflow for each one. A failure for one tool is logged and does not prevent subsequent tools from being processed.

The service also handles cleanup that is not necessarily performed by a tool's own uninstall command:

- stopping the installed tool before invoking its uninstaller,
- stopping the `osqueryd` asset for Fleet-related tools,
- removing leftover Windows services,
- terminating processes that survive the uninstall command,
- removing macOS application bundles,
- unregistering GUI application autorun on Windows,
- removing Fleet Orbit state when a complete single-tool uninstall is requested, and
- streaming uninstall command output into structured logs.

## Architecture Overview

`ToolUninstallService` is an orchestration layer. It does not implement process discovery, directory policy, command-argument substitution, tool-record persistence, or platform service management itself. Instead, it coordinates those responsibilities through injected collaborators.

```mermaid
flowchart LR
    Caller["Client Workflow"] --> Service["Tool Uninstall Service"]
    Service --> Records["Installed Tools Service"]
    Service --> Params["Tool Command Params Resolver"]
    Service --> Kill["Tool Kill Service"]
    Service --> Dirs["Directory Manager"]
    Service --> Connections["Tool Connection Service"]
    Service --> Runs["Tool Run Manager"]
    Service --> Platform["Platform Cleanup"]
    Service --> Command["Tool Uninstall Command"]
    Command --> Logs["Structured Logs"]
```

### Collaborators

| Collaborator | Role in Uninstallation |
| --- | --- |
| `InstalledToolsService` | Retrieves one installed tool or all installed tools, and deletes the record during `uninstall_reserved`. |
| `ToolCommandParamsResolver` | Replaces supported placeholders in the configured uninstall argument list before execution. |
| `ToolKillService` | Stops the installed tool, stops processes by executable or directory path, and handles the Fleet `osqueryd` asset. |
| `DirectoryManager` | Resolves the tool folder and the executable path used to launch the uninstall command. |
| `ToolConnectionService` | Removes the tool connection record during complete single-tool cleanup. |
| `ToolRunManager` | Clears the running-tool marker after a successful complete single-tool uninstall. |
| `system_service` | Removes a leftover operating-system service for service-installed tools. |
| Platform cleanup helpers | Remove macOS application bundles, Windows autorun registration, and Fleet Orbit state where applicable. |

## Construction And State

`ToolUninstallService::new` receives five service dependencies and stores them in a cloneable service value:

- installed-tool persistence,
- uninstall command parameter resolution,
- process termination,
- directory resolution, and
- tool connection persistence.

The service contains no mutable uninstall queue. Each operation obtains the current installed-tool records from `InstalledToolsService`, so the persistence layer remains the source of truth for which tools are installed.

## Single-Tool Uninstallation

The `uninstall_reserved` workflow is the complete cleanup path for a reserved operation. It is instrumented with the target tool ID and receives a `ToolOpGuard`, which represents the caller's operation reservation. The guard is intentionally held for the duration of the operation, although this module does not inspect it directly.

```mermaid
flowchart TD
    Start["uninstall_reserved"] --> Lookup["Look up installed tool"]
    Lookup -->|"Missing"| Noop["Log no-op and return success"]
    Lookup -->|"Found"| Uninstall["Run uninstall command workflow"]
    Uninstall --> ServiceCleanup["Remove leftover operating-system service"]
    ServiceCleanup --> StopFolder["Stop processes under tool folder"]
    StopFolder --> RemoveFolder["Remove tool folder with retry"]
    RemoveFolder --> Fleet["Remove Fleet Orbit state when applicable"]
    Fleet --> Connection["Delete tool connection"]
    Connection --> Record["Delete installed-tool record"]
    Record --> RunState["Clear running-tool state"]
    RunState --> Done["Return success"]
```

The steps are:

1. Look up the installed tool by `tool_agent_id`.
2. Return success without changing state when no record exists.
3. Run `uninstall_tool_and_service`.
4. Stop processes under the tool's resolved directory.
5. Remove the tool directory with up to five retry attempts.
6. Remove Fleet Orbit state when the tool ID identifies a Fleet tool.
7. Delete the tool connection record. Failure here is logged as a warning and does not fail the overall operation.
8. Delete the installed-tool record. Failure here fails the operation.
9. Clear the running-tool marker in `ToolRunManager`.

The order is important: the tool command and process cleanup happen before persistent records and files are removed. This gives the service the paths and installation metadata it needs while the installed-tool record still exists.

## Uninstall-All Workflow

`uninstall_all` is intended for bulk cleanup, such as a client-level removal flow. It retrieves all installed tools and processes them sequentially.

```mermaid
flowchart TD
    Start["uninstall_all"] --> GetAll["Load all installed tools"]
    GetAll --> Empty{{"Any tools?"}}
    Empty -->|"No"| ReturnEmpty["Log that there is nothing to uninstall"]
    Empty -->|"Yes"| Next["Select next tool"]
    Next --> Attempt["Run uninstall command and service cleanup"]
    Attempt --> Result{{"Succeeded?"}}
    Result -->|"Yes"| Success["Log successful tool uninstall"]
    Result -->|"No"| Warn["Log warning and continue"]
    Success --> More{{"More tools?"}}
    Warn --> More
    More -->|"Yes"| Next
    More -->|"No"| Complete["Log completion and return success"]
```

Unlike `uninstall_reserved`, this workflow does not delete each installed-tool record, connection record, or tool directory. Its per-tool operation is `uninstall_tool_and_service`, which runs the tool uninstall workflow and removes a leftover service. The distinction matters: callers that require complete local-state removal must use the reserved single-tool path or perform additional cleanup.

If loading the installed-tool list fails, the method returns an error. If an individual tool fails, the error is logged and processing continues. After the loop, the method returns success even if one or more individual tools failed; operational logs are therefore required to determine whether bulk cleanup was fully effective.

## Command Execution Flow

The private `uninstall_tool` method performs the common tool-level workflow.

```mermaid
sequenceDiagram
    participant Caller
    participant Service as Tool Uninstall Service
    participant Killer as Tool Kill Service
    participant Resolver as Command Params Resolver
    participant Dirs as Directory Manager
    participant Tool as Tool Process
    participant Log as Log Consumers
    Caller->>Service: uninstall_tool
    Service->>Killer: stop_installed_tool
    Killer-->>Service: stopped or error
    Service->>Killer: stop_asset osqueryd for Fleet tools
    Service->>Resolver: process uninstall arguments
    Resolver-->>Service: resolved arguments
    Service->>Dirs: resolve executable path
    Dirs-->>Service: executable path
    Service->>Tool: spawn executable with arguments
    Tool-->>Log: stdout and stderr lines
    Service->>Tool: wait up to 90 seconds
    Tool-->>Service: exit status
    Service->>Killer: stop remaining processes by path
    Service-->>Caller: success or error
```

### Process Preparation

Before a command is run, the service:

1. Calls `ToolKillService::stop_installed_tool` with forced stopping enabled.
2. For a tool ID containing `fleet`, calls `stop_asset("osqueryd", tool_agent_id)` as a compatibility cleanup for Fleet Orbit.
3. Checks `uninstallation_command_args`.
4. Resolves command placeholders through `ToolCommandParamsResolver::process`.
5. Resolves the executable path using the installation's executable path and `DirectoryManager`.

If no uninstall arguments are configured, the service skips command execution and performs GUI-specific cleanup. If the executable does not exist, it logs a warning, performs the same GUI cleanup, and returns success.

### Command Process

The executable is launched with the resolved arguments using Tokio's asynchronous process API. Standard output and standard error are piped and consumed concurrently. The child process is configured with `kill_on_drop(true)` so that dropping the process handle does not leave the command unmanaged.

The command timeout is 90 seconds. A timeout causes the child process to be killed, output readers to be drained briefly, and an error to be returned. A non-zero exit status also fails the operation immediately.

On Windows, a spawn failure additionally records file-lock information for the executable. This helps diagnose cases where another process still holds the tool binary open.

## Output Handling And Timeouts

Output is read in 1 KiB chunks and buffered until a newline or carriage return is encountered. Non-empty trimmed lines are emitted at the informational log level with the following shape:

```text
[uninstall TOOL_AGENT_ID stdout] command output
[uninstall TOOL_AGENT_ID stderr] error output
```

The exact tool agent ID is included in the log context, allowing output from concurrent client activity to be associated with the correct tool.

After the child exits, the service waits up to five seconds for each output reader to finish. If a descendant process keeps a pipe open, the reader is abandoned after that drain timeout and a warning is logged. This prevents a detached child from blocking completion indefinitely.

The relevant limits are:

| Limit | Value | Purpose |
| --- | ---: | --- |
| Uninstall command timeout | 90 seconds | Bounds execution of the tool-provided uninstall command. |
| Output drain timeout | 5 seconds | Bounds waiting for inherited stdout or stderr pipes to close. |
| Tool-directory removal retries | 5 attempts | Handles transient file or process locks during directory deletion. |

## Installation-Type Cleanup

### Service Installations

After the common uninstall workflow, `uninstall_tool_and_service` checks for `Installation::Service`. It calls `system_service::remove_service` using the recorded service name. Failure to remove the service is logged as a warning, but does not replace the result of the tool uninstall command.

This cleanup is attempted even when the tool-level uninstall operation returns an error, because the service-removal call follows the operation and its result is then combined with the original result.

### GUI Applications

For `Installation::GuiApp`:

- On macOS, `remove_app_bundle` removes the application bundle at the recorded executable path.
- On Windows, the service unregisters autorun for the tool agent ID.
- On other platforms, no additional GUI bundle action is compiled.

GUI cleanup is also attempted when no uninstall command is configured or when the expected executable is missing. Errors removing a macOS bundle are logged as warnings rather than returned as operation failures.

### Fleet Tools

Fleet-related tools are recognized by a case-insensitive `fleet` substring in the tool agent ID. The service stops `osqueryd` before running the uninstall command. The complete single-tool path additionally calls `remove_fleet_orbit_state`, which:

1. Stops `osqueryd` again as a defensive step.
2. Resolves the platform Orbit directory.
3. Stops processes under that directory.
4. Removes the directory with retry support.

Missing Orbit state is treated as a normal condition. Cleanup failures are logged but do not fail the reserved uninstall after the main tool removal has succeeded.

## Failure And Recovery Semantics

The service follows fail-fast behavior for the core single-tool operation:

- failure to stop the tool fails the operation,
- failure to resolve command parameters fails the operation,
- failure to spawn or wait for the uninstall command fails the operation,
- a timeout fails the operation, and
- a non-zero command exit status fails the operation.

The service is deliberately more tolerant for secondary cleanup:

- leftover service removal is warning-only,
- process cleanup after a successful command is warning-only,
- GUI bundle and autorun cleanup are warning-oriented, and
- tool-connection deletion is warning-only in `uninstall_reserved`.

For `uninstall_all`, individual tool failures are isolated so that later tools can still be attempted. The method's final success result means that the bulk operation completed its iteration, not necessarily that every tool was removed successfully.

## Operational Observability

The service uses tracing instrumentation and structured messages for the tool ID. Important events include:

- no installed record found,
- beginning and completion of command execution,
- command duration,
- command stdout and stderr,
- command timeout,
- non-zero exit status,
- process-stop failures,
- service-removal failures,
- directory-removal failures, and
- Fleet Orbit cleanup failures.

When diagnosing an uninstall, inspect logs in this order:

1. Confirm that the tool process was stopped.
2. Check whether the executable path existed.
3. Review resolved arguments and streamed command output.
4. Check the command exit status and elapsed time.
5. Review post-command process cleanup and platform-specific warnings.
6. For complete removal, verify directory, connection, installed-tool, and running-tool state cleanup.

## Public API Summary

| Component | Kind | Behavior |
| --- | --- | --- |
| `ToolUninstallService` | Struct | Holds collaborators required for tool removal. |
| `new` | Constructor | Creates a service from installed-tool, command, process, directory, and connection services. |
| `uninstall_reserved` | Async method | Fully removes one installed tool and its local state. Missing tools are a successful no-op. |
| `uninstall_all` | Async method | Attempts the tool uninstall workflow for every installed tool and continues after per-tool failures. |

The private helpers `uninstall_tool_and_service`, `uninstall_tool`, `stop_tool_process`, `cleanup_tool_processes`, `cleanup_gui_app_bundle`, `cleanup_gui_app_autorun`, and `remove_fleet_orbit_state` divide command execution from platform and state cleanup while keeping the public workflows small.

## Design Considerations

- **Process safety:** The tool is stopped before its uninstaller runs, and residual processes are checked afterward.
- **Bounded execution:** Both command completion and output-pipe draining have explicit time limits.
- **Platform isolation:** Conditional compilation keeps macOS and Windows cleanup code out of unsupported targets.
- **Best-effort secondary cleanup:** Cleanup that cannot safely determine whether the primary uninstall succeeded is logged without masking the primary result.
- **Sequential bulk processing:** `uninstall_all` avoids running multiple uninstall commands concurrently, reducing contention over files, services, and shared Fleet state.
- **Persistence ordering:** Complete single-tool cleanup removes runtime artifacts before deleting the installed-tool record, preserving metadata needed during removal.
