# Platform Tool Updater Gui App

The Platform Tool Updater Gui App module implements the GUI-application update strategy used by the OpenFrame client. It downloads a release archive, stops the installed application, preserves the existing application bundle, installs the replacement under `/Applications`, optionally writes application preferences, and launches the updated application in the active console user's session.

The implementation is provided by the OpenFrame OSS Library and consumed by this repository through the `openframe_agent_lib` client artifact. The source file is [gui_app.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/gui_app.rs).

## Purpose And Scope

Platform Tool Updater Gui App is the macOS-oriented updater for tools represented by `Installation::GuiApp`. Its responsibilities are deliberately limited to update orchestration:

- Fetch the configured archive through the injected GitHub download service.
- Stop the running GUI application before replacing its bundle.
- Move the current `.app` bundle to a deterministic, hidden backup path.
- Extract the new archive into `/Applications`.
- Return the new GUI installation metadata while retaining the existing bundle identifier.
- Remove the backup after a successful update.
- Resolve and write launch preferences when a bundle identifier is available.
- Relaunch the updated application as the logged-in console user.
- Restore the previous bundle when the broader updater requests rollback.

The module does not select update versions, decide whether an update is required, or own the complete update transaction. Those decisions belong to the surrounding tool-updater orchestration represented by `ToolUpdater`, `ToolUpdaterDeps`, and `UpdateContext`.

## Architecture Overview

`GuiAppToolUpdater` is a small strategy object. It stores `ToolUpdaterDeps`, then implements the common updater lifecycle expected by the platform tool-updater core.

```mermaid
flowchart LR
    Core["Tool Updater Core"] --> Strategy["GuiAppToolUpdater"]
    Strategy --> Download["GitHub Download Service"]
    Strategy --> Kill["Tool Kill Service"]
    Strategy --> Directories["Directory Manager"]
    Strategy --> Resolver["Command Params Resolver"]
    Strategy --> Preferences["Preferences Writer"]
    Strategy --> Session["Console User And User Launcher"]
    Strategy --> FileSystem["Application Bundle File System"]
```

### Main Types

| Type | Responsibility |
| --- | --- |
| `GuiAppToolUpdater` | Holds injected dependencies and implements GUI-application update operations. |
| `ToolUpdaterDeps` | Supplies download, process-control, command-parameter, and related platform services. |
| `UpdateContext` | Carries transaction state between preparation, finalization, and rollback, including the optional backup path and restart requirement. |
| `InstalledTool` | Describes the existing tool, including its agent identifier, installation variant, launch arguments, and update metadata. |
| `DownloadConfiguration` | Describes the archive and target filename used during fetching and extraction. |
| `Installation::GuiApp` | Identifies the existing application executable path and optional bundle identifier. |

The constructor is intentionally simple:

```rust
pub fn new(deps: ToolUpdaterDeps) -> Self {
    Self { deps }
}
```

This keeps environmental operations replaceable for tests and allows the common updater to assemble the appropriate services.

## Update Lifecycle

The updater follows a five-stage lifecycle. The first four stages are the normal update path; rollback is an alternate recovery path when a later stage fails.

```mermaid
sequenceDiagram
    participant Orchestrator as "Tool Updater Core"
    participant Updater as "GuiAppToolUpdater"
    participant Download as "Download Service"
    participant Process as "Tool Kill Service"
    participant Disk as "Application File System"
    participant User as "Console User Session"
    Orchestrator->>Updater: fetch(tool, configuration)
    Updater->>Download: download_archive(configuration)
    Download-->>Updater: archive bytes
    Orchestrator->>Updater: prepare(tool)
    Updater->>Process: stop_installed_tool(tool, graceful=false)
    Process-->>Updater: stopped or error
    Updater->>Disk: move existing bundle to backup
    Disk-->>Updater: optional backup path
    Updater-->>Orchestrator: UpdateContext
    Orchestrator->>Updater: apply(tool, configuration, bytes)
    Updater->>Disk: extract archive into /Applications
    Disk-->>Updater: new application bundle
    Updater-->>Orchestrator: new GUI installation
    Orchestrator->>Updater: finalize(tool, context)
    Updater->>Disk: remove backup
    Updater->>User: launch updated app as console user
```

### Fetch

`fetch` delegates directly to `github_download_service.download_archive(config)`. It does not inspect the installed tool or transform the returned payload. The result is an in-memory `Bytes` value passed to the apply stage.

### Prepare

`prepare` performs the destructive-operation safeguards before installation:

1. Logs that preparation has started.
2. Stops the installed GUI process through `tool_kill_service.stop_installed_tool(tool, false)`.
3. Waits two seconds to give the process time to exit and release bundle files.
4. For `Installation::GuiApp`, resolves the enclosing application bundle from the executable path.
5. Moves that bundle aside when it exists.
6. Returns an `UpdateContext` with the backup path and `needs_restart: true`.

If the executable path does not resolve to an application bundle, the update proceeds without a backup and emits a warning. If the bundle is already absent but its backup exists, the backup is adopted as evidence of an interrupted update.

### Apply

`apply` requires the installed tool to have the `Installation::GuiApp` variant. If it receives another installation type, it fails rather than attempting an incompatible update.

The archive is extracted into `/Applications`. The expected resulting path is constructed from `config.target_file_name`. The operation fails if the expected application bundle is not present after extraction. On success, the method returns a new `Installation::GuiApp` containing:

- The new executable path under `/Applications`.
- The original bundle identifier, when one was configured.

Keeping the bundle identifier allows the updated application to retain its identity for preference storage and subsequent launches.

### Finalize

`finalize` completes the update and restarts the GUI application:

1. Deletes the old bundle backup when it still exists. Backup deletion failures are logged as warnings rather than returned as fatal errors.
2. Skips relaunch if the context says a restart is not needed.
3. Waits until `get_console_user()` returns a logged-in console user, polling every five seconds.
4. Resolves launch-argument placeholders through `command_params_resolver.process`.
5. Converts resolved arguments to preference key-value pairs and writes them for the bundle identifier.
6. Chooses launch arguments. Bundle-based applications normally receive no command-line arguments because their arguments are stored as preferences.
7. Adds `--background` for the OpenFrame Chat tool.
8. Launches the executable through `launch_as_user`.

Preference-writing and process-launch failures are logged, but the method returns success after attempting the operation. This behavior prevents a non-critical relaunch problem from obscuring the completed filesystem update.

### Rollback

`rollback` restores the previous application bundle when preparation produced a backup:

- If no backup exists, it logs that manual reinstallation may be required and returns without changing the filesystem.
- It resolves the old application bundle from the original executable path.
- It removes the replacement bundle if present.
- It renames the backup back to the original bundle location.

The rename is the commit point for restoration. A failure at that point is returned with contextual paths so the caller can report which recovery operation failed.

## Backup And Recovery Behavior

The backup path is derived from the original bundle filename. For a bundle named `Example.app`, the updater uses a sibling path named `.Example.app.update-backup`.

```mermaid
flowchart TD
    Start["Existing executable path"] --> Resolve["Resolve enclosing .app bundle"]
    Resolve --> Found{{"Bundle resolved?"}}
    Found -->|"No"| NoBackup["Continue without backup"]
    Found -->|"Yes"| Exists{{"Bundle exists?"}}
    Exists -->|"No"| BackupExists{{"Backup exists?"}}
    BackupExists -->|"Yes"| Adopt["Adopt interrupted-update backup"]
    BackupExists -->|"No"| NoBackup
    Exists -->|"Yes"| RemoveOld["Remove stale backup if present"]
    RemoveOld --> Move["Rename bundle to .update-backup"]
    Move --> Prepared["Return backup path"]
    Adopt --> Prepared
    NoBackup --> Prepared
```

This design supports two important cases:

- **Normal replacement:** the old bundle remains available until finalization removes it.
- **Interrupted update:** if the original bundle has already been moved and the process is retried, the existing backup can be reused instead of being discarded.

Rollback uses the inverse operation: remove the replacement bundle and rename the backup back to the original location.

## Dependency Responsibilities

The module coordinates several services rather than implementing their low-level behavior itself.

| Dependency Or Platform Function | Use In This Module |
| --- | --- |
| `github_download_service` | Downloads the update archive and extracts it into `/Applications`. |
| `tool_kill_service` | Stops the installed GUI application before replacement. |
| `DirectoryManager` | Resolves the `.app` bundle associated with an executable path. |
| `command_params_resolver` | Expands placeholders in stored tool launch arguments. |
| `args_to_pairs` and `write_preferences` | Converts launch arguments into application preferences and writes them by bundle identifier. |
| `get_console_user` | Finds the interactive user whose desktop session should own the relaunched application. |
| `launch_as_user` | Starts the updated application in that user's session. |
| Tokio filesystem and timer APIs | Perform asynchronous bundle moves, deletion, extraction checks, and wait intervals. |
| `tracing` | Records informational, warning, and error events with the tool agent identifier. |

## Data And State Transitions

The updater passes a small amount of state through the common lifecycle. The archive itself is not persisted by this module; the backup bundle is the durable recovery artifact during the transaction.

```mermaid
stateDiagram-v2
    [*] --> Downloaded
    Downloaded --> Prepared: "Process stopped and backup created"
    Prepared --> Applied: "Archive extracted and bundle verified"
    Applied --> Finalized: "Backup removed and app launch attempted"
    Prepared --> RolledBack: "Update fails after preparation"
    Applied --> RolledBack: "Later update step requests rollback"
    RolledBack --> [*]
    Finalized --> [*]
```

The important state fields are:

- `backup_path`: optional path to the previous application bundle.
- `needs_restart`: set to `true` by `prepare` for GUI applications.
- `executable_path`: updated by `apply` to point at the newly extracted application.
- `bundle_id`: retained from the previous installation for preference writes and application identity.

## Error Handling And Operational Signals

Errors that prevent a safe or complete update are returned with context. Examples include:

- Failure to stop the existing GUI application.
- Failure to move the old bundle to its backup path.
- Failure to extract the archive.
- Missing application bundle at the expected target path.
- An installation record that is not `Installation::GuiApp`.
- Failure to restore the backup during rollback.

Other failures are intentionally non-fatal and logged:

- Failure to delete the old backup during finalization.
- Failure to resolve command arguments, in which case the original arguments are used.
- Failure to write application preferences.
- Failure to launch the updated GUI application.

Log entries consistently include `tool_id`, making update and recovery events attributable to a specific tool agent. The implementation also distinguishes `warn` for recoverable degradation from `error` for a failed launch attempt.

## Platform Assumptions

The implementation has several explicit macOS assumptions:

- GUI application bundles are resolved as `.app` directories.
- New applications are extracted into `/Applications`.
- A console user may not be immediately available, so finalization waits and retries.
- Bundle identifiers are used as preference domains.
- GUI applications must be launched in the interactive user's session rather than only from the service context.

The presence of these assumptions means this strategy should be selected only for GUI-app installations whose archive layout and target platform match those expectations. Other installation forms require a different updater strategy.

## Concurrency And Safety Considerations

The updater stops the process before filesystem replacement and inserts a two-second settling delay. These steps reduce the chance that an active application still holds files when its bundle is moved or deleted.

The backup move is performed as a directory rename, which keeps the old bundle intact until finalization or rollback. Stale backups are removed before a new backup is created, while an existing backup is adopted when the original bundle is already missing. Callers should therefore treat `UpdateContext` as transaction state and must not discard it before finalization or rollback completes.

The module does not itself expose a lock or coordinate concurrent update requests. Concurrency control is expected from the surrounding tool-update orchestration and tool-operation services.

## Integration Contract

To integrate this strategy into the broader client:

1. Construct `ToolUpdaterDeps` with the download, process, directory, parameter, and session services.
2. Create the strategy with `GuiAppToolUpdater::new(deps)`.
3. Invoke the common updater lifecycle in order: `fetch`, `prepare`, `apply`, and `finalize`.
4. Preserve the returned `UpdateContext` while the update is in progress.
5. Invoke `rollback` with that context if a later stage requires recovery.
6. Persist the resulting `Installation::GuiApp` through the caller's installed-tool state management.

The strategy is asynchronous and uses `async_trait`, so callers must execute it within the client's asynchronous runtime.

## Summary

Platform Tool Updater Gui App is the filesystem-and-session adapter for replacing OpenFrame-managed macOS GUI applications. Its safety model is based on stopping the old process, moving the old bundle aside, validating the extracted replacement, and retaining enough transaction state to restore the previous bundle. Once the new bundle is verified, it removes the backup, writes resolved preferences, and launches the application as the interactive user.
