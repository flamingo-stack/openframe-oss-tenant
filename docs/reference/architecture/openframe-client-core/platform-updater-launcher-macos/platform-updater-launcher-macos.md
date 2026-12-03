# Platform Updater Launcher Macos

The Platform Updater Launcher Macos module starts the OpenFrame client update workflow on Macos. It materializes the shared Macos update script, makes it executable, renders a temporary `launchd` property-list job with update-specific parameters, and loads that job through `launchctl`.

The launcher is intentionally detached from the running client service. The update process therefore remains available after the service stops to replace the client binary, record update state, and support boot-marker or last-known-good handling defined by the generated updater job.

The implementation is supplied by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is used by this repository's OpenFrame client. The source is available in [the OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/updater_launcher/macos.rs).

## Responsibilities

The Platform Updater Launcher Macos module has one public operation:

- `launch_updater(params: UpdaterParams) -> Result<LaunchedUpdater>` asynchronously prepares and launches a one-shot `launchd` update job.

Its responsibilities are limited to launch preparation and hand-off:

1. Resolve and create the update staging directory.
2. Write the shared Macos update script into a unique staging file.
3. Set executable permissions on that script.
4. Remove a stale updater label from `launchctl` when possible.
5. Render and write the temporary updater property list.
6. Load the property list through `launchctl`.
7. Return a `LaunchedUpdater` whose `exit_watch` is absent because `launchd` owns the child job.

The module does not implement the binary swap itself. That work is performed by `UPDATE_SCRIPT_MACOS`, which is injected into the generated script, and by the `launchd` job described by `UPDATER_PLIST_TEMPLATE`.

## Architectural Position

The launcher sits between the client update service and the Macos process supervisor. The client update service supplies an `UpdaterParams` value, while the launcher supplies the operating-system-specific persistence mechanism needed to survive service shutdown.

```mermaid
flowchart LR
    UpdateService["OpenFrame Client Update Service"] -->|"UpdaterParams"| Launcher["Platform Updater Launcher Macos"]
    Launcher -->|"UPDATE_SCRIPT_MACOS"| Script["Staged Bash Updater"]
    Launcher -->|"UPDATER_PLIST_TEMPLATE"| Plist["Temporary launchd Property List"]
    Launcher -->|"launchctl load"| Launchd["launchd"]
    Launchd -->|"runs after client stop"| Script
    Script --> Binary["Target Client Binary"]
    Script --> State["Update State and Boot Marker Files"]
    Script --> Lkg["Last-Known-Good Data"]
```

The launcher belongs to the platform-specific updater-launcher family. Linux and Windows have separate launch operations, while the shared updater-launcher core defines `UpdaterParams` and `LaunchedUpdater`. The Macos implementation adds the `launchd` lifecycle behavior without changing the common update contract.

## Core Components

### `launch_updater`

`launch_updater` is an asynchronous Rust function that accepts `UpdaterParams` and returns an `anyhow::Result<LaunchedUpdater>`.

The function combines asynchronous file operations for the staging directory and script with synchronous operating-system calls for permissions, property-list creation, and `launchctl` execution. This reflects the function's two phases:

- **Preparation:** create files and render all runtime values.
- **Activation:** register the rendered job with `launchd`.

The returned `LaunchedUpdater` has `exit_watch: None`. The launcher does not retain a process handle or poll the updater. Once `launchctl load` succeeds, `launchd` owns the job and observes its lifecycle independently of the client service.

### `UpdaterParams`

`UpdaterParams` is consumed by the shared updater-launcher contract. This implementation reads the following fields while rendering the property list:

| Parameter | Purpose in the Macos launcher |
| --- | --- |
| `binary_path` | Path to the currently running or managed client binary. |
| `service_name` | Service identity inserted into the job configuration. |
| `target_exe` | Target executable path used by the update script. |
| `update_state_path` | Location used to persist update state. |
| `target_version` | Version being installed or validated. |
| `boot_marker_path` | Boot-attempt marker path used by update recovery. |
| `lkg_path` | Last-known-good path used by rollback or recovery logic. |
| `rollback_only` | Selects rollback-only behavior when rendered as `1` or `0`. |
| `transcript_path` | Location for updater execution transcript output. |

The launcher does not validate the semantic relationships between these paths. It passes the values into the template and delegates execution semantics to the generated update script and `launchd`.

### Shared Update Artifacts

Two shared artifacts provide the platform-specific job content:

- `UPDATE_SCRIPT_MACOS` supplies the Bash updater body.
- `UPDATER_PLIST_TEMPLATE` supplies the `launchd` job definition and placeholders.

The launcher replaces each recognized placeholder before writing the property list. It also injects `BOOT_MARKER_WAIT_SECS`, a shared boot-marker timeout constant, rather than accepting that timing value from the caller.

## Launch Sequence

```mermaid
sequenceDiagram
    participant Service as Update Service
    participant Launcher as Platform Updater Launcher Macos
    participant FS as Staging Filesystem
    participant LC as launchctl
    participant LD as launchd
    participant Script as Bash Updater

    Service->>Launcher: launch_updater(UpdaterParams)
    Launcher->>FS: Create update staging directory
    FS-->>Launcher: Directory ready
    Launcher->>FS: Write unique updater script
    Launcher->>FS: Set script mode to 0755
    Launcher->>LC: remove com.openframe.updater
    LC-->>Launcher: Ignore stale-job removal result
    Launcher->>FS: Render and write updater property list
    Launcher->>LC: load property list
    LC->>LD: Register one-shot updater job
    LD-->>LC: Job accepted
    LC-->>Launcher: Successful command status
    Launcher-->>Service: LaunchedUpdater with no exit watch
    Service->>Service: Stop or restart client service
    LD->>Script: Execute updater independently
```

The stale-job removal is best effort. The result of `launchctl remove com.openframe.updater` is deliberately ignored so a missing previous job does not prevent a new update from being prepared.

## Detailed Processing Flow

```mermaid
flowchart TD
    Start["Receive UpdaterParams"] --> Stage["Resolve Update Staging Directory"]
    Stage --> MakeDir["Create Directory If Missing"]
    MakeDir --> ScriptPath["Generate UUID-Based Script Path"]
    ScriptPath --> WriteScript["Write Macos Update Script"]
    WriteScript --> Executable["Set Permissions to 0755"]
    Executable --> RemoveOld["Best-Effort Remove Old launchd Label"]
    RemoveOld --> Render["Replace Template Placeholders"]
    Render --> WritePlist["Write Temporary Property List"]
    WritePlist --> Load["Run launchctl load"]
    Load --> Decision{{"Command Succeeded?"}}
    Decision -->|"Yes"| Return["Return LaunchedUpdater"]
    Decision -->|"No"| Error["Return Error With launchctl Stderr"]
    Return --> Detached["launchd Owns the Updater"]
```

### Staging Directory Preparation

The function calls `get_update_staging_directory` and creates the directory tree asynchronously with `tokio::fs::create_dir_all`. Failure is annotated as `Failed to create update staging directory`, giving callers and logs a stable operational context.

The script filename includes a newly generated UUID:

`openframe-updater-{uuid}.sh`

This avoids collisions between update attempts and prevents a new attempt from overwriting a script that may still be referenced by a previously loaded job.

### Script Materialization

The launcher writes `UPDATE_SCRIPT_MACOS` to the UUID-named path. It then reads the file metadata, changes the Unix mode to `0o755`, and applies the permissions. A script that cannot be made executable causes the launch operation to fail before the property list is loaded.

The implementation logs the resulting script path and the principal update values. These logs help operators correlate a `launchd` job with the binary, service, target executable, and state file involved in an update.

### Property-List Rendering

The property-list path is fixed within the staging directory as:

`com.openframe.updater.plist`

Before writing it, the launcher attempts to remove the same `launchd` label, `com.openframe.updater`. This handles leftovers from a failed or interrupted update. The removal output and status are not used to gate the new attempt.

The template receives paths and values through literal placeholder replacement. The replacements include:

- Script path
- Binary path
- Service label
- Target executable
- Update-state path
- Target version
- Boot-marker path
- Last-known-good path
- Boot-marker wait duration
- Rollback-only flag
- Transcript path

Because the template is rendered as text, the correctness of quoting and escaping is a property of `UPDATER_PLIST_TEMPLATE`. Callers should provide paths and values compatible with that template's expected format.

### Job Activation

The launcher invokes:

```bash
launchctl load /path/to/com.openframe.updater.plist
```

The exact path is supplied programmatically from the staging directory. If the command cannot be started, the function returns `Failed to load updater plist`. If the command starts but exits unsuccessfully, the function returns an error containing the command's standard error output.

A successful `launchctl load` means the job was accepted by `launchd`; it does not mean the update script has completed successfully. Completion, rollback, boot-marker processing, and transcript generation belong to the updater script and its configured paths.

## Error Handling

The function returns early for failures in these operations:

| Operation | Failure behavior |
| --- | --- |
| Create staging directory | Returns contextual filesystem error. |
| Write updater script | Returns contextual filesystem error. |
| Read or update script permissions | Returns filesystem or permission error. |
| Write updater property list | Returns contextual filesystem error. |
| Start `launchctl` | Returns contextual process-launch error. |
| Load property list | Returns an error containing `launchctl` standard error. |

The stale-job removal is the only intentionally non-fatal operation. Its failure is ignored because removal is cleanup, not activation.

## Lifecycle And Recovery Semantics

The central lifecycle guarantee is process independence. A normal client update often requires the existing service to stop before its executable can be replaced. If the updater were a child of that service, stopping the service could terminate the updater as well. By loading a temporary `launchd` job, the launcher transfers ownership to the operating-system supervisor first.

The rendered job receives recovery-related paths and values:

- The boot-marker path allows the update workflow to recognize whether the new binary completed a boot attempt.
- The last-known-good path supports recovery or rollback decisions.
- The update-state path records progress across process boundaries.
- The transcript path preserves updater diagnostics.
- The rollback-only flag lets the same script be used for a recovery-only invocation.

The launcher itself does not inspect or mutate these files. It only makes them available to the update process through the property-list configuration.

## Concurrency And Cleanup Considerations

The script filename is unique per invocation, but the property-list filename and `launchd` label are shared. This means the launcher is designed around one active OpenFrame updater job at a time:

- A new invocation removes the known shared job label before loading a replacement.
- The property list is overwritten in the staging directory.
- A previously staged UUID script may remain if an earlier attempt failed after writing it.
- Cleanup of old scripts and update artifacts is outside this launcher function.

Higher-level update coordination should prevent concurrent launches for the same client installation. The shared update-state and update-cleanup services are the appropriate places to coordinate completion and remove leftovers; the launcher should remain focused on creating and activating the operating-system job.

## Observability

The function emits informational log entries for:

- Start of the Macos Bash updater launch.
- Script path after it is written.
- Binary, service, target, and state values used for the update.
- Property-list path after it is created.
- Successful launch through `launchd`.

Failures from filesystem operations and `launchctl` are returned with context so the caller can record them through the client's normal logging and update-state paths. Since no exit watcher is returned, the launch log confirms hand-off only; it is not an indication that the update completed.

## Security And Reliability Notes

- The script is explicitly made executable, so the staging directory and its permissions are part of the updater's trust boundary.
- Runtime paths and identifiers are inserted into a property-list template. Template quoting must remain correct for paths containing spaces or other special characters.
- The fixed `launchd` label prevents arbitrary accumulation of duplicate jobs, but it also makes concurrent updates unsafe without higher-level serialization.
- The UUID-based script name reduces file-name collisions and makes individual update attempts distinguishable.
- The launcher uses `launchctl` rather than directly spawning the Bash script, ensuring the updater can outlive the client service.
- A successful hand-off must not be confused with successful update completion. Recovery state and boot markers must be checked by the surrounding update workflow.

## Integration Boundaries

The Platform Updater Launcher Macos module depends on the following library-provided boundaries:

| Boundary | Role |
| --- | --- |
| Updater-launcher core | Defines `UpdaterParams` and `LaunchedUpdater`, the cross-platform launch contract. |
| Update directories | Provides `get_update_staging_directory`. |
| Macos update scripts | Provides `UPDATE_SCRIPT_MACOS` and `UPDATER_PLIST_TEMPLATE`. |
| Tokio filesystem runtime | Performs asynchronous directory and script writes. |
| Unix permissions API | Applies executable mode `0755`. |
| `launchctl` and `launchd` | Registers and supervises the detached updater job. |
| UUID generation | Produces unique script filenames. |
| Tracing | Records launch and hand-off diagnostics. |

In this repository, the implementation is consumed transitively through the OpenFrame client supplied by the pinned `openframe_agent_lib` dependency from the OpenFrame OSS Library. The repository's dependency graph records the OpenFrame OSS Library at version `7.0.11` for the corresponding Maven integrations; the Rust client implementation shown here is sourced from the OpenFrame OSS Library commit linked above.

## Testing And Failure Scenarios

Tests or operational checks for this module should cover the observable boundaries rather than the internal string replacement alone:

1. The staging directory is created when absent.
2. The generated script has executable permissions.
3. The script filename is unique across launches.
4. Every required updater value is present in the rendered property list.
5. A stale updater label does not block a new launch.
6. Failure to write either staging file is reported with useful context.
7. Failure to start `launchctl` is returned.
8. A non-zero `launchctl load` result includes standard error.
9. A successful load returns no exit watcher and represents hand-off, not completion.
10. The generated job remains usable after the client service stops.

## Summary

Platform Updater Launcher Macos is the Macos hand-off layer for OpenFrame client self-updates. It converts shared update inputs into a temporary executable script and `launchd` property list, removes a stale updater label when possible, and asks `launchctl` to load the job. Its most important design property is lifecycle independence: `launchd` owns the update after activation, allowing the client service to stop while the updater performs replacement and recovery work.