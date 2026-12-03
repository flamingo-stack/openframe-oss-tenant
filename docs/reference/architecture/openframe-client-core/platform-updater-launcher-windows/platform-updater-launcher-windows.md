# Platform Updater Launcher Windows

## Overview

The Platform Updater Launcher Windows module starts the detached Windows updater used by the OpenFrame client. It materializes the Windows PowerShell update script in the update staging directory, supplies the staged executable and update-state parameters, and starts PowerShell without opening a console window.

The launcher does not perform the replacement itself. Instead, it prepares and starts the updater process, then watches that process while the current client remains alive. This lets the client record an early updater exit without assuming that the updater will remain attached for the whole update operation.

The implementation is provided by the `openframe-oss-lib` repository and consumed at runtime through the `openframe_agent_lib` client artifact. The source definition is [`windows.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/updater_launcher/windows.rs).

## Responsibilities

Platform Updater Launcher Windows has five focused responsibilities:

1. Resolve and create the update staging directory.
2. Create a uniquely named PowerShell script beside the staged update files.
3. Write the Windows update script with a UTF-8 byte-order mark for compatibility with Windows PowerShell 5.1.
4. Spawn PowerShell with the update context and `CREATE_NO_WINDOW` process creation flag.
5. Watch the child process and report an exit that occurs before the current client process stops.

It deliberately leaves update policy and binary replacement to the generated PowerShell script and to the surrounding updater workflow. The launcher only supplies the execution boundary and lifecycle observation.

## Architecture Overview

The module sits between the platform-independent updater-launcher contract and Windows-specific process execution. The shared updater-launcher types provide the input and returned handle, while platform utilities provide the staging directory and PowerShell path. The Windows update script carries out the detached update operation after it has been launched.

```mermaid
flowchart LR
    Caller["OpenFrame Client Update Flow"] --> Launcher["Platform Updater Launcher Windows"]
    Launcher --> Params["UpdaterParams"]
    Launcher --> Directory["Update Staging Directory"]
    Launcher --> Script["Windows Update Script"]
    Launcher --> PowerShell["PowerShell"]
    PowerShell --> Target["Target Executable"]
    PowerShell --> State["Update State and Boot Marker"]
    PowerShell --> Transcript["Transcript and Output Logs"]
    Launcher --> Result["LaunchedUpdater"]
    Result --> Watcher["Exit Watch Task"]
```

## Core API

### `launch_updater`

`launch_updater` is an asynchronous function that accepts `UpdaterParams` and returns a `LaunchedUpdater` or an error.

The input contains the paths and values needed by the updater process:

- `binary_path`: path to the already-extracted executable that should be installed.
- `service_name`: Windows service identity associated with the client.
- `target_exe`: executable path that the updater will replace or restore.
- `update_state_path`: persistent update state location.
- `target_version`: version being installed.
- `boot_marker_path`: marker used to observe the next boot attempt.
- `lkg_path`: last-known-good information used by the updater workflow.
- `transcript_path`: PowerShell transcript destination.
- `rollback_only`: whether the updater should perform rollback behavior instead of a normal update.

The exact structure and ownership of `UpdaterParams` and `LaunchedUpdater` belong to the shared updater-launcher core. This module uses those values but does not redefine them.

### `watch_exit`

`watch_exit` waits for the spawned PowerShell child. It returns the child's `ExitStatus` when the child exits while the client is still alive. If waiting fails, it logs the tracking failure and returns `None`.

After an exit, the watcher reads the updater's `.out.log` file and includes the final 2,048 bytes in a warning. This captures parse errors and output emitted before PowerShell transcript logging begins without making the watch task responsible for interpreting the updater result.

## Launch Sequence

The normal launch path is asynchronous and fails fast when preparation or process creation cannot be completed.

```mermaid
sequenceDiagram
    participant Client as "OpenFrame Client"
    participant Launcher as "Windows Launcher"
    participant FS as "Filesystem"
    participant PS as "PowerShell"
    participant Watch as "Exit Watch Task"

    Client->>Launcher: launch_updater(UpdaterParams)
    Launcher->>FS: Resolve update staging directory
    Launcher->>FS: Create staging directory
    Launcher->>FS: Write BOM-prefixed .ps1 script
    Launcher->>FS: Create updater output log
    Launcher->>PS: Spawn with update arguments
    PS-->>Launcher: Child process handle
    Launcher->>Watch: Start wait task
    Launcher-->>Client: LaunchedUpdater with exit watch
    Watch->>PS: Wait for child exit
    PS-->>Watch: ExitStatus
    Watch->>FS: Read output log tail
    Watch-->>Watch: Log early exit and output tail
```

## Script Materialization

The launcher obtains the staging directory through `get_update_staging_directory` and creates it with `create_dir_all`. This is done even for rollback-only launches because a reserve rollback may not have staged a binary yet, while the launcher still needs a location for the generated script.

The script filename is generated as:

```text
openframe-updater-<uuid>.ps1
```

A random UUID prevents concurrent or stale script files from colliding. The script contents come from `UPDATE_SCRIPT_WINDOWS`. Before writing, the launcher prepends a UTF-8 BOM. This is significant for Windows PowerShell 5.1, which can otherwise interpret a UTF-8 script as ANSI and misread multi-byte characters, including punctuation used in the script.

Script-write failures are returned with contextual errors. The generated script is not deleted by `launch_updater`; cleanup is therefore owned by the broader update-cleanup workflow or by the updater script's surrounding lifecycle.

## PowerShell Process Configuration

The launcher resolves the executable path with `get_powershell_path` and starts PowerShell with the following options:

| Option | Purpose |
| --- | --- |
| `-ExecutionPolicy Bypass` | Allows the generated updater script to run without changing the machine-wide execution policy. |
| `-NoProfile` | Avoids user profile code changing the updater environment. |
| `-NonInteractive` | Prevents prompts that would block a detached update. |
| `-File` | Selects the generated PowerShell script. |
| `-NewExePath` | Supplies the already-extracted update binary. |
| `-ServiceName` | Supplies the client service name. |
| `-TargetExe` | Identifies the executable to update. |
| `-UpdateStatePath` | Supplies persistent update-state storage. |
| `-TargetVersion` | Supplies the requested target version. |
| `-BootMarkerPath` | Supplies the boot-attempt marker path. |
| `-LkgPath` | Supplies the last-known-good path. |
| `-TranscriptPath` | Supplies the PowerShell transcript destination. |
| `-BootMarkerWaitSecs` | Supplies the shared boot-marker wait constant. |
| `-RollbackOnly` | Added only when rollback-only mode is requested. |

Standard input is set to null. Standard output and standard error are redirected to the same output file, derived from `transcript_path` by replacing its extension with `.out.log`. This separate output capture is useful for startup failures and parse errors that occur before `Start-Transcript` can begin.

The process creation flag `0x08000000` is `CREATE_NO_WINDOW`. It prevents a visible console window while leaving the updater as a separate child process. The child process ID is logged when available; absence of an ID is represented as the default value rather than causing launch failure.

## Lifecycle And Exit Observation

The returned `LaunchedUpdater` contains an optional Tokio join handle for the exit watcher. The watcher has no deadline. A cold PowerShell startup can exceed a fixed polling window, so the launcher waits until the child exits or the process handle can no longer be waited on.

The watcher has a deliberately narrow meaning:

- A returned `Some(ExitStatus)` means PowerShell exited while the client process was still alive.
- A returned `None` means the launcher could not continue tracking the process because `child.wait()` failed.
- Neither result is a complete semantic update outcome. The updater's state files, boot marker, transcript, and exit status must be interpreted by the surrounding update services.

The output log tail is bounded to the last 2,048 bytes. If the file cannot be read, the watcher uses an empty byte sequence and still logs the exit status.

```mermaid
stateDiagram-v2
    [*] --> Preparing
    Preparing --> ScriptReady: staging and script write succeed
    Preparing --> Failed: filesystem preparation fails
    ScriptReady --> Spawned: PowerShell starts
    ScriptReady --> Failed: process spawn fails
    Spawned --> Watching: child handle returned
    Watching --> EarlyExitObserved: child exits while client lives
    Watching --> TrackingLost: wait fails
    EarlyExitObserved --> [*]
    TrackingLost --> [*]
    Failed --> [*]
```

## Failure Boundaries

Errors are contextualized at the boundary where they occur:

- Failure to create the staging directory returns `Failed to create update staging directory`.
- Failure to write the generated script returns `Failed to write PowerShell script`.
- Failure to create or clone the output log returns a corresponding updater output-file error.
- Failure to spawn PowerShell returns `Failed to spawn PowerShell updater`.
- Failure while waiting for the child is logged as a warning and converted into `None` by `watch_exit`.

The function does not treat a non-successful PowerShell exit as a Rust `Result` error at launch time. The process has successfully started in that case, so the exit status is delivered through the watcher and its log message.

## Integration With The Update Workflow

Platform Updater Launcher Windows is the Windows-specific process adapter for the client update path. The surrounding workflow is expected to:

1. Extract or stage the new executable.
2. Construct `UpdaterParams` with the target, state, marker, last-known-good, and transcript paths.
3. Call `launch_updater`.
4. Preserve or await the returned exit-watch handle according to the shared updater lifecycle.
5. Use update-state and boot-marker data to determine whether the next client start succeeded or requires rollback handling.

The launcher itself does not download artifacts, compare versions, stop services, replace binaries, promote a last-known-good version, or decide whether an update is safe. Those responsibilities belong to the surrounding client update and platform updater components.

## Operational Considerations

### PowerShell Compatibility

The generated script must remain valid for the PowerShell version resolved by `get_powershell_path`. The BOM is part of the compatibility contract and should not be removed casually.

### Detached Execution

Because the child is started with no console window and null standard input, the updater must be fully non-interactive. Any required input should be represented by command-line arguments or files before launch.

### Output Diagnostics

There are two output channels for diagnosis:

- The transcript path supplied in `UpdaterParams`, managed by the PowerShell updater after transcript initialization.
- The `.out.log` path managed by the launcher, which captures redirected standard output and error, including startup and parse failures.

The watcher only logs the tail of the output file. Full diagnostic retention is controlled by the update cleanup and transcript lifecycle outside this module.

### Concurrent Launches

Each generated script uses a UUID-based filename. The module does not itself expose a process-level single-flight lock, so callers must prevent conflicting update launches or rely on the broader update-state and service coordination mechanisms.

## Related Components In The Same Runtime

The module relies directly on these shared client components:

- The updater-launcher core supplies `UpdaterParams` and `LaunchedUpdater`.
- The platform directories component supplies `get_update_staging_directory`.
- The platform PowerShell component supplies `get_powershell_path`.
- The Windows update-script component supplies `UPDATE_SCRIPT_WINDOWS`.
- The update configuration component supplies `BOOT_MARKER_WAIT_SECS`.

These components are referenced here by responsibility rather than duplicated. Their implementation details should be documented with their respective module pages when those pages are generated.

## Summary

Platform Updater Launcher Windows is a small but critical boundary component. It converts shared update parameters into a detached, non-interactive PowerShell process, preserves Windows PowerShell script encoding requirements, captures early process output, and exposes asynchronous exit observation. The actual update and rollback decisions remain in the generated Windows updater and the client services that coordinate the broader update lifecycle.
