# System Info

## Overview

The System Info module provides a small, thread-safe system metrics collector for the OpenFrame client. It is implemented in the `openframe_agent_lib` artifact consumed by OpenFrame OSS Tenant and is defined in the upstream `system.rs` source file.

The module owns a `sysinfo::System` instance behind a mutex, refreshes CPU and memory data on demand, reads aggregate disk-space information, and returns a serializable `SystemMetrics` value. It is a library component rather than a standalone service or network endpoint.

Source: [System Info implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/system.rs)

## Role in the OpenFrame Client

The System Info module sits at the platform-observation boundary of the Rust OpenFrame client. Its responsibility is deliberately narrow:

- Initialize the operating-system information provider with CPU and memory refresh capabilities.
- Serialize access to the provider so multiple callers do not mutate it concurrently.
- Refresh CPU and memory readings before each collection.
- Read aggregate disk capacity and usage when the disk-information provider succeeds.
- Add a Unix-epoch timestamp to each result.
- Return a stable metrics record that can be consumed by higher-level client services.

The module does not publish metrics, persist them, schedule collection, authenticate requests, or communicate with NATS or HTTP services. Those responsibilities belong to callers elsewhere in the client architecture.

## Architecture

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] -->|"new()"| SystemInfo["SystemInfo"]
    Caller -->|"collect_metrics()"| SystemInfo
    SystemInfo -->|"Mutex-protected refresh"| Sysinfo["sysinfo System"]
    SystemInfo -->|"disk_info()"| SysInfo["sys-info Provider"]
    SystemInfo -->|"assemble"| Metrics["SystemMetrics"]
    Metrics -->|"Serialize"| Consumer["Higher-Level Consumer"]
```

`SystemInfo` is the stateful façade. `SystemMetrics` is the output model. The external `sysinfo` provider supplies CPU and memory values, while the `sys-info` provider supplies aggregate disk-space values.

## Core Components

### System Info

`SystemInfo` owns one field:

- `sys: Mutex<System>` — the mutable `sysinfo::System` instance used for refreshes and readings.

The mutex makes collection operations mutually exclusive for this instance. This is important because `collect_metrics` refreshes the underlying system object before reading values.

### System Metrics

`SystemMetrics` is a `Debug` and `Serialize` struct with the following fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `timestamp` | `u64` | Collection time as whole seconds since the Unix epoch. |
| `cpu_usage` | `f32` | Global CPU usage reported by `sysinfo`. |
| `memory_total` | `u64` | Total memory reported by `sysinfo`. |
| `memory_used` | `u64` | Used memory reported by `sysinfo`. |
| `disk_total` | `u64` | Aggregate disk capacity in bytes when disk discovery succeeds. |
| `disk_used` | `u64` | Aggregate disk usage in bytes when disk discovery succeeds. |
| `uptime` | `u64` | Currently always `0`; retained for compatibility with a deprecated class. |

The fields are private to the defining module, but the struct derives `Serialize`, allowing the returned record to be encoded by a caller without exposing collection logic.

## Initialization Flow

`SystemInfo::new() -> anyhow::Result<SystemInfo>` creates a `sysinfo::System` using targeted refresh settings:

1. A `RefreshKind` is created.
2. CPU refresh is enabled with `CpuRefreshKind::everything()`.
3. Memory refresh is enabled with `MemoryRefreshKind::everything()`.
4. The configured `System` is placed inside a `Mutex`.
5. The initialized `SystemInfo` is returned.

The constructor currently wraps an infallible-looking initialization path in `anyhow::Result`, preserving an error-capable API for callers and future initialization checks.

```mermaid
flowchart TD
    Start["Create SystemInfo"] --> Refresh["Configure CPU and memory refresh"]
    Refresh --> Provider["Create sysinfo System"]
    Provider --> Lock["Store System in Mutex"]
    Lock --> Ready["Return initialized SystemInfo"]
```

## Metrics Collection Flow

`SystemInfo::collect_metrics(&self) -> anyhow::Result<SystemMetrics>` performs one synchronous collection cycle.

1. Lock the internal `System`.
2. Refresh CPU information.
3. Refresh memory information.
4. Read global CPU usage.
5. Read total and used memory.
6. Query disk information through `sys_info::disk_info()`.
7. Convert disk values from kibibytes to bytes by multiplying by `1024`.
8. Capture the current Unix timestamp.
9. Return a `SystemMetrics` value.

```mermaid
sequenceDiagram
    participant C as Caller
    participant I as SystemInfo
    participant S as sysinfo System
    participant D as sys-info Provider
    C->>I: collect_metrics()
    I->>S: Lock internal state
    I->>S: refresh_cpu()
    I->>S: refresh_memory()
    S-->>I: CPU and memory readings
    I->>D: disk_info()
    D-->>I: Total and free space, or error
    I->>I: Convert space to bytes and add timestamp
    I-->>C: SystemMetrics or anyhow error
```

## Resource Semantics

### CPU

CPU usage is read from `sys.global_cpu_info().cpu_usage()` after `refresh_cpu()` has been called. The value represents the global CPU usage exposed by the installed `sysinfo` version.

### Memory

`memory_total` and `memory_used` come directly from `sys.total_memory()` and `sys.used_memory()` after `refresh_memory()` has been called. The source code does not perform additional unit conversion on these values, so consumers should interpret them according to the units defined by the pinned `sysinfo` dependency version.

### Disk

Disk information is collected separately through `sys_info::disk_info()`. The implementation initializes both disk fields to zero and only replaces them when the provider returns success:

- `disk_total = space.total * 1024`
- `disk_used = (space.total - space.free) * 1024`

This means a disk-provider failure is treated as unavailable disk data, not as a failed metrics collection. The other metrics can still be returned.

### Timestamp

The timestamp is generated at the end of the collection process using `SystemTime::now()` and converted to whole seconds since `UNIX_EPOCH`. If the system clock is earlier than the Unix epoch, the conversion returns an error through `anyhow::Result`.

### Uptime

The `uptime` field is explicitly set to `0`. The source marks it as deprecated compatibility data and includes a TODO to remove it. Consumers should not use it as a real host-uptime measurement.

## Error And Concurrency Behavior

The collection API exposes `anyhow::Result`, which can report timestamp conversion failures and preserves an extensible error boundary for the module.

The internal mutex is acquired with `lock().unwrap()`. Consequently, normal concurrent calls are serialized, but recovery from a poisoned mutex is not implemented. A poisoned lock causes the unwrap to panic rather than returning a structured error.

Disk lookup is intentionally best effort. If `sys_info::disk_info()` fails, `collect_metrics` continues and returns zero-valued disk fields. This distinction is useful when diagnosing incomplete records: zero disk values can mean that disk discovery was unavailable, while CPU and memory values may still be valid.

## Data Contract

A serialized result has the following logical shape. The exact serialized representation is governed by the `serde` implementation and the field names shown below.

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

The values in this example are placeholders for the shape of the record, not default values guaranteed for every successful collection. In particular, `uptime` is the only field intentionally assigned zero by the implementation; disk fields are zero only when disk lookup does not provide data.

## Dependencies And Ownership

The System Info module is supplied at runtime through the `openframe_agent_lib` Rust artifact from OpenFrame OSS Library. OpenFrame OSS Tenant consumes that artifact at version `v0.0.5` according to the repository dependency metadata.

The implementation directly uses these Rust capabilities and libraries:

| Dependency or facility | Usage |
| --- | --- |
| `anyhow::Result` | Fallible constructor and collection API. |
| `serde::Serialize` | Serialization of `SystemMetrics`. |
| `std::sync::Mutex` | Exclusive access to mutable system state. |
| `std::time` | Collection timestamp generation. |
| `sysinfo` | CPU and memory refresh and readings. |
| `sys-info` | Aggregate disk-space lookup. |

The dependency relationship is shown below.

```mermaid
flowchart TD
    Tenant["OpenFrame OSS Tenant"] -->|"Consumes openframe_agent_lib v0.0.5"| Library["OpenFrame OSS Library"]
    Library --> Client["OpenFrame Client"]
    Client --> System["System Info"]
    System --> Sysinfo["sysinfo"]
    System --> SysInfo["sys-info"]
    System --> Serde["serde"]
    System --> Anyhow["anyhow"]
```

## Operational Considerations

- **Collection is on demand:** The module does not create a timer or background task. A caller controls collection frequency.
- **One collector instance, one lock:** Calls sharing a `SystemInfo` instance wait for one another while refresh and reading occur.
- **Disk data is best effort:** A successful `SystemMetrics` result does not guarantee nonzero disk fields.
- **Units must be handled carefully:** Disk values are explicitly converted to bytes, while memory values are returned in the units supplied by `sysinfo`.
- **Uptime is not authoritative:** The field is retained for compatibility and is always zero.
- **No transport policy:** Serialization is supported, but publishing, storage, retries, and authentication are outside this module.

## Extension Points And Limitations

The current design provides a compact foundation for host telemetry, but several behaviors are intentionally limited:

- The disk provider reports aggregate information only; the module does not expose per-volume metrics.
- The uptime field cannot support uptime-based health decisions until it is replaced with a real measurement.
- Mutex poisoning is not converted into a recoverable error.
- The collection API does not attach source metadata, host identity, or OS details. Such context must be added by a higher-level client component.
- The module does not distinguish individual disk-provider failure causes because all lookup failures produce zero disk fields.

Any change to the serialized fields should be coordinated with consumers that store or transmit `SystemMetrics`. Changes to refresh configuration should also account for the mutable-state and locking behavior described above.

## Summary

System Info is a focused, reusable metrics collector embedded in the OpenFrame client library. It combines refreshed CPU and memory readings, best-effort aggregate disk measurements, and a collection timestamp into a serializable record. Its state is protected by a mutex, its collection is synchronous and caller-driven, and its current uptime value is a deprecated compatibility placeholder rather than a measured signal.
