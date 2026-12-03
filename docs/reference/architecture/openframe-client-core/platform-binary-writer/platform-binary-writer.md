# Platform Binary Writer

## Overview

The Platform Binary Writer module provides the filesystem primitives used to install and update the OpenFrame client executable safely across supported operating systems. It writes binary bytes to a target path, creates missing parent directories, recovers from common permission and locking failures, persists data before releasing the file handle, applies executable permissions on Unix-like systems, and coordinates platform-specific replacement and startup behavior.

The module is implemented in the OpenFrame OSS Library and is assembled into the `openframe_agent_lib` Cargo artifact. In this tenant repository, the client runtime consumes that artifact at version `0.0.5`. The implementation source is [binary_writer.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/binary_writer.rs).

## Responsibilities

Platform Binary Writer has five focused responsibilities:

- Derive the rename-aside path used when a Windows executable cannot be overwritten in place.
- Write and flush executable bytes while ensuring the file handle is closed before later execution.
- Replace an existing executable using a staged rename on macOS and direct writing elsewhere.
- Apply executable permissions on Unix-like systems.
- Wait for Windows sharing locks to clear before startup, while allowing startup to proceed after a bounded timeout.

It does not download binaries, decide whether an update is applicable, launch the updater, or manage update state. Those concerns belong to higher-level update and service components in the OpenFrame client runtime.

## Position in the Client Runtime

The module sits at the boundary between binary update orchestration and operating-system filesystem behavior. A typical update path supplies downloaded bytes and a destination path to `replace_executable`. The writer performs the durable filesystem operation, and Windows-specific startup coordination may then call `wait_until_executable_unlocked` before launching the new binary.

```mermaid
flowchart LR
    UpdateService["Client Update Orchestration"] -->|"binary bytes and target path"| Replace["replace_executable"]
    Replace --> Write["write_executable"]
    Write --> Recovery["ACL and lock recovery"]
    Write --> Durable["flush, sync, close"]
    Durable --> Permissions["set_executable_permissions"]
    Permissions --> Executable["Updated executable"]
    Executable --> Unlock["wait_until_executable_unlocked on Windows"]
    Unlock --> Startup["Client or updater startup"]
```

The module is part of the `openframe-client-core` client area supplied by the OpenFrame OSS Library. Its immediate platform neighbors include directory management, file ACL handling, file-lock inspection, updater launchers, and update cleanup. This page documents only the binary write boundary; those neighboring responsibilities are intentionally not duplicated here.

## Public API

| Component | Availability | Purpose |
| --- | --- | --- |
| `aside_path` | All targets | Appends `.old` to a target path to produce the rename-aside path. |
| `write_executable` | All targets | Creates or overwrites a file, writes bytes, flushes and syncs it, closes the handle, and applies permissions. |
| `replace_executable` | All targets | Selects the replacement strategy: staged rename on macOS, direct writing on other targets. |
| `set_executable_permissions` | All targets | Sets mode `0755` on Unix-like targets; performs no operation on non-Unix targets. |
| `wait_until_executable_unlocked` | Windows only | Polls for an exclusive open until the executable is available or a maximum wait expires. |

The Windows-only helper functions `exclusive_open_probe` and `locking_processes_label` are private implementation details. They support the public unlock wait and are compiled only for Windows.

## Write Lifecycle

### Directory Preparation

`write_executable` first examines the destination's parent directory. When a parent exists in the path, it calls asynchronous directory creation with recursive support. Failure is returned with the destination directory in the error context.

### Initial Create And Recovery

The function first attempts to create the target file. If creation fails, it logs a warning and attempts recovery:

1. It asks the file ACL layer to make the target writable.
2. On Windows, it removes any stale `.old` aside file.
3. On Windows, it attempts to rename the existing target to the aside path. This allows a locked or in-use executable to be moved out of the way when the operating system permits the rename.
4. It retries file creation.

The ACL recovery and aside-file cleanup are best-effort. A failed recovery operation is logged or ignored so that the final file-creation attempt remains the authoritative result. If the retry fails, the function returns an error identifying the target path.

```mermaid
flowchart TD
    Start["Start write"] --> Parent["Create parent directories"]
    Parent --> Create["Create target file"]
    Create -->|"success"| Emit["Write bytes"]
    Create -->|"failure"| ACL["Attempt writable ACL recovery"]
    ACL --> Platform{{"Windows target?"}}
    Platform -->|"yes"| Aside["Remove stale .old and rename target aside"]
    Platform -->|"no"| Retry["Retry file creation"]
    Aside --> Retry
    Retry -->|"success"| Emit
    Retry -->|"failure"| Error["Return contextual error"]
```

### Write, Flush, And Synchronize

After obtaining a file handle, the function performs the following operations in order:

1. `write_all` writes the complete byte slice.
2. `flush` pushes buffered data through the asynchronous file interface.
3. `sync_all` requests synchronization to the storage device.
4. The synchronization is bounded by `BINARY_SYNC_TIMEOUT_SECS`.
5. The file handle is explicitly dropped before any caller can open or execute the path.
6. Executable permissions are applied.

Write and flush failures are fatal and return contextual errors. A synchronization error is logged and the operation continues. A synchronization timeout is also logged and the operation continues; the asynchronous handle is allowed to close later. This policy prevents a slow storage device from indefinitely blocking an update while still making durability problems visible in logs.

```mermaid
sequenceDiagram
    participant Caller
    participant Writer
    participant Filesystem
    participant Storage
    Caller->>Writer: replace_executable(bytes, path)
    Writer->>Filesystem: create or recover target
    Filesystem-->>Writer: file handle
    Writer->>Filesystem: write_all(bytes)
    Writer->>Filesystem: flush()
    Writer->>Storage: sync_all() with bounded timeout
    Storage-->>Writer: success, error, or timeout
    Writer->>Filesystem: close writer handle
    Writer->>Filesystem: apply executable permissions
    Writer-->>Caller: success or contextual error
```

## Replacement Strategies

### macOS

On macOS, `replace_executable` constructs a hidden staging filename in the same directory. For a target named `client`, the staging filename is `.client.new`. It writes the new bytes to that staging path and then renames the staging path over the destination.

Writing before the rename keeps the destination path unchanged while the new contents are being prepared. If writing or renaming fails, the function attempts to remove the staging file and returns the original failure. On success, it logs that the binary was replaced.

### Other Targets

On non-macOS targets, `replace_executable` delegates directly to `write_executable`. Windows-specific locked-file handling therefore occurs inside the writer, while Unix-like systems receive the normal write, sync, close, and permission sequence.

```mermaid
flowchart TD
    ReplaceStart["replace_executable"] --> Mac{{"macOS target?"}}
    Mac -->|"yes"| Stage["Write .name.new in target directory"]
    Stage --> Rename["Rename staged file over target"]
    Rename -->|"success"| MacDone["Replacement complete"]
    Rename -->|"failure"| Cleanup["Remove staged file"]
    Cleanup --> MacError["Return replacement error"]
    Mac -->|"no"| Direct["write_executable at target"]
    Direct --> OtherDone["Replacement complete"]
```

## Executable Permissions

`set_executable_permissions` is compiled for every target but has platform-specific behavior:

- On Unix-like targets, it reads metadata, changes the permission mode to `0755`, and writes the updated permissions. Metadata and permission-setting failures are returned with the target path in the error context.
- On non-Unix targets, it intentionally does nothing. Windows executable behavior is controlled by the file type and operating-system rules rather than Unix mode bits.

The permission operation occurs after the writer handle is closed. This ordering avoids changing permissions while the module still owns the write handle and gives subsequent startup code a completed executable file.

## Windows Unlock Coordination

`wait_until_executable_unlocked` is compiled only on Windows. It protects the transition from writing an executable to starting it in environments where Windows sharing rules or antivirus software may briefly retain a handle.

The function repeatedly performs an exclusive, read-only open with sharing disabled. The potentially blocking standard-library open runs inside `spawn_blocking`, keeping the asynchronous runtime responsive.

Its decision behavior is:

- Return `true` immediately when the exclusive probe succeeds.
- If the error indicates that the file is in use, sleep for `EXEC_UNLOCK_POLL_INTERVAL_MS` and retry until `max_wait` is reached.
- When the maximum wait expires, log the elapsed time and the processes reported by Restart Manager, then return `false` so the caller can start anyway.
- For an error unrelated to sharing, log the problem and return `true`, treating the file as sufficiently available to proceed.

Restart Manager may report no process when a filter driver or antivirus scanner owns the handle. The diagnostic label explicitly distinguishes that case from a known process holder.

```mermaid
flowchart TD
    WaitStart["Begin unlock wait"] --> Probe["Exclusive open probe"]
    Probe -->|"opens"| Ready["Return true"]
    Probe -->|"file in use"| Limit{{"Maximum wait reached?"}}
    Limit -->|"no"| Sleep["Sleep for poll interval"]
    Sleep --> Probe
    Limit -->|"yes"| Diagnose["Log locking processes or AV hold"]
    Diagnose --> Proceed["Return false and allow startup"]
    Probe -->|"other error"| Other["Log probe error and return true"]
```

## Error And Logging Semantics

The module uses `anyhow::Result` and adds path-specific context to filesystem failures. This gives callers a useful operation boundary without exposing platform-specific error types as part of the public API.

Expected operational messages include:

- Failure to create a parent directory.
- Initial target creation failure and attempted recovery.
- Failure to move a locked Windows target aside.
- Failure to write or flush the binary.
- Failure or timeout during storage synchronization.
- Successful binary writes and replacements.
- Delayed Windows unlocks, timeout conditions, and lock-holder diagnostics.

A synchronization failure is deliberately non-fatal, whereas inability to create, write, flush, or set Unix permissions is fatal. Consumers should treat a successful return as completion of the module's workflow, while using logs to investigate degraded synchronization or lock recovery.

## Concurrency And Safety Properties

Several implementation choices define the module's safety boundary:

- Parent directories are created before opening the destination.
- On macOS, the replacement is prepared under a separate staging name before the destination is renamed.
- The writer handle is dropped before permissions are changed or the caller starts the executable.
- Windows lock probing is moved off the asynchronous runtime through `spawn_blocking`.
- Lock waiting is bounded by a caller-supplied duration.
- Staging cleanup is attempted after macOS replacement failure.
- The Windows `.old` path is deterministic and stale aside files are removed before a new aside attempt.

The module does not provide a cross-process update lock, verify a cryptographic signature, validate binary contents, or roll back a successfully renamed executable. Those guarantees must be supplied by the update orchestration and artifact-verification layers.

## Configuration Inputs

The implementation reads two timing values from the client configuration service:

| Input | Used by | Effect |
| --- | --- | --- |
| `BINARY_SYNC_TIMEOUT_SECS` | `write_executable` | Maximum time allowed for `sync_all` before continuing with a warning. |
| `EXEC_UNLOCK_POLL_INTERVAL_MS` | `wait_until_executable_unlocked` on Windows | Delay between exclusive-open probes while a sharing lock remains. |

The maximum unlock wait is supplied by the caller as `max_wait`; it is not fixed by this module.

## Operational Guidance

When diagnosing an update failure, inspect the log message and classify the failure before changing deployment behavior:

1. A parent-directory error usually indicates an invalid path or insufficient directory permissions.
2. A create error followed by recovery messages indicates ACL, sharing, or an existing executable problem.
3. A write or flush error indicates a filesystem or storage failure and prevents completion.
4. A sync warning indicates that the operation continued without a confirmed sync within the configured bound.
5. A Windows unlock timeout indicates that the executable remained held, commonly by another process, a filter driver, or antivirus software. The caller is explicitly allowed to proceed.
6. A Unix permission error indicates that the resulting file may not be executable and should be treated as an installation failure.

## Source And Artifact Context

Platform Binary Writer is not implemented in this tenant repository. It is supplied by the OpenFrame OSS Library and consumed at runtime through the `openframe_agent_lib` Cargo dependency. The source file and its exact revision are available at the upstream link in the overview. The tenant's broader client deployment also publishes OpenFrame client images, but image publication and Kubernetes delivery are outside this module's filesystem responsibility.
