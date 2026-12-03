# Platform File Lock

The Platform File Lock module provides Windows-only file-lock diagnostics for the OpenFrame client. It uses the Windows Restart Manager API to identify processes that hold files open, report lock ownership in logs, and enumerate lock holders for an entire directory when an update or cleanup operation must determine whether eviction is safe.

The implementation is part of the `openframe_agent_lib` client library consumed by the OpenFrame OSS Tenant client. The source file is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/file_lock.rs).

## Purpose and Scope

Platform File Lock addresses a narrow but important operational problem: Windows prevents file replacement or deletion when another process has an incompatible open handle. The module translates that operating-system condition into useful diagnostic information:

- It detects the Windows `ERROR_SHARING_VIOLATION` condition.
- It queries Restart Manager for processes associated with a locked file.
- It represents lock holders using either a lightweight process view or a richer eviction-oriented view.
- It scans directory contents recursively, with a bounded registration size.
- It removes duplicate process entries when one process holds several files.
- It emits structured error messages through the `tracing` framework.

The module is diagnostic rather than an ownership or locking primitive. It does not acquire locks, terminate processes, or retry file operations by itself.

## Platform Availability

All public types and functions in this file are compiled only when the target operating system is Windows. The implementation depends on Windows Restart Manager APIs, including `RmStartSession`, `RmRegisterResources`, `RmGetList`, and `RmEndSession`.

On non-Windows targets, this module contributes no equivalent process-discovery implementation. Callers that need portable behavior must select another platform-specific mechanism or treat lock diagnostics as unavailable.

## Architecture Overview

Platform File Lock has four functional layers:

1. **Public result models** expose process identity and Restart Manager metadata.
2. **Path preparation** converts Rust paths into NUL-terminated UTF-16 Windows strings.
3. **Restart Manager querying** creates a session, registers resources, retrieves holders, and guarantees session cleanup.
4. **Diagnostics and aggregation** format results, detect sharing violations, scan directories, deduplicate holders, and log failures.

```mermaid
flowchart TD
    Caller["OpenFrame Client Operation"] --> ErrorCheck["Check File Operation Error"]
    Caller --> DirectoryQuery["Query Directory Lock Holders"]
    ErrorCheck --> Violation{"Sharing Violation?"}
    Violation -->|"No"| ReturnFalse["Return false"]
    Violation -->|"Yes"| FileQuery["Query Locked File"]
    FileQuery --> RestartManager["Windows Restart Manager"]
    DirectoryQuery --> FileCollection["Bounded Recursive File Collection"]
    FileCollection --> RestartManager
    RestartManager --> HolderModels["LockHolder Records"]
    HolderModels --> ProcessModels["LockingProcess Records"]
    ProcessModels --> Formatter["Format Process Diagnostics"]
    Formatter --> Logger["Tracing Error Log"]
```

## Core Types

### Locking Process

`LockingProcess` is the compact result used for single-file diagnostics. It contains:

- `pid`: The process identifier returned by Restart Manager.
- `name`: The application name returned by Restart Manager.

Its `Display` implementation renders the process as `name (PID: pid)`, which is also the format used by the aggregate formatter.

### Lock Holder

`LockHolder` preserves the Restart Manager fields required for more cautious directory-level decisions:

- `pid`: The process identifier.
- `app_name`: The application name.
- `app_type`: The raw `RM_APP_TYPE` value. The source documents `RmCritical` as value `1000`.
- `ts_session_id`: The Terminal Services session identifier.
- `restartable`: Whether Restart Manager classifies the application as restartable.
- `service_short_name`: An optional service name when the holder is classified as a service.

The richer type is returned by `get_directory_lock_holders`, where callers may need to distinguish an ordinary application from a service or critical process before deciding how to proceed.

## Restart Manager Session Lifecycle

The private `query_rm_holders` function is the central implementation path for both file and directory queries.

```mermaid
sequenceDiagram
    participant Client as "Platform File Lock Caller"
    participant Query as "Restart Manager Query"
    participant RM as "Windows Restart Manager"
    participant Cleanup as "Session Guard"
    Client->>Query: Register UTF-16 resource paths
    Query->>RM: RmStartSession
    RM-->>Query: Session handle
    Query->>RM: RmRegisterResources
    Query->>RM: RmGetList for required count
    RM-->>Query: ERROR_MORE_DATA with required size
    Query->>RM: RmGetList with allocated process buffer
    RM-->>Query: Process metadata
    Query->>Cleanup: Return holder records
    Cleanup->>RM: RmEndSession on drop
    RM-->>Client: Results or error
```

The lifecycle is designed around explicit cleanup:

1. An empty path list returns an empty result without opening a session.
2. `RmStartSession` creates a Restart Manager session and a session key buffer.
3. A local RAII guard calls `RmEndSession` when the query exits, including error paths.
4. Paths are registered in one call with `RmRegisterResources`.
5. `RmGetList` is called first to discover the required result count.
6. The expected `ERROR_MORE_DATA` response from the count query is accepted.
7. A vector sized to the reported count receives the process records.
8. The second `RmGetList` call populates the records, which are converted into `LockHolder` values.

If session startup, resource registration, or either list query fails unexpectedly, the function returns a descriptive `String` error. The session guard still attempts cleanup.

## Single-File Lock Detection

`get_locking_processes` accepts a file path as a string and returns the processes associated with that resource.

```mermaid
flowchart LR
    FilePath["File Path"] --> Utf16["NUL-Terminated UTF-16"]
    Utf16 --> Query["Restart Manager Query"]
    Query --> RichHolders["LockHolder Results"]
    RichHolders --> Projection["Project PID and Application Name"]
    Projection --> Processes["LockingProcess Results"]
```

The function deliberately projects the richer Restart Manager record down to `LockingProcess`. This keeps ordinary error logging focused on the process name and PID while leaving service, session, and restartability metadata available through the directory-oriented API.

## Directory Lock Enumeration

`get_directory_lock_holders` identifies processes holding any regular file below a directory.

The private `collect_files` helper performs a recursive traversal using `std::fs::read_dir`. It has several safety and resilience characteristics:

- Traversal is recursive through subdirectories.
- Directory entries that cannot be read are skipped.
- File-type inspection failures are skipped.
- The list is capped at `MAX_RM_FILES`, which is `1024` on Windows.
- The traversal stops as soon as the cap is reached.
- If no regular files are found, the directory path itself is registered as a fallback resource. This supports cases such as a directory containing only subdirectories or a directory whose files cannot be enumerated.

All collected paths are registered in a single Restart Manager session. Because one process can hold multiple registered files, the returned holders are sorted by PID and deduplicated by PID before being returned.

```mermaid
flowchart TD
    Directory["Directory Path"] --> Traverse["Recursive Directory Traversal"]
    Traverse --> Limit{"Reached 1024 Files?"}
    Limit -->|"No"| RegisterFiles["Register Collected Files"]
    Limit -->|"Yes"| RegisterFiles
    Traverse --> Empty{"No Files Found?"}
    Empty -->|"Yes"| RegisterDirectory["Register Directory Fallback"]
    Empty -->|"No"| RegisterFiles
    RegisterDirectory --> Query["Restart Manager Query"]
    RegisterFiles --> Query
    Query --> Sort["Sort Holders by PID"]
    Sort --> Dedupe["Deduplicate by PID"]
    Dedupe --> Result["Return LockHolder Results"]
```

The cap is important operationally: registering every file in a large installation tree could make the query expensive or exceed practical Restart Manager input limits. The result therefore means “holders found among the registered resources,” not necessarily an exhaustive inventory for directories with more than 1024 files.

## File-In-Use Diagnostics

`is_file_in_use_error` recognizes the Windows sharing violation by checking whether `std::io::Error::raw_os_error()` equals `32`, the value of `ERROR_SHARING_VIOLATION`.

`log_file_lock_info` provides the intended diagnostic entry point for a failed file operation:

1. It checks whether the error is a sharing violation.
2. For unrelated errors, it returns `false` and does not query Restart Manager.
3. For a sharing violation, it calls `get_locking_processes`.
4. If processes are found, it logs their names and PIDs.
5. If no process is identified, it logs that the file is locked but the holder is unknown.
6. If the Restart Manager query fails, it logs the query error.
7. It returns `true` for every sharing violation, regardless of whether holder identification succeeds.

```mermaid
flowchart TD
    OperationError["File Operation Error"] --> CheckCode["Read Raw OS Error"]
    CheckCode --> Sharing{"Code 32?"}
    Sharing -->|"No"| NotLock["Return false"]
    Sharing -->|"Yes"| QueryFile["Query Locking Processes"]
    QueryFile --> Found{"Processes Found?"}
    Found -->|"Yes"| LogHolders["Log Names and PIDs"]
    Found -->|"No"| LogUnknown["Log Unknown Lock Holder"]
    QueryFile --> QueryFailure["Restart Manager Failure"]
    QueryFailure --> LogQueryFailure["Log Query Failure"]
    LogHolders --> ReturnLock["Return true"]
    LogUnknown --> ReturnLock
    LogQueryFailure --> ReturnLock
```

This separation ensures that failure to identify the holder does not hide the original sharing violation from the caller. The boolean result describes the original error classification, not the success of process discovery.

## Formatting Behavior

`format_locking_processes` converts a slice of `LockingProcess` values into a human-readable comma-separated string:

- An empty slice becomes `No processes detected`.
- A non-empty slice becomes a list of `name (PID: pid)` entries separated by commas.

The formatter is used by `log_file_lock_info` and is also suitable for diagnostics that need a concise process summary.

## Error Handling and Resource Safety

The module follows a diagnostic-first error model:

- Windows API failures are converted into `Result::Err(String)` messages that identify the failed API operation.
- Filesystem traversal failures are non-fatal and cause individual entries to be skipped.
- Empty resource sets are handled without invoking Restart Manager.
- Restart Manager sessions are closed through a `Drop` guard.
- UTF-16 decoding uses lossy conversion, preventing malformed Windows strings from aborting holder enumeration.
- A missing service name is represented as `None` rather than an empty string.

The implementation does not infer that a process is safe to terminate. The `restartable`, `app_type`, `ts_session_id`, and service metadata are informational inputs for a higher-level eviction or update policy.

## Operational Considerations

### Bounded Directory Coverage

Directory enumeration is intentionally limited to 1024 paths. A caller handling a large directory should treat the result as bounded evidence and use a higher-level policy when complete coverage is required.

### Process Deduplication

Restart Manager may report the same process once for each file it holds. Directory results are deduplicated by PID, so the output represents processes rather than file-to-process relationships.

### Service and Critical Process Metadata

`LockHolder` exposes service and process classification details because stopping a normal application is materially different from interrupting a service or critical process. The module only reports those details; it does not apply an eviction policy.

### Logging Privacy and Stability

Log messages include the file path, operation description, application names, and PIDs. Callers should provide operation strings that are stable and useful for support diagnostics. The module does not log file contents or process command lines.

## Component Reference

| Component | Responsibility |
| --- | --- |
| `LockingProcess` | Compact process name and PID representation for single-file diagnostics. |
| `LockHolder` | Rich Restart Manager holder metadata for directory-level decisions. |
| `get_locking_processes` | Finds holders for one file and returns compact process records. |
| `get_directory_lock_holders` | Recursively registers bounded directory resources and returns deduplicated holders. |
| `format_locking_processes` | Produces a concise human-readable process list. |
| `log_file_lock_info` | Detects sharing violations, queries holders, and logs diagnostics. |
| `query_rm_holders` | Creates the Restart Manager session and converts native records into Rust values. |
| `collect_files` | Recursively collects regular files up to the registration cap. |
| `is_file_in_use_error` | Classifies Windows error code 32 as a sharing violation. |

## Testing Boundary

The source includes a Windows-only test module at `file_lock_tests.rs`. Because the implementation and tests are guarded with `target_os = "windows"`, lock behavior must be validated in a Windows test environment. Cross-platform builds can verify compilation of surrounding abstractions, but they cannot exercise the Restart Manager calls or Windows sharing-violation behavior.

## Summary

Platform File Lock is a Windows-specific observability and discovery layer for file replacement failures. It combines bounded filesystem traversal, Restart Manager session management, native process metadata conversion, PID deduplication, and targeted tracing logs. Its APIs give update, installation, cleanup, and other client operations enough information to explain why a file is unavailable while leaving process-termination and retry decisions to their callers.
