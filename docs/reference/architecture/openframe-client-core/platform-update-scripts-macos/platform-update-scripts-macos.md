# Platform Update Scripts Macos

The Platform Update Scripts Macos module provides the generated launch configuration and shell updater used to replace, validate, restart, and roll back an OpenFrame client executable on macOS. It is implemented in the OpenFrame OSS Library and consumed at runtime by the OpenFrame client distributed by OpenFrame OSS Tenant.

The module contains two public string templates:

- `UPDATER_PLIST_TEMPLATE`, which describes a `launchd` job and its arguments.
- `UPDATE_SCRIPT_MACOS`, which contains the Bash implementation of the update transaction.

Source implementation: [OpenFrame OSS Library `macos.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/update_scripts/macos.rs).

## Purpose and Scope

Platform Update Scripts Macos is a platform-specific boundary between the client update orchestration code and macOS service management. The module does not download releases, decide whether an update is authorized, or persist the complete update state model. Instead, it receives paths and update metadata from the client and performs the privileged, process-level portion of an update:

1. Validate the staged executable and installation paths.
2. Stop the existing service through `launchctl`.
3. Preserve the current executable as a pre-swap reserve.
4. Install and permission the new executable.
5. Start the service and verify that the expected version booted.
6. Restore a last-known-good executable when any post-swap step fails.
7. Remove temporary update artifacts after success or failure.

The implementation is intentionally self-contained so the updater can continue operating while the old client binary is stopped or replaced.

## Module Architecture

The module has a template layer and an execution layer. The template layer creates a temporary `launchd` property list. The execution layer runs the generated Bash script with positional arguments supplied by the client update flow.

```mermaid
flowchart LR
    ClientUpdate["Client Update Orchestration"] -->|"renders templates"| Plist["launchd Plist"]
    ClientUpdate -->|"stages binary and starts updater"| Script["UPDATE_SCRIPT_MACOS"]
    Plist -->|"ProgramArguments"| Script
    Script -->|"launchctl"| Service["OpenFrame Client Service"]
    Script -->|"reads and writes"| State["Update State File"]
    Script -->|"restores on failure"| Reserve["Last-Known-Good or Previous Binary"]
    Script -->|"writes"| Transcript["Updater Transcript"]
```

### Core Components

#### `UPDATER_PLIST_TEMPLATE`

`UPDATER_PLIST_TEMPLATE` is an XML property-list template for a `launchd` job. It defines the fixed label `com.openframe.updater`, configures the updater script and its arguments, enables `RunAtLoad`, and directs standard output and standard error to the same transcript file.

The template placeholders are resolved before the property list is loaded:

| Placeholder | Runtime Meaning |
| --- | --- |
| `{SCRIPT_PATH}` | Path to the generated updater script. |
| `{BINARY_PATH}` | Path to the newly staged client executable. |
| `{SERVICE_LABEL}` | Label of the client service being replaced. |
| `{TARGET_EXE}` | Installed executable path. |
| `{UPDATE_STATE_PATH}` | JSON-like state file used to stamp update phases. |
| `{TARGET_VERSION}` | Version expected in the post-update boot marker. |
| `{BOOT_MARKER_PATH}` | File written by the new client after boot. |
| `{LKG_PATH}` | Last-known-good executable reserve. |
| `{BOOT_MARKER_WAIT_SECS}` | Maximum time to wait for the expected boot marker. |
| `{ROLLBACK_ONLY}` | Flag selecting rollback-only behavior. |
| `{TRANSCRIPT_PATH}` | Combined standard output and error destination. |

The property list invokes the script with the values in this order, making the template and script a coupled interface. Any caller that renders the template must preserve this order.

#### `UPDATE_SCRIPT_MACOS`

`UPDATE_SCRIPT_MACOS` is a Bash script emitted with a shebang and executed by the updater job. It owns service lifecycle operations, executable replacement, boot verification, rollback, update-phase stamping, and cleanup.

Its principal helper functions are:

- `log`, which prefixes messages with UTC timestamps.
- `set_update_phase`, which atomically replaces the `phase` value in the update state file through a temporary file and `mv`.
- `service_loaded`, which checks whether the target service is registered with `launchctl`.
- `stop_service`, which unloads the service and waits up to 30 seconds for it to disappear.
- `restore_reserve`, which restores the last-known-good file first and the `.prev` pre-swap copy second.
- `fail_preswap`, which handles failures before the installed executable has been moved.
- `fail_rollback`, which handles failures after the swap and attempts recovery.
- `cleanup`, which removes the staged binary and temporary updater property list.

## Input Contract

The script reads nine positional arguments. The first seven are required for normal update operation; the final two have defaults.

| Position | Variable | Required Behavior |
| --- | --- | --- |
| `$1` | `BINARY_PATH` | Staged replacement executable. |
| `$2` | `SERVICE_LABEL` | Existing `launchd` service label. |
| `$3` | `TARGET_EXE` | Installed executable to replace. |
| `$4` | `UPDATE_STATE_PATH` | Update state file, when state tracking is enabled. |
| `$5` | `TARGET_VERSION` | Version expected in the boot marker. |
| `$6` | `BOOT_MARKER_PATH` | Marker path written by the new client. |
| `$7` | `LKG_PATH` | Last-known-good reserve path. |
| `$8` | `BOOT_MARKER_WAIT_SECS` | Optional wait limit, defaulting to `90`. |
| `$9` | `ROLLBACK_ONLY` | Optional rollback flag, defaulting to `0`; `1` enables rollback-only mode. |

The script derives two additional paths:

- `PLIST_PATH`, fixed as `/Library/LaunchDaemons/${SERVICE_LABEL}.plist`.
- `PREV_PATH`, formed by appending `.prev` to the target executable path.

Because these values are interpolated into shell commands and an XML property list, the caller is responsible for supplying paths and labels that are valid for the surrounding rendering and execution mechanisms.

## Update State and Reserve Files

The update flow uses several files with distinct recovery responsibilities:

- The staged binary remains at `BINARY_PATH` until cleanup.
- The currently installed binary is moved to `TARGET_EXE.prev` before the replacement is copied.
- The last-known-good reserve at `LKG_PATH` is preferred during rollback.
- The boot marker identifies which version successfully reached the expected startup point.
- The update state file receives a final `verifying`, `rolled_back`, or `failed` phase when it is present.
- The transcript captures updater output through the `launchd` property list.

State stamping is deliberately best-effort. If the state file is absent, cannot be transformed, or cannot be replaced, the updater logs the failure and continues with the service operation. This prevents state-reporting problems from masking the primary update or rollback result.

## Normal Update Flow

A successful update follows the sequence below.

```mermaid
sequenceDiagram
    participant U as Updater Script
    participant L as launchctl
    participant F as Filesystem
    participant C as New Client
    U->>F: Validate staged and installed executables
    U->>L: Unload target service
    L-->>U: Service stops within 30 seconds
    U->>F: Move installed executable to .prev
    U->>F: Copy staged executable into target path
    U->>F: Set executable permissions to 755
    U->>F: Remove stale boot marker
    U->>L: Load target service plist
    L->>C: Start replacement client
    U->>F: Poll boot marker for target version
    C->>F: Write target version to boot marker
    U->>F: Stamp phase as verifying
    U->>F: Remove staged binary and updater plist
```

### Validation

Before stopping the service, the script checks:

- The staged executable exists.
- The installed target executable exists.
- The staged executable is at least 102,400 bytes. A smaller file is treated as likely corruption.
- The target service property list exists.

Failures at this stage use `fail_preswap`. The installed executable has not been moved, so the script marks the update as `failed`, starts the untouched service if it is not loaded, removes temporary artifacts, and exits with status `1`.

### Service Stop and Swap

`stop_service` first checks whether the target service is loaded. If it is loaded, the script calls `launchctl unload` and polls for up to 30 seconds. A service that remains loaded causes a pre-swap failure. After a successful stop, the script waits an additional two seconds before moving the executable.

The swap is performed in two steps:

1. Move the installed executable to the `.prev` path.
2. Copy the staged executable to the installed path and set mode `755`.

A failure while moving the current executable is pre-swap. A failure while copying or permissioning the replacement is post-swap and therefore uses rollback handling.

### Boot Verification

After loading the service property list, the script waits three seconds and verifies that the service appears in `launchctl`. It then polls the boot marker at two-second intervals until `BOOT_MARKER_WAIT_SECS` is reached.

The boot is accepted only when the marker content, after whitespace removal, exactly equals `TARGET_VERSION`. A non-empty marker containing another version is treated as evidence that the wrong binary booted and causes rollback. If either the marker path or target version is absent, the script skips marker verification and treats the start as sufficient.

A successful verified update stamps `verifying`, removes the staged binary, removes `/tmp/com.openframe.updater.plist`, and exits with status `0`.

## Rollback Flow

Rollback is used for failures after the installed executable has been moved or the replacement has been installed. It can also be explicitly requested by setting `ROLLBACK_ONLY` to `1`.

```mermaid
flowchart TD
    Start["Post-Swap Failure or Rollback Request"] --> Uninstalled{"Update State File Gone?"}
    Uninstalled -->|"Yes, not rollback-only"| StandDown["Stand Down Without Touching Service"]
    Uninstalled -->|"No"| Stop["Stop Target Service"]
    Stop --> Reserve["Choose Last-Known-Good, Then .prev"]
    Reserve --> Restore{"Restore Succeeds?"}
    Restore -->|"No"| Retry{"Three Attempts Used?"}
    Retry -->|"No"| Reserve
    Retry -->|"Yes"| Failed["Stamp failed and Try Service Load"]
    Restore -->|"Yes"| RolledBack["Stamp rolled_back"]
    RolledBack --> Reload["Load Service and Wait Up to 30 Seconds"]
    Reload --> Running{"Service Loaded?"}
    Running -->|"Yes"| Done["Log Rollback Complete"]
    Running -->|"No"| Failed
    StandDown --> Cleanup["Remove Temporary Artifacts"]
    Done --> Cleanup
    Failed --> Cleanup
```

The rollback algorithm is:

1. Detect whether the state file disappeared during the update. If the agent was uninstalled and this is not rollback-only mode, the updater stands down without changing the service.
2. Stop the target service.
3. Prefer `LKG_PATH`; otherwise use `TARGET_EXE.prev`.
4. Remove the target executable, copy the reserve into place, and restore mode `755`.
5. Retry restoration up to three times, waiting two seconds between attempts.
6. Stamp `rolled_back` before loading the restored service, so the first restored boot observes the final rollback phase.
7. Load the service and wait up to 30 seconds for it to become registered.
8. If restoration or restart fails, stamp `failed` and make one best-effort attempt to load the service.
9. Remove temporary updater artifacts and exit with status `1`.

### Rollback-Only Mode

When `ROLLBACK_ONLY` equals `1`, normal binary validation and swapping are skipped. The script first requires the target service property list to exist and then invokes the rollback path. This supports recovery from a previously incomplete update without installing another staged executable.

## Failure Boundaries and Safety Behavior

The module distinguishes failures based on whether the installed binary has been moved:

| Failure Boundary | Handler | Effect |
| --- | --- | --- |
| Before swap | `fail_preswap` | Mark `failed`, restart the untouched service if needed, clean up, and exit. |
| During or after swap | `fail_rollback` | Stop the service, restore a reserve, restart the restored binary, clean up, and exit. |
| Agent uninstalled mid-update | `agent_uninstalled` check | Stand down without touching the service, then clean up and exit. |
| State stamping failure | `set_update_phase` | Log the failure and continue the operational path. |
| No reserve available | `restore_reserve` | Retry, then mark `failed` and make a best-effort service load. |

The updater also makes cleanup idempotent in practice: missing staged files and missing temporary property lists are ignored. The comment in `cleanup` is significant: removing the updater job is intentionally the final cleanup action because `launchctl remove` may terminate the updater process.

## Integration with the Client Update Lifecycle

Platform Update Scripts Macos is a low-level implementation used by the broader client update lifecycle. The surrounding client modules provide the staged artifact, update state, boot marker, service label, and launch parameters. The script then supplies the platform-specific mechanics required to complete the handoff.

The relationship can be summarized as follows:

```mermaid
flowchart TD
    UpdateService["Client Update Service"] -->|"reserves update and stages binary"| Launcher["macOS Updater Launcher"]
    Launcher -->|"renders plist and script arguments"| Templates["Platform Update Scripts Macos"]
    Templates -->|"stops and replaces executable"| Launchd["launchd Service"]
    Launchd -->|"writes startup marker"| Verification["Boot Verification"]
    Verification -->|"success"| Cleanup["Cleanup and Complete"]
    Verification -->|"failure"| Rollback["Reserve Restoration"]
    Rollback -->|"restored"| Launchd
    Rollback -->|"not restored"| FailedState["Failed Update State"]
```

The module should therefore be changed together with the caller that renders `UPDATER_PLIST_TEMPLATE` or supplies the positional arguments. Changes to placeholder names, argument ordering, service labels, phase names, or marker semantics are interface changes even though the interface is represented as string templates rather than Rust traits.

## Operational Considerations

- The target service property list is expected under `/Library/LaunchDaemons`, so the caller must arrange appropriate privileges and ownership before execution.
- `launchctl unload` and `launchctl load` are treated as the service lifecycle primitives; the script does not attempt to manage a separate process directly.
- The updater waits 30 seconds for service stop and restart conditions and uses a configurable boot-marker timeout for application readiness.
- The minimum staged binary size is a corruption guard, not a full binary authenticity or signature check.
- The `.prev` file is a short-term recovery reserve. The last-known-good path is the preferred rollback source when available.
- Logs are timestamped in UTC and are emitted to the transcript configured by the generated property list.
- If no boot marker path or target version is supplied, service registration is the only startup check. Callers should provide both values when version-level verification is required.

## Public API Summary

| Symbol | Type | Responsibility |
| --- | --- | --- |
| `UPDATER_PLIST_TEMPLATE` | Rust string constant | Defines the `launchd` property-list template and argument wiring. |
| `UPDATE_SCRIPT_MACOS` | Rust string constant | Defines the Bash update, verification, rollback, and cleanup implementation. |

These constants are the complete public surface of the module. Runtime behavior is determined by the generated script and by the values substituted into the property-list and script argument contract.
