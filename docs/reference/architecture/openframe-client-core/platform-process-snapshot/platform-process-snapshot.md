# Platform Process Snapshot

## Overview

The Platform Process Snapshot module provides a small, cross-platform process-inspection API for the OpenFrame client. It captures the currently running processes that expose a readable executable image and enriches each record with parent-process information, Windows service status, and Windows session identity when available.

The module is implemented in the OpenFrame OSS Library and runs as part of the OpenFrame client distributed by OpenFrame OSS Tenant. Its public surface consists of the `RunningProcess` record and the `snapshot` and `alive` functions.

Source implementation: [OpenFrame OSS Library process snapshot](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/process_snapshot.rs).

## Purpose And Scope

Platform Process Snapshot is intended for local runtime decisions that need a current view of processes, such as:

- Identifying processes by executable image.
- Determining whether a process has a readable parent image.
- Recognizing Windows processes launched by the Service Control Manager.
- Associating Windows processes with an interactive or service session.
- Rechecking whether a previously observed set of process IDs is still running.

The module is deliberately observational. It does not start, stop, terminate, or otherwise modify processes. It also does not retain a persistent process inventory; each call creates a fresh view of the operating system process table.

## Module Placement And Runtime Ownership

The module belongs to the `openframe-client` portion of the `openframe_agent_lib` artifact supplied by the OpenFrame OSS Library. OpenFrame OSS Tenant consumes the library at version `7.0.11` and assembles it into its client runtime.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] -->|"consumes openframe_agent_lib"| Library["OpenFrame OSS Library"]
    Library -->|"provides client platform code"| Client["OpenFrame Client"]
    Client -->|"calls snapshot and alive"| Snapshot["Platform Process Snapshot"]
    Snapshot -->|"reads process metadata"| OS["Operating System"]
```

The module has no network, database, message-bus, or file-system dependency in the implementation shown. Its only external runtime process-inspection dependency is the `sysinfo` crate, with Windows session lookup additionally using the Windows API when compiled for Windows.

## Architecture Overview

The implementation has three logical layers:

1. **Public data model** — `RunningProcess` describes one process.
2. **Snapshot collection** — `snapshot` refreshes executable metadata and converts readable entries into `RunningProcess` values.
3. **Liveness filtering** — `alive` obtains a fresh snapshot and returns only the requested process IDs still present in it.

```mermaid
flowchart TD
    Public["Public Process API"] --> Record["RunningProcess"]
    Public --> Capture["snapshot()"]
    Public --> Check["alive(pids)"]
    Capture --> Refresh["Refresh process executable metadata"]
    Refresh --> Filter["Keep processes with readable images"]
    Filter --> Parent["Resolve parent image"]
    Parent --> Service["Detect Windows service parent"]
    Service --> Session["Resolve platform session"]
    Session --> Records["Return process records"]
    Check --> Capture
    Records --> Match["Match requested process IDs"]
    Match --> IDs["Return running IDs"]
```

## Public API

### `RunningProcess`

`RunningProcess` is a debuggable, clonable, equality-comparable record with the following fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `pid` | `u32` | Operating-system process identifier. |
| `image` | `PathBuf` | Readable executable path for the process. |
| `parent_image` | `Option<PathBuf>` | Readable executable path for the parent process, when the parent still exists in the sampled process map and its image can be read. |
| `is_service` | `bool` | `true` only for a Windows process whose parent executable is `services.exe`; always `false` on non-Windows platforms. |
| `session` | `Option<u32>` | Windows session identifier when it can be read; always `None` on non-Windows platforms. |

The record intentionally distinguishes unavailable metadata from negative facts. For example, `parent_image: None` means that the parent image could not be resolved, not necessarily that the process has no parent.

### `snapshot`

```rust
pub fn snapshot() -> Vec<RunningProcess>
```

`snapshot` returns every currently observed process for which the executable image is readable. The function creates a new `sysinfo::System`, refreshes process details with executable paths requested at `UpdateKind::Always`, and then transforms the resulting process map.

The function excludes entries when `process.exe()` returns no path. It does not expose process entries without readable images, even if their process IDs are available.

### `alive`

```rust
pub fn alive(pids: &[u32]) -> Vec<u32>
```

`alive` checks the supplied process IDs against a new result from `snapshot`. It preserves the input order and duplicates because it iterates over the input slice and filters each requested value independently. IDs that are absent from the snapshot are omitted.

Because `alive` uses the same readable-image policy as `snapshot`, a process that exists but does not expose a readable executable image is not returned by `alive`.

## Snapshot Collection Flow

The collection algorithm is intentionally simple and repeatable:

1. Construct a fresh system-information handle.
2. Refresh process-specific data and request executable paths unconditionally.
3. Iterate through the process map.
4. Skip entries with no readable executable image.
5. Resolve the parent process from the same sampled process map.
6. Derive the Windows service flag from the parent executable name.
7. Resolve a Windows session identifier where supported.
8. Build and return a `RunningProcess` value.

```mermaid
sequenceDiagram
    participant Caller as Caller
    participant Snapshot as snapshot()
    participant Sysinfo as sysinfo
    participant OS as Operating System

    Caller->>Snapshot: Request process snapshot
    Snapshot->>Sysinfo: Create System
    Snapshot->>Sysinfo: Refresh executable paths
    Sysinfo->>OS: Read process metadata
    OS-->>Sysinfo: Process map
    loop For each process
        Snapshot->>Snapshot: Read executable image
        alt Image is readable
            Snapshot->>Snapshot: Resolve parent image
            Snapshot->>OS: Resolve Windows session when supported
            OS-->>Snapshot: Session or unavailable
            Snapshot->>Snapshot: Build RunningProcess
        else Image is unavailable
            Snapshot->>Snapshot: Skip entry
        end
    end
    Snapshot-->>Caller: Return process records
```

## Parent And Service Detection

Parent resolution uses the process map collected during the same snapshot. The implementation:

- Reads the process's parent ID.
- Looks up that ID in the sampled process map.
- Reads the parent executable path if the parent entry and path are available.
- Stores the result in `parent_image`.

On Windows, `is_service` is set when the parent image's file name equals `services.exe`, ignoring case. This identifies processes started by the Windows Service Control Manager according to the module's documented heuristic.

On non-Windows platforms, `is_service` is always `false`. The code does not infer service status from parentage on those platforms because parent relationships do not provide the same service-control meaning.

```mermaid
flowchart TD
    Process["Process record"] --> ParentId["Read parent process ID"]
    ParentId --> Lookup["Look up parent in sampled map"]
    Lookup --> ParentImage["Read parent executable image"]
    ParentImage --> Available{{"Parent image available?"}}
    Available -->|"No"| Unknown["parent_image = None"]
    Available -->|"Yes"| Name["Read parent file name"]
    Name --> Windows{{"Windows build?"}}
    Windows -->|"No"| NonService["is_service = false"]
    Windows -->|"Yes"| ServiceName{{"File name is services.exe?"}}
    ServiceName -->|"Yes"| Service["is_service = true"]
    ServiceName -->|"No"| NonService
```

## Platform Behavior

### Windows

On Windows, `session_of` calls `ProcessIdToSessionId` from the Windows Remote Desktop API. A successful call produces `Some(session_id)`; an unsuccessful call produces `None`.

Windows also enables service-origin detection based on a parent executable named `services.exe`. The result is a boolean convenience field rather than a separate service query, so it should be interpreted as an origin heuristic derived from the sampled process tree.

### Non-Windows Platforms

On non-Windows platforms, the session helper is compiled as a no-op and returns `None` for every process. Service detection is disabled and `is_service` remains `false`.

Executable paths and parent images still come from the `sysinfo` process view, subject to platform permissions and whether the operating system exposes a readable image path.

## Liveness Checks

`alive` is a point-in-time check rather than a subscription or watcher. It performs a complete `snapshot`, then searches the returned records for each requested ID.

```mermaid
flowchart LR
    Input["Requested process IDs"] --> Fresh["Create fresh snapshot"]
    Fresh --> Records["Readable-image process records"]
    Input --> Iterate["Inspect each requested ID"]
    Records --> Iterate
    Iterate --> Present{{"Matching PID present?"}}
    Present -->|"Yes"| Keep["Keep PID"]
    Present -->|"No"| Drop["Drop PID"]
    Keep --> Result["Return running IDs"]
    Drop --> Result
```

There is an unavoidable time-of-check limitation: a process can exit immediately after the snapshot is collected, or a new process can reuse a process ID after collection. Callers that require stronger guarantees must perform their operation with appropriate operating-system synchronization rather than treating `alive` as a lock.

## Error And Availability Semantics

The public functions do not return a `Result`. Missing or unreadable process metadata is represented by omission or optional fields:

- An unreadable process executable causes that process to be omitted from `snapshot`.
- An unavailable parent or parent image yields `parent_image = None`.
- An unavailable Windows session yields `session = None`.
- On non-Windows platforms, `session` is always `None`.
- A requested PID that is not represented in the readable-image snapshot is omitted by `alive`.

This design keeps the API allocation-oriented and easy to consume, but callers should not interpret absence as proof that the operating system has no such process. It means the process was not represented by this readable-image sample.

## Performance And Consistency Considerations

Each call to `snapshot` creates a new `System` value and refreshes executable metadata. Each call to `alive` performs one complete snapshot, even when the input slice is empty. Consumers that need to inspect several properties of the same process set should reuse one returned snapshot rather than repeatedly calling `snapshot`.

Parent lookup is performed against the in-memory process map from the same refresh. This gives the fields in one returned record a common sampling boundary, while still leaving normal operating-system race conditions possible as processes start and stop.

The returned vector has no documented ordering guarantee. Consumers should identify processes by their fields rather than relying on process-map iteration order.

## Integration Guidance

Use Platform Process Snapshot when a client operation needs a current, best-effort process inventory or PID liveness check. Typical integration patterns include:

- Compare `image` against an expected executable path before acting on a process.
- Use `parent_image` to distinguish directly launched processes from child processes when the parent is observable.
- Use `is_service` on Windows when service-launched behavior matters.
- Use `session` to distinguish Windows sessions when the value is available.
- Treat `None` and omitted records as incomplete observability, not as definitive negative assertions.
- Take one snapshot per logical decision to avoid mixing observations from different refreshes.

The module does not provide process termination, command execution, privilege escalation, or service lifecycle management. Those concerns belong to the surrounding client platform and service components.

## Testing Surface

The source file declares a sibling test module through `process_snapshot_tests.rs`. The public behavior that should remain stable includes:

- Processes with readable images are represented.
- Processes without readable images are excluded.
- Parent images are populated only when the parent and its executable image are available.
- Windows service detection is case-insensitive for `services.exe`.
- Session values are platform-dependent and may be unavailable.
- `alive` returns only IDs represented in a fresh snapshot.

Because process tables vary by host, integration tests should avoid assuming a fixed global process list. Tests are more reliable when they use known test processes or validate structural properties of returned records.

## Limitations And Operational Notes

- Process visibility depends on operating-system permissions and `sysinfo` behavior.
- Executable paths can become unavailable while a process exits or changes state.
- Parent processes can exit before parent metadata is resolved.
- Windows service classification is based on the immediate parent image name, not a full service-manager query.
- Session lookup is Windows-specific in this implementation.
- The snapshot is not a persistent inventory and does not emit change events.
- The API does not expose process command lines, environment variables, start times, or resource usage.

## Summary

Platform Process Snapshot is the OpenFrame client's cross-platform adapter for a narrowly defined process view. `snapshot` produces readable-image process records with optional parent, service, and session context. `alive` reuses that same policy to answer whether requested process IDs are represented in a fresh sample. The module is read-only, best-effort, and intentionally independent of the tenant's network and persistence services.
