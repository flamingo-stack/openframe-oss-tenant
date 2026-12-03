# Utils Latch

The Utils Latch module provides a small, thread-safe, one-way synchronization primitive for the OpenFrame client. It stores a shared boolean state in an atomic value, allows the owning handle to set that state, and exposes read-only views for components that only need to observe it.

The module is part of the `openframe_agent_lib` client artifact supplied by OpenFrame OSS Library and used by this repository's OpenFrame client. The tenant consumes that Rust artifact at version `v0.0.5`. The implementation source is [`latch.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/latch.rs).

## Purpose and Scope

Utils Latch is appropriate when several client tasks need to observe a single event such as completion, shutdown, readiness, or cancellation, while only the owner of the latch should publish that event.

Its behavior is intentionally narrow:

- The initial state is unset.
- `set` changes the state from unset to set.
- `is_set` reads the current state.
- `view` creates an observation-only handle backed by the same atomic value.
- There is no clear, reset, or toggle operation.

The latch is therefore a monotonic signal rather than a reusable event, condition variable, queue, or counter.

## Architecture Overview

Utils Latch has two public types and one shared state cell. `Latch` owns the capability to set the state, while `LatchView` exposes only observation.

```mermaid
flowchart LR
    Owner["Latch owner"] -->|"set()"| Shared["Shared AtomicBool"]
    Owner -->|"view()"| Observer["LatchView"]
    Observer -->|"is_set()"| Shared
    Owner -->|"is_set()"| Shared
```

The shared state is held in `Arc<AtomicBool>`. Cloning either handle preserves access to the same atomic boolean rather than creating an independent latch.

## Core Types and Operations

### Latch

`Latch` is the mutable control handle:

- `Latch::default()` creates an unset latch.
- `Latch::set()` publishes the set state.
- `Latch::is_set()` reads the state from the control handle.
- `Latch::view()` creates a `LatchView` that shares the same state.
- `Clone` duplicates access to the same state.

The type is a tuple struct containing `Arc<AtomicBool>`. The `Arc` provides shared ownership across tasks or threads, and `AtomicBool` avoids a mutex for this single-bit state.

### LatchView

`LatchView` is an observation handle:

- `LatchView::is_set()` reads the shared state.
- `Clone` allows the observation capability to be passed to multiple consumers.
- It does not expose `set`, so consumers receiving only a view cannot publish the signal through this API.

This separation makes the intended ownership boundary explicit: a producer receives a `Latch`, and observers receive `LatchView` values.

### `set`

`Latch::set()` executes an atomic store of `true` using `Ordering::SeqCst`.

```rust
let latch = Latch::default();
assert!(!latch.is_set());
latch.set();
assert!(latch.is_set());
```

Calling `set` more than once is safe and leaves the state set. Because the implementation stores only `true`, the operation is idempotent.

### `is_set`

Both `Latch::is_set()` and `LatchView::is_set()` execute an atomic load using `Ordering::SeqCst`. They return a point-in-time snapshot of the shared state.

A read does not wait for the state to change. Code that needs to wait must provide its own polling, notification, or task coordination around the latch.

### `view`

`Latch::view()` clones the internal `Arc` and wraps it in a `LatchView`.

```rust
let latch = Latch::default();
let view = latch.view();

assert!(!view.is_set());
latch.set();
assert!(view.is_set());
```

The example demonstrates the central invariant: a view created before `set` observes the later update because both handles refer to the same atomic value.

## State Model

The state transition is one-way. There is no transition back to `Unset` in this module.

```mermaid
stateDiagram-v2
    [*] --> Unset
    Unset --> Set : Latch.set
    Set --> Set : Repeated set
    Set --> [*]
```

The state machine has these properties:

| State | Meaning | `is_set()` result |
| --- | --- | --- |
| Unset | No producer has published the signal | `false` |
| Set | The producer has published the signal | `true` |

## Data Flow and Concurrency

The following sequence shows how a producer and an observer interact. The observer can retain its view independently of the original control handle because the `Arc` keeps the atomic state alive.

```mermaid
sequenceDiagram
    participant P as Producer
    participant L as Latch
    participant A as Shared AtomicBool
    participant O as Observer
    P->>L: Create default latch
    L->>A: Initialize false
    P->>L: Create view
    L-->>O: Return LatchView sharing A
    O->>A: is_set() loads false
    P->>L: set()
    L->>A: Store true with SeqCst
    O->>A: is_set() loads true
```

`Ordering::SeqCst` gives the strongest standard ordering for these atomic operations. In practical terms for this module, a successful `set` is published through the shared atomic cell, and subsequent loads use the same sequentially consistent ordering domain. The latch communicates one boolean fact; it does not itself transfer ownership of other data or guarantee that unrelated application state is fully initialized.

## Component Interaction

Utils Latch is a low-level utility and does not directly perform network, filesystem, service, or process operations. Higher-level OpenFrame client components can use it as a shared stop or completion signal.

```mermaid
flowchart TD
    Producer["Lifecycle or worker producer"] -->|"owns Latch"| Control["Latch"]
    Control -->|"set()"| Signal["Atomic boolean signal"]
    Control -->|"view()"| WorkerA["Worker observer A"]
    Control -->|"view()"| WorkerB["Worker observer B"]
    WorkerA -->|"is_set()"| Signal
    WorkerB -->|"is_set()"| Signal
```

The module does not define which client subsystem should create the latch or how frequently observers should check it. That policy belongs to the consuming component, such as a service run loop, listener, updater, or shutdown coordinator.

## Typical Process Flow

A consumer commonly follows this pattern:

1. Create one `Latch` at the boundary of a coordinated operation.
2. Create one or more `LatchView` values for worker or observer tasks.
3. Let observers perform their normal work while `is_set()` is false.
4. Have the owner call `set()` when the operation should be considered stopped, complete, or signaled.
5. Let observers notice the set state and finish their own cleanup.

```mermaid
flowchart TD
    Start["Create Latch"] --> Views["Distribute LatchView values"]
    Views --> Check{{"Latch set?"}}
    Check -->|"No"| Work["Continue observer work"]
    Work --> Check
    Check -->|"Yes"| Cleanup["Stop or complete observer work"]
    Signal["Owner calls set()"] --> Check
```

This is a polling-oriented process description. Utils Latch has no built-in notification mechanism, so an observer must arrange its own scheduling and interruption behavior.

## API Summary

| Type or function | Role | State effect |
| --- | --- | --- |
| `Latch` | Shared control handle | Owns access to the shared state and can set it |
| `Latch::default()` | Constructor through `Default` | Creates `false` |
| `Latch::set()` | Publish the signal | Stores `true` |
| `Latch::is_set()` | Read through the control handle | No mutation |
| `Latch::view()` | Derive an observer handle | Shares the same atomic state |
| `LatchView` | Read-only observation handle | Cannot mutate through the exposed API |
| `LatchView::is_set()` | Read through an observer handle | No mutation |

## Design Characteristics

### Shared Ownership

`Arc` allows the control handle and any number of views to outlive one another safely. The atomic value is released after the final handle is dropped.

### Lock-Free Boolean Storage

The implementation uses `AtomicBool` instead of a mutex or heap-allocated coordination object. This keeps the state representation small and makes reads and the set operation suitable for frequent checks.

### Monotonic Semantics

The absence of a reset method is significant. A latch represents a fact that becomes true and remains true for the lifetime of the shared state. A consumer that needs repeated cycles must create a new latch or use a different synchronization primitive.

### Capability Separation

`LatchView` communicates intent through the type system's public API. Components that should only observe the signal can be given a view rather than the control handle. The original `Latch` itself is cloneable, so callers must preserve this boundary when distributing handles.

## Correctness and Usage Considerations

- `is_set()` is a snapshot, not a blocking wait.
- A loop that polls `is_set()` should include an appropriate scheduling or delay strategy rather than busy-spinning unnecessarily.
- `set()` does not carry a reason, payload, timestamp, or error.
- The latch does not automatically stop a task. Consumers must check the view and implement their own exit or cleanup path.
- The latch does not replace a channel when observers need event ordering, multiple messages, acknowledgement, or payload data.
- The latch does not reset. Use a newly created latch for a new lifecycle.
- Sequential consistency applies to this atomic flag, but consumers should not infer synchronization of unrelated state unless that state is coordinated according to the surrounding design.

## Testing Implications

The source declares a dedicated test module at `latch_tests.rs`. Tests for Utils Latch should verify the observable contract rather than internal representation:

- A default latch is unset.
- Calling `set()` makes the control handle report set.
- A view created before `set()` observes the later transition.
- Multiple cloned views observe the same transition.
- Repeated calls to `set()` remain safe and keep the latch set.
- The state remains set after the original control handle is dropped while a view remains alive.

Concurrency tests should focus on the absence of stale logical outcomes under the intended usage pattern and avoid assuming that `is_set()` blocks or wakes a task.

## Integration Context

Utils Latch is one of the utilities assembled into the OpenFrame client from OpenFrame OSS Library. It sits below the client services and platform-specific components listed in the module tree. Those consumers may use it to coordinate lifecycle, execution, update, listener, or shutdown behavior, but the latch itself remains domain-neutral.

The module has no direct dependency on the tenant's Java services, MongoDB, Redis, Kafka, NATS, gateway routes, or deployment manifests. Its runtime significance comes from the Rust client artifact that packages it and from the client components that choose to use the signal.

## Source Reference

- [OpenFrame OSS Library `latch.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/latch.rs)
