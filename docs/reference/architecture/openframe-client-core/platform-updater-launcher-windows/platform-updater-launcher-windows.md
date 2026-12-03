# Platform Updater Launcher Windows

## Overview

The Platform Updater Launcher Windows module starts the OpenFrame client updater on Windows after an update payload has been prepared. It is implemented in the OpenFrame OSS Library and executed by the OpenFrame client through the `openframe_agent_lib` artifact.

The module has one public operation, `launch_updater`, which creates a temporary PowerShell script in the update staging directory, writes the script with a UTF-8 byte-order mark, launches it without opening a console window, and returns a handle that can observe an early updater exit.

Source implementation: [Windows updater launcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/updater_launcher/windows.rs).

## Module Context

Platform Updater Launcher Windows is the Windows-specific implementation behind the platform updater launcher abstraction. The abstraction supplies the updater parameters and receives a `LaunchedUpdater` result; this module supplies the Windows process-launching behavior.

The launcher does not download or extract the new client binary. It assumes that the binary referenced by `UpdaterParams.binary_path` is already extracted and ready for the PowerShell update script. It also does not perform the swap itself. Those operations are delegated to `UPDATE_SCRIPT_WINDOWS`.

```mermaid
flowchart LR
    UpdateService["Client Update Service"] -->|"UpdaterParams"| Launcher["Platform Updater Launcher Windows"]
    Launcher -->|"staged binary and state paths"| Script["Windows PowerShell Update Script"]
    Launcher -->|"PowerShell process"| PowerShell["Windows PowerShell"]
    PowerShell -->|"service stop, swap, restart"| Target["OpenFrame Client Service"]
    Launcher -->|"LaunchedUpdater"| UpdateService
```

## Responsibilities

The module is responsible for:

- Ensuring that the update staging directory exists.
- Creating a uniquely named PowerShell script file for the update attempt.
- Writing the Windows updater script with a UTF-8 BOM for compatibility with Windows PowerShell 5.1.
- Resolving the PowerShell executable through the platform PowerShell helper.
- Redirecting standard output and standard error to an updater output log.
- Passing update, rollback, service, and boot-validation arguments to the script.
- Starting PowerShell with no interactive profile and no visible console window.
- Returning an asynchronous exit watcher through `LaunchedUpdater`.

The module is not responsible for:

- Selecting or downloading an update artifact.
- Extracting the new executable.
- Deciding whether an update is allowed.
- Implementing the executable replacement or rollback algorithm.
- Waiting for a long-running update to finish after the client service is stopped.

## Public API

### `launch_updater`

```text
pub async fn launch_updater(params: UpdaterParams) -> Result<LaunchedUpdater>
```

`launch_updater` accepts an `UpdaterParams` value from the updater-launcher core and returns a `LaunchedUpdater` containing an optional exit-watch task.

The operation is asynchronous because it creates the staging directory and script through Tokio file-system APIs and starts an asynchronous child-process watcher. Process creation itself is delegated to `tokio::process::Command`.

### Updater Parameters

The launcher forwards the following values from `UpdaterParams` to the PowerShell script:

| Parameter | Purpose |
|---|---|
| `binary_path` | Path to the already-extracted replacement executable. |
| `service_name` | Name of the Windows service that the updater coordinates during replacement. |
| `target_exe` | Executable path that the update targets. |
| `update_state_path` | Persistent update-state location used by the updater workflow. |
| `target_version` | Version associated with the replacement binary. |
| `boot_marker_path` | Boot marker used to validate the post-update launch. |
| `lkg_path` | Last-known-good path used by update or rollback handling. |
| `transcript_path` | PowerShell transcript destination. |
| `rollback_only` | When true, adds the `-RollbackOnly` switch. |

The launcher also supplies `BOOT_MARKER_WAIT_SECS` as `-BootMarkerWaitSecs`. This value controls how long the script waits for the post-update boot marker according to the shared updater configuration.

## Launch Sequence

The launch sequence is deliberately separated into preparation, process creation, and observation phases.

```mermaid
flowchart TD
    Start["Receive UpdaterParams"] --> Stage["Create update staging directory"]
    Stage --> ScriptPath["Generate unique .ps1 path"]
    ScriptPath --> Write["Write BOM and Windows updater script"]
    Write --> Resolve["Resolve PowerShell executable"]
    Resolve --> Output["Create .out.log and clone error handle"]
    Output --> Build["Build non-interactive PowerShell command"]
    Build --> Rollback{"Rollback only?"}
    Rollback -->|"Yes"| AddSwitch["Add RollbackOnly switch"]
    Rollback -->|"No"| Spawn["Spawn hidden child process"]
    AddSwitch --> Spawn
    Spawn --> Watch["Start asynchronous exit watcher"]
    Watch --> Return["Return LaunchedUpdater"]
```

### 1. Prepare Staging

The launcher calls `get_update_staging_directory` and creates the directory with `create_dir_all`. This also covers rollback-only launches, where a new binary may not have been staged but the launcher still needs a location for the generated script.

Failure to create the directory returns an error with the context `Failed to create update staging directory`.

### 2. Generate and Write the Script

The script filename is constructed as:

```text
openframe-updater-{uuid}.ps1
```

A new UUID prevents concurrent or consecutive update attempts from reusing the same script path. The script contents come from `UPDATE_SCRIPT_WINDOWS`.

The launcher prepends the UTF-8 BOM character before writing the script. This is important for Windows PowerShell 5.1, which may otherwise interpret a UTF-8 script as ANSI. A multi-byte character could then be decoded incorrectly and cause PowerShell parsing failures.

Failure to write the script returns an error with the context `Failed to write PowerShell script`.

### 3. Configure Output Capture

The launcher derives an output path from `params.transcript_path` by replacing its extension with `.out.log`. It creates this file before starting PowerShell and uses a cloned file handle for standard error.

Both standard output and standard error therefore use the same file. This captures parse errors and messages emitted before the PowerShell script begins its transcript. The output is later sampled by the exit watcher when the process exits early.

### 4. Build the PowerShell Command

The command is configured with the resolved PowerShell path and these switches:

```text
-ExecutionPolicy Bypass
-NoProfile
-NonInteractive
-File <generated script>
-NewExePath <binary path>
-ServiceName <service name>
-TargetExe <target executable>
-UpdateStatePath <update state path>
-TargetVersion <target version>
-BootMarkerPath <boot marker path>
-LkgPath <last-known-good path>
-TranscriptPath <transcript path>
-BootMarkerWaitSecs <configured wait seconds>
```

When `rollback_only` is true, the launcher additionally supplies `-RollbackOnly`.

Standard input is set to `null`, so the updater cannot wait for interactive input. `-NoProfile` avoids user profile scripts changing the update environment, and `-NonInteractive` makes the intended execution mode explicit.

### 5. Start a Hidden Process

The child process is started with Windows creation flag `CREATE_NO_WINDOW` (`0x08000000`). This keeps the updater detached from a visible console window while allowing the client to continue its own lifecycle.

Failure to spawn PowerShell returns an error with the context `Failed to spawn PowerShell updater`.

On success, the launcher logs the child process ID and returns a `LaunchedUpdater` whose `exit_watch` contains a Tokio task running `watch_exit`.

## Exit Observation

The exit watcher has a deliberately narrow purpose: it observes whether the updater exits while the current client process is still alive.

```mermaid
sequenceDiagram
    participant Client as "OpenFrame Client"
    participant Launcher as "Windows Launcher"
    participant PowerShell as "PowerShell Updater"
    participant Output as "Updater Output Log"

    Client->>Launcher: launch_updater(params)
    Launcher->>Output: Create .out.log
    Launcher->>PowerShell: Spawn hidden process
    Launcher-->>Client: LaunchedUpdater with exit watcher
    PowerShell-->>PowerShell: Stop service and perform update
    PowerShell-->>Launcher: Exit status if client remains alive
    Launcher->>Output: Read up to final 2048 bytes
    Launcher-->>Client: ExitStatus from watcher
```

`watch_exit` waits for the child with `Child::wait`. If waiting succeeds, it reads the output file and takes at most the final 2,048 bytes. The tail is logged together with the exit status, which provides useful diagnostics without loading an arbitrarily large output file into memory.

If waiting fails, the watcher logs that it lost track of the updater process and returns `None`. If the process successfully exits while the client remains alive, the watcher returns `Some(ExitStatus)`.

The watcher has no deadline. A cold PowerShell start can exceed a fixed monitoring window, and the updater may intentionally outlive the client after it stops the service. Consequently, the watcher only resolves when the child exits or when process tracking fails.

## Error And Lifecycle Behavior

### Preparation Errors

Directory creation, script writing, output-file creation, and output-handle cloning are all performed before process creation. These failures prevent a child process from being started and are returned to the caller with contextual error messages.

### Spawn Errors

A failure to start PowerShell is returned immediately. The caller can treat this as a failed launch rather than as an updater exit status.

### Post-Spawn Behavior

Once PowerShell has been spawned, the launcher returns successfully even though the update itself may still be running. The returned `LaunchedUpdater.exit_watch` is the observation channel for an early exit.

The updater may stop the client service as part of its work. The source explicitly documents that the watcher resolves only when the updater exits while the current process is still alive. This prevents the launcher from assuming that it can always report a final process status after the service has been stopped.

### Rollback-Only Behavior

A rollback-only request uses the same staging directory, generated script, output capture, and hidden PowerShell process path. Its distinction is the presence of the `-RollbackOnly` switch. The script, rather than the launcher, owns the rollback operation.

## Integration Boundaries

The module participates in the following boundaries:

- **Updater launcher core:** Supplies `UpdaterParams` and consumes `LaunchedUpdater`.
- **Platform directories:** Supplies the update staging directory.
- **PowerShell platform helper:** Resolves the PowerShell executable path.
- **Windows update script:** Performs the actual update or rollback workflow.
- **Update configuration:** Supplies the boot-marker wait constant.
- **Tokio process and file APIs:** Provide asynchronous process waiting and file operations.
- **Tracing:** Records launch, path, process, and early-exit diagnostics.

These boundaries keep Windows process details out of platform-independent update coordination while allowing the shared updater flow to use one launcher contract.

## Operational Considerations

- The generated script is stored beside other update staging data and receives a random filename.
- The script is encoded with a BOM because compatibility with Windows PowerShell 5.1 is required.
- PowerShell execution policy is bypassed for this explicitly generated updater invocation; the command remains non-interactive and profile-free.
- Standard output and standard error are combined in the `.out.log` file derived from the transcript path.
- The final 2,048 bytes of that output are included in early-exit diagnostics.
- The process is created without a console window, so operators should use the transcript and output files for troubleshooting.
- No fixed timeout is imposed on process observation.

## Failure Diagnosis

When a launch fails before PowerShell starts, inspect the contextual error:

| Error context | Likely boundary |
|---|---|
| `Failed to create update staging directory` | Staging path unavailable or permissions insufficient. |
| `Failed to write PowerShell script` | Script path or file-system write failure. |
| `Failed to create updater output file` | Transcript-derived output path cannot be created. |
| `Failed to clone updater output handle` | Output handle cannot be duplicated for standard error. |
| `Failed to spawn PowerShell updater` | Resolved PowerShell executable cannot be started. |

When PowerShell starts but exits early, inspect both the transcript path and the `.out.log` file. The watcher logs the exit status and the tail of the output file, which is especially useful for parse errors occurring before transcript initialization.

## Summary

Platform Updater Launcher Windows is a thin, asynchronous Windows process adapter for OpenFrame client updates. It prepares a compatible PowerShell script, passes the complete update context, launches the updater without a console window, and exposes limited early-exit observation. Update policy, binary preparation, replacement, rollback semantics, and boot validation remain in the surrounding updater components and the Windows PowerShell script.
