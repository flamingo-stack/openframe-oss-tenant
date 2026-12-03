# Platform Tool Updater Migration Standard To Gui App

The Platform Tool Updater Migration Standard To Gui App module migrates an installed tool from the `Standard` installation model to the `GuiApp` model. It is implemented in the OpenFrame client core library and is executed by the client running in this repository.

The module coordinates four concerns:

- Stops the currently running tool before replacement.
- Installs the platform-appropriate GUI application or executable.
- Produces the new `Installation::GuiApp` record.
- Starts the migrated application in the interactive user session when the migration lifecycle requires it.

The implementation is platform-specific at the installation and finalization stages. macOS receives an application bundle under `/Applications`; Windows receives a replacement executable at the managed agent path. The source implementation is [standard_to_gui_app.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/migration/standard_to_gui_app.rs).

## Module Context

The module is a concrete migrator within the OpenFrame client core tool-updater subsystem. The surrounding migration layer selects a migrator based on the current and desired installation types, while the tool-updater core owns the broader update and migration workflow.

```mermaid
flowchart TD
    ToolUpdater["Tool Updater Core"] --> Migration["Migration Selector"]
    Migration --> StandardToGui["Standard To GuiApp Migrator"]
    StandardToGui --> ToolKill["Tool Kill Service"]
    StandardToGui --> Download["GitHub Download Service"]
    StandardToGui --> Directories["Directory Manager"]
    StandardToGui --> Params["Tool Command Params Resolver"]
    StandardToGui --> UserSession["Platform User Session"]
    StandardToGui --> Installation["Installation GuiApp Record"]
```

The migrator is constructed with `ToolUpdaterDeps`, which supplies the services it needs:

| Dependency | Role In This Migration |
| --- | --- |
| Tool Kill Service | Stops the existing tool before files are removed or replaced. |
| GitHub Download Service | Downloads and extracts macOS bundles. |
| Directory Manager | Resolves managed executable paths and detects macOS application bundles. |
| Tool Command Params Resolver | Resolves persisted command arguments before preferences are written or the GUI application is launched. |
| Platform User Session APIs | Finds the console user on macOS and launches the GUI application in the user session on macOS or Windows. |

## Responsibilities And Boundaries

### Responsibilities

The migrator implements the `ToolMigrator` contract for the transition:

- `from_type()` returns `InstallationType::Standard`.
- `to_type()` returns `InstallationType::GuiApp`.
- `prepare()` stops the old tool and returns migration state.
- `migrate()` installs the new platform representation.
- `finalize()` configures and starts the new GUI application when required.
- `rollback()` reports that a failed migration may require reinstallation.

### Boundaries

The module does not select whether a tool needs migration. That decision belongs to the surrounding migration module, whose `needs_migration` and `create_migrator` operations choose and construct migration strategies. It also does not own the complete update transaction, persistent installed-tool storage, or command delivery protocol. Those concerns remain in the wider client tool-updater and service layers.

## Migration Lifecycle

The lifecycle is deliberately split into preparation, installation, finalization, and rollback. This prevents the application from continuing to use the old installation while its representation is being changed.

```mermaid
sequenceDiagram
    participant Updater as Tool Updater
    participant Migrator as Standard To GuiApp Migrator
    participant Kill as Tool Kill Service
    participant Installer as Platform Installer
    participant Session as User Session
    Updater->>Migrator: prepare installed tool
    Migrator->>Kill: stop tool by agent ID
    Kill-->>Migrator: stopped or error
    Migrator-->>Updater: migration context
    Updater->>Migrator: migrate tool with download configuration
    Migrator->>Installer: replace or install GUI representation
    Installer-->>Migrator: GuiApp installation
    Updater->>Migrator: finalize installation
    Migrator->>Session: launch GUI application
    Session-->>Migrator: process ID or launch error
    Migrator-->>Updater: migration result
```

### Preparation

`prepare()` logs the transition, stops the tool through `tool_kill_service.stop_tool`, and waits two seconds before continuing. The delay gives the stopped process time to exit and release files or other resources.

It returns a `MigrationContext` with:

- `old_cleaned: false`, indicating that this migrator does not report the old installation as independently cleaned during preparation.
- `needs_start: true`, indicating that finalization should attempt to start the new GUI application.

The stop operation is fallible. If it fails, preparation returns the error and installation does not begin.

### Migration

`migrate()` dispatches to a target-specific implementation using compile-time platform configuration:

- macOS calls `migrate_macos`.
- Windows calls `migrate_windows`.

The resulting value is always an `Installation::GuiApp` containing an executable path and an optional bundle identifier.

### Finalization

`finalize()` exits early when the context says that a start is not needed. It then accepts only an `Installation::GuiApp`; any other installation variant is treated as a no-op rather than being forcefully reinterpreted.

On successful launch, the implementation logs the process identifier. A launch failure is logged as a warning and does not cause finalization itself to fail. This makes installation success distinct from user-session availability.

### Rollback

`rollback()` does not reconstruct the old standard installation. It emits a warning that the binary may be lost and that reinstallation is required. Callers should therefore treat rollback as a diagnostic and recovery signal, not as an automatic restoration mechanism.

## macOS Migration Path

The macOS path changes both the file layout and the launch model.

```mermaid
flowchart TD
    Start["Existing Standard Tool"] --> Stop["Stop Running Tool"]
    Stop --> Remove["Remove Old Managed Binary"]
    Remove --> Extract["Download And Extract Archive"]
    Extract --> Applications["Install Under Applications"]
    Applications --> Detect["Resolve App Bundle Or MacOS Executable"]
    Detect --> Record["Create GuiApp Installation"]
    Record --> Preferences["Write Bundle Preferences When Available"]
    Preferences --> Console["Find Console User"]
    Console --> Launch["Launch As Console User"]
```

### Removing The Standard Binary

The old path is obtained from `DirectoryManager::get_agent_path`. If the path exists, the file is removed asynchronously. Removal errors are intentionally ignored at this step, allowing the subsequent download and extraction to determine whether the migration can proceed.

### Installing The Application Bundle

The configured asset is downloaded and extracted into `/Applications` through `GithubDownloadService::download_and_extract_all`. The target filename comes from `DownloadConfiguration::target_file_name`.

The executable path is resolved in two ways:

1. If `DirectoryManager::find_app_bundle_path` recognizes the target as an application bundle, the application path is used.
2. Otherwise, the implementation falls back to `target/Contents/MacOS/{tool_agent_id}`.

The result is stored as `Installation::GuiApp` with the configured `bundle_id`, if one is present.

### Writing Preferences And Launching

During finalization, a bundle identifier enables preference persistence. The migrator resolves the tool's stored command arguments and converts them into preference key-value pairs with `args_to_pairs`. A preference-write failure is logged but does not abort the launch attempt.

The migrator then obtains the active console user. If no console user is available, it logs a warning and completes without launching. When a user is available, it launches the application with `launch_as_user`.

For the chat tool, a bundle-backed installation receives the `--background` argument so it starts in the background. Other bundle-backed applications receive no explicit arguments. If no bundle identifier is available, the original run arguments are retained.

## Windows Migration Path

Windows keeps the managed executable location but changes the installation classification to `GuiApp`.

```mermaid
flowchart TD
    Start["Existing Standard Tool"] --> Stop["Stop Running Tool"]
    Stop --> Path["Resolve Managed Agent Path"]
    Path --> Download["Download And Write Binary"]
    Download --> Record["Create GuiApp Installation"]
    Record --> Resolve["Resolve Command Arguments"]
    Resolve --> ChatCheck{{"Chat Tool?"}}
    ChatCheck -->|"Yes"| Background["Append Background Argument"]
    ChatCheck -->|"No"| Existing["Keep Resolved Arguments"]
    Background --> Launch["Launch In User Session"]
    Existing --> Launch
```

`migrate_windows` calls `download_and_write_binary` with the managed agent path and tool agent identifier. The resulting path becomes the `Installation::GuiApp::executable_path`, while `DownloadConfiguration::bundle_id` is retained if supplied.

During finalization, command arguments are resolved. For the chat tool, `--background` is appended so the GUI application starts in the system tray. The executable is then launched in the interactive user session through `launch_in_user_session`. A launch error is logged and does not fail the finalization operation.

## Data Contracts

### Installation

The migrator consumes and produces the installation model used by the client:

```rust
pub enum Installation {
    Standard {
        executable_path: Option<String>,
    },
    GuiApp {
        executable_path: String,
        bundle_id: Option<String>,
    },
    Service {
        service_name: String,
        executable_path: Option<String>,
    },
}
```

This module accepts an existing `InstalledTool` and emits only the `GuiApp` variant. The old installation's tool agent identifier remains the identity used to stop the process, resolve arguments, and report logs.

### Download Configuration

The installation behavior is driven by `DownloadConfiguration`, especially:

- `target_file_name`, which identifies the extracted target on macOS.
- `bundle_id`, which is retained in the new installation and used for macOS preferences.
- Platform and asset fields consumed by the download helpers.

The module does not independently validate the entire configuration. Download and write helpers are responsible for reporting invalid or unusable asset details.

### Migration Context

The context communicates state between lifecycle phases. In this implementation, preparation always requests a post-migration start and does not claim that old cleanup has completed. The wider migration coordinator can use this context when deciding how to sequence finalization and recovery.

## Error And Recovery Behavior

| Stage | Error Behavior | Operational Meaning |
| --- | --- | --- |
| Stop old tool | Propagates the error | The migration has not safely entered installation. |
| Remove macOS binary | Error is ignored | Continue toward replacement; later installation determines viability. |
| Download or extraction | Propagates the error | No valid new installation is returned. |
| Windows binary write | Propagates the error | The replacement could not be written. |
| macOS preference write | Warning only | The application may still launch with default or existing preferences. |
| Missing console user | Warning only | Installation can complete, but GUI startup is deferred or absent. |
| GUI launch failure | Warning only | The installation exists, but the application was not started. |
| Rollback | Warning only | Automatic restoration is unsupported; reinstall is required. |

The implementation therefore distinguishes asset replacement failures from interactive-session failures. A headless service context can complete the migration even when no user session is available, while operators should inspect warnings when the GUI application does not appear.

## Security And Process Considerations

- The old process is stopped before its binary or installation representation is replaced.
- macOS GUI applications are launched as the console user rather than from the service context, preserving user-session ownership and visibility.
- Windows GUI applications are launched in the user session so they can appear in the system tray or desktop session.
- Command arguments are passed through the command-parameter resolver before preference persistence and launch, allowing the client to use the effective tool configuration rather than raw stored placeholders.
- The module does not elevate privileges directly. Directory, file, and process permissions are delegated to the platform and tool-updater dependencies.

## Observability

The migrator emits structured tracing events containing the tool agent identifier. Important messages include:

- Preparing the Standard-to-GuiApp transition.
- Removing the old macOS standard binary.
- Installing or writing the replacement asset.
- Completing migration with the resolved executable path.
- Finalizing and launching the GUI application.
- Preference-write, user-session, and launch warnings.
- Rollback warnings that identify the need for reinstallation.

These events provide a lifecycle trail without exposing a separate migration status model in this module.

## Relationship To Neighboring Tool-Updater Components

The module participates in the following conceptual flow within the OpenFrame client core library:

```mermaid
flowchart LR
    Installed["Installed Tool"] --> Decide["Migration Decision"]
    Decide --> Migrator["Standard To GuiApp Migrator"]
    Migrator --> GuiInstallation["GuiApp Installation"]
    GuiInstallation --> RunManager["Tool Run Manager"]
    RunManager --> Running["Running GUI Tool"]
    Migrator -.-> StandardUpdater["Standard Tool Updater"]
    Migrator -.-> ServiceUpdater["Service Tool Updater"]
```

The standard, service, and GUI-app updater implementations represent alternative installation strategies. This module is specifically the transition strategy between the standard and GUI-app representations; it should not be treated as the general GUI-app update implementation.

## Platform Comparison

| Concern | macOS | Windows |
| --- | --- | --- |
| Replacement form | Extracted application bundle under `/Applications` | Binary written to the managed agent path |
| Executable resolution | Detect bundle, then fall back to `Contents/MacOS/{tool_agent_id}` | Use the managed agent path directly |
| Bundle identifier | Stored and optionally used to write preferences | Stored but not used for preference writing here |
| Launch mechanism | Launch as the console user | Launch in the user session |
| Chat startup behavior | Bundle launch receives `--background` | Executable launch receives `--background` |
| Missing user session | Warn and complete without launch | Launch helper reports a warning on failure |

## Maintenance Guidance

Changes to this module should preserve the following invariants:

1. Stop the existing tool before replacing its executable or installation representation.
2. Return `Installation::GuiApp` from both supported platform implementations.
3. Keep the tool agent identifier stable across stop, argument resolution, logging, and launch operations.
4. Treat user-session launch as a best-effort finalization step rather than silently converting installation failure into success.
5. Keep rollback behavior explicit because the current implementation cannot restore the old standard binary.
6. Preserve compile-time platform guards so platform-only APIs are not included in incompatible builds.

The authoritative implementation is maintained in the OpenFrame OSS Library file linked in the introduction. This repository consumes that client library artifact at the version documented by its build configuration and runs the migrator as part of its client service.
