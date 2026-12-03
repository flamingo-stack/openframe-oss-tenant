# Tool Ops

Tool Ops is the per-tool concurrency coordinator used by the OpenFrame Client. It prevents overlapping operations for the same tool agent, exposes busy-state queries for orchestration code, and provides an ownership guard that clears update state when an operation finishes.

The module is implemented in the OpenFrame OSS Library and consumed at runtime by the OpenFrame Client. Source: [tool_ops.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_ops.rs).

## Purpose

Tool Ops addresses a narrow but important coordination problem: several asynchronous client activities may target the same installed tool at the same time. Installation, update, restart, execution, and recovery workflows need a way to claim a tool without allowing conflicting work to proceed concurrently.

The module provides two related mechanisms:

- **Per-tool locking** prevents simultaneous operation claims for the same `tool_agent_id`.
- **Busy-state tracking** records which tools are actively undergoing an operation and allows callers to query one tool or the entire client.

The implementation is deliberately independent of a specific operation type. Higher-level services decide what work to perform after acquiring a lock and marking the tool busy.

## Runtime Context

Tool Ops belongs to the OpenFrame Client portion of the `openframe_agent_lib` artifact. In the client service layer, it coordinates with tool lifecycle services rather than performing tool work itself.

Typical collaborators include:

- **Tool Installation Service**, which needs exclusive access while installing reserved tools.
- **Tool Run Manager**, which starts, stops, or restarts tools and must avoid colliding with updates.
- **Tool Restart Service**, which performs guarded restarts.
- **Tool Kill Service**, which stops running processes before installation or replacement.
- **Tool Agent Update Service**, which processes updates and publishes installed versions.
- **Tool Uninstall Service**, which removes tools and reserved tool assets.
- **Tool Connection Processing Manager**, which manages tool connection state while tool operations change availability.

These services are consumers of the coordination contract. Tool Ops does not invoke them and does not inspect tool metadata, process state, versions, or installation files.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Client Tool Workflow"] --> Acquire["ToolOps.try_lock"]
    Acquire --> Lock["ToolLock"]
    Lock --> Mark["ToolLock.mark_busy"]
    Mark --> Guard["ToolOpGuard"]
    Guard --> Work["Exclusive Tool Operation"]
    Guard --> State["Busy State"]
    Guard --> Release["Drop Guard"]
    Release --> State
    Release --> Mutex["Release Per-Tool Mutex"]
```

The central `ToolOps` value owns two shared data structures:

1. A map from tool agent identifiers to asynchronous mutexes.
2. An operation state containing the set of busy tool identifiers and the set of identifiers whose operation has been released.

Both structures are wrapped in `Arc`, so cloned `ToolOps` values coordinate against the same underlying state.

## Component Model

### `ToolOps`

`ToolOps` is the clonable entry point for coordination. Its default construction creates empty lock and state stores.

Responsibilities:

- Create or retrieve the mutex associated with a tool agent identifier.
- Attempt a non-blocking exclusive lock acquisition.
- Query whether one tool is busy.
- Query whether any tool is busy.
- Expose a shared `BusyTools` view.
- Track internal release notifications used by higher-level run-loop logic.

`ToolOps` does not expose a blocking lock operation. A caller that cannot acquire the tool immediately receives `Busy` and must decide whether to retry, defer, or report the conflict.

### `ToolLock`

`ToolLock` represents an acquired per-tool mutex. It owns:

- A cloned reference to the coordinating `ToolOps` state.
- The target `tool_agent_id`.
- An owned Tokio mutex guard.

The lock is intentionally an intermediate state. Callers normally convert it to a `ToolOpGuard` by calling `mark_busy`, which records the operation in the observable busy set while retaining the mutex ownership.

### `ToolOpGuard`

`ToolOpGuard` is the operation-lifetime guard. It retains the owned mutex guard in a private field, so the tool remains exclusively claimed for the lifetime of the guard.

When the guard is dropped, it:

1. Removes the tool agent identifier from the busy set.
2. Adds the identifier to the released set.
3. Releases the underlying per-tool mutex when the guard's fields are dropped.
4. Emits an informational log stating that the update flag was cleared.

This makes cleanup automatic on normal return, early return, and error paths, provided the guard is not intentionally leaked.

### `BusyTools`

`BusyTools` is a clonable view over the shared operation state. Its public `any` method answers whether at least one tool is currently marked busy.

The view is useful when orchestration code needs a client-wide condition without exposing or copying the full busy set.

### `Busy`

`Busy` is the acquisition failure type returned by `try_lock`. It indicates that another operation currently owns the per-tool asynchronous mutex. It does not distinguish between installation, update, restart, uninstall, or another operation type.

## Lock Acquisition Flow

```mermaid
flowchart TD
    Start["Operation Begins"] --> Request["Request tool lock"]
    Request --> Try["Try non-blocking mutex acquisition"]
    Try --> Decision{{"Lock available?"}}
    Decision -->|"No"| Busy["Return Busy"]
    Decision -->|"Yes"| Owned["Return ToolLock"]
    Owned --> Mark["Mark tool busy"]
    Mark --> Guard["Create ToolOpGuard"]
    Guard --> Execute["Run operation"]
    Execute --> Drop["Guard leaves scope"]
    Drop --> Clear["Clear busy state"]
    Clear --> Release["Record release and unlock"]
```

The acquisition path is intentionally non-blocking. `try_lock` calls `lock_for`, obtains the mutex for the requested identifier, and invokes Tokio's owned `try_lock` operation. If the mutex is already held, the method maps the failure to `Busy`.

If acquisition succeeds, `try_lock` returns a `ToolLock`. Busy-state visibility begins only after `mark_busy` is called. This separation lets callers acquire ownership before publishing that the tool is actively being updated.

## State And Ownership

The internal operation state is represented conceptually as follows:

```text
Operation state
├── busy: Set of tool agent identifiers currently marked busy
└── released: Set of tool agent identifiers whose guards have been dropped
```

The per-tool mutex map and operation state use different synchronization layers:

- The map and state are protected by standard `Mutex` values because their critical sections are short and synchronous.
- Each tool's operation ownership is protected by a Tokio mutex because the owned guard can span asynchronous work.

Mutex poisoning is handled consistently with `PoisonError::into_inner`. If a standard mutex becomes poisoned, the implementation recovers its inner state rather than propagating a poisoning error through the coordination API.

## Release And Restart Coordination

Dropping `ToolOpGuard` does more than clear the public busy flag. It also records the tool identifier in `released`.

The source comment explains the intended consumer behavior: a run loop that is parked on a restart delay can observe this release and relaunch immediately instead of waiting for the remaining delay. The internal methods `is_released` and `take_released` support that handshake:

- `is_released` checks whether a release marker exists.
- `take_released` consumes the marker so it is handled once.

This creates an edge-triggered notification rather than a permanently accumulated status. The release marker is separate from `busy`, allowing callers to distinguish “currently busy” from “was just released.”

```mermaid
sequenceDiagram
    participant Workflow as Tool Workflow
    participant Ops as ToolOps
    participant Guard as ToolOpGuard
    participant RunLoop as Tool Run Loop

    Workflow->>Ops: try_lock(tool_agent_id)
    Ops-->>Workflow: ToolLock or Busy
    Workflow->>Guard: mark_busy()
    Workflow->>RunLoop: Perform update or restart work
    RunLoop->>Ops: Check release marker when waiting
    Workflow->>Guard: Drop guard
    Guard->>Ops: Remove busy marker
    Guard->>Ops: Add release marker
    RunLoop->>Ops: take_released(tool_agent_id)
    Ops-->>RunLoop: Release consumed
    RunLoop->>Workflow: Resume eligible tool work
```

## Public Operations

### `try_lock`

Attempts to claim one tool immediately.

- **Input:** A `tool_agent_id` string slice.
- **Success:** Returns `ToolLock`.
- **Failure:** Returns `Busy` when another operation owns the tool's mutex.
- **Concurrency behavior:** Does not wait asynchronously for the lock.

The identifier is used as the lock key. Equal identifiers share the same mutex; different identifiers receive independent mutexes.

### `is_busy`

Checks whether a particular tool identifier is present in the busy set. This reports the explicit busy marker, not merely whether the underlying mutex is currently held.

Consequently, a `ToolLock` that has been acquired but not yet converted with `mark_busy` is not reported as busy.

### `any_busy`

Returns whether at least one tool is marked busy. It delegates to the `BusyTools` view.

### `busy_tools`

Returns a clonable `BusyTools` handle backed by the same operation state. The handle currently exposes `any`, which provides a client-wide busy check without exposing mutable state.

### `ToolLock::mark_busy`

Consumes the acquired `ToolLock`, inserts the tool identifier into the busy set, logs that the tool was marked as updating, and returns a `ToolOpGuard`.

Because the method consumes the lock, callers cannot accidentally retain two independently managed representations of the same claim.

### `BusyTools::any`

Returns `true` when the shared busy set is non-empty and `false` otherwise.

## Lifecycle Contract

A safe operation generally follows this pattern:

```rust
let lock = tool_ops.try_lock(tool_agent_id)?;
let guard = lock.mark_busy();

perform_tool_operation().await?;

 drop(guard);
```

The guard can also be allowed to leave scope naturally. The important contract is that the `ToolOpGuard` remains alive for the complete period in which the tool must be considered busy.

The operation should not mark a tool busy before it owns the corresponding lock. Doing so would make the observable state disagree with the ownership state and could cause other workflows to make incorrect decisions.

## Concurrency Properties

### Same Tool

Two callers using the same `tool_agent_id` cannot both obtain a `ToolLock` at the same time. One succeeds; the other receives `Busy` until the first guard releases the mutex.

### Different Tools

Callers using different identifiers use different mutex entries and can proceed concurrently, subject to constraints imposed by higher-level services.

### Shared Clones

Cloning `ToolOps` does not create an independent coordinator. The clones share the lock map and operation state through reference-counted pointers.

### Automatic Cleanup

The `Drop` implementation on `ToolOpGuard` ensures that busy-state cleanup is tied to ownership lifetime. This reduces the risk of leaving a tool permanently marked busy after an error or early exit.

### Poison Recovery

The implementation recovers the inner value from poisoned standard mutexes. This keeps status and lock-map access available after a prior panic while preserving the state that was stored in the mutex.

## Integration With Tool Workflows

Tool Ops is a coordination primitive within a larger client workflow. A typical update or restart path can be understood as follows:

```mermaid
flowchart LR
    Command["Tool Command"] --> Resolver["Resolve Tool Parameters"]
    Resolver --> Ops["Acquire ToolOps Lock"]
    Ops --> Stop["Stop Conflicting Process"]
    Stop --> Change["Install, Update, or Restart"]
    Change --> Persist["Persist Installed Tool State"]
    Persist --> Publish["Publish Result or Connection State"]
    Publish --> Guard["Drop ToolOpGuard"]
    Guard --> Resume["Allow Waiting Work to Resume"]
```

The surrounding services own the domain-specific steps. Tool Ops supplies the serialization boundary and lifecycle signal that makes those steps safe to compose.

## Error And Recovery Considerations

`Busy` is a coordination result, not an operational failure. Callers should choose a policy appropriate to their workflow, such as:

- Retry after a delay.
- Queue or defer the operation.
- Report that the tool is already being changed.
- Cancel a lower-priority request.

Because `try_lock` does not wait, callers must avoid treating an immediate `Busy` result as proof that the tool is unavailable permanently.

A guard should be created as close as practical to the start of the protected operation and should remain in scope until all state changes that depend on exclusivity are complete. Releasing it too early can permit conflicting work while the original operation is still finishing.

## Observability

The module emits informational messages when a tool transitions into and out of the updating state:

- On `mark_busy`: `Tool {id} marked as updating`.
- On guard drop: `Tool {id} update flag cleared`.

These messages provide a lightweight lifecycle trace. They do not include an operation type or duration, so detailed diagnostics must be supplied by the calling service's logs and metrics.

## Design Boundaries

Tool Ops intentionally does not provide:

- Persistent locking across client process restarts.
- Distributed locking across multiple client processes or machines.
- A queue of waiting operations.
- Operation timeouts.
- Cancellation of the current owner.
- Inspection of whether a process or service is actually running.
- Tool installation, download, version comparison, or configuration logic.

Those concerns belong to the surrounding client services and platform adapters. Tool Ops only coordinates in-process ownership and exposes a small amount of state for orchestration.

## Maintenance Guidance

When changing this module, preserve the following invariants:

1. Every per-tool lock must be keyed consistently by the complete `tool_agent_id`.
2. `ToolLock` must retain ownership until it is converted into a guard or otherwise released.
3. `ToolOpGuard` must clear the busy marker on every drop path.
4. Release markers must be consumed deliberately so a single release is not acted on repeatedly.
5. Cloned `ToolOps` instances must continue to share state.
6. Busy-state queries must not be confused with direct mutex ownership checks.

Changes to these behaviors can affect installation, update, restart, uninstall, execution, and recovery workflows throughout the OpenFrame Client.

## Summary

Tool Ops is the OpenFrame Client's in-process coordination layer for tool operations. `ToolOps` owns shared per-tool locks and state, `ToolLock` represents an acquired claim, `ToolOpGuard` ties busy-state cleanup to operation lifetime, and `BusyTools` provides client-wide visibility. Its non-blocking acquisition model and release notification set allow higher-level services to serialize conflicting work while continuing independent tool operations concurrently.
