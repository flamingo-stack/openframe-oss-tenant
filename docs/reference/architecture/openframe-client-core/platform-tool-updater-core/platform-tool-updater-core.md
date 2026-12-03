# Platform Tool Updater Core

The Platform Tool Updater Core module coordinates safe updates and installation-mode migrations for tools managed by the OpenFrame client. It defines the updater lifecycle, selects an implementation for the installed tool type, downloads artifacts before stopping the running process, applies the replacement, finalizes the change, and attempts rollback when application or migration fails.

The module is implemented in the OpenFrame OSS Library and consumed at runtime by this repository's OpenFrame client through the `openframe_agent_lib` artifact. The repository pins the library's Maven dependencies at version `7.0.11`; the Rust client artifact is published as `openframe_client` version `0.1.0`.

## Source And Ownership

- **Implementation:** `openframe-oss-lib/clients/openframe-client/src/platform/tool_updater/mod.rs`
- **Library source:** [Platform Tool Updater Core source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/mod.rs)
- **Runtime role:** OpenFrame client platform layer
- **Primary boundary:** asynchronous tool update and installation-mode migration

## Responsibilities

Platform Tool Updater Core has five central responsibilities:

1. Define the `ToolUpdater` asynchronous lifecycle contract.
2. Supply shared dependencies for downloading, process control, filesystem paths, and command-parameter resolution.
3. Select an updater implementation from the tool's `Installation` variant.
4. Execute updates in a download-first, rollback-aware sequence.
5. Execute installation-mode migrations through a separate migrator lifecycle.

The module does not decide which tools should be updated or originate update commands. Higher-level client services provide an `InstalledTool`, a `DownloadConfiguration`, and the dependency bundle. This module owns the mechanics and safety boundaries after an update has been requested.

## Architecture Overview

The core module is a coordinator around specialized implementations. Standard installations use `StandardToolUpdater`, service installations use `ServiceToolUpdater`, and GUI application installations use `GuiAppToolUpdater` on macOS. On non-macOS platforms, GUI application installations currently fall back to `StandardToolUpdater` as an interim implementation.

```mermaid
flowchart LR
    Requester["OpenFrame Client Service"] --> Core["Platform Tool Updater Core"]
    Core --> Selector["create_updater"]
    Selector --> Standard["Standard Tool Updater"]
    Selector --> Service["Service Tool Updater"]
    Selector --> Gui["GUI App Tool Updater"]
    Core --> Dependencies["Tool Updater Dependencies"]
    Dependencies --> Download["GitHub Download Service"]
    Dependencies --> Kill["Tool Kill Service"]
    Dependencies --> Directories["Directory Manager"]
    Dependencies --> Params["Tool Command Parameters Resolver"]
    Core --> Models["Installed Tool and Download Models"]
```

### Implementation Selection

`create_updater` matches the `Installation` value stored on the installed tool:

| Installation type | Selected implementation | Platform behavior |
| --- | --- | --- |
| `Standard` | `StandardToolUpdater` | Cross-platform standard binary update |
| `Service` | `ServiceToolUpdater` | Cross-platform service-aware update |
| `GuiApp` | `GuiAppToolUpdater` | macOS-specific GUI application update |
| `GuiApp` | `StandardToolUpdater` | Non-macOS fallback until a dedicated Windows GUI updater exists |

The selection returns `Arc<dyn ToolUpdater>`, allowing the orchestration code to remain independent of platform-specific replacement details.

## Core Types

### `ToolUpdater`

`ToolUpdater` is an asynchronous, thread-safe trait with five lifecycle operations:

- **`fetch`** downloads the new binary or archive without modifying the running tool.
- **`prepare`** makes the installation safe to change, commonly by stopping the tool and creating update context.
- **`apply`** writes or installs the fetched bytes and may return a new `Installation` descriptor.
- **`finalize`** completes post-update work such as cleanup, restart handling, or state reconciliation.
- **`rollback`** restores the prior state after an application failure.

The trait requires `Send + Sync`, which permits updater implementations to be shared across asynchronous client tasks.

### `ToolUpdaterDeps`

`ToolUpdaterDeps` is the dependency-injection boundary for updater implementations. It contains:

- `GithubDownloadService` for retrieving and extracting update artifacts.
- `ToolKillService` for stopping tools and checking whether a process survived a stop request.
- `DirectoryManager` for installation and staging paths.
- `ToolCommandParamsResolver` for resolving command parameters associated with tool operations.

Keeping these services in one dependency structure makes implementation selection inexpensive and keeps platform-specific updaters testable without constructing the complete client runtime.

### `UpdateContext`

`UpdateContext` carries state from preparation into finalization and rollback:

- `backup_path` optionally identifies a copied pre-update binary.
- `needs_restart` indicates whether the updated tool requires a restart, defaulting to `true`.

The context is created by `prepare` and is passed unchanged to `finalize` or `rollback`. Its optional backup path allows implementations to support installations for which a binary backup is unnecessary or unavailable.

## Update Lifecycle

`run_update` is the public orchestration entry point. It selects an implementation using the installed tool's current installation type and delegates to the common lifecycle runner.

```mermaid
sequenceDiagram
    participant Caller as Update Requester
    participant Core as Platform Tool Updater Core
    participant Impl as Selected Tool Updater
    participant Download as GitHub Download Service
    participant Process as Tool Kill Service
    participant Files as Installation Files

    Caller->>Core: run_update(tool, config, dependencies)
    Core->>Core: create_updater(tool.installation)
    Core->>Impl: fetch(tool, config)
    Impl->>Download: download artifact
    Download-->>Impl: fetched bytes
    Core->>Impl: prepare(tool)
    Impl->>Process: stop running tool
    Process-->>Impl: update context
    Core->>Impl: apply(tool, config, bytes)
    Impl->>Files: write or install new artifact
    alt apply succeeds
        Core->>Impl: finalize(updated tool, context)
        Impl-->>Core: success
        Core-->>Caller: optional new installation
    else apply fails
        Core->>Impl: rollback(tool, context)
        Impl->>Files: restore prior state
        Core-->>Caller: update error
    end
```

### Phase 1: Fetch

The updater downloads the artifact before touching the running installation. A download failure is wrapped with a message stating that the running tool was not touched. This ordering is the primary availability guarantee of the update pipeline.

The fetched artifact is represented as `bytes::Bytes`, allowing the selected implementation to decide how those bytes are written or extracted.

### Phase 2: Prepare

The selected updater prepares the installation for replacement. Implementations may stop the tool, create a backup, establish an installation context, or perform platform-specific locking work. Failures in this phase stop the lifecycle before application begins.

The returned `UpdateContext` is retained for finalization and rollback.

### Phase 3: Apply

The updater applies the fetched artifact. The result is `Option<Installation>`:

- `Some(installation)` means the update changed or clarified the installation descriptor.
- `None` means the existing descriptor remains authoritative.

If application fails, the coordinator logs the failure, invokes `rollback`, logs a second failure if rollback also fails, and returns the original update error with tool identification context.

### Phase 4: Finalize

When the application returns a new installation descriptor, the coordinator clones the `InstalledTool` and substitutes the descriptor before calling `finalize`. When no descriptor is returned, finalization receives the original tool.

Finalization is not treated as an application failure. A finalization error is returned to the caller with context, while the updater implementation remains responsible for making finalization idempotent and for leaving enough state for later recovery.

## Update Safety Guarantees

The lifecycle encodes several safety properties:

- **Download-first behavior:** a failed download does not stop or modify the running tool.
- **Explicit rollback:** application failures trigger a rollback attempt.
- **Rollback observability:** rollback failures are logged independently rather than replacing the original error.
- **Process-survivor detection:** implementations can check whether a process remains alive after a stop request.
- **Backup support:** binary backups can be created and restored through shared helper functions.
- **Stale aside handling:** leftover rename-aside binaries can be removed when no previous updater process still holds them.
- **Structured diagnostics:** each phase logs the tool agent identifier and phase name.

```mermaid
flowchart TD
    Start["Update requested"] --> Fetch["Fetch artifact"]
    Fetch --> FetchCheck{{"Fetch succeeded?"}}
    FetchCheck -->|"No"| SafeExit["Return error, running tool untouched"]
    FetchCheck -->|"Yes"| Prepare["Prepare installation"]
    Prepare --> Apply["Apply artifact"]
    Apply --> ApplyCheck{{"Apply succeeded?"}}
    ApplyCheck -->|"No"| Rollback["Attempt rollback"]
    Rollback --> RollbackResult["Return update error"]
    ApplyCheck -->|"Yes"| Finalize["Finalize installation"]
    Finalize --> FinalizeCheck{{"Finalize succeeded?"}}
    FinalizeCheck -->|"No"| FinalizeError["Return finalization error"]
    FinalizeCheck -->|"Yes"| Complete["Return optional installation"]
```

## Shared Binary Helpers

The module provides internal helpers used by updater implementations.

### Aside Cleanup

`clear_aside_binary` computes the rename-aside path through `binary_writer::aside_path`. If no aside exists, cleanup succeeds. If removal succeeds, the stale artifact is gone. A locked or otherwise unremovable file returns `false` and logs that a process from a previous update may still be executing it.

This protects subsequent updates from treating a previous update's temporary executable as disposable while it may still be in use.

### Post-Kill Visibility

`log_update_survivors` asks `ToolKillService` whether the installed tool is still running after a stop attempt. A surviving process does not automatically abort the update; instead, the module records that the old version may continue running until that process exits.

This behavior distinguishes filesystem replacement from process lifetime. A successful replacement does not necessarily mean every already-running process has loaded the new binary.

### Binary Backup

`backup_binary` copies an existing executable to the same path with a `.backup` extension. Missing source binaries are treated as a valid no-backup case and return `None`. Copy failures are returned with the source path in the error context.

### Backup Cleanup

`cleanup_backup` removes an existing backup when one is recorded. Missing files are ignored. Removal failures are logged as warnings instead of being promoted to an update failure, which allows a completed update to remain successful while preserving an actionable diagnostic.

### Backup Restoration

`restore_from_backup` restores a recorded backup to the target path and then removes the backup. Missing backup information or a missing backup file produces a warning and returns successfully because there is no source available to restore. Copy or cleanup failures are returned as rollback errors.

### Windows Binary Download And Write

On Windows, `download_and_write_binary` downloads and extracts the configured artifact through `GithubDownloadService`, then writes it as an executable using `binary_writer::write_executable`. Both download and write failures include the tool identifier in their context.

## Migration Lifecycle

Updates and installation-mode migrations are separate operations. `run_migration` receives a target `InstallationType`, asks `create_migrator` for a compatible migrator, and fails when no migration is required or supported.

The migration phases are:

1. **Prepare:** establish a `MigrationContext` and make the existing installation safe to migrate.
2. **Migrate:** transform the installation using the target configuration.
3. **Finalize:** persist or complete the new installation state.
4. **Rollback on failure:** attempt to restore the pre-migration state when migration fails.

```mermaid
flowchart LR
    Existing["Existing Installation"] --> Select["create_migrator"]
    Select --> Prepare["Prepare Migration Context"]
    Prepare --> Migrate["Migrate to Target Type"]
    Migrate --> Decision{{"Migration succeeded?"}}
    Decision -->|"Yes"| Finish["Finalize and return new installation"]
    Decision -->|"No"| Restore["Attempt migration rollback"]
    Restore --> Error["Return migration error"]
```

A request for which `create_migrator` returns no migrator is reported as “No migration needed” with the source and target installation types. This prevents a caller from mistaking an already-compatible installation for a successful migration operation.

## Platform And Implementation Boundaries

The module declares the standard and service implementations for all targets and conditionally exposes the GUI application implementation on macOS. The platform distinction is deliberately concentrated in implementation selection rather than in the common lifecycle.

- **Standard updater:** appropriate for ordinary executable replacement.
- **Service updater:** accounts for service lifecycle behavior around replacement.
- **GUI application updater:** supports macOS application-bundle behavior.
- **Migration implementations:** convert between supported installation representations, including standard-to-GUI-app migration where provided by the library.

The non-macOS GUI fallback is explicitly provisional. It uses standard binary replacement rather than a dedicated GUI application strategy.

## Error Handling And Observability

The coordinator uses `anyhow::Result` and adds phase-specific context to errors. Log messages include the tool agent identifier and distinguish download, preparation, application, rollback, finalization, and migration phases.

Operationally important events include:

- download failures that leave the running tool untouched,
- post-stop processes that continue running,
- stale aside binaries that cannot be removed,
- failed rollback attempts,
- missing backups during rollback,
- backup cleanup warnings, and
- migration requests for which no migrator exists.

These diagnostics help operators distinguish network failures, process-control failures, filesystem failures, and incomplete recovery.

## Integration Contract

Callers should provide:

1. A complete `InstalledTool`, including its current `Installation` variant and tool agent identifier.
2. A `DownloadConfiguration` matching the target operating system and artifact format.
3. A `ToolUpdaterDeps` bundle whose services are configured for the client installation.
4. A target `InstallationType` only when performing a migration.

Callers should treat an update as asynchronous and should persist any returned installation descriptor through the client service that owns installed-tool state. They should also surface errors because the coordinator reports rollback attempts but cannot guarantee rollback success.

## Relationship To The OpenFrame Client

Platform Tool Updater Core is a library-backed platform component rather than an independently deployed service. In this repository it is part of the OpenFrame client runtime assembled from the OpenFrame OSS Library. Its immediate collaborators are the client models and services that represent installed tools, download configuration, process control, filesystem directories, and command parameters.

The component does not publish an HTTP endpoint or a message subject. It is invoked by client-side update and tool-management workflows, performs local filesystem and process operations, and returns typed results or contextual errors to those workflows.

## Maintenance Considerations

When changing this module:

- Preserve the fetch-before-prepare ordering unless the availability contract is intentionally revised.
- Keep rollback best-effort but observable, and do not discard the original application error.
- Update every `Installation` match when adding a new installation type.
- Keep platform-specific behavior inside specialized implementations where possible.
- Ensure backup, aside, and process-survivor paths remain safe under repeated or interrupted updates.
- Maintain phase-specific logs because they are the primary way to diagnose failures in remote client installations.
- Add tests for both successful lifecycle transitions and partial failures, especially apply-plus-rollback and finalization failures.

## Summary

Platform Tool Updater Core provides the update transaction boundary for managed tools. It selects the correct platform-aware implementation, downloads artifacts without disrupting the current process, prepares and applies changes, finalizes successful updates, and attempts recovery when application or migration fails. Its trait-based design keeps the lifecycle stable while allowing standard, service, GUI application, and migration implementations to evolve independently.
