# Update Cleanup Service

The Update Cleanup Service is the post-update filesystem cleanup component used by the OpenFrame client. It removes obsolete executable backups, stale updater artifacts, and the pre-swap executable copy after the replacement binary has successfully booted.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` client code and runs as part of the OpenFrame client assembled by this repository. Its design is intentionally conservative: cleanup failures are logged rather than propagated from the routine sweep, and recently modified temporary artifacts are retained because another updater process may still use them.

Implementation source: [Update Cleanup Service in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/update_cleanup_service.rs)

## Purpose and Responsibilities

The Update Cleanup Service owns cleanup tasks associated with replacing the running client binary:

- Determine the current executable path when constructed for the running process.
- Remove backup files adjacent to the executable whose names begin with the executable name followed by `.backup.`.
- Remove the `.prev` pre-swap copy when the caller has confirmed that the new binary is healthy.
- Sweep old script-based updater artifacts from the operating-system temporary directory.
- Sweep the configured update staging directory when it differs from the operating-system temporary directory.
- Preserve artifacts newer than the configured minimum age during routine cleanup.
- Report successful removals and failures through the tracing system without making routine cleanup fatal.

It does not perform the update itself, launch an updater, verify the new binary, or persist update state. Those responsibilities belong to the surrounding update lifecycle, including the client update, update handler, updater launcher, binary writer, and update-state components represented elsewhere in the module tree.

## Position in the Client Architecture

The service is a Rust component under the OpenFrame client service layer. It receives filesystem locations from platform and configuration helpers, then applies narrowly scoped filename and age policies.

```mermaid
flowchart LR
    UpdateLifecycle["Update Lifecycle"] --> Cleanup["Update Cleanup Service"]
    Cleanup --> BinaryPath["Running Binary Path"]
    Cleanup --> TempDir["Operating-System Temp Directory"]
    Cleanup --> StagingDir["Update Staging Directory"]
    Cleanup --> Filesystem["Filesystem"]
    Cleanup --> Logs["Tracing Logs"]
    Config["Update Configuration"] --> Cleanup
```

The module tree identifies the following closely related responsibilities:

- `openframe-client-update-service` reserves and applies client updates.
- `update-handler-service` handles pending updates, boot attempts, and update failures.
- `update-state-service` persists and clears update state.
- `platform-binary-writer` writes and replaces executable files.
- `platform-updater-launcher-*` launches platform-specific updater processes.
- `platform-directories` supplies the update staging directory.
- `platform-windows-cleanup` provides Windows-specific binary cleanup scripting.

These components are architectural neighbors rather than implementations duplicated by the Update Cleanup Service. The Update Cleanup Service performs the final local sweep after update activity has left files behind.

## Core Types and Operations

### `UpdateCleanupService`

`UpdateCleanupService` is a cloneable service object containing one field:

- `exe_path: PathBuf`: the executable whose adjacent backup files are eligible for cleanup.

The path is supplied either automatically by `new` or explicitly by `for_binary`.

### `new`

`new` calls the process environment to obtain the current executable path. If that lookup fails, it returns an error with the context `Failed to get current executable path`. Otherwise, it delegates to `for_binary`.

This constructor is appropriate for cleanup initiated by the running OpenFrame client.

### `for_binary`

`for_binary` constructs a service for an arbitrary executable path. This supports cleanup of a target binary other than the process that is currently running and makes the path-dependent behavior straightforward to test.

### `cleanup_all`

`cleanup_all` is the routine post-update sweep and is asynchronous because it is intended to be called from the client's asynchronous service environment. Its sequence is:

1. Remove old executable backups adjacent to `exe_path`.
2. Log a warning if the backup sweep cannot determine the executable directory or name.
3. Sweep old updater artifacts in the operating-system temporary directory.
4. Sweep the configured update staging directory if it is a distinct path.
5. Log the total number of removed files or directories when at least one artifact was removed.

The backup sweep and temporary-artifact sweep are independent. A failure while discovering or removing a backup does not prevent the temporary-artifact sweep from running.

### `remove_pre_swap_copy`

`remove_pre_swap_copy` derives a sibling path by appending `.prev` to the configured executable path. If that path does not exist, the operation returns without logging. If it exists, the service attempts to remove it and logs either the successful removal or a warning.

The method is deliberately separate from `cleanup_all`: the pre-swap copy is retained until the new binary has verified its boot, while stale backups and old updater artifacts can be swept as part of routine cleanup.

### `sweep_temp_leftovers`

`sweep_temp_leftovers` accepts a minimum age and applies the same artifact policy to two locations:

1. The process temporary directory returned by the operating system.
2. The update staging directory returned by `get_update_staging_directory`, when it is not the same directory.

It returns the number of successfully removed entries. A directory that cannot be read contributes zero removals rather than an error.

### `sweep_update_leftovers`

`sweep_update_leftovers` performs the filename filtering and deletion for one directory. It recognizes these updater artifact forms:

- Names beginning with `openframe-update-`, including staged binaries and directories.
- Names beginning with `openframe-updater-` and ending in `.ps1`.
- Names beginning with `openframe-updater-` and ending in `.sh`.

When `min_age` is `Some(duration)`, an entry is retained if its modification time cannot be read, its elapsed age cannot be determined, or its age is less than the requested duration. This fail-closed behavior avoids deleting an artifact whose freshness is unknown.

When `min_age` is `None`, matching entries are removed regardless of age. The method removes directories recursively and files directly.

## Cleanup Data Flow

```mermaid
flowchart TD
    Start["Cleanup Request"] --> BackupSweep["Find Adjacent Backup Files"]
    BackupSweep --> BackupFilter["Name Starts With Executable Backup Pattern"]
    BackupFilter --> BackupDelete["Remove Matching Files"]
    Start --> TempSweep["Sweep Temporary Locations"]
    TempSweep --> TempFilter["Recognize Updater Artifact Names"]
    TempFilter --> AgeCheck{"Artifact Older Than Minimum Age?"}
    AgeCheck -->|"Yes"| DeleteArtifact["Remove File Or Directory"]
    AgeCheck -->|"No Or Unknown"| RetainArtifact["Retain Artifact"]
    BackupDelete --> Count["Accumulate Removal Count"]
    DeleteArtifact --> Count
    RetainArtifact --> Count
    Count --> Log["Log Cleanup Result"]
```

The age check applies only to updater artifacts found by `sweep_update_leftovers`. Adjacent executable backups are removed based on their filename pattern and are not age-filtered by that method.

## Update Lifecycle Interaction

The service participates in a staged replacement flow. The old executable may be preserved as a pre-swap copy, the updater may leave temporary scripts or staged binaries, and the replacement process may create backup files next to the executable. Cleanup is safe only at the appropriate lifecycle points.

```mermaid
sequenceDiagram
    participant Handler as Update Handler
    participant Updater as Updater Process
    participant Client as OpenFrame Client
    participant Cleanup as Update Cleanup Service
    participant FS as Filesystem
    Handler->>Updater: Launch replacement workflow
    Updater->>FS: Stage and swap executable
    Updater-->>Client: Start replacement client
    Client->>Handler: Record boot attempt
    Handler->>Handler: Verify successful boot
    Handler->>Cleanup: Run routine cleanup
    Cleanup->>FS: Remove old backups
    Cleanup->>FS: Sweep aged updater artifacts
    Handler->>Cleanup: Remove pre-swap copy after promotion
    Cleanup->>FS: Remove executable.prev
```

The exact caller sequencing is owned by the broader client update lifecycle. The important invariant exposed by this service is that `remove_pre_swap_copy` should not be treated as an unconditional first step: the `.prev` file may be needed for recovery until the replacement has been validated.

## File Selection and Safety Rules

### Adjacent Executable Backups

The private backup sweep derives the executable directory and filename from `exe_path`. It then selects entries whose names start with:

```text
<executable-name>.backup.
```

Only matching directory entries are passed to `remove_file`. If the directory cannot be read, the sweep returns an empty set. If an individual removal fails, the failure is logged and the remaining candidates are still processed.

### Temporary and Staging Artifacts

The temporary sweep delegates to `sweep_update_leftovers`, which checks only the recognized updater prefixes and extensions. Unrelated files in either directory are ignored.

For age-aware cleanup, inability to read metadata or calculate elapsed time is treated as `too_fresh`. This prevents an uncertain entry from being deleted by a normal maintenance sweep.

For uninstall-style cleanup, callers can pass `None` as the age threshold to request unconditional removal of matching artifacts. The Update Cleanup Service itself exposes this policy through the public `sweep_update_leftovers` operation; `cleanup_all` uses the age-protected path.

### Failure Handling

The service follows best-effort cleanup semantics:

- Constructor failure is returned to the caller because no reliable executable path is available.
- Directory enumeration failure produces no candidates and no propagated error.
- Individual deletion failures produce warnings and do not stop other candidates.
- Routine backup-sweep failures are logged by `cleanup_all` and do not suppress temporary cleanup.
- A successful cleanup reports a count through an informational log entry.

## Configuration and Platform Dependencies

The routine sweep imports `TEMP_LEFTOVER_MIN_AGE_SECS` from the client's update configuration. `cleanup_all` converts that value to a `Duration` and uses it as the minimum age for temporary and staging artifacts.

The staging location comes from `get_update_staging_directory`. Because the service also checks the operating-system temporary directory, it avoids double-counting when both locations resolve to the same path.

The implementation uses standard filesystem operations and platform-neutral path handling. Platform-specific updater behavior is represented by the artifact names it recognizes, including PowerShell and shell updater scripts. Platform-specific launching, executable replacement, permissions, and service control remain outside this module.

## Operational Observability

The service uses tracing events to make cleanup observable without requiring a separate result object:

- `info`: successful removal of a pre-swap copy, old backup, or updater leftover.
- `info`: total number of removed old files after a routine sweep.
- `warn`: inability to remove a particular file or directory.
- `warn`: failure to perform the old-backup sweep as a whole.

A zero-removal run is quiet at the summary level. This is expected when no stale artifacts exist or when all matching entries are still within the freshness window.

## Testing Considerations

The implementation declares a colocated test module through `update_cleanup_service_tests.rs`. The public `for_binary` constructor and the standalone `sweep_update_leftovers` operation provide useful seams for filesystem-focused tests.

Tests should cover at least:

- Construction with an explicit executable path.
- Discovery and removal of matching `.backup.` files.
- Removal of an existing `.prev` file and no-op behavior when it is absent.
- Recognition of `openframe-update-*` entries.
- Recognition of `.ps1` and `.sh` files only when they use the `openframe-updater-` prefix.
- Retention of young artifacts.
- Retention when metadata or modification time cannot be evaluated.
- Unconditional removal when no minimum age is supplied.
- Recursive removal of matching directories.
- Continued processing after an individual deletion failure.
- Avoidance of a duplicate sweep when the staging directory equals the system temporary directory.

Tests should use isolated temporary directories and explicit paths rather than relying on the host's shared temporary contents.

## Summary

The Update Cleanup Service is a small, defensive boundary around filesystem cleanup after client updates. It separates lifecycle-sensitive removal of the `.prev` executable copy from routine cleanup, recognizes only known updater artifact patterns, protects recently modified entries, and reports failures without turning maintenance into a client failure. Its implementation is supplied by the OpenFrame OSS Library and is consumed by the OpenFrame client update lifecycle in this repository.
