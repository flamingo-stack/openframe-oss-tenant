# Platform Tool Updater Migration Standard To Gui App

## Introduction

The Platform Tool Updater Migration Standard To Gui App module converts an installed tool from a standard, service-oriented installation into a graphical application installation. It is part of the OpenFrame client core and is implemented in the OpenFrame OSS Library consumed by the client application.

The module is intentionally small: its `new` constructor creates a migrator, while the `ToolMigrator` implementation defines the migration lifecycle. The lifecycle stops the existing tool, installs the GUI-capable artifact, describes the resulting installation, starts the application in the interactive user session, and reports when rollback cannot safely restore the previous binary.

The implementation is platform-aware:

- On macOS, it removes the old executable, extracts an application bundle into `/Applications`, resolves the executable or bundle path, writes application preferences when possible, and launches the application as the console user.
- On Windows, it downloads and writes the replacement executable at the agent path, then launches it in the user session so the graphical application is visible.
- Rollback is deliberately conservative. The migrator does not attempt to reconstruct the standard installation after the old binary has been removed; it reports that reinstallation is required.

## Source And Runtime Ownership

The implementation is defined in the OpenFrame OSS Library and runs as part of the OpenFrame client artifact consumed by this repository. The source file is [standard_to_gui_app.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/migration/standard_to_gui_app.rs).

The module is therefore a client-side migration strategy rather than a server endpoint. Server-side services select or deliver tool configuration, while the client-side updater performs the local filesystem, process, preference, and user-session operations.

## Position In The Tool Updater

The module is one strategy in the broader tool updater subsystem. The surrounding components supplied by the module tree provide the following responsibilities:

- The migration core defines `MigrationContext`, `ToolMigrator`, `create_migrator`, and `needs_migration`.
- The updater core coordinates `run_migration`, `run_update`, `UpdateContext`, and `ToolUpdaterDeps`.
- The standard updater handles ordinary standard installations.
- The GUI application updater handles ordinary GUI application installations.
- The service updater handles service-oriented installations.
- The GUI application model is represented by `Installation::GuiApp`.
- `InstalledTool` supplies the existing tool identity, command arguments, and installation state.
- `DownloadConfiguration` supplies the target artifact name, bundle identifier, and platform-specific download details.

The Platform Tool Updater Migration Standard To Gui App module supplies the transition between the standard and GUI application installation types. It does not decide whether a migration is required and does not own the general update orchestration.

## Architecture Overview

```mermaid
flowchart LR
    Coordinator["Tool Updater Coordinator"] --> Decision["Migration Decision"]
    Decision --> Migrator["Standard To Gui App Migrator"]
    Migrator --> Kill["Tool Kill Service"]
    Migrator --> Download["Download And Installation Services"]
    Migrator --> Paths["Directory Manager"]
    Migrator --> Params["Command Parameters Resolver"]
    Migrator --> Session["User Session Launcher"]
    Migrator --> Result["GUI App Installation"]
    Result --> Coordinator
```

### Main Types

| Type | Role |
| --- | --- |
| `StandardToGuiAppMigrator` | Concrete migration strategy holding `ToolUpdaterDeps`. |
| `ToolMigrator` | Lifecycle contract implemented by the strategy. |
| `ToolUpdaterDeps` | Collection of services used to stop tools, download artifacts, resolve paths, process arguments, and launch applications. |
| `InstalledTool` | Description of the currently installed tool, including `tool_agent_id` and `run_command_args`. |
| `DownloadConfiguration` | Description of the replacement artifact, including `target_file_name` and optional `bundle_id`. |
| `MigrationContext` | State carried from preparation through finalization, including `old_cleaned` and `needs_start`. |
| `Installation` | Resulting installation representation. This module produces `Installation::GuiApp`. |

## Migration Contract

The constructor is exposed as `new(deps: ToolUpdaterDeps) -> StandardToGuiAppMigrator`. It stores the dependency bundle without performing I/O. The actual work occurs through the `ToolMigrator` lifecycle:

1. `from_type` returns `InstallationType::Standard`.
2. `to_type` returns `InstallationType::GuiApp`.
3. `prepare` stops the old tool and waits briefly for process shutdown.
4. `migrate` performs the platform-specific replacement.
5. `finalize` starts the new GUI application when the context requires it.
6. `rollback` emits a warning because the old standard binary may no longer exist.

```mermaid
stateDiagram-v2
    [*] --> StandardInstalled
    StandardInstalled --> Prepared: prepare
    Prepared --> GuiAppInstalled: migrate
    GuiAppInstalled --> Running: finalize
    GuiAppInstalled --> ReinstallRequired: rollback
    Running --> [*]
    ReinstallRequired --> [*]
```

The implementation reports errors from preparation and migration through `anyhow::Result`. Finalization is more tolerant: preference-writing and launch failures are logged as warnings so that a completed artifact migration is not converted into a failed migration solely because the interactive session is unavailable.

## Preparation Phase

`prepare` performs three operations:

1. It records the tool identifier in an informational log entry.
2. It calls `tool_kill_service.stop_tool(tool_agent_id)` and propagates a failure if the existing process cannot be stopped.
3. It waits two seconds before returning a `MigrationContext` with `old_cleaned: false` and `needs_start: true`.

The delay provides a shutdown window before files are removed or replaced. The context does not claim that the old installation has been cleaned because the actual cleanup is platform-specific and occurs during `migrate`.

```mermaid
sequenceDiagram
    participant U as "Updater"
    participant M as "Migrator"
    participant K as "Tool Kill Service"
    participant T as "Existing Tool"
    U->>M: prepare(installed tool)
    M->>K: stop_tool(tool agent id)
    K->>T: request shutdown
    T-->>K: stopped or failed
    K-->>M: result
    M->>M: wait two seconds
    M-->>U: MigrationContext
```

## Migration Phase

The `migrate` method logs the transition and dispatches to a platform-specific helper. Both helpers return a new `Installation::GuiApp` containing an executable path and the optional bundle identifier from `DownloadConfiguration`.

### macOS Migration

The macOS path follows this sequence:

1. Resolve the existing standard executable with `DirectoryManager::get_agent_path`.
2. Remove the old file when it exists. Removal errors are ignored at this point, allowing the download operation to determine whether the installation can proceed.
3. Download and extract all configured assets into `/Applications` through `github_download_service.download_and_extract_all`.
4. Build a candidate path from `/Applications` and `target_file_name`.
5. Use `DirectoryManager::find_app_bundle_path` to determine whether the artifact resolves to an application bundle.
6. Return either the application path or the conventional `Contents/MacOS/<tool agent id>` executable path.

The resulting `Installation::GuiApp` retains `config.bundle_id`, if supplied. The bundle identifier is needed later for preference writing and is not used to infer the executable path.

```mermaid
flowchart TD
    StartMac["Start macOS Migration"] --> OldPath["Resolve Existing Agent Path"]
    OldPath --> Exists{"Old Binary Exists?"}
    Exists -->|"Yes"| Remove["Remove Old Standard Binary"]
    Exists -->|"No"| DownloadMac["Download And Extract Into Applications"]
    Remove --> DownloadMac
    DownloadMac --> Candidate["Build Application Candidate Path"]
    Candidate --> Bundle{"Application Bundle Found?"}
    Bundle -->|"Yes"| AppPath["Use Application Bundle Path"]
    Bundle -->|"No"| Executable["Use Contents/MacOS Executable Path"]
    AppPath --> GuiResult["Return GUI App Installation"]
    Executable --> GuiResult
```

### Windows Migration

The Windows path uses the shared `download_and_write_binary` operation:

1. Resolve the standard agent path with `DirectoryManager::get_agent_path`.
2. Download the configured artifact and write it to that path.
3. Return `Installation::GuiApp` with the written path and optional bundle identifier.

Unlike the macOS path, Windows does not extract an application bundle or remove a separate old file in this module. The shared binary-writing operation owns the replacement details.

## Finalization Phase

`finalize` first checks `ctx.needs_start`. If startup is not required, it returns without changing the new installation. It then pattern-matches the new installation and only proceeds for `Installation::GuiApp`.

Other installation variants are treated as no-ops. This protects the strategy from acting on an unexpected result and keeps startup behavior coupled to the installation type it created.

### macOS Finalization

The macOS finalization path has two independent responsibilities:

- Persist launch arguments as application preferences when a bundle identifier exists.
- Launch the application as the currently logged-in console user.

Before writing preferences, the migrator resolves command parameters through `command_params_resolver.process`. If resolution fails, it falls back to the original `run_command_args`. It converts the resolved arguments with `args_to_pairs` and calls the preferences writer. A preferences failure is logged as a warning and does not prevent the launch attempt.

The launch behavior is selected as follows:

- If there is no console user, the migrator logs a warning and returns successfully.
- For the chat tool with a bundle identifier, it passes `--background`.
- For another bundled application, it passes no command-line arguments.
- For an installation without a bundle identifier, it uses the original tool arguments.
- It calls `launch_as_user` with the resolved executable path and selected arguments.

A successful launch records the child process identifier. A launch failure is logged as a warning.

### Windows Finalization

The Windows finalization path resolves command parameters and falls back to the original arguments when resolution fails. For the chat tool, it appends `--background` so the application starts in the system tray. It then calls `launch_in_user_session`, which makes the GUI available in the interactive user session rather than only in the service context.

Both successful and failed launches are logged. Launch errors do not cause finalization to return an error.

```mermaid
flowchart TD
    Finalize["Finalize GUI App"] --> StartNeeded{"Startup Required?"}
    StartNeeded -->|"No"| Done["Return Successfully"]
    StartNeeded -->|"Yes"| Platform{"Target Platform"}
    Platform -->|"macOS"| Preferences["Write Bundle Preferences When Possible"]
    Preferences --> Console["Find Console User"]
    Console --> UserFound{"Console User Found?"}
    UserFound -->|"No"| WarnMac["Warn And Finish"]
    UserFound -->|"Yes"| LaunchMac["Launch As Console User"]
    Platform -->|"Windows"| ResolveArgs["Resolve Launch Arguments"]
    ResolveArgs --> Chat{"Chat Tool?"}
    Chat -->|"Yes"| Background["Append Background Flag"]
    Chat -->|"No"| LaunchWin["Launch In User Session"]
    Background --> LaunchWin
    LaunchMac --> Finish["Log Outcome And Finish"]
    WarnMac --> Finish
    LaunchWin --> Finish
    Done --> Finish
```

## Rollback Semantics

The `rollback` method does not restore the standard installation. It logs a warning stating that the binary may be lost and that reinstallation is required, then returns success.

This behavior is important operationally:

- A caller must not interpret a successful rollback result as proof that the old binary was restored.
- Recovery depends on the normal tool installation or update path, not on an inverse migration.
- Operators should preserve access to the configured artifact and verify the post-migration installation when a migration fails after cleanup.

## Inputs And Outputs

### Required Input State

The migrator expects:

- An `InstalledTool` with a stable `tool_agent_id`.
- Existing command arguments in `run_command_args` when the tool requires them.
- A `DownloadConfiguration` compatible with the current operating system.
- A fully populated `ToolUpdaterDeps` bundle, including process control, directory, download, argument-resolution, and user-session services.

### Produced Installation

The successful migration result is:

```rust
Installation::GuiApp {
    executable_path,
    bundle_id,
}
```

The `executable_path` is platform-dependent. The `bundle_id` is copied from the download configuration and may be absent.

### Side Effects

The migration can:

- Stop the existing tool process.
- Delete the old macOS standard executable.
- Download and extract files.
- Write or replace a Windows executable.
- Write macOS application preferences.
- Start a GUI application in a user session.
- Emit informational and warning logs.

## Dependency And Failure Boundaries

| Operation | Dependency | Failure behavior |
| --- | --- | --- |
| Stop old tool | Tool kill service | Propagates from `prepare`; migration does not continue. |
| macOS old-file removal | Tokio filesystem API | Individual removal errors are ignored. |
| Artifact download | GitHub download service or shared binary writer | Propagates and prevents a successful migration result. |
| Bundle discovery | Directory manager | Determines which executable path is returned. |
| Argument resolution | Command parameters resolver | Falls back to original arguments. |
| macOS preference writing | Preferences writer | Warning is logged; launch continues. |
| Console-user lookup | User-session service | Missing user logs a warning; finalization succeeds. |
| Application launch | macOS or Windows user-session launcher | Warning is logged; finalization succeeds. |
| Rollback | No restoration service | Warning states that reinstallation is required. |

This split makes artifact replacement strict while making interactive startup best-effort. A downloaded artifact must be valid enough to produce an installation, but the absence of an interactive session should not invalidate the filesystem migration.

## Observability

The module uses `tracing` with the tool identifier attached to migration messages. Important events include:

- Preparation of a standard-to-GUI migration.
- Removal of the old macOS binary.
- The macOS extraction destination.
- Completion and resolved executable path.
- Windows binary replacement.
- Finalization start.
- Preference-writing failures.
- Missing console user.
- Successful launch and process identifier.
- Launch failures.
- Rollback warnings.

The tool identifier is the primary correlation value. Consumers should combine these messages with the updater's broader update state and installed-tool records when diagnosing a failed migration.

## Platform And Configuration Considerations

- The macOS implementation assumes `/Applications` is the extraction destination.
- macOS bundle discovery may return either a bundle path or a conventional executable path. Consumers should use the returned `executable_path` rather than reconstructing it.
- A missing `bundle_id` is supported. In that case, macOS launch arguments remain command-line arguments instead of being written as application preferences.
- The chat tool receives a special `--background` launch flag on both supported platforms when it is started as a GUI application.
- The two-second preparation delay is part of the migration's process-shutdown behavior and should be considered when estimating migration duration.
- Platform-specific code is compiled conditionally. The macOS and Windows helper methods are not interchangeable.

## Testing And Verification Guidance

Tests for this module should focus on observable lifecycle behavior and dependency interactions:

1. Verify that `from_type` returns standard and `to_type` returns GUI application.
2. Verify that preparation stops the tool and returns a context requiring startup.
3. Verify that a stop failure prevents migration from proceeding.
4. On macOS, verify old-path removal, extraction into `/Applications`, bundle-path detection, and fallback executable-path construction.
5. On Windows, verify that the shared binary writer receives the resolved agent path.
6. Verify that the returned installation preserves the configured bundle identifier.
7. Verify that command-argument resolution falls back safely when it fails.
8. Verify that the chat tool receives `--background` during GUI startup.
9. Verify that preference and launch failures are logged without failing finalization.
10. Verify that rollback does not claim to restore the standard binary.

Because the implementation depends on platform APIs and process state, integration tests should run in platform-appropriate user-session environments. Unit tests can use dependency doubles for the kill service, download service, directory manager, preference writer, argument resolver, and session launcher.

## Operational Summary

The Platform Tool Updater Migration Standard To Gui App module is a one-way installation transition with a strict replacement phase and a best-effort startup phase. It protects the migration boundary by stopping the old tool before replacement, delegates artifact handling to shared services, preserves configuration metadata, and launches the resulting GUI application in the correct interactive context. When replacement cannot be reversed, the module makes that limitation explicit and directs recovery toward reinstallation rather than presenting an unsafe rollback as successful.
