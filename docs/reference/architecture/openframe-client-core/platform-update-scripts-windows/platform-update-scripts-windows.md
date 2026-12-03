# Platform Update Scripts Windows

## Overview

The Platform Update Scripts Windows module provides the embedded PowerShell self-update script used by the Windows OpenFrame client. Its only exported component, `UPDATE_SCRIPT_WINDOWS`, is a Rust string constant containing the complete updater workflow.

The script is intentionally narrow: Rust prepares and extracts the replacement executable, while PowerShell coordinates the Windows service lifecycle, swaps the executable, verifies the booted version, records update state, and restores a reserve binary when the update fails. The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs as part of the `openframe-client` service.

[View the verified source file in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/update_scripts/windows.rs).

## Module Context

Platform Update Scripts Windows belongs to the OpenFrame client platform layer. It complements the platform-specific updater launchers and the client update services that prepare update context and invoke the generated script.

The module does not download releases, extract archives, install Windows services, or decide whether an update is applicable. Those responsibilities remain outside the script. The script receives paths and identifiers as parameters and performs the privileged, Windows-specific transition.

```mermaid
flowchart LR
    UpdateService["OpenFrame Client Update Service"] --> Launcher["Windows Updater Launcher"]
    Launcher --> Script["UPDATE_SCRIPT_WINDOWS"]
    Script --> Service["Windows Service"]
    Script --> Binary["Target Executable"]
    Script --> State["Update State File"]
    Script --> Marker["Boot Marker"]
    Script --> Reserve["Last-Known-Good or Previous Binary"]
```

The implementation is consumed through the OpenFrame OSS Library dependency pinned by this repository at version `7.0.11`. The source component is Rust, but the generated runtime artifact is a Windows PowerShell script.

## Responsibilities And Boundaries

### Responsibilities

- Accept the replacement executable, target executable, service, state, and verification paths as parameters.
- Optionally start a PowerShell transcript for diagnostics.
- Validate that the replacement and target executables exist.
- Reject a replacement executable smaller than 100 KB as likely corrupted.
- Stop the Windows service and wait for a confirmed stopped state.
- Move the current executable to a `.prev` reserve and copy the replacement into place.
- Start the service and verify that it reaches the `Running` state.
- Confirm that the new process reports the requested target version through a boot marker.
- Stamp update phases such as `verifying`, `rolled_back`, and `failed` in the update state file.
- Roll back from the last-known-good reserve or pre-swap copy after a post-swap failure.
- Avoid modifying the service when the agent was uninstalled during the update.
- Remove the staged replacement executable after success or failure.

### Explicit Non-Responsibilities

- Release discovery and download.
- Archive extraction.
- Update policy or eligibility decisions.
- Creation of the Windows service.
- Persistence of the initial update state record.
- Selection of the last-known-good binary.

These boundaries make the script a transaction executor rather than a complete update manager.

## Inputs And Outputs

### Script Parameters

| Parameter | Type | Purpose |
| --- | --- | --- |
| `NewExePath` | String | Staged replacement executable to install. |
| `ServiceName` | String | Windows service that hosts the client. |
| `TargetExe` | String | Executable currently used by the service. |
| `UpdateStatePath` | String | JSON state file whose phase and error fields are updated. |
| `TargetVersion` | String | Version expected in the boot marker. |
| `BootMarkerPath` | String | File written by the newly started client to identify its version. |
| `LkgPath` | String | Last-known-good executable reserve used for rollback. |
| `TranscriptPath` | String | Optional PowerShell transcript destination. |
| `BootMarkerWaitSecs` | Integer | Maximum wait for the expected boot marker, defaulting to 90 seconds. |
| `RollbackOnly` | Switch | Forces rollback behavior without attempting a normal update. |

### Observable Outputs

The script emits human-readable progress and failure messages through PowerShell output. It returns exit code `0` after a verified update and exit code `1` after a failed update, including failures where rollback also fails.

When a transcript path is provided, the script attempts to capture the complete PowerShell session. Transcript initialization and shutdown are best effort so diagnostic capture does not replace update recovery.

## Architecture

The module has one public value and several private PowerShell functions embedded inside that value. The Rust layer supplies the script text; the Windows process executes the text later with runtime parameters.

```mermaid
flowchart TD
    RustConst["Rust UPDATE_SCRIPT_WINDOWS constant"] --> PowerShell["PowerShell 3.0 or newer"]
    PowerShell --> InputValidation["Input and executable validation"]
    InputValidation --> ServiceStop["Stop and drain Windows service"]
    ServiceStop --> BinarySwap["Move current binary and copy replacement"]
    BinarySwap --> ServiceStart["Start service"]
    ServiceStart --> BootCheck["Verify service state and boot marker"]
    BootCheck --> Success["Stamp verifying and exit 0"]
    BinarySwap --> Rollback["Rollback path on failure"]
    ServiceStart --> Rollback
    BootCheck --> Rollback
    Rollback --> Recovery["Restore reserve and restart service"]
    Rollback --> Failed["Stamp failed when recovery fails"]
```

### Compatibility Strategy

The script explicitly targets Windows PowerShell 3.0 or newer. It uses `ConvertFrom-Json`, `Get-Content -Raw`, and broadly compatible file and service cmdlets. It avoids PowerShell 5.0-only commands such as `New-Guid` and `Expand-Archive`, because archive extraction is deliberately performed before this script runs.

The script also normalizes update failure reasons to printable ASCII before writing them into the JSON state file. This avoids producing an encoding that the Rust state reader could reject as invalid UTF-8.

## Normal Update Flow

The normal path is ordered to minimize the time during which the service is unavailable and to ensure that the running process is the exact version requested by the update context.

```mermaid
sequenceDiagram
    participant Launcher as Windows Updater Launcher
    participant Script as PowerShell Updater
    participant Service as Windows Service
    participant Files as Executable and State Files
    participant Client as Updated Client
    Launcher->>Script: Pass paths, service name, and target version
    Script->>Files: Validate staged and target executables
    Script->>Service: Stop service
    Service-->>Script: Stopped state
    Script->>Files: Move target to .prev and copy staged executable
    Script->>Files: Remove old boot marker
    Script->>Service: Start service
    Service-->>Script: Running state
    Client->>Files: Write target version to boot marker
    Script->>Files: Read and compare boot marker
    Script->>Files: Stamp verifying phase and remove staged file
    Script-->>Launcher: Exit 0
```

### Validation

Before touching the service, the script verifies that both `NewExePath` and `TargetExe` exist. It then checks the staged file size and rejects files smaller than 100 KB. This is a corruption guard, not a complete authenticity or integrity check.

### Service Stop And Drain

The script locates the service by `ServiceName`. If it is not already stopped, it calls `Stop-Service -Force` and polls for up to 30 seconds. After the stopped state is observed, it waits an additional two seconds to allow file handles and process resources to settle.

A missing service or a service that does not stop within the timeout is treated as a pre-swap failure. The existing executable remains in place, and the script attempts to restart the untouched service.

### Executable Swap

The current executable is moved to `TargetExe.prev`, and the staged executable is copied to `TargetExe`. The `$SwapReached` internal flag is set immediately after the move succeeds. That flag determines whether a later error requires rollback.

Before starting the service, an existing boot marker is removed. This prevents a stale marker from being mistaken for evidence that the new binary started.

### Startup Verification

The script starts the service, waits three seconds, and confirms that its status is `Running`. If a boot marker path and target version are supplied, it polls for up to `BootMarkerWaitSecs` seconds in two-second intervals.

The update succeeds only when the marker content exactly matches `TargetVersion`. A marker reporting another version is called out as a wrong-binary boot and causes failure. If no marker path or target version is supplied, the boot-marker check is skipped and the service-state check is the available verification.

After verification, the script stamps the `verifying` phase, removes the staged executable, and exits successfully.

## Rollback And Failure Handling

Every failure is converted into a diagnostic reason. `Get-ErrorReason` starts with the PowerShell error record and then walks through nested exceptions to include the innermost Windows service error when it is not already present.

```mermaid
flowchart TD
    Failure["Any update failure"] --> Uninstalled{{"Agent uninstalled during update?"}}
    Uninstalled -->|"Yes"| StandDown["Remove staged file and stand down"]
    Uninstalled -->|"No"| Swapped{{"Binary swap reached?"}}
    Swapped -->|"No"| PreSwap["Stamp failed and restart untouched service"]
    Swapped -->|"Yes"| StopForRollback["Stop service if needed"]
    StopForRollback --> Restore["Restore last-known-good or .prev reserve"]
    Restore --> RestoreOk{{"Restore succeeded?"}}
    RestoreOk -->|"Yes"| RolledBack["Stamp rolled_back and restart restored service"]
    RestoreOk -->|"No"| RollbackFailed["Stamp failed and attempt service restart"]
    StandDown --> ExitFailure["Exit 1"]
    PreSwap --> ExitFailure
    RolledBack --> ExitFailure
    RollbackFailed --> ExitFailure
```

### Uninstallation Race

`Test-AgentUninstalled` checks whether the update state file disappeared while the update was running. When this occurs outside rollback-only mode, the script assumes an uninstall owns the machine state. It removes the staged executable and exits without stopping, restoring, or restarting the service.

### Pre-Swap Failure

If the failure occurs before the executable move, no rollback is required. The script stamps `failed`, attempts to start the service if it is not running, removes the staged executable, and exits with code `1`.

### Post-Swap Failure

After the swap flag is set, the script first stops the service if necessary. It then attempts restoration up to three times. The preferred source is `LkgPath` when it exists; otherwise the script uses `TargetExe.prev`.

Restoration is performed by moving the current target to `TargetExe.bad`, copying the reserve to `TargetExe`, and removing the temporary `.bad` file. Once restoration succeeds, the script stamps `rolled_back` before restarting the service. This ordering ensures that the restored client's first boot observes the final recovery phase.

The restored service must reach `Running` within 30 seconds. If rollback or restart fails, the script stamps `failed` with both the original failure and rollback failure, then makes one final attempt to start the service with whatever binary is currently in place.

## Update State Semantics

`Set-UpdatePhase` updates the existing JSON document atomically through a temporary file and `Move-Item`. It always writes the requested phase when the state file exists. On failure, it also writes a bounded `last_error` value prefixed with the PowerShell version.

The script uses these phases directly:

| Phase | Meaning |
| --- | --- |
| `verifying` | The replacement is running and the updater is completing post-start checks. |
| `rolled_back` | The replacement failed, a reserve was restored, and the service restarted successfully. |
| `failed` | The update or its recovery failed, or a pre-swap failure occurred. |

If state stamping itself fails, the script writes a diagnostic message to PowerShell output and continues with the surrounding success or recovery logic. State persistence therefore improves observability without hiding the primary update result.

## File And Reserve Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Staged
    Staged --> Swapped: Target moved to .prev
    Swapped --> Verified: Service running and marker matches
    Verified --> Clean: Staged file removed
    Swapped --> Restoring: Startup or marker failure
    Restoring --> RolledBack: Reserve copied to target
    RolledBack --> Clean: Service restarted
    Restoring --> Failed: Restore or restart fails
    Staged --> Failed: Validation or stop failure
    Failed --> Clean: Staged file removed
```

The principal file roles are:

- Staged replacement: `NewExePath`, removed after the attempt.
- Active executable: `TargetExe`, the file used by the service.
- Pre-swap reserve: `TargetExe.prev`, created when the old executable is moved.
- Last-known-good reserve: `LkgPath`, preferred for rollback when available.
- Temporary failed target: `TargetExe.bad`, used only during restoration and removed afterward.
- Update state: `UpdateStatePath`, used for phase and error reporting.
- Boot marker: `BootMarkerPath`, used to prove that the requested version booted.
- Transcript: `TranscriptPath`, optional diagnostic output.

## Operational Considerations

### Privileges

The invoking updater must have sufficient Windows privileges to stop and start the named service and to modify the executable and state-file locations. Access-denied errors are preserved in failure diagnostics when available.

### Timeouts

The service-stop and rollback-start loops each allow up to 30 seconds. Boot verification uses `BootMarkerWaitSecs`, whose default is 90 seconds. These timers are independent: a service can reach `Running` quickly and still fail if it does not report the expected version within the boot-marker window.

### Recovery Guarantees

The script provides best-effort recovery rather than an absolute atomic filesystem transaction. It retries reserve restoration three times, records rollback failures, and attempts a final service restart. Operators should treat exit code `1`, a `failed` phase, or a missing expected boot marker as requiring follow-up.

### Diagnostics

The most useful evidence is the PowerShell output or transcript, the update state JSON, the service status, the boot marker contents, and the presence of `.prev` or `.bad` files. The output distinguishes validation, service lifecycle, swap, boot verification, rollback, and restart failures.

## Testing And Maintenance Guidance

Changes to the embedded script should preserve the following invariants:

1. The old executable is not discarded before the replacement has booted successfully.
2. A stale boot marker cannot satisfy a new update.
3. A failure before the swap does not overwrite the untouched executable.
4. A post-swap failure attempts restoration before starting the service again.
5. Uninstallation during an update does not cause the updater to resurrect or modify the service.
6. Update-state writes remain readable as UTF-8 JSON by the Rust client.
7. The script remains compatible with the documented Windows PowerShell baseline.
8. Temporary staged and failed files are cleaned up on all terminal paths where cleanup is safe.

Recommended validation scenarios include a missing staged executable, a too-small staged file, a missing service, a service that refuses to stop, a successful update with a matching marker, a wrong-version marker, a missing marker, a failed post-swap start, a successful reserve restoration, a failed restoration, and deletion of the state file during the update.

## Summary

Platform Update Scripts Windows is the Windows transaction boundary for OpenFrame client self-updates. It combines conservative validation, explicit service lifecycle control, executable replacement, version-aware boot verification, durable phase reporting, and reserve-based rollback. The surrounding Rust client remains responsible for preparing the update, while this embedded PowerShell script performs the platform-specific swap and recovery operations.
