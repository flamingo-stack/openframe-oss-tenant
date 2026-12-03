# Platform Uninstall

Platform Uninstall is the platform-specific cleanup component of the OpenFrame client. It coordinates service removal, deregistration, integrated-tool cleanup, application-data deletion, update-artifact removal, and final binary cleanup. The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is run by the client packaged in OpenFrame OSS Tenant.

The component has two supported self-uninstall implementations:

- **Windows** removes the Windows service, deregisters the machine, removes client and tool data, unregisters the application from Apps & Features, removes the installation directory from `PATH`, and launches a post-exit binary cleanup script.
- **macOS** removes the service, deregisters the machine, removes client data and the local chat-channel directory, deletes the installed binary, and removes update leftovers.

Linux exposes shared helpers such as `orbit_dir`, `remove_legacy_alias`, and `remove_directory_with_retry`, but the source explicitly does not support Linux client self-uninstall through `spawn_detached_uninstall`.

## Source And Scope

The implementation is defined in the upstream OpenFrame OSS Library source file [`clients/openframe-client/src/platform/uninstall.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/uninstall.rs). The module is consumed through the pinned `openframe_agent_lib` dependency and is part of the `openframe-client-core` area in the supplied module tree.

This document describes the behavior visible in that source file. It does not invent a command-line route or a public HTTP endpoint: the module is an internal Rust platform service invoked by the client lifecycle and command-processing layers.

## Responsibilities

Platform Uninstall separates uninstall into several responsibilities:

1. **Process detachment**: launch a second client process for self-uninstall when the current service must stop itself.
2. **Service removal**: uninstall the platform service named `client`, using the shared service adapter.
3. **Remote lifecycle cleanup**: attempt deregistration after service shutdown and retry reporting after local cleanup.
4. **Integrated-tool cleanup**: construct the tool-uninstall dependency graph and remove all managed tools.
5. **Local data cleanup**: remove logs, application-support data, the macOS chat-channel directory, and Orbit state.
6. **Update cleanup**: remove binary siblings and temporary update directories left by update or rollback operations.
7. **Installation cleanup**: remove aliases, platform registration, `PATH` entries, and the installed binary where the platform permits it.
8. **Failure tolerance**: log warnings for cleanup steps that can safely be incomplete, while returning errors from the reusable directory-removal helper when all removal strategies fail.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Client Lifecycle Or Command Handler"] --> Entry["Platform Uninstall Entry Point"]
    Entry --> Detached["Detached Uninstall Process"]
    Entry --> Service["Cross-Platform Service Manager"]
    Entry --> Deregister["Deregistration Service"]
    Entry --> Tools["Integrated Tool Uninstallation"]
    Entry --> Files["Directory And File Cleanup"]
    Entry --> Platform["Windows Or macOS Finalization"]
    Tools --> Installed["Installed Tools Service"]
    Tools --> Resolver["Tool Command Parameters Resolver"]
    Tools --> Kill["Tool Kill Service"]
    Tools --> Connections["Tool Connection Service"]
    Files --> Retry["Retry And Force Removal"]
    Platform --> Binary["Binary Or Cleanup Script"]
```

The module is a coordinator rather than a storage or transport layer. It obtains platform paths and service behavior from shared client abstractions, then invokes those abstractions in an order that prevents the running service or its managed tools from recreating state during deletion.

## Component Inventory

### Public Functions

| Function | Role | Availability |
| --- | --- | --- |
| `orbit_dir` | Returns the Orbit state directory. | Windows, macOS, and Linux path selection |
| `remove_directory_with_retry` | Removes a directory with retries, unlock attempts, and force deletion. | All supported compilation targets |
| `remove_legacy_alias` | Removes only an alias proven to belong to the installed client. | All targets, with platform-specific alias validation |
| `spawn_detached_uninstall` | Starts `openframe-client uninstall` in a detached process. | Intended for Windows and macOS self-uninstall |
| `uninstall_integrated_tools` | Builds tool-cleanup services and uninstalls managed tools. | Shared implementation |
| `uninstall_windows` | Performs the Windows uninstall sequence. | Windows only |
| `uninstall_macos` | Performs the macOS uninstall sequence. | macOS only |

### Internal Helpers

| Helper | Purpose |
| --- | --- |
| `remove_binary_siblings` | Deletes files next to the executable whose names begin with the executable name and a dot, covering update artifacts such as `.lkg`, `.prev`, `.old`, `.bad`, `.bak`, and timestamped backups. |
| `remove_update_temp_files` | Sweeps update leftovers and, on Windows, removes the update-staging directory. |
| `remove_orbit_dir` | Removes Orbit state with retry logic on Windows and macOS. |
| `unlock_directory_files` | On Windows, clears read-only, system, and hidden attributes with `attrib`; elsewhere, makes the tree writable with `chmod`. |
| `force_remove_directory` | Uses `rd /S /Q` on Windows or `rm -rf` on non-Windows systems, then verifies deletion. |

## Uninstall Lifecycle

The normal lifecycle is deliberately ordered. Service shutdown comes before deregistration and local deletion so that a heartbeat cannot recreate a machine record while the client is being removed. Tool cleanup runs before the client directories are deleted because tool uninstall commands may need the client configuration and connection metadata.

```mermaid
flowchart TD
    Start["Uninstall Requested"] --> Detach{"Current Process Must Stop Itself?"}
    Detach -->|"Yes"| Spawn["Spawn Detached uninstall Process"]
    Detach -->|"No"| Stop["Stop And Uninstall Client Service"]
    Spawn --> Exit["Original Process Exits"]
    Exit --> Stop
    Stop --> Deregister["Best-Effort Deregistration"]
    Deregister --> ToolCleanup["Uninstall Integrated Tools"]
    ToolCleanup --> LocalCleanup["Remove Logs And Application Data"]
    LocalCleanup --> Orbit["Remove Orbit State"]
    Orbit --> Updates["Remove Update Artifacts And Temporary Files"]
    Updates --> PlatformCleanup["Platform-Specific Finalization"]
    PlatformCleanup --> Report["Retry Unreported Deregistration"]
    Report --> Complete["Uninstall Complete"]
```

The final reporting position differs slightly by platform because the platform-specific cleanup has different constraints:

- On Windows, the retry occurs before the process launches the binary cleanup script, allowing the current process to report while it is still running.
- On macOS, the retry occurs after the installed binary and local files have been removed, but before the function returns.

## Detached Self-Uninstall

`spawn_detached_uninstall` invokes the current installed executable with the `uninstall` subcommand through the shared detached-process helper. The child is intentionally out of process: removing the service can stop the process that initiated the uninstall, so cleanup must survive the service transition.

The function logs the child process identifier and returns an error if the detached process cannot be started. It does not itself perform deletion or wait for completion.

The source documents Linux self-uninstall as unsupported. Therefore, callers should not treat the detached helper as a portable self-removal mechanism across all operating systems.

## Service Removal

Both platform implementations construct a `ServiceConfig` with the same identity:

- Service name: `client`
- Display name: `OpenFrame Client Service`
- Description: `OpenFrame client service for remote management and monitoring`
- Executable path: the current executable returned by the process environment

The resulting `CrossPlatformServiceManager` is asked to uninstall the service. A service-uninstall failure is logged as a warning and does not stop the remaining cleanup, because the service may already be absent or may be removable independently of the rest of the client installation.

## Integrated Tool Cleanup

`uninstall_integrated_tools` creates the dependencies required by `ToolUninstallService`:

```mermaid
flowchart TD
    Directory["Directory Manager"] --> Installed["Installed Tools Service"]
    Directory --> Initial["Initial Configuration Service"]
    Directory --> Agent["Agent Configuration Service"]
    Initial --> Resolver["Tool Command Parameters Resolver"]
    Agent --> Resolver
    Resolver --> ToolUninstall["Tool Uninstall Service"]
    Installed --> ToolUninstall
    Resolver --> ToolUninstall
    Kill["Tool Kill Service"] --> ToolUninstall
    Connections["Tool Connection Service"] --> ToolUninstall
    Directory --> Connections
    ToolUninstall --> AllTools["Uninstall All Integrated Tools"]
```

The setup sequence is:

1. Create `InstalledToolsService` from the directory manager.
2. Create `InitialConfigurationService` and `AgentConfigurationService`.
3. Give both configuration services to `ToolCommandParamsResolver`.
4. Create `ToolKillService` to stop running tool processes or services as needed by tool removal.
5. Create `ToolConnectionService` from the directory manager.
6. Inject all dependencies into `ToolUninstallService`.
7. Call `uninstall_all`.

Initialization failures are returned with context. During the platform uninstall sequence, a failure from the complete tool operation is logged as a warning and cleanup continues. This allows removal of the client itself even when an individual integrated tool is unavailable or cannot be removed cleanly.

## Directory And Artifact Cleanup

### Application And Log Directories

The platform implementations remove the log directory first when it is distinct from the application-support directory. They then remove the application-support directory. The identity check prevents attempting to delete the same directory twice when both directory-manager accessors resolve to the same path.

`remove_directory_with_retry` provides the common deletion policy:

1. Return successfully when the target does not exist.
2. Check for disappearance before each attempt.
3. Retry up to the requested number of attempts.
4. Use exponential backoff between attempts, capped at eight seconds.
5. Near the final attempt, try to unlock files.
6. On Windows sharing violations, invoke lock-aware holder recovery before retrying.
7. On the final failure, invoke platform force deletion.
8. Verify that force deletion actually removed the directory.
9. Return a detailed error if the directory still exists after all strategies.

The platform uninstall functions catch errors from this helper and log warnings, so a locked directory does not prevent the remaining uninstall stages from running.

### Orbit State

`orbit_dir` identifies the Orbit directory used for the Orbit node key and `osquery.db`. The source notes that leaving this directory behind can cause a reinstall to rejoin the previous Fleet team. Windows resolves the path below `ProgramFiles`; macOS and Linux use `/opt/orbit`.

On Windows and macOS, `remove_orbit_dir` checks for existence and then delegates to the retrying directory remover. Failure is logged rather than returned from the platform uninstall function.

### Update Artifacts

`remove_binary_siblings` scans the installed executable's parent directory and removes only entries whose names start with the executable filename followed by a dot. This prefix-based policy covers update artifacts without relying on a fixed suffix list.

The helper does not remove every file in the installation directory, and it logs failures individually. This limits cleanup to files associated with the installed executable while avoiding unrelated sibling tools.

`remove_update_temp_files` also sweeps the system temporary directory. On Windows it additionally removes the update-staging directory and ignores a not-found result. Other staging-removal failures are warnings.

### Legacy Alias

`remove_legacy_alias` is a conservative compatibility cleanup:

- On Windows, it checks that `openframe.cmd` contains the exact shim generated for the current executable.
- On Unix-like systems, it checks that `openframe` is a symbolic link targeting the installed executable.

If the alias does not match the expected client-owned form, the function leaves it untouched. This is important because `openframe` can also be the name of another CLI binary.

## Windows Uninstall

The Windows implementation follows this sequence:

```mermaid
sequenceDiagram
    participant C as "Client Process"
    participant S as "Windows Service Manager"
    participant D as "Deregistration Service"
    participant T as "Tool Uninstall Service"
    participant F as "Filesystem"
    participant W as "Cleanup Script"
    C->>S: "Uninstall client service"
    S-->>C: "Success or warning"
    C->>D: "Best-effort deregistration"
    C->>T: "Uninstall integrated tools"
    T-->>C: "Success or warning"
    C->>F: "Remove logs, app support, Orbit, and update data"
    C->>F: "Remove Apps & Features registration"
    C->>F: "Remove installation directory from PATH"
    C->>D: "Retry unreported deregistration"
    C->>W: "Launch post-exit binary cleanup"
    W-->>C: "Cleanup continues after process exit"
```

Windows-specific finalization includes:

- Calling `apps_entry::unregister` to remove the Apps & Features entry.
- Removing the installed binary's parent directory from the system `PATH` through the service abstraction.
- Launching `execute_binary_cleanup_script` if the installed binary still exists. The script is necessary because a running process cannot reliably delete its own executable.

The cleanup script is launched after the final deregistration retry. Its launch failure is logged as a warning, while the uninstall function still reports completion.

## macOS Uninstall

The macOS implementation performs the shared service, deregistration, tool, log, application-support, Orbit, and update cleanup steps, then removes the installed binary directly.

The macOS-specific behavior is:

1. Remove the client service.
2. Perform best-effort deregistration.
3. Uninstall integrated tools.
4. Remove logs and application-support data.
5. Remove the parent directory of the configured chat-channel endpoint.
6. Remove Orbit state.
7. Retry binary deletion up to three times, waiting one second between failures.
8. Remove binary siblings and update temporary files.
9. Retry any unreported deregistration.

If the binary remains after three attempts, the function logs that manual cleanup may be required. Unlike Windows, the source does not launch a separate binary cleanup script for macOS.

## Error Handling And Observability

The module uses `anyhow::Result` and contextual errors for operations whose failure should be visible to a caller, especially process spawning, service initialization, tool-service initialization, and directory force-removal.

Most uninstall-stage failures are intentionally warning-level rather than fatal:

- Service removal can fail because the service is already absent.
- Tool removal can be incomplete while client cleanup remains useful.
- A directory can be locked by another process.
- A registration or `PATH` entry may already have been removed.
- A post-exit cleanup script may fail to launch.

Informational logs identify successful removal and the path being processed. Warning logs include the failed operation, the affected path where relevant, and the retry or fallback context. Operators should use these messages to distinguish a completed uninstall from residual manual cleanup.

## Platform Behavior Matrix

| Concern | Windows | macOS | Linux |
| --- | --- | --- | --- |
| Platform uninstall entry point | `uninstall_windows` | `uninstall_macos` | No platform uninstall function in this source |
| Service removal | Yes | Yes | Not provided here |
| Integrated-tool removal | Yes | Yes | Shared helper available, platform entry not provided |
| Orbit path | `%ProgramFiles%\\Orbit` or default `C:\\Program Files\\Orbit` | `/opt/orbit` | `/opt/orbit` |
| Orbit removal | Yes | Yes | Helper is compiled out for this cleanup path |
| Chat-channel directory removal | No explicit step | Yes | No explicit step |
| Apps & Features removal | Yes | No | No |
| System `PATH` removal | Yes | No explicit step | No |
| Binary removal | Deferred to cleanup script | Direct removal with retries | Not provided here |
| Detached self-uninstall | Supported by design | Supported by design | Explicitly unsupported |
| Force directory removal | `rd /S /Q` after attribute and lock handling | `rm -rf` fallback | `rm -rf` helper implementation |

## Dependencies And Integration Points

The module directly coordinates these client capabilities from the supplied tree:

- **Service Core and Service Adapter**: service identity, stop, and uninstall operations.
- **Platform Directories**: application-support, log, staging, and tool paths.
- **Platform Detached Process**: detached self-uninstall launch.
- **Platform File Lock and Windows Cleanup**: lock-aware Windows deletion and post-exit executable removal.
- **Update Cleanup Service**: stale update artifact sweeping.
- **Deregistration Service**: best-effort machine deregistration and retry of unreported results.
- **Installed Tools, Tool Connection, Tool Kill, and Tool Command Parameters Services**: integrated-tool teardown.
- **Applications Entry and Service PATH helpers**: Windows shell integration cleanup.
- **macOS Chat Channel**: endpoint parent-directory cleanup.

These are integration points rather than duplicate implementations. Platform Uninstall delegates lifecycle-specific behavior to them and is responsible for ordering, platform selection, fallback behavior, and logging.

## Operational Invariants

The implementation preserves several important invariants:

- **Do not delete an unrelated alias**: legacy aliases are removed only after exact ownership checks.
- **Stop the service before deleting state**: this reduces the chance that background activity recreates records or files.
- **Attempt deregistration before destructive cleanup**: the client has a better opportunity to report its removal while configuration and connectivity still exist.
- **Do not fail the whole uninstall for optional cleanup**: warnings allow later cleanup stages to run.
- **Verify force deletion**: a successful system command is not treated as sufficient if the target still exists.
- **Avoid duplicate directory deletion**: log and application-support paths are compared before cleanup.
- **Protect the executable from self-deletion constraints**: Windows uses a post-exit cleanup process, while macOS retries direct deletion.
- **Cover future update suffixes**: executable siblings are matched by prefix instead of an enumerated suffix list.

## Maintenance Guidance

Changes to this module should be reviewed against all of the following questions:

1. Does the new cleanup step run after the service has stopped?
2. Could it delete data owned by another application or CLI?
3. Does it need the client configuration before application-support data is removed?
4. Should its failure be fatal, contextual, or a warning that permits continuation?
5. Can the current process remove the target, or does cleanup need a detached process?
6. Does the operation work on both Windows and macOS, or require conditional compilation?
7. Does a force-delete path verify that the target is really gone?
8. Could a failed local step prevent the final deregistration retry?

Because the implementation is in an upstream library, changes should also account for the version consumed by OpenFrame OSS Tenant and for behavior differences between the library source and the packaged client.

## Summary

Platform Uninstall is the OpenFrame client's coordinated teardown layer. It combines service lifecycle management, remote deregistration, integrated-tool removal, filesystem cleanup, update-artifact handling, and platform-specific installation removal. Its most important design properties are ordered cleanup, conservative ownership checks, retry and force-removal fallbacks, and warning-based continuation for nonessential failures. Windows and macOS receive complete self-uninstall flows, while Linux self-uninstall remains explicitly unsupported by this implementation.
