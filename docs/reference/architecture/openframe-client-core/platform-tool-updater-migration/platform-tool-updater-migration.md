# Platform Tool Updater Migration

## Overview

The Platform Tool Updater Migration module converts an installed tool from one installation representation to another while preserving the tool's identity and coordinating the transition with the platform-specific updater implementation. It is part of the OpenFrame client core supplied by the OpenFrame OSS Library and is consumed at runtime by the tenant's OpenFrame client application.

The module is intentionally separate from ordinary version updates. A version update keeps the installation type stable, whereas a migration changes the installation type, such as converting a `Standard` installation into a `GuiApp` installation on macOS or Windows.

Source implementation: [migration module in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/migration/mod.rs).

## Module Responsibilities

The Platform Tool Updater Migration module is responsible for:

- Identifying the installation type currently recorded for a tool.
- Comparing the current type with the type requested by a download configuration.
- Constructing the supported migrator for a source and target type pair.
- Exposing a phased migration contract: prepare, migrate, and finalize.
- Attempting rollback when the migration phase fails.
- Carrying migration-specific state between phases through `MigrationContext`.
- Rejecting unsupported migration paths rather than silently applying an incompatible updater.

The module does not itself download assets, replace binaries, manage tool processes, or persist the final installed-tool record. Those operations are supplied through `ToolUpdaterDeps` and the surrounding tool updater and service layers.

## Architectural Position

The module belongs to the `platform.tool_updater.migration` area of the Rust OpenFrame client. It depends on the updater dependency bundle and the shared installation and download models. The current implementation registers one concrete migration path: `Standard` to `GuiApp` on macOS and Windows.

```mermaid
flowchart LR
    Config["Download Configuration"] --> Decision["needs_migration"]
    Installed["Installed Tool"] --> Decision
    Decision -->|"different installation type"| Factory["create_migrator"]
    Decision -->|"same installation type"| Stable["Normal Version Update"]
    Factory --> Migrator["ToolMigrator"]
    Migrator --> Deps["ToolUpdaterDeps"]
    Migrator --> Result["New Installation"]
    Stable --> Updater["ToolUpdater"]
```

### Runtime Ownership

The implementation is published by the OpenFrame OSS Library as part of the `openframe_agent_lib` client artifact. This repository consumes that library at version `v0.0.5` for the Cargo client path. The migration code therefore runs inside the OpenFrame client process rather than as a standalone tenant service.

The broader repository also publishes Java and service artifacts, but the migration implementation documented here is Rust client functionality. Server-side APIs, persistence, and message delivery determine the configuration that reaches the client; they do not perform the local filesystem migration.

## Core Types

### `MigrationContext`

`MigrationContext` carries facts produced while preparing a migration and consumed by later phases:

- `old_cleaned`: indicates whether the previous installation has been cleaned up.
- `needs_start`: indicates whether the migrated tool must be started after the transition.

The type derives `Debug`, `Clone`, and `Default`, making it suitable for passing between asynchronous phases and for diagnostics.

### `ToolMigrator`

`ToolMigrator` is an asynchronous, thread-safe strategy interface. Each implementation declares:

- `from_type()`: the installation type it can migrate from.
- `to_type()`: the installation type it produces.
- `prepare()`: performs pre-migration checks and cleanup preparation.
- `migrate()`: creates the new installation using the supplied download configuration.
- `finalize()`: completes post-migration work after the new installation exists.
- `rollback()`: attempts recovery after a failed migration.

The default `rollback()` implementation logs that rollback is not implemented for the selected path and returns success. Concrete migrators can override it when they can safely restore the prior installation.

### Installation Types

The shared `Installation` model represents three local installation forms:

| Installation type | Representative metadata | Typical updater concern |
|---|---|---|
| `Standard` | Optional executable path | Replace or stage a standalone executable |
| `GuiApp` | Executable path and optional bundle identifier | Preserve application-bundle layout and GUI launch behavior |
| `Service` | Service name and optional executable path | Coordinate with service stop and start behavior |

`installation_to_type()` normalizes the richer `Installation` value into the corresponding `InstallationType` enum. This keeps migration selection independent of incidental path or service metadata.

## Factory And Supported Paths

`create_migrator()` receives the current `Installation`, the desired `InstallationType`, and `ToolUpdaterDeps`.

Its behavior is:

1. Convert the current installation value to an installation type.
2. Return `None` when the source and target types are equal.
3. Log that a migration is required when the types differ.
4. Construct a concrete migrator for a supported pair.
5. Return an error for every unsupported pair.

The supported pair is:

| Source | Target | Availability | Implementation |
|---|---|---|---|
| `Standard` | `GuiApp` | macOS and Windows | `StandardToGuiAppMigrator` |

The `standard_to_gui_app` module is conditionally compiled for macOS and Windows. On other targets, the factory does not expose that path and returns an unsupported-migration error instead. This compile-time restriction prevents a platform from claiming support for GUI application semantics it cannot implement.

```mermaid
flowchart TD
    Start["Current Installation"] --> Type["installation_to_type"]
    Type --> Compare{"Types differ?"}
    Compare -->|"No"| None["Return no migrator"]
    Compare -->|"Yes"| Match["Match source and target"]
    Match -->|"Standard to GuiApp on macOS or Windows"| StandardGui["Construct StandardToGuiAppMigrator"]
    Match -->|"Any other pair"| Unsupported["Return unsupported migration error"]
```

`needs_migration()` is the lightweight predicate for callers that only need to determine whether the installation type differs. It uses the same normalization logic as the factory and returns `true` exactly when the current and target types are different.

## Migration Lifecycle

The orchestration entry point is `run_migration()` in the adjacent tool updater core. It obtains a migrator from `create_migrator()`, then executes the migrator phases in order.

```mermaid
sequenceDiagram
    participant Caller
    participant Factory as Migrator Factory
    participant Migrator
    participant Dependencies as Platform Dependencies
    participant Store as Installed Tool State

    Caller->>Factory: Select current installation and target type
    Factory-->>Caller: ToolMigrator
    Caller->>Migrator: prepare(tool)
    Migrator->>Dependencies: Check, stop, clean, or stage as required
    Dependencies-->>Migrator: MigrationContext
    Caller->>Migrator: migrate(tool, config, context)
    Migrator->>Dependencies: Download and create target installation
    Dependencies-->>Migrator: New Installation
    Caller->>Migrator: finalize(tool, new installation, context)
    Migrator->>Store: Complete local transition
    Store-->>Caller: Migration completed
```

### Phase 1: Prepare

`prepare()` receives the complete `InstalledTool` record. A concrete migrator can use this phase to inspect the existing installation, stop the tool, remove or preserve old files, and determine whether the new installation needs to be started. It returns a `MigrationContext` rather than modifying the orchestration state directly.

The dependency bundle provides the building blocks needed by concrete strategies:

- `GithubDownloadService` for retrieving configured assets.
- `ToolKillService` for stopping a running tool before replacement.
- `DirectoryManager` for resolving tool, asset, and staging paths.
- `ToolCommandParamsResolver` for resolving command parameters associated with the installed tool.

### Phase 2: Migrate

`migrate()` receives the original tool, the `DownloadConfiguration`, and the preparation context. It produces a new `Installation` value. The configuration includes the target operating system, source link, target filename, installation type, and optional bundle or service metadata.

The phase is expected to create the target representation without losing the tool's identity. The identity is carried by the original `InstalledTool`, including its `tool_agent_id`, `tool_id`, version, command arguments, assets, and state.

### Phase 3: Finalize

`finalize()` runs only after `migrate()` returns successfully. It receives the new installation and context and is responsible for post-transition actions such as cleanup, permissions, registration of a GUI application, or starting a tool when `needs_start` is set.

The orchestration reports completion only after finalization succeeds. A finalization failure is wrapped with the tool identifier so operators can associate the error with the affected tool.

### Failure And Rollback

If `prepare()` fails, migration stops before the migration phase begins. If `migrate()` fails, `run_migration()` logs the failure and invokes `rollback()` with the preparation context. Rollback errors are logged separately, while the original migration error remains the returned failure.

If `finalize()` fails after a successful migration, the orchestration returns a finalization error. The shown orchestration does not invoke rollback for a finalization failure, so concrete finalization logic should be designed to be safe and repeatable.

```mermaid
flowchart TD
    Prepare["Prepare migration"] -->|"success"| Migrate["Create target installation"]
    Prepare -->|"failure"| PrepareFail["Return preparation error"]
    Migrate -->|"success"| Finalize["Finalize migration"]
    Migrate -->|"failure"| Rollback["Attempt rollback"]
    Rollback --> ReturnFailure["Return original migration error"]
    Finalize -->|"success"| Complete["Return new installation"]
    Finalize -->|"failure"| FinalizeFail["Return finalization error"]
```

## Relationship To Ordinary Updates

Migration and ordinary updates share the same platform dependency bundle but have different contracts.

| Concern | Migration | Ordinary update |
|---|---|---|
| Selection | Source and target installation types differ | Existing installation type is retained |
| Strategy | `ToolMigrator` | `ToolUpdater` |
| Main phases | Prepare, migrate, finalize | Fetch, prepare, apply, finalize |
| Result | A new `Installation` is required | A new `Installation` is optional |
| Rollback | Migrator-defined, default logs and succeeds | Required by the updater contract |
| Example | `Standard` to `GuiApp` | New binary or bundle version in the same form |

The adjacent updater factory selects `StandardToolUpdater`, `GuiAppToolUpdater`, or `ServiceToolUpdater` based on the current installation. `run_update()` is appropriate when only the asset version changes. `run_migration()` is appropriate when the desired `InstallationType` changes.

```mermaid
flowchart LR
    Tool["Installed Tool"] --> Target["Requested Installation Type"]
    Tool --> Current["Current Installation Type"]
    Current --> Decision{"Same type?"}
    Target --> Decision
    Decision -->|"Yes"| Update["run_update through ToolUpdater"]
    Decision -->|"No"| Migration["run_migration through ToolMigrator"]
```

## Data And Resource Boundaries

The module works across three boundaries:

1. **Configuration boundary**: `DownloadConfiguration` describes the target asset and target installation metadata.
2. **Local platform boundary**: dependency services handle processes, directories, downloads, command parameters, permissions, and platform-specific application behavior.
3. **State boundary**: the caller owns the broader `InstalledTool` record and persists the resulting `Installation` after the migration succeeds.

A typical target configuration may include a GUI bundle identifier or a service name. These fields are optional in the model because not every installation type uses them, but a concrete migrator should validate that the metadata required for its target type is present before committing the transition.

## Platform Considerations

- The `Standard` to `GuiApp` strategy is compiled only on macOS and Windows.
- Installation paths should be resolved through `DirectoryManager` rather than reconstructed from untrusted or platform-specific assumptions.
- Running processes should be stopped before files are replaced or bundles are removed.
- Executable replacement should use the platform binary writer and filesystem safety mechanisms supplied by the library.
- GUI application migration may require a start or relaunch decision, represented by `MigrationContext.needs_start`.
- Unsupported source and target combinations are explicit errors. Callers should not fall back to an unrelated updater when the installation type changes.

## Operational Diagnostics

The migration orchestration emits structured log messages for:

- The selected source and target installation types.
- The start of preparation, migration, and finalization.
- Successful completion and the resulting installation.
- Migration failures and rollback failures.

The tool identifier is included in phase and failure messages. This allows client logs to correlate migration activity with the corresponding `InstalledTool` record without exposing a separate migration identifier.

## Extension Guidance

To add a new migration path:

1. Define a concrete type implementing `ToolMigrator`.
2. Keep its source and target types explicit through `from_type()` and `to_type()`.
3. Add the implementation module with the correct target-platform configuration.
4. Register the source and target pair in `create_migrator()`.
5. Use `MigrationContext` only for facts needed across phases.
6. Implement rollback when preparation can leave recoverable intermediate state.
7. Validate target-specific configuration before changing the existing installation.
8. Preserve the original error when reporting rollback failures.

A new path should also be tested for the no-op case, successful phase progression, unsupported targets, migration failure, rollback behavior, and finalization failure. These tests belong with the client library implementation that supplies the module.

## Summary

The Platform Tool Updater Migration module is a strategy-selection and lifecycle contract for changing how an OpenFrame-managed tool is installed. It uses normalized installation types to decide whether migration is necessary, constructs only supported platform-specific migrators, and coordinates preparation, conversion, finalization, and failure handling. Its current supported path is `Standard` to `GuiApp` on macOS and Windows; all other type transitions are rejected explicitly until a dedicated strategy is implemented.
