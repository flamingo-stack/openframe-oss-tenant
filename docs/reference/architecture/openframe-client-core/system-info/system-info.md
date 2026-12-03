# System Info

The System Info module provides a small, thread-safe runtime snapshot of host health metrics for the OpenFrame client. It is implemented by the `openframe_agent_lib` artifact consumed from the OpenFrame OSS Library and exposes a stateful collector that refreshes CPU and memory data before sampling disk capacity and the current Unix timestamp.

The module contains two public data types and two operations:

- `SystemInfo` owns the mutable operating-system sampler behind a mutex.
- `SystemMetrics` is a serializable snapshot containing CPU, memory, disk, timestamp, and uptime fields.
- `SystemInfo::new` creates the sampler with CPU and memory refresh capabilities enabled.
- `SystemInfo::collect_metrics` refreshes the sampler and returns the latest snapshot.

The implementation is located in the OpenFrame OSS Library rather than this repository. Its source is [system.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/system.rs).

## Purpose And Scope

System Info centralizes low-level host metric collection so client services can request a consistent, serializable view of machine resources. It is intentionally narrow: it does not schedule collection, publish metrics, persist results, or define an API endpoint. Those responsibilities belong to callers elsewhere in the client runtime.

The collector currently reports:

| Field | Type | Meaning | Unit or representation |
| --- | --- | --- | --- |
| `timestamp` | `u64` | Time at which the snapshot was created | Seconds since the Unix epoch |
| `cpu_usage` | `f32` | Global CPU utilization returned by `sysinfo` | Percentage value as provided by `sysinfo` |
| `memory_total` | `u64` | Total detected system memory | Bytes, as returned by `sysinfo` |
| `memory_used` | `u64` | Used system memory | Bytes, as returned by `sysinfo` |
| `disk_total` | `u64` | Total disk capacity reported by `sys_info` | Bytes after conversion from kibibytes |
| `disk_used` | `u64` | Used disk capacity reported by `sys_info` | Bytes after conversion from kibibytes |
| `uptime` | `u64` | Reserved compatibility field | Always `0` in the current implementation |

## Architecture Overview

System Info is an adapter over two host-information libraries. `sysinfo` supplies CPU and memory values through a retained `System` object. `sys_info::disk_info` supplies disk totals and free space for the disk calculation. Serialization is provided by Serde.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Collector["SystemInfo"]
    Collector --> Lock["Mutex<System>"]
    Lock --> Sysinfo["sysinfo CPU and Memory"]
    Collector --> Disk["sys_info Disk Sample"]
    Collector --> Clock["System Clock"]
    Sysinfo --> Snapshot["SystemMetrics"]
    Disk --> Snapshot
    Clock --> Snapshot
    Snapshot --> Serializer["Serde Serialization"]
```

### Component Responsibilities

| Component | Responsibility |
| --- | --- |
| `SystemInfo` | Owns the mutable sampler and coordinates a collection operation. |
| `Mutex<System>` | Prevents concurrent access to the retained `sysinfo::System` value. |
| `SystemMetrics` | Defines the snapshot schema and derives `Serialize` for downstream encoding. |
| `sysinfo::System` | Provides refreshed global CPU and memory measurements. |
| `sys_info::disk_info` | Provides total and free disk-space values used to calculate disk usage. |
| `SystemTime` | Supplies the snapshot timestamp. |

## Construction And State

`SystemInfo::new` constructs a `sysinfo::System` with a targeted refresh configuration:

1. CPU refreshes are enabled with `CpuRefreshKind::everything()`.
2. Memory refreshes are enabled with `MemoryRefreshKind::everything()`.
3. The configured sampler is stored inside `Mutex<System>`.
4. The initialized collector is returned as `Result<SystemInfo>`.

The collector retains the sampler between calls. This allows the `sysinfo` implementation to maintain its normal refresh behavior while ensuring that only one collection operation accesses the sampler at a time.

```mermaid
flowchart TD
    Start["Create SystemInfo"] --> Configure["Configure CPU and Memory Refresh"]
    Configure --> Build["Create sysinfo System"]
    Build --> Wrap["Store in Mutex<System>"]
    Wrap --> Ready["Return Collector"]
```

Although construction returns `Result`, the shown constructor does not perform an explicit fallible operation. The result type keeps construction compatible with the surrounding client error-handling conventions and leaves room for platform-specific initialization failures.

## Metric Collection Flow

`SystemInfo::collect_metrics` performs a complete snapshot in one method:

1. Lock the retained `System` value.
2. Refresh CPU information.
3. Refresh memory information.
4. Read global CPU utilization, total memory, and used memory.
5. Attempt to read disk information through `sys_info::disk_info`.
6. Convert disk values from kibibytes to bytes when the disk query succeeds.
7. Read the current Unix timestamp in seconds.
8. Construct and return `SystemMetrics`.

```mermaid
sequenceDiagram
    participant Caller as Client Caller
    participant Info as SystemInfo
    participant Sys as sysinfo System
    participant Disk as sys_info
    participant Clock as System Clock
    Caller->>Info: collect_metrics()
    Info->>Sys: lock sampler
    Info->>Sys: refresh CPU and memory
    Sys-->>Info: CPU and memory values
    Info->>Disk: disk_info()
    Disk-->>Info: total and free space or error
    Info->>Clock: current Unix time
    Clock-->>Info: timestamp in seconds
    Info-->>Caller: SystemMetrics snapshot
```

### CPU And Memory Sampling

CPU and memory are refreshed on every collection. CPU usage is read from the global CPU information, while memory totals come directly from the `sysinfo` sampler. The module does not normalize, average, persist, or otherwise transform these values.

Because the sampler is protected by a mutex, collection calls are serialized. A caller that invokes `collect_metrics` concurrently with another caller waits for the sampler lock rather than reading partially refreshed state.

### Disk Sampling

Disk collection is best effort. The method initializes `disk_total` and `disk_used` to zero, then replaces them only when `sys_info::disk_info()` succeeds.

The conversion is:

- `disk_total = reported_total * 1024`
- `disk_used = (reported_total - reported_free) * 1024`

The source values are treated as kibibytes and returned as bytes. If the disk query fails, collection still returns a snapshot with both disk fields set to `0`. Disk failure is therefore represented as an empty metric rather than an error result.

## Error Handling And Concurrency

The method returns `Result<SystemMetrics>` because timestamp conversion can fail and because the API presents a fallible boundary to callers. Specifically, the Unix timestamp is computed with `duration_since(UNIX_EPOCH)?`; a system clock value before the Unix epoch propagates an error.

The current implementation uses `self.sys.lock().unwrap()`. This means a poisoned mutex causes a panic instead of being converted into the method's `Result`. Normal concurrent access is serialized, but callers should treat the collector as a process-local shared resource and avoid allowing a panic while holding the sampler lock.

The error behavior can be summarized as follows:

| Condition | Current behavior |
| --- | --- |
| CPU refresh succeeds | CPU value is included in the snapshot. |
| Memory refresh succeeds | Memory values are included in the snapshot. |
| Disk lookup succeeds | Disk totals are converted to bytes and included. |
| Disk lookup fails | Disk totals remain zero; the snapshot is still returned. |
| Clock is before the Unix epoch | Timestamp conversion returns an error. |
| Sampler mutex is poisoned | `unwrap()` panics. |

## Serialization Contract

`SystemMetrics` derives `serde::Serialize`, making the snapshot suitable for encoding by higher-level client code. The fields are private to the defining Rust module, so consumers should use the module's collection operation and serialization support rather than construct snapshots directly.

A serialized snapshot contains the seven metric fields shown below. The exact wire format is selected by the caller's Serde serializer.

```json
{
  "timestamp": 0,
  "cpu_usage": 0.0,
  "memory_total": 0,
  "memory_used": 0,
  "disk_total": 0,
  "disk_used": 0,
  "uptime": 0
}
```

The example uses placeholder zero values to illustrate the field shape. It is not a representative measurement.

## Integration In The Client Runtime

System Info is part of the OpenFrame client core supplied by the `openframe_agent_lib` artifact. The repository ecosystem records the corresponding Cargo dependency as `openframe_agent_lib` version `v0.0.5`; the source component itself is maintained in the OpenFrame OSS Library.

The module is a leaf-level capability in the client architecture:

```mermaid
flowchart TD
    Runtime["OpenFrame Client Runtime"] --> Request["Metric Collection Request"]
    Request --> SystemInfo["System Info"]
    SystemInfo --> CpuMemory["CPU and Memory"]
    SystemInfo --> DiskSpace["Disk Space"]
    SystemInfo --> Snapshot["Serializable Metrics Snapshot"]
    Snapshot --> Consumer["Caller-Owned Reporting or Monitoring"]
```

The provided component code does not identify a scheduler or publisher that invokes `collect_metrics`. Therefore, collection cadence, destination, retry policy, and metric names outside the snapshot fields are caller responsibilities and should not be inferred from this module alone.

## Operational Considerations

### Sampling Freshness

CPU and memory are refreshed immediately before they are read. Disk information is queried during the same collection call. The timestamp is created after those reads, so it identifies the approximate end of the sampling operation rather than a separately recorded start time.

### Missing Disk Values

A zero disk total or used value can mean that the disk query failed, not necessarily that the host has no storage. Consumers should distinguish a best-effort zero from a confirmed capacity when presenting health information.

### Uptime Compatibility Field

`uptime` is explicitly set to `0` with a source comment identifying it as deprecated compatibility behavior. Consumers should not interpret it as the host's actual uptime. Any future replacement should account for compatibility with serializers or downstream consumers that still expect the field.

### Platform Variability

The module delegates host-specific behavior to `sysinfo` and `sys_info`. Values and availability can vary by operating system, permissions, and runtime environment. The module itself does not add platform-specific fallback logic beyond returning zero for a failed disk lookup.

## Extension Points And Maintenance Guidance

Changes to this module should preserve the distinction between collection and orchestration:

- Keep scheduling and publication in higher-level services.
- Preserve mutex protection around the retained `sysinfo::System` value.
- Document any unit changes, especially for memory and disk fields.
- Decide explicitly whether disk lookup failures should remain non-fatal.
- Replace the deprecated uptime placeholder only with a coordinated schema change.
- If mutex poisoning should become recoverable, replace `unwrap()` with explicit error handling and update the public error contract.
- If additional metrics are added, update `SystemMetrics`, serialization expectations, and downstream consumers together.

## Source And Ownership

System Info is assembled at runtime from the OpenFrame OSS Library's client implementation. The authoritative implementation is [the `system.rs` source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/system.rs), and the consumed library artifact is `openframe_agent_lib`. This repository consumes the library as part of its OpenFrame client stack; it does not define the Rust implementation shown here.
