# Platform Update Scripts Macos

## Overview

The Platform Update Scripts Macos module provides the macOS self-update payload used by the OpenFrame client. It defines two runtime templates:

- `UPDATER_PLIST_TEMPLATE`, a launchd property-list template that schedules the updater script as a temporary daemon.
- `UPDATE_SCRIPT_MACOS`, a Bash script that validates a downloaded client binary, stops the installed service, swaps the executable, verifies the first boot, and rolls back when the update cannot be confirmed.

The module is implemented in the OpenFrame OSS Library and consumed by the `openframe-client` application in this repository. The source file is [macos.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/update_scripts/macos.rs).

## Module Boundaries

Platform Update Scripts Macos is a platform-specific leaf module in the client update path. It does not download artifacts, decide whether an update is available, or persist the complete update state model. Instead, it receives paths and update metadata from the client and performs the privileged operating-system transition.

The surrounding client responsibilities are divided as follows:

- The client update service reserves and launches an update.
- The updater launcher prepares the detached execution context.
- The platform directories and update-state services provide paths used by the script.
- The Platform Update Scripts Macos module performs the macOS swap and startup verification.
- The update handler and last-known-good services record or provide recovery state across boots.

These relationships are represented conceptually below. The named neighboring modules come from the supplied module tree; no additional source-level contract is assumed here.

```mermaid
flowchart LR
    UpdateService["Client Update Service"] --> Launcher["Macos Updater Launcher"]
    Launcher --> Scripts["Platform Update Scripts Macos"]
    Scripts --> Launchd["launchd Service"]
    Scripts --> Binary["Target Executable"]
    Scripts --> State["Update State and Boot Marker"]
    Scripts --> Reserve["Last-Known-Good or Previous Binary"]
    Handler["Update Handler Service"] --> State
```

## Public Constants

### `UPDATER_PLIST_TEMPLATE`

`UPDATER_PLIST_TEMPLATE` is a raw XML property-list string. The caller substitutes the placeholders before writing the plist used by launchd.

The template contains these values in `ProgramArguments`, in positional order:

| Position | Placeholder | Purpose |
| --- | --- | --- |
| 1 | `{SCRIPT_PATH}` | Path to the generated updater script. |
| 2 | `{BINARY_PATH}` | Path to the downloaded replacement binary. |
| 3 | `{SERVICE_LABEL}` | launchd service label for the client service. |
| 4 | `{TARGET_EXE}` | Installed executable to replace. |
| 5 | `{UPDATE_STATE_PATH}` | JSON-like state file whose `phase` field is updated. |
| 6 | `{TARGET_VERSION}` | Version expected to report from the new process. |
| 7 | `{BOOT_MARKER_PATH}` | File written by the new client after a successful boot. |
| 8 | `{LKG_PATH}` | Last-known-good executable reserve. |
| 9 | `{BOOT_MARKER_WAIT_SECS}` | Maximum boot-marker wait interval. |
| 10 | `{ROLLBACK_ONLY}` | Flag that requests rollback without performing a new swap. |

The plist uses the fixed label `com.openframe.updater`, runs at load time, and redirects both standard output and standard error to the same transcript path. The template therefore provides a detached, observable execution mechanism rather than a long-running updater implementation.

### `UPDATE_SCRIPT_MACOS`

`UPDATE_SCRIPT_MACOS` is a Bash script template. The first seven arguments are required by convention; the final two have defaults:

| Argument | Shell variable | Default | Meaning |
| --- | --- | --- | --- |
| `$1` | `BINARY_PATH` | None | Downloaded replacement executable. |
| `$2` | `SERVICE_LABEL` | None | Installed client service label. |
| `$3` | `TARGET_EXE` | None | Executable currently used by the client. |
| `$4` | `UPDATE_STATE_PATH` | None | Update state file. |
| `$5` | `TARGET_VERSION` | None | Version expected after restart. |
| `$6` | `BOOT_MARKER_PATH` | None | Successful-boot marker path. |
| `$7` | `LKG_PATH` | None | Last-known-good reserve path. |
| `$8` | `BOOT_MARKER_WAIT_SECS` | `90` | Maximum time to wait for a matching boot marker. |
| `$9` | `ROLLBACK_ONLY` | `0` | `1` requests rollback-only behavior. |

The script derives two additional paths:

- `PLIST_PATH`, located at `/Library/LaunchDaemons/${SERVICE_LABEL}.plist`.
- `PREV_PATH`, formed by appending `.prev` to `TARGET_EXE`.

## Architecture And State

The update is a temporary orchestration process around the installed service. The updater does not replace the service definition; it unloads and reloads the existing plist at `PLIST_PATH`.

```mermaid
flowchart TD
    Inputs["Generated Plist Arguments"] --> Script["Bash Updater"]
    Script --> Validate["Validate Files and Size"]
    Validate --> Stop["Stop launchd Service"]
    Stop --> Preserve["Move Current Binary to .prev"]
    Preserve --> Swap["Copy Replacement and Set Permissions"]
    Swap --> Start["Load Service Plist"]
    Start --> Verify["Verify Boot Marker"]
    Verify --> Complete["Stamp Verifying and Clean Up"]
    Verify --> Rollback["Restore Reserve and Restart"]
    Stop --> Preswap["Pre-Swap Failure"]
    Validate --> Preswap
    Swap --> Rollback
    Start --> Rollback
```

The script coordinates three forms of state:

1. **Filesystem state**: the downloaded binary, installed executable, `.prev` copy, last-known-good reserve, plist, and temporary updater plist.
2. **Process state**: whether launchd reports the service as loaded and whether the service can stop and start within the configured waits.
3. **Update state**: the `phase` field in `UPDATE_STATE_PATH` and the version written to `BOOT_MARKER_PATH` by the newly started client.

## Update Process

### 1. Start And Identify the Target

The script logs a UTC timestamp, the requested target version, and the target executable. It derives the service plist and previous-binary paths before making changes.

### 2. Handle Rollback-Only Mode

When `ROLLBACK_ONLY` is `1`, the script requires the service plist to exist and immediately enters the rollback path. It does not validate or install a new binary.

### 3. Validate Before the Swap

Before stopping the service, the script checks that:

- The downloaded binary exists.
- The installed target executable exists.
- The replacement is at least `102400` bytes.
- The service plist exists.

The size check is a coarse corruption guard. It does not inspect a signature, checksum, architecture, or version embedded in the binary.

### 4. Stop the Service

`stop_service` checks the service with `launchctl list`, unloads the service plist when necessary, and waits up to 30 seconds for the service to disappear. It then waits an additional two seconds before the filesystem swap.

If the service cannot stop, `fail_preswap` records failure and attempts to restore service availability without modifying the installed executable.

### 5. Preserve And Replace the Executable

The current executable is moved to `TARGET_EXE.prev`. The downloaded binary is then copied to `TARGET_EXE`, and the target is assigned mode `755`. Any existing boot marker is removed so that a stale marker cannot validate the new process.

The move creates the immediate rollback reserve. The separately supplied `LKG_PATH` is preferred when a rollback is later required.

### 6. Restart And Verify the New Version

The script loads the service plist, waits three seconds, and confirms that launchd reports the service as loaded. It then waits for `BOOT_MARKER_PATH` for up to `BOOT_MARKER_WAIT_SECS` seconds.

A boot succeeds only when the marker content, after whitespace removal, exactly equals `TARGET_VERSION`. A non-empty marker containing another version is treated as evidence that the wrong binary started and causes rollback.

When no boot-marker path or target version is supplied, the script logs that the boot check is skipped and treats the startup as verified. This is an explicit compatibility fallback, so callers that require version assurance should provide both values.

### 7. Complete And Clean Up

After a matching marker is observed, the script stamps the update phase as `verifying`, removes the downloaded temporary binary, removes the temporary updater plist at `/tmp/com.openframe.updater.plist`, and removes the temporary launchd job with `launchctl remove`.

The script exits with status `0` only after this successful verification path.

## Failure And Rollback Behavior

The module distinguishes failures that occur before the swap from failures that occur after the swap.

### Pre-Swap Failures

`fail_preswap` is used when validation fails, the service cannot stop, or another error occurs before the current executable has been moved. It performs the following actions:

1. Logs the failure.
2. Detects whether the agent was uninstalled during the update.
3. Stamps the update phase as `failed` when the state file remains available.
4. Reloads the service with the untouched executable when the service is not loaded.
5. Cleans up the temporary updater artifacts.
6. Exits with status `1`.

### Post-Swap Failures

`fail_rollback` is used when the replacement has been copied or the new service cannot be verified. It:

1. Logs the failure.
2. Stands down if the agent was uninstalled mid-update.
3. Stops the service.
4. Attempts restoration up to three times.
5. Selects `LKG_PATH` first, then `TARGET_EXE.prev`.
6. Copies the selected reserve to `TARGET_EXE` and applies mode `755`.
7. Stamps `rolled_back` before loading the restored service.
8. Reloads the service and waits up to 30 seconds for it to appear loaded.
9. Stamps `failed` if restoration or service startup cannot be confirmed.
10. Cleans up and exits with status `1`.

The phase is stamped before the restored service is loaded so the first boot of the restored client can observe the final rollback state.

```mermaid
stateDiagram-v2
    [*] --> Validating
    Validating --> PreSwapFailure: Input or plist invalid
    Validating --> Stopping: Inputs valid
    Stopping --> PreSwapFailure: Service will not stop
    Stopping --> Swapping: Service stopped
    Swapping --> Starting: Binary copied
    Swapping --> RollingBack: Copy or permission failure
    Starting --> Verifying: Service loaded
    Starting --> RollingBack: Service unavailable
    Verifying --> Completed: Matching boot marker
    Verifying --> RollingBack: Timeout or wrong version
    RollingBack --> RolledBack: Reserve restored and service loaded
    RollingBack --> Failed: Restore or restart failed
    PreSwapFailure --> Failed
    Completed --> [*]
    RolledBack --> [*]
    Failed --> [*]
```

## Uninstall-Aware Behavior

`agent_uninstalled` returns true when the update state file has disappeared, unless the script is already in rollback-only mode. Both failure handlers use this check to avoid modifying the service after an uninstall has removed the state file.

In this situation, the updater logs that the agent was uninstalled mid-update, performs temporary updater cleanup, and exits without attempting to stop, restore, or reload the service. This prevents a late updater process from reviving or altering an intentionally removed installation.

## Cleanup And Temporary Artifacts

The cleanup function is deliberately ordered so that `launchctl remove` is last. The script notes that removing the temporary launchd job may terminate the updater itself.

Artifacts managed by the module include:

| Artifact | Lifecycle |
| --- | --- |
| Downloaded replacement binary | Read during validation and removed during cleanup. |
| `TARGET_EXE.prev` | Created during swap and used as a fallback rollback reserve. |
| `UPDATE_STATE_PATH` | Read and updated when it exists. |
| `BOOT_MARKER_PATH` | Removed before launch and read during verification. |
| `LKG_PATH` | Read first during rollback, never created by this script. |
| `/Library/LaunchDaemons/${SERVICE_LABEL}.plist` | Existing service definition loaded and unloaded around the swap. |
| `/tmp/com.openframe.updater.plist` | Temporary updater plist removed during cleanup. |
| Transcript path from the plist | Receives standard output and standard error. |

## Operational Invariants

Maintainers should preserve these behaviors when changing the templates:

- Do not treat a stale boot marker as proof of a successful update; the marker is removed before startup.
- Keep the exact target-version comparison so a different binary cannot satisfy verification accidentally.
- Preserve the distinction between pre-swap failure and post-swap rollback.
- Prefer the last-known-good reserve over the `.prev` copy during rollback.
- Stamp `rolled_back` before starting the restored service.
- Do not touch the service when the update state indicates that the agent was uninstalled.
- Keep cleanup idempotent and leave launchd removal as the final cleanup action.
- Retain executable mode `755` after both installation and restoration.

## Limitations And Assumptions

The supplied implementation establishes several boundaries:

- It assumes the caller has already produced a valid plist and replacement binary path.
- It relies on launchd service labels and plist paths supplied by the caller.
- It uses a minimum file-size check rather than cryptographic artifact verification.
- It verifies startup through a filesystem marker, not through a direct health API.
- It updates the `phase` field with a targeted `sed` substitution, so the state file must contain a matching JSON-style `phase` property for the stamp to take effect.
- It does not create the last-known-good reserve; another client service must maintain `LKG_PATH`.
- It uses shell commands such as `launchctl`, `stat`, `sed`, `cp`, `mv`, `chmod`, and `sleep`, so execution depends on the macOS runtime and the permissions of the updater process.

## Related Client Responsibilities

The module tree identifies the following adjacent responsibilities, which should be consulted when tracing a complete update:

- `services-openframe-client-update` coordinates reservation and update application.
- `platform-updater-launcher-macos` launches the macOS updater context.
- `platform-updater-launcher-core` defines shared updater launch parameters.
- `services-update-state` owns durable update-state access.
- `services-last-known-good` manages the last-known-good reserve and boot markers.
- `services-update-handler` processes pending updates, boot attempts, and failures.
- `platform-binary-writer` provides cross-platform executable replacement primitives.
- `platform-system-service` and `service-adapter` provide broader service lifecycle abstractions.

Those modules are not duplicated here because Platform Update Scripts Macos is responsible specifically for the generated plist and the macOS swap-and-verify script.
