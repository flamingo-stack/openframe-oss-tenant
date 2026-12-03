# Platform Tool Updater Standard

The Platform Tool Updater Standard module implements the standard binary replacement strategy for OpenFrame client tools. It is part of the `openframe_agent_lib` client runtime supplied by OpenFrame OSS Library and is executed by this repository's OpenFrame client service.

The updater follows a staged lifecycle: download the replacement artifact, stop the installed tool, preserve the current executable, write the new executable, clean up the backup, and restore the previous executable if a later stage fails. It is selected for tools whose installation type is `Standard`.

Source implementation: [OpenFrame OSS Library `standard.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/standard.rs).

## Scope And Responsibilities

`StandardToolUpdater` owns the standard installation-specific behavior behind the shared `ToolUpdater` contract. Its responsibilities are deliberately narrow:

- Download the configured tool artifact without changing the running installation.
- Stop the existing tool before replacing its executable.
- Resolve the installed executable path.
- Preserve the current executable before mutation.
- Write the fetched bytes and restore executable permissions.
- Remove the backup after a successful update.
- Restore the backup when rollback is requested.
- Signal through `UpdateContext` that the tool should be restarted.

The module does not select the updater implementation, persist tool records, manage the update command, or own the restart loop. Those concerns belong to the shared updater orchestration and client services that provide `ToolUpdaterDeps` and invoke the lifecycle.

## Position In The Client Runtime

The module is one implementation of the updater abstraction in the OpenFrame client. The shared factory chooses it when an installed tool uses the `Standard` installation variant. The same factory can select service-specific or GUI-application-specific strategies for other installation variants.

```mermaid
flowchart LR
    UpdateService["Client Update Service"] --> UpdaterCore["Tool Updater Core"]
    UpdaterCore --> Factory["Updater Factory"]
    Factory --> Standard["Platform Tool Updater Standard"]
    Factory --> Service["Service Tool Updater"]
    Factory --> Gui["GUI App Tool Updater"]
    Standard --> Download["GitHub Download Service"]
    Standard --> Kill["Tool Kill Service"]
    Standard --> Directories["Directory Manager"]
    Standard --> Writer["Binary Writer"]
```

The implementation is defined in the external OpenFrame OSS Library artifact, pinned by this repository's ecosystem metadata as the `openframe_agent_lib` Cargo dependency at version `v0.0.5`. The module therefore runs as library code inside the client rather than as a separately deployed service.

## Core Types And API

### `StandardToolUpdater`

`StandardToolUpdater` stores a `ToolUpdaterDeps` value. Its constructor is:

```rust
pub fn new(deps: ToolUpdaterDeps) -> Self
```

The constructor performs no I/O and retains the supplied dependencies for the asynchronous lifecycle methods.

### `ToolUpdater`

The shared trait defines five stages:

| Stage | Purpose | Standard implementation |
| --- | --- | --- |
| `fetch` | Obtain replacement bytes without touching the active installation | Calls `GithubDownloadService::download_and_extract` |
| `prepare` | Stop the tool and establish rollback state | Stops the process, handles an aside binary, logs survivors, and creates a backup |
| `apply` | Install fetched content | Writes bytes to the resolved executable path |
| `finalize` | Complete a successful update | Removes the backup and records restart intent in logs |
| `rollback` | Recover from an unsuccessful update | Restores the backup to the executable path |

The trait returns `Option<Installation>` from `apply`. Standard updates return `None` because they replace an existing standard executable and do not change the installation representation.

### `ToolUpdaterDeps`

The standard updater consumes these shared dependencies:

- `github_download_service`: retrieves and extracts the configured artifact.
- `tool_kill_service`: stops the installed tool before replacement.
- `directory_manager`: resolves the executable location for the tool.
- `command_params_resolver`: is carried by the common dependency bundle for updater implementations, although the standard implementation does not access it directly in the shown lifecycle.

### `UpdateContext`

`prepare` returns an `UpdateContext` containing:

- `backup_path`: the optional path of the preserved executable.
- `needs_restart`: set to `true` by the standard implementation because the tool process is stopped during preparation.

The same context is passed to `finalize` and `rollback`, allowing both paths to operate on the exact rollback state established before mutation.

## Update Lifecycle

The lifecycle is ordered to ensure that downloading does not interfere with a running tool and that the original executable remains available until the replacement has been written successfully.

```mermaid
sequenceDiagram
    participant Runner as Update Runner
    participant Updater as Standard Updater
    participant Download as Download Service
    participant Process as Tool Kill Service
    participant Dirs as Directory Manager
    participant Writer as Binary Writer
    Runner->>Updater: fetch(tool, config)
    Updater->>Download: download_and_extract(config)
    Download-->>Updater: replacement bytes
    Runner->>Updater: prepare(tool)
    Updater->>Process: stop_tool(tool agent id)
    Process-->>Updater: stopped
    Updater->>Dirs: get_tool_executable_path(...)
    Dirs-->>Updater: executable path
    Updater->>Updater: clear aside binary
    Updater->>Updater: log update survivors
    Updater->>Updater: backup binary
    Updater-->>Runner: UpdateContext
    Runner->>Updater: apply(tool, config, bytes)
    Updater->>Dirs: get_tool_executable_path(...)
    Dirs-->>Updater: executable path
    Updater->>Writer: write_executable(bytes, path)
    Writer-->>Updater: written and executable
    Updater-->>Runner: no installation change
    Runner->>Updater: finalize(tool, context)
    Updater->>Updater: cleanup backup
    Updater-->>Runner: restart delegated to run manager
```

### Fetch

`fetch` ignores the installed tool value and forwards the `DownloadConfiguration` to `GithubDownloadService::download_and_extract`. The service returns the extracted artifact as `Bytes`. This separation means the network and extraction work completes before the updater stops the installed process.

The download configuration supplies the artifact metadata, including the operating-system selector, source link, source filename, target filename, installation type, and optional minimum operating-system version. Artifact selection and extraction remain the responsibility of the download service.

### Prepare

`prepare` performs the pre-write safety work:

1. Reads the tool agent identifier for structured log messages and error context.
2. Stops the tool through `ToolKillService::stop_tool`.
3. Resolves the executable path using the tool's agent identifier and installation-specific executable path.
4. Clears any aside binary associated with a previous replacement attempt.
5. Logs processes that survived the stop operation.
6. Backs up the current executable.
7. Returns an `UpdateContext` with the backup path and `needs_restart: true`.

Failure to stop the tool is enriched with the tool identifier, producing an error such as `Failed to stop tool: <tool id>`. Backup failure prevents the lifecycle from reaching `apply`.

### Apply

`apply` resolves the executable path again and calls `binary_writer::write_executable` with the fetched bytes. It enriches write failures with the tool identifier.

The binary writer creates missing parent directories, attempts writable-file recovery when creation initially fails, handles a locked Windows file by moving it aside where applicable, writes and flushes the bytes, attempts to synchronize them to disk, closes the file handle, and applies executable permissions. The standard updater therefore delegates filesystem durability and permission handling instead of duplicating it.

A successful standard apply returns `Ok(None)`. No new `Installation` value is produced because the installation remains standard.

### Finalize

`finalize` removes the backup using the shared cleanup helper. If the context indicates that a restart is needed, it logs that the tool will be restarted by the run manager. The method does not itself spawn or perform the restart.

This division keeps process supervision in the client run manager and makes the updater responsible only for replacement state.

### Rollback

`rollback` resolves the same executable path used by `prepare` and calls the shared restore helper with the backup path. If the backup is absent, the helper receives `None` and owns the resulting behavior. The standard updater returns that helper's result without masking the error.

```mermaid
flowchart TD
    Start["Update requested"] --> Fetch["Fetch replacement bytes"]
    Fetch --> Prepare["Stop tool and create backup"]
    Prepare --> Apply["Write replacement executable"]
    Apply --> Applied{{"Apply succeeded?"}}
    Applied -->|"yes"| Finalize["Remove backup"]
    Applied -->|"no"| Rollback["Restore executable from backup"]
    Prepare --> Prepared{{"Preparation succeeded?"}}
    Prepared -->|"no"| Abort["Abort without replacement"]
    Finalize --> Restart["Run manager restarts tool"]
    Rollback --> Recovery["Report update failure"]
```

## File And Process Safety

The update sequence protects against common replacement hazards:

- **Running process:** the tool is stopped before the executable is changed.
- **Previous replacement residue:** an aside binary is cleared before the new backup is created.
- **Unexpected surviving processes:** survivors are logged after the stop request.
- **Failed write:** the original executable remains available through the backup context.
- **Locked or non-writable file:** the binary writer performs platform-specific writable and locked-file recovery.
- **Executable mode:** the binary writer reapplies executable permissions after writing.
- **Restart coordination:** the updater records restart intent, while the run manager owns the restart operation.

The implementation does not itself verify the replacement binary's version or content. Those decisions are made by the download configuration, update orchestration, and surrounding tool-management services.

## Dependency Collaboration

```mermaid
flowchart TD
    Config["Download Configuration"] --> Fetch["Standard Fetch"]
    Fetch --> Github["GitHub Download Service"]
    Tool["Installed Tool"] --> Prepare["Standard Prepare"]
    Prepare --> Kill["Tool Kill Service"]
    Prepare --> Paths["Directory Manager"]
    Paths --> Backup["Backup And Restore Helpers"]
    Apply["Standard Apply"] --> Paths
    Apply --> Writer["Binary Writer"]
    Writer --> Permissions["File ACL And Executable Permissions"]
    Context["Update Context"] --> Finalize["Finalize"]
    Context --> Rollback["Rollback"]
    Finalize --> Cleanup["Backup Cleanup"]
    Rollback --> Restore["Backup Restore"]
```

The important boundary is that the standard updater coordinates these collaborators but does not own their implementations. This allows the same updater contract to support service installations and GUI application bundles with different lifecycle behavior.

## Error And Recovery Semantics

Errors are propagated as `anyhow::Result` values. The implementation adds context at the two operations most likely to be diagnosed by operators:

- stopping the tool includes the tool agent identifier;
- writing the replacement binary includes the tool agent identifier.

The helper operations used for aside cleanup, survivor logging, backup creation, backup cleanup, and restoration are awaited as part of the lifecycle. Their outcomes determine whether the update proceeds or recovery is attempted.

A normal successful path is:

1. Artifact fetch succeeds.
2. Tool stop succeeds.
3. Backup succeeds.
4. Binary write succeeds.
5. Backup cleanup completes.
6. The run manager restarts the tool.

If preparation fails, the replacement is not applied. If application fails after a backup exists, the shared updater runner can invoke `rollback` with the returned context. Finalization is only appropriate after a successful apply.

## Platform Behavior

The standard strategy is intentionally cross-platform at the updater level. Platform-specific behavior is delegated to lower layers:

- executable path selection is handled by `DirectoryManager` and the installation model;
- locked-file recovery includes a Windows-specific path in `write_executable`;
- permission restoration is handled by the binary writer and file ACL helpers;
- process stopping is handled by the tool-kill service;
- restart behavior is handled by the client run manager.

The updater should therefore be treated as a coordination layer rather than a platform abstraction for every filesystem and process operation.

## Operational Observability

The implementation emits structured informational messages keyed by `tool_id` for preparation, process stopping, application, finalization, rollback, and restart intent. These messages allow an operator to distinguish:

- whether the update reached preparation;
- whether the old process was stopped;
- whether the binary replacement was attempted;
- whether cleanup completed;
- whether the run manager is expected to restart the tool;
- whether rollback was requested.

The module does not publish a separate status message. Update status persistence and remote reporting are owned by the surrounding client update and result-processing services.

## Maintenance Guidance

When changing this module, preserve these invariants:

1. Do not replace the active executable before `prepare` has stopped the tool and established rollback state.
2. Keep `fetch` side-effect free with respect to the installed tool.
3. Resolve the executable path from the current installation model rather than reconstructing paths locally.
4. Preserve the `UpdateContext` contract so rollback can find the backup created during preparation.
5. Keep restart execution outside this module unless the shared updater contract changes.
6. Delegate permission, locking, and durability behavior to `binary_writer`.
7. Return `None` from `apply` unless a standard update actually changes the installation representation.

## Related Runtime Components

The module operates within the following verified component set from OpenFrame OSS Library:

- `platform-tool-updater-core`: defines `ToolUpdater`, `ToolUpdaterDeps`, `UpdateContext`, updater selection, and lifecycle orchestration.
- `services-github-download`: retrieves and extracts configured artifacts.
- `platform-directories`: resolves tool executable paths.
- `platform-binary-writer`: writes executable bytes and restores permissions.
- `platform-tool-updater-service`: provides the service-installation strategy selected for service tools.
- `platform-tool-updater-gui-app`: provides the GUI-application strategy where supported.
- `platform-tool-updater-migration`: handles installation-type migrations separately from ordinary updates.

These are component references rather than links because their documentation files were not generated or verified in this run.
