# Platform Updater Launcher Windows

## Introduction

The Platform Updater Launcher Windows module starts the detached Windows update process used by the OpenFrame client. It prepares a temporary PowerShell script beside the update staging area, supplies the staged executable and update-state paths as script parameters, and launches PowerShell without creating a console window.

The module is implemented by `launch_updater` in the OpenFrame OSS Library's Windows updater-launcher source file. This repository runs that library code through its OpenFrame client. The implementation is platform-specific: it coordinates Windows PowerShell, Windows process creation, UTF-8 script encoding, staged update files, boot-marker handling, and optional rollback execution.

Source implementation: [`windows.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/updater_launcher/windows.rs)

## Module Scope

Platform Updater Launcher Windows has one public operation:

- `launch_updater(params: UpdaterParams) -> Result<LaunchedUpdater>`: creates and starts the Windows updater process, then returns a handle to an asynchronous exit watcher.

The module does not perform the binary replacement itself. Instead, it hands the operation to `UPDATE_SCRIPT_WINDOWS`, passing the paths and metadata required by that script. The launcher remains alive only long enough to observe an updater that exits before the client process is stopped, such as during service shutdown.

## Architectural Position

The launcher is the Windows adapter beneath the platform updater-launcher abstraction. The shared updater-launcher types provide the input contract and returned launch state, while Windows-specific facilities provide PowerShell resolution, staging-directory management, and process creation.

```mermaid
flowchart TD
    UpdateService["OpenFrame Client Update Service"] --> LauncherCore["Updater Launcher Core"]
    LauncherCore --> WindowsLauncher["Platform Updater Launcher Windows"]
    WindowsLauncher --> DirectoryManager["Update Staging Directory"]
    WindowsLauncher --> PowerShellResolver["PowerShell Path Resolver"]
    WindowsLauncher --> UpdateScript["Windows Update Script"]
    WindowsLauncher --> Process["Detached PowerShell Process"]
    Process --> Target["Staged Or Target Executable"]
    Process --> State["Update State And Boot Marker Files"]
```

### Library Ownership

The implementation is supplied by `openframe_agent_lib` from the OpenFrame OSS Library. The relevant responsibilities are divided as follows:

| Responsibility | Library component used by the module |
| --- | --- |
| Launch contract | `platform.updater_launcher` types `UpdaterParams` and `LaunchedUpdater` |
| Windows launcher | `platform.updater_launcher.windows::launch_updater` |
| Staging location | `platform.directories::get_update_staging_directory` |
| PowerShell resolution | `platform.powershell::get_powershell_path` |
| Script content | `platform.update_scripts.windows::UPDATE_SCRIPT_WINDOWS` |
| Boot-marker delay | `config.update_config::BOOT_MARKER_WAIT_SECS` |

## Inputs And Outputs

### Updater Parameters

`launch_updater` receives `UpdaterParams`. The source uses these fields when constructing the child-process command:

| Parameter | Role in the launch |
| --- | --- |
| `binary_path` | Path passed as `-NewExePath`, identifying the already-extracted executable to use for the update. |
| `service_name` | Passed as `-ServiceName` so the script can coordinate the Windows service. |
| `target_exe` | Passed as `-TargetExe`, identifying the executable being replaced or managed. |
| `update_state_path` | Passed as `-UpdateStatePath` for update-state persistence and recovery. |
| `target_version` | Passed as `-TargetVersion` for the requested version. |
| `boot_marker_path` | Passed as `-BootMarkerPath` for post-update boot tracking. |
| `lkg_path` | Passed as `-LkgPath`, identifying the last-known-good state or executable location. |
| `transcript_path` | Passed as `-TranscriptPath` for PowerShell transcript output. It also determines the companion `.out.log` path. |
| `rollback_only` | When true, adds the `-RollbackOnly` switch to request rollback rather than a normal update. |

The parameter object is not modified by this module. The launcher uses its paths and values to create the script invocation.

### Return Value

On successful process creation, the function returns `LaunchedUpdater` with `exit_watch` set to an asynchronous task. That task owns the spawned child process and reports an `Option<ExitStatus>`:

- `Some(status)` means PowerShell exited while the client process was still alive.
- `None` means the launcher could not wait for the child process, so its exit status is unavailable.

A failure to create the staging directory, write the script, create the output file, or spawn PowerShell returns an error with contextual text.

## Launch Lifecycle

The launch sequence is deliberately ordered so that all required files exist before PowerShell starts.

```mermaid
flowchart TD
    Start["Receive Updater Parameters"] --> Stage["Create Update Staging Directory"]
    Stage --> Name["Generate Unique PowerShell Script Name"]
    Name --> Write["Write UTF-8 BOM And Script Content"]
    Write --> Output["Create Companion Output Log"]
    Output --> Resolve["Resolve PowerShell Executable"]
    Resolve --> Build["Build Noninteractive PowerShell Command"]
    Build --> Rollback{{"Rollback Only?"}}
    Rollback -->|"Yes"| AddSwitch["Add Rollback Switch"]
    Rollback -->|"No"| Spawn["Spawn Detached Process"]
    AddSwitch --> Spawn
    Spawn --> Watch["Start Exit Watcher"]
    Watch --> Return["Return Launched Updater"]
```

### 1. Prepare The Staging Directory

The launcher calls `get_update_staging_directory` and asynchronously creates the directory with `create_dir_all`. This also covers rollback-only launches, where the reserve rollback path may not have staged a new binary.

Failure at this stage is returned as `Failed to create update staging directory`.

### 2. Create A Unique Script File

A script path is created in the staging directory using the `openframe-updater-<UUID>.ps1` naming pattern. The UUID prevents collisions between concurrent or closely spaced launches.

The script is written as a UTF-8 string prefixed with a UTF-8 byte-order mark. Windows PowerShell 5.1 can otherwise interpret the file as ANSI; the explicit marker prevents multi-byte characters from being decoded into invalid smart-quote-like syntax.

Failure to write the script is returned as `Failed to write PowerShell script`.

### 3. Prepare Output Capture

The launcher derives an output path from `transcript_path` by replacing its extension with `.out.log`. It creates that file and clones the file handle so standard output and standard error share the same destination.

This output captures parse errors and output produced before the updater begins its transcript. The source notes that these files are later pruned with updater transcripts.

### 4. Construct The PowerShell Command

The executable is resolved through `get_powershell_path`. The command is configured with:

- `-ExecutionPolicy Bypass`, so the generated script can run without changing the machine-wide policy.
- `-NoProfile`, to avoid user profile startup behavior.
- `-NonInteractive`, because the updater is a service-oriented background operation.
- `-File`, followed by the generated script path.
- Named updater arguments for the staged executable, service, state files, version, and transcript.
- `-BootMarkerWaitSecs`, populated from `BOOT_MARKER_WAIT_SECS`.

If `rollback_only` is true, the `-RollbackOnly` switch is appended.

### 5. Spawn Without A Console Window

The child receives no standard input. Standard output and standard error are directed to the shared `.out.log` file. The Windows creation flag `0x08000000` is set, corresponding to `CREATE_NO_WINDOW`, so the updater runs detached from a console.

If spawning fails, the function returns `Failed to spawn PowerShell updater`. On success, the process identifier is logged when available.

## Process Interaction

The following sequence shows the boundary between the OpenFrame client, the launcher, and the detached PowerShell updater.

```mermaid
sequenceDiagram
    participant Client as "OpenFrame Client"
    participant Launcher as "Windows Launcher"
    participant Files as "Staging And Log Files"
    participant PS as "PowerShell Updater"
    Client->>Launcher: "Call launch_updater with UpdaterParams"
    Launcher->>Files: "Create staging directory"
    Launcher->>Files: "Write UUID-named script with UTF-8 BOM"
    Launcher->>Files: "Create companion output log"
    Launcher->>PS: "Spawn with named update arguments"
    PS-->>Client: "Runs independently without a console"
    Launcher-->>Client: "Return LaunchedUpdater with exit watcher"
    PS-->>Launcher: "Exit status, if process exits first"
    Launcher->>Files: "Read final 2048 bytes of output"
    Launcher-->>Client: "Log exit status and output tail"
```

## Exit Watching And Failure Reporting

After spawning, the launcher starts `watch_exit` in a Tokio task and returns immediately. There is no fixed deadline: the source explicitly allows a cold PowerShell startup to exceed a normal watch window.

The watcher waits for the child process to exit. If waiting fails, it logs that tracking was lost and returns `None`. If waiting succeeds, it reads the companion output file, keeps at most its last 2,048 bytes, converts the bytes lossily to UTF-8, and logs the exit status together with the trimmed output tail. It then returns `Some(status)`.

This watcher is observational rather than a replacement for the updater's own result protocol. In particular, an exit observed by the watcher means the child ended while the client was still alive; it does not by itself classify the update as successful or failed.

## Files And Runtime Artifacts

| Artifact | Creation or use |
| --- | --- |
| `openframe-updater-<UUID>.ps1` | Generated in the update staging directory and supplied to PowerShell with `-File`. |
| `<transcript path with .out.log extension>` | Receives PowerShell standard output and standard error. |
| `binary_path` | Existing extracted executable passed as `-NewExePath`. |
| `update_state_path` | Update state file path passed to the script. |
| `boot_marker_path` | Boot marker path passed to the script. |
| `lkg_path` | Last-known-good path passed to the script. |
| `transcript_path` | Primary updater transcript path passed to the script. |

The launcher does not remove the generated script or output file in the shown implementation. Cleanup and transcript retention are therefore responsibilities of the broader update lifecycle.

## Rollback Behavior

Rollback is selected through `UpdaterParams.rollback_only`. The launcher still creates the staging directory and generated script before adding `-RollbackOnly` to the PowerShell command. This is important because rollback may not have a newly staged binary, but the script still needs a valid working location and the standard path arguments.

The launcher does not decide whether rollback is permitted or determine the last-known-good artifact. It passes `lkg_path`, update-state information, and the rollback switch to the Windows update script.

## Error Boundaries

The operation has two categories of failure:

1. **Synchronous launch failures**: directory creation, script writing, output-file creation, output-handle cloning, and process spawning. These are returned from `launch_updater` with contextual error messages.
2. **Post-launch observation failures**: inability to wait for the child process. These are logged by `watch_exit` and represented by `None` in the watcher result.

A PowerShell non-zero exit is not converted into a returned `launch_updater` error because the function returns after successful spawning. The exit status is instead captured asynchronously by the watcher.

## Security And Isolation Considerations

- The generated script is placed in the update staging directory rather than a shared system temporary location.
- PowerShell is launched with `-NoProfile` and `-NonInteractive` to reduce environmental variability and prevent prompts.
- Standard input is disconnected, so the updater cannot wait for interactive input from the client process.
- `CREATE_NO_WINDOW` avoids exposing a console window during service-managed updates.
- `-ExecutionPolicy Bypass` applies to this script invocation; the launcher does not change the system execution-policy configuration.
- The script path is generated with a UUID, reducing accidental path reuse.

These settings improve deterministic service execution, but the generated script and all path arguments remain part of the trusted update pipeline. Validation of update contents and policy decisions belong to the surrounding update components and the PowerShell script.

## Operational Observability

The launcher emits informational logs for:

- Beginning the Windows PowerShell launch.
- The generated script path.
- The selected PowerShell executable.
- The spawned process identifier.

It emits warnings when:

- The updater exits while the client is still alive, including the output tail.
- The child process can no longer be awaited.

The output tail is capped at 2,048 bytes to keep the warning bounded while preserving recent parse or startup diagnostics.

## Design Constraints And Maintenance Notes

- Preserve the UTF-8 BOM when changing script generation. Windows PowerShell 5.1 compatibility depends on it.
- Keep the process invocation noninteractive. A prompt would be invisible because the process has no console and no standard input.
- Avoid adding a short fixed timeout to `watch_exit`; PowerShell startup can be slow on a cold machine.
- Keep standard output and standard error directed to the same companion file so early startup failures are not lost.
- Treat the named PowerShell arguments as part of the interface with `UPDATE_SCRIPT_WINDOWS`; changes require coordinated updates to both sides.
- Preserve the distinction between launch success and updater completion. The returned `LaunchedUpdater` represents a running child and an optional observer, not a completed update result.

## Summary

Platform Updater Launcher Windows is a thin but critical process boundary for Windows client updates. It creates a uniquely named, PowerShell-compatible updater script, prepares diagnostic output capture, launches PowerShell without a visible console, and returns an asynchronous watcher for early process termination. Update policy, binary replacement, rollback mechanics, boot validation, and cleanup remain in the surrounding updater implementation; this module provides the reliable Windows launch protocol that connects those responsibilities.