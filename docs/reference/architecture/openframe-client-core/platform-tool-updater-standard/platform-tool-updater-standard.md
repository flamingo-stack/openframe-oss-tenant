# Platform Tool Updater Standard

The Platform Tool Updater Standard module implements the binary replacement strategy for a conventional, executable-based tool. It is part of the OpenFrame client tool-update subsystem supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library.

The updater coordinates the update lifecycle through the shared tool-updater contract: fetch the replacement artifact, stop the installed tool, protect the current executable with a backup, write the new executable, remove temporary state, and restore the backup if a later stage fails. It deliberately leaves process restart to the client run manager.

## Source And Ownership

- **Implementation:** `clients/openframe-client/src/platform/tool_updater/standard.rs`
- **Upstream artifact:** `openframe_agent_lib`
- **Upstream source:** [Standard tool updater implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/standard.rs)
- **Primary type:** `StandardToolUpdater`
- **Constructor:** `StandardToolUpdater::new`
- **Repository role:** OpenFrame OSS Tenant runs this client functionality through its client application and consumes the upstream library at the pinned `openframe_agent_lib` version recorded for the tenant deployment.

## Responsibilities

The Platform Tool Updater Standard module has five lifecycle responsibilities:

1. **Fetch** a tool artifact using the configured download service.
2. **Prepare** the host by stopping the tool, handling any executable left from an earlier update attempt, and creating a rollback backup.
3. **Apply** the downloaded bytes to the tool's resolved executable path.
4. **Finalize** the successful update by deleting the backup and recording that the tool should be restarted by the run manager.
5. **Rollback** a failed update by restoring the saved executable to its original path.

The module does not determine whether an update is available, select the update version, install a service, or directly restart the process. Those concerns belong to the surrounding tool-updater and tool-management components.

## Position In The Update Architecture

`StandardToolUpdater` is a strategy implementation behind the shared `ToolUpdater` contract. The shared tool-updater core supplies the lifecycle context and common backup helpers, while injected dependencies provide downloading, process control, directory resolution, and executable writing.

```mermaid
flowchart LR
    Coordinator["Tool updater coordinator"] --> Strategy["StandardToolUpdater"]
    Strategy --> Contract["ToolUpdater contract"]
    Strategy --> Download["GitHub download service"]
    Strategy --> Kill["Tool kill service"]
    Strategy --> Directories["Directory manager"]
    Strategy --> Writer["Binary writer"]
    Strategy --> Helpers["Backup and recovery helpers"]
    Coordinator --> RunManager["Tool run manager"]
    RunManager --> Restart["Tool restart"]
```

### Collaborating Components

| Collaborator | Use in the standard update strategy |
| --- | --- |
| `ToolUpdater` | Defines the asynchronous `fetch`, `prepare`, `apply`, `finalize`, and `rollback` lifecycle. |
| `ToolUpdaterDeps` | Carries the services required by the strategy. |
| GitHub download service | Downloads and extracts the artifact described by `DownloadConfiguration`. |
| Tool kill service | Stops the installed tool before its executable is replaced. |
| Directory manager | Resolves the executable path from the tool identity and installation metadata. |
| Binary writer | Writes replacement bytes and handles executable replacement details. |
| Backup helpers | Clear stale aside files, create a backup, clean it up, and restore it during rollback. |
| Tool run manager | Restarts the tool after finalization when the update context indicates that a restart is needed. |

The collaborator names above describe the interfaces used by this module. Their complete behavior is owned by their respective platform, service, and updater-core components.

## Type And Construction

`StandardToolUpdater` is a small dependency-injection wrapper:

```rust
pub struct StandardToolUpdater {
    deps: ToolUpdaterDeps,
}
```

Its constructor stores the supplied dependency bundle without adding configuration or performing I/O:

```rust
pub fn new(deps: ToolUpdaterDeps) -> Self {
    Self { deps }
}
```

This design keeps platform-specific update behavior testable and allows the coordinator to construct the strategy with the same service instances used by the rest of the client.

## Lifecycle

The update lifecycle is ordered. The returned `UpdateContext` from `prepare` carries the backup path and the restart requirement into `finalize` and `rollback`.

```mermaid
flowchart TD
    Start["Update requested"] --> Fetch["Fetch replacement bytes"]
    Fetch --> Prepare["Stop tool and create backup"]
    Prepare --> Apply["Write replacement executable"]
    Apply --> Finalize["Remove backup and finish"]
    Apply -.-> Rollback["Restore backup on failure"]
    Prepare -.-> Rollback
    Rollback --> Recovery["Leave original executable restored"]
    Finalize --> Restart["Run manager restarts tool"]
```

### Fetch

The `fetch` method accepts an `InstalledTool` and a `DownloadConfiguration`. The installed-tool argument is intentionally unused in this strategy because artifact selection is already represented by the download configuration. The method delegates to:

```text
GitHubDownloadService::download_and_extract(config)
```

The result is the extracted executable as `Bytes`. Download and extraction errors are returned unchanged through the `Result` boundary, so the coordinator can classify the update as failed.

### Prepare

The `prepare` method establishes a safe replacement point:

1. It reads the tool agent identifier from `InstalledTool::tool_agent_id`.
2. It logs that preparation has started.
3. It stops the tool through `tool_kill_service.stop_tool`.
4. It adds context to a stop failure, including the tool identifier.
5. It resolves the executable path through `directory_manager.get_tool_executable_path`.
6. It clears an aside executable left by an earlier interrupted replacement.
7. It logs surviving update-related processes through the shared updater helper.
8. It creates a backup of the current executable.
9. It returns an `UpdateContext` containing the backup path and `needs_restart: true`.

The stop operation is a hard prerequisite. If it fails, the method returns an error before a new binary is written. Backup creation is also required; its error is propagated rather than allowing an update without rollback protection.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant U as StandardToolUpdater
    participant K as Tool kill service
    participant D as Directory manager
    participant H as Backup helpers

    C->>U: prepare(installed tool)
    U->>K: stop_tool(tool agent id)
    K-->>U: stopped or error
    U->>D: get_tool_executable_path(tool, installation)
    D-->>U: executable path
    U->>H: clear aside binary
    U->>H: log update survivors
    U->>H: backup binary
    H-->>U: backup path
    U-->>C: UpdateContext(backup path, restart required)
```

### Apply

The `apply` method resolves the same executable path used during preparation and passes the fetched bytes to `binary_writer::write_executable`.

Important behavior:

- The download configuration is not consulted during the write because the fetched bytes already represent the selected artifact.
- The installed tool's installation metadata supplies the executable-name portion of the target path.
- A write failure is wrapped with context identifying the affected tool.
- A successful standard update returns `Ok(None)` because this strategy replaces the existing installation in place and does not produce a new `Installation` record.

The binary writer is responsible for the low-level replacement operation, including platform-specific executable handling. The standard strategy only selects the target path and supplies the bytes.

### Finalize

The `finalize` method removes the backup through `cleanup_backup`. This is the commit point for the replacement: once the new executable has been written successfully, the old copy is no longer retained by this strategy.

If `needs_restart` is true, the method logs that the tool will auto-restart via the run manager. It does not call the restart service directly. The current implementation always sets this flag to `true` in `prepare`, so every successful standard update requests the normal restart path.

Cleanup does not change the returned result and the method completes successfully after the cleanup helper returns.

### Rollback

The `rollback` method resolves the executable path again and delegates restoration to `restore_from_backup` with:

- the optional backup path from `UpdateContext`;
- the resolved executable path; and
- the tool agent identifier for diagnostics.

Rollback is therefore path-consistent with preparation and apply. The strategy does not attempt to download a second artifact or reconstruct the prior binary from metadata. Recovery depends on the backup created before replacement.

## Data And State Flow

```mermaid
flowchart LR
    Config["DownloadConfiguration"] --> Fetch["download_and_extract"]
    Fetch --> Bytes["Fetched executable bytes"]
    Tool["InstalledTool"] --> Id["Tool agent identifier"]
    Tool --> Install["Installation metadata"]
    Id --> Stop["Stop tool"]
    Id --> Path["Resolve executable path"]
    Install --> Path
    Path --> Backup["Backup current executable"]
    Backup --> Context["UpdateContext"]
    Bytes --> Write["write_executable"]
    Path --> Write
    Context --> Finalize["Finalize or rollback"]
    Write --> Finalize
    Finalize --> Result["Restart normally or restore on failure"]
```

The principal state transition is external to the updater object. `StandardToolUpdater` itself is stateless between calls apart from its injected dependencies. The update context carries per-operation state, especially the backup path, across lifecycle stages.

## Error Handling And Recovery

The module uses `anyhow::Result` for all lifecycle operations and adds operation-specific context where a failure needs to be actionable:

- stopping a tool reports the tool identifier;
- writing a replacement reports the tool identifier;
- backup and restore errors remain failures from the shared helper boundary.

The recovery model is conservative:

- no replacement is attempted while the tool is still running;
- no successful preparation is returned without a backup path or a completed backup operation;
- a failed write can be followed by restoration of the original executable;
- successful finalization deletes the rollback copy;
- restart is delegated to the run manager rather than performed while the updater is still finalizing.

A stale aside binary is cleared before the new backup is created. This prevents a prior interrupted replacement from being mistaken for the current operation's rollback artifact.

## Filesystem And Process Semantics

The standard strategy operates on two categories of host state:

1. **Process state:** the installed tool must be stopped before replacement, and the run manager later starts it again.
2. **Executable state:** the current executable is backed up, replaced with fetched bytes, and either committed by backup cleanup or restored by rollback.

The exact directory locations, permissions, file locking behavior, and operating-system-specific executable replacement rules are delegated to the directory manager, binary writer, and shared platform helpers. This module should not duplicate those rules.

## Observability

The implementation emits informational tracing events using the tool agent identifier as `tool_id`. The lifecycle messages identify:

- preparation of a standard tool update;
- stopping the tool;
- applying the replacement;
- finalizing the update;
- automatic restart through the run manager; and
- rolling back the update.

These messages are intended to correlate an update operation across the client logs. Failures additionally carry contextual error messages from `anyhow`.

## Operational Sequence

```mermaid
stateDiagram-v2
    [*] --> Downloading
    Downloading --> Preparing: bytes fetched
    Downloading --> Failed: fetch error
    Preparing --> Applying: stopped and backed up
    Preparing --> Failed: stop or backup error
    Applying --> Finalizing: executable written
    Applying --> RollingBack: write error
    RollingBack --> Failed: restoration attempted
    Finalizing --> RestartPending: backup cleaned
    RestartPending --> [*]: run manager restarts tool
    Failed --> [*]
```

The diagram represents the strategy's responsibilities, not a standalone state machine stored by this type. Persistent update state and retry policy are managed by the surrounding client services.

## Extension And Maintenance Guidance

Changes to this module should preserve the following invariants:

- Resolve the executable path from the same `InstalledTool` metadata during preparation, application, and rollback.
- Stop the tool before changing its executable.
- Create rollback material before writing replacement bytes.
- Keep backup ownership explicit through `UpdateContext`.
- Return `None` from `apply` unless the standard installation model changes to create a new installation record.
- Leave restart orchestration to the run manager.
- Preserve tool identifiers in tracing and error context.
- Use the shared binary writer and backup helpers instead of implementing platform-specific file replacement locally.

A new update strategy should generally be introduced as a separate `ToolUpdater` implementation when its lifecycle differs materially, for example when it requires service-specific replacement, GUI-app bundle handling, or a migration step. The standard strategy is appropriate for an in-place executable replacement with a conventional stop, backup, write, cleanup, and restart flow.

## Limitations And Non-Responsibilities

The Platform Tool Updater Standard module does not itself:

- decide whether a remote version is newer;
- resolve version overrides;
- select an operating-system asset;
- register or deregister a tool;
- install a service wrapper;
- update installed-tool metadata;
- publish update status messages; or
- launch the restarted process directly.

Those behaviors are supplied by the broader OpenFrame client update, installation, service, and run-management layers. Keeping these boundaries narrow allows the standard strategy to focus on safe executable replacement.
