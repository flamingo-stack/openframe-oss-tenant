# Platform Tool Updater Gui App

The Platform Tool Updater Gui App module implements the GUI-application strategy used by the OpenFrame client when updating an installed graphical tool. It coordinates archive retrieval, process shutdown, application-bundle backup, installation into the macOS applications directory, preference persistence, user-session launch, cleanup, and rollback.

The implementation is provided by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is run by this repository's OpenFrame client. The source file is [gui_app.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/gui_app.rs).

## Module Scope

The module contains two public construction and implementation elements:

- `GuiAppToolUpdater` stores the update dependencies supplied by the tool-updater core.
- `GuiAppToolUpdater::new` creates an updater from `ToolUpdaterDeps`.

The updater implements the `ToolUpdater` lifecycle used by the Platform Tool Updater Core. Its lifecycle operations are asynchronous and are designed to preserve the previous `.app` bundle until the replacement has been installed successfully.

## Responsibilities

Platform Tool Updater Gui App is responsible for the following operations:

1. Fetching a GUI application's archive through the shared GitHub download service.
2. Stopping the currently installed GUI process before changing its bundle.
3. Moving the existing application bundle to a hidden update-backup path when possible.
4. Extracting the replacement archive into `/Applications`.
5. Verifying that the expected application bundle exists after extraction.
6. Returning the replacement `Installation::GuiApp` metadata while preserving the existing bundle identifier.
7. Removing the old bundle after a successful update.
8. Waiting for an interactive console user and launching the updated application in that user's session.
9. Restoring the backup bundle when the update pipeline requests rollback.

The implementation does not itself select an update strategy, persist the complete installed-tool record, or orchestrate the overall update transaction. Those concerns belong to the Platform Tool Updater Core and the services that provide its dependencies.

## Architecture Overview

```mermaid
flowchart LR
    Core["Platform Tool Updater Core"] --> Factory["GuiAppToolUpdater::new"]
    Factory --> Updater["GuiAppToolUpdater"]
    Updater --> Download["GitHub Download Service"]
    Updater --> Kill["Tool Kill Service"]
    Updater --> Directories["Directory Manager"]
    Updater --> Resolver["Tool Command Params Resolver"]
    Updater --> Preferences["Preferences Writer"]
    Updater --> Session["Console User and User Session"]
    Updater --> Files["Application Bundle Files"]
```

`GuiAppToolUpdater` is a coordinator rather than an independent application manager. The updater receives `ToolUpdaterDeps`, delegates platform and service operations to those dependencies, and reports errors with tool-specific context.

## Update Lifecycle

The updater participates in the standard fetch, prepare, apply, finalize, and rollback lifecycle.

```mermaid
flowchart TD
    Start["Update Requested"] --> Fetch["Fetch Archive"]
    Fetch --> Prepare["Prepare Existing GUI App"]
    Prepare --> Stop["Stop Installed Process"]
    Stop --> Backup["Move App Bundle Aside"]
    Backup --> Apply["Extract Replacement"]
    Apply --> Verify["Verify Expected App Bundle"]
    Verify --> Finalize["Finalize Update"]
    Finalize --> Cleanup["Remove Backup Bundle"]
    Cleanup --> User["Wait for Console User"]
    User --> Preferences["Write Resolved Preferences"]
    Preferences --> Launch["Launch Updated App"]
    Verify -.->|"Failure"| Rollback["Rollback"]
    Finalize -.->|"Failure"| Rollback
    Rollback --> Restore["Restore Backup Bundle"]
```

### Fetching the Archive

`fetch` ignores the installed tool metadata for the download operation and delegates to `github_download_service.download_archive(config)`. The supplied `DownloadConfiguration` determines the archive and platform-specific download details. The returned archive is held as `Bytes` for the apply phase.

### Preparing the Existing Application

`prepare` performs the destructive part of the pre-installation phase in a controlled order:

1. It logs that the GUI application update is starting.
2. It asks `tool_kill_service.stop_installed_tool(tool, false)` to stop the installed process.
3. It waits two seconds to give the process time to exit and release bundle files.
4. For a `GuiApp` installation, it resolves the application bundle from the recorded executable path.
5. It moves the bundle to a sibling backup path when the bundle exists.
6. It returns an `UpdateContext` containing the backup path and `needs_restart: true`.

A non-GUI installation passed to `prepare` does not produce a bundle backup, but the updater still returns a restart-required context. The normal caller should select this implementation only for GUI applications.

## Backup Handling

The private `backup_path_for` helper derives a backup path from the bundle filename. For a bundle named `Example.app`, the resulting path is `.Example.app.update-backup` in the same parent directory.

`move_bundle_aside` handles three states:

- If no `.app` bundle can be resolved from the executable path, it logs a warning and continues without a backup.
- If the bundle is absent but a previous backup exists, it adopts that interrupted-update backup.
- If the bundle exists, it removes any stale backup and renames the current bundle into the backup path.

The rename preserves the old bundle for rollback without copying its contents. Because the operation is a filesystem rename, failure to move the bundle aborts preparation with contextual error information.

## Applying the Replacement

`apply` requires the installed record to contain `Installation::GuiApp`. If the installation type is different, it returns an error rather than installing a GUI archive against an incompatible record.

The replacement process is:

1. Read the existing GUI application's `bundle_id`.
2. Use `/Applications` as the extraction directory.
3. Call `github_download_service.extract_archive(fetched, config, applications_dir)`.
4. Resolve the expected application path from `config.target_file_name`.
5. Fail if the expected path does not exist.
6. Return a new `Installation::GuiApp` containing the replacement executable path and the original bundle identifier.

The method does not infer a new bundle identifier from the extracted application. Keeping the existing identifier preserves the identity used for preference storage and application management.

## Finalizing the Update

`finalize` first removes the old bundle stored in `UpdateContext::backup_path`. Failure to remove that backup is logged as a warning and does not prevent the remaining finalization steps.

When `needs_restart` is false, finalization ends after cleanup. The current implementation normally sets this flag to true during preparation, so a successful GUI application update proceeds to relaunch.

### Preference Resolution

Before launch, the updater waits until `get_console_user()` returns a user. It polls every five seconds when no console user is available. This prevents a GUI application from being launched into an unavailable or incorrect session.

When the installed record has a bundle identifier:

1. The command arguments are passed through `command_params_resolver.process` to resolve placeholders such as `${client.serverUrl}`.
2. If resolution fails, the original arguments are used and a warning is logged.
3. `args_to_pairs` converts the arguments into preference key-value pairs.
4. `preferences_writer::write` stores those pairs for the bundle identifier.

Preference-write failures are warnings rather than fatal finalization errors. This allows the updated application to be launched even when preference persistence is unavailable.

### Launching the Updated Application

The updated application is launched with `launch_as_user` under the detected console user:

- Bundle-identified applications receive no command-line arguments because their arguments have been written to preferences.
- The tool identified by `CHAT_TOOL_AGENT_ID` receives `--background` so the chat application starts in background mode.
- Applications without a bundle identifier receive the original `run_command_args`.

A launch failure is logged with the tool identifier, but it is not returned as an error from `finalize`. The update can therefore be considered installed even if relaunch requires later intervention.

## Rollback Behavior

`rollback` restores the previous application bundle when a backup was created.

```mermaid
flowchart TD
    Request["Rollback Requested"] --> BackupCheck{{"Backup Available?"}}
    BackupCheck -->|"No"| Warn["Warn That Reinstallation Is Needed"]
    BackupCheck -->|"Yes"| Resolve["Resolve Current App Bundle"]
    Resolve --> Remove["Remove Replacement Bundle"]
    Remove --> Restore["Rename Backup Into Original Location"]
    Restore --> Complete["Previous Bundle Restored"]
```

The method resolves the current bundle path from the original executable path, removes the replacement bundle if it exists, and renames the backup back into its original location. If no backup was taken, rollback logs a warning explaining that the user should reinstall from the server and returns successfully. If the original bundle path cannot be resolved or the restore rename fails, rollback returns an error.

## Component Interactions

```mermaid
sequenceDiagram
    participant Core as "Tool Updater Core"
    participant Gui as "GUI App Updater"
    participant Kill as "Tool Kill Service"
    participant Download as "GitHub Download Service"
    participant FS as "Application Filesystem"
    participant User as "Console User Session"
    Core->>Gui: "fetch configuration"
    Gui->>Download: "download archive"
    Download-->>Gui: "archive bytes"
    Core->>Gui: "prepare installed tool"
    Gui->>Kill: "stop installed GUI tool"
    Gui->>FS: "rename bundle to update backup"
    Core->>Gui: "apply archive"
    Gui->>Download: "extract archive into /Applications"
    Download-->>Gui: "extraction result"
    Gui->>FS: "verify target application path"
    Core->>Gui: "finalize update"
    Gui->>FS: "remove old backup"
    Gui->>User: "wait for console user"
    Gui->>User: "launch updated application"
```

## Error And Recovery Semantics

The module uses `anyhow::Context` to attach operation-specific information to failures, including the tool identifier and relevant filesystem paths. The principal failure boundaries are:

- Failure to stop the existing process: preparation fails.
- Failure to rename the old bundle: preparation fails.
- Failure to extract the archive: apply fails.
- Missing extracted target bundle: apply fails.
- Incompatible installation type: apply, finalize, or rollback fails.
- Missing bundle path during rollback: rollback fails.
- Failed restore rename: rollback fails.

Several operational issues are intentionally non-fatal:

- No resolvable bundle during preparation results in an update without a backup.
- Failure to remove the old backup during finalization is logged.
- Failure to resolve command placeholders falls back to the original arguments.
- Failure to write preferences is logged.
- Failure to launch the updated GUI application is logged.

These choices separate installation integrity from best-effort cleanup and relaunch behavior.

## Data And State Transitions

The updater transforms the installed-tool state through filesystem and metadata transitions:

```mermaid
flowchart LR
    Existing["Installed GuiApp"] --> Stopped["Process Stopped"]
    Stopped --> BackedUp["Old Bundle Backed Up"]
    BackedUp --> Installed["New Bundle In /Applications"]
    Installed --> Recorded["New GuiApp Installation Returned"]
    Recorded --> Running["Updated App Launched"]
    BackedUp -.->|"Rollback"| Existing
```

The `UpdateContext` is the handoff object between preparation and later lifecycle stages. Its relevant values are:

- `backup_path`: the optional path of the previous application bundle.
- `needs_restart`: whether finalization should relaunch the GUI application.

The returned `Installation::GuiApp` updates the executable path while preserving the bundle identifier. The broader tool updater is responsible for committing that returned installation to the installed-tool record.

## Operational Considerations

- The hard-coded `/Applications` destination means this strategy is tailored to macOS application bundles.
- The updater expects the archive configuration's `target_file_name` to match the extracted application directory name.
- A two-second post-stop delay reduces the chance that an exiting GUI process still holds files when the bundle is moved.
- Backup adoption supports recovery after an interrupted update where the original bundle was already moved aside.
- The updater does not validate application signing, bundle contents, or executable compatibility in this component.
- Preference and launch behavior depends on the console-user and platform preference facilities supplied by the OpenFrame client.

## Related Core Concepts

The implementation is part of the `openframe-client-core` module tree and collaborates most closely with these sibling responsibilities:

- Platform Tool Updater Core: selects the updater strategy and controls the update lifecycle.
- Platform Tool Updater Standard: provides the non-GUI update strategy.
- Platform Tool Updater Service: provides the service-oriented update strategy.
- Platform Tool Updater Migration: handles migration decisions before an update.
- Tool Kill Service: stops running installed tools before replacement.
- Tool Run Manager: coordinates tool execution and restart behavior around updates.
- Installed Tools Service: persists installed-tool metadata after the lifecycle completes.

These responsibilities are described here by role only because their documentation files are not part of this generation request.

## Source And Ownership

The implementation source is maintained in the OpenFrame OSS Library rather than in this repository. This repository consumes the library's `openframe_agent_lib` artifact at version `v0.0.5` according to the repository ecosystem metadata. The source reference is the pinned commit linked at the top of this document.
