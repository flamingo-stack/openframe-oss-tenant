# Platform Updater Launcher Macos

The Platform Updater Launcher Macos module starts the OpenFrame client self-update process on macOS. It prepares a short-lived executable Bash updater, renders a temporary `launchd` property-list job with update parameters, and loads that job through `launchctl`. The updater is deliberately handed to `launchd` so it can continue after the OpenFrame client service stops during replacement or rollback.

The implementation is provided by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is used by the OpenFrame client in this repository. The pinned upstream artifact version is `v0.0.5`.

**Source:** [macos.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/updater_launcher/macos.rs)

## Purpose And Responsibilities

The Platform Updater Launcher Macos module has one public operation, `launch_updater`. Its responsibilities are narrowly focused on process handoff:

1. Resolve and create the update staging directory.
2. Write the embedded macOS update script to a uniquely named file.
3. Set executable permissions on that script.
4. Remove a stale updater job from a previous failed attempt.
5. Render a temporary `launchd` property list with paths, version, service, rollback, and boot-health parameters.
6. Load the property list with `launchctl`.
7. Return a `LaunchedUpdater` indicating that there is no in-process exit watcher.

It does not perform the binary swap, wait for the new client to become healthy, or implement rollback itself. Those operations belong to the generated update script and the broader update lifecycle represented by the supplied `UpdaterParams` values.

## Module Context

The launcher is the macOS-specific implementation behind the platform updater launcher abstraction. The neighboring launcher implementations provide equivalent platform-specific entry points for Linux and Windows, while the launcher core supplies the shared `UpdaterParams` input and `LaunchedUpdater` result. The macOS implementation adds the operating-system integration required to persist the updater beyond service termination: `launchd`.

```mermaid
flowchart LR
    UpdateService["Client Update Service"] --> LauncherCore["Updater Launcher Core"]
    LauncherCore --> MacosLauncher["Platform Updater Launcher Macos"]
    MacosLauncher --> Staging["Update Staging Directory"]
    MacosLauncher --> Launchd["launchd via launchctl"]
    Launchd --> Script["Generated macOS Update Script"]
    Script --> Target["Target OpenFrame Binary"]
```

The implementation is part of the upstream OpenFrame client library rather than a Java service in the tenant runtime. The tenant consumes the library as the `openframe_agent_lib` Cargo artifact; therefore, behavior changes to this module are delivered by changing the upstream library version used by the client build.

## Core API

### `launch_updater`

`launch_updater` is an asynchronous Rust function with the following conceptual contract:

```text
launch_updater(params: UpdaterParams) -> Result<LaunchedUpdater>
```

The function logs the launch attempt, prepares files synchronously or asynchronously according to the operation, and returns only after `launchctl load` has accepted the generated property list.

#### Input Parameters

The function receives `UpdaterParams` from the shared updater-launcher core. The macOS implementation consumes these fields:

| Parameter | Role in the macOS launch |
| --- | --- |
| `binary_path` | Path to the currently managed OpenFrame binary, supplied to the updater job. | 
| `service_name` | Service identifier used by the updater while stopping, replacing, or restarting the client. | 
| `target_exe` | Path of the executable that the update operation targets. | 
| `update_state_path` | Persistent state file used to record update progress and outcome. | 
| `target_version` | Version being installed or restored. | 
| `boot_marker_path` | Health marker path used to determine whether the replacement boot succeeded. | 
| `lkg_path` | Last-known-good information used for recovery or rollback. | 
| `rollback_only` | Boolean selecting a rollback-only operation when set. | 
| `transcript_path` | Path where updater activity is recorded. | 

The implementation also injects the shared `BOOT_MARKER_WAIT_SECS` constant into the generated job. This controls how long the updater waits for the new process to establish its boot marker before the update flow makes a health decision.

#### Return Value

On success, the function returns `LaunchedUpdater` with `exit_watch: None`. This is intentional: the child update job is owned by `launchd`, not by the launching service process. An early updater exit is therefore observed through the persisted update state, boot marker, and transcript rather than through an in-process child-process watcher.

## Launch Sequence

```mermaid
sequenceDiagram
    participant Client as OpenFrame Client
    participant Launcher as Platform Updater Launcher Macos
    participant FS as Staging Filesystem
    participant LC as launchctl
    participant Job as launchd Updater Job
    participant Binary as Target Binary

    Client->>Launcher: launch_updater(UpdaterParams)
    Launcher->>FS: Create update staging directory
    FS-->>Launcher: Directory ready
    Launcher->>FS: Write unique Bash updater script
    Launcher->>FS: Set script mode to executable
    Launcher->>LC: remove com.openframe.updater
    Launcher->>FS: Render and write updater plist
    Launcher->>LC: load updater plist
    LC->>Job: Register one-shot job
    LC-->>Launcher: Load status
    Launcher-->>Client: LaunchedUpdater with no exit watch
    Job->>Binary: Stop, replace, restart, or roll back
    Job->>FS: Persist state and transcript
```

The stale-job removal is best effort. Its output is intentionally ignored so that a missing previous job does not prevent a fresh update launch. In contrast, failure to create the staging directory, write the script, set its permissions, write the property list, or load the property list is returned as an error.

## File Preparation

### Staging Directory

The launcher obtains the directory through `get_update_staging_directory` and creates it recursively with `tokio::fs::create_dir_all`. This centralizes the location policy with the platform directories subsystem and allows the updater script and property list to be kept outside the active installation path.

### Script Naming And Contents

The script is written from the embedded `UPDATE_SCRIPT_MACOS` template to a unique path using a UUID:

```text
openframe-updater-{uuid}.sh
```

The unique name prevents concurrent or recently failed update attempts from accidentally sharing the same script file. After writing, the launcher changes the file mode to `0755`, allowing the job to execute it directly.

### Property-List Rendering

The temporary property list is always written to:

```text
com.openframe.updater.plist
```

Before writing, the launcher substitutes placeholders in `UPDATER_PLIST_TEMPLATE`. The substitutions pass operational values from `UpdaterParams` into the `launchd` job, including the script path, service label, target paths, version, rollback mode, boot marker wait interval, and transcript path.

Because the property list is generated from paths and values, the correctness of those values is important. In particular, paths must refer to locations accessible to the launchd context, and the service label must match the service that the updater is expected to control.

## Launchd Handoff

The module invokes two `launchctl` operations:

| Operation | Error policy | Purpose |
| --- | --- | --- |
| `launchctl remove com.openframe.updater` | Ignored | Clears a leftover job from a failed or interrupted update. |
| `launchctl load com.openframe.updater.plist` | Checked | Registers and starts the newly rendered one-shot updater job. |

If the load command returns a non-success status, the launcher converts standard error into an `anyhow` error containing the failure reported by `launchctl`. If the command cannot be started at all, the process-spawn error is also returned with context.

```mermaid
flowchart TD
    Start["Receive Updater Parameters"] --> Directory["Create Update Staging Directory"]
    Directory --> WriteScript["Write Unique macOS Script"]
    WriteScript --> Permissions["Set Executable Permissions"]
    Permissions --> RemoveOld["Remove Previous launchd Job"]
    RemoveOld --> Render["Render Updater Property List"]
    Render --> WritePlist["Write Property List"]
    WritePlist --> Load["Run launchctl load"]
    Load --> Decision{{"Load Successful?"}}
    Decision -->|"Yes"| Return["Return LaunchedUpdater"]
    Decision -->|"No"| Error["Return launchctl Error"]
    Return --> Job["launchd Continues Update Independently"]
```

The central lifecycle guarantee is the handoff boundary at `launchctl load`: after successful registration, stopping the OpenFrame client does not inherently terminate the update job because `launchd` owns it.

## Error Handling And Recovery

The function uses contextual errors for filesystem and process operations so callers can distinguish the broad failure stage:

- **Staging failure:** the update directory cannot be created.
- **Script write failure:** the embedded updater cannot be persisted.
- **Permission failure:** the script cannot be made executable.
- **Property-list failure:** the temporary job description cannot be written.
- **Launch failure:** `launchctl` cannot be invoked or rejects the property list.

The module does not delete the generated script or property list after a successful load. This leaves artifacts available to the updater job and supports post-failure diagnosis. Cleanup is expected to be handled by the wider update-cleanup lifecycle after the job has completed.

The updater receives both last-known-good and boot-marker paths. Together with the update state and transcript paths, these inputs support recovery after a service stop, failed boot, or rollback-only launch. The launcher itself only transports those values into the job; it does not interpret their contents.

## Operational Considerations

### Service Stop Safety

The implementation explicitly uses a temporary `launchd` job because the client service may stop as part of the update. Running the script as a normal child process would make the update vulnerable to termination with its parent service.

### Idempotence Across Failed Attempts

A fixed launchd label, `com.openframe.updater`, is used for cleanup and registration. Removing the prior label before loading the new property list avoids retaining a previous failed job. The script filename remains unique, so the new attempt does not overwrite an earlier script.

### Observability

The launcher emits informational logs for the launch start, script path, input paths and service identifier, property-list path, and successful launch. Detailed update progress is delegated to the updater transcript and persisted update state supplied through `UpdaterParams`.

### Privilege And Execution Context

The launcher does not elevate privileges itself. It relies on the permissions and execution context of the OpenFrame client process and on the behavior of the loaded `launchd` job. Deployment and service installation must therefore ensure that the client can write its staging directory and invoke `launchctl` successfully.

## Related Components In The Runtime Flow

The following components are relevant to the behavior documented here:

- **Updater launcher core:** defines `UpdaterParams` and `LaunchedUpdater`, the shared input and output types used by platform launchers.
- **Update scripts for Macos:** provides `UPDATE_SCRIPT_MACOS` and `UPDATER_PLIST_TEMPLATE`, the two embedded templates consumed by this module.
- **Platform directories:** provides `get_update_staging_directory`, which determines where temporary update artifacts are stored.
- **Client update service:** reserves and applies a client update before delegating platform-specific process launch.
- **Update state and cleanup services:** persist update progress and remove temporary artifacts after completion or failure.
- **Last-known-good service:** supplies recovery information consumed by the update lifecycle represented in the launch parameters.

These components are listed in the provided module tree. Their implementation details are intentionally not duplicated here; this module documents the macOS handoff boundary and its contract with them.

## Limitations And Non-Responsibilities

The Platform Updater Launcher Macos module does not:

- Validate whether the target version is newer than the installed version.
- Download or extract update assets.
- Stop or restart the service directly.
- Replace the binary directly.
- Poll for completion after `launchctl load`.
- Decide whether rollback is necessary.
- Parse updater transcript or state files.

Those concerns remain in the shared update services, platform update script, or recovery services. This module is successful when it has produced a runnable update job and handed ownership of that job to `launchd`.

## Summary

Platform Updater Launcher Macos is a small but critical process-boundary component. It converts shared update parameters into concrete macOS filesystem artifacts, creates an executable updater script, installs a one-shot `launchd` job, and returns without attaching an exit watcher. This design allows OpenFrame client replacement and rollback to continue across service shutdown while preserving state, boot-marker, last-known-good, and transcript paths for the broader update lifecycle.
