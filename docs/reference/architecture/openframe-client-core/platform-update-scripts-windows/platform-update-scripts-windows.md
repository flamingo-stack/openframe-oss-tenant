# Platform Update Scripts Windows

## Overview

The Platform Update Scripts Windows module defines the PowerShell script used to replace and verify the OpenFrame client executable on Windows. It is implemented as the `UPDATE_SCRIPT_WINDOWS` Rust constant in the OpenFrame OSS Library and is embedded into the Windows updater workflow at runtime.

The script deliberately has a narrow responsibility. Rust code prepares and extracts the new executable, while PowerShell coordinates the Windows Service lifecycle, performs the executable swap, verifies that the expected version booted, and rolls back when the update cannot be completed safely.

The source component is maintained in the OpenFrame OSS Library:

- [Windows update script source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/update_scripts/windows.rs)

## Module Role

Platform Update Scripts Windows is a platform-specific implementation detail of the OpenFrame client update path. It does not expose a network endpoint, database schema, or standalone command-line interface. Instead, it supplies a script template to the client updater and receives all execution context through script parameters.

The module sits between the client-side update orchestration and the Windows Service Control Manager:

```mermaid
flowchart LR
    UpdateService["OpenFrame Client Update Service"] -->|"Starts generated script"| Script["UPDATE_SCRIPT_WINDOWS"]
    Script -->|"Stop, start, and inspect"| Scm["Windows Service Control Manager"]
    Script -->|"Move and copy executable"| Files["Executable Files"]
    Script -->|"Read and update"| State["Update State File"]
    Script -->|"Read version"| Marker["Boot Marker File"]
    Script -->|"Write diagnostics"| Transcript["PowerShell Transcript"]
```

The runtime implementation comes from the `openframe_agent_lib` artifact supplied by the OpenFrame OSS Library. In this repository, the script is consumed by the Windows client application rather than compiled as a tenant service of its own.

## Responsibilities And Boundaries

### Responsibilities

The script is responsible for:

- Validating the staged executable and installed target executable.
- Locating and stopping the named Windows service.
- Waiting until the service has fully stopped before touching its executable.
- Moving the installed executable to a `.prev` reserve.
- Copying the staged executable into the target path.
- Removing a stale boot marker before restart.
- Starting the service and checking that it reaches the `Running` state.
- Waiting for the boot marker to report the requested target version.
- Stamping update progress and failure information in the update state file.
- Restoring a last-known-good or pre-swap executable after a post-swap failure.
- Cleaning up the staged executable and closing an optional transcript.

### Non-Responsibilities

The script does not:

- Download update artifacts.
- Extract archives.
- Decide whether an update is available.
- Compile or transform the executable.
- Implement the client update policy.
- Persist the full update state model independently of the existing state file.
- Discover service names or target paths.

Those concerns are supplied by the surrounding client update and platform layers. The script operates on the paths and values passed to it.

## Inputs

The script accepts the following parameters:

| Parameter | Purpose |
| --- | --- |
| `NewExePath` | Path to the staged executable that will be installed. |
| `ServiceName` | Windows service to stop and restart. |
| `TargetExe` | Path of the currently installed executable. |
| `UpdateStatePath` | JSON state file used to record update phases and errors. |
| `TargetVersion` | Version expected in the post-start boot marker. |
| `BootMarkerPath` | File written by the client after it boots successfully. |
| `LkgPath` | Last-known-good executable reserve used for rollback when available. |
| `TranscriptPath` | Optional PowerShell transcript destination. |
| `BootMarkerWaitSecs` | Maximum wait for the expected boot marker, defaulting to 90 seconds. |
| `RollbackOnly` | Switch that skips normal installation and enters rollback handling. |

`ErrorActionPreference` is set to `Stop`, so terminating errors enter the common failure path. The script also uses a `finally` block to stop transcription when transcription was requested.

## Update Lifecycle

A successful update follows a strict sequence. The executable is not replaced until validation and service-stop checks have completed.

```mermaid
flowchart TD
    Start["Start updater"] --> Input["Validate staged and target executables"]
    Input --> Size["Validate staged executable size"]
    Size --> Service["Find and stop Windows service"]
    Service --> WaitStop["Wait for service to stop"]
    WaitStop --> Swap["Move target to pre-swap reserve"]
    Swap --> Copy["Copy staged executable to target"]
    Copy --> Marker["Remove stale boot marker"]
    Marker --> StartService["Start Windows service"]
    StartService --> Running["Verify service is running"]
    Running --> Version["Wait for expected boot marker"]
    Version --> Phase["Stamp verifying phase"]
    Phase --> Cleanup["Remove staged executable"]
    Cleanup --> Success["Exit successfully"]
```

### Validation

Before stopping the service, the script checks that both `NewExePath` and `TargetExe` exist. It then rejects staged executables smaller than 100 KB. This is a corruption guard rather than a format validation step: the script does not inspect the executable's PE structure or signature.

The service must also exist. A missing service is treated as an update failure before the binary swap, which means no rollback is required.

### Service Quiescence

If the service is not already stopped, the script calls `Stop-Service` with force enabled. It polls the service state for up to 30 seconds and waits an additional two seconds after the stopped state is observed. The delay gives processes and file handles time to settle before the target executable is moved.

### Binary Replacement

The existing executable is moved to `TargetExe.prev`, and the staged executable is copied to `TargetExe`. The `$SwapReached` flag is set immediately after the move succeeds. That flag determines whether later failures require rollback.

The boot marker is removed before starting the service. This prevents an old marker from being mistaken for proof that the new binary booted.

### Startup Verification

After `Start-Service`, the script waits briefly and checks for the `Running` state. If a boot marker path and target version are supplied, it polls for up to `BootMarkerWaitSecs`, checking every two seconds.

The update is accepted only when the marker content exactly matches `TargetVersion`. A marker containing a different version is reported as evidence that the wrong binary booted and causes failure. If no marker path or target version is provided, the boot-marker check is explicitly skipped and treated as successful.

On success, the script stamps the `verifying` phase and removes the staged executable.

## Failure And Rollback

The failure path distinguishes errors that occur before and after the executable swap.

```mermaid
flowchart TD
    Failure["Update failure"] --> Swapped{{"Binary swap reached?"}}
    Swapped -->|"No"| PreSwap["Stamp failed phase"]
    PreSwap --> RestartOld["Restart untouched service when needed"]
    RestartOld --> RemoveStage["Remove staged executable"]
    Swapped -->|"Yes"| Uninstalled{{"Update state still exists?"}}
    Uninstalled -->|"No"| StandDown["Stand down without touching service"]
    StandDown --> RemoveStage
    Uninstalled -->|"Yes"| StopForRollback["Stop service for rollback"]
    StopForRollback --> Reserve["Choose last-known-good or pre-swap reserve"]
    Reserve --> Restore["Restore executable with retries"]
    Restore --> RestoreOK{{"Restore succeeded?"}}
    RestoreOK -->|"Yes"| RolledBack["Stamp rolled_back phase"]
    RolledBack --> RestartRestored["Start and verify restored service"]
    RestartRestored --> RemoveStage
    RestoreOK -->|"No"| Failed["Stamp failed phase with rollback error"]
    Failed --> RestartCurrent["Attempt restart with current binary"]
    RestartCurrent --> RemoveStage
```

### Pre-Swap Failure

If validation, service discovery, service stopping, or another operation fails before the target executable is moved, the script:

1. Records the failure in the update state file.
2. Attempts to restart the service if it is present and not running.
3. Removes the staged executable.
4. Exits with status `1`.

The installed binary remains untouched.

### Post-Swap Failure

If the swap has been reached, the script first tries to stop the service. It then selects a restore source in this order:

1. `LkgPath`, when it exists.
2. `TargetExe.prev`, when the last-known-good reserve is unavailable.

The current target is moved to `TargetExe.bad` when possible, the reserve is copied into place, and the temporary bad copy is removed. Restoration is attempted up to three times with a two-second delay between attempts.

The `rolled_back` phase is written before the restored service starts. This ordering ensures that the first boot of the restored client sees the final rollback phase. The service must reach `Running` within 30 seconds for rollback to be considered complete.

If restoration or restart fails, the script records a `failed` phase containing both the original failure and rollback failure. It then makes a final best-effort attempt to start the service with whichever executable is currently in place.

### Uninstallation During An Update

`Test-AgentUninstalled` checks whether the update state file disappeared while the update was running. Unless `RollbackOnly` is active, that condition is interpreted as an agent uninstall in progress. The script removes the staged executable, avoids further service changes, and exits with status `1`.

This guard prevents an update process from reviving or replacing an installation that another workflow has deliberately removed.

## State File Handling

`Set-UpdatePhase` updates the existing JSON state file rather than creating a new state document. It writes through a temporary file and replaces the original with `Move-Item`, reducing the chance of leaving a partially written state file.

When a reason is recorded, the script:

- Converts non-ASCII characters to `?` because the PowerShell `Set-Content` behavior may use the ANSI code page while the Rust reader expects UTF-8.
- Limits the sanitized reason to 1,000 characters.
- Prefixes the reason with the active PowerShell version.
- Stores the result as `last_error`.

State updates are best effort. If reading, serializing, or replacing the state file fails, the script writes a diagnostic line but continues the surrounding update or rollback flow.

## Compatibility And Diagnostics

The script targets Windows PowerShell 3.0 or later. Its comments explicitly avoid PowerShell 5.0-only commands such as `New-Guid` and `Expand-Archive`. Archive extraction is therefore outside this module and must already be complete before `NewExePath` is supplied.

Diagnostics are emitted with `Write-Output`. When `TranscriptPath` is present, `Start-Transcript` captures the session and `Stop-Transcript` is attempted in the `finally` block. Transcript setup and teardown failures are intentionally swallowed so logging problems do not obscure the primary update result.

`Get-ErrorReason` supplements the top-level PowerShell error with the deepest available inner exception. This is particularly important for `Start-Service`, where the underlying Win32 reason can otherwise be hidden behind a generic PowerShell message.

## Component Interaction

The module has one public Rust component, `UPDATE_SCRIPT_WINDOWS`, but its generated script interacts with several runtime resources.

```mermaid
sequenceDiagram
    participant Updater as OpenFrame Client Updater
    participant Script as Windows PowerShell Script
    participant SCM as Windows Service Manager
    participant Disk as Executable and State Files
    Updater->>Script: Provide paths, service name, and target version
    Script->>Disk: Validate staged and installed executables
    Script->>SCM: Stop service
    SCM-->>Script: Stopped state
    Script->>Disk: Move target to reserve
    Script->>Disk: Copy staged executable to target
    Script->>SCM: Start service
    SCM-->>Script: Running state
    Script->>Disk: Read boot marker
    Disk-->>Script: Report running version
    Script->>Disk: Stamp verifying phase and remove staged file
    Script-->>Updater: Exit status and transcript output
```

## Rollback Source Selection

The reserve strategy intentionally prefers the last-known-good executable over the immediate pre-swap copy. The former represents a known bootable version maintained by the broader update lifecycle. The latter provides a local fallback when no last-known-good reserve is available.

```mermaid
flowchart LR
    Failure["Post-swap failure"] --> Lkg{{"Last-known-good exists?"}}
    Lkg -->|"Yes"| LkgReserve["Use LkgPath"]
    Lkg -->|"No"| Previous{{"Pre-swap copy exists?"}}
    Previous -->|"Yes"| PreviousReserve["Use TargetExe.prev"]
    Previous -->|"No"| NoReserve["Rollback unavailable"]
    LkgReserve --> Restore["Copy reserve to TargetExe"]
    PreviousReserve --> Restore
```

## Operational Invariants

The implementation relies on the following invariants:

- The staged executable is never installed before it passes existence and size checks.
- The target executable is preserved before the new executable is copied.
- A stale boot marker is removed before service startup.
- A successful service start is not sufficient by itself when boot-marker verification is configured.
- The update state is marked `rolled_back` before the restored client starts.
- A failure before the swap does not trigger binary restoration.
- A failure after the swap attempts restoration before declaring the update irrecoverable.
- Temporary staged artifacts are removed on both success and failure paths.
- An uninstall detected through a missing state file prevents further service manipulation.

## Failure Modes And Observability

| Failure condition | Observable behavior | Recovery behavior |
| --- | --- | --- |
| Staged executable missing | Update fails before service stop | State is marked failed and staged cleanup is attempted. |
| Staged executable smaller than 100 KB | Update fails before swap | Installed executable is preserved. |
| Service missing | Update fails before swap | No binary rollback is needed. |
| Service cannot stop within 30 seconds | Update fails before swap | The untouched service is restarted when possible. |
| Copy or start failure after swap | Update enters rollback | Reserve restoration is attempted up to three times. |
| Wrong boot-marker version | Update fails after swap | The previous working executable is restored when possible. |
| Boot marker timeout | Update fails after swap | Rollback is attempted and the failure is recorded. |
| State file disappears | Update stands down | Staged executable is removed without touching the service. |
| Rollback cannot restore or restart | Update is marked failed | A final best-effort service restart is attempted. |
| Transcript cannot start | No transcript is produced | Update continues normally with standard output diagnostics. |

## Integration With The OpenFrame Client

The module is part of the Windows implementation of the OpenFrame client update pipeline. The surrounding client code is expected to:

1. Obtain and validate an update package.
2. Extract the new Windows executable to a staging path.
3. Create or update the state file and reserve paths.
4. Invoke the generated PowerShell script with the required parameters.
5. Interpret the process exit status and state phase.
6. Perform later cleanup of reserves and update leftovers according to the broader update policy.

The script reports local execution facts, but it does not define the complete update state machine. Consumers should treat `verifying`, `rolled_back`, and `failed` as state transitions coordinated with the client update services.

## Maintenance Guidance

Changes to this module should preserve the following constraints:

- Keep the script compatible with Windows PowerShell 3.0 unless the supported client baseline changes.
- Keep archive handling outside the script.
- Preserve the pre-swap reserve until the broader cleanup process determines it is safe to remove.
- Preserve the missing-state-file uninstall guard.
- Keep state-file reasons ASCII-safe and bounded.
- Update both success and rollback paths when changing service lifecycle behavior.
- Ensure every newly introduced failure after the swap sets or preserves `$SwapReached` semantics correctly.
- Keep the boot-marker check strict when a target version is supplied.
- Retain transcript cleanup in the `finally` block.

## Summary

Platform Update Scripts Windows is the transactional Windows executable replacement script for the OpenFrame client. Its core design is conservative: validate first, stop the service cleanly, preserve the current binary, install the staged binary, verify the actual booted version, and restore a reserve when the new client cannot prove it started correctly. The single exported Rust constant, `UPDATE_SCRIPT_WINDOWS`, packages this behavior for use by the client updater while keeping Windows-specific service and filesystem operations isolated from the higher-level update orchestration.
