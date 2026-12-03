# Services Tool Agent Update

## Introduction

The Services Tool Agent Update module applies remotely requested updates to an installed tool agent and its auxiliary assets. It runs inside the Rust OpenFrame client supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library. The OpenFrame OSS Tenant consumes that client artifact and provides the runtime environment in which the service participates.

The module coordinates version selection, operating-system compatibility, downloads, installation-type migration, process shutdown and restart, durable installed-tool metadata, recovery state, and publication of the resulting versions. Its central implementation is `ToolAgentUpdateService` in [`tool_agent_update_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_agent_update_service.rs).

At a high level, the service follows these principles:

- Reject an update that the current operating system cannot support.
- Repair an interrupted installation or a missing binary even when the requested version is not newer.
- Refuse stale downgrades unless the `ALLOW_DOWNGRADE` configuration permits them.
- Download assets before changing the running tool whenever possible.
- Stop a tool before replacing executable or data assets, then restart it when the installation type requires it.
- Persist metadata after each successful tool or asset change.
- Publish installed versions so the control plane can reconcile actual client state.

## Module Scope And Ownership

The module is a service-layer component of the `openframe-client-core` client. The implementation is assembled from adjacent client services and platform abstractions rather than owning transport, persistence, or operating-system primitives itself.

The principal collaborators are:

| Concern | Collaborator | Responsibility |
| --- | --- | --- |
| Update request | `ToolAgentUpdateMessage` and `AssetUpdate` | Describe the target tool version and optional asset versions with OS-specific download configurations. |
| Installed state | `InstalledToolsService` and `InstalledTool` | Read, update, and persist the registry record for a tool agent. |
| Version policy | `compare_versions` and `ALLOW_DOWNGRADE` | Determine whether a tool or asset is newer, equal, malformed, or an impermissible downgrade. |
| OS compatibility | `os_version_shortfall` and `os_version::current` | Prevent updates that require an unsupported operating-system version. |
| Artifact delivery | `GithubDownloadService` | Select the current-OS download configuration and download or extract bytes. |
| Tool replacement | `run_update`, `run_migration`, and `ToolUpdaterDeps` | Update an existing installation or change its installation type. |
| Asset replacement | `binary_writer` and filesystem writes | Replace executable assets safely or write non-executable assets. |
| Process control | `ToolKillService` and `ToolRunManager` | Stop tools and assets before replacement, then restart applicable installations. |
| Filesystem layout | `DirectoryManager` | Resolve executable, asset, and secured-directory paths and verify artifact presence. |
| Command-line compatibility | `ToolCommandParamsResolver` | Resolve persisted command arguments and identify missing command assets. |
| State publication | `InstalledAgentMessagePublisher` and `AgentConfigurationService` | Publish the machine identifier together with installed tool and asset versions. |
| Concurrency | `ToolOpGuard` | Mark the update operation as guarded by the caller. |

## Architecture Overview

The service is an orchestration boundary. It does not directly own the update protocol or the package registry. Instead, it translates a `ToolAgentUpdateMessage` into a sequence of guarded platform and persistence operations.

```mermaid
flowchart LR
    ControlPlane["Control Plane"] -->|"ToolAgentUpdateMessage"| UpdateService["Tool Agent Update Service"]
    UpdateService -->|"read and save"| InstalledTools["Installed Tools Service"]
    UpdateService -->|"select and download"| Downloads["GitHub Download Service"]
    UpdateService -->|"update or migrate"| Updater["Platform Tool Updater"]
    UpdateService -->|"stop and restart"| Processes["Tool Kill Service"]
    UpdateService -->|"paths and presence"| Directories["Directory Manager"]
    UpdateService -->|"publish versions"| Publisher["Installed Agent Publisher"]
    UpdateService -->|"resolve arguments"| Params["Command Params Resolver"]
    Updater -->|"write installation"| Files["Installed Tool Files"]
    Processes -->|"manage lifecycle"| Files
```

### Runtime Context

The implementation belongs to the upstream OpenFrame OSS Library source tree, while the consuming tenant service runs the resulting client artifact. The dependency is pinned by this repository's ecosystem metadata to `openframe_agent_lib` version `v0.0.5`. The source implementation is therefore shared library behavior, not tenant-specific business logic.

The update service expects the surrounding client to provide:

1. A populated installed-tool registry record.
2. A valid machine identifier for publication.
3. A directory layout managed by `DirectoryManager`.
4. Platform-specific updater and process-management implementations.
5. An update message containing a version and a current-OS-compatible download configuration.

The constructor calls `ensure_directories` before returning. Failure to create the secured directory is treated as an initialization failure and is unwrapped immediately, so the service does not start with an unusable storage layout.

## Update Request Model

`ToolAgentUpdateMessage` identifies the tool agent, declares the target tool version, and may contain a list of `AssetUpdate` records. Each asset update can provide:

- An asset identifier.
- A target version.
- One or more OS-specific download configurations.
- Whether the asset is executable.

The service deliberately treats tool and asset versions independently. A request may update the main tool, one or more assets, both, or neither. An asset without a version or without download configurations is not eligible for normal asset processing.

```mermaid
flowchart TD
    Message["Tool Agent Update Message"] --> ToolVersion["Target Tool Version"]
    Message --> AssetList["Optional Asset Updates"]
    AssetList --> AssetVersion["Target Asset Version"]
    AssetList --> AssetConfig["OS Download Configurations"]
    ToolVersion --> Decision["Version And Repair Decision"]
    AssetVersion --> Decision
    AssetConfig --> Decision
    Decision --> Update["Apply Update"]
    Decision --> Publish["Publish Installed Versions"]
```

## Processing Lifecycle

### Entry And OS Gating

`process_update_locked` is the public asynchronous entry point for a guarded update. It first compares the requested download configurations with the current operating-system version. If a shortfall is found, it logs the reason and returns `ToolChange::NotSupported` without changing the installed tool. Otherwise, it delegates to the internal update workflow and returns `ToolChange::Done` when processing completes.

The OS gate is intentionally evaluated before registry access, download, or process manipulation. This prevents an update that cannot run on the current machine from partially changing local state.

### Registry Lookup And Repair Detection

The service loads the installed record by tool-agent identifier. If no record exists, it logs that the tool is orphaned and skips the update. A lean update message is not sufficient to reconstruct an installation, so the service waits for a full installation request instead of attempting self-healing without metadata.

For an existing record, the service checks two repair conditions:

- The record is still in `ToolRecordState::Installing`, which indicates an interrupted installation or repair.
- The expected executable is missing according to `DirectoryManager::tool_artifact_present`.

Either condition makes the operation a repair. Missing binaries cause the record to be moved to `Installing` before the update proceeds. Repair mode can apply the requested tool update even when the requested version is not newer because restoring a usable artifact has priority over ordinary version ordering.

### Version Comparison And Selection

The service compares the installed tool version with the requested version using `compare_versions`.

- Equal versions do not require a tool update unless repair is needed.
- A newer installed version blocks a stale requested version when `ALLOW_DOWNGRADE` is disabled.
- Non-semver values fall back to string inequality. The service logs that the downgrade check cannot be applied, then compares the values directly.
- Asset versions are evaluated independently using the same downgrade policy.

An asset is selected only when it has a version, has non-empty download configurations, and is new or version-different from the installed asset. Existing assets are matched by asset identifier.

If neither the tool nor any asset needs work, the service publishes the currently installed tool and asset versions and exits without stopping the tool.

### Asset Download Before Mutation

For each selected asset, `fetch_asset` performs the following operations:

1. Resolve the asset's current-OS download configuration.
2. Download and extract the artifact through `GithubDownloadService`.
3. Resolve its destination path through `DirectoryManager`.
4. Preserve the executable classification already recorded for the asset when available, falling back to the message value.
5. Return the downloaded bytes and destination metadata as an internal `FetchedAsset` value.

Normal asset download failures abort the update before the running tool is touched. Repair mode is more tolerant: if an asset download fails, the service records the error, continues with tool repair, and reports the asset failure after restoring the tool as far as possible.

### Main Tool Update Or Migration

When the tool version must change, `do_tool_update` resolves the current-OS configuration and builds `ToolUpdaterDeps`. It then compares the installation type in the installed record with the target installation type in the download configuration.

If the types differ, the service first checks whether the target installation already exists on disk. This handles stale metadata without performing an unnecessary migration. If the target is not present, `run_migration` performs the installation-type transition. The service then updates the record, persists it, configures Windows GUI autorun where applicable, and publishes the new version.

For a same-type update, `run_update` performs the platform-specific replacement. The service then clears any aside or pre-swap binary. If the old process still holds that file, the update fails while retaining the recorded old version, allowing a later retry even though a new binary may already exist on disk. Once the aside binary is cleared, the new version and any changed installation metadata are saved and published.

### Asset Replacement And Restart

If downloaded assets are available, the service stops the installed tool before writing them. Executable assets are replaced through `binary_writer::replace_executable`; non-executable assets are written directly to their target paths. On macOS, executable assets are stopped individually before replacement.

After each successful asset write, the corresponding asset version is saved in the installed-tool record. New assets are appended with their executable classification. The service publishes an installed-version message after each asset is persisted.

Restart behavior depends on installation type:

- Service installations are restarted through `start_service_tool`.
- macOS GUI applications are relaunched through `ToolRunManager::run_new_tool`.
- Other installation types do not receive a service-level restart in this branch.

The restart attempt occurs even when stopping the tool or writing an asset fails. This reduces the chance of leaving a service down after a partial update.

```mermaid
sequenceDiagram
    participant Caller as "Update Caller"
    participant Service as "Tool Agent Update Service"
    participant Registry as "Installed Tools Service"
    participant Download as "GitHub Download Service"
    participant Process as "Tool Kill Service"
    participant Files as "Tool Files"
    participant Publish as "Installed Agent Publisher"
    Caller->>Service: Submit guarded update
    Service->>Registry: Load installed record
    Service->>Service: Check OS and versions
    Service->>Download: Fetch selected assets
    Download-->>Service: Return asset bytes
    Service->>Service: Update or migrate main tool
    Service->>Process: Stop installed tool
    Process-->>Service: Stop result
    Service->>Files: Replace or write assets
    Service->>Registry: Save tool and asset metadata
    Service->>Process: Restart applicable installation
    Service->>Publish: Publish installed versions
    Service-->>Caller: Return ToolChange
```

## State And Failure Semantics

The installed record is used as a recovery signal, not only as an inventory record.

| Situation | Record behavior | Operational result |
| --- | --- | --- |
| Existing tool and assets are current | Remains installed | No process interruption, versions are republished. |
| Missing executable or interrupted installation | Set to `Installing` before repair | Repair can proceed even without a version increase. |
| Main tool update succeeds after repair | Set to `Installed` | Normal operation resumes. |
| Asset update leaves a service stopped | Set to `Installing` | A later repair can retry the incomplete operation. |
| Repair has an asset failure but no required command asset is missing | May return to `Installed` | The repaired tool remains usable while the asset failure is reported. |
| Tool or asset operation fails normally | Existing state is preserved unless restart handling changes it | The error propagates with contextual information. |

When both asset application and restart fail, the service combines both errors into one result. When only one fails, that error is returned directly. State-recording failures are logged rather than replacing the primary update result, because persistence problems should not hide the operational failure that caused them.

The update path also avoids publishing an assumed version. The main tool version is changed in memory and persisted only after the platform updater succeeds and the old binary can be cleared. Asset versions are persisted after each individual write. This makes publication reflect completed local changes rather than requested changes.

## Publication And Reconciliation

`publish_installed_agent_message` obtains the machine identifier from `AgentConfigurationService` and sends the identifier and version through `InstalledAgentMessagePublisher`. Missing machine configuration or publication failure is logged and does not undo a completed local update.

`publish_installed_versions` provides a reconciliation pass. It loads all installed tools, filters to `ToolRecordState::Installed`, and publishes the main tool version followed by every recorded asset version. Records still in `Installing` are intentionally excluded because their state indicates that installation is incomplete.

This publication model supports two paths:

1. **Event publication:** publish the tool or asset immediately after a successful update.
2. **Startup or reconciliation publication:** publish all complete installed records when requested.

```mermaid
flowchart TD
    Start["Publication Requested"] --> Load["Load Installed Tools"]
    Load --> Filter["Keep Installed Records"]
    Filter --> Tool["Publish Tool Version"]
    Tool --> Assets["Publish Each Asset Version"]
    Assets --> Complete["Reconciliation Complete"]
    Load -->|"Read Failure"| Log["Log And Stop Publication"]
```

## Platform-Specific Behavior

### Windows

Windows GUI applications are not supervised by the normal tool run manager in this workflow. After a successful update, or after a failed update when the GUI application is no longer running, the service attempts one fire-and-forget relaunch in the user session. It also registers GUI autorun and persists resolved launch arguments after a migration or update.

The special `openframe-chat` tool receives a `--background` argument when autorun or immediate relaunch is configured. If relaunch fails, the update is not rolled back; the service logs the failure and relies on autorun at the next user logon.

### macOS

Executable assets are stopped individually before replacement. A GUI application can be relaunched through the tool run manager after asset replacement. Installation-type migration is handled by the platform migration implementation, which may perform its own relaunch; the service avoids adding an unnecessary duplicate relaunch for a Standard-to-GUI transition.

### Other Platforms

The common path uses platform abstractions for executable replacement, installation migration, update execution, process stopping, and directory resolution. The service itself remains platform-neutral where possible, with compile-time branches only around platform-specific GUI behavior.

## Concurrency And Safety Boundaries

The caller supplies `ToolOpGuard` to `process_update_locked`, establishing that the update is already serialized against conflicting tool operations. The service also coordinates process safety locally:

- It downloads assets before stopping the tool.
- It stops the tool before replacing assets.
- It checks whether the old binary can be cleared after a main-tool update.
- It records incomplete work as `Installing` so later repair logic can identify it.
- It delegates process and filesystem safety to platform services rather than duplicating those mechanisms.

The service does not itself expose a lock acquisition API. Callers should use the client’s tool-operation coordination path before invoking the guarded entry point.

## Operational Guidance

When diagnosing an update, inspect the following in order:

1. The OS compatibility result and the selected current-OS download configuration.
2. Whether an installed-tool registry record exists.
3. Whether the record is `Installing` or the expected binary is missing.
4. The installed and requested tool and asset versions, including downgrade policy.
5. Asset download errors before investigating process shutdown.
6. Tool stop, binary replacement, asset write, and restart errors separately.
7. The final persisted record state and the corresponding installed-version publication.

A tool left in `Installing` is a deliberate recovery signal. It should not be manually changed to `Installed` until the executable, required assets, and applicable process state have been verified. A missing publication does not necessarily mean the local update failed because publication errors are logged independently after local persistence.

## Design Summary

Services Tool Agent Update is a transaction-like orchestration service with explicit recovery behavior rather than a single atomic filesystem transaction. It separates download, tool replacement, asset replacement, persistence, restart, and publication into observable stages. The separation allows it to preserve a running tool when downloads fail, repair interrupted installations, handle installation-type migrations, and communicate partial outcomes without claiming that incomplete work is complete.

The most important invariants are:

- Unsupported operating systems are rejected before mutation.
- Stale downgrade requests are ignored unless explicitly allowed.
- A successful version publication follows durable local state changes.
- A failed restart leaves a record that can be repaired later.
- Asset updates do not silently overwrite the executable classification recorded for an existing asset.
- Missing registry metadata is not guessed or reconstructed from a lean update message.
