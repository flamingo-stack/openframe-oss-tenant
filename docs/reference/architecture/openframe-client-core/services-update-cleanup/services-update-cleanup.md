# Services Update Cleanup

## Overview

The Services Update Cleanup module is a post-update housekeeping service from the OpenFrame client library. It removes obsolete executable backups, stale updater artifacts, and temporary files left by script-based update flows while avoiding files that may still be in use.

The implementation is provided by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and runs as part of this repository's OpenFrame client. Its source is [update_cleanup_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/update_cleanup_service.rs).

## Responsibilities

The Services Update Cleanup module has four primary responsibilities:

1. Discover the executable currently being cleaned up, or accept an explicit executable path for tests and non-running binaries.
2. Remove old binary backup files located beside the executable.
3. Remove the `.prev` pre-swap copy after the updated binary has completed its boot verification and promotion.
4. Sweep stale updater artifacts from the operating-system temporary directory and the configured update staging directory.

Cleanup is deliberately best effort. A failure to remove one artifact is logged as a warning and does not prevent the service from attempting the remaining cleanup operations.

## Module Context

The module belongs to the OpenFrame client service layer. It does not perform the update itself, manage update state, or launch an updater. Instead, it cleans artifacts produced by those update mechanisms after the client is in a safe position to remove them.

The implementation depends on two client-library facilities:

- The update cleanup age threshold, `TEMP_LEFTOVER_MIN_AGE_SECS`, from the client update configuration.
- `get_update_staging_directory`, which identifies the client-managed staging location.

At runtime, the client uses the library code supplied by the OpenFrame OSS Library, pinned by this repository to the `openframe_agent_lib` Cargo dependency version `v0.0.5`.

## Architecture Overview

```mermaid
flowchart LR
    UpdateFlow["Client Update Flow"] --> Cleanup["UpdateCleanupService"]
    Cleanup --> BinaryBackups["Executable Directory"]
    Cleanup --> TempDirectory["Operating-System Temp Directory"]
    Cleanup --> StagingDirectory["Update Staging Directory"]
    Cleanup --> Logs["Tracing Logs"]
    Config["Update Configuration"] --> Cleanup
    Directories["Directory Helpers"] --> Cleanup
```

The service is intentionally narrow: update orchestration supplies the timing, while this module supplies artifact selection and removal rules.

## Core Types And Functions

### `UpdateCleanupService`

`UpdateCleanupService` stores one value:

- `exe_path`: the binary whose neighboring backups and pre-swap copy are managed.

The type derives `Clone`, allowing the cleanup service to be moved into asynchronous or background client tasks without reconstructing its path.

### `new`

`new` creates a service for the currently running client executable. It calls the operating system's current-executable lookup and converts lookup failure into an error with the context `Failed to get current executable path`.

This constructor is appropriate for normal client runtime use because it binds cleanup to the binary that is executing.

### `for_binary`

`for_binary` creates a service for an explicitly supplied executable path. It does not validate that the path exists at construction time.

This constructor supports cleanup of a staged or test binary and separates path selection from filesystem operations.

### `cleanup_all`

`cleanup_all` is the routine post-update sweep:

1. It removes all matching old backups next to the configured executable.
2. It computes the configured minimum age from `TEMP_LEFTOVER_MIN_AGE_SECS`.
3. It sweeps stale updater artifacts in the system temporary directory.
4. It sweeps the update staging directory when that directory differs from the system temporary directory.
5. It logs the total number of removed files when at least one artifact was deleted.

The method is asynchronous, although its filesystem operations are synchronous. The asynchronous signature allows the caller to integrate the cleanup operation into the client's async service lifecycle.

An error from executable-directory discovery or executable-name discovery is logged and converted into zero cleanup results for that backup pass. Temporary-artifact cleanup continues independently.

### `remove_pre_swap_copy`

`remove_pre_swap_copy` derives a sibling path by appending `.prev` to the configured executable path. For example, an executable path ending in `openframe-client` produces a pre-swap path ending in `openframe-client.prev`.

The method:

- Returns immediately when the `.prev` file does not exist.
- Removes the file when present.
- Logs successful removal at info level.
- Logs removal failure at warning level.

The method is separate from `cleanup_all` because the pre-swap copy has a stricter lifecycle: it must remain available until the replacement binary has successfully booted and been promoted.

### `sweep_temp_leftovers`

`sweep_temp_leftovers` accepts a minimum age and applies the same stale-artifact policy to two locations:

- The operating-system temporary directory returned by the standard library.
- The client update staging directory returned by the directory helper.

When both paths refer to the same directory, it sweeps that directory only once. It returns the total number of removed entries.

### `sweep_update_leftovers`

`sweep_update_leftovers` performs the actual directory scan. It recognizes only these artifact names:

- Names beginning with `openframe-update-`, including staged binaries and directories.
- Names beginning with `openframe-updater-` and ending in `.ps1` or `.sh`.

The `min_age` argument controls safety behavior:

- `Some(duration)`: an artifact is eligible only when its modification time is at least that old.
- `None`: matching artifacts are removed regardless of age, which supports unconditional cleanup such as uninstall handling.

If metadata or modification-time inspection fails while an age limit is active, the entry is treated as too fresh and is skipped. This fail-closed behavior prevents uncertain filesystem state from causing a potentially active updater artifact to be deleted.

Directories are removed recursively with `remove_dir_all`; files are removed with `remove_file`.

## Cleanup Flow

```mermaid
flowchart TD
    Start["Start Post-Update Cleanup"] --> Backups["Find Executable Backups"]
    Backups --> BackupResult{{"Backup Scan Succeeds?"}}
    BackupResult -->|"Yes"| RemoveBackups["Remove Matching Backup Files"]
    BackupResult -->|"No"| WarnBackups["Log Warning And Continue"]
    RemoveBackups --> Temp["Sweep Temporary Artifacts"]
    WarnBackups --> Temp
    Temp --> SystemTemp["Scan System Temp Directory"]
    SystemTemp --> StagingCheck{{"Staging Directory Differs?"}}
    StagingCheck -->|"Yes"| Staging["Scan Update Staging Directory"]
    StagingCheck -->|"No"| Count["Report Cleanup Count"]
    Staging --> Count
    Count --> Finish["Finish"]
```

## Artifact Selection Rules

### Executable Backups

The service derives a backup prefix from the executable filename:

```text
<executable-name>.backup.
```

Every directory entry beside the executable whose name starts with that prefix is treated as an old backup file. The implementation calls `remove_file` for each match. It does not recursively traverse the executable directory and does not remove unrelated files.

The backup scan requires both an executable parent directory and an executable filename. If either cannot be derived, the scan reports an error and the caller logs it.

### Pre-Swap Copy

The pre-swap copy is a single sibling path formed by appending `.prev` to the complete executable path. It is not age-filtered and is not part of the broad temporary-directory sweep.

This distinction prevents a successful update from leaving the rollback or boot-verification copy behind while also avoiding premature deletion during the swap process.

### Temporary And Staging Artifacts

Temporary cleanup is prefix- and suffix-based rather than a blanket directory purge. The service removes only recognized updater artifacts and leaves unrelated temporary files untouched.

A minimum age is required for normal post-update cleanup because a freshly created updater script or staged binary may still be executing, locked, or needed by a parent process. The age check uses filesystem modification time and skips entries when that information cannot be safely established.

## Error Handling And Observability

The service follows a best-effort policy:

- Constructor failure is returned to the caller because no meaningful executable target can be established.
- Backup discovery failure is logged and isolated from temporary cleanup.
- Directory-read failure produces no candidates for that directory.
- Individual removal failures are logged and do not stop processing of other entries.
- Successful removals are logged with the affected path.
- `cleanup_all` logs an aggregate count only when at least one artifact was removed.

This policy favors client availability over strict cleanup completion. A locked file, permission problem, or transient filesystem error may leave an artifact for a later cleanup attempt.

## Lifecycle Integration

A typical update lifecycle uses the service in two phases:

```mermaid
sequenceDiagram
    participant Update as Update Handler
    participant Client as Updated Client
    participant Cleanup as Update Cleanup Service
    participant FS as File System
    Update->>Client: Start replacement binary
    Client->>Client: Verify boot and promote update
    Client->>Cleanup: Remove pre-swap copy
    Cleanup->>FS: Delete executable.prev
    Update->>Cleanup: Run routine cleanup
    Cleanup->>FS: Remove old backups
    Cleanup->>FS: Remove stale temp and staging artifacts
    Cleanup-->>Update: Log cleanup outcome
```

The sequence reflects the safety boundary in the source implementation: `remove_pre_swap_copy` should occur only after the new binary has verified its boot, while `cleanup_all` handles artifacts that are already safe to age out.

## Public API Summary

| API | Purpose | Result |
| --- | --- | --- |
| `UpdateCleanupService::new` | Bind cleanup to the running executable | `Result<UpdateCleanupService>` |
| `UpdateCleanupService::for_binary` | Bind cleanup to an explicit executable path | `UpdateCleanupService` |
| `UpdateCleanupService::cleanup_all` | Run the normal post-update sweep | Asynchronous, no return value |
| `UpdateCleanupService::remove_pre_swap_copy` | Delete the executable's `.prev` copy | No return value; logs failures |
| `UpdateCleanupService::sweep_temp_leftovers` | Sweep system temp and staging directories | Number of removed entries |
| `UpdateCleanupService::sweep_update_leftovers` | Sweep one directory with optional age filtering | Number of removed entries |

## Testing Considerations

The source declares a companion test module in `update_cleanup_service_tests.rs`. Tests for this service should focus on filesystem behavior and safety boundaries:

- Backup names matching `<executable-name>.backup.` are removed.
- Unrelated files are preserved.
- Existing `.prev` files are removed, while absent `.prev` files are harmless.
- Both files and directories beginning with `openframe-update-` are handled.
- Only `.ps1` and `.sh` files with the `openframe-updater-` prefix are handled.
- Fresh artifacts are preserved when a minimum age is supplied.
- Metadata or modification-time failures do not make age-filtered cleanup destructive.
- `None` removes matching artifacts without applying an age check.
- Identical temporary and staging directories are not scanned twice.
- One failed removal does not prevent later candidates from being processed.

Tests should use `for_binary` and isolated temporary directories rather than depending on the path of the running test executable.

## Operational Guidance

When diagnosing leftover update files, inspect the client log for the exact path and whether the failure occurred during backup, pre-swap, or temporary-artifact cleanup. A leftover file is not necessarily an update failure: it may indicate that the file was still young, locked, inaccessible, or otherwise unsafe to remove at the time of the sweep.

The module does not provide retry scheduling. Repeated cleanup attempts are owned by the surrounding client lifecycle. Cleanup callers should invoke the routine after a successful update and may invoke it again during later startup or maintenance flows.

## Dependency Boundary

The Services Update Cleanup module is implemented in the OpenFrame OSS Library rather than in this tenant repository. This repository consumes that implementation through the OpenFrame client artifact. The tenant deployment supplies the client runtime and its filesystem environment; the library implementation owns the cleanup rules and logging behavior.

For the update state machine, updater launchers, and update-handler orchestration, refer to the corresponding client-library services in the OpenFrame OSS Library. Those relationships are described here without adding links to documentation files that have not been verified in this run.
