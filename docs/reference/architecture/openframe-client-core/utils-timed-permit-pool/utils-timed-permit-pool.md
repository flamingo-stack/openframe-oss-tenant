# Utils Timed Permit Pool

The Utils Timed Permit Pool module provides a bounded, asynchronous wrapper for blocking operations. It runs a blocking closure on Tokio's blocking thread pool, limits how many such calls may be in flight, and applies timeouts both while waiting for capacity and while waiting for the operation to finish.

The module is implemented in the OpenFrame OSS Library and is used by the OpenFrame client runtime. Source: [timed_permit_pool.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/timed_permit_pool.rs).

## Purpose and Scope

A blocking dependency can continue occupying a worker thread after its caller stops waiting. A normal request timeout therefore does not necessarily bound the number of parked blocking threads. Utils Timed Permit Pool addresses that problem by coupling each blocking task to a semaphore permit:

- A call must acquire a permit before it is submitted.
- If capacity does not become available before the acquisition timeout, the call fails without starting the closure.
- The permit is moved into the blocking closure and is released only after that closure returns.
- If the caller-side execution timeout expires first, the task may continue in the background, but its permit remains held until the blocking operation completes.

This makes the pool a protection mechanism for runtime capacity, not a cancellation mechanism for arbitrary blocking code.

## Architecture Overview

`TimedPermitPool` is a small coordination layer around three Tokio primitives: an owned semaphore permit, `spawn_blocking`, and `tokio::time::timeout`.

```mermaid
flowchart LR
    Caller["Async caller"] --> Pool["TimedPermitPool"]
    Pool --> Acquire["Semaphore permit acquisition"]
    Acquire -->|"capacity available"| Blocking["Tokio blocking task"]
    Acquire -->|"timeout"| Busy["PermitPoolError::Busy"]
    Blocking -->|"returns before timeout"| Value["Successful value"]
    Blocking -->|"timeout"| TimedOut["PermitPoolError::TimedOut"]
    Blocking -->|"join failure"| TaskFailed["PermitPoolError::TaskFailed"]
    Blocking --> Permit["Permit released when closure returns"]
    Pool -->|"closed semaphore"| Closed["PermitPoolError::Closed"]
```

The pool stores an `Arc<Semaphore>` so an owned permit can safely move into the spawned blocking task. The `max` field preserves the configured capacity for diagnostics when a call fails because all slots are busy.

## Core Types and Operations

### Timed Permit Pool

`TimedPermitPool` owns the pool capacity and exposes three relevant operations:

- `new(max: usize) -> TimedPermitPool` creates a pool with `max` semaphore permits.
- `call<T, F>(what, timeout, f) -> Result<T, PermitPoolError>` acquires capacity, runs the blocking closure, and returns either its value or a classified error.
- `PermitPoolError::is_busy() -> bool` identifies the fail-fast capacity case.

The pool itself does not expose a method to cancel a running closure. Once submitted to `spawn_blocking`, the closure is controlled by the blocking operation and by its own implementation.

### Permit Pool Error

`PermitPoolError` explains why a pooled call produced no value:

| Variant | Meaning | Was the closure started? |
| --- | --- | --- |
| `Busy { what, max }` | No permit became available before the acquisition timeout. | No |
| `Closed { what, source }` | The semaphore could not provide a permit because it was closed. | No |
| `TimedOut { what, ms }` | The blocking task did not complete before the execution timeout. | Usually yes; it may still be running. |
| `TaskFailed { what, source }` | Tokio could not successfully join the spawned task. | The task was submitted, but its result was not returned normally. |

`is_busy` returns `true` only for `Busy`. This is useful to distinguish a capacity retry from an operation failure or an operation that may still be consuming a permit.

## Call Lifecycle

Every invocation of `call` has two separate waiting phases. The same `timeout` value is passed to both phases; it is not a single end-to-end deadline shared between them.

```mermaid
sequenceDiagram
    participant C as Caller
    participant P as TimedPermitPool
    participant S as Semaphore
    participant B as Blocking task
    C->>P: call(what, timeout, closure)
    P->>S: acquire_owned with timeout
    alt permit unavailable
        S-->>P: acquisition timeout
        P-->>C: Busy
    else permit acquired
        S-->>P: owned permit
        P->>B: spawn_blocking closure with permit
        alt closure completes in time
            B-->>P: value
            P-->>C: Ok(value)
            Note over B: Permit is dropped after the closure returns
        else execution timeout
            P-->>C: TimedOut
            Note over B: Task may continue and retains the permit
            B-->>S: Permit is released when the task finally returns
        else task join fails
            B-->>P: JoinError
            P-->>C: TaskFailed
        end
    end
```

### Phase One: Capacity Acquisition

The pool calls `acquire_owned` on its semaphore through `tokio::time::timeout`.

- A permit allows the call to proceed.
- An elapsed acquisition timeout produces `Busy` with the operation label and configured maximum.
- A closed semaphore produces `Closed` and preserves Tokio's `AcquireError` as the source.

A `Busy` result means no blocking thread was parked for that call, so retrying does not require cleanup of the failed attempt. The timeout includes time spent waiting for a permit, but it does not reduce the configured semaphore capacity.

### Phase Two: Blocking Execution

After acquisition, the pool submits the closure through `tokio::task::spawn_blocking`. The permit is moved into the closure and held in a local binding. When the closure returns, the binding is dropped and the semaphore slot becomes available.

The task is then wrapped in a second `tokio::time::timeout`:

- A completed task returns `Ok(value)`.
- An elapsed execution timeout returns `TimedOut`.
- A failed join returns `TaskFailed`.

A timeout stops the async caller from waiting, but it does not forcibly stop the blocking closure. Consequently, a timed-out operation can continue to occupy both a blocking worker and a pool permit.

## Capacity and Backpressure

The `max` constructor argument is the upper bound on calls whose blocking closures have acquired permits. It also bounds the number of timed-out calls that can retain permits while their underlying work drains.

A useful capacity model is:

```text
available permits = max - permits held by submitted closures
```

The model includes closures that have exceeded the execution timeout but have not yet returned. This is intentional: allowing those calls to release capacity at the caller timeout would permit more blocking work to accumulate than the configured bound can safely absorb.

If `max` is zero, no call can acquire a permit and every invocation eventually returns `Busy` after its acquisition timeout. The constructor does not reject zero, so callers should choose a positive capacity when the operation is expected to run.

## Timeout Semantics

The timeout parameter has two independent applications:

1. **Permit acquisition timeout**: how long a caller waits for a free slot.
2. **Blocking execution timeout**: how long the caller waits for the submitted task's result.

Because the timer is created separately for each phase, the total wall-clock time observed by the caller can approach two timeout intervals: one while waiting for capacity and another while waiting for execution. A caller that requires a strict end-to-end deadline must enforce an outer deadline as well.

The error records the execution timeout in milliseconds through `Duration::as_millis()`. Very small durations can therefore be represented as `0ms` in the diagnostic text even though the duration was nonzero.

## Error Handling Guidance

Use the error variant to decide whether a retry is safe and what it means:

- **`Busy`**: the closure was not attempted. Apply backoff or let the caller retry later. `is_busy()` is the stable classification helper.
- **`Closed`**: the pool is no longer usable. Preserve the source error for diagnosis rather than treating it as ordinary capacity pressure.
- **`TimedOut`**: the closure may still be running. Avoid immediate retry loops that can create duplicate work or consume additional capacity.
- **`TaskFailed`**: inspect the `JoinError`. The closure may have panicked or the task may otherwise have failed to join normally.

The `what` label is copied into every error variant and should identify the operation in a concise, diagnostic-friendly form. It is not interpreted by the pool.

## Data and Ownership Flow

```mermaid
flowchart TD
    Input["Operation label, timeout, closure"] --> Acquire["Acquire owned permit"]
    Acquire --> Decision{{"Permit acquired?"}}
    Decision -->|"No, elapsed"| Busy["Return Busy"]
    Decision -->|"No, closed"| Closed["Return Closed"]
    Decision -->|"Yes"| Move["Move permit and closure into task"]
    Move --> Execute["Run closure on blocking pool"]
    Execute --> Result{{"Task result before timeout?"}}
    Result -->|"Yes"| Return["Return value"]
    Result -->|"No"| Timeout["Return TimedOut"]
    Result -->|"Join failure"| Failure["Return TaskFailed"]
    Execute --> Release["Drop permit after closure returns"]
```

The important ownership boundary is between `call` and the blocking closure. The async method owns the permit while it is acquiring capacity, then transfers ownership to the blocking task. That transfer is what preserves the capacity bound after an async timeout.

## Integration in the OpenFrame Client

Utils Timed Permit Pool belongs to the utility layer of the OpenFrame client core. It is appropriate for client operations that must call blocking operating-system, filesystem, or third-party APIs without blocking the async runtime.

The surrounding client contains services and platform adapters for execution, installation, updates, permissions, process management, and system inspection. Those higher-level components are responsible for deciding which operations need this protection, choosing a meaningful `what` label, selecting a capacity, and handling each error category. Utils Timed Permit Pool only supplies scheduling, bounded capacity, timeout behavior, and error classification.

At runtime, the module is assembled from the OpenFrame OSS Library's `openframe_agent_lib` client implementation. The repository ecosystem identifies that Cargo artifact as version `0.0.5`; the Rust source shown above is the authoritative implementation for the behavior documented here.

## Operational Considerations

### Choosing a Maximum

Set `max` according to the number of blocking operations the client can safely tolerate concurrently, including operations that may outlive their caller timeout. A high value improves concurrency but weakens protection against slow or stuck dependencies. A low value provides stronger backpressure but increases `Busy` responses under load.

### Choosing a Timeout

The timeout should reflect the normal completion time of the protected dependency while leaving room for transient latency. It should not be treated as a cancellation guarantee. For operations that cannot be interrupted, the timeout is primarily a caller responsiveness limit and a signal to avoid waiting indefinitely.

### Avoiding Duplicate Work

After `TimedOut`, assume the original closure may still be active. Before retrying, verify that the operation is idempotent or use an operation-level deduplication mechanism. A retry does not reclaim the old permit immediately and may itself return `Busy` while the original task drains.

### Observability

Include the operation name in `what` and record the error variant at the caller. In particular, distinguish `Busy` from `TimedOut`: the former indicates backpressure before submission, while the latter indicates work that was submitted but did not finish within the caller's wait window.

## Testing Implications

Tests for consumers of this module should cover both independent timeout phases:

- A saturated pool returns `Busy` without invoking a queued closure.
- A closure that completes promptly returns its value.
- A closure that exceeds the execution timeout returns `TimedOut` and eventually releases its permit.
- A failed Tokio task is surfaced as `TaskFailed` when applicable.
- A closed semaphore is represented as `Closed` when the pool is closed through an owning test setup.
- `PermitPoolError::is_busy()` is true only for `Busy`.

Tests should also account for the fact that a timed-out closure can continue after `call` returns. Synchronization or cleanup must wait for that closure before asserting that capacity has been restored.

## Summary

Utils Timed Permit Pool is a focused concurrency primitive for the OpenFrame client. It protects the async runtime from blocking closures, bounds the number of blocking calls that can remain parked after timeouts, and provides actionable distinctions between capacity pressure, pool closure, execution timeout, and task failure. Its central guarantee is that capacity follows the actual lifetime of the blocking closure rather than the lifetime of the caller's wait.