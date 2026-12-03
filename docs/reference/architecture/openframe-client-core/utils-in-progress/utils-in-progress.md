# Utils In Progress

## Overview

The Utils In Progress module provides a small, thread-safe operation-tracking primitive for the OpenFrame client. It represents in-flight work with a shared atomic counter and exposes a read-only view that reports whether at least one operation is active.

The module is implemented in the `openframe_agent_lib` artifact from the OpenFrame OSS Library and is used at runtime by the OpenFrame client assembled by this repository. Its implementation is deliberately narrow: it does not identify operations, store metadata, or provide progress percentages. It answers one question: whether tracked work is currently in progress.

Source implementation: [OpenFrame OSS Library `in_progress.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/in_progress.rs)

## Responsibilities

The module has three public operations:

| Operation | Purpose |
| --- | --- |
| `begin` | Atomically increments the shared operation count and returns a guard for that operation. |
| `view` | Creates a read-only view over the same shared count. |
| `is_active` | Returns `true` when the shared count is greater than zero. |

The operation lifecycle is RAII-based. A caller starts tracking by retaining the guard returned by `begin`; dropping that guard decrements the count. This also makes cleanup occur during unwinding when a tracked operation panics.

## Architecture Overview

`InProgress` owns the shared state. Both `InProgressView` and `InProgressGuard` hold an `Arc` pointing to the same `AtomicUsize`, so the owner, observers, and operation guards can be moved or cloned independently while retaining a common counter.

```mermaid
flowchart LR
    Owner["InProgress owner"] --> Counter["Shared AtomicUsize"]
    Owner -->|"view()"| View["InProgressView"]
    Owner -->|"begin()"| Guard["InProgressGuard"]
    View -->|"is_active()"| Counter
    Guard -->|"drop() decrements"| Counter
```

### Shared State

The internal state is an `Arc<AtomicUsize>`:

- `Arc` allows the owner, views, and guards to share the counter safely across ownership boundaries.
- `AtomicUsize` stores the number of active guards.
- `Ordering::SeqCst` is used for increments, reads, and decrements, providing a single sequentially consistent ordering for these operations.
- `InProgress` derives `Default`, producing a new counter initialized to zero.

The counter is intentionally private. Consumers interact through the lifecycle methods instead of directly manipulating the count.

## Component Interaction

The three types have distinct roles:

| Type | Role | State Access |
| --- | --- | --- |
| `InProgress` | Counter owner and factory for guards and views. | Can increment by starting an operation and can create views. |
| `InProgressGuard` | Lifetime token for one active operation. | Decrements the counter when dropped. |
| `InProgressView` | Observation handle for status checks. | Reads whether the counter is above zero. |

A view does not affect the counter. A guard does not expose the counter directly. This separation prevents status observers from accidentally ending or starting work.

```mermaid
sequenceDiagram
    participant Caller
    participant Tracker as InProgress
    participant Counter as AtomicUsize
    participant Observer as InProgressView
    participant Token as InProgressGuard
    Caller->>Tracker: begin()
    Tracker->>Counter: fetch_add(1)
    Tracker-->>Caller: return guard
    Caller->>Observer: is_active()
    Observer->>Counter: load()
    Counter-->>Observer: count greater than zero
    Observer-->>Caller: true
    Caller->>Token: drop guard
    Token->>Counter: fetch_sub(1)
```

## Operation Lifecycle

### Starting Work

Calling `begin` performs an atomic increment before returning an `InProgressGuard`. The returned guard represents exactly one increment made by that call.

```rust
let tracker = InProgress::default();
let view = tracker.view();
let operation = tracker.begin();

assert!(view.is_active());
```

The guard must remain alive for the duration of the operation. If it is assigned to a temporary or otherwise dropped immediately, the operation is considered complete immediately from the tracker’s perspective.

### Observing Work

Calling `view` clones the shared reference and creates an `InProgressView`. Calling `is_active` loads the current counter and returns whether it is greater than zero.

The result is aggregate state rather than ownership state. If several guards exist, dropping one guard keeps `is_active` true until the final guard is dropped.

### Completing Work

`InProgressGuard` implements `Drop`. Dropping a guard atomically decrements the shared counter. Completion therefore happens automatically when the guard leaves scope, including normal return paths and panic unwinding.

```rust
{
    let _operation = tracker.begin();
    assert!(view.is_active());
}

assert!(!view.is_active());
```

The guard is marked `must_use` with a message explaining that the operation ends as soon as the guard is dropped. This helps catch code that starts tracking without retaining the lifetime token.

## State And Concurrency Model

The counter transitions according to guard ownership:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Active: begin increments count
    Active --> Active: another begin increments count
    Active --> Active: one guard drops and count remains above zero
    Active --> Idle: final guard drops
    Idle --> [*]
```

The important invariants are:

1. Each successful `begin` adds one active operation.
2. Each corresponding guard drop removes one active operation.
3. `is_active` is true exactly when the observed counter is greater than zero.
4. Cloning `InProgress`, `InProgressView`, or the internal shared reference does not itself change the active-operation count.
5. The tracker can be shared between concurrent producers and observers without requiring a mutex around the counter.

Because the status check is a point-in-time atomic read, a concurrent operation may begin or end immediately before or after `is_active` reads the counter. Consumers should use the result as a current activity signal, not as a reservation or synchronization barrier.

## API Reference

### `InProgress::begin`

- **Input:** no arguments.
- **Effect:** atomically increments the shared count.
- **Output:** an `InProgressGuard` tied to the increment.
- **Completion behavior:** the guard decrements the count when dropped.

### `InProgress::view`

- **Input:** no arguments.
- **Effect:** clones the shared counter reference.
- **Output:** an `InProgressView`.
- **Counter effect:** none.

### `InProgressView::is_active`

- **Input:** no arguments.
- **Effect:** atomically loads the shared count.
- **Output:** `true` when the count is greater than zero, otherwise `false`.
- **Counter effect:** none.

### `InProgressGuard`

`InProgressGuard` is a lifetime token rather than a manually controlled result object. Its `Drop` implementation owns the completion action. It should be stored in the scope that owns the operation so that its lifetime matches the work being tracked.

## Integration With the OpenFrame Client

The module sits in the client’s utility layer and can support higher-level client services that need a lightweight busy signal. It is complementary to, rather than a replacement for, the client’s service and execution modules:

- Execution or service code owns the actual work.
- The utility creates a guard at the beginning of that work.
- UI, lifecycle, health, or coordination code retains an `InProgressView` and checks `is_active`.
- Scope exit releases the guard and makes the aggregate status inactive when no other tracked work remains.

The module does not publish messages, persist state, perform retries, or coordinate cancellation. Those responsibilities remain with the surrounding client services and listener components.

## Usage Pattern

A typical integration keeps the tracker with the component that coordinates work and passes a view to code that only needs to observe status:

```rust
#[derive(Clone)]
struct OperationState {
    tracker: InProgress,
    status: InProgressView,
}

impl OperationState {
    fn new() -> Self {
        let tracker = InProgress::default();
        let status = tracker.view();
        Self { tracker, status }
    }

    fn run_operation(&self) {
        let _guard = self.tracker.begin();
        // Perform the operation while _guard remains in scope.
    }

    fn busy(&self) -> bool {
        self.status.is_active()
    }
}
```

This pattern keeps mutation and observation separate while allowing both to use the same shared state. The example represents the module’s ownership model; the surrounding client determines how operations are scheduled and reported.

## Failure And Cleanup Considerations

The guard-based design provides automatic cleanup for ordinary scope exit and panic unwinding. Maintainers should still ensure that every `begin` call returns a guard whose lifetime covers the intended operation. In particular:

- Do not discard the guard before the work starts.
- Do not move the guard into a shorter-lived scope than the operation it represents.
- Do not treat a cloned `InProgress` or `InProgressView` as an active operation; only a guard increments the count.
- Do not use `is_active` as proof that a specific operation is still running, because it reports only aggregate activity.

## Dependency And Ownership

The implementation belongs to the OpenFrame OSS Library source tree and is consumed through the `openframe_agent_lib` artifact by the OpenFrame client. In this repository’s ecosystem, the library dependency is pinned to version `v0.0.5` for the Cargo artifact. The module has no network, filesystem, database, or platform-specific dependency of its own; its behavior is based on Rust standard-library synchronization primitives.

## Summary

Utils In Progress is a compact RAII activity tracker:

- `begin` starts one tracked operation.
- `view` creates an observation handle.
- `is_active` reports whether any tracked operation remains.
- Dropping the guard ends its operation automatically.
- `Arc<AtomicUsize>` enables shared, thread-safe aggregate state without a mutex.

Its value is predictable lifetime management for client work that needs a simple, concurrency-safe busy indicator.