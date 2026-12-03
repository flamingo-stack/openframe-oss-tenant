# Platform File Lock

## Overview

The Platform File Lock module provides Windows-specific diagnostics for files that cannot be accessed because another process holds an open handle. It uses the Windows Restart Manager API to identify locking processes, enumerate locks beneath a directory, preserve process metadata needed for safe eviction decisions, and emit actionable tracing errors when a file operation fails with a sharing violation.

The implementation belongs to the `openframe_agent_lib` artifact in OpenFrame OSS Library and is run by this repository's OpenFrame client. The source file is [`file_lock.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/file_lock.rs).

## Scope And Platform Behavior

All public types and functions in this module are compiled only for Windows through `cfg(target_os = "windows")`. The module therefore has no runtime behavior on Linux or macOS builds unless another platform-specific implementation supplies the same capability elsewhere.

The module is diagnostic and discovery-oriented. It does not terminate processes, force-close handles, or evict lock holders. Callers can use the returned metadata to make a separate, safety-aware decision.

## Responsibilities

- Query the Restart Manager for processes associated with one file or a set of files.
- Convert Windows UTF-16 process and service names into Rust strings.
- Represent either a compact process identity or the richer Restart Manager holder record.
- Recursively collect regular files below a directory, bounded by `MAX_RM_FILES`.
- Deduplicate directory lock holders by process ID.
- Recognize Windows `ERROR_SHARING_VIOLATION` errors.
- Log the locking process or a useful fallback diagnostic through `tracing`.
- Guarantee Restart Manager session cleanup through an RAII guard, including error paths.

## Architecture

The public query functions are thin adapters around one private Restart Manager session workflow. Single-file queries return the compact `LockingProcess` representation, while directory queries retain the richer `LockHolder` metadata.

```mermaid
flowchart TD
    Caller["OpenFrame Client Caller"] --> FileQuery["get_locking_processes"]
    Caller --> DirectoryQuery["get_directory_lock_holders"]
    Caller --> LockLog["log_file_lock_info"]
    LockLog --> SharingCheck["is_file_in_use_error"]
    SharingCheck --> FileQuery
    FileQuery --> Query["Restart Manager Query"]
    DirectoryQuery --> Collector["Bounded Recursive File Collection"]
    Collector --> Query
    Query --> Session["RmStartSession"]
    Session --> Register["RmRegisterResources"]
    Register --> GetList["RmGetList"]
    GetList --> Decode["UTF-16 Decode And Map Metadata"]
    Decode --> FileResult["LockingProcess List"]
    Decode --> DirectoryResult["Deduplicated LockHolder List"]
```

### Restart Manager Session Lifecycle

Each query creates one Restart Manager session, registers the target paths, performs the two-stage `RmGetList` request, and lets `SessionGuard` call `RmEndSession` when the query exits. The first `RmGetList` call obtains the required result count; `ERROR_MORE_DATA` is expected during that sizing call.

```mermaid
sequenceDiagram
    participant Client as Caller
    participant Module as Platform File Lock
    participant RM as Restart Manager
    Client->>Module: Query file or directory locks
    Module->>RM: RmStartSession
    RM-->>Module: Session handle and session key
    Module->>RM: RmRegisterResources(paths)
    RM-->>Module: Registration result
    Module->>RM: RmGetList with no output buffer
    RM-->>Module: Required holder count
    Module->>RM: RmGetList with allocated RM_PROCESS_INFO buffer
    RM-->>Module: Holder records
    Module-->>Client: Mapped lock-holder result
    Module->>RM: RmEndSession via SessionGuard
```

## Core Data Types

### LockingProcess

`LockingProcess` is the compact public representation used by `get_locking_processes`. It contains:

- `pid`: The Windows process ID.
- `name`: The application name reported by Restart Manager.

Its `Display` implementation renders the value as `name (PID: pid)`, which is also the format used by `format_locking_processes`.

### LockHolder

`LockHolder` preserves the fields required when a caller needs more than a name and process ID, especially for safe eviction or update decisions:

- `pid`: The Windows process ID.
- `app_name`: The Restart Manager application name.
- `app_type`: The raw Restart Manager application type. The source documents `1000` as the critical application value (`RmCritical`).
- `ts_session_id`: The Terminal Services session ID.
- `restartable`: Whether Restart Manager reports that the process can be restarted.
- `service_short_name`: An optional service name when Restart Manager classifies the holder as a service.

The richer structure is returned by `get_directory_lock_holders`, where process classification can matter when determining whether a process is safe to stop or restart.

## Query Operations

### Single-File Queries

`get_locking_processes(file_path)` converts the supplied path to a NUL-terminated UTF-16 string, registers it with Restart Manager, and maps each returned `LockHolder` into a `LockingProcess`. It returns a `Result` with a descriptive `String` error when a Windows API call fails.

This operation intentionally exposes only process name and PID. It is appropriate for user-facing diagnostics and log messages where service classification and restartability are not required.

### Directory Queries

`get_directory_lock_holders(dir)` recursively enumerates entries below the directory and registers regular files in one Restart Manager session. Enumeration stops after 1,024 paths, as defined by `MAX_RM_FILES`.

If no files are found, the directory path itself is registered as a fallback. This supports cases where the directory has no regular files but may still be relevant to the locking query, such as a directory-only structure.

Restart Manager may report the same process once for each file it holds. The function sorts results by PID and removes duplicate PIDs before returning them.

```mermaid
flowchart TD
    Start["Directory Query"] --> Enumerate["Recursively Read Directory"]
    Enumerate --> Limit{{"Reached 1,024 Files?"}}
    Limit -->|"No"| Add["Add Entry Path"]
    Add --> Enumerate
    Limit -->|"Yes"| Register["Register Collected Files"]
    Enumerate --> Empty{{"No Regular Files?"}}
    Empty -->|"Yes"| Fallback["Register Directory Path"]
    Empty -->|"No"| Register
    Fallback --> Register
    Register --> Results["Read Restart Manager Holders"]
    Results --> Sort["Sort By PID"]
    Sort --> Dedupe["Deduplicate By PID"]
    Dedupe --> Return["Return LockHolder List"]
```

### Lock-Error Diagnostics

`log_file_lock_info(error, file_path, operation)` is the high-level diagnostic entry point. It first checks whether the error's raw operating-system code is `32`, the Windows `ERROR_SHARING_VIOLATION` code.

- For another error, it returns `false` and emits no lock diagnostic.
- For a sharing violation with identified processes, it logs the operation, path, and formatted process list, then returns `true`.
- For a sharing violation with no identified processes, it logs that the file is locked but the holder could not be identified, then returns `true`.
- If the Restart Manager query itself fails, it logs the query error and returns `true`.

The Boolean result indicates whether the original error was recognized as a file-in-use condition. It does not indicate that the file operation succeeded.

```mermaid
flowchart TD
    Error["File Operation Error"] --> Check["Check Raw OS Error Code"]
    Check --> Other{{"Is Code 32?"}}
    Other -->|"No"| False["Return false"]
    Other -->|"Yes"| Query["Query Locking Processes"]
    Query --> Found{{"Processes Found?"}}
    Found -->|"Yes"| Detail["Log Names And PIDs"]
    Found -->|"No"| Unknown["Log Unidentified Lock"]
    Query --> Failure["Log Query Failure"]
    Detail --> True["Return true"]
    Unknown --> True
    Failure --> True
```

## Internal Query Mechanics

### Path Encoding

The `wide` helper encodes an `OsStr` as Windows UTF-16 and appends a terminating zero. Restart Manager receives these values as `PCWSTR` pointers. Process and service buffers returned by the Windows API are decoded by `decode_utf16`, which stops at the first NUL and uses lossy conversion for invalid UTF-16 sequences.

### Resource Registration

`query_rm_holders` accepts already encoded paths. Empty input returns an empty list without starting a session. Otherwise it:

1. Starts a Restart Manager session.
2. Creates a `SessionGuard` that ends the session on drop.
3. Builds a pointer array for the encoded paths.
4. Registers the resources with `RmRegisterResources`.
5. Calls `RmGetList` once to discover the required result size.
6. Allocates `RM_PROCESS_INFO` records and calls `RmGetList` again.
7. Maps each returned record to `LockHolder`.

The session guard is important because failures from registration or either list call still trigger `RmEndSession` during unwinding.

### Result Capacity And Limits

The directory collector bounds the number of registered files at 1,024. This limits the size of a single Restart Manager registration request and prevents unbounded recursive traversal from producing an oversized query. Directory traversal silently skips entries whose metadata cannot be read and returns early when reading a directory fails.

The Restart Manager result buffer is sized from the count returned by the initial `RmGetList` call. The implementation only accepts a non-`ERROR_MORE_DATA` error as a failure; `ERROR_MORE_DATA` is treated as the expected indication that a larger buffer is needed.

## Error Handling

The module uses `Result<Vec<_>, String>` for Windows API failures. Error strings identify the failing operation, including `RmStartSession`, `RmRegisterResources`, and both `RmGetList` phases.

Directory enumeration is intentionally best effort: unreadable directories and entries are skipped rather than returned as query errors. In contrast, failure to start a Restart Manager session, register resources, or retrieve holder data is surfaced to the caller.

`log_file_lock_info` preserves the distinction between the original sharing violation and a secondary diagnostic failure. It always returns `true` after recognizing error code 32, even if holder enumeration fails.

## Integration Points

The module is part of the OpenFrame client platform layer. It is most relevant to operations that replace, update, remove, or otherwise modify files on Windows, where another process can prevent the operation because of an open handle.

Typical integration behavior is:

1. A file operation returns an I/O error.
2. The caller passes the error, target path, and operation description to `log_file_lock_info`.
3. The module identifies the sharing violation and queries Restart Manager.
4. The caller's existing operation flow decides whether to retry, defer, stop a related service, or report failure.
5. If a directory-level safety decision is required, the caller uses `get_directory_lock_holders` and evaluates the richer metadata.

The module does not prescribe the retry or eviction policy. That separation keeps Windows handle discovery independent from update, installation, uninstallation, and service-management policy.

## Operational Considerations

- The implementation is Windows-only and depends on the Restart Manager API.
- A successful query identifies processes associated with registered resources, not necessarily every process on the machine that could later acquire a lock.
- Directory results are bounded and therefore may not represent files beyond the first 1,024 collected regular files.
- Multiple open files held by one process are represented once in directory results because deduplication is by PID.
- Process names and service names come from Windows API buffers and may be lossy-decoded when malformed UTF-16 is encountered.
- A missing process list does not prove that no process holds the lock; Restart Manager may fail to classify or return a holder.
- The module reports lock information but does not terminate processes or release handles.

## Testing

The source includes a Windows-only test module at `file_lock_tests.rs` through a conditional `path` declaration. Consequently, tests for this module are compiled only when the test target is Windows. Any cross-platform test strategy must account for the fact that the implementation's public items are conditionally compiled.

## Component Reference

| Component | Role |
| --- | --- |
| `LockingProcess` | Compact process name and PID result for a single-file query. |
| `LockHolder` | Rich Restart Manager holder record for directory safety decisions. |
| `get_locking_processes` | Finds processes holding a specified file open. |
| `get_directory_lock_holders` | Finds and deduplicates holders for files below a directory. |
| `format_locking_processes` | Formats process names and PIDs for diagnostics. |
| `log_file_lock_info` | Detects sharing violations and logs holder information. |
| `query_rm_holders` | Performs the shared Restart Manager session and list retrieval workflow. |
| `collect_files` | Performs bounded recursive directory enumeration. |
| `is_file_in_use_error` | Recognizes Windows error code 32. |

## Summary

Platform File Lock is a focused Windows diagnostic boundary around Restart Manager. It translates file paths and process records between Rust and Windows representations, applies bounded directory discovery, preserves safety-relevant holder metadata, and produces useful diagnostics without taking destructive action. Its main contract is discovery: callers retain control over retries, process management, and the broader update or installation workflow.
