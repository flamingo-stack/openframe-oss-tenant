# Platform Uninstall

## Overview

The Platform Uninstall module implements the OpenFrame Client cleanup workflow for Windows and macOS. It coordinates service removal, best-effort device deregistration, integrated-tool removal, application-data cleanup, update-artifact cleanup, and final binary removal.

The module is supplied by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and runs inside the OpenFrame Client used by OpenFrame OSS Tenant. The implementation is available in the [OpenFrame OSS Library source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/uninstall.rs).

Uninstallation is intentionally platform-specific:

- **Windows** removes the Windows service, unregisters the application from Apps & Features, removes the installation directory from `PATH`, and launches a post-exit cleanup script because the running executable cannot delete itself.
- **macOS** removes the service, deletes the installed binary in-process with retries, and removes the macOS chat-channel directory.
- **Linux** shares path and helper behavior where compiled, but the self-uninstall entry point is documented as unsupported and no Linux-specific top-level uninstall function is provided in this module.

## Responsibilities

The module has seven public core operations:

| Operation | Responsibility |
| --- | --- |
| `orbit_dir` | Resolves the Orbit data directory used by the integrated Fleet tooling. |
| `remove_directory_with_retry` | Deletes a directory with retries, lock recovery, permission repair, and a platform force-delete fallback. |
| `remove_legacy_alias` | Removes only an OpenFrame alias that can be proven to belong to the installed client. |
| `spawn_detached_uninstall` | Starts `openframe-client uninstall` in a detached process so the service can stop safely before self-removal. |
| `uninstall_integrated_tools` | Constructs the tool-uninstallation dependency graph and removes all installed integrated tools. |
| `uninstall_windows` | Executes the Windows service, data, registration, shell-integration, and binary cleanup workflow. |
| `uninstall_macos` | Executes the macOS service, data, chat-channel, and binary cleanup workflow. |

The implementation also contains private platform helpers for update leftovers, file unlocking, force deletion, Orbit cleanup, and binary sibling cleanup.

## Architecture

Platform Uninstall is an orchestration layer. It does not directly implement service management, tool lifecycle commands, lock-holder discovery, or Windows cleanup-script generation. Instead, it composes those responsibilities from the client platform and service modules.

```mermaid
flowchart TD
    Entry["Uninstall command"] --> Detached["Detached uninstall process"]
    Detached --> Platform["Platform Uninstall"]
    Platform --> Service["Cross-platform service manager"]
    Platform --> Deregistration["Deregistration service"]
    Platform --> Tools["Integrated tool uninstall service"]
    Platform --> Files["Directory and file cleanup"]
    Platform --> Orbit["Orbit data cleanup"]
    Platform --> Artifacts["Update artifact cleanup"]
    Platform --> PlatformFinish["Platform-specific finish"]
    Service --> Windows["Windows service removal"]
    Service --> MacOS["macOS service removal"]
    PlatformFinish --> Windows
    PlatformFinish --> MacOS
```

The module depends on the following client capabilities:

- `DirectoryManager` supplies application-support, log, and installation locations.
- `CrossPlatformServiceManager` and `ServiceConfig` describe and remove the `client` service, displayed as **OpenFrame Client Service**.
- `DeregistrationService` reports the machine removal without making deregistration failure block local cleanup.
- `InstalledToolsService`, `ToolCommandParamsResolver`, `ToolKillService`, `ToolConnectionService`, and `ToolUninstallService` coordinate integrated-tool removal.
- `UpdateCleanupService` removes temporary files left by client updates.
- File ACL, process, detached-process, lock-recovery, Apps & Features, and Windows cleanup helpers provide operating-system-specific behavior.

## Uninstall Lifecycle

The normal Windows and macOS workflows follow the same high-level ordering. The ordering is important: the service is stopped before deregistration, and deregistration occurs before the final process exits so a heartbeat cannot recreate the machine record.

```mermaid
sequenceDiagram
    participant Launcher as "Uninstall launcher"
    participant Client as "OpenFrame Client"
    participant Service as "Service manager"
    participant Cloud as "Deregistration service"
    participant Tools as "Integrated tools"
    participant Files as "Filesystem cleanup"
    participant Finish as "Platform cleanup"

    Launcher->>Client: "Start uninstall command"
    Client->>Service: "Stop and remove client service"
    Service-->>Client: "Success or warning"
    Client->>Cloud: "Best-effort deregistration"
    Cloud-->>Client: "Reported or deferred"
    Client->>Tools: "Stop and uninstall integrated tools"
    Tools-->>Client: "Success or warning"
    Client->>Files: "Remove logs, app support, and Orbit data"
    Files-->>Client: "Removed or warning"
    Client->>Finish: "Remove aliases and update leftovers"
    Finish-->>Client: "Platform-specific finalization"
    Client->>Cloud: "Retry unreported deregistration"
    Client-->>Launcher: "Exit after cleanup is scheduled"
```

### Detached Self-Uninstall

`spawn_detached_uninstall` starts the installed executable with the `uninstall` subcommand through the detached-process facility. The child is independent of the service process and logs its process identifier after launch.

This separation is required because self-uninstallation stops the `com.openframe.client` service on macOS and the corresponding client service on Windows. A process that is still owned by that service cannot reliably stop the service and remove its own executable in the same execution context.

The detached process is responsible for continuing the workflow after the service has stopped. On Windows, the final binary deletion is deferred to a cleanup script. On macOS, the detached process attempts to remove the binary directly.

## Integrated Tool Removal

`uninstall_integrated_tools` builds the tool cleanup stack from the supplied `DirectoryManager`:

1. Create `InstalledToolsService` to discover and persist installed-tool state.
2. Create `InitialConfigurationService` and `AgentConfigurationService`.
3. Pass those configuration services to `ToolCommandParamsResolver`, which supplies command parameters needed by tool uninstall commands.
4. Create `ToolKillService` to stop running tool processes before removal.
5. Create `ToolConnectionService` to access tool connection state.
6. Create `ToolUninstallService` with all dependencies.
7. Call `uninstall_all` asynchronously.

The top-level platform workflows treat an integrated-tool failure as a warning and continue with client cleanup. This prevents one broken or unavailable tool uninstall command from leaving the OpenFrame Client itself installed.

```mermaid
flowchart LR
    Directory["Directory manager"] --> Installed["Installed tools service"]
    Directory --> Initial["Initial configuration service"]
    Directory --> Agent["Agent configuration service"]
    Initial --> Resolver["Tool command parameters"]
    Agent --> Resolver
    Installed --> Uninstall["Tool uninstall service"]
    Resolver --> Uninstall
    Kill["Tool kill service"] --> Uninstall
    Directory --> Connection["Tool connection service"]
    Connection --> Uninstall
    Uninstall --> AllTools["All integrated tools"]
```

## Filesystem Cleanup

### Orbit Data

`orbit_dir` resolves the Orbit directory as follows:

| Platform | Directory |
| --- | --- |
| Windows | The `Orbit` child of the `ProgramFiles` environment variable, falling back to `C:\\Program Files\\Orbit`. |
| macOS and Linux | `/opt/orbit`. |

The Orbit directory contains the Orbit node key and `osquery.db`. The module removes it on Windows and macOS so a later installation does not unintentionally rejoin the previous Fleet team. If the directory is absent, cleanup succeeds without action. If deletion fails, the failure is logged as a warning and the broader uninstall continues.

### Application Data And Logs

Both supported platform workflows remove the log directory and application-support directory through `remove_directory_with_retry`. The log directory is removed separately only when it exists at a different path from the application-support directory, preventing duplicate deletion.

On macOS, the parent directory of the configured chat-channel endpoint is also removed. This clears the local IPC endpoint used by the client chat channel.

### Update Leftovers

On Windows and macOS, private cleanup logic removes files next to the executable whose names begin with the executable filename followed by a period. This covers update artifacts such as last-known-good, previous, old, bad, backup, and timestamped backup files without relying on a fixed suffix list.

The module also invokes `UpdateCleanupService::sweep_update_leftovers` against the system temporary directory. Windows additionally removes the update staging directory when it exists.

### Legacy Alias Safety

`remove_legacy_alias` removes only an alias that can be verified as client-owned:

- On Windows, it checks that `openframe.cmd` contains the exact expected command shim targeting the installed executable.
- On non-Windows platforms, it checks that `openframe` is a symbolic link whose target is exactly the installation path.

If the alias is absent, has different contents, or points elsewhere, it is left untouched. This protects another tool that happens to use the same filename.

## Retry And Force-Removal Strategy

`remove_directory_with_retry` is asynchronous and accepts a caller-provided retry count. Its behavior is:

1. Return success if the directory does not exist.
2. Attempt recursive removal with the standard filesystem API.
3. On Windows, detect sharing violations and ask lock-recovery logic to evict safe file holders.
4. Retry failures with exponential backoff: one, two, four, and up to eight seconds between attempts.
5. Near the final attempt, try to make files removable. Windows uses `attrib` to clear read-only, system, and hidden attributes; other platforms use recursive `chmod 777`.
6. If ordinary removal still fails, invoke a platform force-delete command.
7. Verify that the directory no longer exists after force deletion, including a delayed recheck when the command reports success but removal is not immediately visible.

Windows force deletion uses `cmd /C rd /S /Q` after an ACL-writability attempt. Non-Windows force deletion uses `rm -rf`. A failed force deletion returns an error containing both the last standard-removal error and the force-removal error.

## Windows Workflow

`uninstall_windows` performs these stages:

1. Resolve the current executable path and construct a service configuration with service name `client`, display name **OpenFrame Client Service**, and the remote-management description.
2. Stop and uninstall the Windows service. A service-uninstall failure is logged as a warning because the service may already be absent.
3. Run `DeregistrationService::deregister_best_effort` after service removal.
4. Uninstall integrated tools. Tool failures are warnings and do not stop cleanup.
5. Remove logs and application-support directories with five-attempt retry cleanup.
6. Remove Orbit data.
7. Retry any deregistration that was not reported.
8. Remove update siblings and temporary update files.
9. Remove the Apps & Features registration.
10. Remove the installation directory from the system `PATH`.
11. Launch the Windows binary cleanup script, which can delete the executable after the current process exits.

The Windows function returns success after the cleanup process is scheduled, even when individual optional cleanup operations emit warnings. This reflects the function's best-effort cleanup design.

## macOS Workflow

`uninstall_macos` performs these stages:

1. Resolve the current executable path and construct the same logical service configuration used by the Windows workflow.
2. Stop and uninstall the macOS service.
3. Run best-effort deregistration after the service has stopped.
4. Uninstall integrated tools.
5. Remove logs and application-support directories with retry cleanup.
6. Remove the parent directory of the chat-channel endpoint.
7. Remove Orbit data.
8. Delete the installed binary, retrying up to three times with a one-second delay between attempts.
9. Remove update siblings and temporary update files.
10. Retry any deregistration that was not reported.

If the binary remains after the three deletion attempts, the function logs that manual cleanup may be required but still completes the remaining cleanup and returns success unless a higher-level operation fails.

## Failure Handling And Observability

The module uses `anyhow::Result` and contextual errors for operations that must be assembled successfully, such as creating tool services, resolving the current executable, launching a detached process, and force-removing a directory. Cleanup steps that are safe to skip use warning logs instead of aborting the entire uninstall.

Important observable messages include:

- Service removal success or warning.
- Integrated-tool removal success or warning.
- Directory removal attempts, retries, and force-removal results.
- Orbit cleanup failures.
- Deregistration attempts and retry timing, through the deregistration service.
- Apps & Features, `PATH`, alias, and cleanup-script failures.
- The process identifier for a detached uninstall.

This distinction is useful operationally: an overall successful uninstall does not guarantee that every optional artifact was removed. Operators should inspect warning logs when validating a clean reinstall.

## Platform Behavior Matrix

| Concern | Windows | macOS | Linux |
| --- | --- | --- | --- |
| Top-level uninstall function in this module | `uninstall_windows` | `uninstall_macos` | Not provided |
| Service removal | Yes | Yes | Not handled here |
| Integrated-tool removal | Yes | Yes | Not handled by the supported self-uninstall flow |
| Orbit cleanup | `ProgramFiles\\Orbit` | `/opt/orbit` | Helper path resolves to `/opt/orbit`, but top-level uninstall is unsupported |
| Application-support and log cleanup | Yes | Yes | Generic helper may compile, but no supported top-level workflow |
| Chat-channel directory cleanup | No | Yes | No |
| Direct binary deletion | Deferred cleanup script | In-process with three retries | No |
| Apps & Features removal | Yes | No | No |
| System `PATH` removal | Yes | No | No |
| Self-uninstall support | Yes, detached | Yes, detached | Unsupported |

## Integration Notes

Platform Uninstall is part of the OpenFrame Client runtime rather than an independent service. Its callers must provide a valid `DirectoryManager`, the installed binary path, and optionally a `DeregistrationService`.

The module's behavior depends on the client services represented in the supplied module tree, especially the service adapter, directory management, tool uninstallation, deregistration, update cleanup, detached process, file-lock, and Windows cleanup capabilities. Those services remain the owners of their respective platform operations; Platform Uninstall coordinates their order and failure policy.

The implementation is versioned with the OpenFrame OSS Library source revision linked above. The consuming OpenFrame OSS Tenant dependency graph identifies the OpenFrame Client artifact as a published tenant image and consumes the library's client functionality at the pinned library release used by the tenant build.

## Operational Considerations

- Run uninstall with the privileges required to stop the client service and delete protected installation directories.
- Expect warnings when the client was partially removed before uninstall, because service, data, aliases, and update artifacts may already be absent.
- Preserve uninstall logs until cleanup has been verified, especially when integrated tools or Windows file locks prevent deletion.
- On Windows, allow the cleanup script to finish after the client process exits before reinstalling to the same location.
- On macOS, manually remove the reported installation path if the binary remains after the three retry attempts.
- Do not treat the presence of a similarly named `openframe` command as evidence that it belongs to the client; the alias helper deliberately removes only a verified client-owned alias.
