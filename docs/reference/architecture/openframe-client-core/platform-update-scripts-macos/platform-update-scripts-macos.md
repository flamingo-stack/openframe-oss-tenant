# Platform Update Scripts Macos

Platform Update Scripts Macos contains the platform-specific self-update assets used by the OpenFrame client on macOS. It is implemented in the OpenFrame OSS Library and consumed at runtime by this repository's OpenFrame client binaries.

The module provides two immutable Rust string constants:

- `UPDATER_PLIST_TEMPLATE`, a launchd property-list template that registers a temporary updater job.
- `UPDATE_SCRIPT_MACOS`, a Bash script that validates, swaps, starts, verifies, and, when necessary, rolls back the client executable.

Source implementation: [macos.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/update_scripts/macos.rs).

## Purpose and Scope

Platform Update Scripts Macos separates update orchestration from the running client process. The client can stage a replacement executable, create a launchd job from the plist template, and exit or otherwise yield control while the updater stops the service and replaces the executable.

The script is deliberately defensive:

- It refuses a missing or suspiciously small replacement binary.
- It requires both the target executable and the service plist before changing anything.
- It stops the launchd service and waits up to 30 seconds for it to disappear.
- It preserves the current executable as a `.prev` pre-swap reserve.
- It restores either the last-known-good executable or the pre-swap reserve after post-swap failures.
- It verifies that the restarted process reports the requested version through a boot-marker file.
- It records update phases in the update-state file and removes temporary updater assets when finished.

This module does not download artifacts, decide whether an update is available, or persist the broader update state model. Those responsibilities belong to the surrounding client update, binary-writing, launcher, cleanup, and state services in the OpenFrame client.

## Architectural Position

The module is a low-level execution boundary in the client update pipeline. Higher-level update services prepare the arguments and staged binary; Platform Update Scripts Macos performs the privileged, process-level transition on macOS.

```mermaid
flowchart LR
    UpdateService["Client Update Service"] --> Staging["Staged Replacement Binary"]
    UpdateService --> Plist["Launchd Plist Template"]
    Plist --> Script["macOS Update Script"]
    Staging --> Script
    Script --> Launchd["launchd Service"]
    Script --> Target["Target Executable"]
    Script --> State["Update State File"]
    Script --> Marker["Boot Marker File"]
    Script --> Transcript["Updater Transcript"]
    Launchd --> Client["Restarted Client"]
    Client --> Marker
```

The implementation comes from the `openframe_agent_lib` artifact in the OpenFrame OSS Library, pinned by this repository through the OpenFrame client dependency line. The current module is therefore library-owned code executed by the tenant's client service rather than a standalone service deployed in the tenant cluster.

## Components

### Updater Plist Template

`UPDATER_PLIST_TEMPLATE` is a launchd plist template with the fixed label `com.openframe.updater`. Its `ProgramArguments` array passes the generated script and update parameters in a stable positional order. `RunAtLoad` starts the updater as soon as launchd loads the job, while both standard output and standard error are directed to the same transcript path.

The placeholders are substituted by the caller before the plist is installed:

| Placeholder | Meaning |
| --- | --- |
| `{SCRIPT_PATH}` | Path to the generated update script. |
| `{BINARY_PATH}` | Path to the staged replacement binary. |
| `{SERVICE_LABEL}` | launchd label of the client service being updated. |
| `{TARGET_EXE}` | Path to the installed client executable. |
| `{UPDATE_STATE_PATH}` | JSON-like state file used to stamp update phases. |
| `{TARGET_VERSION}` | Version expected from the restarted client. |
| `{BOOT_MARKER_PATH}` | File written by the client after a successful boot. |
| `{LKG_PATH}` | Last-known-good executable reserve. |
| `{BOOT_MARKER_WAIT_SECS}` | Maximum version-verification wait, defaulting to 90 seconds. |
| `{ROLLBACK_ONLY}` | `1` requests rollback-only behavior; other values select normal update behavior. |

The generated plist has the following operational shape:

```xml
<plist version="1.0">
  <dict>
    <key>Label</key>
    <string>com.openframe.updater</string>
    <key>ProgramArguments</key>
    <array>
      <string>{SCRIPT_PATH}</string>
      <string>{BINARY_PATH}</string>
      <string>{SERVICE_LABEL}</string>
      <string>{TARGET_EXE}</string>
      <string>{UPDATE_STATE_PATH}</string>
      <string>{TARGET_VERSION}</string>
      <string>{BOOT_MARKER_PATH}</string>
      <string>{LKG_PATH}</string>
      <string>{BOOT_MARKER_WAIT_SECS}</string>
      <string>{ROLLBACK_ONLY}</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
  </dict>
</plist>
```

The complete template also configures the transcript path for both output streams. The launchd job is temporary: the script removes `/tmp/com.openframe.updater.plist` and asks launchd to remove the fixed updater label during cleanup.

### macOS Update Script

`UPDATE_SCRIPT_MACOS` is a Bash program embedded as a Rust string. It uses positional arguments rather than environment variables so that the launchd plist fully describes the update invocation.

The script defines these internal responsibilities:

- `log` emits UTC timestamps for operational diagnosis.
- `set_update_phase` updates the `phase` field through a temporary file and atomic move.
- `agent_uninstalled` detects removal of the state file during an update.
- `restore_reserve` chooses the last-known-good file before the pre-swap copy.
- `cleanup` removes the staged binary and temporary updater plist.
- `service_loaded` checks launchd service presence.
- `stop_service` unloads the service and waits for termination.
- `fail_preswap` handles failures before the installed binary has been moved.
- `fail_rollback` handles failures after the binary swap has begun.

## Invocation Contract

The script reads the following positional arguments:

| Position | Shell variable | Required | Description |
| ---: | --- | --- | --- |
| 1 | `BINARY_PATH` | Yes | Staged replacement executable. |
| 2 | `SERVICE_LABEL` | Yes | launchd label of the client service. |
| 3 | `TARGET_EXE` | Yes | Installed executable to replace. |
| 4 | `UPDATE_STATE_PATH` | No | State file whose `phase` value is updated. |
| 5 | `TARGET_VERSION` | No | Version expected in the boot marker. |
| 6 | `BOOT_MARKER_PATH` | No | Boot marker file written by the restarted client. |
| 7 | `LKG_PATH` | No | Last-known-good executable reserve. |
| 8 | `BOOT_MARKER_WAIT_SECS` | No | Verification timeout; defaults to `90`. |
| 9 | `ROLLBACK_ONLY` | No | Rollback mode switch; defaults to `0`. |

The script derives two additional paths:

- `PLIST_PATH` is `/Library/LaunchDaemons/${SERVICE_LABEL}.plist`.
- `PREV_PATH` is `${TARGET_EXE}.prev`.

Because the plist path is under `/Library/LaunchDaemons` and service operations use `launchctl`, the caller must arrange the required macOS privileges before the script runs.

## Normal Update Flow

The normal path validates the staged artifact, stops the service, performs the swap, restarts the service, and verifies the running version.

```mermaid
flowchart TD
    Start["Updater starts"] --> Validate["Validate staged binary, target executable, and plist"]
    Validate --> Size["Check replacement size is at least 102400 bytes"]
    Size --> Stop["Unload service and wait up to 30 seconds"]
    Stop --> Preserve["Move target executable to target.prev"]
    Preserve --> Copy["Copy staged binary into target path"]
    Copy --> Permissions["Set executable permissions"]
    Permissions --> MarkerReset["Remove stale boot marker"]
    MarkerReset --> Load["Load service with launchctl"]
    Load --> Running["Confirm service is loaded"]
    Running --> Verify["Wait for target version in boot marker"]
    Verify --> Phase["Stamp verifying phase"]
    Phase --> Cleanup["Remove staged binary and updater plist"]
    Cleanup --> Success["Exit successfully"]
```

### Validation

Before stopping the service, the script requires:

1. The staged replacement exists.
2. The current target executable exists.
3. The staged file is at least 102400 bytes.
4. The service plist exists.

The size check is a coarse corruption guard, not a signature or cryptographic integrity check. Artifact authenticity and selection must be established by the caller and the surrounding download and update services.

### Service Stop and Binary Swap

`stop_service` unloads the service only when `launchctl list` reports it as loaded. It then polls once per second for up to 30 seconds. After the service has stopped, it waits an additional two seconds before moving the current executable to `${TARGET_EXE}.prev`.

The staged file is copied into the target path and assigned mode `755`. The previous executable remains available as a short-term reserve. The last-known-good reserve is preferred for rollback when it exists.

### Restart and Boot Verification

After replacing the executable, the script removes the old boot marker, loads the service plist, and waits three seconds before checking service presence. If a boot marker path and target version were provided, it polls every two seconds until the timeout. A successful verification requires the marker contents, after whitespace removal, to equal `TARGET_VERSION` exactly.

A marker containing a different non-empty version is treated as evidence that the wrong binary booted and causes rollback. If no marker path or target version is supplied, the script skips this verification and treats the check as successful.

## Failure and Rollback Behavior

Failures are split according to whether the installed binary has been moved.

```mermaid
flowchart TD
    Failure["Update failure"] --> Before["Before binary swap?"]
    Before -->|"Yes"| PreSwap["Stamp failed, restart untouched service, cleanup"]
    Before -->|"No"| PostSwap["Stop service and restore reserve"]
    PostSwap --> Reserve["Last-known-good reserve available?"]
    Reserve -->|"Yes"| Restore["Copy reserve to target and set mode 755"]
    Reserve -->|"No"| Previous["Try target.prev"]
    Previous --> Restore
    Restore --> Reload["Stamp rolled_back and reload service"]
    Reload --> Healthy["Service loaded?"]
    Healthy -->|"Yes"| RollbackDone["Rollback complete"]
    Healthy -->|"No"| Failed["Stamp failed"]
    PostSwap --> NoRestore["All restore attempts fail"]
    NoRestore --> Failed
```

### Pre-Swap Failure

`fail_preswap` is used when the currently installed executable should still be intact. It performs the following actions:

1. Logs the reason.
2. Detects whether the agent was uninstalled during the update.
3. Stamps `failed` when an update state file remains.
4. Reloads the service if it is not loaded.
5. Removes temporary updater assets.
6. Exits with status `1`.

This path covers missing inputs, a too-small staged binary, a missing plist, a service that cannot stop, or failure to move the current executable.

### Post-Swap Failure

`fail_rollback` first checks for uninstall. If the state file has disappeared and rollback-only mode is not active, it stands down without touching the service because the agent is no longer considered installed.

Otherwise it:

1. Stops the service.
2. Tries up to three times to restore a reserve, waiting two seconds between attempts.
3. Prefers `LKG_PATH`, then falls back to `${TARGET_EXE}.prev`.
4. Sets the executable mode to `755`.
5. Stamps `rolled_back` before loading the restored service.
6. Waits up to 30 seconds for the service to load.
7. Stamps `failed` if restoration or restart cannot be completed.
8. Cleans up and exits with status `1`.

If no reserve can be restored, the script still attempts to load the service plist after stamping `failed`. This preserves the opportunity for launchd to recover a service even though the update cannot be declared healthy.

## Rollback-Only Mode

When `ROLLBACK_ONLY` equals `1`, the script does not validate or install a new binary. It requires the service plist to exist and immediately enters the rollback failure path with the reason `Rollback-only mode requested`.

This mode is useful when a higher-level update recovery decision has already determined that the installed version should be replaced with a reserve. It still uses the same uninstall guard, service stop, reserve selection, retry behavior, phase stamping, reload, and cleanup logic as a post-swap failure.

## Update State Phases

The script writes only phases relevant to its own transition boundary:

| Phase | When it is written | Interpretation |
| --- | --- | --- |
| `verifying` | After the replacement service has started and the boot marker matches. | The replacement boot passed the version check and is in final verification/cleanup. |
| `rolled_back` | Immediately before loading a restored executable. | A reserve was restored and restart is being attempted. |
| `failed` | When pre-swap recovery, reserve restoration, or restored-service startup fails. | The update did not reach a healthy final state. |

`set_update_phase` updates a matching JSON-style `phase` property by writing to `${UPDATE_STATE_PATH}.tmp` and moving the temporary file into place. If the state file is absent or the replacement fails, the script logs the failure rather than treating state stamping as the primary update operation.

## Cleanup and Idempotency Considerations

Cleanup removes the staged binary when it exists and removes the temporary updater plist before calling `launchctl remove`. The ordering is intentional because removing the launchd job can terminate the updater process.

The script is not fully idempotent across every interrupted state. In particular, a target executable may already have a `.prev` file from an earlier attempt. Recovery depends on the available last-known-good and pre-swap reserves, the service plist, and the persisted update state. The surrounding update state and cleanup services are responsible for reconciling leftovers from abandoned updates.

The uninstall check is an important safety boundary: disappearance of the update-state file indicates that the agent was removed during the transition, so the updater avoids restarting or modifying the service in that case.

## Security and Operational Boundaries

- The script executes paths supplied through the generated plist, so callers must validate and constrain those paths before template substitution.
- The service label becomes part of a path under `/Library/LaunchDaemons`; it must be a trusted, correctly escaped launchd label.
- The script uses `cp`, `mv`, `chmod`, `rm`, `sed`, `stat`, `cat`, `tr`, `sleep`, and `launchctl`, so the execution environment must provide these utilities.
- File replacement and launchd operations require permissions appropriate to the installation layout.
- The 102400-byte check detects an obviously incomplete artifact but does not prove authenticity, compatibility, or correctness.
- The boot marker comparison verifies the reported version, not the provenance of the executable. Artifact validation remains an upstream responsibility.
- Transcript output can contain paths and failure details. Its destination and retention policy should therefore be handled as operational data.

## Relationship to the Client Update Pipeline

Platform Update Scripts Macos is normally coordinated with these adjacent responsibilities from the OpenFrame client:

- The client update service reserves or stages a replacement and launches the updater.
- Binary-writing logic handles executable paths and replacement preparation.
- Update-state logic records incomplete updates and boot attempts.
- Last-known-good handling supplies `LKG_PATH` and maintains recovery material.
- The macOS updater launcher creates the launchd execution context.
- Cleanup logic removes stale update artifacts after a successful or failed transition.
- The client process writes the boot marker used for exact version verification.

These relationships explain why this module contains no network download logic and no Rust update-state data model: it is the final macOS process handoff and recovery script in a larger client-controlled workflow.

## Observability and Troubleshooting

The transcript is the primary diagnostic artifact. Each log line begins with a UTC timestamp. Useful messages include:

- `Updater starting`, which identifies the target version and executable.
- `Service did not stop within 30 seconds`, which points to a launchd shutdown problem.
- `New binary too small`, which indicates a missing or corrupted staged artifact.
- `wrong binary booted`, which indicates a boot-marker version mismatch.
- `Rollback complete, service restarted`, which confirms successful recovery.
- `Service did not come up after rollback`, which indicates that restoration did not produce a loadable service.

When diagnosing an update, inspect the transcript together with the update state file, the boot marker, the staged binary path, `${TARGET_EXE}.prev`, and the configured last-known-good path. Confirm that the service plist exists at `/Library/LaunchDaemons/${SERVICE_LABEL}.plist` and that launchd reports the expected service label.

## Summary

Platform Update Scripts Macos is a compact but critical reliability boundary. It turns a staged executable into a supervised macOS service update, validates that the expected version actually booted, and attempts bounded rollback when the replacement is not healthy. Its two constants provide the launchd registration contract and the executable update procedure; the surrounding OpenFrame client services provide the paths, reserves, state, and launch conditions that make the procedure safe to run.
