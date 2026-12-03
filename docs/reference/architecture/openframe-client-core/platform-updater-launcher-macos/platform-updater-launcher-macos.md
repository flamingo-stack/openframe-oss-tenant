# Platform Updater Launcher Macos

The Platform Updater Launcher Macos module starts the OpenFrame client self-update workflow on macOS. It prepares an executable shell updater in the update staging directory, renders a temporary `launchd` property-list job with update-specific parameters, and loads that job through `launchctl`.

The launcher deliberately hands ownership of the update process to `launchd`. This allows the updater to continue after the OpenFrame client service stops while the current binary is replaced. The implementation is provided by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is consumed at runtime by the client in OpenFrame OSS Tenant.

Source implementation: [macos.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/updater_launcher/macos.rs)

## Purpose and Scope

Platform Updater Launcher Macos contains one public operation:

- `launch_updater(params: UpdaterParams) -> Result<LaunchedUpdater>` — stages and launches a one-shot macOS update job.

The module is an operating-system adapter. It does not implement the update algorithm itself, calculate the update package, or directly replace the client binary. Instead, it connects the platform-neutral updater contract to macOS process supervision:

1. Obtain the platform update staging directory.
2. Write the macOS updater script supplied by the update-script module.
3. Make the script executable.
4. Render a temporary `launchd` property list from the updater parameters.
5. Remove a stale updater label if one remains from a failed attempt.
6. Load the property list with `launchctl`.
7. Return a launcher result whose exit watcher is intentionally absent.

## Position in the Updater Architecture

Platform Updater Launcher Macos is the macOS implementation behind the platform updater launcher abstraction. The caller supplies an `UpdaterParams` value and receives a `LaunchedUpdater` value defined by the updater-launcher core. The platform-specific implementation supplies the process-launching mechanism; the shared updater script and state paths retain the update semantics.

```mermaid
flowchart LR
    UpdateService["Client update service"] --> LauncherCore["Updater launcher core"]
    LauncherCore --> MacosLauncher["Platform Updater Launcher Macos"]
    MacosLauncher --> Staging["Update staging directory"]
    MacosLauncher --> Script["macOS updater script"]
    MacosLauncher --> Plist["Temporary launchd plist"]
    Plist --> Launchctl["launchctl"]
    Launchctl --> Job["One-shot updater job"]
    Job --> State["Update state and boot markers"]
```

The implementation belongs to the OpenFrame client portion of the system rather than to the Java services. The service-side components may request or coordinate a client update, but this module is responsible for the local macOS handoff that must survive client shutdown.

## Core Components

### `launch_updater`

`launch_updater` is asynchronous because it creates the staging directory and writes the updater script with Tokio file-system operations. Process-control operations are performed with `std::process::Command` because `launchctl` is a short-lived control command and the launched update job must outlive the current client process.

The function logs the launch intent, prepares two temporary files, invokes `launchctl`, and returns only after the job has been accepted by `launchd`.

### `UpdaterParams`

`UpdaterParams` is imported from the platform updater launcher core. The implementation consumes these fields while rendering the property list:

| Parameter | Role in the macOS handoff |
| --- | --- |
| `binary_path` | Path to the currently running client binary or binary involved in the update. |
| `service_name` | Service label used by the update script and rendered as the service label. |
| `target_exe` | Target executable path that the update script operates on. |
| `update_state_path` | Persistent update-state file used to record progress and recovery information. |
| `target_version` | Version that the updater is attempting to install. |
| `boot_marker_path` | Boot marker used to determine whether the updated client started successfully. |
| `lkg_path` | Last-known-good path used by update recovery or rollback. |
| `rollback_only` | Selects rollback-only behavior when set. It is encoded as `1` or `0`. |
| `transcript_path` | Path for the updater transcript. |

The function does not validate the semantic correctness of these values itself. It substitutes their path or string representations into the property-list template and delegates execution behavior to the generated script.

### `LaunchedUpdater`

`LaunchedUpdater` is imported from the platform updater launcher core. On successful macOS launch, the function returns:

```rust
LaunchedUpdater { exit_watch: None }
```

This reflects the ownership boundary: once `launchctl load` succeeds, `launchd` owns the job. The current process does not monitor the updater's exit status directly. The update state, boot marker, last-known-good path, and transcript provide the durable signals needed by later startup and recovery logic.

## Launch Sequence

```mermaid
sequenceDiagram
    participant Caller as Update caller
    participant Launcher as Platform Updater Launcher Macos
    participant FS as Staging filesystem
    participant LC as launchctl
    participant Job as launchd updater job

    Caller->>Launcher: launch_updater(UpdaterParams)
    Launcher->>FS: Create update staging directory
    FS-->>Launcher: Directory ready
    Launcher->>FS: Write unique updater shell script
    Launcher->>FS: Set script permissions to executable
    Launcher->>LC: Remove stale com.openframe.updater job
    LC-->>Launcher: Removal result is ignored
    Launcher->>FS: Render and write temporary plist
    Launcher->>LC: Load temporary plist
    LC->>Job: Register one-shot updater job
    Job-->>LC: Job accepted
    LC-->>Launcher: Successful load status
    Launcher-->>Caller: LaunchedUpdater with no exit watch
```

## Detailed Processing Flow

### 1. Resolve and Create Staging Storage

The launcher calls `get_update_staging_directory` and creates that directory recursively. Failure to create the directory is returned with the context `Failed to create update staging directory`.

The staging directory is the common location for both generated launch artifacts:

- A uniquely named script: `openframe-updater-{UUID}.sh`.
- A fixed temporary property list: `com.openframe.updater.plist`.

The UUID prevents the script filename from colliding with another attempt. The property-list filename is fixed because the launch label is fixed and stale-job cleanup uses that label.

### 2. Write and Authorize the Script

The launcher writes the `UPDATE_SCRIPT_MACOS` template to the generated script path. It then reads the file metadata, changes the Unix mode to `0o755`, and writes the permissions back.

The executable bit is required because the property-list job launches the script as a program. Script write failures and permission failures terminate the launch before any `launchctl` job is loaded.

### 3. Remove a Stale Job

Before creating the new job, the launcher executes:

```bash
launchctl remove com.openframe.updater
```

The command output and status are intentionally ignored. Removal is cleanup rather than a prerequisite: there may be no existing job, and an inability to remove a stale job is not reported at this stage. The subsequent load operation remains the authoritative launch check.

### 4. Render the Temporary Property List

The `UPDATER_PLIST_TEMPLATE` is rendered by replacing placeholders with values from `UpdaterParams` and the generated script path. The renderer also inserts the shared `BOOT_MARKER_WAIT_SECS` setting.

The substitutions are:

```text
{SCRIPT_PATH}          generated executable script path
{BINARY_PATH}          binary path
{SERVICE_LABEL}        service name
{TARGET_EXE}           target executable path
{UPDATE_STATE_PATH}    update state path
{TARGET_VERSION}       target version
{BOOT_MARKER_PATH}     boot marker path
{LKG_PATH}             last-known-good path
{BOOT_MARKER_WAIT_SECS} shared boot-marker wait duration
{ROLLBACK_ONLY}        1 for rollback-only, otherwise 0
{TRANSCRIPT_PATH}      updater transcript path
```

The resulting property list is written to `com.openframe.updater.plist` in the staging directory. A failure to write this file is returned with the context `Failed to write updater plist`.

### 5. Load the Job Through `launchctl`

The launcher invokes:

```bash
launchctl load <staging-directory>/com.openframe.updater.plist
```

Failure to start the control command itself is returned with the context `Failed to load updater plist`. If `launchctl` exits unsuccessfully, the launcher includes its standard error in an error such as `Failed to load updater plist: ...`.

A successful load means that `launchd` has accepted the job. It does not mean that the update script has completed successfully.

### 6. Return Ownership to `launchd`

After a successful load, the launcher logs that the updater was launched through `launchd` and returns `LaunchedUpdater` with no exit watcher. The update job can therefore continue when the current OpenFrame client service stops for replacement or restart.

## Data and Control Boundaries

```mermaid
flowchart TD
    Params["UpdaterParams"] --> Render["Template substitution"]
    ScriptTemplate["UPDATE_SCRIPT_MACOS"] --> ScriptFile["Executable shell script"]
    Render --> PlistTemplate["UPDATER_PLIST_TEMPLATE"]
    PlistTemplate --> PlistFile["Temporary launchd plist"]
    ScriptFile --> PlistFile
    PlistFile --> Launchctl["launchctl load"]
    Launchctl --> Launchd["launchd ownership"]
    Launchd --> UpdateScript["Update script execution"]
    UpdateScript --> UpdateState["Update state"]
    UpdateScript --> BootMarker["Boot marker"]
    UpdateScript --> Transcript["Updater transcript"]
```

The launcher writes the script and property list but does not parse either template. Consequently, template correctness is an important integration contract:

- Every placeholder expected by the launcher must be present in the property-list template.
- The generated script must be compatible with the paths and values supplied by the property list.
- The property list must describe a valid one-shot `launchd` job.

## Error Handling and Recovery Semantics

The operation uses contextual errors for filesystem and process-control failures. The principal failure points are:

| Stage | Failure condition | Result |
| --- | --- | --- |
| Staging directory | Directory creation fails | Return an error; no script launch is attempted. |
| Script write | Template cannot be written | Return an error. |
| Permission setup | Metadata lookup or permission update fails | Return an error. |
| Property-list write | Rendered plist cannot be written | Return an error. |
| Property-list load | `launchctl` cannot be invoked | Return an error. |
| Property-list load | `launchctl` exits unsuccessfully | Return an error containing command standard error. |
| Stale-job removal | Removal fails or job is absent | Continue; result is ignored. |

The function does not remove the generated script or property list after launch. This is consistent with handing execution to `launchd`, and it leaves artifacts available while the update job is running or being diagnosed. Cleanup responsibilities therefore belong to the updater workflow or a later cleanup pass rather than to the initial launcher call.

## Security and Operational Considerations

- The script is explicitly made executable, so the staging directory and its permissions should be protected by the directory-management layer.
- All parameter values are inserted into a template. Callers and template authors must preserve property-list validity and safe quoting for paths and values.
- The launch label is fixed as `com.openframe.updater`; concurrent launches or stale jobs are serialized by the surrounding update workflow and by the cleanup step.
- `launchctl remove` is best-effort. Operators should use the generated transcript and update-state files to diagnose failures after the job has been accepted.
- A successful return is an acceptance signal from `launchctl`, not proof that the target version was installed or that the updated client passed its boot check.
- `BOOT_MARKER_WAIT_SECS`, the boot marker, and the last-known-good path form part of the rollback and recovery contract. Changes to those contracts should be coordinated with the updater script and update-state consumers.

## Observability

The launcher emits informational logs for the major handoff steps:

- Starting the macOS Bash updater.
- The script path.
- The binary, service, target, and state values used for the launch.
- The property-list path.
- Successful launch through `launchd`.

The `launchctl` standard error is included only when loading the property list fails. The updater itself is expected to provide the detailed execution record through the configured transcript path and durable update markers.

## Testing and Maintenance Guidance

Tests or validation for this module should cover the launch contract without assuming that a successful `launchctl load` means a successful update. Useful scenarios include:

1. Staging-directory creation failure.
2. Script-write failure.
3. Executable-permission failure.
4. Correct UUID-based script naming.
5. Correct substitution of every property-list placeholder.
6. Boolean encoding of `rollback_only` as `1` and `0`.
7. Missing stale job during best-effort removal.
8. `launchctl load` invocation failure.
9. Non-zero `launchctl load` status with useful standard error.
10. Successful load returning `LaunchedUpdater` with `exit_watch: None`.
11. Preservation of the generated artifacts until the detached update workflow has completed.

When changing this module, keep the following interfaces synchronized:

- The `UpdaterParams` fields consumed here.
- The `UPDATER_PLIST_TEMPLATE` placeholder names.
- The `UPDATE_SCRIPT_MACOS` command-line or environment contract.
- The update state and boot-marker recovery behavior.
- The cleanup policy for staged scripts and property lists.

## Summary

Platform Updater Launcher Macos is a thin but critical process-boundary adapter. It transforms shared updater inputs into executable macOS launch artifacts, asks `launchctl` to create a detached `launchd` job, and returns control without waiting for the updater to exit. Its reliability depends on correct staging permissions, complete template substitution, valid `launchd` configuration, and durable update-state signals that can be evaluated after the client restarts.
