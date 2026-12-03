# Utils Timed Permit Pool

The Utils Timed Permit Pool module provides a bounded, asynchronous wrapper for blocking operations. It combines Tokio's semaphore, blocking-task execution, and timeouts so a client can limit how many blocking calls may be active or abandoned after timing out.

The module is implemented in the OpenFrame OSS Library and is used at runtime by the OpenFrame client supplied by this repository. Its source is [`timed_permit_pool.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/timed_permit_pool.rs).

## Purpose And Scope

A blocking operation can continue running after its asynchronous caller stops waiting. This is especially important when a timeout cancels the Tokio future but cannot cancel the underlying operating-system or library call. If callers repeatedly start such operations, blocked worker threads can accumulate.

Utils Timed Permit Pool addresses that risk by:

- Limiting the number of calls that may hold a pool permit.
- Running closures with `tokio::task::spawn_blocking` rather than on the async runtime workers.
- Applying a timeout while waiting for a permit.
- Applying a timeout while waiting for the blocking task to finish.
- Keeping the permit inside the blocking closure, so a timed-out call continues to count against capacity until the blocking work actually returns.
- Reporting whether a call was never started, timed out, failed as a task, or encountered a closed pool.

The implementation is a utility rather than a service boundary. It does not own a queue, cancel a running closure, persist state, or retry operations.

## Position In The OpenFrame Client

The module belongs to the `openframe_agent_lib` client artifact in the OpenFrame OSS Library. This repository consumes that Rust artifact at version `v0.0.5` according to the repository ecosystem metadata. The utility is therefore part of the client runtime assembled from the upstream library, rather than a Java service or a Kubernetes-facing component in this repository.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Pool["Timed Permit Pool"]
    Pool --> Semaphore["Tokio Semaphore"]
    Pool --> Blocking["Tokio Blocking Task"]
    Blocking --> Operation["Blocking Closure"]
    Operation --> External["Operating System Or Library"]
```

## Core Types And Operations

### `TimedPermitPool`

`TimedPermitPool` owns the shared permit state and the configured maximum number of call slots.

- `new(max: usize) -> TimedPermitPool` creates a pool with `max` available permits.
- `call<T, F>(what, timeout, f) -> Result<T, PermitPoolError>` waits for capacity and executes a blocking closure under the supplied timeout.
- The pool stores an `Arc<Semaphore>`, allowing an owned permit to move into the spawned blocking task.
- The `max` value is retained so busy errors can explain the configured capacity.

A pool constructed with `max == 0` has no immediately available slots. Calls can consequently return `Busy` after the permit-acquisition timeout unless permits are made available by a different mechanism. This module does not add permits after construction.

### `PermitPoolError`

The source defines four error variants. Although the module tree highlights `TimedPermitPool`, `call`, `is_busy`, and `new`, `PermitPoolError` is the result type that explains failures from `call`.

| Variant | Meaning | Was The Blocking Closure Started? |
| --- | --- | --- |
| `Busy { what, max }` | No permit became available before the acquisition timeout. | No |
| `Closed { what, source }` | The semaphore was closed while acquiring a permit. | No |
| `TimedOut { what, ms }` | A permit was acquired, but the blocking task did not finish before the execution timeout. | Yes |
| `TaskFailed { what, source }` | Tokio could not successfully join the spawned blocking task. | Normally yes, but no value was returned |

The `what` field is caller-provided context used in error messages. It should identify the operation rather than contain sensitive data.

### `is_busy`

`PermitPoolError::is_busy()` returns `true` only for `PermitPoolError::Busy`. It intentionally distinguishes capacity exhaustion from failures after a call has started. A busy result means no blocking thread was parked by this attempt, so retrying does not add another abandoned operation to the pool.

The method returns `false` for `Closed`, `TimedOut`, and `TaskFailed`.

## Architecture And Ownership

The pool uses ownership to couple capacity to the lifetime of the blocking operation:

1. `TimedPermitPool` holds an `Arc<Semaphore>`.
2. `call` acquires an owned permit from a cloned `Arc`.
3. The permit is moved into the closure submitted to `spawn_blocking`.
4. The closure keeps the permit in `_permit` until `f()` returns.
5. Dropping `_permit` releases the semaphore slot.

This design prevents a timed-out caller from immediately returning capacity while its blocking work is still running.

```mermaid
flowchart TD
    Pool["TimedPermitPool"] --> Shared["Arc of Semaphore"]
    Shared --> Permit["Owned Permit"]
    Permit --> Task["spawn_blocking Task"]
    Task --> Guard["Permit Held By Closure"]
    Guard --> Return["Closure Returns"]
    Return --> Release["Permit Dropped And Released"]
```

## Call Lifecycle

The `call` operation has two timed phases that use the same `timeout` value.

### Phase One: Permit Acquisition

The method calls `tokio::time::timeout` around `acquire_owned()`:

- If a permit is acquired in time, execution proceeds.
- If the acquisition timer elapses, the method returns `Busy`.
- If the semaphore is closed, the method returns `Closed` and preserves Tokio's `AcquireError` as `source`.

A `Busy` result is fail-fast with respect to the operation itself: the supplied closure is not moved into or submitted to a blocking task.

### Phase Two: Blocking Execution

After acquiring a permit, the method calls `tokio::task::spawn_blocking` and wraps the join handle in another `tokio::time::timeout`:

- A completed task returns `Ok(value)`.
- An elapsed execution timer returns `TimedOut`.
- A failed join returns `TaskFailed`.

A timeout here does not stop `f`. Tokio stops waiting for the join handle, but the spawned blocking task may continue. The permit remains captured by that task and is released only after `f()` returns and the closure is dropped.

```mermaid
flowchart TD
    Start["Call With Operation And Timeout"] --> Acquire["Wait For Owned Permit"]
    Acquire --> AcquireDecision{{"Permit Available In Time?"}}
    AcquireDecision -->|"No"| Busy["Return Busy"]
    AcquireDecision -->|"Pool Closed"| Closed["Return Closed"]
    AcquireDecision -->|"Yes"| Spawn["Spawn Blocking Closure"]
    Spawn --> Execute["Wait For Task Under Timeout"]
    Execute --> ExecuteDecision{{"Task Finished In Time?"}}
    ExecuteDecision -->|"Yes"| Value["Return Value"]
    ExecuteDecision -->|"Timeout"| TimedOut["Return TimedOut, Task May Continue"]
    ExecuteDecision -->|"Join Failure"| Failed["Return TaskFailed"]
    TimedOut --> Release["Permit Releases When Closure Returns"]
    Value --> Release
```

## Data And Control Flow

The following sequence shows the normal path and the important timeout path. The caller waits for a result, while the blocking closure owns the permit independently of the caller's wait.

```mermaid
sequenceDiagram
    participant Caller as Client Caller
    participant Pool as Timed Permit Pool
    participant Sem as Tokio Semaphore
    participant Runtime as Tokio Runtime
    participant Task as Blocking Task
    Caller->>Pool: call(what, timeout, closure)
    Pool->>Sem: acquire_owned()
    Sem-->>Pool: owned permit
    Pool->>Runtime: spawn_blocking(permit, closure)
    Runtime->>Task: run closure
    Task-->>Runtime: return value
    Runtime-->>Pool: join result
    Pool-->>Caller: Ok(value)
    Note over Task: On execution timeout, the caller receives TimedOut while the task may keep running and retain the permit
```

## Capacity And Timeout Semantics

The effective behavior depends on both pool capacity and the duration of the blocking operation.

| Situation | Immediate Result | Capacity Consequence |
| --- | --- | --- |
| Capacity is available and `f` finishes before `timeout` | `Ok(T)` | Permit is released when the closure finishes. |
| All permits are occupied and no permit frees before `timeout` | `Busy` | This attempt starts no blocking task. Existing tasks retain their permits. |
| A permit is acquired but `f` exceeds `timeout` | `TimedOut` | The timed-out task may remain active, and its permit remains occupied until it returns. |
| The semaphore is closed before acquisition completes | `Closed` | No closure is started. |
| The blocking task cannot be joined | `TaskFailed` | The join result is unavailable; the task's exact runtime state is represented by Tokio's join error. |

The timeout is applied separately to acquisition and execution. Consequently, a call may wait up to one timeout interval for a permit and then wait for up to another timeout interval for the blocking task. The implementation does not enforce one combined deadline across both phases.

## Concurrency Model

The pool limits permits, not necessarily all threads in the process. Only calls made through the same `TimedPermitPool` instance share its semaphore. Separate pool instances have independent limits.

The limit also describes the number of permits held by operations whose blocking work has not returned. This is more conservative than limiting only the number of callers currently awaiting results and is the central protection against repeated timed-out calls consuming blocking-worker capacity.

The closure bounds require both `F` and `T` to be `Send + 'static`, because the closure and its result cross into a Tokio blocking task. The method itself is asynchronous and does not execute `f` on the caller's async task.

## Integration Guidance

Use a pool when a client operation is blocking, potentially slow, and should not be allowed to accumulate without bound. A caller should:

1. Create one pool for the operation family whose concurrency should be bounded.
2. Choose `max` based on the acceptable number of simultaneous blocking calls and possible abandoned calls.
3. Pass a descriptive `what` value for diagnostics.
4. Handle `Busy` separately when an immediate retry is safe and useful.
5. Treat `TimedOut` as an operation that may still be running. Do not assume the underlying call was cancelled.
6. Treat `Closed` and `TaskFailed` as infrastructure or execution failures rather than capacity backpressure.

A simplified usage shape is:

```rust
let pool = TimedPermitPool::new(4);

match pool.call("read device state", timeout, || read_device_state()).await {
    Ok(state) => consume(state),
    Err(error) if error.is_busy() => schedule_retry(),
    Err(error) => report_failure(error),
}
```

The example illustrates the API shape only. The module does not define the caller's retry policy, logging policy, or operation-specific error conversion.

## Failure Handling And Observability

Error messages include the `what` label and, where relevant, the configured maximum or timeout duration. Callers can use the typed variants for structured handling and should preserve the original `AcquireError` or `JoinError` when diagnosing infrastructure problems.

Recommended distinctions for metrics and logs are:

- Capacity rejection: count `Busy` and record the pool limit.
- Semaphore lifecycle failure: count `Closed` and retain the acquisition source.
- Slow or abandoned blocking work: count `TimedOut` and account for the fact that the task may still be running.
- Runtime task failure: count `TaskFailed` and retain the join source.
- Successful completion: record the returned operation result and latency at the caller or service layer.

There is no built-in metric, tracing span, cancellation token, or queue-depth API in this module.

## Design Constraints And Edge Cases

### Blocking Work Cannot Be Force-Cancelled

The timeout controls how long `call` waits. It does not provide cancellation of the closure. Closures should therefore be written so they can finish eventually, and callers should avoid retry storms after `TimedOut`.

### Permit Release Is Deliberately Delayed

The permit is captured by the blocking closure instead of being dropped when `call` returns `TimedOut`. This means a timeout can temporarily reduce available capacity. That behavior is intentional: it reflects the fact that the underlying blocking work is still consuming a worker or external resource.

### Pool Closure Is Not Exposed Directly

`TimedPermitPool` exposes no method that closes its semaphore. A `Closed` error is nevertheless part of the result contract because the underlying semaphore can be closed through its shared Tokio state if another owner or future implementation path performs that action.

### Zero Or Small Limits Need Careful Sizing

A small `max` provides strong protection against resource exhaustion but increases `Busy` responses. A larger `max` improves throughput but permits more blocking tasks to remain parked after timeouts. The correct value depends on the operation's external resource limits and the host's available worker capacity.

## Testing Considerations

The source includes a colocated test module at `timed_permit_pool_tests.rs`. Tests for this utility should verify at least:

- Successful execution returns the closure's value.
- A saturated pool returns `Busy` without invoking the new closure.
- A slow closure returns `TimedOut` while eventually releasing its permit.
- A closed semaphore produces `Closed` when that state is reachable through the test setup.
- A failed blocking task is mapped to `TaskFailed` when a join failure can be induced.
- `is_busy()` is true only for the `Busy` variant.

Tests involving timeouts should use short, controlled synchronization primitives rather than relying only on wall-clock sleeps. In particular, a test should distinguish the caller receiving `TimedOut` from the blocking closure actually finishing.

## Dependency Summary

The module has a narrow runtime dependency surface:

- `std::sync::Arc` shares semaphore ownership with the spawned closure.
- `std::time::Duration` defines acquisition and execution limits.
- `thiserror::Error` derives display and source behavior for `PermitPoolError`.
- `tokio::sync::Semaphore` provides bounded permits.
- `tokio::time::timeout` bounds waiting in both phases.
- `tokio::task::spawn_blocking` moves blocking work away from async runtime workers.

```mermaid
flowchart LR
    Standard["Rust Standard Library"] --> Pool["Utils Timed Permit Pool"]
    ErrorLib["thiserror"] --> Pool
    TokioSync["Tokio Semaphore"] --> Pool
    TokioTask["Tokio spawn_blocking"] --> Pool
    TokioTime["Tokio timeout"] --> Pool
    Pool --> Client["OpenFrame Client Runtime"]
```

## Source And Ownership

Utils Timed Permit Pool is assembled from the OpenFrame OSS Library's `openframe_agent_lib` artifact and executed by the OpenFrame client in this repository. For implementation details, consult the verified upstream source file: [`clients/openframe-client/src/utils/timed_permit_pool.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/timed_permit_pool.rs).
