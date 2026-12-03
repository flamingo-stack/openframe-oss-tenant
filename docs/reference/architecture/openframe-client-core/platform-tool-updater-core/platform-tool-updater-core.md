# Platform Tool Updater Core

The Platform Tool Updater Core module coordinates safe updates and installation-mode migrations for tools managed by the OpenFrame client. It is implemented in the OpenFrame OSS Library and consumed at runtime by this repository's `openframe-client` application through the `openframe_agent_lib` artifact.

The module provides a platform-neutral update lifecycle, selects an updater implementation for the installed tool's current installation mode, and supplies rollback and cleanup behavior around the platform-specific update operations. The implementation source is [Platform Tool Updater Core](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/mod.rs) in OpenFrame OSS Library.

## Purpose and Scope

Platform Tool Updater Core is the orchestration boundary for updating an `InstalledTool`. It does not itself define every platform-specific file replacement or service operation. Instead, it coordinates implementations for standard binaries, service-managed tools, and GUI application bundles through the `ToolUpdater` trait.

Its responsibilities are to:

- Select an updater implementation from the tool's `Installation` variant.
- Download an update before stopping or modifying the running tool.
- Prepare the host for replacement, including stopping the tool and creating update context.
- Apply the fetched update and optionally return a new installation description.
- Roll back a failed application when the selected updater supports recovery.
- Finalize a successful update and remove temporary backup artifacts.
- Coordinate installation-mode migrations through the migration subsystem.
- Preserve diagnostic context by logging the tool identifier and lifecycle phase.

The module is not the download source of record, the process supervisor, or the persistent installed-tool registry. Those concerns are provided through injected dependencies and adjacent client services.

## Position in the Client

OpenFrame OSS Tenant publishes and deploys client images, while the update implementation is supplied by the pinned OpenFrame OSS Library dependency. The tenant runtime therefore assembles the following relationship:

```mermaid
flowchart LR
    TenantClient["OpenFrame Client Runtime"] -->|"uses openframe_agent_lib"| UpdaterCore["Platform Tool Updater Core"]
    UpdaterCore -->|"selects implementation"| Standard["Standard Tool Updater"]
    UpdaterCore -->|"selects implementation"| Service["Service Tool Updater"]
    UpdaterCore -->|"selects on macOS"| GuiApp["GUI App Tool Updater"]
    UpdaterCore -->|"coordinates"| Migration["Tool Updater Migration"]
    UpdaterCore -->|"uses"| Download["GitHub Download Service"]
    UpdaterCore -->|"uses"| Kill["Tool Kill Service"]
    UpdaterCore -->|"uses"| Directories["Directory Manager"]
    UpdaterCore -->|"uses"| Params["Tool Command Parameters Resolver"]
```

The implementation is part of the `openframe-client-core` area of the module tree. Its nearest related components are the standard, service, GUI-app, and migration updater implementations, plus platform binary-writing, directory, process, service, and tool-operation services.

## Core Abstractions

### `ToolUpdater`

`ToolUpdater` is an asynchronous, thread-safe trait. Each implementation supplies five lifecycle operations:

| Operation | Role | Update safety boundary |
| --- | --- | --- |
| `fetch` | Downloads the new binary or bundle archive into memory. | Does not touch the running tool. |
| `prepare` | Stops or otherwise prepares the existing installation. | Creates an `UpdateContext` for later cleanup or rollback. |
| `apply` | Installs the fetched bytes. | May return a replacement `Installation` value. |
| `finalize` | Completes post-install work. | Runs only after a successful application. |
| `rollback` | Restores the prior state after an application failure. | Receives the context created by `prepare`. |

The trait is bounded by `Send + Sync`, allowing the selected updater to be stored behind `Arc<dyn ToolUpdater>` and used from asynchronous client services.

### `ToolUpdaterDeps`

`ToolUpdaterDeps` is the dependency bundle passed to each concrete updater. It contains:

- `GithubDownloadService`, which retrieves and extracts update assets.
- `ToolKillService`, which detects and stops running tool processes.
- `DirectoryManager`, which resolves installation, staging, and tool paths.
- `ToolCommandParamsResolver`, which supplies command parameters associated with tool operations.

The dependency bundle keeps the orchestration code independent from concrete service construction and makes updater implementations replaceable and testable.

### `UpdateContext`

`UpdateContext` records state shared by `prepare`, `finalize`, and `rollback`:

- `backup_path` optionally identifies a backup binary.
- `needs_restart` indicates whether the updated tool must be restarted.

The default context has no backup path and assumes a restart is required. Concrete updaters can return a context that reflects their platform and installation behavior.

## Updater Selection

`create_updater` maps the installed tool's `Installation` variant to an updater implementation:

| Installation variant | Selected implementation | Platform behavior |
| --- | --- | --- |
| `Standard` | `StandardToolUpdater` | Cross-platform standard binary update path. |
| `Service` | `ServiceToolUpdater` | Update path that accounts for a service-managed process. |
| `GuiApp` | `GuiAppToolUpdater` on macOS | Bundle-aware GUI application update path. |
| `GuiApp` | `StandardToolUpdater` on non-macOS platforms | Current fallback while a dedicated Windows GUI-app updater is not implemented. |

This decision is compile-time aware for macOS GUI application support. The non-macOS GUI-app branch is explicitly a fallback rather than a claim that all GUI application layouts are equivalent to standard binaries.

```mermaid
flowchart TD
    Installation["Installed Tool Installation"] --> Decision{"Installation Variant?"}
    Decision -->|"Standard"| Standard["Create Standard Tool Updater"]
    Decision -->|"Service"| Service["Create Service Tool Updater"]
    Decision -->|"GUI App on macOS"| GuiApp["Create GUI App Tool Updater"]
    Decision -->|"GUI App elsewhere"| Fallback["Use Standard Tool Updater Fallback"]
    Standard --> Updater["Arc of ToolUpdater"]
    Service --> Updater
    GuiApp --> Updater
    Fallback --> Updater
```

## Update Lifecycle

`run_update` is the public orchestration entry point. It selects an updater from the installed tool, then executes the common lifecycle through `run_updater`.

The lifecycle intentionally downloads first. A failed download returns an error while the running tool remains untouched. Only after a successful fetch does the module prepare the host and proceed to replacement.

```mermaid
sequenceDiagram
    participant Caller as Update Caller
    participant Core as Platform Tool Updater Core
    participant Updater as Selected Tool Updater
    participant Download as GitHub Download Service
    participant Tool as Installed Tool

    Caller->>Core: run_update(tool, config, deps)
    Core->>Core: create_updater(installation, deps)
    Core->>Updater: fetch(tool, config)
    Updater->>Download: Download update asset
    Download-->>Updater: Fetched bytes
    Updater-->>Core: Bytes
    Core->>Updater: prepare(tool)
    Updater->>Tool: Stop or prepare installation
    Updater-->>Core: UpdateContext
    Core->>Updater: apply(tool, config, bytes)
    Updater-->>Core: Optional new Installation
    Core->>Updater: finalize(tool, context)
    Updater-->>Core: Success
    Core-->>Caller: Optional new Installation
```

### Phase 1: Fetch

The selected updater retrieves the update using the supplied `DownloadConfiguration`. The bytes are held as `bytes::Bytes` and passed to the application phase. Errors are enriched with the tool identifier and explicitly state that the running tool was not touched.

### Phase 2: Prepare

The updater prepares the installation for replacement and returns an `UpdateContext`. Preparation may include stopping the tool, recording a backup path, or determining whether a restart is needed. Preparation failures stop the lifecycle before application begins.

### Phase 3: Apply

The updater writes or installs the fetched artifact. An updater may return `Some(Installation)` when the update changes the installation description, such as a transition to a different path or bundle representation. It may return `None` when the existing installation metadata remains valid.

If application fails, the core logs the failure and calls `rollback`. A rollback failure is logged separately, but the original application error remains the returned failure and is enriched with the tool identifier.

### Phase 4: Finalize

The core constructs the tool value passed to `finalize`. When `apply` returns a new installation, it clones the original tool and replaces its installation field before finalization. Otherwise, it finalizes the original tool description.

Finalization failures are returned as errors. The core does not automatically invoke rollback after a finalization failure because application has already completed and finalization may include implementation-specific cleanup or restart coordination.

## Rollback and Backup Behavior

The module contains shared helpers for binary replacement safety:

- `backup_binary` copies an existing executable to a sibling path with a `.backup` extension. Missing source files are treated as an absent backup rather than an error.
- `restore_from_backup` restores the backup to the target and removes the backup after a successful copy. Missing backup state is reported through warnings and treated as a no-op.
- `cleanup_backup` removes a backup when it exists and logs cleanup failures without changing the completed update result.
- `clear_aside_binary` removes a stale rename-aside binary. Failure to remove it is interpreted as evidence that a process from a previous update may still be executing it.
- `log_update_survivors` checks whether a tool process remains after the stop operation. The update can continue, but the surviving process may keep running the old version until it exits.

The distinction between errors and warnings is deliberate: inability to restore a real backup is an operational error, while absence of a backup or failure to remove optional cleanup artifacts is reported without fabricating a successful restoration.

```mermaid
flowchart TD
    Apply["Apply Update"] --> Applied{"Application Succeeded?"}
    Applied -->|"Yes"| Finalize["Finalize Update"]
    Applied -->|"No"| Rollback["Restore Backup or Platform State"]
    Rollback --> RollbackResult{"Rollback Succeeded?"}
    RollbackResult -->|"Yes"| ReturnError["Return Application Error"]
    RollbackResult -->|"No"| LogBoth["Log Application and Rollback Errors"]
    LogBoth --> ReturnError
    Finalize --> Cleanup["Cleanup Optional Backup"]
```

## Installation-Mode Migration

`run_migration` handles a change from one installation type to another. It calls `create_migrator` with the current installation, target `InstallationType`, and shared dependencies.

If no migration is needed, the function returns an error describing the current and target installation types. When a migrator exists, the phases are:

1. Prepare the existing installation.
2. Migrate using the download configuration and preparation context.
3. Finalize the new installation.
4. Roll back when migration fails.

Migration is separate from an ordinary update because the resulting `Installation` is required rather than optional. The migration subsystem contains the concrete migration policy, including the standard-to-GUI-app migration listed beside this module in the module tree.

```mermaid
flowchart LR
    Current["Current Installation"] --> Factory["Create Migrator"]
    Target["Target Installation Type"] --> Factory
    Factory -->|"No migrator"| NoMigration["Return No Migration Needed"]
    Factory -->|"Migrator found"| Prepare["Prepare"]
    Prepare --> Migrate["Migrate"]
    Migrate -->|"Success"| Finalize["Finalize New Installation"]
    Migrate -->|"Failure"| Rollback["Rollback Migration"]
    Finalize --> Result["Return New Installation"]
    Rollback --> Failure["Return Migration Error"]
```

## Platform and Process Considerations

Platform Tool Updater Core delegates platform-specific behavior rather than branching on every operating system itself. The surrounding platform components provide the mechanisms needed by concrete updaters:

- Binary writing handles executable replacement and permissions.
- Directory management resolves installation and staging paths.
- Process and tool-kill services stop tools and detect surviving processes.
- System-service operations support service-managed tools.
- GUI-app and macOS bundle helpers support application-bundle metadata and replacement.
- Updater launchers and update scripts can handle process handoff where an executable cannot replace itself while running.

On Windows, `download_and_write_binary` is compiled as a helper that downloads and writes an executable directly. The shared orchestration remains the same, while the concrete updater determines when that helper is appropriate.

## Error Handling and Observability

All public orchestration operations return `anyhow::Result`. Errors are annotated with the lifecycle phase and the `tool_agent_id`, which gives callers and operators a stable identifier for correlating failures.

The module emits structured tracing events for:

- Download, preparation, application, and finalization phases.
- Update and migration completion.
- Application or migration failures.
- Rollback failures.
- Stale aside binaries and surviving processes.
- Backup creation, restoration, and cleanup.

A failed download is distinguished from a failed application. This distinction is operationally important: the former guarantees that the running tool was not touched, while the latter triggers rollback attempts after the tool may already have been stopped or modified.

## Concurrency and State Boundaries

The selected updater is held behind `Arc<dyn ToolUpdater>`, and the trait requires `Send + Sync`. The module itself does not define a global update lock in the shown implementation. Callers and adjacent tool-operation services are responsible for preventing conflicting operations, while concrete updater implementations can use the injected services to stop processes and coordinate file access.

`UpdateContext` is the explicit state passed between lifecycle phases. This keeps rollback inputs tied to the corresponding preparation operation instead of reconstructing state after an application failure.

## Integration Contract

A caller integrating with Platform Tool Updater Core must provide:

1. An `InstalledTool` containing the current installation variant and tool agent identifier.
2. A `DownloadConfiguration` describing the update asset.
3. A `ToolUpdaterDeps` value with initialized download, process, directory, and command-parameter services.
4. An asynchronous execution context suitable for the selected updater implementation.

For an ordinary update, call `run_update` and persist the returned installation when it is `Some`. For an installation-mode transition, call `run_migration` and persist the required returned installation. Persistence and higher-level update status reporting are outside this module's shown responsibilities.

## Operational Failure Scenarios

| Scenario | Core behavior | Expected operator interpretation |
| --- | --- | --- |
| Asset download fails | Returns an annotated error before preparation. | Running tool should remain untouched. |
| Preparation fails | Returns an annotated error and does not apply bytes. | Host could not be safely prepared. |
| Application fails and rollback succeeds | Returns the application error after restoration. | Previous installation should be restored. |
| Application fails and rollback fails | Logs both failures and returns the application error. | Manual inspection may be required because recovery is uncertain. |
| A process survives stopping | Logs that the old version may continue running. | Replacement may succeed while the old process remains active. |
| Backup is absent | Warns during restoration and continues the rollback path. | Recovery may be limited by the installation's prior state. |
| Finalization fails | Returns an annotated finalization error. | Application completed, but cleanup or restart coordination may be incomplete. |
| No migration is required | Returns an error describing the current and target types. | Use ordinary update processing or avoid the migration request. |

## Testing and Maintenance Notes

The source file declares a colocated test module at `mod_tests.rs`. The common lifecycle is a suitable seam for testing because updater selection and phase ordering are centralized, while platform-specific behavior remains behind the `ToolUpdater` trait.

Changes to this module should preserve these invariants:

- Fetch must occur before preparation.
- A fetch failure must not stop or modify the running tool.
- Application failures must attempt rollback.
- Rollback failures must not hide the original application failure.
- Finalization must receive updated installation metadata when `apply` returns it.
- Installation-mode selection must remain explicit and platform-aware.
- Diagnostic messages must retain the tool identifier and lifecycle phase.

## Related Runtime Areas

The module tree places Platform Tool Updater Core alongside the following runtime areas:

- Standard, service, and GUI-app updater implementations, which supply the concrete `ToolUpdater` behavior.
- Tool updater migration, which supplies installation-mode migration policy.
- Binary writer, directories, file locks, permissions, and system-service components, which support safe host changes.
- Tool installation, restart, run, kill, and operation services, which coordinate the broader tool lifecycle.
- Download, command-parameter, installed-tool, download-configuration, and update-state models and services, which provide the inputs and surrounding state.

These areas are intentionally referenced by responsibility rather than duplicated here. Their implementation details remain in their respective module documentation and source components.
