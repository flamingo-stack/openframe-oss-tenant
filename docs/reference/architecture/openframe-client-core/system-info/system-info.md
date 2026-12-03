# System Info

The System Info module provides a small, thread-safe runtime snapshot of host resources for the OpenFrame client. It owns a `sysinfo::System` instance, refreshes CPU and memory data on demand, reads aggregate disk capacity through `sys-info`, and returns the result as a serializable `SystemMetrics` value.

The implementation is supplied by the OpenFrame OSS Library and is consumed at runtime by the OpenFrame client. Its source is [system.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/system.rs).

## Purpose and Scope

System Info is an on-demand metrics collector rather than a background monitor. Its responsibilities are to:

- Initialize the platform-aware system information provider with CPU and memory refresh capabilities.
- Serialize access to the provider so multiple client tasks can share one `SystemInfo` instance safely.
- Refresh CPU and memory values immediately before each collection.
- Read aggregate disk capacity and usage.
- Add a Unix-epoch timestamp to each snapshot.
- Return a stable metrics record even when disk information cannot be read.

The module does not persist metrics, publish them to a server, schedule collection, or calculate a non-zero uptime value. Those concerns belong to the services that call it.

## Architecture Overview

`SystemInfo` is the stateful boundary around the host-information libraries. `SystemMetrics` is the data-transfer boundary returned to the rest of the client.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Info["SystemInfo"]
    Info --> Lock["Mutex<System>"]
    Lock --> Sysinfo["sysinfo CPU and memory"]
    Info --> Disk["sys-info disk_info"]
    Info --> Metrics["SystemMetrics"]
    Metrics --> Serialize["serde serialization"]
```

The implementation is part of the `openframe_agent_lib` artifact supplied by the OpenFrame OSS Library. In this repository, the client runs that library code as part of the OpenFrame client deployment.

## Components

### SystemInfo

`SystemInfo` contains one private field:

```rust
pub struct SystemInfo {
    sys: Mutex<System>,
}
```

The mutex provides shared-instance synchronization. A caller can retain one instance and invoke collection from multiple execution contexts without concurrently mutating the underlying `sysinfo::System` value.

### SystemMetrics

`SystemMetrics` is a `serde::Serialize` record with the following fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `timestamp` | `u64` | Collection time in seconds since the Unix epoch. |
| `cpu_usage` | `f32` | Global CPU utilization reported by `sysinfo`. |
| `memory_total` | `u64` | Total memory reported by `sysinfo`. |
| `memory_used` | `u64` | Used memory reported by `sysinfo`. |
| `disk_total` | `u64` | Aggregate disk capacity in bytes when disk lookup succeeds. |
| `disk_used` | `u64` | Aggregate disk usage in bytes when disk lookup succeeds. |
| `uptime` | `u64` | Currently always `0`; retained for compatibility and marked for deprecation removal in the implementation. |

The fields are private to the Rust module, but the derived serializer exposes the record for transport through the client’s surrounding reporting or telemetry code.

### External Runtime Providers

The module uses two host-information providers:

- `sysinfo::System` supplies CPU and memory values.
- `sys_info::disk_info()` supplies aggregate disk totals and free space.

CPU and memory use the `sysinfo` refresh model. Disk collection is independent and has a deliberately tolerant failure path.

## Initialization Flow

`SystemInfo::new` creates a `sysinfo::System` using a specific refresh configuration. CPU and memory refresh kinds are both enabled with their complete option sets, and the initialized value is placed inside a mutex.

```mermaid
flowchart TD
    Start["SystemInfo::new"] --> Refresh["Build RefreshKind"]
    Refresh --> Cpu["Enable complete CPU refresh"]
    Cpu --> Memory["Enable complete memory refresh"]
    Memory --> Provider["Create System"]
    Provider --> Guard["Wrap System in Mutex"]
    Guard --> Ready["Return SystemInfo"]
```

Although the constructor returns `Result<Self>`, the shown initialization path does not introduce a custom failure branch. The result shape keeps construction compatible with the client’s broader fallible initialization patterns.

## Metrics Collection Flow

`collect_metrics` performs a fresh read each time it is called:

1. Lock the internal `System` value.
2. Refresh CPU data.
3. Refresh memory data.
4. Read global CPU utilization, total memory, and used memory.
5. Attempt to read aggregate disk information.
6. Convert disk units from kibibytes to bytes when the disk read succeeds.
7. Capture the current Unix timestamp.
8. Return a `SystemMetrics` value.

```mermaid
sequenceDiagram
    participant Caller as Client Caller
    participant Info as SystemInfo
    participant Sys as sysinfo System
    participant Disk as sys-info
    Caller->>Info: collect_metrics()
    Info->>Info: Lock shared System
    Info->>Sys: refresh_cpu()
    Info->>Sys: refresh_memory()
    Sys-->>Info: CPU and memory values
    Info->>Disk: disk_info()
    alt Disk lookup succeeds
        Disk-->>Info: Total and free space
        Info->>Info: Convert values to bytes
    else Disk lookup fails
        Disk-->>Info: Error
        Info->>Info: Keep disk values at zero
    end
    Info->>Info: Capture Unix timestamp
    Info-->>Caller: SystemMetrics
```

## Disk Handling

Disk values are initialized to zero before the disk lookup:

```rust
let mut disk_total = 0;
let mut disk_used = 0;
if let Ok(space) = sys_info::disk_info() {
    disk_total = space.total * 1024;
    disk_used = (space.total - space.free) * 1024;
}
```

The provider reports disk quantities in kibibytes, so the implementation multiplies both values by `1024` to expose bytes. If `disk_info()` returns an error, collection still succeeds and both disk fields remain zero. Consumers should therefore distinguish a zero disk value from a measured empty disk: it can indicate that the platform disk query was unavailable.

## Error and Concurrency Behavior

### Fallible Operations

The method returns `anyhow::Result<SystemMetrics>` because timestamp conversion can fail if the current system time precedes the Unix epoch. The disk lookup error is handled locally and is not propagated.

### Mutex Poisoning

The internal mutex is acquired with `lock().unwrap()`. If a thread previously panicked while holding the mutex, a poisoned lock causes collection to panic rather than returning a recoverable error. This is an important operational characteristic for callers that use the collector in long-running client tasks.

### Snapshot Consistency

CPU and memory values are refreshed while the mutex is held, and all values are read into local variables before the result is built. Disk information is read during the same collection call but comes from a separate provider, so CPU, memory, and disk values represent an approximate point-in-time snapshot rather than an atomic host-wide measurement.

## Data Flow and Serialization Boundary

```mermaid
flowchart TD
    Request["Metrics Request"] --> Acquire["Acquire Mutex"]
    Acquire --> RefreshCpu["Refresh CPU"]
    RefreshCpu --> RefreshMemory["Refresh Memory"]
    RefreshMemory --> ReadMemory["Read CPU and memory"]
    ReadMemory --> ReadDisk["Read aggregate disk"]
    ReadDisk --> Convert["Convert disk units"]
    Convert --> Timestamp["Add Unix timestamp"]
    Timestamp --> Record["Build SystemMetrics"]
    Record --> Json["Serialize with serde"]
    Json --> Consumer["Client Consumer"]
```

The module itself stops at the `SystemMetrics` record. It does not define a wire subject, persistence format, retry policy, or transport destination. Those behaviors must be documented with the client service that invokes `collect_metrics`.

## Operational Considerations

- **Collection cost:** CPU and memory are explicitly refreshed for every call, so high-frequency callers should choose an appropriate polling interval.
- **Shared access:** Prefer one shared `SystemInfo` instance when several client components need host metrics. The mutex serializes collection and prevents concurrent mutation of `sysinfo::System`.
- **Disk availability:** Treat zero disk values as potentially unavailable data because disk lookup errors are intentionally suppressed.
- **Units:** Memory units follow the values returned by `sysinfo`, while disk values are explicitly converted to bytes. Consumers should not assume the two categories use identical source units without checking the provider contract.
- **Timestamp precision:** The timestamp has one-second precision because it uses `as_secs()`.
- **Uptime compatibility:** `uptime` is currently a placeholder with value `0`. It must not be interpreted as the host uptime.

## API Summary

| Component | Role | Result |
| --- | --- | --- |
| `SystemInfo::new` | Creates the refresh-enabled system provider and synchronization guard. | `Result<SystemInfo>` |
| `SystemInfo::collect_metrics` | Refreshes host data and creates a metrics snapshot. | `Result<SystemMetrics>` |
| `SystemMetrics` | Serializable snapshot schema. | CPU, memory, disk, timestamp, and compatibility uptime fields |

## Maintenance Notes

Changes to this module should preserve the distinction between provider failure and measured values. In particular, changing disk failures from zero-filled success responses to propagated errors would alter the behavior expected by callers. Similarly, replacing the mutex or changing refresh timing affects thread safety and snapshot freshness.

The `uptime` field is explicitly marked as deprecated in the implementation. Removing it should be coordinated with every serializer or consumer that still expects the field. The source of truth for the current implementation is the linked `system.rs` file in the OpenFrame OSS Library.
