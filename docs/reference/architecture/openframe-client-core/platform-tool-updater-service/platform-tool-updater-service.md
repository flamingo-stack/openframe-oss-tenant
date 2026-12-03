# Platform Tool Updater Service

The Platform Tool Updater Service module implements the service-installation strategy for the OpenFrame client tool updater. It is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs inside this repository's OpenFrame client. The implementation coordinates download, process shutdown, executable replacement, service restart, backup cleanup, and rollback for tools represented by the `Installation::Service` variant.

Source implementation: [service.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/service.rs).

## Purpose And Scope

The Platform Tool Updater Service module is the service-specific implementation of the common `ToolUpdater` lifecycle. It does not decide which tool should be updated or retrieve update policy. Instead, it performs the filesystem and service-control operations needed after the common updater has selected a service installation.

Its responsibilities are to:

- Resolve the executable path from the installed tool and directory manager.
- Download either an extracted executable or, on macOS, an archive for an application bundle.
- Stop the service and terminate remaining managed processes before replacement.
- Preserve a rollback copy when the installation is a regular executable.
- Replace the executable or extract a complete macOS application bundle.
- Wait for Windows executable locks and remediate orphaned service processes.
- Start the updated service and remove temporary backup state.
- Restore the previous executable and attempt a service restart when the update fails.

The module does not provide a standalone command-line entry point. It is instantiated by the broader updater factory and consumed through the asynchronous `ToolUpdater` trait.

## Position In The Updater Architecture

The common updater selects an implementation based on the installed tool's installation type. A service installation is routed to `ServiceToolUpdater`; standard and GUI application installations are handled by their corresponding strategies. The service implementation receives a `ToolUpdaterDeps` value containing the download, process-control, directory, and command-parameter services.

```mermaid
flowchart LR
    ToolRecord["Installed Tool"] --> Factory["Updater Factory"]
    Factory --> ServiceUpdater["Service Tool Updater"]
    Factory --> OtherStrategies["Other Updater Strategies"]
    ServiceUpdater --> Download["GitHub Download Service"]
    ServiceUpdater --> Kill["Tool Kill Service"]
    ServiceUpdater --> Directories["Directory Manager"]
    ServiceUpdater --> Writer["Binary Writer"]
    ServiceUpdater --> ServiceControl["System Service Control"]
    ServiceUpdater --> Filesystem["Tool Filesystem"]
```

The service strategy is part of the `openframe_agent_lib` dependency at version `v0.0.5` in the Cargo ecosystem facts for this repository. The source shown here is therefore library code executed by the tenant's OpenFrame client rather than code defined locally in this repository.

## Core Components

### ServiceToolUpdater

`ServiceToolUpdater` stores a `ToolUpdaterDeps` value. The dependency bundle provides:

- `GithubDownloadService` for downloading and extracting update assets.
- `ToolKillService` for stopping the installed service and terminating managed processes.
- `DirectoryManager` for resolving agent and tool locations.
- `ToolCommandParamsResolver`, retained in the shared dependency bundle for updater implementations and command-related operations.

The constructor `new` performs no I/O. It only captures the dependency bundle for later lifecycle operations.

### ToolUpdater Contract

The implementation fulfills five asynchronous operations:

| Operation | Function Of The Service Strategy | Main Side Effects |
| --- | --- | --- |
| Fetch | Download an executable or macOS bundle archive | Network and temporary memory use |
| Prepare | Stop the service, kill residual processes, clear stale files, and create a backup | Service state and filesystem changes |
| Apply | Write the executable or extract a complete application bundle | Replaces the installed artifact |
| Finalize | Resolve locks, start the service, and delete the backup | Service restart and cleanup |
| Rollback | Restore the backup and attempt to start the service | Restores prior executable state |

`UpdateContext` carries the optional backup path and a restart flag between phases. The service strategy currently returns `needs_restart: false` from `prepare`, because it performs the service restart itself during finalization.

## Executable Path Resolution

`resolve_executable_path` first asks `DirectoryManager` for the agent path associated with the tool agent identifier. For a service installation with an explicit executable path, it applies these rules:

1. An absolute Unix path, or a path containing a Windows drive marker, is used directly.
2. A relative executable path is resolved beside the agent path.
3. If the installation does not provide a service executable path, the agent path is used as the executable path.

This allows service records to represent both platform-specific absolute paths and paths relative to the managed agent directory.

```mermaid
flowchart TD
    Start["Resolve Service Executable"] --> Explicit{"Has Service Executable Path?"}
    Explicit -->|"No"| Agent["Use Agent Path"]
    Explicit -->|"Yes"| Absolute{"Absolute Or Drive-qualified?"}
    Absolute -->|"Yes"| Direct["Use Configured Path"]
    Absolute -->|"No"| Relative["Join Path With Agent Directory"]
    Agent --> Result["Resolved Executable Path"]
    Direct --> Result
    Relative --> Result
```

## Update Lifecycle

The common updater invokes the lifecycle in order. `fetch` intentionally happens before `prepare`, so the currently running service remains untouched while the replacement asset is downloaded.

```mermaid
sequenceDiagram
    participant Orchestrator as Updater Orchestrator
    participant Service as Service Tool Updater
    participant Download as Download Service
    participant Kill as Tool Kill Service
    participant Writer as Binary Writer
    participant SCM as System Service Control

    Orchestrator->>Service: fetch(tool, config)
    Service->>Download: download asset
    Download-->>Service: fetched bytes
    Orchestrator->>Service: prepare(tool)
    Service->>Kill: stop installed service
    Service->>Kill: stop remaining tool processes
    Service->>Service: clear stale aside binary and create backup
    Service-->>Orchestrator: UpdateContext
    Orchestrator->>Service: apply(tool, config, bytes)
    Service->>Writer: write executable or extract bundle
    Service-->>Orchestrator: updated installation
    Orchestrator->>Service: finalize(tool, context)
    Service->>SCM: verify lock and start service
    Service->>Service: remove backup
    Service-->>Orchestrator: success
```

### Fetch

For normal service assets, `fetch` calls `GithubDownloadService::download_and_extract`, returning the extracted executable bytes. This keeps archive handling outside the updater strategy.

On macOS, a target filename containing `.app/` identifies an application bundle download. In that case the method calls `download_archive` instead. The archive must remain intact because `apply` extracts the complete bundle rather than writing one binary.

### Prepare

`prepare` performs the following operations:

1. Logs that preparation has started.
2. Requests a best-effort service stop. A stop failure is logged as non-fatal.
3. Stops remaining processes by tool-agent pattern. This covers processes that may have been launched by the tool runner even when the record now describes a service installation.
4. Waits two seconds to allow shutdown and handle release.
5. Resolves the executable path.
6. Clears any stale aside binary and records update survivors.
7. Skips backup for macOS application bundles because they are protected and potentially large.
8. Otherwise creates a binary backup and returns its path in `UpdateContext`.

The method does not fail solely because the service could not be stopped or a residual process could not be killed. The later write and finalization phases remain responsible for determining whether replacement is safe.

### Apply

For a standard service executable, `apply` calls `binary_writer::write_executable`. The writer creates parent directories, attempts permission and lock recovery when file creation fails, writes and flushes the bytes, performs a bounded sync, closes the file handle, and restores executable permissions.

For a macOS `.app` bundle, `apply` instead:

1. Removes the old application bundle.
2. Resolves the tool folder.
3. Extracts the downloaded archive into that folder.
4. Sets executable permissions on the resolved executable when it exists.
5. Returns without changing the installation metadata.

The method returns `Ok(None)` for both paths because the update does not change the installation variant.

### Finalize

For a service installation, finalization is platform-aware:

- On Windows, it probes the aside binary before starting the service. A locked aside file indicates that a pre-update process may still be executing the old image.
- If the old image is still held, the updater invokes orphan remediation. It stops the service, kills the process by tool-agent identifier, clears the aside binary when possible, and checks whether the tool process truly remains alive.
- If no tool process remains, a non-process lock holder such as an antivirus scan does not permanently block restart. The updater waits for the executable lock for the configured interval and then proceeds.
- If the service is already active, the updater treats that as a possible service-control-manager recovery restart and avoids treating it as an error.
- Otherwise, it waits for the executable to become available and starts the service through `ToolKillService::start_service_tool`.

After the service-start path completes, `cleanup_backup` removes the rollback copy. A failure to start the service is returned with service-specific context.

On non-Windows platforms, the platform-specific lock and orphan checks are omitted. The service start still occurs for `Installation::Service`, followed by backup cleanup.

### Rollback

Rollback is used when a later update phase fails after a backup has been created. If no backup exists, which is expected for a macOS application bundle, the method logs that server-side reinstallation is required and returns without attempting restoration.

For a regular executable, rollback resolves the executable path and calls `restore_from_backup`. If the installation contains a service name, it then attempts to start the service. A restart failure is logged as non-fatal because the previous binary has already been restored.

## Platform-Specific Behavior

### Windows Service Replacement

Windows executables can remain locked by a process after the service controller reports that the service has stopped. The implementation therefore treats the filesystem as authoritative for the old-image check. It uses the aside binary and executable lock probes to distinguish three conditions:

- The old process has released the file: continue to service start.
- A non-tool process temporarily holds the file: wait, then continue according to the bounded probe.
- The old tool process survives: leave the service stopped rather than starting an ambiguous binary state.

The best-effort remediation path logs failures rather than converting every cleanup problem into an update failure. It only abstains from starting when a tool process is confirmed to remain alive.

### macOS Application Bundles

A macOS bundle is updated as an archive because replacing only its executable is insufficient for bundle contents and metadata. The strategy removes the previous bundle and extracts the archive into the tool folder. It deliberately does not create a backup, so rollback cannot restore the previous bundle in place.

### Other Platforms

The regular path writes the downloaded bytes to the resolved executable and starts the configured service. Platform-specific service and filesystem helpers encapsulate the underlying operating-system behavior.

## Failure And Recovery Semantics

The implementation uses a mix of fatal and non-fatal errors:

- Download failures are returned because there is no update payload to apply.
- Backup creation failures are returned for regular executables because rollback safety would otherwise be lost before replacement.
- Service-stop and process-kill failures during preparation are warnings, allowing the updater to attempt replacement and expose a more precise failure later.
- Executable write and bundle extraction failures are returned with the tool-agent identifier.
- Service-start failures during finalization are returned and can trigger the common updater's rollback path.
- Rollback restart failures are warnings because restoration has already completed.
- Missing bundle backups are warnings because the bundle must be reinstalled from the server.

This design favors safe replacement while avoiding false failures for shutdown races and transient process-control issues.

## Data And State Boundaries

The module consumes two principal models:

- `InstalledTool`, which supplies the tool-agent identifier, installation variant, service name, optional executable path, and asset metadata.
- `DownloadConfiguration`, which supplies the operating-system target, source link and filename, target filename, installation type, optional bundle identifier, optional service name, and minimum operating-system version.

The updater does not persist update state itself. Backup paths and restart requirements are held in `UpdateContext` for the duration of one update attempt. Durable tool metadata and update orchestration remain responsibilities of the surrounding client services.

```mermaid
flowchart TD
    Config["Download Configuration"] --> Fetch["Fetch Asset"]
    Tool["Installed Tool"] --> Resolve["Resolve Executable"]
    Fetch --> Prepare["Prepare And Backup"]
    Resolve --> Prepare
    Prepare --> Context["Update Context"]
    Fetch --> Apply["Apply Replacement"]
    Context --> Apply
    Apply --> Finalize["Finalize And Start Service"]
    Context --> Rollback["Rollback On Failure"]
    Rollback --> Restore["Restore Backup"]
    Restore --> Restart["Restart Previous Service"]
```

## Operational Observability

The implementation emits structured tracing events keyed by `tool_id`. Important operational messages include:

- Preparation, application, finalization, and rollback boundaries.
- Service-stop and process-kill warnings.
- Backup creation and bundle-backup skips.
- Executable lock waits and surviving process diagnostics.
- Service restart success and failure.
- Missing-backup rollback warnings.

Operators should correlate these messages with the tool-agent identifier and the service name. A successful binary write does not by itself indicate a successful update; finalization must also start the service and remove temporary backup state.

## Related Module Responsibilities

The surrounding module tree separates concerns that this module composes:

- The platform tool updater core selects the updater strategy and drives the lifecycle.
- The standard and GUI application updater strategies implement non-service installation behavior.
- The migration components handle changes between installation types rather than ordinary in-place service updates.
- The download service owns network retrieval and archive extraction.
- Process, directory, binary-writing, file-lock, and system-service modules provide operating-system primitives.
- Tool installation, tool restart, and tool-run services coordinate higher-level tool state around the updater.

These responsibilities are intentionally not duplicated here. The Platform Tool Updater Service module is the service-specific orchestration layer that combines those primitives into a safe update transaction.
