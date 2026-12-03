# Tool Agent Update Service

The Tool Agent Update Service coordinates versioned updates and repairs for installed OpenFrame tools and their auxiliary assets. It runs in the Rust OpenFrame client supplied by the upstream `openframe_agent_lib` artifact, which this repository consumes through the OpenFrame OSS Library at version `7.0.11`.

The service accepts a `ToolAgentUpdateMessage`, validates that the target tool can run on the current operating system, downloads replacement artifacts, stops and restarts tools when required, persists the installed state, and publishes the versions that are now installed. It also repairs interrupted installations and missing binaries without treating a lean update message as a substitute for a missing installation record.

The implementation is maintained in the [OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_agent_update_service.rs).

## Module Scope

Tool Agent Update Service is a service-layer component of `openframe-client-core`. It is not an HTTP endpoint or a standalone process. The client constructs it during startup and invokes it as part of tool-command processing.

Its responsibilities are:

- Validate OS compatibility before changing a tool.
- Locate an installed tool by `tool_agent_id`.
- Detect interrupted installations and missing binaries.
- Compare tool and asset versions, including downgrade protection.
- Download tool assets before touching the running tool.
- Apply same-type updates or installation-type migrations.
- Stop and restart service tools and relaunch supported GUI applications.
- Persist registry state after successful or partially recoverable operations.
- Publish installed tool and asset versions to the backend.

The service deliberately delegates platform-specific work to the updater, directory, process, service, and user-session abstractions rather than implementing those operations itself.

## Position in the Client Architecture

The service sits between command/message handling and platform update execution. A command handler or another client service supplies an update message and an operation guard. The update service then coordinates downloads, local state, process control, file replacement, and reporting.

```mermaid
flowchart LR
    CommandListener["Command Listener"] --> UpdateService["Tool Agent Update Service"]
    UpdateMessage["Tool Agent Update Message"] --> UpdateService
    UpdateService --> VersionGate["OS and Version Gates"]
    UpdateService --> Registry["Installed Tools Service"]
    UpdateService --> Downloader["GitHub Download Service"]
    UpdateService --> Updater["Platform Tool Updater"]
    UpdateService --> ProcessControl["Tool Kill and Run Services"]
    UpdateService --> Files["Directory Manager and Binary Writer"]
    UpdateService --> Publisher["Installed Agent Publisher"]
    Registry --> LocalState["Installed Tool Registry"]
    Publisher --> Backend["Client Backend"]
```

## Construction and Dependencies

`ToolAgentUpdateService::new` receives the collaborators required to perform a complete update. It calls `DirectoryManager::ensure_directories` immediately and treats failure as a construction-time failure by unwrapping the result. This ensures the secured and update-related directory structure exists before update processing begins.

The service stores these collaborators:

| Dependency | Role in an update |
| --- | --- |
| `GithubDownloadService` | Selects the current-OS download configuration and downloads or extracts artifacts. |
| `InstalledToolsService` | Reads, saves, and changes the state of installed tool records. |
| `ToolKillService` | Stops tools and assets and starts service tools again. |
| `ToolRunManager` | Relaunches GUI applications on platforms where the run manager is applicable. |
| `DirectoryManager` | Resolves executable, asset, and update paths and checks artifact presence. |
| `AgentConfigurationService` | Supplies the machine identifier used for installed-version messages. |
| `InstalledAgentMessagePublisher` | Publishes tool and asset installation versions. |
| `ToolCommandParamsResolver` | Resolves command arguments and identifies missing command assets. |

The implementation also uses shared platform functions for current OS detection, installation-type migration, same-type updates, binary replacement, and clearing an aside binary. `ToolOpGuard` serializes the operation with other tool operations at the caller boundary.

## Update Processing Flow

`process_update_locked` is the public update entry point. It first evaluates the message's download configurations against the current OS version. If the target requires a newer OS, it returns `ToolChange::NotSupported` without modifying the installation. Otherwise it processes the update and returns `ToolChange::Done` when processing completes successfully.

```mermaid
flowchart TD
    Start["Receive Tool Agent Update Message"] --> OsGate{{"Current OS Supported?"}}
    OsGate -->|"No"| NotSupported["Return Not Supported"]
    OsGate -->|"Yes"| LoadRecord["Load Installed Tool Record"]
    LoadRecord --> RecordExists{{"Record Exists?"}}
    RecordExists -->|"No"| Skip["Log Orphaned Tool and Skip"]
    RecordExists -->|"Yes"| Inspect["Inspect State, Binary, and Versions"]
    Inspect --> Decide["Decide Repair, Tool Update, and Asset Updates"]
    Decide --> Nothing{{"Any Work Required?"}}
    Nothing -->|"No"| Publish["Publish Recorded Versions"]
    Nothing -->|"Yes"| Download["Download Required Assets"]
    Download --> ToolUpdate["Update or Migrate Tool"]
    ToolUpdate --> Assets["Stop Tool and Replace Assets"]
    Assets --> Restart["Restart or Relaunch When Required"]
    Restart --> Persist["Persist State and Publish Versions"]
```

### Installed Record and Repair Detection

The service loads the record with `InstalledToolsService::get_by_tool_agent_id`. If no record exists, it logs an orphaned-tool warning and returns successfully. This prevents a lean update message from creating an incomplete installation; a full tool-installation operation is required instead.

A record is treated as needing repair when either condition is true:

- Its state is `ToolRecordState::Installing`, which indicates an interrupted installation or update.
- Its expected executable is absent according to `DirectoryManager::tool_artifact_present`.

For a missing binary, the service changes the record to `Installing` before attempting repair. A repair can proceed even when the requested version is not newer, because restoring a usable installation takes precedence over normal version ordering.

### Version and Downgrade Decisions

Tool versions are compared with `compare_versions`. Unless `ALLOW_DOWNGRADE` is enabled, a message that targets an older installed version is ignored when no repair is needed. Invalid or non-semver values are compared as strings and can still trigger an update when they differ.

Assets are evaluated independently. An asset must have a version and at least one download configuration to be considered. Existing assets are updated only when their versions differ, subject to the same downgrade policy. An asset that is not present in the installed record is treated as needing an update.

If neither the tool nor any asset needs work, the service does not download or stop anything. It publishes the currently recorded tool and asset versions instead.

## Download, Update, and Asset Application

The update sequence is intentionally staged to reduce downtime:

1. Download all requested assets before changing the running tool.
2. Update or migrate the main tool when its version changed or repair requires it.
3. Stop the tool before writing assets.
4. Replace executable assets atomically through the binary writer, or write non-executable assets directly.
5. Restart service installations and relaunch GUI applications where applicable.
6. Save the updated installed-tool record and publish version messages.

```mermaid
sequenceDiagram
    participant Handler as Command Handler
    participant Service as Tool Agent Update Service
    participant Download as GitHub Download Service
    participant Registry as Installed Tools Service
    participant Process as Tool Kill Service
    participant Files as Platform Updater
    participant Publish as Installed Agent Publisher

    Handler->>Service: process_update_locked(message, guard)
    Service->>Registry: get_by_tool_agent_id(tool_agent_id)
    Service->>Download: download and extract each changed asset
    Service->>Files: run update or migration for the main tool
    Service->>Process: stop installed tool
    Service->>Files: replace or write asset files
    Service->>Process: restart service or relaunch GUI app
    Service->>Registry: save installed tool and asset versions
    Service->>Publish: publish installed versions
```

### Main Tool Update

`do_tool_update` selects a download configuration for the current OS. It constructs `ToolUpdaterDeps` and then chooses between migration and same-type update paths.

When the target installation type differs from the recorded type, `needs_migration` is checked first. The service can correct stale metadata if `detect_actual_installation` finds that the target installation already exists. Otherwise it calls `run_migration`, updates the record with the new installation and version, saves it, registers Windows GUI autorun when relevant, and publishes the new installed version.

For a same-type update, `run_update` performs the platform-specific replacement. The service then calls `clear_aside_binary`. If a pre-update process still holds the executable, the update fails while retaining the previously recorded version. This prevents the registry from claiming that a binary is active when the new binary is only present on disk and has not successfully replaced the running executable.

### Asset Download and Replacement

`fetch_asset` resolves the asset's current-OS configuration and downloads the extracted bytes before the tool is stopped. The executable flag comes from the existing installed asset when available, preserving previously recorded behavior; otherwise it uses the update message's flag.

`apply_asset` writes the asset to the path returned by `DirectoryManager::get_asset_path`:

- Executable assets use `binary_writer::replace_executable`.
- Non-executable assets use an asynchronous file write.
- On macOS, executable assets are stopped before replacement.
- The installed record is saved after each successful asset write.
- A version message is published for each updated asset.

If an asset download fails during an ordinary update, the running tool is not touched. During repair, a failed asset download does not prevent the main tool repair; the record remains eligible for later asset repair when needed.

## Process Control and Restart Behavior

The service treats process control differently for service installations and GUI applications:

- Service tools are stopped before asset writes and started again afterward. If the restart fails, the record is kept in `Installing` so a later repair can retry.
- macOS GUI applications can be relaunched through `ToolRunManager::run_new_tool` after asset updates.
- Windows GUI applications are not run-manager supervised. The service registers autorun settings and performs a one-time user-session relaunch after an update when possible.
- A failed update triggers a Windows GUI relaunch only when the application is not already running.
- The `openframe-chat` GUI receives a background launch argument when Windows autorun or user-session relaunch is configured.

The service does not blindly restart a failed operation. It preserves the distinction between an asset failure and a restart failure and combines both errors when both occur.

## State Management and Recovery

The installed tool record is the durable source of truth for the tool version, installation type, asset versions, and lifecycle state. State transitions include:

| Condition | State behavior |
| --- | --- |
| Interrupted installation or missing executable | Set to `Installing` before repair. |
| Successful repair | Set to `Installed`. |
| Successful tool or asset update | Save the updated record. |
| Service restart failure | Keep the record in `Installing`. |
| Repair asset failure with no missing command asset | Permit the repaired tool to return to `Installed`; the failed asset can be retried separately. |
| No update required | Leave the record unchanged and publish its versions. |

State-save failures are logged by `set_record_state` rather than returned from that helper. The main update and persistence operations still return errors when their required saves fail, allowing the caller to record an unsuccessful update.

## Installed-Version Publishing

`publish_installed_versions` reads all installed tools and publishes only records in `ToolRecordState::Installed`. It emits one message for the tool and one message for each recorded asset.

After an update, migration, or asset write, `publish_installed_agent_message` obtains the machine identifier from `AgentConfigurationService` and sends the identifier/version pair through `InstalledAgentMessagePublisher`. Publishing failures and missing machine identifiers are logged and do not undo a successful local update.

This separation is important: local installation state is persisted first, while backend reporting is best effort. A later invocation of `publish_installed_versions` can re-advertise installed versions after a transient publishing failure.

## Failure and Safety Boundaries

The service uses several safeguards to avoid corrupting a running installation:

- OS-incompatible updates are rejected before any file or registry change.
- Missing registry records are not synthesized from update messages.
- Asset downloads happen before the tool is stopped.
- Downgrades are refused unless explicitly allowed or repair is required.
- The recorded version is not advanced when the replacement executable cannot be cleared into place.
- Service restart failures leave the record in a repairable state.
- Each successful asset write is persisted independently.
- Publishing errors are logged without falsely reporting a local update failure.
- Tool operations are accepted with a `ToolOpGuard`, preventing conflicting tool operations from proceeding concurrently at the update boundary.

## Platform Behavior Matrix

| Concern | Windows | macOS | Other Unix-like platforms |
| --- | --- | --- | --- |
| Service restart | Uses `ToolKillService::start_service_tool`. | Uses the service restart path for service installations. | Uses the service restart path for service installations. |
| GUI relaunch | User-session relaunch after update, plus autorun registration. | Run-manager relaunch after asset updates. | No GUI-specific relaunch is shown in this service. |
| Executable asset replacement | Binary writer replacement. | Stops the asset first, then uses binary writer replacement. | Binary writer replacement. |
| Autorun registration | Applied to GUI installations. | Not performed by this Windows-specific helper. | Not performed by this Windows-specific helper. |

The exact platform operations are supplied by the upstream client library's platform modules. This module coordinates them and applies the update policy around them.

## Operational Observability

The service emits structured logs for the major decisions and transitions, including:

- Unsupported operating-system requirements.
- Orphaned, installing, or missing-binary records.
- Refused downgrades.
- Asset downloads and writes.
- Main-tool updates and installation migrations.
- Tool stop and restart activity.
- Version publication failures.
- GUI autorun and relaunch failures.

There is no local retry loop in this service. Retry behavior is achieved through persisted installation state and subsequent update or repair processing, especially when a service remains down or a record remains in `Installing`.

## Public API Summary

| Component | Purpose |
| --- | --- |
| `ToolAgentUpdateService::new` | Construct the coordinator and ensure required directories exist. |
| `ToolAgentUpdateService::process_update_locked` | Validate and process one update under a tool-operation guard. |
| `ToolAgentUpdateService::publish_installed_versions` | Re-publish versions for all installed tools and their assets. |
| `ToolAgentUpdateService::process_update_locked` result | Returns `ToolChange::Done`, `ToolChange::NotSupported`, or an update error. |

The internal helpers—`process_update`, `do_updates`, `do_tool_update`, `fetch_asset`, `apply_asset`, and publication helpers—define the sequencing and recovery behavior but are not exposed as the service's external API.

## Dependency and Delivery Context

In this repository, the implementation is consumed from the OpenFrame OSS Library through the `openframe_agent_lib` Cargo artifact at version `v0.0.5`, while the surrounding tenant ecosystem also pins the library's Maven modules at `7.0.11`. The service executes inside the client image rather than being deployed as a separate tenant service.

The client ultimately reports installed versions to the OpenFrame backend. The backend-facing message contract is represented locally by `ToolAgentUpdateMessage` and the installed-agent publisher, while download and platform behavior remain in the client library. This division lets the tenant deploy the client and its configuration while the reusable client core owns cross-platform update mechanics.

## Maintenance Guidance

When changing this service, preserve these invariants:

1. Do not stop a running tool before all ordinary asset downloads succeed.
2. Do not advance the recorded version until the replacement binary is confirmed usable.
3. Keep repairs possible by retaining `Installing` after incomplete service updates.
4. Treat tool and asset versions independently when evaluating work.
5. Keep publication best effort and avoid rolling back local state because reporting failed.
6. Keep Windows GUI autorun and one-time relaunch behavior aligned with resolved command arguments.
7. Route filesystem, process, migration, and platform-specific behavior through the existing collaborators.

These rules are the foundation for safe unattended updates across service tools, standard installations, and GUI applications.
