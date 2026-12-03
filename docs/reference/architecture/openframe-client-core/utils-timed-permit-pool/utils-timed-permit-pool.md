# Utils Timed Permit Pool

## Overview

The Utils Timed Permit Pool module provides a bounded, asynchronous wrapper for running blocking work without blocking the Tokio runtime. It combines a Tokio semaphore with `spawn_blocking` and two timeout stages:

1. A caller waits for an available permit for at most the configured timeout.
2. After a permit is acquired, the blocking closure runs for at most the same timeout from the caller's perspective.

The permit is moved into the blocking closure and remains held until that closure actually returns. This is the module's key safety property: a blocking operation that outlives its async timeout can leave a worker thread parked, but it cannot consume an unbounded number of pool slots.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact, pinned by this repository to version `v0.0.5`. The source is maintained in the library repository at [timed_permit_pool.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/timed_permit_pool.rs).

## Purpose And Scope

A blocking operation cannot be cancelled safely merely because its async wrapper timed out. The operation may continue on a blocking thread after the caller receives a timeout. `TimedPermitPool` addresses that reality by limiting the number of such operations that may be active or abandoned at once.

The module is intentionally small and focused. It does not provide:

- Cancellation of the blocking closure.
- A queue with unbounded backlog.
- Retry scheduling or backoff.
- Persistence of calls or results.
- Work-specific interpretation of returned values.

Callers supply a descriptive operation name, a timeout, and a `Send + 'static` closure. The module returns either the closure's value or a typed `PermitPoolError` describing why no value was produced.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Async Caller"] --> Pool["TimedPermitPool"]
    Pool --> Semaphore["Tokio Semaphore"]
    Semaphore --> Permit["Owned Permit"]
    Permit --> Blocking["spawn_blocking Closure"]
    Blocking --> Result["Value or Task Failure"]
    Pool --> Error["PermitPoolError"]
```

`TimedPermitPool` owns an `Arc<Semaphore>` and the configured maximum number of permits. Each successful call obtains an owned permit, transfers it into the blocking task, and releases it when the closure finishes or the task is dropped after completion. The `Arc` allows the owned permit to move safely into the blocking task.

## Core Components

### TimedPermitPool

`TimedPermitPool` is the pool handle exposed to callers. Its state consists of:

- `permits`: an `Arc<tokio::sync::Semaphore>` that tracks available call slots.
- `max`: the configured pool capacity, retained for diagnostic error messages.

The type does not store a work queue. Capacity is enforced by permit acquisition, and callers that cannot acquire a permit before the timeout receive `PermitPoolError::Busy`.

### new

`TimedPermitPool::new(max)` creates a pool with `max` available permits.

The `max` value represents the maximum number of blocking calls whose permits can be held simultaneously. It is also included in the busy error so operators can understand the configured capacity.

A zero-sized pool can never issue a call because no permit is available. In that configuration, every call eventually reports `Busy` after its permit-acquisition timeout.

### call

`TimedPermitPool::call(what, timeout, f)` executes one blocking closure under pool and timeout controls.

Its generic constraints require both the closure and its result to be transferable to a blocking Tokio task:

- `F: FnOnce() -> T + Send + 'static`
- `T: Send + 'static`

The `what` label is copied into errors and should identify the operation in logs or diagnostics. The same `timeout` value is used for permit acquisition and for the blocking task's async wait.

### is_busy

`PermitPoolError::is_busy()` returns `true` only for `PermitPoolError::Busy`. It provides a lightweight way for callers to distinguish capacity pressure from an operation that was actually issued and later timed out or failed.

A busy result means no blocking call was issued. Retrying does not add another parked blocking thread, although callers should still apply an appropriate retry policy to avoid creating excessive contention.

## Error Model

`PermitPoolError` is the result contract for calls that do not return a value.

| Variant | Meaning | Was The Closure Issued? |
| --- | --- | --- |
| `Busy { what, max }` | No permit became available before the acquisition timeout. | No |
| `Closed { what, source }` | The semaphore was closed while acquiring a permit. | No |
| `TimedOut { what, ms }` | A permit was acquired, but the blocking task did not complete before the execution timeout. | Yes |
| `TaskFailed { what, source }` | Tokio could not join the spawned blocking task successfully. | It was submitted |

`Busy` is the only error recognized by `is_busy()`. `Closed`, `TimedOut`, and `TaskFailed` should be treated as execution or lifecycle failures rather than simple capacity rejection.

## Call Processing Flow

```mermaid
flowchart TD
    Start["Call Requested"] --> Acquire["Wait For Owned Permit"]
    Acquire --> AcquireTimeout{{"Permit Available Before Timeout?"}}
    AcquireTimeout -->|"No"| Busy["Return Busy"]
    AcquireTimeout -->|"Semaphore Closed"| Closed["Return Closed"]
    AcquireTimeout -->|"Yes"| Spawn["Spawn Blocking Task"]
    Spawn --> ExecuteTimeout{{"Task Completes Before Timeout?"}}
    ExecuteTimeout -->|"No"| TimedOut["Return Timed Out"]
    ExecuteTimeout -->|"Join Failure"| Failed["Return Task Failed"]
    ExecuteTimeout -->|"Yes"| Success["Return Closure Value"]
    Spawn --> Held["Permit Held Inside Closure"]
    Held --> Release["Release Permit When Closure Returns"]
```

The two timeout stages have different operational meanings:

1. **Acquisition timeout:** the pool is saturated. No work has started, so a caller may classify the result as a capacity-related retry.
2. **Execution timeout:** work started, but the async caller stopped waiting. The blocking closure may still be running, and its permit remains occupied until the closure returns.

## Permit Ownership And Timeout Semantics

The implementation acquires an owned permit before spawning the blocking task. The permit is moved into the closure and bound to a local variable inside it. That local binding keeps the permit alive for the entire lifetime of the blocking operation.

This behavior is important because `tokio::time::timeout` does not forcibly terminate a blocking thread. When the execution timeout expires:

- `call` returns `PermitPoolError::TimedOut` to its async caller.
- The blocking closure may continue running in the Tokio blocking pool.
- The permit remains held by that closure.
- A later call cannot use that slot until the original closure returns and releases the permit.

The pool therefore bounds the number of timed-out operations that can remain parked. The bound is not a bound on elapsed time: a closure that never returns can retain its permit indefinitely.

## Detailed Data Flow

```mermaid
sequenceDiagram
    participant Caller as Async Caller
    participant Pool as TimedPermitPool
    participant Sem as Tokio Semaphore
    participant Task as Blocking Task

    Caller->>Pool: call(what, timeout, closure)
    Pool->>Sem: acquire_owned()
    alt permit unavailable before timeout
        Sem-->>Pool: acquisition timeout
        Pool-->>Caller: Busy
    else semaphore closed
        Sem-->>Pool: AcquireError
        Pool-->>Caller: Closed
    else permit acquired
        Sem-->>Pool: Owned permit
        Pool->>Task: spawn_blocking(permit, closure)
        alt closure completes in time
            Task-->>Pool: value
            Note over Task: permit is released when the closure returns
            Pool-->>Caller: value
        else async execution timeout
            Pool-->>Caller: TimedOut
            Note over Task: closure may continue while retaining the permit
        else join failure
            Task-->>Pool: JoinError
            Pool-->>Caller: TaskFailed
        end
    end
```

## Capacity And Concurrency Behavior

For a pool created with capacity `N`:

- Up to `N` calls can hold permits at the same time.
- Calls beyond that capacity wait for a permit instead of immediately spawning more blocking work.
- A waiting call that reaches its acquisition timeout returns `Busy` and does not create a blocking task.
- A call that times out during execution still occupies a slot until its closure returns.
- Multiple `TimedPermitPool` instances do not share capacity unless they are deliberately built around shared state outside this module.

The pool controls admission to this particular class of work. It does not change Tokio's global blocking-thread configuration and does not guarantee that the underlying operation itself is fast or cancellable.

## Integration Guidance

### Choosing The Capacity

Set the capacity according to the resource being protected and the expected cost of abandoned calls. A larger value permits more concurrent blocking work but also permits more blocking threads to remain occupied after timeouts. A smaller value provides stronger protection but produces `Busy` errors sooner under load.

### Choosing The Timeout

The timeout should cover both waiting for capacity and waiting for completion because the implementation uses the same duration for both stages. If callers need separate admission and execution budgets, they must compose that policy outside the module or use separate pool instances and timing logic.

### Handling Results

Recommended handling distinguishes the error categories:

- Treat `Busy` as a capacity signal and apply bounded retry, backoff, or deferral.
- Treat `TimedOut` as an issued operation whose side effects may still occur.
- Log or surface `Closed` as a pool lifecycle problem.
- Investigate `TaskFailed` as a task execution or runtime failure.

Do not assume that `TimedOut` means the blocking operation was rolled back. The closure can continue after `call` returns.

## Example Usage Pattern

```rust
use std::time::Duration;

let pool = TimedPermitPool::new(4);

let result = pool
    .call("read system inventory", Duration::from_secs(5), || {
        read_inventory_from_system()
    })
    .await;

match result {
    Ok(inventory) => use_inventory(inventory),
    Err(error) if error.is_busy() => schedule_bounded_retry(error),
    Err(error) => report_operation_failure(error),
}
```

The example illustrates the intended control flow. The actual blocking operation and result handling belong to the calling service; `TimedPermitPool` only governs admission, execution waiting, and error classification.

## Relationship To The OpenFrame Client

The module is part of the OpenFrame client utility layer in the OpenFrame OSS Library. The client contains many services that perform platform, process, installation, update, and package-management work. This utility is a reusable concurrency boundary for any of those services that must invoke blocking code from asynchronous execution.

No direct dependency on the sibling utility modules is shown in the supplied implementation. In particular, this module does not itself implement filesystem access, process execution, logging, retries, or service management. Those concerns remain with their respective client components, which may use this pool when their own code needs bounded blocking execution.

## Operational Considerations

- **Timeouts do not cancel blocking work.** Design closures to finish eventually whenever possible.
- **Permit retention is intentional.** It prevents timed-out calls from allowing unlimited replacement work.
- **Operation labels are diagnostic data.** Use stable, meaningful `what` values because they appear in every error variant.
- **Pool closure is represented defensively.** The current type owns the semaphore and does not expose a close operation, but `Closed` remains part of the semaphore acquisition contract and protects the API if ownership or lifecycle behavior changes.
- **The pool is not a general async limiter.** It is specifically designed for blocking closures executed through `spawn_blocking`.

## Testing Considerations

The source declares a dedicated test module in `timed_permit_pool_tests.rs`. Tests for this module should verify at least:

1. A successful closure returns its value and frees capacity.
2. Saturation produces `Busy` without issuing another closure.
3. An execution timeout produces `TimedOut` while the original closure can continue.
4. A permit remains unavailable until a timed-out closure actually returns.
5. A task join failure is mapped to `TaskFailed` when the runtime reports one.
6. Error messages include the supplied operation label and relevant timeout or capacity values.

## Summary

Utils Timed Permit Pool is a small but important concurrency guard. It runs blocking closures outside the Tokio runtime, limits admission with an owned semaphore permit, applies a bounded wait for both capacity and completion, and explicitly models the difference between work that was never started and work that started but outlived its async timeout. Its permit ownership strategy ensures that abandoned blocking calls remain bounded by pool capacity rather than being replaced without limit.
