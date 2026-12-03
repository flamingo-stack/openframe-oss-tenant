# Platform Tool Updater Standard

## Overview

The Platform Tool Updater Standard module implements the binary replacement strategy for standard installed tools in the OpenFrame client. It is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and runs inside the client shipped by OpenFrame OSS Tenant.

The module coordinates four update stages:

1. Fetch a replacement binary from the configured download source.
2. Stop the installed tool and preserve its current executable.
3. Write the fetched bytes to the installed executable path.
4. Remove temporary backup data and allow the client run manager to restart the tool.

If application of the update fails, the updater restores the preserved executable through its rollback path. The implementation is in [`standard.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/standard.rs).

## Scope And Role

The Platform Tool Updater Standard module is one implementation of the `ToolUpdater` strategy used by the broader Platform Tool Updater Core module. It is intended for `Installation::Standard` tools: tools represented by a directly replaceable executable rather than a macOS application bundle or a service-specific installation.

The strategy does not decide which updater to use. The Platform Tool Updater Core module performs that selection through `create_updater`. Standard installations receive `StandardToolUpdater`; macOS GUI applications and service installations are handled by their corresponding strategies. On non-macOS platforms, the current factory also falls back to the standard strategy for GUI applications.

## Architecture Overview

```mermaid
flowchart LR
    RunUpdate["Platform Tool Updater Core"] --> Factory["Updater Factory"]
    Factory --> Standard["Standard Tool Updater"]
    Standard --> Download["GitHub Download Service"]
    Standard --> Kill["Tool Kill Service"]
    Standard --> Directories["Directory Manager"]
    Standard --> Writer["Binary Writer"]
    Standard --> Backup["Backup And Restore Helpers"]
    Writer --> Executable["Installed Tool Executable"]
    Backup --> Executable
    Standard --> Restart["Tool Run Manager Restart"]
```

`StandardToolUpdater` owns a `ToolUpdaterDeps` value. The dependency bundle provides the download service, tool process control, directory resolution, and command parameter resolution. The standard implementation directly uses the first three dependencies; command parameter resolution remains part of the shared dependency contract for updater strategies.

## Core Components

### StandardToolUpdater

`StandardToolUpdater` is a small strategy object containing `ToolUpdaterDeps`. Its constructor, `new`, stores the dependency bundle without performing I/O or changing tool state.

The type implements the shared `ToolUpdater` lifecycle:

| Method | Responsibility | Standard Strategy Behavior |
| --- | --- | --- |
| `fetch` | Obtain update bytes without changing the running installation | Calls `GithubDownloadService::download_and_extract` with the download configuration |
| `prepare` | Make the installation safe to replace | Stops the tool, clears an aside binary, records update survivors, and creates a backup |
| `apply` | Install the fetched artifact | Writes bytes to the resolved executable path and returns no replacement installation metadata |
| `finalize` | Complete a successful update | Removes the backup and records that restart is expected |
| `rollback` | Recover after a failed update | Restores the backup to the executable path |

### ToolUpdaterDeps

The shared dependency bundle contains:

- `GithubDownloadService`, which downloads and extracts the configured artifact.
- `ToolKillService`, which stops the installed tool before replacement.
- `DirectoryManager`, which resolves the executable path for the tool installation.
- `ToolCommandParamsResolver`, which is available to the updater abstraction and other update strategies.

### UpdateContext

The prepare stage returns an `UpdateContext` containing:

- `backup_path`, an optional path to the preserved executable.
- `needs_restart`, which is `true` for the standard strategy because the tool is stopped before replacement and must be started again after the update.

The context is passed unchanged into finalization or rollback, allowing both paths to operate on the same backup reservation.

## Update Lifecycle

```mermaid
sequenceDiagram
    participant Core as Update Core
    participant Updater as Standard Tool Updater
    participant Download as Download Service
    participant Kill as Tool Kill Service
    participant Files as File System
    participant Writer as Binary Writer
    participant Run as Tool Run Manager

    Core->>Updater: fetch(tool, download configuration)
    Updater->>Download: download_and_extract(configuration)
    Download-->>Updater: fetched bytes
    Core->>Updater: prepare(tool)
    Updater->>Kill: stop_tool(tool agent ID)
    Kill-->>Updater: stopped or error
    Updater->>Files: clear aside binary and log survivors
    Updater->>Files: create executable backup
    Files-->>Updater: update context
    Core->>Updater: apply(tool, configuration, bytes)
    Updater->>Writer: write_executable(bytes, executable path)
    Writer-->>Updater: success or error
    alt Apply succeeds
        Core->>Updater: finalize(tool, context)
        Updater->>Files: clean up backup
        Updater->>Run: restart through run manager
    else Apply fails
        Core->>Updater: rollback(tool, context)
        Updater->>Files: restore backup to executable path
    end
```

The lifecycle is deliberately separated into download and replacement phases. Fetching can complete before the running tool is stopped, reducing the time the tool is unavailable. The replacement phase begins only after the new bytes are available.

## Fetch Stage

`fetch` delegates to `GithubDownloadService::download_and_extract` and returns the resulting `Bytes` value. The standard strategy does not inspect the installed tool during this stage and does not modify the filesystem.

The `DownloadConfiguration` supplies the source and selection information used by the download service, including the operating system, source link, source filename, target filename, installation type, and optional minimum operating-system version. Archive extraction and platform-specific artifact handling remain responsibilities of the download service.

## Prepare Stage

`prepare` performs the safety-sensitive work needed before replacement:

1. Logs that preparation has started for the tool agent identifier.
2. Calls `ToolKillService::stop_tool` so the executable is no longer running.
3. Resolves the installed executable path through `DirectoryManager` and the installation's executable-path metadata.
4. Clears any aside binary associated with a previous replacement attempt.
5. Logs update survivors for diagnostics.
6. Creates a backup of the current executable.
7. Returns an `UpdateContext` with the backup path and `needs_restart: true`.

Failure to stop the tool is enriched with the tool agent identifier and returned immediately. Because backup creation occurs after process termination and cleanup preparation, later stages can rely on the context to identify the recovery artifact.

## Apply Stage

`apply` resolves the same executable path used during preparation and calls `binary_writer::write_executable` with the downloaded bytes.

The binary writer provides the low-level file replacement behavior. It creates parent directories when needed, attempts writable-file recovery, handles platform-specific locked-file recovery where supported, flushes and synchronizes the file, closes the file handle before execution, and applies executable permissions. A write failure is returned with the affected tool agent identifier in its context.

The standard strategy returns `None` after a successful write. This indicates that the installation metadata does not need to be replaced with a new `Installation` value; the existing standard installation remains authoritative.

## Finalize Stage

`finalize` removes the backup through `cleanup_backup`. Cleanup is best-effort at this layer and is associated with the tool agent identifier for logging.

When the context indicates that a restart is required, the updater logs that the tool will be restarted by the run manager. The standard updater does not launch the process itself. Restart orchestration belongs to the surrounding client services, which can apply their normal run-state, locking, and health checks.

## Rollback Stage

`rollback` resolves the executable path again and calls `restore_from_backup` with the backup path from `UpdateContext`. This preserves the original executable when applying the new binary fails or when the shared update coordinator requests recovery.

Rollback is intentionally separate from cleanup. The restore helper decides whether a usable backup exists and performs the replacement, while the broader update coordinator can determine how to report the failed update and whether another cleanup or restart action is necessary.

```mermaid
flowchart TD
    Start["Fetched Binary"] --> Prepare["Stop Tool And Back Up Executable"]
    Prepare --> Apply["Write New Executable"]
    Apply --> Decision{{"Write Successful?"}}
    Decision -->|"Yes"| Finalize["Remove Backup"]
    Finalize --> Restart["Run Manager Restarts Tool"]
    Decision -->|"No"| Rollback["Restore Backup"]
    Rollback --> Failure["Update Reported As Failed"]
```

## Filesystem And Process Safety

The standard strategy assumes that replacing a live tool requires process coordination. Stopping the process before backup and write avoids replacing an executable that is still in use, while the backup provides a recovery point.

The implementation also participates in the platform updater's temporary-file conventions:

- `clear_aside_binary` removes stale aside files left by previous replacement attempts.
- `backup_binary` preserves the current executable before modification.
- `binary_writer::write_executable` handles directory creation, write recovery, flushing, synchronization, and executable permissions.
- `cleanup_backup` removes the preserved copy after success.
- `restore_from_backup` reinstates the preserved copy after failure.

These helpers are shared by updater strategies and are not reimplemented by `StandardToolUpdater`.

## Error And Recovery Behavior

Errors are propagated as asynchronous `anyhow::Result` values. The standard strategy adds operation-specific context where the failure would otherwise be difficult to diagnose:

- Stop failures include the tool agent identifier.
- Binary write failures include the tool agent identifier.
- Download errors retain the download service's error context.
- Backup and restore errors retain the shared helper's context.

A failure during fetch occurs before the tool is stopped. A failure during prepare may occur after process termination, so the shared update coordinator must treat the returned error as a potentially interrupted update. A failure during apply should use the returned update context for rollback. A successful finalize removes the backup and leaves restart responsibility to the run manager.

## Integration With The OpenFrame Client

The module runs as part of the OpenFrame client in the `openframe-client-core` portion of the OpenFrame OSS Library. The tenant repository consumes the corresponding client artifact through the OpenFrame client application rather than defining this Rust implementation locally.

The surrounding client subsystems provide the runtime context:

- Installed-tool models identify the tool agent, installation kind, version, assets, and executable metadata.
- Download configuration models describe the target artifact and platform constraints.
- Tool operation and run-management services coordinate exclusivity, process shutdown, and restart.
- Update state and result services can persist or publish the outcome of the shared update workflow.

Those subsystems are adjacent responsibilities. This module should remain focused on standard executable replacement and should not absorb service installation, GUI bundle migration, package-manager updates, or client self-update behavior.

## Operational Considerations

### Restart Expectations

Every successful standard update returns an update context that requires restart. Operators and maintainers should therefore expect a short interruption while the run manager starts the updated tool.

### Backup Lifetime

The backup is required until finalization or rollback completes. Changes to cleanup timing must preserve the rollback window and must account for interrupted processes that may leave temporary artifacts behind.

### Platform Differences

The updater uses shared platform-aware directory and binary-writing services. It should not assume that executable replacement has identical locking or permission behavior on Windows, macOS, and Linux. Platform-specific recovery belongs in the directory, file ACL, binary writer, or launcher layers.

### Observability

The implementation emits structured log events keyed by `tool_id`. Important events include preparation, process stopping, application, finalization, restart expectation, and rollback. These messages should be correlated with the higher-level update result when investigating failures.

## Extension Guidance

Implement a separate `ToolUpdater` strategy when an installation cannot follow the standard stop, backup, write, and restart sequence. Examples include:

- macOS GUI applications that require bundle-aware extraction or migration.
- Service installations that require service-manager operations.
- Future installation types that need metadata replacement in addition to binary replacement.

When extending the standard strategy, preserve these invariants:

1. Fetch must not mutate the running installation.
2. Prepare must stop the tool before replacing its executable.
3. Apply must write to the path resolved from the installed installation metadata.
4. Finalize must not discard the only recovery copy before success is known.
5. Rollback must use the context created by prepare.
6. Restart behavior must remain coordinated by the run manager.

## Source And Artifact Context

- Implementation source: [`standard.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/standard.rs)
- Consumed runtime artifact: `openframe_agent_lib`, supplied by the OpenFrame OSS Library
- OpenFrame OSS Library dependency line recorded for this tenant: `openframe_agent_lib` version `v0.0.5`
- Tenant-side client artifact: `com.openframe:openframe-client`, version `1.0.0-SNAPSHOT`

The source link points to the exact implementation revision supplied with the documented component and should be preferred when verifying behavior that is not represented by the public component signatures.
