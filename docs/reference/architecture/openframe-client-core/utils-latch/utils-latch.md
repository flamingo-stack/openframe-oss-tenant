# Utils Latch

The Utils Latch module provides a small, thread-safe, one-way signal for coordinating asynchronous or concurrent parts of the OpenFrame client. It is implemented in the `openframe_agent_lib` artifact consumed by the OpenFrame client and is defined in [`latch.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/latch.rs).

A `Latch` starts unset, can be set once or repeatedly, and can be queried without blocking. Clones share the same atomic state. A read-only `LatchView` exposes the same state to consumers that should observe the signal but should not be able to set it.

## Purpose And Scope

Utils Latch is deliberately narrower than a general-purpose event, channel, or lock:

- It represents a Boolean condition: unset or set.
- It does not reset after being set.
- It does not block callers or notify waiters.
- It does not carry a value or identify which caller set it.
- It provides shared ownership through reference-counted atomic state.

This makes it suitable for lightweight lifecycle and coordination signals, such as indicating that shutdown has been requested or that a one-time initialization condition has occurred. The module itself does not define the policy for polling, waiting, or reacting to the signal.

## Architecture Overview

The module has two public types built over one shared atomic value:

- `Latch` owns an `Arc<AtomicBool>` and provides both mutation and observation.
- `LatchView` owns a cloned `Arc<AtomicBool>` and provides observation only.
- `AtomicBool` stores the shared state.
- `SeqCst` ordering is used for both writes and reads.

```mermaid
flowchart TD
    Owner["Latch owner"] -->|"set()"| Atomic["Shared AtomicBool"]
    Owner -->|"is_set()"| Atomic
    Owner -->|"view()"| View["LatchView"]
    View -->|"is_set()"| Atomic
    Clone["Cloned Latch"] -->|"shares Arc"| Atomic
```

The shared state is reference-counted rather than copied. Consequently, cloning a `Latch` or creating a `LatchView` does not create an independent signal.

## Core Types

### Latch

`Latch` is the mutable handle to the signal. It derives `Clone` and `Default`.

- `Default::default()` creates an unset latch.
- `set()` stores `true` in the shared atomic value.
- `is_set()` reads the current value.
- `view()` creates an observation-only handle sharing the same value.

There is no public clear or reset operation. Once `set()` has stored `true`, the module provides no API that can return the latch to `false`.

### LatchView

`LatchView` is a read-only view of a latch. It derives `Clone` and contains a clone of the same `Arc<AtomicBool>`.

Its only operation is `is_set()`. This type is useful when a component needs to inspect the signal while the capability to mutate it should remain with another component. It is not an immutable snapshot: every call reads the current shared value.

## State And Memory Semantics

The state transition is monotonic:

```mermaid
stateDiagram-v2
    [*] --> Unset
    Unset --> Set: set()
    Set --> Set: set() or read
```

The implementation uses `Ordering::SeqCst` for both `store` and `load` operations. This gives the strongest standard atomic ordering for the flag and provides a single, globally consistent ordering of latch operations across threads. Calls to `is_set()` remain non-blocking atomic reads; sequential consistency does not turn the latch into a mutex or waiting primitive.

Because the underlying value is an `Arc<AtomicBool>`:

- Multiple threads may hold and use cloned handles.
- A clone observes changes made through any other clone.
- A `LatchView` observes later changes made through the originating `Latch` or any mutable clone.
- The atomic value is released after the last `Latch` or `LatchView` reference is dropped.

## Operation Flow

A typical use follows three steps: create an unset signal, distribute a view or clone, and set the signal when the owning component reaches the relevant state.

```mermaid
sequenceDiagram
    participant Coordinator
    participant Latch
    participant Observer
    Coordinator->>Latch: Create default latch
    Coordinator->>Latch: Create view()
    Latch-->>Observer: Shared LatchView
    Observer->>Latch: is_set()
    Latch-->>Observer: false
    Coordinator->>Latch: set()
    Observer->>Latch: is_set()
    Latch-->>Observer: true
```

The observer must choose how to check the value. For example, a surrounding service can poll `LatchView::is_set()` as part of an existing loop, combine it with a timeout, or use it as a condition before starting another operation. Utils Latch does not provide a wait or notification method.

## Public API

### `Latch::set`

Sets the shared flag to `true` using a sequentially consistent atomic store.

Calling `set()` more than once is safe and has the same observable result as calling it once. Since the operation is idempotent, independent components can safely attempt to publish the same one-way condition without coordinating a reset.

### `Latch::is_set`

Returns the current shared Boolean value using a sequentially consistent atomic load.

The method returns immediately and does not wait for another thread to set the latch. A `false` result means only that no visible `set()` operation has established the condition at the time of the read.

### `Latch::view`

Creates a `LatchView` backed by the same `Arc<AtomicBool>`.

The returned view continues to observe the shared value after the original handle is moved or dropped, provided that the view itself remains alive. It does not copy the Boolean value at creation time.

### `LatchView::is_set`

Reads the current value from the shared atomic flag. It has the same non-blocking and sequentially consistent read behavior as `Latch::is_set`, but does not expose `set()`.

## Concurrency Model

Utils Latch supports concurrent reads and writes through `AtomicBool`:

```mermaid
flowchart LR
    WriterA["Thread A: Latch::set()"] --> Shared["Arc<AtomicBool>"]
    WriterB["Thread B: Latch::set()"] --> Shared
    ReaderA["Thread C: Latch::is_set()"] --> Shared
    ReaderB["Thread D: LatchView::is_set()"] --> Shared
```

The atomic operations prevent data races on the Boolean state. The module does not impose ordering on work performed before or after a caller invokes the API beyond the ordering guarantees of the atomic operations themselves. Callers should therefore define the broader lifecycle protocol around the latch and should not treat the latch as a replacement for protecting related mutable data.

## Usage Pattern

The source API is Rust-based. A minimal coordination pattern is:

```rust
use openframe_agent_lib::utils::latch::Latch;

let shutdown = Latch::default();
let shutdown_view = shutdown.view();

assert!(!shutdown_view.is_set());
shutdown.set();
assert!(shutdown_view.is_set());
```

The exact crate import path can vary with the consuming crate's module exports. The important behavior is that `shutdown` and `shutdown_view` share one state, and that setting the owner handle changes what the view observes.

## Design Considerations

### One-Way Signaling

The absence of a reset method is intentional. Utils Latch models a fact that becomes true, not a reusable event cycle. If a lifecycle needs repeated set-and-clear phases, it requires a different coordination abstraction or a new latch instance for each phase.

### Observation Versus Notification

A latch records state but does not wake tasks, threads, or listeners. A consumer that needs notification must integrate the view into an existing scheduling strategy. Busy polling should be avoided unless the surrounding loop already has an appropriate interval or backoff policy.

### Capability Separation

Passing a `LatchView` instead of a cloned `Latch` communicates that the recipient is an observer. This limits the available API at compile time and keeps the responsibility for transitioning the shared state with the owner or designated coordinator.

### Lifetime And Ownership

`Arc` allows the signal to outlive any individual handle. The shared flag remains allocated until every owner and view has been dropped. This is useful for independently running tasks, but callers should still arrange explicit task shutdown and resource cleanup around the latch.

## Failure And Edge Cases

- A newly created or default latch reports `false`.
- Calling `set()` repeatedly does not produce an error and does not change the state after the first successful set.
- A view created before `set()` reports `true` after the shared latch is set.
- Dropping the original `Latch` does not invalidate live clones or views.
- Dropping all handles destroys the shared state; a later handle cannot be recreated from the dropped value.
- `is_set()` never waits for the state to change, so a `false` result must not be interpreted as a timeout or failure by itself.

## Testing And Verification

The source file declares a module-local test module through `latch_tests.rs`. The implementation should be verified for the properties that define its contract:

1. The default state is unset.
2. `set()` changes the owner-visible state to set.
3. A cloned `Latch` observes the same state.
4. A `LatchView` observes changes made after the view is created.
5. Repeated calls to `set()` remain safe and leave the state set.

The source of the implementation and its test-module declaration is maintained in the OpenFrame OSS Library at [`clients/openframe-client/src/utils/latch.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/latch.rs).

## Integration Context

Within the OpenFrame client, Utils Latch is a foundational utility rather than a service boundary. It can be used by client services, listeners, lifecycle managers, or platform adapters that need to publish a shared one-way condition. The module has no network, filesystem, configuration, or external service dependencies of its own; those concerns remain with the components that consume the latch.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library, pinned for this repository through the OpenFrame client dependency chain. The latch therefore participates in the client runtime wherever that library's utility module is assembled, while keeping its own responsibility limited to atomic shared-state coordination.
