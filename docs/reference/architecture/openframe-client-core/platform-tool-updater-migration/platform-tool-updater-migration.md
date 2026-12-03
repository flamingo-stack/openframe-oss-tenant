# Platform Tool Updater Migration

The Platform Tool Updater Migration module coordinates changes to an installed tool's installation format when the desired format differs from the current one. It is part of the Rust-based OpenFrame client supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library.

The module is deliberately narrow: it selects a platform-supported migrator, runs a prepare–migrate–finalize lifecycle, and requests rollback when the migration phase fails. The current implementation exposes one concrete migration path on macOS and Windows: a standard installation to a GUI application installation.

Source implementation: [Platform Tool Updater Migration source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/migration/mod.rs).

## Purpose and Scope

Platform Tool Updater Migration answers two related questions:

1. **Is migration required?** `needs_migration` compares the installation's runtime variant with the requested `InstallationType`.
2. **How should the migration run?** `create_migrator` maps a supported source and target pair to a `ToolMigrator` implementation, while `run_migration` drives that implementation through its lifecycle.

The module does not download tool assets itself. It receives a `DownloadConfiguration` and delegates the actual migration work to the selected migrator. It also does not define a general graph of every possible installation conversion: unsupported paths fail explicitly.

## Position in the Tool Update Architecture

The migration module sits beneath the broader tool updater. The updater decides whether an operation is a normal update or a migration and supplies `ToolUpdaterDeps`, the installed tool, the target download configuration, and the target installation type.

```mermaid
flowchart TD
    ToolUpdater["Tool Updater"] --> Decision["Compare Current and Target Installation Types"]
    Decision -->|"Same type"| NormalUpdate["Normal Tool Update"]
    Decision -->|"Different type"| Migration["Platform Tool Updater Migration"]
    Migration --> Factory["create_migrator"]
    Factory --> Migrator["ToolMigrator"]
    Migrator --> Preparation["prepare"]
    Migrator --> Conversion["migrate"]
    Migrator --> Completion["finalize"]
```

The migration module is supplied by the OpenFrame OSS Library dependency pinned by this repository at version `7.0.11`. The application layer runs the library's client code as part of the OpenFrame client service.

## Core Components

### Migration Context

`MigrationContext` is the state passed from preparation to the migration and finalization phases. It currently contains two flags:

- `old_cleaned`: indicates whether the prior installation was cleaned during preparation.
- `needs_start`: indicates whether the migrated installation needs to be started as part of subsequent handling.

The structure derives `Debug`, `Clone`, and `Default`, allowing a migrator to create an empty context and carry phase results forward without exposing platform-specific state through the factory API.

### Tool Migrator

`ToolMigrator` is an asynchronous, thread-safe abstraction for one installation-format conversion. Each implementation declares:

- `from_type`: the source `InstallationType`.
- `to_type`: the destination `InstallationType`.
- `prepare`: performs pre-migration work and returns a `MigrationContext`.
- `migrate`: creates the new `Installation` using the installed tool, download configuration, and context.
- `finalize`: completes post-migration work after a new installation is available.
- `rollback`: attempts recovery after migration failure.

The trait is bounded by `Send + Sync`, and its asynchronous methods are enabled with `async_trait`. This allows the updater to hold implementations behind `Arc<dyn ToolMigrator>` and execute them in the client's asynchronous runtime.

The default `rollback` implementation logs that rollback is not implemented for the selected conversion and returns success. A concrete migrator can override it when it can restore the previous installation safely.

### Migrator Factory

`create_migrator` converts the source `Installation` into an `InstallationType`, compares it with the requested destination, and returns one of three outcomes:

- `Ok(None)` when both types are equal and no migration is needed.
- `Ok(Some(...))` when a supported conversion has a concrete migrator.
- An error when the conversion is unsupported.

The factory currently constructs `StandardToGuiAppMigrator` for the `Standard` to `GuiApp` path on macOS and Windows. The constructor receives `ToolUpdaterDeps`, which gives the platform-specific migrator access to the dependencies owned by the broader updater.

### Migration Predicate

`needs_migration` is a side-effect-free convenience function. It maps the current installation variant to `Standard`, `GuiApp`, or `Service`, then returns whether that value differs from the target type.

## Installation Type Mapping

The factory derives the installation type from the `Installation` enum rather than trusting a separate field. This keeps the decision coupled to the persisted installation representation.

```mermaid
flowchart LR
    StandardInstallation["Installation::Standard"] --> StandardType["InstallationType::Standard"]
    GuiInstallation["Installation::GuiApp"] --> GuiType["InstallationType::GuiApp"]
    ServiceInstallation["Installation::Service"] --> ServiceType["InstallationType::Service"]
```

The installation variants carry different platform metadata:

| Installation variant | Derived type | Relevant metadata |
|---|---|---|
| `Standard` | `Standard` | Optional executable path |
| `GuiApp` | `GuiApp` | Required executable path and optional bundle identifier |
| `Service` | `Service` | Required service name and optional executable path |

The target is represented independently as `InstallationType`, which supports `Standard`, `GuiApp`, and `Service`. A matching source and target is not a migration; it should be handled by the normal update path.

## Supported Migration Matrix

The supported matrix is intentionally explicit.

```mermaid
flowchart TD
    Standard["Standard"] -->|"macOS or Windows"| GuiApp["GuiApp"]
    Standard -->|"Other paths"| Unsupported["Unsupported Migration Error"]
    GuiApp --> Unsupported
    Service["Service"] --> Unsupported
```

The `Standard` to `GuiApp` implementation is compiled only for macOS and Windows. On other targets, the factory has no concrete migrator for that pair and returns an unsupported-path error. The same explicit failure behavior applies to all source and target combinations that are not matched by the factory.

## Migration Lifecycle

`run_migration` in the surrounding tool updater core owns the lifecycle and adds phase-specific context to errors. The sequence is:

1. Call `create_migrator` with the current installation, target type, and updater dependencies.
2. Reject a `None` result because `run_migration` was invoked without an actual type change.
3. Log and execute `prepare`.
4. Log and execute `migrate`.
5. If migration succeeds, log and execute `finalize`.
6. If migration fails, request `rollback`, log rollback failures, and return the original migration error with tool context.

```mermaid
sequenceDiagram
    participant U as Tool Updater
    participant F as Migrator Factory
    participant M as Tool Migrator
    participant T as Installed Tool
    U->>F: create_migrator(current installation, target type, dependencies)
    F-->>U: migrator or unsupported-path error
    U->>M: prepare(tool)
    M-->>U: MigrationContext
    U->>M: migrate(tool, download configuration, context)
    alt Migration succeeds
        M-->>U: New Installation
        U->>M: finalize(tool, new installation, context)
        M-->>U: Success
    else Migration fails
        M-->>U: Error
        U->>M: rollback(tool, context)
        M-->>U: Recovery result
        U-->>T: Return migration error
    end
```

### Preparation Phase

Preparation establishes the conditions required for conversion and records state in `MigrationContext`. The lifecycle does not assume that preparation is reversible by itself; rollback receives the context so an implementation can use the recorded flags when recovery is possible.

### Migration Phase

Migration receives the complete `InstalledTool`, the target `DownloadConfiguration`, and the prepared context. It returns the new `Installation` rather than mutating the type in place. This makes the successful result explicit and gives finalization a concrete representation of the replacement installation.

### Finalization Phase

Finalization runs only after `migrate` returns successfully. It receives both the original tool and the new installation, allowing the implementation to complete cleanup, metadata, or startup work that should occur after the replacement exists.

### Rollback Phase

Rollback is attempted only when `migrate` fails. A rollback failure is logged separately, but the migration error remains the operation's returned failure. If no concrete rollback is implemented, the default trait method logs a warning and returns success; this should be interpreted as "no rollback action was available," not as proof that the original installation was restored.

## Error and Logging Behavior

The module uses `anyhow::Result` for fallible operations and `tracing` for operational visibility.

- The factory logs a migration requirement when source and target types differ.
- Unsupported source and target pairs fail with an error identifying both types.
- The updater logs the start of each lifecycle phase.
- Preparation and finalization errors are enriched with the tool agent identifier.
- Migration failures trigger a rollback attempt.
- Rollback failures are logged without replacing the original migration error.

This behavior gives operators a phase boundary for diagnosing failures while preserving the primary cause returned to the caller.

## Platform and Dependency Boundaries

The module itself is platform-neutral at the trait and factory level, but the currently registered concrete migrator is conditionally compiled for macOS and Windows. The platform-specific implementation is therefore selected at compile time rather than by a runtime operating-system branch in `create_migrator`.

The module depends on the following conceptual inputs:

- `InstalledTool` for the tool identity and current installation.
- `Installation` for the current concrete installation variant.
- `InstallationType` for the requested destination format.
- `DownloadConfiguration` for target asset and installation configuration.
- `ToolUpdaterDeps` for dependencies needed by concrete migrators.

It returns either a new `Installation` through the lifecycle or an error describing why the requested conversion could not be completed.

## Operational Invariants

Maintainers should preserve these invariants when adding migration paths:

1. Equal source and target types must not create a migrator.
2. Every supported conversion must be represented explicitly in `create_migrator`.
3. A migrator must report the same source and destination types that the factory used to select it.
4. `finalize` must not run after a failed `migrate` call.
5. Migration failure must attempt `rollback` before returning.
6. A rollback failure must not hide the original migration failure.
7. Platform-specific implementations must remain behind the appropriate conditional compilation gates.
8. The returned `Installation` must describe the destination representation, not merely the requested `InstallationType`.

## Extension Guidance

To add another conversion, implement `ToolMigrator` in a platform-appropriate module, then register it in `create_migrator` under an explicit `(from_type, to_type)` match. The implementation should define preparation, conversion, finalization, and—where safe—rollback behavior. It should also account for how `MigrationContext` flags are populated and consumed.

Avoid treating an unsupported path as a normal update. The factory's explicit error is a safeguard against silently changing installation semantics, especially for service and GUI application variants that carry different metadata and lifecycle requirements.

## Summary

Platform Tool Updater Migration is the conversion boundary between installation formats in the OpenFrame client. It derives the current format from the persisted installation enum, selects a platform-supported asynchronous migrator, and executes a three-phase lifecycle with best-effort rollback on migration failure. At the current implementation boundary, only standard-to-GUI-application migration is registered, and only on macOS and Windows.
