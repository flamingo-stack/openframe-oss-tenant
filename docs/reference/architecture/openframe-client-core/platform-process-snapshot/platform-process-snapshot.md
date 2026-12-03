# Platform Process Snapshot

The Platform Process Snapshot module provides a small, cross-platform process-inspection boundary for the OpenFrame client. It captures processes that expose a readable executable image, enriches each record with parent-image, service, and session information, and offers a point-in-time check for whether selected process IDs are still running.

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and is used by the OpenFrame client runtime. Source: [process_snapshot.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/process_snapshot.rs).

## Purpose And Scope

Platform Process Snapshot has two public operations:

- `snapshot` enumerates readable processes and returns normalized `RunningProcess` records.
- `alive` evaluates a list of process IDs against a fresh snapshot and returns the IDs that are still present.

The module intentionally performs observation rather than process control. It does not start, stop, signal, or otherwise modify processes. Consumers can use its results for process-state checks, service-versus-user-process decisions, update coordination, or cleanup safeguards elsewhere in the client.

## Architecture Overview

The module sits at the platform boundary. The client asks for a snapshot, the module delegates process enumeration and executable-path refreshes to `sysinfo`, and the platform-specific session helper supplies Windows session data when available.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Snapshot["Process Snapshot API"]
    Snapshot --> Sysinfo["sysinfo Process Table"]
    Sysinfo --> Image["Executable Image"]
    Sysinfo --> Parent["Parent Process Image"]
    Snapshot --> Session["Session Resolver"]
    Session --> Windows["Windows ProcessIdToSessionId"]
    Snapshot --> Records["RunningProcess Records"]
```

### Runtime Responsibilities

| Component | Responsibility |
| --- | --- |
| `RunningProcess` | Represents the observable process identity and platform metadata. |
| `snapshot` | Builds a fresh process table, retains processes with readable executable paths, and constructs records. |
| `alive` | Reuses `snapshot` and filters the caller's process IDs to those currently observed. |
| `session_of` | Resolves a Windows session ID or returns no session on non-Windows platforms. |
| `sysinfo` | Provides process enumeration, parent relationships, process IDs, and executable paths. |

## Data Model

### RunningProcess

`RunningProcess` is a clonable, comparable value object with the following fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `pid` | `u32` | Operating-system process identifier. |
| `image` | `PathBuf` | Readable executable image path for the process. |
| `parent_image` | `Option<PathBuf>` | Readable executable image path of the parent process. It is absent when the parent has exited, cannot be found in the refreshed process table, or has no readable image. |
| `is_service` | `bool` | `true` on Windows when the immediate parent image is named `services.exe`, ignoring case. Always `false` on non-Windows platforms. |
| `session` | `Option<u32>` | Windows session identifier when it can be read. It is absent on non-Windows platforms or when Windows cannot resolve the session. |

The type derives `Debug`, `Clone`, `PartialEq`, and `Eq`, allowing callers and tests to log, copy, and compare complete observations.

## Snapshot Processing Flow

```mermaid
flowchart TD
    Start["Call snapshot"] --> Create["Create sysinfo System"]
    Create --> Refresh["Refresh process data and executable paths"]
    Refresh --> Iterate["Iterate over process table"]
    Iterate --> ReadImage{{"Readable executable image?"}}
    ReadImage -->|"No"| Skip["Discard process"]
    ReadImage -->|"Yes"| ParentLookup["Look up parent process image"]
    ParentLookup --> ServiceCheck["Detect Windows services.exe parent"]
    ServiceCheck --> SessionLookup["Resolve platform session"]
    SessionLookup --> Record["Create RunningProcess"]
    Skip --> More{{"More processes?"}}
    Record --> More
    More -->|"Yes"| Iterate
    More -->|"No"| Return["Return process records"]
```

`snapshot` performs the following steps:

1. Creates a new `sysinfo::System` instance.
2. Refreshes process-specific data with executable paths requested using `UpdateKind::Always`.
3. Iterates through the refreshed process table.
4. Drops entries for which `process.exe()` does not return a path.
5. Resolves the parent process from the same refreshed table and reads its executable path when possible.
6. Detects service ownership on Windows by checking whether the parent image filename is `services.exe`.
7. Resolves the process session through the platform-specific helper.
8. Returns one `RunningProcess` record for every retained process.

Because the process table and parent lookup belong to the same refresh, parent metadata reflects the same observation window as the child record. A process can still exit immediately after the snapshot is collected; the result is not a lock or a guarantee of continued existence.

## Liveness Checks

`alive` accepts a borrowed slice of process IDs and returns a new vector containing the IDs found in a fresh snapshot.

```mermaid
sequenceDiagram
    participant Caller as Client Consumer
    participant Alive as alive
    participant Snapshot as snapshot
    participant OS as Operating System
    Caller->>Alive: Provide process IDs
    Alive->>Snapshot: Request fresh process snapshot
    Snapshot->>OS: Enumerate readable processes
    OS-->>Snapshot: Process records
    Snapshot-->>Alive: RunningProcess list
    Alive-->>Caller: IDs present in the list
```

The operation has these observable properties:

- Input order is preserved because `alive` iterates over the supplied IDs and filters them individually.
- Duplicate input IDs remain duplicated when the ID is observed as running.
- IDs that are absent from the snapshot are omitted.
- The result contains only IDs, not process metadata.
- The check uses the same readable-image criterion as `snapshot`; a running process whose executable image cannot be read is not considered alive by this API.
- The result is point-in-time data and may become stale as soon as it is returned.

## Platform Behavior

### Windows

On Windows, `session_of` calls `ProcessIdToSessionId` for each retained process. A successful call produces `Some(session_id)`; a failed call produces `None`.

A process is marked as a service when its parent process is found and the parent executable filename equals `services.exe` without regard to case. This is a narrow classification based on the immediate parent relationship, not a general Windows service-management query.

### Non-Windows Platforms

On non-Windows platforms, the session helper is compiled as a function that ignores the process ID and returns `None`. The `is_service` flag is also always `false`. Parent-image information remains available when the operating system and `sysinfo` expose a readable parent executable path, but the module does not infer service ownership from that relationship.

## Dependency And Integration Boundaries

Platform Process Snapshot is a leaf-like utility within the client platform layer:

- It depends on standard path types from Rust's standard library.
- It depends on `sysinfo` for process enumeration, process identifiers, parent relationships, and executable paths.
- Its Windows-only session lookup depends on the Windows API binding used by the OpenFrame client.
- It returns owned Rust values, so callers do not retain references into the `sysinfo` process table.

The module does not connect to the OpenFrame gateway, publish NATS messages, read client configuration, or persist state. Higher-level client services are responsible for deciding why a process snapshot is needed and how to act on its result.

## Operational Considerations

### Permissions And Visibility

Process visibility and executable-path readability depend on operating-system permissions and process state. The API treats an unreadable executable path as an unobservable process and excludes it from `snapshot` and `alive` results. Consumers should therefore interpret absence as “not observed by this snapshot,” not necessarily as proof that the operating-system process does not exist.

### Races And Staleness

Process enumeration is inherently subject to races. A process can start after enumeration, exit before the caller examines the result, or be replaced while its numeric process ID is reused. Consumers that make safety-sensitive decisions should combine this information with additional validation appropriate to the operation.

### Cost Of Refreshing

Both public functions perform a complete process snapshot. Repeated calls can therefore incur operating-system enumeration and executable-path lookup costs. Callers that need several decisions at one point in time should call `snapshot` once and reuse the returned records rather than repeatedly calling `alive`.

## API Usage Pattern

The following example illustrates the intended read-only usage pattern. It does not assume that a process remains alive after the check.

```rust
use openframe_agent_lib::platform::process_snapshot::{alive, snapshot};

let processes = snapshot();
for process in &processes {
    println!("{} {:?}", process.pid, process.image);
}

let still_running = alive(&[1000, 1001, 1002]);
```

The exact import path may vary with the consuming crate's public module re-exports. The behavioral contract is defined by `RunningProcess`, `snapshot`, and `alive` in the OpenFrame OSS Library source.

## Testing Implications

The source file includes a test module in `process_snapshot_tests.rs`. Tests should account for platform differences and environmental variability:

- Assert structural properties rather than a fixed global process count.
- Use the current process or another test-controlled process when checking liveness.
- Treat `parent_image`, `session`, and `is_service` as platform- and permission-dependent.
- Verify that unreadable executable paths are excluded when that condition can be simulated.
- Account for process exit races when testing `alive`.

## Summary

Platform Process Snapshot gives the OpenFrame client a consistent, read-only view of currently observable processes. `snapshot` normalizes process identity, executable paths, parent metadata, Windows service ancestry, and session information into `RunningProcess` values. `alive` provides a focused liveness query by applying the same snapshot semantics to selected process IDs. The design keeps platform-specific behavior isolated while making process observations straightforward for higher-level client services to consume.
