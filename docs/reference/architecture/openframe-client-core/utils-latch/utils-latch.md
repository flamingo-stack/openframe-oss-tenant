# Utils Latch

## Introduction

Utils Latch is a small, thread-safe one-way signal used by the OpenFrame client. It provides a shared boolean state that starts unset and can be set permanently. Cloned handles observe the same state, which makes the module useful for coordinating shutdown, readiness, cancellation-adjacent checks, and other events across client tasks without transferring ownership of the original latch.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs as part of the OpenFrame client. The upstream source is available in the [upstream Latch implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/latch.rs).

## Purpose and Scope

Utils Latch deliberately has a narrow responsibility:

- Hold one shared atomic boolean.
- Expose a write operation that changes the state from unset to set.
- Expose read-only observations through both the owning handle and a view handle.
- Allow cheap cloning so multiple components can observe one event.

It does not provide reset, waiting, notification, timeout, or an asynchronous wait primitive. Callers that need to block until a state changes must combine the latch with an appropriate polling strategy, runtime signal, or channel.

## Architecture Overview

The module is implemented as two related types. `Latch` owns an atomically reference-counted boolean and exposes mutation. `LatchView` shares the same atomic storage but exposes observation only. Both types use `Arc`, so cloning a handle does not copy the boolean value; it copies a reference to the same value.

```mermaid
flowchart LR
    Owner["Latch"] --> Shared["Shared Atomic Boolean"]
    View["LatchView"] --> Shared
    WorkerA["Client Task A"] --> Owner
    WorkerB["Client Task B"] --> View
    WorkerC["Client Task C"] --> View
```

### Core Types

| Type | Role | Main Operations |
| --- | --- | --- |
| `Latch` | Mutable shared handle | `set`, `is_set`, `view` |
| `LatchView` | Read-only shared handle | `is_set` |
| `Arc<AtomicBool>` | Shared storage | Atomic load and store with sequential consistency |

Both handles derive `Clone`. `Latch` also derives `Default`, creating an unset latch without requiring an explicit constructor.

## State Model

Utils Latch is a monotonic state machine. A newly created latch is unset. Calling `set` changes it to set. There is no transition back to unset.

```mermaid
stateDiagram-v2
    [*] --> Unset
    Unset --> Set: set()
    Set --> Set: set()
    Set --> [*]
```

This model is appropriate for facts such as “shutdown has been requested,” “initialization has completed,” or “a one-time event has occurred.” It is not appropriate for reusable gates, toggle state, or conditions that must be cleared and established repeatedly.

## API Reference

### `Latch::set`

`set` atomically stores `true` in the shared boolean. The operation is idempotent: calling it more than once leaves the latch set and does not produce a different state.

Because the state is shared, setting one clone is observable through every other `Latch` clone and every `LatchView` derived from any clone.

### `Latch::is_set`

`is_set` atomically loads the current state from the owning handle. It returns `false` before the first successful call to `set` and `true` afterward.

The method performs an observation only. It does not wait for a transition and does not change the state.

### `Latch::view`

`view` creates a `LatchView` that references the same atomic boolean. The view is intended for components that should be able to observe an event but should not be given mutation authority.

Creating a view does not snapshot the current value. A view created while the latch is unset will later report `true` if the original latch, or another clone, is set.

### `LatchView::is_set`

`LatchView::is_set` reads the shared state without exposing `set`. This supports capability separation: the component coordinating an event can retain a mutable `Latch`, while dependent tasks receive only a read-only view.

## Concurrency and Memory Ordering

The shared state is stored in `AtomicBool`, so reads and writes are safe when handles are used from concurrent client tasks or threads. The implementation uses `Ordering::SeqCst` for both stores and loads.

Sequential consistency gives all latch operations one globally consistent order. In practical terms, a caller that observes the latch as set observes the latch transition itself according to the strongest ordering offered by the implementation. This is conservative for a one-bit signal and avoids exposing weaker-ordering assumptions to callers.

The latch is not a notification mechanism. A loop that repeatedly calls `is_set` is polling and may consume CPU or introduce detection latency. Where the surrounding client architecture provides an event, channel, or task notification, that mechanism should be used for prompt wake-up while the latch remains the durable state check.

## Data Flow

The normal data flow is a one-time event publisher and one or more observers.

```mermaid
sequenceDiagram
    participant Coordinator
    participant Latch
    participant SharedState
    participant Observer
    Coordinator->>Latch: set()
    Latch->>SharedState: Store true
    Observer->>SharedState: Load state
    SharedState-->>Observer: true
```

The observer may read before or after the event. A read before the store returns `false`; a read after the store returns `true`. There is no intermediate payload, event count, or error result.

## Component Interaction

A typical integration keeps the mutable handle in a coordinator and distributes views to long-running services. This arrangement limits who can signal the event while allowing all participating services to make consistent decisions.

```mermaid
flowchart TD
    Coordinator["Lifecycle Coordinator"] -->|"set()"| Latch["Latch"]
    Latch --> Shared["Shared Atomic State"]
    Shared --> ServiceOne["Service Observer"]
    Shared --> ServiceTwo["Listener Observer"]
    Shared --> ServiceThree["Background Task Observer"]
    ServiceOne --> DecisionOne["Stop or Finish"]
    ServiceTwo --> DecisionTwo["Stop or Finish"]
    ServiceThree --> DecisionThree["Stop or Finish"]
```

The module itself has no dependency on networking, NATS, configuration files, platform APIs, or persistence. Those concerns belong to the client services that choose to use the signal.

## Lifecycle and Usage Pattern

A safe usage pattern is:

1. Create a `Latch` with `Default::default()`.
2. Clone the latch for the component that may publish the event.
3. Create `LatchView` values for components that only need to observe it.
4. Pass the views into task or service state.
5. Call `set` exactly when the one-way event becomes true.
6. Have observers check `is_set` at their existing scheduling or retry boundaries.

```rust
let stop_latch = Latch::default();
let observer = stop_latch.view();

// The coordinator later signals the event.
stop_latch.set();

// Any view of the same latch observes the transition.
assert!(observer.is_set());
```

The example illustrates the API contract rather than a complete client service. The actual client decides when to create handles and what action follows an observed set state.

## Failure and Recovery Behavior

Utils Latch has no fallible operations. Allocation can occur when an `Arc` handle is cloned or when a view is created, but `set` and `is_set` do not return `Result` values.

There is also no recovery transition. Once set, the latch remains set for the lifetime of the shared atomic value. Recovery that requires a fresh unset state must create a new latch and distribute the new handle or views to the relevant components.

## Testing Considerations

The upstream module includes a dedicated test module. Tests for integrations should cover the observable contract rather than implementation details:

- A default latch is unset.
- Calling `set` makes the owner report set.
- A view created from a latch observes the same transition.
- Repeated calls to `set` remain safe and leave the state set.
- Cloned handles share state rather than maintaining independent values.
- Concurrent readers do not observe an invalid non-boolean state.

Tests should not assume that `is_set` waits, wakes a task, or records how many times `set` was called. Those behaviors are outside the module’s contract.

## Operational Guidance

Use Utils Latch when the required semantics are “not yet happened” versus “has happened.” Good candidates include one-time shutdown requests, completion markers, initialization barriers that are polled by existing loops, and guards against repeating a lifecycle action.

Do not use it as a replacement for:

- A channel carrying a command or event payload.
- A condition variable or async notification primitive.
- A mutex-protected state machine with multiple states.
- A resettable cancellation token.
- A counter, semaphore, or permit pool.

When adding a latch to a client service, document the event represented by the set state and the owner responsible for calling `set`. Ambiguous ownership can make a monotonic signal difficult to diagnose because the state cannot be cleared for another attempt.

## Dependency and Integration Boundary

The implementation belongs to OpenFrame OSS Library and is consumed by the client portion of OpenFrame OSS Tenant through the `openframe_agent_lib` artifact. Utils Latch is therefore a library-level primitive rather than a tenant service endpoint or persisted data component.

Its integration boundary is intentionally small:

```mermaid
flowchart LR
    TenantClient["OpenFrame Client"] --> AgentLib["openframe_agent_lib"]
    AgentLib --> LatchModule["Utils Latch"]
    LatchModule --> ClientTasks["Client Lifecycle Tasks"]
```

Changes to the latch contract can affect any client task that relies on one-way observation. In particular, adding reset semantics, changing visibility, or replacing sequentially consistent ordering would be behavior changes that should be reviewed against all client lifecycle uses.

## Summary

Utils Latch is a minimal, thread-safe, monotonic shared flag. `Latch` provides controlled mutation, `LatchView` provides read-only observation, and both refer to one `Arc<AtomicBool>`. The design is reliable for one-time lifecycle signals but intentionally does not provide waiting, notification, reset, or payload delivery. Its small API makes it suitable as a coordination primitive inside the OpenFrame client while leaving scheduling and recovery policy to higher-level services.
