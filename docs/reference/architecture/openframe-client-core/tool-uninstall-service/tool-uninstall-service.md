# Tool Uninstall Service

The Tool Uninstall Service removes installed tool agents from an OpenFrame client. It coordinates process shutdown, tool-provided uninstall commands, platform-specific cleanup, service removal, filesystem cleanup, connection-record cleanup, and installed-tool state removal.

The module is implemented in the `openframe_agent_lib` artifact consumed by the OpenFrame client. Its source is the upstream [`tool_uninstall_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_uninstall_service.rs) file.

## Purpose and Scope

Tool Uninstall Service provides two uninstall modes:

- **Reserved single-tool uninstall** through `uninstall_reserved`, which performs the complete removal workflow for one tool and updates the client’s local records.
- **Bulk uninstall** through `uninstall_all`, which retrieves every installed tool and attempts each tool’s uninstall command while continuing after individual failures.

The service is asynchronous and returns `anyhow::Result` values for failures that should affect the caller. Cleanup that is deliberately best effort is logged as a warning and does not necessarily fail the overall operation.

## Module Context

Tool Uninstall Service is part of the OpenFrame client runtime rather than a standalone server endpoint. It operates on the client’s installed-tool inventory and uses the client’s platform abstraction layer to handle processes, services, directories, GUI applications, and Fleet Orbit state.

The module consumes the following collaborating services:

- `InstalledToolsService` reads, deletes, and maintains installed-tool records.
- `ToolCommandParamsResolver` expands placeholders in tool-provided uninstall arguments.
- `ToolKillService` stops tool processes and named assets.
- `DirectoryManager` resolves tool folders and executable paths.
- `ToolConnectionService` removes persisted connections for a tool.
- `ToolRunManager` clears the running-tool marker after a reserved uninstall.

The implementation also uses platform helpers for system-service removal, macOS application-bundle cleanup, Windows autorun cleanup, Windows file-lock diagnostics, and Fleet Orbit directory removal.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Client Command or Shutdown Flow"] --> Service["Tool Uninstall Service"]
    Service --> Inventory["Installed Tools Service"]
    Service --> Params["Command Params Resolver"]
    Service --> Kill["Tool Kill Service"]
    Service --> Dirs["Directory Manager"]
    Service --> Connections["Tool Connection Service"]
    Service --> Runs["Tool Run Manager"]
    Service --> Platform["Platform and Service Helpers"]
    Service --> Agent["Installed Tool Agent"]
    Agent --> Output["Structured Log Output"]
```

The tool agent is not treated as a passive file. The service first attempts to stop the running process, then invokes the agent with its configured uninstall arguments. Only after successful command completion does it perform the remaining process and application cleanup for that tool.

## Construction and Dependencies

`ToolUninstallService::new` receives all runtime collaborators and stores them in a cloneable service value. Construction does not perform I/O or validate an installed tool. Validation and lookup occur when `uninstall_reserved` or `uninstall_all` is called.

```text
ToolUninstallService
├── InstalledToolsService
├── ToolCommandParamsResolver
├── ToolKillService
├── DirectoryManager
└── ToolConnectionService
```

`uninstall_reserved` additionally receives a `ToolOpGuard` and `ToolRunManager`. The guard represents the caller’s protection against conflicting tool operations, while the run manager is used to clear the running state once removal has completed.

## Single-Tool Uninstall

The reserved path is the complete lifecycle for removing one installed tool.

```mermaid
flowchart TD
    Start["uninstall_reserved"] --> Lookup["Find installed tool by agent ID"]
    Lookup -->|"Missing"| Noop["Log no-op and return success"]
    Lookup -->|"Found"| CommandFlow["Run uninstall and service cleanup"]
    CommandFlow --> Folder["Stop processes under tool folder"]
    Folder --> RemoveFolder["Remove tool folder with retries"]
    RemoveFolder --> Orbit["Remove Fleet Orbit state when applicable"]
    Orbit --> Connection["Delete tool connection, best effort"]
    Connection --> Record["Delete installed-tool record"]
    Record --> Running["Clear running-tool state"]
    Running --> Done["Return success"]
```

### Lookup Behavior

If no installed-tool record exists for the supplied tool agent ID, the method logs that the tool is not installed and returns success. This makes repeated or stale uninstall requests idempotent at the inventory-lookup boundary.

### Process and Service Preparation

The internal uninstall sequence first calls `ToolKillService::stop_installed_tool` and fails if the tool process cannot be stopped. Fleet-related tool IDs receive an additional special-case attempt to stop `osqueryd`.

After the tool uninstall operation returns, `uninstall_tool_and_service` checks whether the installation is a service installation. If so, it attempts to remove the operating-system service. Service removal is logged as a warning if it fails, and the original uninstall result is preserved.

### Filesystem and State Cleanup

After the uninstall command succeeds, the reserved path:

1. Stops processes still running below the tool folder.
2. Removes the tool folder with up to five retry attempts.
3. Removes leftover Fleet Orbit state when the tool ID contains `fleet`.
4. Deletes the tool connection record on a best-effort basis.
5. Deletes the installed-tool record, failing if that required state update fails.
6. Clears the running-tool marker through `ToolRunManager`.

The tool connection deletion is intentionally non-fatal, whereas installed-tool record deletion is required before the method reports success.

## Uninstall Command Execution

The internal `uninstall_tool` method runs the command configured on the `InstalledTool` record. The executable path is resolved from `DirectoryManager` using the tool agent ID and the installation’s executable path.

### Argument Processing

When uninstall arguments are present, they are copied and passed through `ToolCommandParamsResolver`. This allows configured placeholders to be converted into runtime values before process creation. Failure to process the arguments stops the uninstall.

When no uninstall arguments are configured, the service does not invent a command. It performs GUI application cleanup where applicable, removes GUI autorun registration where supported, and returns success after the earlier process-stop step.

If the resolved executable does not exist, the command is skipped. The service logs the missing executable, performs GUI cleanup, and returns success rather than treating the absent executable as a command failure.

### Command Lifecycle

The command is started with:

- The resolved agent executable as the process image.
- The processed arguments as command-line arguments.
- `kill_on_drop` enabled.
- Piped standard output and standard error.
- A 90-second wait timeout.

The service streams both output channels concurrently. Complete lines are emitted at informational level with the tool ID and stream name, and partial output is emitted when the stream closes. Reads are performed in 1 KiB chunks, and either line-feed or carriage-return terminates a log line.

```mermaid
sequenceDiagram
    participant S as Tool Uninstall Service
    participant K as Tool Kill Service
    participant R as Parameter Resolver
    participant A as Tool Agent
    participant L as Logger

    S->>K: Stop installed tool
    K-->>S: Process stopped
    S->>R: Resolve uninstall arguments
    R-->>S: Processed arguments
    S->>A: Spawn executable with arguments
    A-->>L: Stream stdout and stderr
    S->>A: Wait up to 90 seconds
    alt command succeeds
        A-->>S: Zero exit status
        S->>K: Clean up remaining processes
    else command fails or times out
        A-->>S: Non-zero status or timeout
        S-->>S: Return error with recent output
    end
```

A successful child exit is followed by output draining. Each output reader receives up to five seconds to finish. If a child process has left a pipe open, the reader task is abandoned after that limit and a warning is logged. A non-zero exit status fails immediately. A timeout kills the child, drains or abandons its readers, and returns an error identifying the 90-second limit.

## Bulk Uninstall

`uninstall_all` is designed for broad cleanup, such as a client removal or reset flow:

1. Retrieve all installed tools.
2. Return success immediately when the inventory is empty.
3. Process tools in inventory order.
4. Run the uninstall and service-removal sequence for each tool.
5. Log an individual failure and continue with the remaining tools.
6. Return success after the iteration completes.

Bulk uninstall therefore has best-effort aggregate behavior: a failed tool does not prevent later tools from being attempted. Unlike the reserved single-tool path, the shown bulk method does not delete each tool’s inventory record, connection record, or tool directory after the command/service phase. Those responsibilities belong to the surrounding lifecycle that invokes bulk uninstall, or to another cleanup path.

## Platform-Specific Cleanup

### Service Installations

For `Installation::Service`, the service invokes the platform system-service helper to remove the registered service after the tool uninstall attempt. A failure is recorded as a warning so that a command failure is not hidden or replaced by a secondary service-removal error.

### GUI Applications

For `Installation::GuiApp`:

- On macOS, the configured application bundle is removed through the platform app-bundle helper.
- On Windows, the tool is removed from autorun through the Windows helper.
- On other platforms, the GUI executable path is retained only for type handling and no platform-specific bundle action is performed.

GUI cleanup is also attempted when the uninstall command is absent or when the executable path is missing.

### Fleet Orbit State

Tool IDs containing `fleet`, case-insensitively, trigger additional cleanup:

- Stop `osqueryd` for the tool.
- Locate the platform Orbit directory.
- Stop processes under that directory.
- Remove the directory with retry behavior.

Orbit cleanup is best effort. Failures are logged and do not prevent the reserved path from attempting to remove the installed-tool record.

## Error and Recovery Semantics

The service distinguishes between operation-critical failures and cleanup failures.

| Operation | Failure behavior |
|---|---|
| Installed-tool lookup | Fails the reserved path if the lookup itself errors |
| Initial process stop | Fails the tool uninstall |
| Uninstall argument processing | Fails the tool uninstall |
| Executable spawn or wait | Fails the tool uninstall |
| Uninstall command timeout | Kills the child and fails the tool uninstall |
| Non-zero uninstall exit | Fails the tool uninstall |
| Post-command process cleanup | Logs a warning and continues |
| System-service removal | Logs a warning and preserves the primary result |
| Tool-folder removal in reserved mode | Fails the reserved path |
| Tool-connection deletion | Logs a warning and continues |
| Installed-tool record deletion | Fails the reserved path |
| Fleet Orbit cleanup | Logs warnings and continues |
| Individual tool in bulk mode | Logs the failure and continues to the next tool |

This design prevents a successful uninstall command from being reported as fully complete when required local inventory cleanup fails, while still allowing secondary cleanup problems to be diagnosed without masking the primary result.

## State and Concurrency Considerations

The reserved method accepts a `ToolOpGuard`, which is intentionally held for the operation even though the implementation does not inspect it directly. The guard prevents competing tool operations from racing with process termination, command execution, and directory removal.

The method clears `ToolRunManager` state only after the folder and installed-tool record cleanup steps complete. This ordering avoids declaring a tool no longer active while its local installation is still present.

The service itself derives `Clone`, allowing it to be shared by asynchronous client components. The individual operation remains serialized by the supplied operation guard and by the behavior of the collaborating services.

## Observability

The module uses tracing spans and structured messages to make uninstall activity diagnosable:

- Reserved uninstalls attach the tool ID to the tracing span.
- Start, skip, success, timeout, and failure events are logged.
- Tool command output includes the tool ID and whether it came from standard output or standard error.
- Process cleanup, service removal, connection removal, and Orbit cleanup failures are logged with context.
- Command duration is measured and included when the command succeeds or exits unsuccessfully.

The output-drain warning is particularly important for diagnosing uninstallers that detach a child process while retaining inherited output pipes.

## Operational Flow Summary

```mermaid
flowchart TD
    Request["Uninstall Request"] --> Guard["Acquire Tool Operation Guard"]
    Guard --> Stop["Stop Installed Tool"]
    Stop --> FleetCheck{{"Fleet Tool?"}}
    FleetCheck -->|"Yes"| Osquery["Stop osqueryd"]
    FleetCheck -->|"No"| Args["Read Uninstall Arguments"]
    Osquery --> Args
    Args --> Present{{"Command Present?"}}
    Present -->|"No"| Gui["Perform GUI Cleanup"]
    Present -->|"Yes"| Resolve["Resolve Command Parameters"]
    Resolve --> Exists{{"Executable Exists?"}}
    Exists -->|"No"| Gui
    Exists -->|"Yes"| Execute["Execute With 90-Second Timeout"]
    Execute --> Exit{{"Exit Successful?"}}
    Exit -->|"No"| Failure["Return Failure"]
    Exit -->|"Yes"| Processes["Clean Up Remaining Processes"]
    Processes --> Gui
    Gui --> Service{{"Service Installation?"}}
    Service -->|"Yes"| RemoveService["Remove System Service"]
    Service -->|"No"| ReservedCleanup["Reserved-Path Cleanup"]
    RemoveService --> ReservedCleanup
    ReservedCleanup --> Folder["Remove Folder and Local Records"]
    Folder --> Complete["Clear Running State and Complete"]
```

## Relationship to Neighboring Client Components

Tool Uninstall Service is one part of the client’s tool lifecycle. The supplied module tree identifies adjacent responsibilities without requiring this module to duplicate them:

- Tool installation and tool updates create or replace the installed assets that this service later removes.
- Tool Kill Service owns process-control primitives used before and after uninstall execution.
- Installed Tools Service owns the local installed-tool inventory.
- Tool Connection Service owns persisted tool connection records.
- Tool Run Manager tracks active tool execution and is reset after reserved removal.
- Tool Operation coordination prevents installation, update, restart, and uninstall actions from conflicting.
- Platform uninstall helpers handle client-level removal, which is broader than removing one installed tool.

For implementation details, consult the upstream source file linked above and the corresponding neighboring services in the OpenFrame client library.

## Key Constants

| Constant | Value | Role |
|---|---:|---|
| `UNINSTALL_COMMAND_TIMEOUT_SECS` | 90 seconds | Maximum time allowed for the tool uninstall command |
| `OUTPUT_DRAIN_TIMEOUT_SECS` | 5 seconds | Maximum time allowed for each output reader to finish |

## Limitations and Important Behaviors

- The service trusts the installed tool’s configured executable path and uninstall arguments after parameter resolution; it does not synthesize a package-manager uninstall operation.
- A missing executable is treated as a cleanup case, not as a failed command invocation.
- Bulk uninstall continues after failures, so callers should inspect logs when determining whether every tool was removed.
- Reserved uninstall has stronger local-state guarantees than bulk uninstall: it removes the tool folder, connection record, installed-tool record, and running marker.
- The Fleet detection rule is based on whether the tool agent ID contains `fleet`, not on a separate installation-type field.
- Detached processes can outlive the uninstall command. The service attempts path-based cleanup, but failures are observable warnings rather than always-fatal errors.
