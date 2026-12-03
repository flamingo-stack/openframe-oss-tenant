# Platform Uninstall

The Platform Uninstall module coordinates removal of the OpenFrame Client from a managed host. It is implemented in the OpenFrame OSS Library and executed by the tenant's `openframe-client` application. The module stops the client service, optionally deregisters the device, removes integrated tools and client data, cleans update artifacts, and completes platform-specific binary removal.

The implementation is intentionally different on Windows and macOS because a running executable cannot safely remove itself on every platform. Windows uses a detached cleanup script, while macOS removes the binary with bounded retries. Linux does not expose the platform self-uninstall entry points in this module.

Source implementation: [OpenFrame OSS Library `uninstall.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/uninstall.rs)

## Purpose And Scope

Platform Uninstall owns the destructive, platform-aware portion of client removal. Its responsibilities are:

- Stop and unregister the `client` service.
- Prevent future heartbeat activity from recreating a deleted machine record by deregistering after service shutdown.
- Uninstall integrated tools through the normal tool lifecycle services.
- Remove client logs, application support data, chat-channel data where applicable, Orbit state, and update leftovers.
- Remove legacy `openframe` aliases only when they are provably owned by this client.
- Remove or schedule removal of the installed client binary.
- Report failures as warnings where cleanup can continue, while returning errors from operations whose failure prevents a reliable cleanup step.

The module does not implement service registration, tool uninstall policy, directory naming, or deregistration transport itself. It composes those capabilities from the service adapter, platform directory, tool-management, cleanup, and deregistration services.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Client Uninstall Caller"] --> Dispatch["Platform Uninstall Dispatch"]
    Dispatch --> Windows["Windows Uninstall"]
    Dispatch --> MacOS["macOS Uninstall"]
    Windows --> Service["Service Manager"]
    MacOS --> Service
    Windows --> Deregistration["Deregistration Service"]
    MacOS --> Deregistration
    Windows --> Tools["Integrated Tool Uninstall"]
    MacOS --> Tools
    Tools --> ToolServices["Tool Services"]
    Windows --> Cleanup["Files And Update Cleanup"]
    MacOS --> Cleanup
    Cleanup --> Binary["Binary Removal"]
```

The module is a coordinator rather than a standalone storage or process-management layer. It creates the services required for tool removal, delegates platform service operations to `CrossPlatformServiceManager`, and uses filesystem and platform helpers for the final cleanup.

## Core Components

### `orbit_dir`

Returns the platform-specific Orbit directory:

- Windows: the `Orbit` directory beneath the `ProgramFiles` environment variable, falling back to `C:\\Program Files\\Orbit` when the variable is unavailable.
- macOS and Linux: `/opt/orbit`.

The directory contains Orbit's node key and `osquery.db`. Removing it prevents a later installation from unintentionally rejoining the previous Fleet team. In the current platform-specific uninstall flows, Orbit cleanup is invoked on Windows and macOS.

### `remove_directory_with_retry`

Removes a directory recursively and handles files that are temporarily locked or read-only.

The algorithm is:

1. Return successfully when the directory is already absent.
2. Attempt recursive removal with `remove_dir_all`.
3. On Windows sharing violations, invoke lock-aware recovery to identify and evict safe file holders.
4. Retry up to the requested limit using exponential backoff, capped at eight seconds.
5. On the final failed attempt, unlock files and invoke a platform force-removal command.
6. Verify that the directory no longer exists before reporting success.

The helper uses `attrib` on Windows to clear read-only, system, and hidden attributes. On non-Windows platforms it uses `chmod -R 777` before the final removal attempt. The force-removal fallback uses `rd /S /Q` on Windows and `rm -rf` elsewhere, then waits and verifies the result.

This function returns an error when normal and forced removal both fail. Its callers generally convert that error into a warning so that unrelated cleanup can continue.

### `remove_legacy_alias`

Removes only the legacy alias that the client itself created next to the installed binary:

- Windows: `openframe.cmd`, when its contents exactly match the expected shim pointing to the installed executable.
- Unix-like platforms: `openframe`, when it is a symlink whose target is exactly the installed executable.

If the path is missing, points elsewhere, or contains different content, the function leaves it untouched. This ownership check avoids deleting another tool's executable or command shim.

### `spawn_detached_uninstall`

Starts a new detached instance of the installed client with the `uninstall` subcommand. The child survives the service being stopped and performs self-removal outside the current process.

This is required when the client is uninstalling its own service: stopping the service terminates the current process before it can delete its executable. The function delegates process creation to the platform detached-process helper and logs the child process identifier.

### `uninstall_integrated_tools`

Builds the dependency graph required to uninstall all integrated tools:

1. Creates `InstalledToolsService` for installed-tool records.
2. Creates `InitialConfigurationService` and `AgentConfigurationService` for command parameter resolution.
3. Creates `ToolCommandParamsResolver` from those configuration services.
4. Creates `ToolKillService` to stop active tool processes.
5. Creates `ToolConnectionService` for tool connection state.
6. Creates `ToolUninstallService` with all dependencies.
7. Calls `uninstall_all`.

Initialization failures and the final uninstall operation are returned with context. Platform-specific callers treat the resulting failure as a warning and continue with client cleanup.

## Platform Workflows

### Windows Uninstall

`uninstall_windows` performs the following ordered workflow:

1. Builds a service configuration for the `client` service using the current executable path.
2. Stops and uninstalls the service through `CrossPlatformServiceManager`.
3. Performs best-effort deregistration after service shutdown, preventing a heartbeat from recreating the machine record.
4. Uninstalls integrated tools.
5. Removes the logs directory when it is distinct from the application support directory.
6. Removes the application support directory.
7. Removes the Orbit directory with retry and lock handling.
8. Retries deregistration if the earlier report was not confirmed.
9. Removes update-generated binary siblings and temporary update files.
10. Removes the Windows Apps & Features registration.
11. Removes the installation directory from the system `PATH`.
12. Launches a binary cleanup script that waits for the client process to exit and then removes the executable and its directory when possible.

Service and cleanup failures are logged as warnings where the workflow can continue. The function ultimately returns success after the orchestration completes, even if an individual cleanup action requires manual follow-up.

### macOS Uninstall

`uninstall_macos` follows the same high-level ordering but uses macOS-specific finalization:

1. Builds the `client` service configuration and uninstalls the service.
2. Performs best-effort deregistration after service shutdown.
3. Uninstalls integrated tools.
4. Removes the logs directory when separate from application support.
5. Removes the application support directory.
6. Removes the parent directory of the OpenFrame chat-channel endpoint.
7. Removes the Orbit directory.
8. Attempts to remove the installed binary up to three times, waiting one second between failed attempts.
9. Removes update-generated binary siblings and temporary update files.
10. Performs a final deregistration retry after the local wipe.

If the binary remains after the bounded retries, the function logs that manual cleanup may be required and completes the remaining cleanup steps.

### Linux Behavior

The module defines the shared directory and force-removal helpers for Linux, but `uninstall_windows` and `uninstall_macos` are compiled only for their respective targets. The detached self-uninstall path explicitly documents Linux self-uninstall as unsupported. A Linux caller must therefore provide a separate lifecycle or packaging mechanism rather than assuming this module removes the running client.

## Cleanup Targets

| Target | Windows | macOS | Purpose |
| --- | --- | --- | --- |
| Client service | Removed | Removed | Stops the managed client and its restart behavior. |
| Integrated tools | Best effort | Best effort | Stops and removes tools managed by the client. |
| Logs directory | Removed when separate | Removed when separate | Deletes client log data without deleting the same path twice. |
| Application support directory | Removed | Removed | Deletes client configuration, state, and managed records stored locally. |
| Chat-channel directory | Not handled here | Removed | Deletes the parent directory for the macOS local chat endpoint. |
| Orbit directory | Removed | Removed | Deletes Orbit identity and osquery state. |
| Update siblings | Removed | Removed | Deletes files sharing the installed executable's filename prefix. |
| Update temporary files | Removed | Swept | Clears staging and older update leftovers. |
| Installed binary | Deferred script | Immediate with retries | Completes executable removal after the current process can safely exit. |
| Legacy alias | Ownership-safe helper | Ownership-safe helper | Removes only the alias created by this client. |
| Apps & Features entry | Removed | Not applicable | Removes the Windows product registration. |
| System `PATH` entry | Removed | Not handled here | Removes the client binary directory from Windows `PATH`. |

## Update Artifact Handling

The module removes binary siblings by scanning the installed binary's parent directory and matching entries that begin with the executable filename followed by a period. This covers update artifacts such as `.lkg`, `.prev`, `.old`, `.bad`, `.bak`, and timestamped backup variants without relying on a fixed suffix list.

The prefix-based rule is deliberately constrained to the installed executable's directory and filename. Entries that do not match that prefix are left alone.

On Windows and macOS, `remove_update_temp_files` also invokes the update cleanup service to sweep older temporary files. Windows additionally removes the update staging directory. The Windows binary cleanup script is responsible for final removal of the executable after the client process exits.

## Data Flow And Ordering

```mermaid
sequenceDiagram
    participant Caller as "Uninstall Caller"
    participant Platform as "Platform Uninstall"
    participant Service as "Service Manager"
    participant Remote as "Deregistration Service"
    participant Tools as "Tool Uninstall Service"
    participant Files as "Filesystem Cleanup"
    participant Helper as "Detached Or Cleanup Helper"

    Caller->>Platform: "Start platform uninstall"
    Platform->>Service: "Stop and uninstall client service"
    Service-->>Platform: "Service result"
    Platform->>Remote: "Best-effort deregistration"
    Platform->>Tools: "Uninstall integrated tools"
    Tools-->>Platform: "Tool result"
    Platform->>Files: "Remove logs, support data, and Orbit state"
    Files-->>Platform: "Cleanup result"
    Platform->>Files: "Remove update artifacts and aliases"
    alt "Windows"
        Platform->>Helper: "Launch binary cleanup script"
        Helper-->>Platform: "Cleanup scheduled after exit"
    else "macOS"
        Platform->>Files: "Retry binary removal"
    end
    Platform->>Remote: "Retry unreported deregistration"
    Platform-->>Caller: "Uninstall workflow complete"
```

The ordering is important. Service shutdown happens before deregistration so the running client cannot publish another heartbeat after its machine record is removed. Tool removal occurs before application data deletion because tool commands and records may require the client configuration and connection metadata. The final deregistration retry occurs after local cleanup to provide one last opportunity to report completion.

## Failure Handling And Idempotency

The module is designed for repeated or partially completed uninstall attempts:

- Missing directories are treated as successful no-ops.
- A service that is not installed produces a warning rather than aborting the workflow.
- Tool uninstall failure does not prevent client directory cleanup.
- Directory removal retries transient lock failures and uses platform commands as a final fallback.
- Deregistration is best effort and has a later retry path.
- Alias deletion is guarded by an ownership check.
- Windows binary removal is deferred because the current process may still hold the executable open.
- macOS binary removal is bounded and reports when manual cleanup may be needed.

The functions log progress and failures with `tracing`. They do not expose a structured uninstall result; operational success is communicated through logs and the `Result` returned by the orchestration functions.

## Platform Dependencies

The module composes the following adjacent capabilities from the OpenFrame Client runtime:

- `DirectoryManager` supplies log and application-support locations.
- `CrossPlatformServiceManager` and `ServiceConfig` control the client service.
- `DeregistrationService` reports device removal to the backend.
- `InstalledToolsService`, `ToolCommandParamsResolver`, `ToolKillService`, `ToolConnectionService`, and `ToolUninstallService` manage integrated tools.
- `UpdateCleanupService` removes update leftovers.
- Detached-process, file-lock, file-ACL, Windows cleanup, Apps & Features, and `PATH` helpers provide platform-specific mechanics.

These dependencies are assembled by the OpenFrame OSS Library artifact used by the tenant's client application. The tenant repository supplies the deployed application and platform configuration; the implementation documented here comes from the library source linked above.

## Operational Considerations

- Run uninstall with privileges sufficient to stop the service, delete installation data, modify Windows `PATH`, and remove protected files.
- Preserve the uninstall logs when diagnosing a failed cleanup, especially warnings about locked files, service removal, deregistration, or the deferred Windows cleanup script.
- If macOS reports that the binary could not be removed after three attempts, stop any remaining process using the executable and remove the file manually.
- If Windows retains an installation directory, inspect the cleanup script result and processes holding files open.
- Do not manually delete an `openframe` alias unless its ownership is known; the module intentionally protects aliases belonging to other tools.
