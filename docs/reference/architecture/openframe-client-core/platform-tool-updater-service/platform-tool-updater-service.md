# Platform Tool Updater Service

The Platform Tool Updater Service module updates an installed tool that is managed as an operating-system service. It implements the shared `ToolUpdater` lifecycle used by the OpenFrame client and specializes that lifecycle for service installation semantics: stop the service, terminate residual processes, stage a safe replacement, restart the service, and restore the previous executable when the update fails.

The implementation is supplied by the OpenFrame OSS Library and runs in this repository through the OpenFrame client artifact. The source implementation is [`service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/service.rs).

## Purpose And Scope

`ServiceToolUpdater` is the service-installation strategy behind the platform tool-updater subsystem. It does not decide which updater to create or persist the overall update state. Instead, it supplies the service-specific operations required by the common updater orchestration layer:

- Fetch an archive or executable payload without modifying the active installation.
- Stop the managed service and kill residual tool processes before replacement.
- Resolve the executable path from the installed tool record and directory manager.
- Back up ordinary service binaries before writing the new payload.
- Replace a single executable, or extract a complete macOS application bundle.
- Start the service after a successful update.
- Roll back to the backup when one exists.
- Apply Windows-specific remediation when an old executable remains locked.

The module is intentionally asynchronous and uses `anyhow::Result` for contextual errors. Best-effort cleanup and process termination are logged as warnings where they should not prevent the main update from continuing.

## Position In The Updater Architecture

The common updater layer selects an implementation from the installed tool's `Installation` value. `run_update` creates the selected updater and drives the shared `fetch`, `prepare`, `apply`, `finalize`, and `rollback` contract. `ServiceToolUpdater` is the implementation for service-managed installations.

```mermaid
flowchart LR
    Orchestrator["Tool Updater Core"] -->|"run_update"| Factory["Updater Factory"]
    Factory -->|"service installation"| ServiceUpdater["Service Tool Updater"]
    Factory -->|"standard installation"| StandardUpdater["Standard Tool Updater"]
    Factory -->|"GUI app installation"| GuiUpdater["GUI App Tool Updater"]
    ServiceUpdater --> Download["GitHub Download Service"]
    ServiceUpdater --> ProcessControl["Tool Kill Service"]
    ServiceUpdater --> Files["Directory Manager and Binary Writer"]
    ServiceUpdater --> ServiceControl["System Service Adapter"]
```

The module is part of the `openframe-client-core` library in the OpenFrame OSS Library. In this repository, that library is consumed as the `openframe_agent_lib` Cargo dependency at version `v0.0.5`, while the Java services and deployment manifests provide the surrounding control-plane and runtime environment.

## Core Components

### Service Tool Updater

`ServiceToolUpdater` stores a `ToolUpdaterDeps` value. Those dependencies include:

- `GithubDownloadService` for downloading and extracting update assets.
- `ToolKillService` for stopping a service-managed tool and killing remaining processes.
- `DirectoryManager` for resolving agent, tool, and update paths.
- `ToolCommandParamsResolver`, supplied through the shared dependency structure for updater strategies and related command handling.

The constructor `new` performs no I/O. It creates an updater that is ready to participate in the common lifecycle.

### Shared Update Contract

The service implementation fulfills the following operations:

| Operation | Service-specific responsibility |
| --- | --- |
| `fetch` | Download an executable, or retain a macOS application archive for whole-bundle extraction. |
| `prepare` | Stop the service, kill residual processes, clear an old aside file, record survivors, and create a backup when possible. |
| `apply` | Write a new executable, or remove and extract a macOS `.app` bundle. |
| `finalize` | Resolve Windows locking conditions, start the service, and remove the backup. |
| `rollback` | Restore the backup and attempt to restart the service. |

The shared `UpdateContext` carries the optional backup path and a restart flag. This implementation sets `needs_restart` to `false` during preparation because it explicitly starts the service during finalization.

## Dependency Relationships

```mermaid
flowchart TD
    ServiceUpdater["Service Tool Updater"] --> DownloadService["GitHub Download Service"]
    ServiceUpdater --> KillService["Tool Kill Service"]
    ServiceUpdater --> DirectoryManager["Directory Manager"]
    ServiceUpdater --> BinaryWriter["Binary Writer"]
    ServiceUpdater --> SystemService["System Service Controls"]
    ServiceUpdater --> BackupHelpers["Backup And Cleanup Helpers"]
    DownloadService --> RemoteAsset["Configured Update Link"]
    KillService --> RunningTool["Service And Tool Processes"]
    DirectoryManager --> ToolPaths["Agent And Tool Paths"]
    BinaryWriter --> Executable["Installed Executable"]
    SystemService --> OperatingSystem["Operating-System Service Manager"]
```

The service updater depends on abstractions from the OpenFrame OSS Library rather than directly embedding platform-specific service commands. Conditional compilation selects additional behavior for Windows and macOS.

## Update Lifecycle

### Fetch Phase

For ordinary service installations, `fetch` calls `download_and_extract`. The download service retrieves the configured link, supports ZIP and tar-gzip archives, extracts the configured target file, and rejects payloads below its minimum binary-size threshold.

On macOS, a target whose name contains `.app/` is treated as a bundle update. In that case, `fetch` calls `download_archive` and keeps the archive intact because `apply` must extract the entire bundle rather than copy one file from it.

```mermaid
sequenceDiagram
    participant Core as Tool Updater Core
    participant Service as Service Tool Updater
    participant Downloads as GitHub Download Service
    participant Source as Update Asset Source
    Core->>Service: fetch(tool, configuration)
    Service->>Downloads: download archive or extract target
    Downloads->>Source: download with retry
    Source-->>Downloads: archive bytes
    alt macOS application bundle
        Downloads-->>Service: complete archive bytes
    else ordinary service executable
        Downloads->>Downloads: extract ZIP or tar-gzip target
        Downloads-->>Service: executable bytes
    end
    Service-->>Core: fetched bytes
```

### Prepare Phase

`prepare` first requests a non-fatal service stop. It then asks the kill service to terminate any remaining processes matching the tool-agent identifier. The second operation is important when a tool was previously installed as a standard process and still has a process outside the service manager's control.

After a two-second settling delay, the updater resolves the executable path and clears any aside binary left by an earlier replacement attempt. It records update survivors for diagnostics. Ordinary binaries are backed up through the shared backup helper. macOS `.app` bundles skip the backup because the implementation treats them as protected and too large for this backup path.

The executable path is resolved as follows:

1. Obtain the agent path for the tool-agent identifier.
2. If the installation is a service with an explicit executable path, use it directly when it is absolute or contains a Windows drive marker.
3. Otherwise resolve a relative executable path beside the agent path.
4. Fall back to the agent path when no service-specific executable path is available.

```mermaid
flowchart TD
    Prepare["Prepare Service Update"] --> Stop["Request Service Stop"]
    Stop --> Kill["Kill Remaining Tool Processes"]
    Kill --> Wait["Wait Two Seconds"]
    Wait --> Resolve["Resolve Executable Path"]
    Resolve --> Clear["Clear Aside Binary"]
    Clear --> Survivors["Log Update Survivors"]
    Survivors --> Bundle{{"macOS App Bundle?"}}
    Bundle -->|"yes"| NoBackup["Skip Backup"]
    Bundle -->|"no"| Backup["Create Binary Backup"]
    NoBackup --> Context["Return Update Context"]
    Backup --> Context
```

Failure to stop the service or kill residual processes is logged as non-fatal during preparation. Failure to create a required ordinary-binary backup is fatal because rollback would otherwise be unsafe.

### Apply Phase

For an ordinary service binary, `apply` calls `binary_writer::write_executable`. The writer creates parent directories, attempts permission recovery when file creation fails, writes and flushes the bytes, attempts to synchronize them to disk, closes the file handle, and applies executable permissions.

For a macOS application bundle, `apply` instead:

1. Removes the old bundle at the resolved path.
2. Gets the tool folder from `DirectoryManager`.
3. Extracts the complete archive into that folder.
4. Applies executable permissions to the resolved executable when it exists.
5. Returns without changing the installation descriptor.

The method returns `None` for the installation result in both paths. The installation type is therefore preserved by this updater; installation-type transitions are handled by the migration subsystem rather than by `ServiceToolUpdater`.

### Finalize Phase

When the installed tool has a service name, finalization starts the service after the replacement has been applied. On Windows, the updater performs additional checks before starting:

- It checks whether the aside binary can be cleared.
- If the old image is still locked, it invokes orphan remediation before attempting a normal start.
- If the service manager reports that the service is already active, it treats that as a possible recovery restart on the updated binary.
- If the service is stopped, it waits for the executable to become unlocked before starting it.

After a successful finalization path, the updater removes the ordinary binary backup. A service without a service-name installation record skips service start but still performs backup cleanup.

### Rollback Phase

Rollback restores the backed-up executable to the resolved path. If the installation has a service name, it then attempts to start the service again. A restart failure is logged as non-fatal after the file has been restored.

macOS bundle updates have no backup path. Rollback therefore logs a warning and returns successfully, indicating that a fresh installation from the server is required rather than pretending that a local bundle restore occurred.

```mermaid
stateDiagram-v2
    [*] --> Prepared
    Prepared --> Applied: payload written or bundle extracted
    Applied --> Finalizing: finalize called
    Finalizing --> Running: service started
    Finalizing --> Failed: start or lock failure
    Applied --> RollingBack: update failure
    Finalizing --> RollingBack: update failure
    RollingBack --> Restored: backup restored
    RollingBack --> ReinstallRequired: no bundle backup
    Restored --> Running: restart attempted
    Running --> [*]
    Failed --> [*]
    ReinstallRequired --> [*]
```

## Platform-Specific Behavior

### Windows

Windows executable locking is the most specialized part of this module. The updater uses an aside-file convention while replacing binaries and checks whether the old image can be cleared before starting the service.

If the old image remains locked, `remediate_orphaned_service` attempts to stop the service and kill the tool process. It then distinguishes between a surviving tool process and a non-process lock holder such as an antivirus scan:

- A surviving tool process causes remediation to leave the service stopped until the process exits.
- A lock with no surviving tool process is logged, but does not prevent a service restart.
- The updater waits for the executable unlock interval and attempts to start the service.

These remediation operations are best effort. Errors are reported through warnings or errors and do not convert every cleanup problem into an update failure.

### macOS

A `.app` update is handled as a complete archive extraction. The old bundle is removed before extraction, and backup creation is skipped. The executable permission step is applied after extraction when the resolved executable exists.

### Other Platforms

Other target platforms use the ordinary single-executable path: download and extract the target binary, stop the service, write the executable, start the service, and remove the backup after finalization.

## Relationship To Migration

The updater strategy and installation migration are separate concerns. The migration layer compares the current installation type with the target `InstallationType`. When they differ, it creates a `ToolMigrator`; the currently supported migration path shown by the library is standard installation to GUI application on supported desktop platforms.

`ServiceToolUpdater` is selected when the target remains a service installation. It does not convert a service to another installation type and does not modify the `Installation` record returned by the common updater flow.

## Failure Handling And Recovery

The module uses several recovery layers:

- Download failures retain contextual URL and extraction errors from the download service.
- Service-stop and process-kill failures during preparation are warnings because a later kill, lock check, or operating-system operation may still make the update safe.
- Backup creation failures for ordinary binaries stop preparation.
- Binary-write failures include the tool-agent identifier in their context.
- Service-start failures include the service name and fail finalization.
- Rollback restoration failures propagate as errors.
- Rollback restart failures are warnings after restoration.
- Bundle updates without a backup explicitly report that server-side reinstallation is required.

This design prioritizes avoiding an update that silently leaves a stale process running. It also records survivor and locking information to support diagnosis when operating-system state prevents an immediate replacement.

## Observability

The implementation emits structured tracing events keyed by `tool_id` for the major lifecycle boundaries:

- Preparing, stopping, killing, and finalizing a service tool.
- Applying an ordinary binary or extracting an application bundle.
- Starting and restarting a service.
- Skipping a bundle backup.
- Detecting an orphaned process or a locked old executable.
- Restoring a backup during rollback.

Warnings generally represent recoverable or best-effort conditions. Errors identify conditions that may leave a service stopped or require manual/server-side recovery. Operators should correlate these messages with the tool-agent identifier and service name.

## Security And Integrity Considerations

The module writes downloaded bytes to an executable path and starts the resulting service. Its safety boundaries are therefore significant:

- The download configuration supplies the remote link and target file name; the download service validates supported archive formats and minimum payload size.
- The executable is written only after the running service and residual tool processes have been addressed.
- Parent directories are created and executable permissions are applied through the shared binary writer.
- Backups provide a local recovery path for ordinary binaries.
- A locked old process is not blindly ignored on Windows when the process is still alive.
- The service updater does not itself define artifact authenticity verification; integrity and trust of the configured download source must be enforced by the surrounding update configuration and delivery system.

## Maintenance Guidance

Changes to this module should preserve the shared `ToolUpdater` lifecycle and the distinction between service updates and installation migrations. In particular:

1. Keep `fetch` side-effect free with respect to the installed executable.
2. Ensure every new replacement path addresses running processes before writing.
3. Preserve backup behavior for rollback-capable installation types.
4. Keep macOS bundle handling atomic at the bundle level rather than treating the bundle as one ordinary file.
5. Treat Windows lock remediation as a safety boundary, not merely as cleanup.
6. Keep service start and rollback behavior explicit so a failed update does not leave the expected service state ambiguous.

## Source And Artifact Context

The implementation documented here is maintained in the OpenFrame OSS Library at commit `7a569d782b661df3a80986fb78063b66ec1c244b`. The OpenFrame OSS Tenant repository consumes the client library as part of its runtime service platform. The module itself does not publish an HTTP endpoint or a standalone container; it executes inside the OpenFrame client process and participates in client-to-platform tool lifecycle operations.
