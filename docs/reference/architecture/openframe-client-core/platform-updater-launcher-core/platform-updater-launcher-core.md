# Platform Updater Launcher Core

## Overview

The Platform Updater Launcher Core module defines the platform-neutral contract for handing an OpenFrame client update to a separate updater process. It belongs to the OpenFrame client runtime supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library, pinned by this repository at version `v0.0.5` for the Cargo dependency.

The module does not perform the binary replacement itself. Instead, it packages the update inputs in `UpdaterParams`, delegates process creation to a platform-specific `launch_updater` implementation, and returns a `LaunchedUpdater` handle describing whether the child updater can be watched by the current process.

The module source is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/updater_launcher/mod.rs).

## Responsibilities

Platform Updater Launcher Core has four primary responsibilities:

- Define the complete parameter set required by an updater process.
- Expose one platform-specific `launch_updater` function through conditional compilation.
- Represent the result of launching an updater without assuming that every operating system permits lifecycle monitoring.
- Preserve update and rollback context across the handoff from the running client to the detached updater.

The module is intentionally small. Update validation, version policy, staging, state management, last-known-good handling, and cleanup belong to neighboring client services and platform modules rather than to this contract layer.

## Position In the Client Runtime

The client update service prepares an update and eventually invokes the platform launcher. The launcher then starts an updater that can continue after the client service stops. The updater consumes the paths and metadata supplied by `UpdaterParams`, while the running client may optionally observe the child process through `LaunchedUpdater.exit_watch`.

```mermaid
flowchart LR
    UpdateService["OpenFrame Client Update Service"] -->|"builds update context"| Params["UpdaterParams"]
    Params --> Launcher["Platform Updater Launcher Core"]
    Launcher -->|"Linux"| Linux["Linux Launcher"]
    Launcher -->|"macOS"| MacOS["macOS Launcher"]
    Launcher -->|"Windows"| Windows["Windows Launcher"]
    Linux --> Result["LaunchedUpdater"]
    MacOS --> Result
    Windows --> Result
    Result -->|"optional child exit watch"| UpdateService
```

## Core Data Structures

### `UpdaterParams`

`UpdaterParams` is the input contract for all platform-specific launchers. It contains the executable paths, service identity, update bookkeeping paths, target version, and rollback controls needed to run an update independently of the client process.

| Field | Type | Purpose |
| --- | --- | --- |
| `binary_path` | `PathBuf` | Path to the newly staged or otherwise selected updater binary. |
| `target_exe` | `PathBuf` | Executable that the update operation targets. |
| `service_name` | `String` | Service identity used when stopping, restarting, or supervising the client. |
| `update_state_path` | `String` | Persistent state location used to communicate update progress across process boundaries. |
| `target_version` | `String` | Canonical version the updater should install or verify. |
| `boot_marker_path` | `PathBuf` | Marker used to coordinate post-update boot validation. |
| `lkg_path` | `PathBuf` | Last-known-good anchor used by recovery and rollback behavior. |
| `transcript_path` | `PathBuf` | Location for updater execution diagnostics. |
| `rollback_only` | `bool` | Selects recovery behavior that rolls back instead of installing a new version. |

The structure deliberately uses filesystem paths rather than open file handles or service objects. This makes the handoff serializable through command-line arguments or generated scripts and lets the updater outlive the client process.

### `LaunchedUpdater`

`LaunchedUpdater` contains one field, `exit_watch`:

- `Some(JoinHandle<Option<ExitStatus>>)` means the launcher created a child process that the client can monitor asynchronously.
- `None` means the updater was handed to an operating-system supervisor or cannot be watched reliably by the current process.
- The nested `Option<ExitStatus>` distinguishes a successfully observed process exit from a failure to wait for the process.

This three-state representation avoids treating “not directly watchable” as “launch failed.” Launch success is reported by the outer `Result`; observability is reported independently by `exit_watch`.

## Platform Dispatch

Conditional compilation selects exactly one implementation for the target operating system:

```mermaid
flowchart TD
    Call["launch_updater(params)"] --> Target{{"Target Operating System"}}
    Target -->|"Linux"| Linux["linux::launch_updater"]
    Target -->|"macOS"| MacOS["macos::launch_updater"]
    Target -->|"Windows"| Windows["windows::launch_updater"]
    Linux --> LinuxResult["Result<LaunchedUpdater>"]
    MacOS --> MacOSResult["Result<LaunchedUpdater>"]
    Windows --> WindowsResult["Result<LaunchedUpdater>"]
```

The public API remains consistent across platforms even though the process ownership model differs:

| Platform | Launch strategy | Watch behavior |
| --- | --- | --- |
| Linux | The current implementation reports that the updater is not yet implemented and directs callers toward a systemd service restart path. | No updater handle is returned because launch fails. |
| macOS | Writes a shell updater and a temporary launchd plist into the update staging directory, removes a stale updater job, and loads the plist with `launchctl`. | `exit_watch` is `None`; launchd owns the one-shot job and failures are expected to be discovered during a later boot. |
| Windows | Writes a UTF-8 BOM-prefixed PowerShell updater, starts PowerShell without creating a visible console window, redirects output, and passes update arguments explicitly. | `exit_watch` is `Some(...)`, backed by an asynchronous child-process watcher with no fixed deadline. |

The Linux behavior is an important operational boundary: the shared contract exists, but the current Linux implementation intentionally returns an error rather than silently claiming that an update was launched.

## Launch Handoff Flow

The following flow describes the common contract and the platform-specific handoff. The exact replacement and rollback operations are performed by the generated platform updater scripts or service integration, not by this module.

```mermaid
sequenceDiagram
    participant Service as Update Service
    participant Core as Launcher Core
    participant OS as Operating System
    participant Updater as Detached Updater
    Service->>Core: Provide UpdaterParams
    Core->>OS: Select platform launch implementation
    OS->>Updater: Create or schedule updater process
    OS-->>Core: Return launch result
    Core-->>Service: Return LaunchedUpdater
    alt Child process is watchable
        Core-->>Service: Provide asynchronous exit watch
        Updater-->>Service: Exit status becomes available
    else Supervisor owns the updater
        Core-->>Service: Return no exit watch
        Updater->>OS: Continue after client shutdown
    end
```

## Update And Rollback Context

`UpdaterParams` carries the state needed to make an update resilient to service shutdown and restart:

1. The update service validates the requested version and rejects requests that are already satisfied or violate downgrade policy.
2. The update service records an update state and prepares the target binary and recovery paths.
3. The launcher receives the binary, target executable, service name, state path, target version, boot marker, last-known-good path, transcript path, and rollback mode.
4. The platform-specific launcher creates a detached or supervised updater process.
5. The updater can stop or restart the client service, replace the target executable, write boot markers, and use the last-known-good path during recovery.
6. On platforms with direct process observation, the client can consume the exit watch. On platforms supervised by the operating system, post-boot state and transcripts provide the durable outcome.

```mermaid
flowchart TD
    Request["Update Request"] --> Validate["Validate Version And Policy"]
    Validate --> Stage["Stage Binary And Prepare State"]
    Stage --> Build["Build UpdaterParams"]
    Build --> Launch["Launch Platform Updater"]
    Launch --> Stop["Updater Stops Or Suspends Client Service"]
    Stop --> Replace["Updater Replaces Target Executable"]
    Replace --> Boot["Updater Writes Boot And Recovery Markers"]
    Boot --> Healthy{{"Post-Update Boot Healthy?"}}
    Healthy -->|"Yes"| Promote["Promote Last-Known-Good State"]
    Healthy -->|"No"| Rollback["Run Rollback Using Recovery Context"]
    Promote --> Complete["Update Complete"]
    Rollback --> Complete
```

## Platform Behavior Details

### Linux

The Linux launcher currently logs that a shell updater is being requested and returns an error indicating that a Linux updater has not yet been implemented. The stated fallback is a systemd service restart path. Callers must therefore treat a Linux launch error as a real failure and rely on the surrounding update-service behavior for retry or status handling.

### macOS

The macOS launcher creates a uniquely named shell script in the update staging directory, marks it executable, and embeds the `UpdaterParams` values into a temporary launchd plist. Before loading the job, it removes a previous job with the same label so a failed earlier attempt does not leave a conflicting launchd entry.

The plist is loaded through `launchctl`. Once loaded, launchd owns the job, allowing the updater to continue while the client service is stopped. Because the client does not retain a directly watchable child process, the launcher returns `LaunchedUpdater { exit_watch: None }` after successful scheduling.

### Windows

The Windows launcher creates a uniquely named PowerShell script beside the staged update material. It prefixes the script with a UTF-8 BOM so Windows PowerShell 5.1 interprets non-ASCII content correctly. It also creates an output log, redirects standard output and standard error to that file, and invokes PowerShell with non-interactive, no-profile, execution-policy-bypass options.

The updater receives the update context as named arguments. The launcher adds `-RollbackOnly` only when requested. It starts the process with a hidden-window creation flag and creates an asynchronous watcher for the child process. There is no fixed watcher deadline because a cold PowerShell startup may exceed a short polling window.

## Failure And Observability Model

There are two separate failure points:

- **Launch failure:** returned as an error from `launch_updater`. Examples include inability to create the staging directory, write the generated script, set permissions, write the plist, load launchd, or spawn PowerShell.
- **Updater outcome:** occurs after launch and is represented by the child exit watch where available, or by durable state, boot markers, recovery files, and transcripts where an operating-system supervisor owns the updater.

The caller should not infer updater success solely from a successful `Result`. A successful result means that the platform handoff was accepted. The actual update outcome is determined by the updater workflow and subsequent client boot reconciliation.

## Security And Reliability Considerations

- The launcher passes explicit paths and service metadata to the updater rather than relying on the updater to rediscover mutable client configuration.
- Generated scripts are placed in the configured update staging area and, on macOS, are explicitly marked executable.
- Windows execution uses a controlled PowerShell invocation with no profile and no interactive console, reducing environmental variability.
- The update state, boot marker, last-known-good path, and transcript path provide recovery evidence across process and service restarts.
- Platform-specific launchers must preserve the `UpdaterParams` contract when adding new operating-system implementations; changing path semantics can break rollback or post-boot validation.
- A platform implementation should return an error when it cannot establish a valid handoff rather than returning a successful `LaunchedUpdater` with incomplete context.

## Extension Guidance

When adding another platform or changing an existing launcher:

1. Implement `launch_updater(UpdaterParams) -> Result<LaunchedUpdater>` in a platform-gated module.
2. Preserve all updater parameters, including rollback and recovery paths.
3. Decide explicitly whether the operating system owns the updater process or whether the client can wait for it.
4. Return `exit_watch: None` when direct observation is unavailable, rather than fabricating a watcher.
5. Ensure generated scripts and command arguments are safe for paths containing spaces and non-ASCII characters.
6. Keep durable update state and transcript behavior compatible with the client’s post-restart reconciliation.
7. Add the platform module export under the same `updater_launcher` namespace so callers retain one cross-platform API.

## Relationship To The OpenFrame Client

Platform Updater Launcher Core is one part of the OpenFrame client’s update path. It is downstream of update preparation and upstream of operating-system-specific updater execution. The broader client also contains update-state, cleanup, service-management, last-known-good, and client-information services; those responsibilities should remain separated from this launcher contract.

At runtime, this code is supplied by the OpenFrame OSS Library’s `openframe_agent_lib` artifact and assembled into the client application in this repository. The repository’s dependency facts pin that Cargo artifact at `v0.0.5`; the Maven service artifacts are separate server-side deliverables and are not required to implement this Rust launcher contract.

## Summary

Platform Updater Launcher Core provides a stable, cross-platform boundary for transferring an OpenFrame client update to a process that can survive client shutdown. `UpdaterParams` carries the update and recovery context, while `LaunchedUpdater` reports the handoff and the degree of process observability. macOS delegates ownership to launchd, Windows starts and watches PowerShell, and Linux currently reports that its implementation is unavailable. This separation lets update policy and recovery services remain platform-neutral while the launch mechanics stay isolated in platform-specific modules.
