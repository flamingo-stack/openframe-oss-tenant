# Tool Agent Update Service

The Tool Agent Update Service manages in-place updates and repairs for installed OpenFrame tool agents and their auxiliary assets. It runs inside the Rust OpenFrame client supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library, which this repository consumes at version `7.0.11`.

The service accepts a `ToolAgentUpdateMessage`, evaluates operating-system and version constraints, downloads the required binaries or assets, safely stops and restarts tools when necessary, persists the resulting installation state, and publishes installed-version notifications. It also repairs interrupted installations and missing binaries without treating a stale update message as permission to downgrade a newer installation.

The implementation is maintained in the [OpenFrame OSS Library source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_agent_update_service.rs).

## Responsibilities

The Tool Agent Update Service has five primary responsibilities:

- Validate that the requested tool release supports the current operating system.
- Compare target versions with the installed tool and asset records.
- Download and stage tool assets before changing a running tool.
- Apply same-type updates or installation-type migrations, including standard-to-GUI transitions.
- Persist installation state and publish the installed tool and asset versions.

The service is deliberately conservative around failures. A normal asset-download failure leaves the running tool untouched. A repair may complete the tool repair while deferring failed asset updates. A failed service restart or incomplete repair keeps the registry record in `Installing` so a later update can retry it.

## Position In The Client

The service is one part of the client-side tool lifecycle. The command or message listener supplies an update message and coordinates operation locking. The update service coordinates the download, persistence, process-control, platform-update, and notification layers.

```mermaid
flowchart LR
    UpdateMessage["Tool Agent Update Message"] --> UpdateService["Tool Agent Update Service"]
    UpdateService --> VersionGate["OS And Version Gates"]
    UpdateService --> Download["GitHub Download Service"]
    UpdateService --> Registry["Installed Tools Service"]
    UpdateService --> ProcessControl["Tool Kill Service And Tool Run Manager"]
    UpdateService --> PlatformUpdate["Platform Tool Updater"]
    UpdateService --> Files["Directory Manager And Binary Writer"]
    UpdateService --> Publisher["Installed Agent Message Publisher"]
    Registry --> Records["Installed Tool Records"]
    Publisher --> Nats["Client Messaging Transport"]
```

The service does not independently discover an update policy or select a release. Those decisions are represented by the incoming `ToolAgentUpdateMessage`, while local state and platform capabilities determine whether and how that request can be applied.

## Core Components

### ToolAgentUpdateService

`ToolAgentUpdateService` is a clonable service object containing the collaborators required for the complete update transaction:

- `GithubDownloadService` selects the current-OS download configuration and retrieves or extracts bytes.
- `InstalledToolsService` reads, saves, and changes the state of installed tool records.
- `ToolKillService` stops tools and assets and starts service-based tools again.
- `ToolRunManager` relaunches GUI applications on platforms where the run manager owns that lifecycle.
- `DirectoryManager` resolves executable, asset, and secured-directory paths and checks artifact presence.
- `AgentConfigurationService` supplies the machine identifier used for notifications.
- `InstalledAgentMessagePublisher` reports installed tool and asset versions.
- `ToolCommandParamsResolver` resolves command arguments and identifies missing command assets.

### new

`new` assembles the service and ensures the secured directory structure exists before returning. Directory initialization is treated as a construction invariant: failure is surfaced immediately through the existing error context and the constructor cannot return an unusable service.

### process_update_locked

`process_update_locked` is the public update entry point. It receives a `ToolAgentUpdateMessage` and a `ToolOpGuard`, which represents the caller's tool-operation lock.

Its first action is an operating-system gate. The requested download configurations are compared with the current OS version. If the current system is below the required version, the method logs the shortfall and returns `ToolChange::NotSupported` without touching the installed record or running process. Otherwise it delegates to the update workflow and returns `ToolChange::Done` when processing completes.

The lock guard is intentionally held for the duration of the operation so concurrent installation, update, uninstall, or repair work cannot modify the same tool simultaneously.

### publish_installed_versions

`publish_installed_versions` reads all installed tool records and publishes the tool version and every recorded asset version for records in the `Installed` state. It skips records in transitional states and logs a warning if the registry cannot be read.

This method is useful during startup or reconciliation. It restores the server-side view of installed versions without downloading or rewriting any artifact.

### process_update_locked Internal Workflow

The main processing path is implemented by private helpers used by `process_update_locked`:

- `process_update` loads the installed record, detects repairs, applies version policy, and decides whether a tool or asset update is required.
- `do_updates` orders asset downloads, tool replacement, asset writes, and restart handling.
- `do_tool_update` selects the current-OS configuration and runs either a migration or a same-type update.
- `fetch_asset` downloads and extracts an asset into an in-memory staged representation.
- `apply_asset` writes an executable or data asset, updates the installed record, and publishes its version.
- `set_record_state` performs best-effort state persistence for recovery decisions.

## Update Decision Model

The service distinguishes between a normal version update and a repair. A repair is required when either of these conditions is true:

- The installed record is already in `Installing`, indicating an interrupted installation or update.
- The registry record exists but the expected executable is missing from disk.

An update message for a tool with no installed registry record is not treated as an implicit installation request. The service logs that the record is orphaned and waits for a full tool-installation operation.

For version comparisons:

- Equal versions do not trigger a tool update.
- A newer target triggers an update.
- A target older than the installed version is rejected when `ALLOW_DOWNGRADE` is disabled.
- Non-semver versions fall back to string inequality and are applied without the semver downgrade ordering check.
- Repairs proceed even when the requested version would otherwise be considered a downgrade, because restoring a missing or interrupted installation takes precedence.

Assets are evaluated independently. An asset must include a version and non-empty download configurations to be eligible. Existing assets use the same downgrade policy as the parent tool; an unknown asset is treated as requiring installation.

```mermaid
flowchart TD
    Start["Receive Update Message"] --> OSCheck{"OS Supports Target?"}
    OSCheck -->|"No"| NotSupported["Return Not Supported"]
    OSCheck -->|"Yes"| RecordCheck{"Installed Record Exists?"}
    RecordCheck -->|"No"| Orphaned["Log And Await Installation"]
    RecordCheck -->|"Yes"| RepairCheck{"Installing State Or Missing Binary?"}
    RepairCheck -->|"Yes"| Repair["Force Repair Path"]
    RepairCheck -->|"No"| VersionCheck["Compare Tool And Asset Versions"]
    Repair --> VersionCheck
    VersionCheck --> WorkCheck{"Tool Or Asset Work Required?"}
    WorkCheck -->|"No"| Publish["Publish Existing Versions"]
    WorkCheck -->|"Yes"| Download["Download Required Assets"]
    Download --> Apply["Update Tool And Write Assets"]
    Apply --> Persist["Persist State And Publish Versions"]
```

## Update Transaction

### Asset Staging

Asset downloads occur before a running tool is stopped. Each eligible asset is resolved for the current OS, downloaded, extracted, and stored as a `FetchedAsset` containing:

- Asset identifier.
- Target version.
- Executable flag.
- Destination path.
- Downloaded bytes.

For a normal update, any asset-download failure aborts the operation before the tool is touched. For a repair, the service records the asset error, continues with the tool repair, and leaves the failed asset for a later retry.

### Tool Replacement

When the tool version must change, `do_tool_update` selects a current-OS `DownloadConfiguration` and creates `ToolUpdaterDeps` for the platform updater. It then checks whether the target installation type differs from the recorded installation type.

If a migration is required, the service first attempts to detect whether the target installation already exists despite stale metadata. If it does, the record is corrected. Otherwise, the migration is executed, the new installation metadata is saved, Windows GUI autorun is registered where applicable, and the installed version is published.

For a same-type update, the platform updater replaces the tool. The service then clears any aside binary left by a previous update. If a prior process still holds the executable, the recorded version is deliberately left unchanged even if a new binary exists on disk. This prevents the registry from claiming that a version is running when it has not successfully become active.

### Asset Replacement

When staged assets are available, the service:

1. Stops the installed tool.
2. Replaces executable assets through the platform binary writer.
3. Writes non-executable assets directly to their resolved paths.
4. Updates or appends the corresponding `InstalledAsset` record.
5. Saves the complete installed tool record after each successful asset.
6. Restarts service installations or relaunches supported GUI applications.

On macOS, executable assets are stopped individually before replacement. On service installations, a failed restart leaves the record in `Installing`. When a repair has restored the required command asset but another asset failed, the record may return to `Installed` so the repaired tool can run while the remaining asset is retried later.

```mermaid
sequenceDiagram
    participant Listener as Update Listener
    participant Service as Tool Agent Update Service
    participant Registry as Installed Tools Service
    participant Download as GitHub Download Service
    participant Process as Tool Kill Service
    participant Updater as Platform Tool Updater
    participant Publisher as Installed Agent Publisher

    Listener->>Service: process_update_locked(message, lock)
    Service->>Registry: Load installed tool record
    Service->>Download: Fetch target assets
    Download-->>Service: Staged asset bytes
    Service->>Updater: Apply tool update or migration
    Updater-->>Service: New installation metadata
    Service->>Registry: Save tool version and installation
    Service->>Process: Stop tool for asset writes
    Service->>Registry: Save each updated asset
    Service->>Process: Restart service or relaunch GUI app
    Service->>Publisher: Publish tool and asset versions
    Service-->>Listener: ToolChange Done or Not Supported
```

## Installation State And Recovery

The installed-tool record is the service's recovery contract. The important states are:

| State | Meaning During Update Processing |
| --- | --- |
| `Installed` | The tool and its recorded installation are considered usable. |
| `Installing` | An installation, repair, asset write, or restart is incomplete and should be eligible for repair. |

The service sets `Installing` before repairing a missing binary and when a service cannot be restarted. It promotes the record back to `Installed` after a successful repair. State persistence is best effort in the error paths: failures are logged because the original update error should remain visible to the caller.

The state flow is therefore intentionally retry-friendly:

```mermaid
stateDiagram-v2
    [*] --> Installed
    Installed --> Installing: Missing binary or interrupted record
    Installing --> Installed: Repair and required restart succeed
    Installed --> Installing: Service restart fails
    Installing --> Installing: Asset or migration remains incomplete
    Installing --> Installed: Repaired tool is usable and retryable asset remains
```

## Platform-Specific Behavior

### Installation Types

The service supports the installation variants represented by the installed tool model, including service and GUI-app installations. The selected download configuration determines the target installation type.

A type change is handled as a migration rather than as a direct binary replacement. This protects platform-specific layout, service registration, and application-bundle requirements. The migration path also updates persisted installation metadata before reporting the new version.

### Windows GUI Applications

Windows GUI applications are not supervised by the tool run manager in the same way as other tools. After a successful update, or after a failed update when the application is no longer running, the service attempts a one-time relaunch in the user session.

The service also registers autorun for Windows GUI applications after an update or migration. It resolves command arguments, adds a background flag for the OpenFrame chat tool, and persists the application configuration. Autorun registration failures are warnings and do not erase the successfully updated installation.

### macOS GUI Applications

When macOS GUI assets are replaced, the service can use the tool run manager to start the new application after asset writes. Executable assets are stopped individually before replacement to avoid file-lock failures.

### Service Installations

Service tools are stopped before asset writes and started afterward. A start failure is treated as a meaningful update failure because the new asset set is not operational. The record remains in `Installing` so a later repair can retry the restart.

## Version And Publication Semantics

The service publishes versions through `InstalledAgentMessagePublisher` using the machine identifier from `AgentConfigurationService`.

It publishes in three situations:

- After a successful tool update or installation-type migration.
- After each successful asset write.
- During `publish_installed_versions` for every installed record and its assets.

Publishing is best effort. Missing machine identity or message-publication failures are logged and do not roll back a completed filesystem or registry update. The publication identifier is the tool agent identifier for tools and the asset identifier for assets.

## Error Handling And Safety Properties

The implementation provides several safeguards for maintainers and operators:

- Unsupported operating systems are rejected before any local mutation.
- Unknown installed records are not self-healed from an incomplete update message.
- Staged assets prevent ordinary download failures from stopping a running tool.
- Downgrade protection rejects stale messages unless repair is needed or `ALLOW_DOWNGRADE` permits the change.
- A held `ToolOpGuard` serializes conflicting tool operations.
- Executable replacement uses platform-aware binary-writing logic.
- A binary held open by an old process does not cause the registry to report the new version prematurely.
- Failed service restarts preserve the `Installing` state for recovery.
- Notification failures do not invalidate a successful local update.

## Operational Observability

The service emits structured informational and warning logs for the major lifecycle points, including:

- OS-version shortfalls.
- Missing or orphaned registry records.
- Interrupted installations and missing binaries.
- Refused downgrades.
- Asset downloads and writes.
- Tool migrations and same-type updates.
- Stop and restart failures.
- Version-publication failures.
- Windows GUI autorun and relaunch failures.

The tool identifier, asset identifier, target version, filesystem path, service name, and process identifier are included where relevant. These logs allow operators to distinguish a rejected update, a deferred asset, a failed restart, and a notification-only failure.

## Dependencies And Integration Boundaries

The Tool Agent Update Service is implemented in the OpenFrame OSS Library and executed by this repository's OpenFrame client. Its principal runtime boundaries are:

| Boundary | Role |
| --- | --- |
| Update message model | Carries the tool identifier, target version, asset updates, and OS-specific download configurations. |
| Installed tool model | Stores installation type, executable path, tool version, asset versions, and record state. |
| GitHub download service | Resolves and retrieves release artifacts for the current OS. |
| Platform updater | Performs same-type replacement and installation-type migration. |
| Directory manager | Resolves secured, executable, and asset locations and checks artifact presence. |
| Process and service controls | Stop, start, and relaunch tools around file replacement. |
| Command parameter resolver | Resolves runtime arguments and identifies required command assets. |
| Installed-agent publisher | Reports versions back to the client messaging system. |

The published artifact relationship is external to this documentation file: OpenFrame OSS Tenant consumes `openframe_agent_lib` from OpenFrame OSS Library at the pinned version recorded in the repository ecosystem metadata. The source implementation linked above is therefore the authoritative reference for exact Rust signatures and platform-conditional compilation.

## Maintenance Guidance

Changes to this service should preserve the ordering between download, process interruption, file replacement, persistence, restart, and publication. In particular:

1. Do not stop a normally running tool before all ordinary asset downloads succeed.
2. Do not advance the recorded tool version until the new executable is no longer blocked by a prior process.
3. Keep incomplete service updates represented by `Installing`.
4. Preserve repair behavior even when the requested version is older than the recorded version.
5. Treat version publication as observable side effect, not as the source of truth for local installation state.
6. When adding a new installation type, update migration detection, platform update behavior, executable-path resolution, restart behavior, and state recovery together.

## Summary

The Tool Agent Update Service is the client-side transaction coordinator for tool-agent updates. It combines OS gating, version policy, repair detection, artifact staging, platform-aware replacement, process lifecycle control, durable registry updates, and version publication. Its design favors safe retries and truthful installed state: stale updates are rejected, interrupted installations remain visible, and a version is only recorded after the corresponding installation work can be considered complete.
