# Platform Tool Updater Migration Standard To Gui App

The Platform Tool Updater Migration Standard To Gui App module implements the OpenFrame client migration strategy for changing an installed tool from a standard executable installation to a GUI application installation. It is part of the `openframe_agent_lib` artifact in OpenFrame OSS Library and runs inside this repository's OpenFrame client.

The module is intentionally small: its public constructor creates a `ToolMigrator` implementation, while the migration lifecycle coordinates process shutdown, platform-specific replacement, and relaunch in the interactive user session.

Source implementation: [standard_to_gui_app.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/migration/standard_to_gui_app.rs)

## Purpose And Scope

The module handles one directional installation-type transition:

- **Source type:** `InstallationType::Standard`
- **Target type:** `InstallationType::GuiApp`
- **Primary entry point:** `StandardToGuiAppMigrator::new`
- **Lifecycle operations:** `prepare`, `migrate`, `finalize`, and `rollback`
- **Supported platforms:** macOS and Windows through compile-time platform selection

It does not decide whether migration is required. That decision belongs to the parent migration layer, which creates and invokes the appropriate migrator. It also does not own the general tool-update workflow, download policy, installed-tool persistence, or long-term process supervision.

## Architectural Position

The module sits between the generic tool updater and platform-specific installation facilities. The generic migration contract supplies the lifecycle, while `ToolUpdaterDeps` supplies the services needed to stop, download, write, resolve, and launch a tool.

```mermaid
flowchart LR
    ToolUpdater["Tool Updater"] --> MigrationFactory["Migration Factory"]
    MigrationFactory --> Migrator["Standard To Gui App Migrator"]
    Migrator --> KillService["Tool Kill Service"]
    Migrator --> DownloadService["GitHub Download Service"]
    Migrator --> DirectoryManager["Directory Manager"]
    Migrator --> ParamsResolver["Command Params Resolver"]
    Migrator --> UserSession["User Session Launcher"]
    Migrator --> Installation["GuiApp Installation Record"]
```

The concrete implementation is supplied by OpenFrame OSS Library rather than defined in this repository. At runtime, this repository consumes the library's `openframe_agent_lib` artifact and assembles it into the OpenFrame client service.

## Core Components

### Constructor

`StandardToGuiAppMigrator::new(deps: ToolUpdaterDeps) -> StandardToGuiAppMigrator` stores the dependency bundle used by every lifecycle stage. The constructor is the only component listed for this module because the remaining methods implement the `ToolMigrator` trait in the same source file.

### Installation Type Mapping

The implementation reports the migration direction through the trait methods:

| Method | Result | Meaning |
| --- | --- | --- |
| `from_type` | `InstallationType::Standard` | The existing installation is a conventional executable. |
| `to_type` | `InstallationType::GuiApp` | The replacement is represented as a GUI application installation. |

### Migration Context

`prepare` returns a `MigrationContext` containing:

- `old_cleaned: false`, indicating that the lifecycle has not marked the old installation as cleaned by the preparation phase.
- `needs_start: true`, requesting that finalization launch the migrated application.

The context is deliberately passed through the migration lifecycle so the generic updater can retain state between preparation, replacement, and finalization.

## Migration Lifecycle

The lifecycle is ordered to prevent the old process from holding the executable or its installation directory while replacement occurs.

```mermaid
flowchart TD
    Start["Migration Requested"] --> Prepare["Prepare"]
    Prepare --> Stop["Stop Existing Tool"]
    Stop --> Delay["Wait Two Seconds"]
    Delay --> Migrate["Migrate Platform Installation"]
    Migrate --> Record["Return GuiApp Installation"]
    Record --> Finalize["Finalize"]
    Finalize --> Launch["Launch In User Session"]
    Launch --> Complete["Migration Complete"]
    Migrate -->|"Failure"| Rollback["Log Reinstall Required"]
    Finalize -->|"Non-Fatal Launch Failure"| Complete
```

### Preparation

`prepare` performs three actions:

1. Reads the tool agent identifier from `InstalledTool`.
2. Calls `ToolKillService::stop_tool` asynchronously.
3. Waits two seconds before replacement.

The wait gives the stopped process and operating system time to release handles, sockets, and file locks. If stopping the tool fails, the error is returned and migration does not continue. A successful preparation always requests a later start through `needs_start: true`.

### Platform Migration

`migrate` logs the transition and delegates to a platform-specific implementation selected by Rust conditional compilation:

- macOS calls `migrate_macos`.
- Windows calls `migrate_windows`.

The returned `Installation` is always shaped as `Installation::GuiApp`, with an executable path and the optional configured bundle identifier.

### Finalization

`finalize` exits early when `needs_start` is false or when the returned installation is not a GUI application. Otherwise it dispatches to the platform-specific finalization routine.

Launch and preference errors are logged as warnings rather than returned as migration failures. This allows the installation replacement to remain successful even when an interactive user session is unavailable or the application cannot be started immediately.

### Rollback

`rollback` does not restore the previous standard executable. It emits a warning that the binary may be lost and that reinstalling the tool is required. This is an important operational characteristic: callers should treat rollback as notification and cleanup signaling, not as a reversible filesystem transaction.

## macOS Migration Path

The macOS path replaces a standard binary with an application bundle installed under `/Applications`.

```mermaid
sequenceDiagram
    participant Updater as Tool Updater
    participant Migrator as Standard To Gui App Migrator
    participant Files as macOS Filesystem
    participant GitHub as GitHub Download Service
    participant User as Console User

    Updater->>Migrator: prepare installed tool
    Migrator->>Files: stop and wait for old process
    Updater->>Migrator: migrate with download configuration
    Migrator->>Files: remove old standard binary
    Migrator->>GitHub: download and extract all to /Applications
    GitHub-->>Migrator: extracted application assets
    Migrator->>Files: resolve application executable path
    Migrator-->>Updater: GuiApp installation
    Updater->>Migrator: finalize installation
    Migrator->>Files: write bundle preferences when bundle ID exists
    Migrator->>User: launch application as console user
    User-->>Migrator: process handle or launch error
```

### macOS Replacement Steps

`migrate_macos` performs the following operations:

1. Resolves the old agent path through `DirectoryManager::get_agent_path`.
2. Removes the old standard binary when it exists. Removal errors are ignored at this point because the process was already asked to stop and the subsequent download operation remains authoritative.
3. Downloads and extracts all configured assets into `/Applications` through `GithubDownloadService::download_and_extract_all`.
4. Resolves the resulting executable path. If an application bundle can be found at the configured target path, that application path is retained. Otherwise, the implementation falls back to `Contents/MacOS/<tool_agent_id>` beneath the target path.
5. Returns `Installation::GuiApp` with the resolved path and `config.bundle_id`.

The download configuration supplies the target filename, bundle identifier, and platform-appropriate asset selection. The migrator itself does not invent a version or asset; it consumes the configuration selected by the surrounding update system.

### macOS Finalization

`finalize_macos` prepares and launches the new GUI application:

- If a bundle identifier exists, it resolves command arguments through `ToolCommandParamsResolver::process` and converts them into application preferences using the platform preferences writer.
- Preference-writing failures are logged and do not abort finalization.
- It obtains the active console user with `get_console_user`.
- If there is no console user, it logs a warning and leaves the application stopped.
- It launches the executable with `launch_as_user`.
- For the chat tool, a bundle-backed installation receives `--background` so it can start in the background. Other bundle-backed applications receive no launch arguments. Non-bundle installations retain the original command arguments.

## Windows Migration Path

The Windows path writes the replacement executable to the normal agent path and then starts it in the interactive user session.

```mermaid
flowchart TD
    WindowsStart["Windows Migration"] --> Resolve["Resolve Agent Path"]
    Resolve --> Download["Download And Write Binary"]
    Download --> GuiRecord["Create GuiApp Installation"]
    GuiRecord --> ResolveArgs["Resolve Command Arguments"]
    ResolveArgs --> ChatCheck{{"Is Chat Tool?"}}
    ChatCheck -->|"Yes"| Background["Append --background"]
    ChatCheck -->|"No"| ExistingArgs["Keep Resolved Arguments"]
    Background --> Launch["Launch In User Session"]
    ExistingArgs --> Launch
    Launch --> Result["Log PID Or Warning"]
```

### Windows Replacement Steps

`migrate_windows`:

1. Resolves the agent path through `DirectoryManager::get_agent_path`.
2. Calls `download_and_write_binary` with the dependency bundle, download configuration, destination path, and tool agent identifier.
3. Returns `Installation::GuiApp` using the written executable path and configured bundle identifier.

Although the resulting installation is classified as `GuiApp`, the Windows implementation uses a written executable path rather than a macOS-style application bundle. The installation type describes the intended runtime behavior and updater classification, not a platform-independent filesystem shape.

### Windows Finalization

`finalize_windows` resolves the original command arguments through `ToolCommandParamsResolver`. If argument resolution fails, it falls back to the arguments stored on `InstalledTool`.

For the chat tool, it appends `--background` so the application starts in the system tray. It then calls `launch_in_user_session`, allowing a service-hosted client to create a visible GUI process in the interactive session. Both a successful process identifier and a launch error are logged; launch failure is not propagated as a finalization error.

## Dependencies And Responsibilities

| Dependency | Responsibility In This Module |
| --- | --- |
| `ToolUpdaterDeps` | Aggregates platform and service dependencies for the migrator. |
| `ToolKillService` | Stops the existing standard installation before replacement. |
| `DirectoryManager` | Resolves the existing agent path and helps identify a macOS application bundle. |
| `GithubDownloadService` | Downloads and extracts macOS assets or, through the shared Windows helper, supplies the replacement binary. |
| `ToolCommandParamsResolver` | Resolves persisted command arguments before preference writing or relaunch. |
| Preferences writer | Converts resolved macOS arguments into bundle preferences. |
| User-session utilities | Find the interactive user and launch the GUI application outside the service session. |
| `InstalledTool` | Supplies the tool identifier, existing command arguments, and installation metadata. |
| `DownloadConfiguration` | Supplies target asset and bundle metadata for the replacement. |
| `Installation` | Carries the resulting executable path and optional bundle identifier to the updater. |
| `MigrationContext` | Carries lifecycle state from preparation to finalization. |

These dependencies belong to the broader OpenFrame client core. The module coordinates them but does not redefine their storage, networking, process-management, or user-session policies.

## Data And State Flow

```mermaid
flowchart LR
    InstalledTool["Installed Tool"] --> PrepareContext["Migration Context"]
    DownloadConfig["Download Configuration"] --> PlatformMigration["Platform Migration"]
    InstalledTool --> PlatformMigration
    PrepareContext --> PlatformMigration
    PlatformMigration --> NewInstallation["GuiApp Installation"]
    NewInstallation --> Finalization["Finalization"]
    InstalledTool --> Finalization
    Finalization --> UserProcess["Interactive User Process"]
```

The old tool record remains the source of the tool identifier and command-line arguments during the operation. The new `Installation` value represents the replacement result. Persistence of that result is owned by the surrounding tool updater and installed-tools services, not by this migrator.

## Error Handling And Operational Behavior

The module uses `anyhow::Result` for fallible lifecycle operations and `tracing` for structured diagnostics.

- **Preparation failure:** stopping the old tool fails, so the error propagates and replacement is not attempted.
- **Download or write failure:** platform migration fails and the caller can invoke rollback.
- **Old macOS binary removal failure:** ignored by the removal call, then logged only indirectly through later behavior if replacement cannot proceed.
- **Preference failure:** logged as a warning; the application can still be launched with its existing or resolved arguments.
- **No interactive macOS user:** logged as a warning; installation remains available for a later start.
- **Windows launch failure:** logged as a warning; the replacement binary has already been written.
- **Rollback:** logs that reinstall is required and returns success, so rollback itself does not repair the installation.

The distinction between replacement errors and launch warnings is intentional. Installing the new artifact is the core migration outcome; starting a GUI process depends on session availability and is therefore best effort.

## Platform And Build Constraints

The platform-specific helper methods are compiled only for their target operating systems. The public trait implementation remains shared, while filesystem and launch details are isolated behind `target_os = "macos"` and `windows` sections. This prevents macOS bundle APIs and Windows session-launch behavior from being required on unrelated platforms.

The source also allows the `bundle_id` parameter to remain unused on paths where only the macOS finalization routine consumes it. This reflects the difference between the two platform representations rather than an omitted migration field.

## Relationship To The Surrounding Tool Updater

The module is one strategy in the tool updater family:

- The migration coordinator determines whether an installed tool needs an installation-type change.
- The standard-to-GUI strategy implements the `Standard` to `GuiApp` transition.
- The tool updater owns the broader update and migration orchestration.
- Tool installation, tool killing, process supervision, and installed-tool persistence remain separate responsibilities.

For a complete end-to-end update, consult the surrounding tool updater, migration coordinator, standard updater, GUI application updater, and tool lifecycle services in the OpenFrame client core. Those module names are included in the supplied module tree, but no additional documentation links are added here because their documentation files were not generated or verified in this run.

## Summary

Platform Tool Updater Migration Standard To Gui App provides a controlled, platform-aware transition from a standard tool executable to a GUI application installation. It stops the old process, replaces the artifact using the configured platform path, returns a GUI installation record, and attempts to launch the replacement in the user's interactive session. macOS additionally handles application bundles and preferences, while Windows writes a replacement binary and starts it in the user session. The migration is only partially reversible: rollback records the need for reinstall rather than reconstructing the old binary.
