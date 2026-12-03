# Services Tool Ops

## Overview

The Services Tool Ops module provides the in-process coordination primitive used to serialize operations for individual tool agents. It belongs to the Rust `openframe-client-core` implementation supplied by the OpenFrame OSS Library and is consumed at runtime by this repository's OpenFrame client binaries.

The module has two related responsibilities:

- Maintain one asynchronous mutex per `tool_agent_id` so competing operations on the same tool cannot overlap.
- Track which tools are currently marked as updating and expose that state to supervisors, run loops, and other coordination code.

The implementation is intentionally small and infrastructure-focused. It does not install, update, stop, or restart a tool itself. Instead, callers acquire a lock, promote the lock to an update guard with `mark_busy`, perform the protected operation, and rely on guard drop to clear the busy state and release the lock.

The implementation is provided by the pinned `openframe_agent_lib` artifact from the [OpenFrame OSS Library source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_ops.rs).

## Responsibilities

### Per-Tool Mutual Exclusion

`ToolOps` maintains a map from tool-agent identifiers to shared Tokio mutexes. Calling `try_lock` for an identifier creates the mutex entry if necessary and attempts to acquire it without waiting. A successful acquisition returns `ToolLock`; a competing operation receives `Busy` immediately.

This is keyed by tool agent rather than globally, so operations for different tools can proceed independently while operations for the same tool are serialized.

### Busy-State Publication

A held `ToolLock` does not automatically make a tool busy. The caller explicitly invokes `ToolLock::mark_busy`, which records the identifier in the shared `busy` set and returns a `ToolOpGuard`. This separates reservation of the operation slot from the externally visible update state.

`ToolOps::is_busy`, `ToolOps::any_busy`, and `ToolOps::busy_tools` provide read-only views for coordination logic. `BusyTools::any` answers whether at least one tool is currently marked busy.

### Cleanup And Release Signaling

`ToolOpGuard` owns the acquired Tokio mutex guard. When it is dropped, it removes the tool from the busy set, records the identifier in the `released` set, and then releases the mutex as the guard field is dropped.

The release marker allows a run loop parked on a restart delay to notice that an update completed and relaunch promptly rather than waiting for the original delay to expire. The internal `is_released` and `take_released` methods support that coordination while keeping the release bookkeeping crate-private.

## Architecture

The module contains a shared operation registry, per-tool asynchronous locks, and short-lived RAII handles. `ToolOps` is cheap to clone because its lock map and state are reference-counted.

```mermaid
flowchart LR
    Caller["Tool Operation Caller"] --> TryLock["ToolOps::try_lock"]
    TryLock --> LockMap["Per-Tool Lock Map"]
    LockMap -->|"available"| ToolLock["ToolLock"]
    LockMap -->|"already held"| BusyError["Busy"]
    ToolLock --> MarkBusy["ToolLock::mark_busy"]
    MarkBusy --> Guard["ToolOpGuard"]
    Guard --> BusySet["Busy Set"]
    Guard --> ReleaseSet["Released Set"]
    Guard --> AsyncMutex["Tokio Mutex Guard"]
    BusySet --> Observers["Busy-State Observers"]
    ReleaseSet --> RunLoop["Run Loop Coordination"]
```

### Main Types

| Type | Role |
| --- | --- |
| `ToolOps` | Cloneable registry containing per-tool locks and shared operation state. |
| `Busy` | Zero-sized error returned when a requested tool lock is already held. |
| `BusyTools` | Cloneable read view over the shared state, currently exposing `any`. |
| `ToolLock` | Ownership of a successfully acquired per-tool lock before the operation is marked busy. |
| `ToolOpGuard` | RAII update guard that records busy state and performs cleanup on drop. |
| `OpState` | Internal state containing the `busy` and `released` identifier sets. |

`OpState` is private, which prevents callers from mutating coordination state directly. Both the lock map and operation state use `std::sync::Mutex`; the actual per-tool operation lock uses `tokio::sync::Mutex`, allowing asynchronous tasks to coordinate without blocking a Tokio worker while waiting. `try_lock` itself never waits for the Tokio mutex.

## Operation Lifecycle

The normal lifecycle is acquire, mark, execute, and drop. The operation is not considered busy until the caller promotes the lock. This permits callers to perform any required validation or preparation after acquisition and before publishing the update state.

```mermaid
sequenceDiagram
    participant Caller as Tool Operation Caller
    participant Ops as ToolOps
    participant Mutex as Per-Tool Tokio Mutex
    participant State as Shared OpState
    participant Tool as Tool Agent

    Caller->>Ops: try_lock(tool_agent_id)
    Ops->>Mutex: try_lock_owned()
    alt lock is held
        Mutex-->>Ops: acquisition failure
        Ops-->>Caller: Err(Busy)
    else lock is available
        Mutex-->>Ops: OwnedMutexGuard
        Ops-->>Caller: ToolLock
        Caller->>Ops: mark_busy()
        Ops->>State: insert tool_agent_id into busy
        Ops-->>Caller: ToolOpGuard
        Caller->>Tool: perform protected operation
        Tool-->>Caller: operation result
        Caller->>State: drop ToolOpGuard
        State->>State: remove busy entry
        State->>State: insert released entry
        State-->>Caller: lock becomes available
    end
```

### Acquire And Reject

`try_lock` obtains or creates the mutex associated with the supplied identifier and calls `try_lock_owned`. It has two important properties:

1. It is non-blocking from the caller's perspective.
2. It returns a typed `Busy` result instead of waiting or replacing the existing owner.

The identifier is copied into the returned `ToolLock`, so the handle remains self-contained even if the caller's input string was temporary.

### Mark Busy

`ToolLock::mark_busy` consumes the `ToolLock`. It inserts the identifier into `OpState::busy` and returns `ToolOpGuard`, transferring ownership of the underlying `OwnedMutexGuard` into the new type. Consuming the pre-busy handle prevents the same lock from being promoted twice through the same value.

### Execute And Drop

The caller keeps the `ToolOpGuard` alive for the complete critical section. Rust's ownership and drop semantics make cleanup automatic on ordinary return, error return, cancellation, or panic unwinding where unwinding is available. The `Drop` implementation removes the busy flag and records release before the underlying mutex guard is dropped.

The ordering is deliberate: observers can see that the update flag has been cleared before another operation acquires the per-tool mutex.

## State Model

The externally relevant state can be understood as the following transitions:

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> Locked: try_lock succeeds
    Available --> Available: try_lock returns Busy
    Locked --> Busy: mark_busy
    Busy --> Available: ToolOpGuard dropped
    Busy --> Released: ToolOpGuard dropped
    Released --> Available: release marker consumed
```

The `Released` state is represented as a marker in a set rather than as a long-lived exclusive state. The source does not expose a public method for consuming that marker; the crate-private `take_released` method is intended for cooperating client services such as tool run coordination.

## Public API

### `ToolOps::try_lock`

Attempts to reserve one tool agent without waiting.

- Input: a borrowed tool-agent identifier.
- Success: returns `ToolLock`.
- Contention: returns `Busy`.
- Side effect: creates a per-identifier lock entry when one does not already exist.

### `ToolOps::is_busy`

Checks whether the specified identifier is present in the busy set. This reports the published operation state, not merely whether a lock is held. A lock that has been acquired but not yet promoted with `mark_busy` is not reported as busy.

### `ToolOps::any_busy`

Returns whether any identifier is currently in the busy set. Internally it obtains a `BusyTools` view and delegates to `BusyTools::any`.

### `ToolOps::busy_tools` And `BusyTools::any`

Creates a cloneable view over the shared operation state and checks whether the busy set is non-empty. The view avoids exposing the set itself and preserves the module's read-only observation boundary.

### `ToolLock::mark_busy`

Consumes a successful lock acquisition, marks the tool as updating, and returns the RAII `ToolOpGuard` that owns the critical section.

### `ToolOpGuard`

This type has no public methods in the provided implementation. Its lifetime is the API: retain it while the tool operation is active and allow it to drop when the operation is complete.

## Integration With Client Services

Services that install, update, restart, stop, or otherwise mutate tools can use this module as a coordination boundary. The surrounding client architecture includes separate services for tool installation, tool-agent updates, tool restarts, tool execution, and run management. Services Tool Ops does not duplicate those responsibilities; it supplies the common exclusion and lifecycle signal they need.

A typical integration pattern is:

```rust
let lock = tool_ops.try_lock(tool_agent_id)?;
let _operation = lock.mark_busy();

// Perform the tool mutation while `_operation` remains in scope.
```

The exact operation and error handling belong to the caller. The important invariant is that the guard must remain in scope until every protected mutation and any required result publication has completed.

### Coordination Invariants

- At most one `ToolLock` can own the per-tool Tokio mutex at a time.
- Different tool-agent identifiers use different mutex entries.
- A tool is visible as busy only after `mark_busy` succeeds.
- Dropping `ToolOpGuard` clears the busy flag exactly once for that guard.
- Dropping the guard records a release notification for the identifier.
- Mutex poisoning does not permanently prevent state access; state locks recover their inner value with `PoisonError::into_inner`.

## Concurrency And Failure Behavior

### Lock Contention

Contention is expected and represented by `Busy`. Callers should decide whether to skip, retry, or report the operation. This module does not implement a retry policy or queue.

### Shared Ownership

`ToolOps` clones share the same lock map and `OpState` through `Arc`. A clone is therefore another handle to the same coordination domain, not an independent registry.

### State Mutex Poisoning

All accesses to the standard mutexes recover from poisoning by taking the inner state. This favors continued coordination and inspection after a thread has unwound while holding one of the state mutexes. The asynchronous per-tool mutex is still governed by Tokio's own mutex behavior.

### Guard Lifetime

Because the operation lock is owned by `ToolOpGuard`, an early drop releases both the published busy state and the per-tool exclusion. Callers should avoid storing the guard in a narrower scope than the operation it protects.

## Scope And Non-Responsibilities

Services Tool Ops does not provide:

- Persistent operation state across process restarts.
- A queue, timeout, or blocking lock acquisition API.
- Tool process management or service-control operations.
- Installation, download, version selection, or update execution.
- Cross-process locking between separate OpenFrame client processes.
- A public enumeration of busy tool identifiers.

The lock map and state are process-local memory. If cross-process exclusion is required, it must be provided by a higher-level mechanism.

## Testing Considerations

The source declares a colocated test module at `tool_ops_tests.rs`. Tests for this module should focus on observable coordination guarantees:

- A first `try_lock` succeeds for an identifier.
- A second concurrent `try_lock` for the same identifier returns `Busy`.
- Locks for distinct identifiers do not contend with one another.
- `mark_busy` makes `is_busy` and `any_busy` true.
- Dropping `ToolOpGuard` clears the busy state.
- Guard cleanup records a release marker for the tool.
- Cloned `ToolOps` handles observe the same locks and state.
- State access remains usable after standard-mutex poisoning.

## Source And Version Context

The implementation documented here is the `tool_ops.rs` file from the OpenFrame OSS Library revision identified by the source link above. In this repository's dependency graph, the client runtime consumes the library's `openframe_agent_lib` artifact. Changes to the upstream implementation can therefore alter client concurrency behavior even when the tenant repository's service code is unchanged.
