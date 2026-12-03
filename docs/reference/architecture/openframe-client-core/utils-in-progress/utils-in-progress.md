# Utils In Progress

## Introduction

The Utils In Progress module provides a small, concurrency-safe operation counter for the OpenFrame client. It tracks whether one or more operations are currently active without exposing the counter itself to callers.

The implementation belongs to the `openframe_agent_lib` Rust artifact supplied by OpenFrame OSS Library and is used by this repository's OpenFrame client. It consists of three complementary operations:

- `begin` increments the active-operation count and returns an owned guard.
- `view` creates a read-only observation handle.
- `is_active` reports whether the count is greater than zero.

A guard decrements the count automatically when it is dropped. This makes completion reliable across normal returns, early returns, and panics.

Source implementation: [OpenFrame OSS Library `in_progress.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/in_progress.rs)

## Module Role

Utils In Progress is an infrastructure utility rather than a workflow service. It supplies shared state to higher-level client services that need a lightweight busy or active signal, such as service coordination, update handling, command execution, or shutdown decisions.

The utility deliberately separates mutation from observation:

- `InProgress` owns the shared atomic counter and can start operations.
- `InProgressGuard` represents one active operation and owns its completion behavior.
- `InProgressView` observes the shared state without being able to increment or decrement it directly.

## Architecture Overview

```mermaid
flowchart LR
    Owner["InProgress owner"] -->|"begin()"| Counter["Shared AtomicUsize"]
    Counter -->|"returns"| Guard["InProgressGuard"]
    Owner -->|"view()"| View["InProgressView"]
    View -->|"is_active()"| Counter
    Guard -->|"drop"| Counter
```

The `InProgress` and `InProgressView` values share the same `Arc<AtomicUsize>`. Every guard created from the owner also receives a clone of that `Arc`, so all handles address one counter regardless of where they are moved.

## Core Types

### InProgress

`InProgress` is the clonable owner of the active-operation state. It contains an `Arc<AtomicUsize>` and derives `Default`, so a new instance starts with a count of zero.

#### `begin`

`begin` performs an atomic increment using sequential consistency and returns an `InProgressGuard` tied to the same counter.

Conceptually:

1. Increment the shared count.
2. Clone the shared reference.
3. Return a guard that will finish the operation when dropped.

The returned guard must be retained for the entire operation. Dropping it immediately ends the operation from the counter's perspective.

#### `view`

`view` creates an `InProgressView` containing another clone of the shared counter reference. Creating a view does not change the active-operation count.

### InProgressView

`InProgressView` is a clonable read-only handle. Its `is_active` method loads the counter using sequential consistency and returns `true` when at least one operation is active.

The view intentionally exposes only a boolean state. Callers cannot infer the exact number of operations or mutate the counter through this type.

### InProgressGuard

`InProgressGuard` represents one operation started by `begin`. It is marked `must_use` because the operation is considered complete as soon as the guard is dropped.

Its `Drop` implementation atomically decrements the shared count. Because Rust runs destructors during stack unwinding, this behavior also applies when the guarded operation exits because of a panic.

## Operation Lifecycle

```mermaid
sequenceDiagram
    participant Service as Client service
    participant State as InProgress
    participant View as InProgressView
    participant Guard as InProgressGuard
    Service->>State: begin()
    State->>State: AtomicUsize increment
    State-->>Service: Guard
    Service->>View: is_active()
    View->>State: AtomicUsize load
    State-->>View: count greater than zero
    Service->>Guard: operation completes
    Guard->>State: drop and decrement
    Service->>View: is_active()
    View->>State: AtomicUsize load
    State-->>View: false when no guards remain
```

The view can be retained independently of the operation owner. It observes the counter as guards are created and dropped, including guards owned by other clones of `InProgress`.

## Concurrency Model

The implementation uses two standard-library primitives:

- `Arc` provides shared ownership across threads and task boundaries.
- `AtomicUsize` provides lock-free counter updates and reads without a mutex.

All counter operations use `Ordering::SeqCst`:

- `begin` calls `fetch_add(1, Ordering::SeqCst)`.
- `is_active` calls `load(Ordering::SeqCst)`.
- Guard destruction calls `fetch_sub(1, Ordering::SeqCst)`.

Sequential consistency gives callers one globally ordered view of increments, reads, and decrements. The API remains intentionally minimal: it reports only whether the count is nonzero, not which operation is active or how many operations remain.

## State Invariants

The module relies on the following invariants:

1. A newly created `InProgress` starts at zero active operations.
2. Every successfully returned guard corresponds to exactly one increment.
3. Every guard decrements exactly once through its `Drop` implementation.
4. Cloning an owner, view, or guard's shared reference does not alter the counter.
5. `is_active()` is `true` if and only if the observed count is greater than zero.
6. A guard must not be intentionally forgotten if accurate lifecycle tracking is required.

Under normal ownership behavior, the count cannot become negative because each decrement is paired with the guard's preceding increment. The type does not expose a public constructor for an unpaired guard, so callers cannot create a decrement-only value through the API shown here.

## Typical Usage Pattern

```rust
let progress = InProgress::default();
let observer = progress.view();

{
    let _operation = progress.begin();
    assert!(observer.is_active());
}

assert!(!observer.is_active());
```

The guard is usually bound to a local variable whose scope matches the operation. An underscore-prefixed binding keeps the guard alive while avoiding an unused-variable warning.

## Nested And Concurrent Operations

Multiple guards can be active at the same time. The state remains active until the last guard is dropped.

```mermaid
flowchart TD
    Start["Count is zero"] --> First["First begin increments to one"]
    First --> Second["Second begin increments to two"]
    Second --> DropOne["One guard drops, count becomes one"]
    DropOne --> StillActive["is_active() returns true"]
    StillActive --> DropLast["Last guard drops, count becomes zero"]
    DropLast --> Inactive["is_active() returns false"]
```

This behavior supports overlapping tasks and nested helper calls without requiring callers to coordinate a separate boolean or lock. A clone of `InProgress` can start another operation, and all clones contribute to the same count.

## Error And Panic Behavior

The module has no error return values and performs no I/O. Completion is represented by ownership rather than an explicit `finish` method.

If a guarded operation returns early, normal Rust drop behavior releases the guard. If the operation panics and stack unwinding occurs, the guard's destructor also runs. This prevents many stale-active-state cases that would occur if callers had to remember a manual decrement on every exit path.

The design does not address process termination, aborts, leaked guards, or deliberately suppressed destructors. Those cases are outside ordinary `Drop` semantics and may leave observers unable to see a matching decrement.

## Integration Boundaries

Utils In Progress is a dependency of the OpenFrame client utility layer and can be embedded in higher-level client services. It has no direct dependency on network clients, NATS, filesystems, operating-system APIs, or configuration services.

Its runtime relationship is therefore local:

```mermaid
flowchart TD
    ClientService["OpenFrame client service"] --> Progress["InProgress"]
    Progress --> Guard["Operation guard"]
    Progress --> Observer["InProgressView"]
    Guard --> Completion["Automatic completion on drop"]
    Observer --> Status["Active or inactive status"]
```

The broader client can combine this status with its own scheduling, shutdown, update, or health logic. Utils In Progress does not make those policy decisions itself.

## API Summary

| Component | Responsibility | State Effect |
|---|---|---|
| `InProgress` | Own shared operation state | None on construction or clone |
| `InProgress::begin` | Start one tracked operation | Atomically increments the count |
| `InProgress::view` | Create an observation handle | Does not change the count |
| `InProgressView` | Share read-only status access | None |
| `InProgressView::is_active` | Test whether any operation is active | Atomically reads the count |
| `InProgressGuard` | Represent one active operation | Atomically decrements on drop |

## Design Considerations

### Why A Guard Is Used

A guard couples the start and end of an operation through ownership. This reduces the chance that a new return path, error branch, or panic path will forget to clear the active state.

### Why The View Is Separate

A separate view prevents status consumers from starting or ending operations accidentally. It also allows an observer to retain a handle without retaining the authority to mutate the lifecycle counter.

### Why The API Returns A Boolean

Most consumers need a readiness or busy decision rather than an exact count. Returning a boolean keeps the abstraction small and avoids exposing coordination details that callers should not depend on.

### Why Sequential Consistency Is Used

The counter is a cross-thread coordination signal. Sequential consistency provides the strongest straightforward ordering guarantee and makes observations easier to reason about than weaker atomic orderings. The implementation favors clarity and correctness over selecting a weaker ordering for a micro-optimization.

## Testing Implications

The source file declares a colocated test module at `in_progress_tests.rs`. Tests for this utility should verify at least the following behaviors:

- A default instance is inactive.
- `begin` makes a view active.
- Dropping the last guard makes the view inactive.
- Multiple guards keep the view active until all guards are dropped.
- Cloned owners share one counter.
- Cloned views observe the same state.
- Guard cleanup occurs on early scope exit and, where supported by the test harness, during unwinding.

Concurrency tests should focus on the observable invariant that the state is active while at least one guard remains alive. They should avoid depending on a precise scheduling order between threads.

## Ownership And Maintenance Notes

When integrating this utility into a client service:

- Bind each returned guard to a variable whose scope covers the full operation.
- Do not create a guard and immediately discard it unless the operation truly ends at that point.
- Keep observation handles separate from lifecycle owners when a component only needs status.
- Treat `is_active()` as a point-in-time observation that may change immediately after it returns.
- Avoid using the active flag as a replacement for a queue, cancellation mechanism, or durable operation record.

Utils In Progress is intentionally a focused primitive. Its correctness depends on matching each started operation with the lifetime of its guard, while higher-level modules remain responsible for deciding what an active or inactive state means for the client.
