# Platform Tool Updater Gui App

## Overview

The Platform Tool Updater Gui App module updates installed macOS application bundles managed by the OpenFrame client. It implements the `ToolUpdater` lifecycle for tools represented as `Installation::GuiApp` values: fetch an archive, stop the running application, preserve the existing bundle, install the replacement under `/Applications`, restart it in the active console-user session, and restore the previous bundle if a later update stage fails.

The module is implemented by `GuiAppToolUpdater` in the upstream OpenFrame OSS Library. OpenFrame OSS Tenant runs this behavior through the client artifact assembled from that library. The implementation source is [gui_app.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/gui_app.rs).

## Responsibilities

Platform Tool Updater Gui App has five primary responsibilities:

1. **Fetch update archives** through the shared GitHub download service.
2. **Prepare the host** by stopping the installed application and moving its `.app` bundle to a temporary backup path.
3. **Apply the update** by extracting the downloaded archive into `/Applications` and validating the expected application path.
4. **Finalize the update** by deleting the backup, writing bundle preferences, and launching the updated application as the console user.
5. **Roll back safely** by removing the replacement bundle and restoring the preserved bundle when the update coordinator requests recovery.

The module does not decide whether a tool should be updated. That orchestration belongs to Platform Tool Updater Core and its concrete updater selection. Platform Tool Updater Gui App supplies the macOS GUI-application-specific implementation of the lifecycle.

## Position in the Update Architecture

The updater is constructed with `ToolUpdaterDeps`, which provides the shared services needed by the lifecycle. Its behavior is coordinated by the parent updater abstraction and selected for GUI application installations.

```mermaid
flowchart LR
    Core["Platform Tool Updater Core"] --> Gui["Platform Tool Updater Gui App"]
    Gui --> Download["GitHub Download Service"]
    Gui --> Kill["Tool Kill Service"]
    Gui --> Directory["Directory Manager"]
    Gui --> Resolver["Tool Command Params Resolver"]
    Gui --> Preferences["Preferences Writer"]
    Gui --> Session["User Session"]
    Gui --> Files["macOS Application Bundle"]
```

### Upstream And Runtime Context

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and is used by the OpenFrame client. The tenant repository publishes client-related artifacts, while this module itself is library code assembled into the client runtime. Its directly relevant neighboring modules are:

- **Platform Tool Updater Core**: defines `ToolUpdater`, `ToolUpdaterDeps`, and `UpdateContext`, and coordinates fetch, prepare, apply, finalize, and rollback.
- **Platform Tool Updater Standard**: handles non-GUI tool installation behavior and is a separate strategy.
- **Platform Tool Updater Service**: handles service-style tools and is a separate strategy.
- **Platform Tool Updater Migration**: handles migration between installation models, including standard-to-GUI-app migration.
- **Platform Directories**: locates application bundles from executable paths.
- **Tool Kill Service**: stops an installed tool before replacement.
- **GitHub Download Service**: downloads and extracts the tool archive.
- **Platform Preferences Writer**: converts command arguments into application preferences.
- **Platform User Session**: discovers the console user and launches the application in that user's session.

## Main Types And Constructors

### `GuiAppToolUpdater`

`GuiAppToolUpdater` owns a `ToolUpdaterDeps` value. The dependency bundle keeps platform operations outside the updater and allows the updater to share the client services used by other installation strategies.

### `GuiAppToolUpdater::new`

The constructor accepts `ToolUpdaterDeps` and stores it without additional validation. The resulting updater is ready to be selected by the parent tool-updater coordinator.

### `UpdateContext`

The module produces an `UpdateContext` during preparation. For GUI applications, the context records:

- `backup_path`: the path of the previous application bundle, when one was found and moved aside.
- `needs_restart`: always `true` for the current GUI-app preparation path.

The context is also used by finalization and rollback, so the backup remains the handoff point between the update stages.

## Update Lifecycle

The lifecycle follows the shared `ToolUpdater` contract. The normal path is fetch, prepare, apply, and finalize. Rollback uses the context created during preparation.

```mermaid
sequenceDiagram
    participant Coordinator as Update Coordinator
    participant Updater as GuiAppToolUpdater
    participant Download as GitHub Download Service
    participant Process as Tool Kill Service
    participant Files as Application Bundle
    participant Session as Console User Session

    Coordinator->>Updater: fetch(tool, configuration)
    Updater->>Download: download_archive(configuration)
    Download-->>Updater: archive bytes
    Coordinator->>Updater: prepare(tool)
    Updater->>Process: stop_installed_tool(tool, false)
    Process-->>Updater: stopped
    Updater->>Files: move existing bundle to backup
    Files-->>Updater: backup path or none
    Coordinator->>Updater: apply(tool, configuration, bytes)
    Updater->>Download: extract_archive(bytes, configuration, /Applications)
    Download-->>Updater: extraction complete
    Updater->>Files: verify expected application path
    Files-->>Updater: replacement exists
    Coordinator->>Updater: finalize(tool, context)
    Updater->>Files: remove old backup
    Updater->>Session: find console user
    Session-->>Updater: active user
    Updater->>Session: launch updated application as user
    Session-->>Updater: child process or launch error
```

## Fetching The Archive

`fetch` delegates directly to `github_download_service.download_archive(config)` and returns the resulting `Bytes` value. The updater does not inspect the archive, select a release, or perform extraction during this stage. Those concerns remain in the download service and the supplied `DownloadConfiguration`.

This separation allows the same update coordinator to obtain artifacts for different tool installation strategies while keeping archive handling consistent.

## Preparing The Existing Application

`prepare` performs the destructive and coordination-sensitive work required before installation.

### Stopping The Process

The updater calls `tool_kill_service.stop_installed_tool(tool, false)`. A failure is wrapped with the tool agent identifier so the update coordinator receives context about which GUI application could not be stopped. After a successful stop, the updater waits two seconds before manipulating the application bundle. The delay gives the process time to exit and release files that may still be held by the application.

### Resolving The Bundle

For an `Installation::GuiApp`, the updater passes the recorded `executable_path` to `DirectoryManager::find_app_bundle_path`. This accommodates executable paths located inside a macOS `.app` bundle rather than requiring the stored path itself to be the bundle root.

If no bundle can be resolved, the updater logs a warning and continues without a backup. This permits an update attempt to proceed, but it means rollback cannot restore the old application automatically.

### Backup Naming And Recovery

The backup path is derived from the bundle filename:

```text
/Applications/Example.app
/Applications/.Example.app.update-backup
```

The helper `backup_path_for` uses the bundle filename and falls back to `bundle` if no filename is available.

`move_bundle_aside` handles three cases:

| Situation | Behavior |
| --- | --- |
| Bundle exists and no backup exists | Renames the bundle to the backup path. |
| Bundle exists and an old backup exists | Removes the old backup, then renames the current bundle. |
| Bundle is absent but backup exists | Adopts the existing backup as the interrupted update's recovery copy. |
| Neither bundle nor backup exists | Continues without a backup. |

The move is a directory rename rather than a copy. This keeps the previous bundle available for recovery while avoiding an unnecessary full duplicate during preparation.

## Applying The Replacement

`apply` requires the installed tool to have an `Installation::GuiApp` value. If the installation type is different, it returns an error stating that a GUI-app installation was expected.

The replacement process is:

1. Read the existing `bundle_id` from the installation record.
2. Set the extraction destination to `/Applications`.
3. Call `github_download_service.extract_archive(fetched, config, &applications_dir)`.
4. Build the expected replacement path from `/Applications` and `config.target_file_name`.
5. Fail if the expected application bundle is absent.
6. Return a new `Installation::GuiApp` containing the new executable path and the original bundle identifier.

```mermaid
flowchart TD
    Start["Fetched archive"] --> Type{"Installation is GuiApp?"}
    Type -->|"No"| TypeError["Return installation type error"]
    Type -->|"Yes"| Extract["Extract archive into /Applications"]
    Extract --> Exists{"Expected app path exists?"}
    Exists -->|"No"| PathError["Return missing bundle error"]
    Exists -->|"Yes"| Result["Return updated GuiApp installation"]
```

The method validates presence at the expected path, but it does not validate the archive's internal signature, bundle identifier, code signature, or version. Those checks, if required, must be provided by the download, installation, or higher-level update layers.

## Finalizing The Update

`finalize` removes the old bundle and restarts the application when requested.

### Removing The Backup

When `backup_path` exists and still points to a directory, the updater attempts to remove it recursively. A removal failure is logged as a warning and does not fail finalization. This favors completing the user-visible update while preserving diagnostic information about cleanup.

If `needs_restart` is false, finalization ends after cleanup. The current preparation path always sets it to true, but the conditional keeps the implementation compatible with contexts created by other orchestration paths.

### Waiting For A Console User

The updater repeatedly calls `get_console_user()` until a user is available. When no console user is present, it waits five seconds before trying again. This is important for service-started clients that may complete an update before an interactive macOS session has been established.

The loop has no timeout. Consequently, an update can remain in finalization while the machine has no console user. Operational monitoring should treat this as a pending restart condition rather than as a completed update.

### Writing Application Preferences

If the installation has a `bundle_id`, the updater:

1. Resolves placeholders in `tool.run_command_args` with `command_params_resolver.process`.
2. Falls back to the original arguments if resolution fails.
3. Converts the arguments to key-value pairs with `args_to_pairs`.
4. Writes the pairs using `write_preferences(bundle_id, prefs)`.

Preference-writing failures are warnings and do not prevent the application from launching. This allows the update to complete even when a preference store is temporarily unavailable, but the application may start without the intended runtime configuration.

### Launching The Updated Application

The launch arguments depend on whether a bundle identifier is present:

- With a bundle identifier, arguments are normally delivered through preferences, so the process receives no command-line arguments.
- For the tool identified by `CHAT_TOOL_AGENT_ID`, the updater passes `--background` so the chat application starts in its background mode.
- Without a bundle identifier, the original `tool.run_command_args` are passed directly.

The process is launched with `launch_as_user(executable_path, launch_args, &user)`. A successful launch is logged with the child process identifier. A launch failure is logged at error level but is not returned as a finalization error.

```mermaid
flowchart LR
    User["Console User"] --> Resolve["Resolve Command Arguments"]
    Resolve --> Pair["Convert Arguments To Preferences"]
    Pair --> Write["Write Bundle Preferences"]
    Write --> Launch["Launch Updated App As User"]
    User --> Launch
    Launch --> Running["Updated GUI App Process"]
```

## Rollback Behavior

`rollback` restores the previous bundle when the update coordinator reports a failure after preparation.

The method requires a `backup_path`. If no backup was created, it logs a warning and returns successfully with instructions implicit in the message that the user must reinstall from the server.

When a backup exists, rollback:

1. Resolves the original bundle from the stored executable path.
2. Removes the replacement bundle if it exists.
3. Renames the backup back to the original bundle location.
4. Logs the restored bundle path.

```mermaid
flowchart TD
    Failure["Update failure"] --> Backup{"Backup path available?"}
    Backup -->|"No"| Manual["Log manual reinstall warning"]
    Backup -->|"Yes"| Resolve["Resolve original app bundle"]
    Resolve --> Remove["Remove replacement bundle"]
    Remove --> Restore["Rename backup to original bundle"]
    Restore --> Complete["Previous version restored"]
```

Rollback does not relaunch the restored application. Restart or process recovery is left to the broader tool-update orchestration and service layer.

## Failure And Recovery Semantics

| Stage | Failure | Handling |
| --- | --- | --- |
| Fetch | Archive download fails | Returned to the coordinator. |
| Prepare | Existing process cannot stop | Returned with tool-specific context. |
| Prepare | Bundle cannot be located | Warning; update continues without automatic backup. |
| Prepare | Bundle rename fails | Returned and update preparation stops. |
| Apply | Installation type is not GUI app | Returned immediately. |
| Apply | Extraction fails | Returned with installation context. |
| Apply | Expected bundle is missing | Returned as an installation validation failure. |
| Finalize | Backup removal fails | Warning; finalization continues. |
| Finalize | Preference resolution fails | Warning; original arguments are used. |
| Finalize | Preference writing fails | Warning; launch continues. |
| Finalize | GUI launch fails | Error logged; method still completes successfully. |
| Rollback | No backup exists | Warning; method returns without restoration. |
| Rollback | Bundle resolution or restore fails | Returned to the coordinator. |

This distinction is intentional: failures that threaten safe replacement are propagated, while cleanup and launch problems are logged so they do not falsely convert an otherwise installed update into a failed transaction.

## Data And State Invariants

The implementation relies on these invariants:

- `apply` is only valid for `Installation::GuiApp` records.
- The replacement archive is extracted into `/Applications`.
- `config.target_file_name` determines the expected application directory name.
- `bundle_id` is retained across the update so preferences can be written for the same application identity.
- `backup_path` is the only automatic rollback source.
- `needs_restart` is true for prepared GUI-app updates.
- A console user must exist before the updated application is launched.
- Preference-writing and process-launch failures are observable through logs but do not necessarily fail finalization.

## Security And Platform Considerations

Platform Tool Updater Gui App performs privileged filesystem operations under `/Applications`, including directory renames, recursive deletion, and archive extraction. The caller must therefore run with permissions sufficient to modify the installation location.

The updater also launches the application as the interactive console user rather than as the service account. This prevents a GUI process from being attached to the wrong session and keeps user-facing application state associated with the logged-in user.

The source code does not show explicit archive-content validation or code-signature verification. Deployments that require those controls should enforce them in the download or installation pipeline before treating the update as trusted.

## Observability

The module uses structured tracing with `tool_id` fields on its operational messages. Important events include:

- GUI update preparation and process stopping.
- Missing bundle detection and backup adoption.
- Backup creation and cleanup.
- Archive extraction and expected-path validation.
- Preference-resolution and preference-writing warnings.
- Console-user discovery and process launch.
- Rollback restoration.

The `tool_agent_id` is the primary correlation value for following one tool update through the logs.

## Testing Boundary

The source file declares a test module at `gui_app_tests.rs`, but the provided component listing contains only the production file and does not include the test implementation. The production behavior therefore establishes the documented contract, while the concrete test cases should be consulted in the upstream library when validating edge cases such as interrupted backups, missing console users, and rollback after partial extraction.

## Summary

Platform Tool Updater Gui App is the macOS GUI-application strategy within the OpenFrame client update system. It combines process coordination, atomic bundle movement, archive extraction, user-session launch, preference propagation, and rollback support. Its most important safety property is the temporary `.update-backup` bundle: when preparation succeeds and the update later fails, the previous application can be restored without downloading it again. The strategy deliberately treats cleanup, preference persistence, and launch as recoverable operational concerns while propagating failures that could leave installation state ambiguous.
