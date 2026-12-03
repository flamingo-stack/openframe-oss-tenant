# Update Cleanup Service

The Update Cleanup Service is the post-update filesystem cleanup component used by the OpenFrame client. It removes obsolete executable backups, temporary updater artifacts, and staged files while avoiding files that may still be in use. The service is implemented in the OpenFrame OSS Library and runs as part of the client supplied by this repository.

Source implementation: [Update Cleanup Service in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/update_cleanup_service.rs)

## Purpose and Scope

The Update Cleanup Service provides three cleanup operations:

- `cleanup_all` performs the routine post-update sweep.
- `remove_pre_swap_copy` removes the temporary executable copy created during an atomic binary replacement.
- `sweep_temp_leftovers` and `sweep_update_leftovers` remove stale script-based updater artifacts from temporary and staging directories.

The service is deliberately conservative. Routine cleanup removes only recognized artifacts, and temporary updater files are removed only after they exceed a configured minimum age. This prevents cleanup from deleting files belonging to an update that is still running.

## Position in the OpenFrame Client

The module belongs to the `openframe-client-core` client library. The tenant repository consumes the client implementation from the `openframe_agent_lib` artifact; the implementation shown here is not duplicated in the tenant service itself.

```mermaid
flowchart LR
    UpdateHandler["Update Handler Service"] --> Cleanup["Update Cleanup Service"]
    UpdateClient["OpenFrame Client Update Service"] --> Cleanup
    Cleanup --> BinaryDir["Executable Directory"]
    Cleanup --> TempDir["System Temporary Directory"]
    Cleanup --> StagingDir["Update Staging Directory"]
    Cleanup --> Logs["Structured Logs"]
```

The exact caller sequence depends on the update lifecycle. The cleanup service is independent of the update transport and focuses on local filesystem state after an update or during uninstall-related cleanup.

## Architecture Overview

`UpdateCleanupService` is a small, cloneable service object containing the path of the executable whose update artifacts should be managed.

```mermaid
classDiagram
    class UpdateCleanupService {
        -PathBuf exe_path
        +new() Result~Self~
        +for_binary(exe_path) Self
        +cleanup_all() async
        +remove_pre_swap_copy() void
        +sweep_temp_leftovers(min_age) usize
        +sweep_update_leftovers(dir, min_age) usize
        -cleanup_all_old_backups() Result~usize~
        -matching_entries(dir, predicate) Vec~PathBuf~
    }

    class UpdateConfiguration {
        TEMP_LEFTOVER_MIN_AGE_SECS
    }

    class DirectoryUtilities {
        get_update_staging_directory()
    }

    UpdateCleanupService ..> UpdateConfiguration : reads age threshold
    UpdateCleanupService ..> DirectoryUtilities : resolves staging directory
```

### Service Construction

`new` obtains the path of the currently running executable with `std::env::current_exe`. If the operating system cannot provide that path, construction fails with contextual error information.

`for_binary` creates a service for an explicitly supplied executable path. This supports cleanup for a binary other than the currently running process and makes the filesystem behavior easier to exercise in isolation.

## Cleanup Operations

### Routine Cleanup With `cleanup_all`

`cleanup_all` is the high-level asynchronous entry point. It performs two independent sweeps:

1. It removes all old backups next to the configured executable.
2. It removes recognized updater leftovers from the system temporary directory and, when different, the update staging directory.

Backup cleanup errors are logged as warnings rather than returned to the caller. Temporary cleanup reports its count directly. If one or more files are removed, the service emits a summary log entry.

```mermaid
flowchart TD
    Start["Start cleanup_all"] --> Backups["Find executable backups"]
    Backups --> RemoveBackups["Remove matching backup files"]
    RemoveBackups --> TempSweep["Sweep temporary leftovers"]
    TempSweep --> AgeCheck{{"Older than configured age?"}}
    AgeCheck -->|"No"| Skip["Keep artifact"]
    AgeCheck -->|"Yes"| RemoveArtifact["Remove file or directory"]
    Skip --> Summary["Log cleanup summary when files were removed"]
    RemoveArtifact --> Summary
    Summary --> Finish["Finish"]
```

The method is asynchronous to fit the client service lifecycle, but the filesystem operations shown in the implementation are synchronous. Callers should therefore invoke it from an appropriate lifecycle task and avoid assuming that it provides asynchronous filesystem parallelism.

### Removing Pre-Swap Copies

`remove_pre_swap_copy` derives a sibling path by appending `.prev` to the executable path. For example, an executable path ending in `openframe-client` produces a pre-swap path ending in `openframe-client.prev`.

The method:

- Returns immediately when the `.prev` file is absent.
- Removes the file when present.
- Logs successful removal at info level.
- Logs a warning if removal fails.

The pre-swap copy is temporary by design. It is needed while the replacement binary verifies that it can boot, but it is no longer needed after successful promotion.

### Removing Old Executable Backups

The private `cleanup_all_old_backups` operation examines the directory containing `exe_path`. It builds a prefix from the executable filename in the form:

```text
<executable-name>.backup.
```

Every direct directory entry beginning with that prefix is treated as an old backup and passed to `fs::remove_file`. The method counts successful removals and returns that count. Directory traversal failures produce an empty match set, while failures to remove individual files are logged and do not stop processing of other entries.

This operation intentionally matches only sibling entries with the expected prefix. It does not recursively search the executable directory and does not remove unrelated files.

### Sweeping Temporary and Staging Directories

`sweep_temp_leftovers` checks two locations:

- The operating system temporary directory returned by `std::env::temp_dir`.
- The update staging directory returned by `get_update_staging_directory`.

The staging directory is scanned only when it differs from the system temporary directory, preventing duplicate work and duplicate log messages.

Routine cleanup passes `Some(min_age)` to `sweep_update_leftovers`, where `min_age` is derived from `TEMP_LEFTOVER_MIN_AGE_SECS`. An artifact is retained when its metadata cannot be read, its modification time cannot be read, or its elapsed age cannot be determined. This fail-closed behavior favors protecting potentially active update files over aggressive deletion.

## Artifact Matching Rules

`sweep_update_leftovers` scans only direct entries in the supplied directory. It recognizes:

- Names beginning with `openframe-update-`, including staged binaries and directories.
- Names beginning with `openframe-updater-` and ending in `.ps1`.
- Names beginning with `openframe-updater-` and ending in `.sh`.

Recognized entries are removed as follows:

- Directories are removed recursively with `remove_dir_all`.
- Regular files are removed with `remove_file`.

The method returns the number of successfully removed entries. It logs each successful removal and warns for each failed removal. A directory-read failure results in zero removals and does not propagate an error.

```mermaid
flowchart LR
    Directory["Candidate Directory"] --> Entry["Read Direct Entry"]
    Entry --> Match{{"Recognized updater name?"}}
    Match -->|"No"| Next["Inspect next entry"]
    Match -->|"Yes"| Mode{{"Age filter enabled?"}}
    Mode -->|"Yes"| Fresh{{"Artifact is too young or age unknown?"}}
    Fresh -->|"Yes"| Next
    Fresh -->|"No"| Kind{{"Directory?"}}
    Mode -->|"No"| Kind
    Kind -->|"Yes"| RemoveDir["Remove recursively"]
    Kind -->|"No"| RemoveFile["Remove file"]
    RemoveDir --> Count["Count success or log warning"]
    RemoveFile --> Count
    Count --> Next
```

## Lifecycle and Data Flow

The service does not exchange domain messages or persist an update ledger. Its inputs are local paths, directory metadata, and the configured age threshold. Its outputs are filesystem mutations and diagnostic logs.

```mermaid
sequenceDiagram
    participant Update as Update Lifecycle
    participant Cleanup as Update Cleanup Service
    participant Binary as Executable Directory
    participant Temp as Temporary Directory
    participant Stage as Staging Directory

    Update->>Cleanup: cleanup_all()
    Cleanup->>Binary: Find and remove old backup files
    Binary-->>Cleanup: Removal count and errors
    Cleanup->>Temp: Sweep recognized updater artifacts
    Temp-->>Cleanup: Remove artifacts older than threshold
    Cleanup->>Stage: Sweep when staging differs from temp
    Stage-->>Cleanup: Remove artifacts older than threshold
    Cleanup-->>Update: Log outcome and return
```

## Error Handling and Safety

The implementation distinguishes between construction errors and cleanup errors:

- Construction errors from `new` are returned because the service cannot be correctly initialized without an executable path.
- Cleanup failures are generally best effort. Individual failures are logged and processing continues.
- Directory enumeration failures return no candidates rather than causing a cleanup operation to fail.
- Unknown or unreadable modification times are treated as too fresh when an age filter is active.
- The service never removes arbitrary temporary files; names must match the updater-specific patterns.

These choices make cleanup suitable for post-update housekeeping, where failure to remove a stale artifact is less serious than disrupting an active update or taking down the running client.

## Configuration

The routine age threshold comes from `TEMP_LEFTOVER_MIN_AGE_SECS` in the client update configuration. The value is converted to a `Duration` before being passed to `sweep_temp_leftovers`.

The service itself does not expose a configuration setter. Callers that need a custom threshold can invoke `sweep_temp_leftovers` directly, or call `sweep_update_leftovers` with an explicit directory and optional age policy.

Passing `None` as the age policy is intended for unconditional cleanup scenarios such as uninstall. In that mode, recognized update artifacts are removed regardless of age. Routine post-update cleanup should use an age limit.

## Operational Observability

The service uses structured `info` and `warn` logging:

- Info logs identify removed pre-swap copies, backups, and updater leftovers.
- A final info log reports the total number of files or entries removed by `cleanup_all` when the count is nonzero.
- Warning logs identify filesystem failures without preventing remaining candidates from being processed.

No metrics or remote status messages are emitted directly by this module. Operators should use client logs and the surrounding update lifecycle status when diagnosing incomplete cleanup.

## Testing Considerations

The implementation declares a companion test module in `update_cleanup_service_tests.rs`. Tests for this service should cover:

- Construction with the current executable and with an explicit binary path.
- Removal of an existing `.prev` file and no-op behavior when it is absent.
- Matching and removal of executable backup files.
- Recognition of `openframe-update-*` entries.
- Recognition of `.ps1` and `.sh` updater scripts only when they use the `openframe-updater-` prefix.
- Retention of unrelated files.
- Retention of artifacts younger than the configured minimum age.
- Retention when file age cannot be determined.
- Recursive removal of matching directories.
- Best-effort behavior when entries cannot be removed.

Tests should use isolated temporary directories and explicit paths through `for_binary` and `sweep_update_leftovers` so they do not modify the host executable directory or the process-wide temporary directory.

## Summary

Update Cleanup Service is the client-side safety boundary for removing obsolete update files. It combines narrowly scoped filename matching, age-based protection for potentially active artifacts, best-effort error handling, and structured logging. Its implementation comes from OpenFrame OSS Library and is executed by the OpenFrame client consumed by OpenFrame OSS Tenant.
