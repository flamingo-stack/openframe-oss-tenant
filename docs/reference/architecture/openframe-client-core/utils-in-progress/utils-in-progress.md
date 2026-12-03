# Utils In Progress

The Utils In Progress module provides a small, thread-safe operation-tracking primitive for the OpenFrame client. It counts active operations, exposes a read-only view for status checks, and uses an RAII guard to decrement the count automatically when an operation finishes.

The module is implemented in the OpenFrame OSS Library and consumed by this repository through the `openframe_agent_lib` client artifact. See the verified [Utils In Progress source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/in_progress.rs) for the implementation.

## Purpose And Scope

Utils In Progress is intended for coordination scenarios where one part of the client starts work and another part needs to determine whether any work remains active. Its public API separates responsibilities into three types:

- `InProgress` owns the shared counter and starts tracked operations.
- `InProgressView` provides a cloneable, read-only status handle.
- `InProgressGuard` represents one active operation and ends that operation when dropped.

The module reports only whether the counter is zero or nonzero. It does not identify individual operations, expose the count, or retain operation metadata.

## Architecture Overview

```mermaid
flowchart LR
    Owner["InProgress owner"] -->|"begin()"| Guard["InProgressGuard"]
    Owner -->|"view()"| View["InProgressView"]
    Owner --> Counter["Shared AtomicUsize"]
    Guard -->|"drop() decrements"| Counter
    View -->|"is_active() reads"| Counter
```

All three handles reference the same `AtomicUsize` through `Arc`. Cloning a view or guard reference shares the counter rather than creating a separate tracking state.

## Core Components

### In Progress

`InProgress` is the primary coordinator. It derives `Clone` and `Default`, so callers can create a new tracker without configuration and pass cloned ownership into cooperating components.

Its methods are:

- `begin()` increments the shared counter and returns an `InProgressGuard` for the newly started operation.
- `view()` returns an `InProgressView` that can observe the same counter without starting or ending work.

The type itself does not provide a direct `count()` method. Callers use guards to manage lifecycle and views to ask whether activity exists.

### In Progress View

`InProgressView` is a cloneable observation handle. Its `is_active()` method loads the shared counter and returns `true` when the value is greater than zero.

A view can outlive the `InProgress` value that created it because it owns an `Arc` reference to the counter. It cannot change the counter and cannot accidentally mark work as complete.

### In Progress Guard

`InProgressGuard` represents one active operation. It is marked with `#[must_use]` and documents that the operation ends as soon as the guard is dropped. This helps prevent callers from discarding the return value of `begin()` immediately.

When the guard is dropped, its `Drop` implementation decrements the shared counter. Rust drops the guard during ordinary scope exit and during stack unwinding, so tracked work is also released when a panic unwinds through the guard's scope.

## Operation Lifecycle

A normal tracked operation follows this sequence:

```mermaid
sequenceDiagram
    participant Caller
    participant Tracker as InProgress
    participant Counter as AtomicUsize
    participant Guard as InProgressGuard
    participant Observer as InProgressView
    Caller->>Tracker: begin()
    Tracker->>Counter: fetch_add(1)
    Tracker-->>Caller: return guard
    Caller->>Observer: is_active()
    Observer->>Counter: load()
    Counter-->>Observer: value greater than zero
    Observer-->>Caller: true
    Caller->>Guard: scope ends or guard is dropped
    Guard->>Counter: fetch_sub(1)
```

The important lifecycle rule is that the guard must remain alive for the duration of the operation. Dropping it marks that operation as finished, even if the underlying work has not actually completed.

## Concurrency And Memory Ordering

The counter is an `AtomicUsize` wrapped in `Arc`, which allows multiple threads or asynchronous tasks to share the same tracking state without a mutex. The implementation uses sequentially consistent ordering for all three atomic operations:

- `begin()` uses `fetch_add(1, Ordering::SeqCst)`.
- `is_active()` uses `load(Ordering::SeqCst)`.
- Guard cleanup uses `fetch_sub(1, Ordering::SeqCst)`.

Sequential consistency provides a single globally ordered view of these counter operations. The module uses the atomic value only as a lifecycle signal; it does not synchronize or protect the data belonging to the tracked operation.

## Typical Usage Pattern

The intended usage is to create a tracker, obtain a status view, and bind a guard to the operation's scope:

```rust
use openframe_agent_lib::utils::in_progress::InProgress;

let tracker = InProgress::default();
let status = tracker.view();

{
    let _operation = tracker.begin();
    assert!(status.is_active());
    // Perform the operation while the guard remains in scope.
}

assert!(!status.is_active());
```

The binding should normally use a descriptive name or an underscore-prefixed name so the guard remains alive until the intended scope ends. Explicitly calling `drop` can end the tracked operation earlier when that is required.

## Nested And Concurrent Operations

Each call to `begin()` contributes one to the shared counter. This supports nested or concurrent work:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> ActiveOne: begin operation A
    ActiveOne --> ActiveMany: begin operation B
    ActiveMany --> ActiveOne: drop one guard
    ActiveOne --> Idle: drop final guard
    Idle --> [*]
```

The observable behavior is:

- No live guards: `is_active()` returns `false`.
- One or more live guards: `is_active()` returns `true`.
- Dropping one of several guards keeps the tracker active.
- Dropping the final guard returns the tracker to inactive status.

## Ownership And Lifetime Model

```mermaid
flowchart TD
    Tracker["InProgress"] --> Shared["Arc<AtomicUsize>"]
    View["InProgressView"] --> Shared
    Guard["InProgressGuard"] --> Shared
    Shared --> State["Active operation count"]
```

The `Arc` keeps the atomic counter allocated as long as any tracker, view, or guard still references it. This means a view can be retained for monitoring and a guard can safely perform cleanup even when the original tracker has been moved or dropped.

The counter is not persisted. Restarting the process or constructing a new `InProgress` value starts a new tracking domain with a zero count.

## Integration Considerations

Utils In Progress is a low-level utility rather than a service boundary. It has no network endpoints, configuration files, persistence layer, logging integration, or external message subjects. Higher-level client services can use it to coordinate shutdown, updates, cleanup, or other operations that need a lightweight active-state signal.

When integrating it:

1. Create one tracker for the lifecycle or coordination domain being monitored.
2. Create and retain a view wherever status checks are needed.
3. Call `begin()` immediately before the operation starts.
4. Keep the returned guard alive until the operation is complete.
5. Avoid using `is_active()` as proof that a specific operation exists, because the view exposes only aggregate activity.

## Failure And Safety Characteristics

The guard-based design reduces the risk of counter leaks on ordinary early returns and panic unwinding. However, correctness still depends on pairing every `begin()` call with a live guard. If a guard is intentionally or accidentally dropped too early, the module will report the operation as inactive before the work finishes.

The implementation assumes guards are dropped in a balanced way. It does not validate ownership identities or prevent a caller from arranging unusual drop behavior. The module should therefore be used as a scoped lifecycle signal, not as an audited accounting system.

## API Summary

| Component | Operation | Behavior |
|---|---|---|
| `InProgress` | `begin()` | Atomically increments the active-operation counter and returns a guard. |
| `InProgress` | `view()` | Returns a cloneable read-only view over the same counter. |
| `InProgressView` | `is_active()` | Returns `true` when at least one operation is active. |
| `InProgressGuard` | `Drop` | Atomically decrements the counter when the guard is released. |

## Relationship To The OpenFrame Client

The module belongs to the Rust client utility layer of the `openframe_agent_lib` artifact. It is designed to be composed by client services rather than invoked as a standalone feature. Its narrow contract makes it suitable for shared lifecycle state across service objects, listeners, update flows, and other client subsystems that need to observe whether work is in progress.

Because the provided implementation contains no domain-specific operation names, callers define the meaning of “in progress” by choosing the scope in which they create and retain each guard.
