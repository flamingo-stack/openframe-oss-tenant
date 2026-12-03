# Platform Binary Writer

The Platform Binary Writer module provides the OpenFrame Client with the filesystem operations required to install or replace executable binaries safely across supported operating systems. It creates parent directories, writes and flushes binary contents, synchronizes the file when possible, applies executable permissions on Unix-like systems, and handles platform-specific replacement and file-lock behavior.

The implementation is supplied by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and runs as part of the OpenFrame Client Core module. Its source is [binary_writer.rs in the OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/binary_writer.rs).

## Responsibilities

The Platform Binary Writer has five public responsibilities:

- **Path derivation:** Computes the rename-aside path used when a Windows executable is locked.
- **Binary persistence:** Writes bytes to a target path and ensures the write is flushed before the handle is closed.
- **Executable replacement:** Uses a staged rename on macOS and the standard writer on other platforms.
- **Permission normalization:** Sets Unix executable permissions to `0755`.
- **Startup coordination:** On Windows, waits for the executable to become exclusively openable before it is started, subject to a timeout.

The module is deliberately narrow. It does not download artifacts, decide whether an update is applicable, launch an updater, or manage service state. Those concerns belong to the surrounding client update and platform-service layers. The Platform Binary Writer is the low-level boundary that turns an in-memory byte array into an executable file on disk.

## Architecture Overview

The module is an asynchronous filesystem adapter built on Tokio. Its behavior is selected at compile time where operating-system semantics differ.

```mermaid
flowchart LR
    UpdateFlow["Client update flow"] --> Writer["Platform Binary Writer"]
    Writer --> Bytes["Executable bytes"]
    Writer --> Filesystem["Target filesystem"]
    Writer --> Permissions["Unix permissions"]
    Writer --> LockRecovery["Windows lock recovery"]
    Writer --> StartupProbe["Windows unlock probe"]
    Filesystem --> Executable["Install or replace executable"]
```

The module is implemented in the OpenFrame OSS Library, while the OpenFrame Client Core module consumes it during client-binary update workflows. The repository's published client artifact is therefore the execution context, but the file-writing behavior and platform branching come from the library implementation.

## Public API

| Function | Availability | Purpose |
| --- | --- | --- |
| `aside_path(path)` | All platforms | Returns `path` with `.old` appended to its operating-system string representation. |
| `write_executable(bytes, path)` | All platforms | Creates or replaces a file, writes bytes, flushes and synchronizes it, closes the handle, then applies executable permissions. |
| `replace_executable(bytes, path)` | All platforms | Replaces an executable using the macOS staged-rename strategy or delegates to `write_executable` elsewhere. |
| `set_executable_permissions(path)` | All platforms | Applies mode `0755` on Unix-like systems and performs no operation on non-Unix systems. |
| `wait_until_executable_unlocked(path, max_wait)` | Windows | Polls for an exclusive open and returns whether the file became available before the timeout. |

All filesystem operations return `anyhow::Result` except `aside_path`, `set_executable_permissions`'s successful result, and the Windows unlock wait, which returns a boolean status. Errors are enriched with the affected path so callers can report actionable failures.

## Write Pipeline

`write_executable` follows a consistent sequence regardless of operating system:

1. Creates the target's parent directory when the path has one.
2. Attempts to create or truncate the target file.
3. If creation fails, logs the failure and invokes the file ACL helper to restore writability.
4. On Windows, removes a stale aside file and attempts to rename the locked target to its `.old` path.
5. Retries file creation after recovery.
6. Writes all bytes and flushes the userspace file buffer.
7. Calls `sync_all` with the configured binary synchronization timeout.
8. Closes the file handle before permissions are changed or another process can execute the file.
9. Applies executable permissions where supported.
10. Logs the final path and byte count.

```mermaid
flowchart TD
    Start["Receive bytes and target path"] --> Parent["Create parent directory"]
    Parent --> Create["Create or truncate target"]
    Create --> Created{{"Created?"}}
    Created -->|"Yes"| Write["Write all bytes"]
    Created -->|"No"| Recover["Restore writability and recover lock"]
    Recover --> Retry["Retry file creation"]
    Retry --> RetryResult{{"Retry succeeded?"}}
    RetryResult -->|"No"| Error["Return contextual error"]
    RetryResult -->|"Yes"| Write
    Write --> Flush["Flush file"]
    Flush --> Sync["Synchronize with bounded wait"]
    Sync --> Close["Close writer handle"]
    Close --> Permissions["Set executable permissions"]
    Permissions --> Done["Log and return success"]
```

### Directory Creation

The parent directory is created recursively before the file is opened. A failure is returned with a message identifying the directory, so missing installation directories are distinguished from write failures.

### Write, Flush, And Synchronization

The implementation uses Tokio's asynchronous file and write APIs. `write_all` ensures the supplied byte slice is fully handed to the file abstraction, and `flush` pushes buffered data through the file handle.

The subsequent `sync_all` is wrapped in a timeout controlled by `BINARY_SYNC_TIMEOUT_SECS`. A synchronization error or timeout is logged as a warning and does not fail the write operation. This is an intentional availability tradeoff: the client continues after a slow or unsupported storage synchronization while still attempting the durable operation.

The file handle is explicitly dropped after synchronization handling. Closing the writer before a later launch or replacement step prevents the writer itself from being the process that holds the executable open.

## Recovery And Replacement Semantics

### Generic Write Recovery

If the initial `File::create` fails, the function enters recovery mode:

- It logs the initial error.
- It calls `file_acl::ensure_writable` and ignores that helper's result because the retry determines whether recovery succeeded.
- On Windows, it removes any stale `path.old` file and attempts to rename the existing target to that aside path.
- It retries `File::create`.

A failed recovery operation is logged, but the final file-creation failure is returned with context. This preserves the original operational evidence without hiding the decisive error.

### macOS Replacement

On macOS, `replace_executable` writes to a hidden sibling staging file named from the target basename using the pattern `.<name>.new`. Once the staged write succeeds, it renames the staged file over the target. The rename provides a single replacement boundary rather than exposing a partially written target to another process.

If writing or renaming fails, the staged file is removed on a best-effort basis. Cleanup errors are intentionally not allowed to mask the original failure. A successful rename is recorded in the log as a binary replacement.

### Non-macOS Replacement

On platforms other than macOS, `replace_executable` delegates directly to `write_executable`. The platform-specific behavior therefore comes from the target operating system's normal file replacement semantics and, on Windows, the lock recovery path.

```mermaid
flowchart TD
    Replace["replace_executable"] --> Mac{{"Running on macOS?"}}
    Mac -->|"Yes"| Stage["Write hidden .new sibling"]
    Stage --> Rename["Rename staged file over target"]
    Rename --> RenameResult{{"Replacement succeeded?"}}
    RenameResult -->|"No"| Cleanup["Remove staged file best effort"]
    RenameResult -->|"Yes"| MacDone["Return success"]
    Mac -->|"No"| Direct["Call write_executable"]
    Direct --> DirectDone["Return write result"]
```

## Permissions

`set_executable_permissions` is compiled with Unix-specific permission support when the target family is Unix. It reads the current metadata, changes the mode to `0755`, and writes the updated permissions back to the filesystem.

On non-Unix platforms, the function is a successful no-op. Windows executable behavior is determined by the file format and operating-system rules rather than a Unix mode bit, so the path argument is only retained to avoid an unused-variable warning.

Permission metadata failures are returned with the target path in the error context. The permission step occurs after the writer handle has been closed, which keeps permission changes separate from the byte-write lifecycle.

## Windows Lock Handling

Windows can prevent replacement or execution while another process, an antivirus scanner, or a filesystem filter driver holds the executable. The module addresses this in two stages.

### Rename-Aside Recovery

The `aside_path` helper appends `.old` to the complete path string. For example, a target ending in `client.exe` produces an aside path ending in `client.exe.old`. During write recovery, the existing target is moved aside before the retry creates a new target.

The aside path is not a version store and does not receive a retention policy in this module. Later cleanup is the responsibility of the surrounding update or cleanup flow.

### Exclusive-Open Polling

`wait_until_executable_unlocked` is available only on Windows. It repeatedly performs an exclusive read-only open with `share_mode(0)` on a blocking thread, keeping the blocking filesystem call off the Tokio runtime.

The result is interpreted as follows:

- A successful exclusive open means the file is available and returns `true`.
- A recognized file-in-use error causes the function to sleep for `EXEC_UNLOCK_POLL_INTERVAL_MS` and retry.
- If `max_wait` expires, the function logs the elapsed time and the processes reported by the file-lock helper, then returns `false`.
- Any other probe error is logged and returns `true`, allowing startup to proceed rather than treating an unknown probe failure as a confirmed lock.

The process diagnostic is deliberately qualified: Restart Manager may report no process when a filter driver or antivirus component owns the lock. The log therefore distinguishes an empty process list from a known process list and from an unknown diagnostic failure.

```mermaid
sequenceDiagram
    participant Update as Update flow
    participant Writer as Platform Binary Writer
    participant Probe as Windows probe
    participant Holder as Writer or AV
    Update->>Writer: Wait for executable availability
    Writer->>Probe: Open with share mode zero
    alt Exclusive open succeeds
        Probe-->>Writer: Available
        Writer-->>Update: true
    else File is in use
        Probe-->>Writer: Sharing violation
        Writer->>Holder: Wait for poll interval
        Writer->>Probe: Probe again until max wait
        alt Timeout reached
            Writer-->>Update: false, start anyway
        else Lock released
            Probe-->>Writer: Available
            Writer-->>Update: true
        end
    else Other probe error
        Probe-->>Writer: Unexpected error
        Writer-->>Update: true, proceed
    end
```

## Error And Logging Model

The module combines returned errors with operational warnings:

- Directory creation, writing, flushing, final file creation, metadata lookup, permission changes, and macOS rename failures are returned to the caller.
- Synchronization failures and synchronization timeouts are warnings because the write can still proceed after the synchronization attempt.
- ACL-recovery and cleanup failures are logged without replacing the primary operation's result.
- Windows lock waits produce diagnostic warnings when the timeout expires or when the probe fails for a non-lock reason.
- Successful writes and replacements include the target path, and successful writes include the byte count.

This model lets higher-level update services decide whether a failed write should abort an update while retaining enough logs to diagnose permissions, locking, storage, and antivirus interactions.

## Integration With Client Updates

The Platform Binary Writer is a lower-level dependency for the OpenFrame Client's update path. A typical integration supplies downloaded or staged executable bytes and a destination selected by the client installation and directory services. The writer does not choose that destination or validate the binary's contents.

The surrounding update flow is responsible for coordinating concerns such as:

- Selecting the correct platform asset and version.
- Stopping or suspending a running client when required.
- Reserving an update path and maintaining update state.
- Calling `replace_executable` at the appropriate point.
- Waiting for Windows unlock availability before launching the new binary.
- Removing `.old`, staged, or other temporary files after a successful update.
- Recording the resulting client version and boot status.

Because the writer closes its handle before returning, callers can safely continue into launch or service-management operations without inheriting the writer's open handle. The writer does not itself guarantee that no other process will acquire the file after the write; the Windows polling function only checks availability at the time of each probe.

## Platform Behavior Matrix

| Concern | Unix-like systems | macOS | Windows | Other non-Unix systems |
| --- | --- | --- | --- | --- |
| Parent directory creation | Yes | Yes | Yes | Yes |
| Asynchronous write and flush | Yes | Yes | Yes | Yes |
| Bounded `sync_all` attempt | Yes | Yes | Yes | Yes |
| Executable mode update | `0755` | `0755` | No-op | No-op |
| Replacement strategy | Direct write | Staged write plus rename | Direct write with recovery | Direct write |
| Rename-aside recovery | Not used by this module | Not used by this module | `path.old` recovery | Not used by this module |
| Exclusive unlock polling | Not compiled | Not compiled | Compiled | Not compiled |

## Operational Considerations

### Atomicity

The strongest replacement boundary is provided on macOS, where bytes are written to a hidden staging file and then renamed over the destination. Other platforms use direct writing, so callers should coordinate process shutdown and launch behavior around the write operation.

### Durability

The module attempts to synchronize file contents but treats a synchronization timeout or error as non-fatal. Deployments that require stronger durability guarantees should account for the configured synchronization timeout and the storage platform's behavior.

### Lock Ownership

A Windows timeout does not identify every possible lock owner. The diagnostic can report a process, no process, or an unknown result. Antivirus and filter-driver holds may be invisible to the process-level lock reporting API.

### Cleanup

The writer may leave an `.old` file after Windows recovery or remove a staged `.new` file only when macOS replacement fails. Cleanup and retention are intentionally outside this module's scope.

## Source And Ownership

- **Implementation:** `openframe-oss-lib/clients/openframe-client/src/platform/binary_writer.rs`
- **Artifact context:** `openframe_agent_lib`, consumed by the OpenFrame Client Core module
- **Primary dependencies:** Tokio filesystem and I/O, `anyhow` error context, `tracing` diagnostics, the client service-stop timing configuration, and the platform file ACL and file-lock helpers
- **Repository source:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/binary_writer.rs)

The behavior described here is based on the supplied implementation and its compile-time platform branches. Higher-level update sequencing, artifact selection, and cleanup should be documented with the corresponding client update and platform modules when those module documents are generated.
