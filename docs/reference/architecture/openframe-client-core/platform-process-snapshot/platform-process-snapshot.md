# Platform Process Snapshot

The Platform Process Snapshot module provides a small, cross-platform process-inspection boundary for the OpenFrame client. It captures the currently running processes that expose a readable executable image, enriches each record with parent-process information, identifies Windows service processes, and optionally reports the Windows session associated with each process.

The module is implemented in the OpenFrame OSS Library Rust client and consumed at runtime by the OpenFrame client shipped by OpenFrame OSS Tenant. Its implementation is provided by the `openframe_agent_lib` artifact. Source: [process_snapshot.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/process_snapshot.rs).

## Purpose And Scope

Platform Process Snapshot answers two related questions:

- Which processes are running and what executable image started each process?
- Which selected process identifiers are still running at a later point in time?

It deliberately returns normalized records rather than exposing the `sysinfo` process objects. This keeps platform-specific process enumeration, parent lookup, Windows service detection, and session lookup behind a stable client-facing API.

The module does not start, stop, or modify processes. It also does not guarantee that every operating-system process appears in the result: processes without a readable executable image are excluded.

## Module Position

Platform Process Snapshot is a child of the OpenFrame Client Core platform layer. It sits alongside other platform adapters that provide filesystem, permissions, service, update, and operating-system functionality. The implementation belongs to the upstream OpenFrame OSS Library rather than to the tenant repository itself.

```mermaid
flowchart LR
    TenantClient["OpenFrame OSS Tenant Client"] --> ClientCore["OpenFrame Client Core"]
    ClientCore --> ProcessSnapshot["Platform Process Snapshot"]
    ProcessSnapshot --> Sysinfo["sysinfo Process Enumeration"]
    ProcessSnapshot --> WindowsApi["Windows Session API"]
```

At the dependency level, the tenant consumes the upstream library artifact at the pinned version recorded for this repository:

- Maven dependencies use OpenFrame OSS Library version `7.0.11`.
- The Rust client artifact is `openframe_agent_lib`, published by OpenFrame OSS Library at version `v0.0.5`.

The source file documented here is part of that Rust client artifact.

## Public Components

### Running Process

`RunningProcess` is the normalized process record returned by `snapshot`.

| Field | Type | Meaning |
| --- | --- | --- |
| `pid` | `u32` | Operating-system process identifier. |
| `image` | `PathBuf` | Readable executable image path for the process. |
| `parent_image` | `Option<PathBuf>` | The parent executable image when the parent still exists and its image is readable. |
| `is_service` | `bool` | `true` on Windows when the parent executable is `services.exe`; always `false` on non-Windows platforms. |
| `session` | `Option<u32>` | Windows session identifier when it can be read; `None` on non-Windows platforms or when the lookup fails. |

The structure derives `Debug`, `Clone`, `PartialEq`, and `Eq`, making records suitable for diagnostics, copying, and deterministic comparisons in tests.

### Snapshot

`snapshot() -> Vec<RunningProcess>` enumerates the current process table and returns one record for every process whose executable image can be read.

The function refreshes process data with executable-image information enabled. For each process it then:

1. Reads the process executable path.
2. Skips the process if the executable path is unavailable.
3. Resolves the parent process from the same refreshed process table.
4. Reads the parent executable path when the parent is present and readable.
5. Determines whether the process is a Windows service child of `services.exe`.
6. Resolves a platform-specific session value.
7. Builds a `RunningProcess` record.

The returned vector is a point-in-time view. It is not a live subscription and may become stale immediately after collection.

### Alive

`alive(pids: &[u32]) -> Vec<u32>` checks a caller-provided list of process identifiers against a newly collected snapshot. It returns the input identifiers that still have a matching process record.

The function preserves the order and duplicate behavior of the input slice because it filters the original iterator rather than constructing a set. A PID is considered alive only when it appears in `snapshot`; therefore, a process that is running but has an unreadable executable image is not reported by this function.

## Architecture

The module has four logical layers:

```mermaid
flowchart TD
    Caller["OpenFrame Client Caller"] --> PublicApi["snapshot() or alive()"]
    PublicApi --> Refresh["Refresh Process Executable Details"]
    Refresh --> ProcessTable["sysinfo Process Table"]
    ProcessTable --> Image["Readable Process Image"]
    ProcessTable --> Parent["Parent Process Lookup"]
    Parent --> ParentImage["Optional Parent Image"]
    Image --> Record["RunningProcess"]
    ParentImage --> Record
    Record --> Service["Windows Service Classification"]
    Record --> Session["Platform Session Lookup"]
    Service --> Result["Process Snapshot Result"]
    Session --> Result
```

### Process Enumeration Layer

`sysinfo::System` owns the operating-system process view. The module creates a fresh `System` value for each `snapshot` call and requests process-specific refresh data with executable paths always updated through `ProcessRefreshKind` and `UpdateKind::Always`.

Using a fresh system instance makes each operation self-contained. The implementation does not depend on a long-lived process cache maintained elsewhere in the client.

### Normalization Layer

The implementation converts each `sysinfo` process entry into `RunningProcess`. This prevents consumers from depending on `sysinfo` identifiers, platform-specific process handles, or library refresh mechanics.

A process is included only after `process.exe()` returns a path. The executable path is copied into an owned `PathBuf`, so the returned record does not borrow the temporary system process table.

### Parent Relationship Layer

Parent lookup uses the PID relationship reported by `sysinfo` and searches the same process map used for the current snapshot. The parent path is therefore optional for two independent reasons:

- The process does not expose a parent identifier.
- The parent identifier exists, but the parent is absent from the refreshed table or its executable path is unreadable.

The module documents this behavior on `RunningProcess::parent_image`: `None` does not necessarily mean that the process has no parent.

### Platform Enrichment Layer

Two enrichments are platform-aware:

- Service detection is enabled only on Windows and checks whether the parent image filename is `services.exe`, case-insensitively.
- Session lookup calls the Windows `ProcessIdToSessionId` API on Windows. Non-Windows builds use a no-op implementation that returns `None`.

## Snapshot Data Flow

```mermaid
sequenceDiagram
    participant Caller as Client Caller
    participant Snapshot as Process Snapshot
    participant System as sysinfo System
    participant OS as Operating System

    Caller->>Snapshot: snapshot()
    Snapshot->>System: Create process view
    Snapshot->>System: Refresh executable details
    System-->>Snapshot: Process table
    loop Each process
        Snapshot->>System: Read executable image
        alt Image is readable
            Snapshot->>System: Resolve parent and parent image
            Snapshot->>OS: Resolve session when supported
            OS-->>Snapshot: Optional session identifier
            Snapshot-->>Snapshot: Build RunningProcess
        else Image is unavailable
            Snapshot-->>Snapshot: Exclude process
        end
    end
    Snapshot-->>Caller: Vec<RunningProcess>
```

## Alive Check Flow

`alive` is intentionally implemented as a snapshot-based check rather than as a direct per-PID operating-system query. This gives it the same visibility and filtering semantics as `snapshot`.

```mermaid
flowchart TD
    Input["PID Slice"] --> Collect["Collect Fresh Snapshot"]
    Collect --> Iterate["Inspect Each Input PID"]
    Iterate --> Match{{"Matching Snapshot Record?"}}
    Match -->|"yes"| Keep["Keep PID"]
    Match -->|"no"| Drop["Drop PID"]
    Keep --> More{{"More PIDs?"}}
    Drop --> More
    More -->|"yes"| Iterate
    More -->|"no"| Output["Return Vec<u32>"]
```

Because `alive` checks records returned by `snapshot`, its result means “still running and represented by a readable executable image,” not merely “the operating system accepted this PID.” This distinction is important for callers that use the function to verify child tools or service processes.

## Platform Behavior

### Windows

On Windows, each record may include:

- `session`, obtained with `ProcessIdToSessionId`.
- `is_service = true` when the process parent image filename is `services.exe`.

The service check is based on the parent image name, not on a separate service-manager query. A process whose parent cannot be resolved cannot be classified as a service by this module.

### Non-Windows Platforms

On non-Windows builds:

- `session` is always `None`.
- `is_service` is always `false`.
- Parent-image lookup still occurs, but parent relationships are not treated as service-manager evidence. The source explicitly notes that parent information tells nothing about service ownership off Windows.

The common `RunningProcess` shape allows callers to remain cross-platform while handling unavailable fields explicitly.

## Error And Availability Semantics

The public functions do not return a `Result`. Availability is represented in the data instead:

- Unreadable process images cause a process to be omitted.
- Missing or unreadable parent images produce `parent_image = None`.
- Unsupported or failed session lookups produce `session = None`.
- A PID absent from the normalized snapshot is omitted by `alive`.

This design favors best-effort inventory over failing the entire snapshot because one inaccessible process should not prevent callers from inspecting the remaining processes.

## Operational Considerations

### Point-In-Time Consistency

A snapshot reflects the process table observed during one refresh operation. Processes may start or exit while the vector is being built. Consumers that need confirmation should call `alive` again or collect another snapshot rather than assuming that a returned PID remains valid.

### Permissions And Visibility

Operating-system permissions can affect executable-image and parent-image readability. The module handles those cases by omission or optional fields instead of surfacing an error. Callers should treat missing records as “not observable through this snapshot,” not as proof that a process does not exist.

### Identifier Reuse

PIDs can be reused by the operating system. A PID from an earlier snapshot must not be treated as the same process without additional identity checks outside this module.

### Allocation And Refresh Cost

Every public operation creates and refreshes a process view. `alive` therefore has a process-enumeration cost even when the caller supplies only one PID. Callers should avoid polling it more frequently than their operational use case requires.

## Integration Guidance

Use `snapshot` when a caller needs process metadata such as executable paths, parent relationships, service classification, or session identifiers. Use `alive` when a caller already has a set of PIDs and needs a current liveness filter using the same visibility rules.

Consumers should:

- Treat `parent_image`, `session`, and service classification as optional or platform-dependent data.
- Avoid assuming that the result contains every process visible to the operating system.
- Avoid retaining a snapshot as a long-term process registry.
- Re-check liveness before acting on a process that may have exited.
- Keep process control operations separate from this read-only module.

## Testing Surface

The source declares a colocated test module at `process_snapshot_tests.rs`. The public types derive equality traits, which supports direct assertions over normalized records. The most important behavioral cases for tests are:

- Processes without readable executable images are excluded.
- Parent images are populated only when the parent is present and readable.
- Windows service detection is case-insensitive for `services.exe`.
- Non-Windows builds return `None` for sessions and `false` for service classification.
- `alive` returns only PIDs represented in a fresh snapshot.

## Summary

Platform Process Snapshot is the OpenFrame client’s read-only process inventory adapter. It turns a refreshed `sysinfo` process table into portable `RunningProcess` records, adds best-effort parent and platform metadata, and provides a consistent PID liveness filter. Its intentionally tolerant API makes partial visibility explicit through omitted records and optional fields while keeping callers independent of operating-system-specific process APIs.
