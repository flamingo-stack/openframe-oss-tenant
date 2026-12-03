# Platform Tool Updater Core

The Platform Tool Updater Core module is the orchestration layer for replacing an installed tool with a newer downloaded artifact. It belongs to the Rust OpenFrame client library, published as `openframe_agent_lib`, and is consumed at runtime by the OpenFrame client in this repository.

The module deliberately separates **fetching**, **preparing**, **applying**, and **finalizing** an update. This ordering protects the currently running tool from download failures and gives platform-specific implementations a consistent rollback boundary. It also coordinates installation migrations, such as changing a tool from one installation type to another.

The implementation is provided by the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/mod.rs).

## Responsibilities

Platform Tool Updater Core is responsible for:

- Selecting an updater implementation from an installed tool's `Installation` variant.
- Downloading update bytes without stopping or modifying the running tool.
- Preparing the host for replacement, including platform-specific process or service handling.
- Applying a downloaded binary or bundle through a specialized updater.
- Finalizing a successful update and cleaning temporary backup state.
- Rolling back an update when application fails.
- Orchestrating installation migrations through the migration subsystem.
- Reporting phase boundaries, failures, rollback attempts, and surviving processes through structured tracing.

It does not define the concrete replacement mechanics for every platform. Those mechanics are delegated to `StandardToolUpdater`, `ServiceToolUpdater`, and, on macOS, `GuiAppToolUpdater`.

## Position In The Client

The module sits below client services that decide that a tool needs an update and above platform primitives that manipulate processes, files, directories, and downloaded assets.

```mermaid
flowchart TD
    Decision["Client Update Decision"] --> Core["Platform Tool Updater Core"]
    Core --> Factory["Updater Factory"]
    Factory --> Standard["Standard Tool Updater"]
    Factory --> Service["Service Tool Updater"]
    Factory --> Gui["GUI App Tool Updater"]
    Core --> Download["GitHub Download Service"]
    Core --> Kill["Tool Kill Service"]
    Core --> Directories["Directory Manager"]
    Core --> Resolver["Tool Command Parameters Resolver"]
    Standard --> Writer["Binary Writer"]
    Service --> Writer
    Gui --> Writer
```

The dependency implementations are assembled by the OpenFrame client. The core module receives them through `ToolUpdaterDeps` rather than constructing them internally, which keeps orchestration testable and allows platform-specific behavior to remain behind service boundaries.

## Architecture Overview

### Updater Abstraction

`ToolUpdater` is an asynchronous, thread-safe trait with five lifecycle operations:

1. `fetch` obtains the new artifact and must not touch the running tool.
2. `prepare` stops or otherwise prepares the existing installation and returns an `UpdateContext`.
3. `apply` writes or installs the fetched artifact and may return a new `Installation` description.
4. `finalize` completes post-update work after the new installation is known.
5. `rollback` restores the previous state when application fails.

The trait is marked `Send + Sync` and uses `async_trait`, allowing the factory to return `Arc<dyn ToolUpdater>` and callers to execute the lifecycle asynchronously.

### Dependency Bundle

`ToolUpdaterDeps` contains the services shared by concrete updater implementations:

| Dependency | Role |
| --- | --- |
| `GithubDownloadService` | Retrieves and extracts the configured update asset. |
| `ToolKillService` | Stops tools and checks whether a process still survives. |
| `DirectoryManager` | Resolves installation, asset, staging, and tool paths. |
| `ToolCommandParamsResolver` | Resolves command parameters needed when operating on a tool. |

The core module also uses the binary writer and filesystem APIs for shared backup, restore, cleanup, and stale-aside handling.

### Update Context

`UpdateContext` carries state from preparation into finalization and rollback:

| Field | Meaning |
| --- | --- |
| `backup_path` | Optional path to a copied executable used for rollback. |
| `needs_restart` | Whether the updated tool is expected to require a restart; defaults to `true`. |

Concrete implementations can extend the meaning of the lifecycle through these fields without changing the public orchestration function signatures.

## Updater Selection

`create_updater` maps the installed tool's installation type to an implementation:

| Installation Type | Selected Implementation | Platform Notes |
| --- | --- | --- |
| `Standard` | `StandardToolUpdater` | Used for ordinary executable replacement. |
| `Service` | `ServiceToolUpdater` | Adds service-oriented stop, replace, and restart behavior. |
| `GuiApp` | `GuiAppToolUpdater` on macOS | Handles the macOS application-bundle case. |
| `GuiApp` | `StandardToolUpdater` on non-macOS targets | Current fallback for platforms without a dedicated GUI-app updater. |

The non-macOS GUI-app branch is explicitly a fallback in the implementation. It is not a claim that a platform-native GUI-bundle migration exists on those targets.

```mermaid
flowchart TD
    Installation["Installed Tool Installation"] --> Kind{"Installation Type?"}
    Kind -->|"Standard"| Standard["Standard Tool Updater"]
    Kind -->|"Service"| Service["Service Tool Updater"]
    Kind -->|"GUI App"| Platform{"Target Platform?"}
    Platform -->|"macOS"| MacGui["GUI App Tool Updater"]
    Platform -->|"Other"| Fallback["Standard Tool Updater Fallback"]
```

## Update Lifecycle

`run_update` is the public orchestration entry point. It creates an updater from the current installation and passes it to the internal lifecycle runner.

```mermaid
sequenceDiagram
    participant Caller as Client Update Caller
    participant Core as Platform Tool Updater Core
    participant Updater as Selected Tool Updater
    participant Download as Download Service
    participant Host as Host Services
    Caller->>Core: run_update(tool, config, deps)
    Core->>Core: create_updater(installation, deps)
    Core->>Updater: fetch(tool, config)
    Updater->>Download: Download and extract asset
    Download-->>Updater: Fetched bytes
    Updater-->>Core: Bytes
    Core->>Updater: prepare(tool)
    Updater->>Host: Stop or prepare installation
    Host-->>Updater: Update context
    Updater-->>Core: Update context
    Core->>Updater: apply(tool, config, bytes)
    Updater->>Host: Write or install replacement
    Host-->>Updater: Optional new installation
    Updater-->>Core: Success or error
    alt Application fails
        Core->>Updater: rollback(tool, context)
        Updater-->>Core: Rollback result
    else Application succeeds
        Core->>Updater: finalize(tool, context)
        Updater-->>Core: Finalization result
    end
    Core-->>Caller: Optional installation or error
```

### Phase One: Fetch

The core logs `Phase 1: Downloading update` and invokes `fetch`. If fetching fails, the error is enriched with the tool identifier and states that the running tool was not touched. Because preparation has not started, a failed download does not require rollback.

### Phase Two: Prepare

The core logs `Phase 2: Preparing update` and invokes `prepare`. This is where an updater can stop a running tool, create a backup, acquire platform-specific locks, or otherwise establish the conditions required for replacement. A preparation failure is returned directly with context identifying the tool.

### Phase Three: Apply

The core logs `Phase 3: Applying update` and passes the fetched bytes to `apply`. The updater may return `Some(Installation)` when the update changes the installation representation, or `None` when the existing installation metadata remains valid.

If application fails, the core logs the failure and calls `rollback`. A rollback failure is logged separately so that the original application error remains the operation's returned error. This preserves the primary cause while making rollback damage visible in logs.

### Phase Four: Finalize

The core logs `Phase 4: Finalizing update`. If `apply` returned a new installation, the core clones the installed tool, replaces its installation metadata, and gives that updated view to `finalize`. If no new installation was returned, finalization receives the original tool.

Finalization errors are returned with tool-specific context. The core does not automatically invoke rollback after a finalization failure because application has already completed and finalization may include cleanup or restart coordination that has its own recovery behavior.

## Shared File And Process Safeguards

The module supplies reusable helpers used by concrete updaters.

### Binary Backup And Restore

`backup_binary` copies an existing executable to a sibling path with a `backup` extension. It returns `None` when the source does not exist, allowing first-time or incomplete installations to proceed without inventing a backup.

`restore_from_backup` treats a missing backup as a warning rather than a hard failure. When a backup exists, it copies the backup over the target and removes the backup after restoration. This makes rollback best effort when no prior executable was available while still surfacing filesystem failures.

`cleanup_backup` removes a leftover backup after a successful operation. Cleanup failures are logged as warnings because they do not necessarily invalidate the newly installed tool.

### Rename-Aside Cleanup

`clear_aside_binary` removes the stale rename-aside path derived by `binary_writer::aside_path`. A missing aside is considered successful. If removal fails, the helper returns `false` and logs that a process from a previous update may still be executing the aside binary.

### Post-Kill Visibility

`log_update_survivors` checks whether the installed tool remains running after a stop request. An update may continue when a process survives, but the log explicitly records that the surviving process continues to run the old version until it exits. This distinguishes filesystem replacement success from process convergence.

```mermaid
flowchart TD
    Prepare["Prepare Existing Tool"] --> Backup["Create Optional Backup"]
    Backup --> Stop["Stop Tool"]
    Stop --> Survivor{"Process Still Running?"}
    Survivor -->|"Yes"| Warn["Log Old Process Visibility"]
    Survivor -->|"No"| Apply["Apply New Artifact"]
    Warn --> Apply
    Apply --> Success{"Apply Successful?"}
    Success -->|"Yes"| Cleanup["Finalize and Clean Backup"]
    Success -->|"No"| Restore["Restore Backup When Available"]
    Restore --> Failure["Return Update Error"]
```

## Migration Lifecycle

`run_migration` handles a change in installation type rather than a simple version replacement. It asks `create_migrator` for a compatible migrator using the current installation and requested target type.

If no migrator is returned, the function fails with a message stating that no migration is needed for the source and target types. When a migrator exists, the lifecycle is:

1. Prepare the current installation.
2. Migrate it using the download configuration and preparation context.
3. Finalize the new installation.
4. Roll back if migration fails.

Migration rollback failures are logged independently of the migration error, matching the update lifecycle's error-preservation strategy.

```mermaid
flowchart LR
    Current["Current Installation"] --> Select["Create Migrator"]
    Select --> Prepare["Prepare"]
    Prepare --> Migrate["Migrate to Target Type"]
    Migrate -->|"Success"| Finalize["Finalize New Installation"]
    Migrate -->|"Failure"| Rollback["Rollback Migration"]
    Finalize --> Result["Return New Installation"]
    Rollback --> Error["Return Migration Error"]
```

The current source exposes migration types and factories from the same module boundary, while the concrete standard-to-GUI-app migration is implemented in a child implementation module of the OpenFrame OSS Library.

## Error Handling And Observability

The module uses `anyhow::Result` and attaches operation-specific context to errors. The tool agent identifier is included in phase logs and error messages, which allows operators to correlate a failed update with the affected installation.

Important observability behaviors include:

- Fetch failures explicitly state that the running tool was not touched.
- Apply failures log before rollback begins.
- Rollback failures are logged without replacing the original error.
- Finalization failures identify the affected tool.
- Stale aside binaries and surviving processes produce error-level diagnostics because they can leave old code executing.
- Backup cleanup failures produce warning-level diagnostics because cleanup is secondary to a completed replacement.

## Contracts For Concrete Updaters

A concrete updater should preserve the following contract:

- `fetch` must be side-effect free with respect to the running installation.
- `prepare` must establish enough state for both `apply` and `rollback`.
- `apply` must either complete the replacement or return an error that can be handled by `rollback`.
- `finalize` must be safe to call with either the original installation metadata or the installation returned by `apply`.
- `rollback` should restore the prior executable or service state where the preparation phase created recoverable state.
- Platform-specific process and service details should remain inside the concrete updater or its injected dependencies.

This contract allows the orchestration layer to remain stable while update strategies evolve for standard binaries, services, and GUI applications.

## Runtime Dependencies And Artifact Context

The repository consumes the OpenFrame OSS Library's `openframe_agent_lib` Cargo artifact at version `v0.0.5` according to the repository ecosystem metadata. The documented source file is in that upstream library, while this repository runs the resulting client behavior through its OpenFrame client application.

At runtime, the updater relies on the configured download asset, the installed tool record, filesystem permissions, process state, and platform-specific installation paths. The core module itself does not define a network endpoint or a persistent update database; it coordinates the services that provide those capabilities.

## Maintenance Guidance

When changing Platform Tool Updater Core:

- Preserve the fetch-before-prepare ordering so download failures do not interrupt a healthy tool.
- Keep rollback errors separate from the primary operation error.
- Update the `Installation` dispatch when adding a new installation variant.
- Revisit the non-macOS GUI-app fallback when a native implementation becomes available.
- Keep backup and aside-file behavior consistent with the binary writer's path conventions.
- Retain tool identifiers in structured logs and error context.
- Ensure a new updater implementation satisfies the full `ToolUpdater` lifecycle rather than bypassing the shared orchestration path.

## Source Reference

- [Platform Tool Updater Core implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/mod.rs)
