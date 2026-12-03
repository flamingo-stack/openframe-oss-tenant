# Platform Update Scripts Windows

Platform Update Scripts Windows is the Windows-specific PowerShell script template used by the OpenFrame client self-update workflow. It is defined by `UPDATE_SCRIPT_WINDOWS` in the OpenFrame OSS Library's Rust client and executed by the Windows updater launcher after a replacement executable has been staged.

The script deliberately keeps the platform-sensitive part of the update small: the Rust client prepares the executable and update state, while PowerShell stops the Windows service, swaps the binary, starts the service, verifies the booted version, and restores a reserve binary when the update fails.

> **Source:** [`UPDATE_SCRIPT_WINDOWS` in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/update_scripts/windows.rs)

## Module Scope

The module exposes one constant:

- `UPDATE_SCRIPT_WINDOWS` — a PowerShell 3.0-compatible script stored as a Rust string literal.

The module does not download releases, extract archives, decide whether an update is available, or persist the complete update state model. Those responsibilities belong to the surrounding OpenFrame client update services and platform updater components. This module consumes their prepared paths and parameters.

The script supports two operational modes:

1. **Normal update mode** — validate the staged executable, stop the service, replace the target binary, restart the service, and verify the target version.
2. **Rollback-only mode** — intentionally skip the normal update and enter the rollback path, allowing the updater to restore a reserve binary without performing a new binary swap.

## Position in the Update Architecture

The module is part of the `openframe-client-core` artifact supplied by the OpenFrame OSS Library and run by this repository's Windows client. The surrounding update workflow supplies the staged executable, target executable, service identity, state paths, and boot verification values.

```mermaid
flowchart LR
    A["OpenFrame Client Update Service"] -->|"stages executable and state"| B["Windows Updater Launcher"]
    B -->|"passes parameters"| C["UPDATE_SCRIPT_WINDOWS"]
    C -->|"controls"| D["Windows Service"]
    C -->|"replaces"| E["Target Executable"]
    C -->|"reads and writes"| F["Update State and Boot Marker"]
    C -->|"uses on failure"| G["Last-Known-Good or Previous Binary"]
```

### Inputs and Outputs

| Input | Purpose |
| --- | --- |
| `NewExePath` | Path to the staged replacement executable. |
| `ServiceName` | Windows service to stop and restart. |
| `TargetExe` | Path of the executable currently used by the service. |
| `UpdateStatePath` | JSON state file whose phase and failure reason are updated. |
| `TargetVersion` | Version expected in the boot marker after restart. |
| `BootMarkerPath` | File written by the newly started client to identify its version. |
| `LkgPath` | Last-known-good reserve used as the first rollback source. |
| `TranscriptPath` | Optional PowerShell transcript destination. |
| `BootMarkerWaitSecs` | Maximum wait for the expected boot marker, defaulting to 90 seconds. |
| `RollbackOnly` | Switch that requests rollback behavior instead of a normal update. |

The process writes diagnostic output, may write a PowerShell transcript, updates the JSON state phase, replaces or restores the target executable, and returns exit code `0` on success or `1` on failure.

## Script Lifecycle

The script sets `$ErrorActionPreference` to `Stop`, optionally starts a transcript, derives a pre-swap path by appending `.prev` to `TargetExe`, and tracks whether the binary swap has been reached with `$SwapReached`.

```mermaid
flowchart TD
    A["Start script"] --> B["Set strict error behavior"]
    B --> C{{"Transcript path provided?"}}
    C -->|"Yes"| D["Start transcript when possible"]
    C -->|"No"| E["Continue"]
    D --> E
    E --> F{{"Rollback-only mode?"}}
    F -->|"Yes"| G["Enter failure path with swap marked"]
    F -->|"No"| H["Validate update inputs"]
    H --> I["Stop service and wait"]
    I --> J["Move target to previous reserve"]
    J --> K["Copy staged executable to target"]
    K --> L["Start service"]
    L --> M["Verify service and boot marker"]
    M --> N["Stamp verifying phase and remove staged file"]
    N --> O["Exit successfully"]
    G --> P["Restore reserve and restart service"]
```

## Normal Update Flow

### 1. Validate the Staged Update

Before touching the service or target executable, the script verifies that:

- `NewExePath` exists.
- `TargetExe` exists.
- The staged executable is at least 100 KB.
- The named Windows service exists.

The minimum-size check is a corruption guard. It is not a format or signature validation mechanism, so artifact integrity and provenance must be established by the preceding download and extraction workflow.

### 2. Stop the Service

The script retrieves the service with `Get-Service`. If it is not already stopped, it calls `Stop-Service -Force`. It then polls the service once per second for up to 30 seconds and waits an additional two seconds after the stopped state is observed. This extra delay gives Windows time to release file handles before the replacement operation.

If the service cannot be stopped within the timeout, the update fails before the binary swap and the untouched target is retained.

### 3. Swap the Executable

The swap is intentionally simple and observable:

1. Move `TargetExe` to `TargetExe.prev`.
2. Set `$SwapReached` to `$true`.
3. Copy `NewExePath` to `TargetExe`.
4. Remove the existing boot marker when one is configured.

Setting `$SwapReached` immediately after moving the old executable ensures that failures during the copy are treated as post-swap failures and therefore trigger reserve restoration.

### 4. Start and Verify the Service

The script starts the service and checks that it reaches `Running` after a three-second settling delay. If a boot marker path and target version are supplied, it then polls for up to `BootMarkerWaitSecs`, sleeping two seconds between checks.

A successful boot check requires the marker contents, after trimming whitespace, to equal `TargetVersion`. A marker containing another version is reported as evidence that the wrong binary booted and causes the update to fail.

When no boot marker path or target version is supplied, the boot-marker check is skipped and service state is used as the available verification signal.

On success, the script stamps the state phase as `verifying`, removes the staged executable, and exits with code `0`.

```mermaid
sequenceDiagram
    participant U as Windows Updater
    participant S as Windows Service
    participant F as File System
    participant M as Boot Marker
    U->>F: Validate staged and target executables
    U->>S: Stop service
    S-->>U: Stopped state
    U->>F: Move target to target.prev
    U->>F: Copy staged executable to target
    U->>F: Remove old boot marker
    U->>S: Start service
    S-->>U: Running state
    U->>M: Poll for target version
    M-->>U: Matching version
    U->>F: Stamp verifying phase
    U->>F: Remove staged executable
```

## Failure Handling and Rollback

All operational work is inside a `try` block. The `catch` block extracts a detailed reason, writes it to output, and chooses one of two recovery paths based on `$SwapReached`.

### Failure Before the Swap

If the failure occurs before the old executable is moved, no rollback is needed. The script:

1. Stamps the update state as `failed`.
2. Attempts to restart the service if it is present and not running.
3. Removes the staged executable.
4. Exits with code `1`.

This path preserves the original executable and limits recovery to service availability.

### Failure After the Swap

If the replacement phase has been reached, the script:

1. Attempts to stop the service.
2. Selects the last-known-good reserve at `LkgPath` when available.
3. Otherwise selects `TargetExe.prev`.
4. Moves the current target to `TargetExe.bad` when possible.
5. Copies the selected reserve to `TargetExe`.
6. Removes `TargetExe.bad`.
7. Retries restoration up to three times, with a two-second delay between attempts.
8. Stamps `rolled_back` before starting the restored service.
9. Starts the service and waits up to 30 seconds for `Running`.

Stamping `rolled_back` before restart ensures the restored client sees the final phase during its first boot.

If restoration or restart fails, the script stamps `failed` with both the original failure and rollback failure, then makes one last attempt to start the service using whichever binary is currently in place.

```mermaid
flowchart TD
    A["Update exception"] --> B["Extract innermost service error"]
    B --> C{{"Update state still exists?"}}
    C -->|"No and not rollback-only"| D["Stand down and remove staged file"]
    C -->|"Yes"| E{{"Binary swap reached?"}}
    E -->|"No"| F["Stamp failed and restart untouched service"]
    E -->|"Yes"| G["Stop service"]
    G --> H["Choose last-known-good or previous reserve"]
    H --> I["Retry restore up to three times"]
    I --> J{{"Restore succeeded?"}}
    J -->|"Yes"| K["Stamp rolled_back and restart service"]
    J -->|"No"| L["Stamp failed and attempt final restart"]
    K --> M["Remove staged file and exit 1"]
    L --> M
    D --> N["Exit 1"]
    F --> M
```

## Update State Semantics

`Set-UpdatePhase` updates the existing JSON state file only when `UpdateStatePath` is provided and exists. It changes the `phase` property and, when a reason is supplied, writes a bounded `last_error` property.

The state write is performed through a temporary file followed by `Move-Item`, reducing the chance of leaving a partially written state file. Failure to stamp state is logged but does not replace the primary update or rollback outcome.

Failure reasons are normalized before storage:

- Non-ASCII characters are replaced with `?` because the script's `Set-Content` behavior can produce an encoding that the Rust reader rejects.
- Reasons longer than 1,000 characters are truncated.
- The stored error is prefixed with the PowerShell version.

The script uses these phases directly:

| Phase | Meaning in this script |
| --- | --- |
| `verifying` | The new service is running and the update reached boot verification. |
| `rolled_back` | The previous or last-known-good executable was restored and is about to be started. |
| `failed` | The update or rollback could not complete normally. |

The broader client update state model may define additional phases. This script only stamps the phases needed at the handoff points it controls.

## Uninstallation Race Handling

`Test-AgentUninstalled` detects a special race: the update state file disappears while the updater is running. Unless rollback-only mode was explicitly requested, the script treats that disappearance as an agent uninstall and stands down.

In this case it does not stop, swap, restore, or restart the service. It only removes the staged executable and exits with code `1`. This prevents a self-update process from changing service state after an uninstall has intentionally removed the update state.

## PowerShell Compatibility

The embedded script targets Windows PowerShell 3.0 or later. It uses `ConvertFrom-Json` and `Get-Content -Raw`, while intentionally avoiding PowerShell 5.0-only commands such as `New-Guid` and `Expand-Archive`.

Archive extraction and executable preparation therefore remain outside this module. The script expects `NewExePath` to identify an already extracted executable.

## Operational Invariants

The implementation maintains several important invariants:

- The original executable is preserved as `TargetExe.prev` before the new executable is copied.
- Any failure after the old executable is moved is eligible for rollback.
- The service is not intentionally left stopped after a pre-swap failure when it can be restarted.
- The staged executable is removed after both successful and failed update attempts when cleanup is possible.
- A last-known-good reserve takes precedence over the immediate pre-swap copy.
- The restored phase is written before the restored process starts.
- Transcript setup and teardown are best effort and cannot mask the update result.
- Detailed service errors include the deepest inner exception when one is available.

## Troubleshooting Signals

Use the script output and optional transcript to distinguish common failures:

| Signal | Likely location |
| --- | --- |
| `New executable not found` | Staging or path handoff before script launch. |
| `New executable too small` | Corrupt or incomplete artifact. |
| `Service not found` | Incorrect service name or incomplete installation. |
| `Service did not stop within 30 seconds` | Running process, service dependency, or file-lock problem. |
| `Service failed to start` | New binary startup or service configuration problem. |
| `wrong binary booted` | Target path, service configuration, or boot marker mismatch. |
| `New binary did not report target version` | Startup failure, delayed boot, incorrect version marker, or timeout. |
| `No reserve available for rollback` | Missing last-known-good and pre-swap copies. |
| `All restore attempts failed` | File lock, permissions, or filesystem failure during recovery. |
| `agent uninstalled mid-update` | Update state disappeared while the script was active. |

## Security and Reliability Considerations

The script runs with the privileges required to control the configured Windows service and replace its executable. Callers must constrain the input paths and service name to trusted values. The script itself does not authenticate the executable, verify a digital signature, or validate a release manifest.

The use of `-Force`, service stop operations, and binary replacement makes the update process disruptive by design. The boot marker and reserve-copy strategy reduce the risk of silently running a broken version, but they do not guarantee recovery if the filesystem, service manager, permissions, or both reserve copies are unavailable.

## Related Responsibilities

Within the surrounding `openframe-client-core` implementation, the following areas provide the context for this script:

- The client update service reserves and launches an update.
- The Windows updater launcher invokes the platform-specific updater process.
- The update state service persists state and detects incomplete updates.
- The binary writer and cleanup services manage executable preparation and temporary artifacts.
- The system-service and permissions components provide platform service and privilege operations.

Those components are separate from `UPDATE_SCRIPT_WINDOWS`; this module is the final Windows process-control and swap step in the update transaction.
