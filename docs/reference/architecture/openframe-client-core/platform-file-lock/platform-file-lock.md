# Platform File Lock

## Overview

The Platform File Lock module provides Windows-specific file-lock diagnostics for the OpenFrame client. It uses the Windows Restart Manager API to identify processes that hold files open, report lock holders for an entire directory, and add actionable context to file-operation failures caused by sharing violations.

The implementation is part of the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is run by this repository's OpenFrame client. The implementation source is [file_lock.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/file_lock.rs).

The module has three related responsibilities:

- **Single-file inspection:** find processes holding one file open.
- **Directory inspection:** enumerate regular files under a directory and find all distinct lock holders.
- **Failure diagnostics:** recognize Windows sharing violations and log the responsible processes when possible.

All public functionality in the supplied implementation is compiled only for Windows through `target_os = "windows"` configuration gates.

## Architectural Context

Platform File Lock sits at the boundary between client file operations and Windows process-management facilities. It does not acquire or release application-level locks. Instead, it observes operating-system file usage through Restart Manager and converts native process records into small Rust data structures that callers can use for safe update, installation, cleanup, or replacement decisions.

```mermaid
flowchart LR
    FileOperation["Client File Operation"] -->|"I/O error"| LockDiagnostic["Platform File Lock"]
    LockDiagnostic -->|"ERROR_SHARING_VIOLATION"| RestartManager["Windows Restart Manager"]
    RestartManager -->|"RM_PROCESS_INFO"| HolderModels["LockingProcess and LockHolder"]
    HolderModels --> Formatter["Diagnostic Formatting"]
    Formatter --> ClientLog["Client Error Log"]
    DirectoryOperation["Directory Update or Cleanup"] --> LockDiagnostic
```

The module is deliberately diagnostic rather than coercive. It reports the processes associated with a lock but does not terminate them, request shutdown, or modify the locked files.

## Core Data Structures

### Locking Process

`LockingProcess` is the compact result used for single-file diagnostics. It contains:

- `pid`: the process identifier as a `u32`.
- `name`: the application name returned by Restart Manager.

Its `Display` implementation renders a process as `name (PID: pid)`, which is also the format used in aggregated diagnostic messages.

### Lock Holder

`LockHolder` preserves the Restart Manager metadata needed when a caller must make a safe eviction or replacement decision. It contains:

- `pid`: the process identifier.
- `app_name`: the application name.
- `app_type`: the raw Restart Manager application-type value. The implementation documents `1000` as the raw value for `RmCritical`.
- `ts_session_id`: the Terminal Services session identifier.
- `restartable`: whether Restart Manager reports that the process can be restarted.
- `service_short_name`: an optional service name when Restart Manager classifies the holder as a service.

Unlike `LockingProcess`, `LockHolder` is returned by directory inspection because directory-level update decisions may need service, session, and restartability information.

```mermaid
classDiagram
    class LockingProcess {
        +u32 pid
        +String name
        +Display display()
    }
    class LockHolder {
        +u32 pid
        +String app_name
        +i32 app_type
        +u32 ts_session_id
        +bool restartable
        +Option~String~ service_short_name
    }
    class RestartManager {
        +register_resources(paths)
        +get_process_list()
        +end_session()
    }
    RestartManager --> LockHolder : produces
    LockHolder --> LockingProcess : reduced for file query
```

## Restart Manager Query Lifecycle

The private `query_rm_holders` function is the common implementation behind both query modes. It accepts NUL-terminated UTF-16 paths and returns normalized `LockHolder` values.

1. Return an empty result immediately when no paths are provided.
2. Start a Restart Manager session with `RmStartSession`.
3. Create an RAII session guard so `RmEndSession` is attempted when the query exits, including error paths.
4. Convert the UTF-16 path buffers into `PCWSTR` pointers.
5. Register all paths with `RmRegisterResources`.
6. Call `RmGetList` once to discover the required process count. `ERROR_MORE_DATA` is expected during this sizing call.
7. Return an empty list if Restart Manager reports that no holders are required.
8. Allocate `RM_PROCESS_INFO` records and call `RmGetList` again to retrieve process details.
9. Decode application and service names from fixed-size UTF-16 buffers.
10. Map native records into `LockHolder` values.
11. Let the session guard close the Restart Manager session.

```mermaid
sequenceDiagram
    participant Caller
    participant Module as Platform File Lock
    participant RM as Restart Manager
    participant OS as Windows OS

    Caller->>Module: Query file or directory paths
    Module->>RM: RmStartSession
    Module->>RM: RmRegisterResources(paths)
    Module->>RM: RmGetList(count request)
    RM-->>Module: Required holder count
    Module->>RM: RmGetList(data request)
    RM->>OS: Resolve processes and services
    OS-->>RM: RM_PROCESS_INFO records
    RM-->>Module: Holder records
    Module-->>Caller: LockingProcess or LockHolder list
    Module->>RM: RmEndSession via guard
```

## Public Operations

### Get Locking Processes

`get_locking_processes(file_path: &str) -> Result<Vec<LockingProcess>, String>` identifies processes holding a specific file open.

The function converts the Rust path to a NUL-terminated UTF-16 buffer, performs one Restart Manager query, and reduces each `LockHolder` to its process identifier and application name. It returns a query error as a `String` when session creation, resource registration, or process enumeration fails.

A successful empty result means that Restart Manager found no holder for the registered path. It does not mean that the path is writable in every subsequent instant, because another process can open the file after the query completes.

### Get Directory Lock Holders

`get_directory_lock_holders(dir: &Path) -> Result<Vec<LockHolder>, String>` finds processes holding any file below a directory.

Its behavior is bounded and recursive:

- It recursively walks directory entries.
- Regular files and other non-directory entries are added to the registration set.
- Unreadable entries are skipped.
- Collection stops at `MAX_RM_FILES`, which is `1024`.
- If no files are collected, the directory path itself is registered as a fallback. This covers directories containing only subdirectories and cases where the directory itself may be held open.
- All collected paths are registered in one Restart Manager session.
- Results are sorted by process identifier and deduplicated by process identifier, so a process holding multiple files appears once.

Because the collection is bounded, this operation is an intentionally practical diagnostic rather than an exhaustive inventory of arbitrarily large directory trees.

### Format Locking Processes

`format_locking_processes(processes: &[LockingProcess]) -> String` produces a human-readable diagnostic string.

- An empty slice produces `No processes detected`.
- A non-empty slice produces comma-separated entries in the form `name (PID: pid)`.

The function does not sort, deduplicate, or validate its input. It preserves the order supplied by the caller.

### Log File Lock Information

`log_file_lock_info(error: &std::io::Error, file_path: &str, operation: &str) -> bool` provides the high-level diagnostic path for file operations.

It first checks whether the error's raw OS code is `32`, the Windows `ERROR_SHARING_VIOLATION` value. If the error is unrelated, it returns `false` and emits no lock diagnostic.

For a sharing violation, it queries the file and logs one of three outcomes at error level:

- Identified processes are included in the message.
- The file is locked, but no process could be identified.
- The lock query itself failed, including the query error.

After handling a sharing violation, it returns `true`, regardless of whether Restart Manager identified a process. This allows callers to distinguish a recognized file-in-use failure from unrelated I/O errors without depending on diagnostic-query success.

## Data Flow For A File-In-Use Error

```mermaid
flowchart TD
    IoError["File Operation Returns I/O Error"] --> SharingCheck["Check Raw OS Error Code"]
    SharingCheck -->|"Not 32"| NotHandled["Return false"]
    SharingCheck -->|"32: sharing violation"| FileQuery["Query Restart Manager for File"]
    FileQuery -->|"Processes found"| Format["Format Process Names and PIDs"]
    FileQuery -->|"No processes"| UnknownHolder["Report Unknown Lock Holder"]
    FileQuery -->|"Query failed"| QueryFailure["Report Query Failure"]
    Format --> Log["Log Error Diagnostic"]
    UnknownHolder --> Log
    QueryFailure --> Log
    Log --> Handled["Return true"]
```

## Error Handling And Resource Safety

### Native API Errors

The module translates native API failures into descriptive strings that identify the failed Restart Manager operation. The sizing call to `RmGetList` treats `ERROR_MORE_DATA` as expected; any other error from that call stops the query.

The second `RmGetList` call must succeed after the required buffer has been allocated. Failure is returned as a query error rather than being converted into a partial result.

### Session Cleanup

Restart Manager sessions are protected by a local `SessionGuard` whose `Drop` implementation calls `RmEndSession`. This ensures that the session cleanup attempt occurs when the query returns normally or exits early due to an error.

The cleanup result is intentionally ignored because the primary result is the holder query. Cleanup failure cannot replace a more useful query result or error.

### UTF-16 Conversion

Windows paths are encoded with `OsStrExt::encode_wide` and terminated with a zero code unit. Returned application and service names are decoded from fixed-size UTF-16 arrays. Decoding stops at the first NUL character, and invalid UTF-16 sequences are replaced lossily rather than causing the entire diagnostic query to fail.

### Directory Traversal

Directory traversal is best effort. Failure to read a directory causes that branch to contribute no entries, and failure to inspect an individual entry causes that entry to be skipped. The public directory query still proceeds with the paths it was able to collect, or with the directory fallback path when it collected none.

## Platform And Scope Constraints

- The supplied implementation is gated to Windows and depends on the Windows Restart Manager API.
- The module detects existing OS-level file usage; it does not create a persistent lock file or expose a lock-acquisition primitive.
- Single-file results contain only process name and PID.
- Directory results retain additional Restart Manager metadata for safety-sensitive decisions.
- Directory enumeration is capped at 1024 registered paths.
- Process results are deduplicated by PID for directory queries, not by executable path or service name.
- A successful query is a point-in-time observation and does not guarantee that a subsequent file operation will succeed.
- The code does not terminate, suspend, restart, or otherwise control a locking process.

## Operational Usage Pattern

Callers performing a Windows update, replacement, installation, or cleanup can use the module in two stages:

1. Attempt the file operation.
2. If it fails with a sharing violation, call `log_file_lock_info` to produce a targeted error message.
3. If a planned directory operation requires a safety decision before mutation, call `get_directory_lock_holders` and evaluate the returned process metadata in the caller's policy layer.
4. Use the returned diagnostics to guide remediation, such as waiting for a service or asking an operator to close an application. The module itself does not perform that remediation.

This separation keeps Windows API interaction and diagnostics in the platform layer while leaving lifecycle and eviction policy to the update or installation workflow that owns the operation.

## Testing Surface

The source declares a Windows-only test module from `file_lock_tests.rs` when both the test configuration and Windows target are active. The supplied component listing does not include the test file, so its individual scenarios are not documented here.

The observable behaviors suitable for platform tests include:

- Empty path input produces no Restart Manager holders in the private query path.
- A file query maps native holder records to `LockingProcess` values.
- Directory queries deduplicate repeated holders by PID.
- Directory collection respects the 1024-file cap.
- Empty process formatting produces `No processes detected`.
- Non-sharing I/O errors return `false` from `log_file_lock_info`.
- Sharing violations return `true` even when holder discovery returns no process or an error.

## Summary

Platform File Lock is a focused Windows diagnostic adapter. It translates file paths into Restart Manager registrations, converts native process information into stable Rust models, bounds recursive directory inspection, and records useful process context for sharing violations. Its use of an RAII session guard, explicit UTF-16 handling, bounded traversal, and PID-based deduplication makes it appropriate for update and installation workflows that need to understand why a file or directory cannot be changed without taking direct control of the locking process.
