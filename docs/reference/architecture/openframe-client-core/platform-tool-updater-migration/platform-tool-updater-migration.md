# Platform Tool Updater Migration

The Platform Tool Updater Migration module coordinates changes between installation formats for managed tools. It sits beneath the OpenFrame client tool-updater workflow and provides a platform-aware strategy for converting an existing installation into the format required by a target update.

The module is implemented by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. Its source is [migration/mod.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/migration/mod.rs).

## Purpose And Scope

The module answers two related questions:

- Does an installed tool need an installation-format migration?
- If so, which migrator can prepare, execute, finalize, and potentially roll back that change?

An installation-format migration is different from a normal version update. A normal update replaces or refreshes an artifact while preserving its installation model. A migration changes the model itself, such as converting a standard executable installation into a GUI application bundle.

The current implementation supports one migration path on supported platforms:

| Source Format | Target Format | Availability |
| --- | --- | --- |
| `Standard` | `GuiApp` | macOS and Windows builds |

The module recognizes `Standard`, `GuiApp`, and `Service` installation types. Recognition does not imply that every pair is migratable. Unsupported pairs return an error from `create_migrator`.

## Position In The Tool-Updater Workflow

The parent tool-updater module invokes `run_migration` when the requested target installation type differs from the type recorded on the installed tool. The migration module then selects a concrete strategy and executes it in phases.

```mermaid
flowchart LR
    ToolUpdater["Tool Updater"] --> MigrationRunner["run_migration"]
    MigrationRunner --> Factory["create_migrator"]
    Factory --> Decision{{"Installation Types Differ?"}}
    Decision -->|"No"| NoMigration["No Migrator"]
    Decision -->|"Yes"| Strategy["Concrete ToolMigrator"]
    Strategy --> Prepare["prepare"]
    Prepare --> Migrate["migrate"]
    Migrate --> Finalize["finalize"]
    Migrate -->|"Failure"| Rollback["rollback"]
```

The parent updater supplies the migration with a `ToolUpdaterDeps` value. That dependency bundle contains the services needed by concrete strategies: download access, process termination, filesystem and directory management, and command-parameter resolution.

## Architecture Overview

The module has a small policy layer and a pluggable execution layer.

```mermaid
flowchart TD
    InstalledTool["Installed Tool"] --> TypeMapper["Installation Type Mapper"]
    TargetType["Target Installation Type"] --> Factory["Migrator Factory"]
    TypeMapper --> Factory
    Dependencies["Tool Updater Dependencies"] --> Factory
    Factory --> Migrator["Tool Migrator"]
    Migrator --> MigrationContext["Migration Context"]
    Migrator --> NewInstallation["New Installation"]
    DownloadConfig["Download Configuration"] --> Migrator
    Migrator --> PlatformOperations["Platform Operations"]
    PlatformOperations --> Filesystem["Directories And Artifacts"]
    PlatformOperations --> Processes["Tool Processes"]
```

### Policy Layer

The policy layer consists of `needs_migration`, `create_migrator`, and the private installation-type mapping function.

- `needs_migration` compares the current installation variant with the target `InstallationType`.
- `create_migrator` maps the current and target variants to a concrete `ToolMigrator` implementation.
- The installation-type mapper converts the `Installation` enum into `Standard`, `GuiApp`, or `Service`.

The factory returns an `Arc`-wrapped trait object so callers do not need to know which platform-specific implementation was selected.

### Execution Layer

`ToolMigrator` defines the lifecycle shared by all migration strategies:

1. `prepare` performs pre-migration work and returns a `MigrationContext`.
2. `migrate` performs the format conversion and returns the new `Installation` value.
3. `finalize` completes post-migration work after the new installation has been created.
4. `rollback` is attempted when `migrate` fails.

The default `rollback` implementation logs that rollback is not implemented and returns success. Concrete migrators can override it when they can safely restore the prior state.

## Core Components

### `MigrationContext`

`MigrationContext` is a compact hand-off object between migration phases. It currently contains:

| Field | Meaning |
| --- | --- |
| `old_cleaned` | Indicates whether cleanup of the old installation has occurred. |
| `needs_start` | Indicates whether the migrated tool must be started as part of completion. |

The context is deliberately separate from `InstalledTool`: it records transient facts created during one migration attempt and avoids putting migration-only state into the persistent installed-tool model.

### `ToolMigrator`

`ToolMigrator` is an asynchronous, thread-safe strategy interface. Its type and lifecycle methods are:

| Method | Responsibility |
| --- | --- |
| `from_type` | Reports the installation type accepted by the strategy. |
| `to_type` | Reports the installation type produced by the strategy. |
| `prepare` | Establishes preconditions and captures transient migration state. |
| `migrate` | Performs the conversion using the installed tool and download configuration. |
| `finalize` | Completes cleanup, activation, or state transitions. |
| `rollback` | Attempts recovery after a migration failure. |

The `Send + Sync` bounds allow the strategy to be shared safely across asynchronous client services. The methods return `anyhow::Result`, allowing platform operations and service failures to retain contextual error information.

### `create_migrator`

`create_migrator` accepts the current `Installation`, the desired `InstallationType`, and `ToolUpdaterDeps`.

Its behavior is:

- Return `Ok(None)` when the current and target types are identical.
- Construct a standard-to-GUI-app migrator for `Standard` to `GuiApp` on macOS and Windows.
- Return an error for unsupported migration pairs.

The function logs a required migration before selecting the strategy. Platform conditional compilation means the standard-to-GUI-app implementation is not included in builds outside macOS and Windows.

### `needs_migration`

`needs_migration` is the lightweight preflight predicate. It compares only installation types and does not inspect versions, files, process state, or download metadata. A `true` result means that the caller should use the migration workflow rather than assuming that a regular update is sufficient.

## Standard-To-GUI-App Migration

The platform-specific `standard_to_gui_app` implementation is selected for the supported `Standard` to `GuiApp` path. Its constructor receives the same `ToolUpdaterDeps` bundle used by the factory, allowing the strategy to coordinate artifact retrieval, process shutdown, directory operations, and command configuration without taking direct dependencies on unrelated application services.

The migration is conceptually divided into these responsibilities:

```mermaid
sequenceDiagram
    participant Runner as Migration Runner
    participant Strategy as Standard To GUI App Strategy
    participant Tool as Installed Tool
    participant Services as Platform Services
    Runner->>Strategy: prepare(tool)
    Strategy->>Services: Inspect and prepare installation
    Services-->>Strategy: MigrationContext
    Runner->>Strategy: migrate(tool, config, context)
    Strategy->>Tool: Stop or detach old installation as required
    Strategy->>Services: Obtain and place GUI-app artifacts
    Services-->>Strategy: New Installation
    Runner->>Strategy: finalize(tool, new installation, context)
    Strategy->>Services: Complete cleanup and activation
    Services-->>Runner: Success or error
```

The exact artifact layout and platform-specific file operations belong to the strategy implementation. The parent module should therefore treat `ToolMigrator` as the stable contract and avoid depending on internal migration steps.

## Migration State Machine

```mermaid
stateDiagram-v2
    [*] --> TypeCheck
    TypeCheck --> NoMigration: Same installation type
    TypeCheck --> FactorySelection: Different installation type
    FactorySelection --> Preparation: Supported path
    FactorySelection --> Failed: Unsupported path
    Preparation --> Migrating
    Migrating --> Finalizing: New installation created
    Migrating --> Rollback: Migration error
    Rollback --> Failed
    Finalizing --> Completed
    NoMigration --> [*]
    Failed --> [*]
    Completed --> [*]
```

## Data And Error Flow

`run_migration` is the orchestration boundary used by the broader tool-updater workflow. It performs the following sequence:

1. Calls `create_migrator` with the current installation and target type.
2. Rejects a missing migrator as a no-migration condition when the runner was incorrectly invoked for equal types.
3. Logs the preparation phase and calls `prepare`.
4. Logs the migration phase and calls `migrate` with `InstalledTool`, `DownloadConfiguration`, and `MigrationContext`.
5. On success, logs and calls `finalize`.
6. On migration failure, logs the error, attempts `rollback`, and returns the original migration error with tool context.
7. If rollback itself fails, logs the rollback failure without replacing the original error.

This ordering gives finalization a clear success boundary: it runs only after `migrate` has produced a new installation. Rollback is attempted only for a failure from `migrate`; a failure from `finalize` is returned with context but does not trigger a second rollback through this runner.

## Inputs And Outputs

| Item | Role |
| --- | --- |
| `InstalledTool` | Describes the current tool, including its installation variant and tool identifier. |
| `Installation` | Represents the current or newly created installation details. |
| `InstallationType` | Selects the desired installation model. |
| `DownloadConfiguration` | Supplies artifact and platform selection information to the migration strategy. |
| `ToolUpdaterDeps` | Supplies shared download, process, directory, and command-resolution services. |
| `MigrationContext` | Carries transient state from preparation into migration and finalization. |
| `Result<Installation>` | Reports the completed installation or a contextual failure. |

## Platform And Compatibility Behavior

- macOS and Windows compile the standard-to-GUI-app strategy.
- Other platforms still have the type abstraction, but the standard-to-GUI-app match arm is excluded at compile time.
- `Service` is recognized as an installation type but has no migration path in the shown factory.
- An equal source and target type is not a migration and produces no strategy.
- A different but unsupported pair fails explicitly rather than silently falling back to a normal update.

These constraints are important for callers that calculate target formats dynamically. They should check `needs_migration`, select a supported target for the current platform, and surface unsupported migrations as operational errors.

## Operational Invariants

- Migration selection is based on installation type, not merely on version.
- Concrete strategies must honor the `prepare` → `migrate` → `finalize` lifecycle.
- The `MigrationContext` returned by `prepare` must be passed unchanged, or intentionally transformed according to the strategy contract, to later phases.
- A migration strategy must return the resulting `Installation` from `migrate`; finalization receives that value rather than reconstructing it.
- Rollback is best effort under the default trait implementation and must not obscure the original migration error.
- Dependencies are injected through `ToolUpdaterDeps`, which keeps platform operations testable and separates strategy selection from service construction.

## Relationship To Neighboring Tool-Updater Components

The Platform Tool Updater Migration module is part of the `platform-tool-updater` family in the OpenFrame client. The surrounding components have distinct responsibilities:

- The tool-updater core owns update orchestration and invokes migration when the installation type changes.
- Standard, service, and GUI-app updater implementations handle ordinary updates for their respective installation models.
- The GUI-app tool-updater component represents GUI application update behavior; it is not itself the migration selector.
- Tool installation, process, directory, and download services provide the operations consumed by migration strategies.
- Installed-tool and download-configuration models provide the persistent installation description and target artifact configuration.

Keeping these responsibilities separate prevents a format conversion from being mistaken for a binary replacement and makes unsupported transitions explicit.

## Source And Version Context

This module is supplied at runtime by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. The tenant repository consumes the OpenFrame OSS Library artifacts at version `7.0.11`; the source link above identifies the exact library revision represented by the provided component code.
