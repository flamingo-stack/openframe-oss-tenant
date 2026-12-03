# Platform Binary Writer

The Platform Binary Writer module provides the platform-aware file replacement primitive used by the OpenFrame client when an executable must be installed or updated. It accepts binary bytes and a target path, creates the destination directory when necessary, writes and flushes the file, attempts to synchronize it to durable storage, closes its own handle, and applies executable permissions on Unix-like systems.

The implementation is part of the `openframe_agent_lib` client library consumed by the OpenFrame client. The source file is maintained in the [OpenFrame OSS Library binary writer implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/binary_writer.rs).

## Purpose And Scope

Platform Binary Writer isolates the operating-system differences involved in replacing a running client executable:

- It writes an in-memory byte slice to a filesystem path asynchronously.
- It creates missing parent directories before opening the destination.
- It retries a failed create after attempting writable-permission recovery.
- On Windows, it can move a locked destination to an `.old` aside path before retrying.
- It flushes and attempts `sync_all` with a bounded timeout.
- It closes its own file handle before another process can execute the result.
- It sets mode `0755` on Unix-family systems.
- On macOS, it stages the new executable and atomically renames it into place.
- On Windows, it can poll until an exclusive open succeeds, allowing the writer or antivirus software to release the file.

The module is deliberately narrow. It does not download binaries, decide whether an update is available, launch an updater, stop a service, or clean up old update artifacts. Those responsibilities belong to the surrounding update and platform services in the OpenFrame client.

## Position In The Client Architecture

Platform Binary Writer sits at the filesystem boundary of the client update path. Higher-level update code supplies the bytes and target path. The writer coordinates with filesystem permission and file-lock helpers, while configuration supplies the synchronization and Windows polling timing values.

```mermaid
flowchart LR
    UpdateService["Client Update Service"] --> Replace["replace_executable"]
    Replace --> Write["write_executable"]
    Write --> Filesystem["Operating System Filesystem"]
    Write --> Permissions["File ACL And Permission Recovery"]
    Write --> Timing["Binary Sync Timeout"]
    Replace --> Stage["macOS Staged Rename"]
    Stage --> Filesystem
    Wait["wait_until_executable_unlocked"] --> LockProbe["Windows Exclusive-Open Probe"]
    LockProbe --> Filesystem
    LockProbe --> LockInfo["Windows Lock Diagnostics"]
```

The module is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library at the version consumed by this repository. The repository's client runtime assembles it with the broader client platform modules, including directory management, file ACL handling, file-lock diagnostics, update launching, and update cleanup.

## Core Components

### Aside Path

`aside_path` derives the Windows recovery path by appending `.old` to the complete operating-system path representation. For example, a target named `agent.exe` produces an aside path named `agent.exe.old` in the same directory.

The function does not inspect the filesystem or create the aside file. It is a deterministic path-construction helper used by the Windows recovery branch of `write_executable`.

### Write Executable

`write_executable` is the common write path for all supported platforms.

Its behavior is ordered as follows:

1. If the target has a parent directory, create that directory and its missing ancestors.
2. Attempt to create or truncate the target file.
3. If creation fails, log the first error and invoke the platform file ACL helper to make the target writable when possible.
4. On Windows, remove any stale `.old` file, rename the locked target to the aside path, and retry creation.
5. Write all supplied bytes.
6. Flush buffered data.
7. Attempt `sync_all` under the configured binary synchronization timeout.
8. Log synchronization errors or timeouts, but continue because the file handle can still close afterward.
9. Drop the file handle before permission changes or subsequent execution.
10. Apply executable permissions through `set_executable_permissions`.
11. Log the final path and byte count.

The function returns an error for failures that prevent the binary from being written, flushed, or permissioned. A failed disk synchronization is intentionally non-fatal: the implementation records the condition and proceeds rather than blocking indefinitely during an update.

### Replace Executable

`replace_executable` is the public replacement abstraction and has platform-specific implementations.

On macOS, it:

1. Validates that the destination has a file name.
2. Builds a hidden sibling staging path using the pattern `.<file-name>.new`.
3. Writes and prepares the new bytes at the staging path.
4. Renames the staged file over the destination.
5. Removes the staging file if the operation fails.
6. Logs successful replacement.

This staging strategy keeps the destination untouched until the new file has been fully written and prepared. The final rename is performed within the same directory, which is the appropriate filesystem boundary for a replacement rename.

On non-macOS platforms, `replace_executable` delegates directly to `write_executable`. Windows-specific locked-file recovery therefore occurs inside the common write path rather than in a separate replacement algorithm.

### Set Executable Permissions

`set_executable_permissions` applies mode `0755` on Unix-family targets after the writer has closed its handle. This grants the owner read, write, and execute permissions, while granting read and execute permissions to group and other users.

On non-Unix targets, the function is a no-op. Windows executable access is governed by the Windows filesystem and process model rather than Unix mode bits.

### Wait Until Executable Unlocked

`wait_until_executable_unlocked` is compiled only for Windows. It polls an exclusive-open probe until one of three conditions occurs:

- The target opens with no sharing, which indicates that the writer and other known file users have released it.
- The maximum wait duration expires, in which case the function logs the elapsed time and the available Restart Manager process information, then returns `false`.
- The probe fails for a reason other than a recognized file-in-use error, in which case it logs the unexpected error and returns `true` so startup can proceed.

The function sleeps between probes using the configured executable-unlock polling interval. It runs the blocking operating-system open operation on Tokio's blocking task pool rather than blocking the asynchronous runtime.

### Windows Lock Diagnostics

The Windows-only `locking_processes_label` helper queries the file-lock module through a blocking task. If Restart Manager reports no processes, the log distinguishes a likely filter-driver or antivirus hold from an ordinary process lock. This diagnostic is informational and does not change the decision to proceed after the timeout.

The Windows-only `exclusive_open_probe` uses a native open operation with `share_mode(0)`. A recognized Windows sharing violation means the file remains held. Other operating-system errors are treated as inconclusive, and the caller proceeds rather than treating them as a lock indefinitely.

## Write And Replacement Flow

```mermaid
flowchart TD
    Start["Receive Binary Bytes And Target Path"] --> Parent["Create Parent Directory"]
    Parent --> Create["Create Target File"]
    Create -->|"Success"| Content["Write All Bytes"]
    Create -->|"Failure"| Recover["Attempt ACL Recovery"]
    Recover --> WindowsCheck{{"Windows Target?"}}
    WindowsCheck -->|"Yes"| Aside["Remove Stale Aside And Rename Target"]
    WindowsCheck -->|"No"| Retry["Retry File Creation"]
    Aside --> Retry
    Retry --> Content
    Content --> Flush["Flush File"]
    Flush --> Sync["Timed Disk Synchronization"]
    Sync --> Close["Close Writer Handle"]
    Close --> Permissions["Apply Executable Permissions"]
    Permissions --> Done["Return Success"]
```

The diagram shows the common path. On macOS, `replace_executable` inserts a staging write before the final rename, so the destination replacement has an additional boundary:

```mermaid
sequenceDiagram
    participant Caller as Update Caller
    participant Writer as Binary Writer
    participant Stage as Staging File
    participant Target as Destination
    Caller->>Writer: replace executable bytes
    Writer->>Stage: write, flush, sync, close
    Writer->>Target: rename staged file over destination
    Writer-->>Caller: replacement result
```

## Windows Startup Coordination

A successful write does not necessarily mean that Windows can immediately start the executable. Antivirus software, filesystem filter drivers, or another process may retain a handle for a short period after the write completes. The optional unlock wait addresses that race.

```mermaid
stateDiagram-v2
    [*] --> Probe
    Probe --> Ready: exclusive open succeeds
    Probe --> Held: sharing violation
    Held --> Probe: poll interval elapsed
    Held --> Proceeding: maximum wait elapsed
    Probe --> Proceeding: unexpected probe error
    Ready --> [*]
    Proceeding --> [*]
```

A timeout is a controlled degradation, not a write failure. The caller receives `false` and can decide whether to start anyway. The function logs the lock duration and diagnostic holder information to support post-update troubleshooting.

## Inputs, Outputs, And Side Effects

| Component | Inputs | Result | Important Side Effects |
| --- | --- | --- | --- |
| `aside_path` | Target `Path` | Sibling path ending in `.old` | None |
| `write_executable` | Bytes and target `Path` | Asynchronous success or error | Creates directories, writes or replaces a file, logs recovery and sync conditions, applies permissions |
| `replace_executable` | Bytes and target `Path` | Asynchronous success or error | Uses macOS staging and rename, or delegates to the common writer |
| `set_executable_permissions` | Target `Path` | Asynchronous success or error | Sets Unix mode `0755`; no-op on non-Unix platforms |
| `wait_until_executable_unlocked` | Target `Path` and maximum wait | Boolean readiness result | Polls Windows exclusive access and logs lock diagnostics |

The byte slice is borrowed for the duration of the asynchronous operation. The module does not return the written bytes, a checksum, or a newly allocated path. Callers retain responsibility for validating the source artifact before passing it to the writer.

## Error And Recovery Semantics

The implementation distinguishes errors that prevent a usable file from conditions that should be logged while allowing the update to continue:

- Parent-directory creation errors are returned with the affected directory in context.
- Initial file-creation errors trigger a recovery attempt and are replaced by a contextual error if the retry also fails.
- Write and flush errors are returned with the target path in context.
- A failed `sync_all` is logged and is non-fatal.
- A synchronization timeout is logged and is non-fatal; the runtime continues while the handle completes its close behavior.
- Unix metadata or permission-setting errors are returned.
- macOS staging replacement errors remove the staging file and are returned.
- Windows lock timeouts return `false`, allowing the caller to choose the next action.
- Unexpected Windows probe errors return `true` after logging, avoiding an indefinite wait for a condition that may not be a lock.

This policy favors a bounded update operation while preserving enough context in logs to diagnose durability, permissions, and locking problems.

## Safety And Consistency Invariants

Several details are intentional safeguards rather than incidental implementation choices:

- The writer handle is dropped before the function reports success, so the client does not leave its own handle open when a service restart or process launch follows.
- macOS writes to a hidden sibling and renames only after the staged write has completed, avoiding a partially written destination during normal replacement.
- The synchronization timeout prevents a slow or unhealthy storage device from holding the update path indefinitely.
- Windows aside-file handling preserves a locked previous target under a predictable name when direct replacement is unavailable.
- Permission changes occur after the content write and handle close, keeping the final preparation step separate from content transfer.
- The Windows unlock probe treats antivirus and filter-driver holds as possible even when process enumeration returns no owning process.

These invariants make the module suitable for self-updating client binaries, where the target may be the executable used by the currently running service or by a process that is about to start.

## Integration With Adjacent Client Responsibilities

Platform Binary Writer is one part of a larger update lifecycle:

1. An update service obtains or stages a new binary.
2. Platform directory and installation helpers determine the target location.
3. The binary writer persists and prepares the executable.
4. A platform updater launcher or service manager starts the new version after the old process exits.
5. Update-state and last-known-good services record the boot result.
6. Update cleanup removes staging, aside, or obsolete artifacts when safe.

The writer itself does not perform these orchestration steps. Keeping those responsibilities separate allows the same write primitive to be used by service, GUI, and platform-specific update flows without embedding lifecycle policy in filesystem code.

## Configuration And Operational Observability

The writer reads timing constants from the client configuration service-stop area:

- `BINARY_SYNC_TIMEOUT_SECS` bounds the disk synchronization attempt.
- `EXEC_UNLOCK_POLL_INTERVAL_MS` controls the delay between Windows exclusive-open probes.

The module emits structured tracing messages for:

- Initial create failures and recovery attempts.
- Successful moves to a Windows `.old` path.
- Failed ACL recovery, aside renames, and synchronization.
- Synchronization timeouts.
- Successful binary writes and replacements.
- Windows lock duration, timeout, and holder diagnostics.
- Unexpected exclusive-open failures.

Operators should correlate these messages with update-state and service lifecycle logs when investigating an update that writes successfully but does not start immediately.

## Platform Behavior Matrix

| Behavior | Unix | macOS | Windows | Other Non-Unix Targets |
| --- | --- | --- | --- | --- |
| Parent directory creation | Yes | Yes | Yes | Yes |
| Common byte write | Yes | Used for staging | Yes | Yes |
| Unix mode `0755` | Yes | Yes | No-op | No-op |
| Staged replacement rename | No | Yes | No | No |
| Locked-target `.old` recovery | No | No | Yes | No |
| Exclusive unlock polling | No | No | Yes | No |
| Disk synchronization timeout | Yes | Yes | Yes | Yes |

The compile-time configuration keeps platform-specific system calls out of unsupported builds while preserving one stable public interface for higher-level client code.

## Testing Considerations

The source declares a colocated test module in `binary_writer_tests.rs`. Tests for this module should cover behavior rather than implementation details, including:

- Deterministic `.old` path construction.
- Creation of missing parent directories.
- Exact byte persistence and successful flush behavior.
- Unix executable permissions after a write.
- macOS staging-name construction and cleanup after a failed rename.
- Windows recovery when the destination cannot initially be created.
- Windows polling success, timeout, and unexpected probe-error behavior.
- Preservation of useful path context in returned errors.
- The non-fatal treatment of synchronization errors and timeouts.

Platform-specific tests should avoid assuming that Windows lock-holder enumeration always identifies a process, because filter drivers and antivirus products may hold a file without appearing in Restart Manager results.

## Maintenance Guidance

When changing this module, preserve the following contracts:

- Keep all filesystem errors contextualized with the path or directory involved.
- Do not remove the explicit handle close before execution or replacement.
- Keep synchronization bounded and avoid turning a slow disk into an unbounded update stall.
- Preserve macOS same-directory staging before rename.
- Keep Windows blocking filesystem probes on the blocking task pool.
- Treat lock diagnostics as advisory because process enumeration is not complete for filter-driver holds.
- Update platform-specific tests whenever recovery order, naming, or timeout semantics change.

## Source Reference

The implementation documented here is the `binary_writer` module in OpenFrame OSS Library, consumed by the OpenFrame client runtime:

- [Binary writer source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/binary_writer.rs)
