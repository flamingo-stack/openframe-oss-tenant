# Tool Ops

Tool Ops is the per-tool concurrency coordinator used by the OpenFrame client. It prevents overlapping operations for the same tool agent, exposes busy-state queries for scheduling decisions, and provides a scoped update guard whose lifetime defines when an update is considered complete.

The implementation is supplied by the OpenFrame OSS Library and consumed by the tenant's OpenFrame client through the `openframe_agent_lib` artifact. The source of record is [`clients/openframe-client/src/services/tool_ops.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_ops.rs).

## Purpose And Scope

Tool Ops addresses two related but distinct concerns:

- **Mutual exclusion:** only one operation can hold the lock for a given `tool_agent_id` at a time.
- **Update visibility:** callers can mark a locked tool as busy so other client services can observe that an update is in progress.

The module is intentionally small and stateful. It does not install, update, restart, or uninstall tools itself. Those workflows acquire and release the coordination primitives exposed here.

## Architecture Overview

`ToolOps` is a cloneable handle around two shared stores:

1. A lock registry maps each tool agent identifier to an asynchronous Tokio mutex.
2. An operation-state store tracks busy tools and tools whose update guard has been released.

```mermaid
flowchart LR
    Caller["Tool Workflow"] --> Ops["ToolOps"]
    Ops --> Registry["Lock Registry"]
    Registry --> PerTool["Per-Tool Tokio Mutex"]
    Ops --> State["Operation State"]
    State --> Busy["Busy Set"]
    State --> Released["Released Set"]
    PerTool --> Lock["ToolLock"]
    Lock --> Guard["ToolOpGuard"]
```

All clones of `ToolOps` share the same registry and operation state through reference-counted mutexes. Consequently, cloning the handle does not create an independent coordination domain.

## Core Types

### Tool Ops

`ToolOps` is the entry point for coordination. It contains:

- `locks`: an `Arc<Mutex<HashMap<String, Arc<tokio::sync::Mutex<()>>>>>` that lazily creates one Tokio mutex per tool agent identifier.
- `state`: an `Arc<Mutex<OpState>>` containing the busy and released sets.

`ToolOps` implements `Clone` and `Default`. The default value starts with an empty registry and no busy or released tools.

### Tool Lock

`ToolLock` represents ownership of a per-tool mutex acquired by `try_lock`. It retains the tool identifier, the shared `ToolOps` handle, and an owned Tokio mutex guard.

A `ToolLock` is an intermediate state. Callers can either:

- Convert it to a `ToolOpGuard` with `mark_busy` when the operation should be externally visible as an update.
- Drop it without marking the tool busy when mutual exclusion is needed without setting the update flag.

### Tool Op Guard

`ToolOpGuard` is the scoped busy-operation guard. It retains the owned mutex guard and clears the busy state when dropped. Its `Drop` implementation also records the tool in the released set.

This RAII design makes cleanup happen on normal return and during unwinding, provided the guard is not intentionally leaked.

### Busy Tools

`BusyTools` is a cloneable view over the shared operation state. Its `any` method reports whether the busy set is non-empty at the time of the call.

### Busy

`Busy` is the failure marker returned when `try_lock` cannot immediately acquire the requested tool's mutex. It indicates contention, not a configuration or transport failure.

## Public Operations

| Operation | Behavior | Result |
| --- | --- | --- |
| `try_lock(tool_agent_id)` | Lazily obtains the tool's mutex and attempts a non-blocking acquisition. | `ToolLock` on success or `Busy` on contention. |
| `is_busy(tool_agent_id)` | Checks whether the identifier is in the busy set. | Boolean. |
| `any_busy()` | Checks whether at least one tool is busy. | Boolean. |
| `busy_tools()` | Creates a shared busy-state view. | `BusyTools`. |
| `BusyTools::any()` | Checks the current shared busy set. | Boolean. |
| `ToolLock::mark_busy()` | Marks the tool busy and converts the lock into a scoped update guard. | `ToolOpGuard`. |

The implementation also exposes crate-visible release coordination:

- `is_released(tool_agent_id)` checks whether a tool has a release marker.
- `take_released(tool_agent_id)` checks and removes that marker atomically while holding the state mutex.

These methods allow other code in the same crate to detect a guard release and consume the notification exactly once.

## Lock Acquisition And Lifecycle

A normal update lifecycle is:

1. A workflow calls `try_lock` with the target tool agent identifier.
2. `ToolOps` creates or retrieves the mutex associated with that identifier.
3. `try_lock_owned` attempts immediate acquisition.
4. If another operation owns the mutex, the call returns `Busy` without waiting.
5. On success, the caller receives `ToolLock`.
6. `mark_busy` inserts the identifier into the busy set and returns `ToolOpGuard`.
7. The workflow performs its update while the guard retains the mutex.
8. Dropping the guard removes the identifier from the busy set, adds it to the released set, and releases the mutex.

```mermaid
flowchart TD
    Start["Operation Requested"] --> Attempt["try_lock"]
    Attempt --> Available{"Lock Available?"}
    Available -->|"No"| BusyResult["Return Busy"]
    Available -->|"Yes"| ToolLockNode["Return ToolLock"]
    ToolLockNode --> Mark["mark_busy"]
    Mark --> Active["Insert Tool ID Into Busy Set"]
    Active --> Work["Perform Tool Operation"]
    Work --> Drop["Drop ToolOpGuard"]
    Drop --> Clear["Remove Tool ID From Busy Set"]
    Clear --> Release["Insert Tool ID Into Released Set"]
    Release --> Unlock["Release Per-Tool Mutex"]
```

## Concurrency Model

### Per-Tool Isolation

The lock registry uses the string value of `tool_agent_id` as the key. Operations for different identifiers use different Tokio mutexes and can proceed independently. Operations for the same identifier contend on the same mutex.

### Non-Blocking Contention

`try_lock` does not await. It uses Tokio's owned `try_lock` operation, so a caller must decide how to handle `Busy`, such as retrying, deferring work, or reporting that an operation is already in progress.

### Shared Clones

`ToolOps::clone` copies the `Arc` handles. A clone therefore observes and participates in the locks and state created by every other clone. This is essential when separate services coordinate through independently held handles.

### Poisoned Standard Mutexes

The registry and operation state use `std::sync::Mutex`. Every access recovers from poisoning with `PoisonError::into_inner`, allowing coordination to continue with the contained data after a panic while a standard mutex was held.

The per-tool operation mutex is a Tokio mutex and is held through an owned guard. The source does not provide a blocking wait path or a lock-registry cleanup path.

## Busy State And Release State

Busy state and lock ownership are deliberately separate concepts:

- Holding `ToolLock` proves exclusive ownership of the per-tool mutex.
- Calling `mark_busy` publishes the operation in the busy set.
- Dropping `ToolLock` without `mark_busy` releases mutual exclusion without publishing a busy update.
- Dropping `ToolOpGuard` clears busy state and records a release event.

The released set is not automatically cleared by `Drop`. It is consumed through `take_released`, which removes one identifier and returns whether a marker existed. This supports a one-shot notification pattern for code that needs to wake or relaunch a parked workflow after an update finishes.

```mermaid
sequenceDiagram
    participant Workflow as Tool Workflow
    participant Ops as ToolOps
    participant Mutex as Per-Tool Mutex
    participant State as Operation State

    Workflow->>Ops: try_lock(tool_agent_id)
    Ops->>Mutex: try_lock_owned()
    Mutex-->>Ops: Owned mutex guard
    Ops-->>Workflow: ToolLock
    Workflow->>Ops: mark_busy()
    Ops->>State: Insert tool ID into busy set
    Workflow->>Workflow: Perform update
    Workflow->>Ops: Drop ToolOpGuard
    Ops->>State: Remove tool ID from busy set
    Ops->>State: Insert tool ID into released set
    Ops->>Mutex: Release owned mutex guard
```

## Integration Pattern

A caller that needs an update to be visible should keep the returned guard in the scope covering the complete operation:

```rust
let lock = tool_ops.try_lock(tool_agent_id)?;
let _update_guard = lock.mark_busy();

// Perform the complete tool operation while the guard is alive.
```

The exact error conversion and retry policy belong to the caller. The Tool Ops module only reports immediate contention and manages the lifetime of the coordination state.

For a short critical section that should not be reported as a busy update, the caller can retain `ToolLock` directly:

```rust
let _lock = tool_ops.try_lock(tool_agent_id)?;

// Perform a mutually exclusive operation without setting busy state.
```

## Operational Considerations

### Guard Lifetime

The busy flag is cleared when `ToolOpGuard` is dropped, not when the underlying workflow function returns by some external convention. Callers should avoid storing the guard longer than the operation it protects, and should not drop it before the update has actually completed.

### Identifier Consistency

Coordination is keyed by exact string equality. All participating workflows must use the same canonical tool agent identifier. Differences in casing, whitespace, or formatting create separate lock entries and do not prevent concurrent operations.

### Memory Characteristics

The lock registry lazily adds an `Arc<tokio::sync::Mutex<()>>` for each identifier encountered. The shown implementation does not remove unused entries, so long-lived processes that encounter an unbounded number of identifiers may retain registry entries.

Busy and released sets contain identifiers only while their corresponding state is active or awaiting consumption. The release marker should be consumed by the crate-level workflow that handles release notifications.

### Failure And Recovery

A `Busy` result is an expected concurrency outcome. It should generally be handled as a defer, retry, or coalescing decision rather than treated as a tool failure. Once the owning guard is dropped, the release marker provides a signal that a waiting workflow can use to reconsider its work.

## Relationship To The Client

Tool Ops is a coordination primitive inside the Rust OpenFrame client library. It is adjacent to tool lifecycle services such as installation, restart, update, and execution, but it does not own those workflows. Those services are responsible for acquiring the lock at the appropriate boundary and for deciding whether an operation should be marked busy.

At runtime, the tenant consumes this implementation through the upstream OpenFrame OSS Library artifact. The tenant repository publishes the client-facing application artifacts, while the Tool Ops implementation remains part of the upstream client library source.

## Source And Provenance

- **Implementation repository:** OpenFrame OSS Library
- **Implementation file:** `clients/openframe-client/src/services/tool_ops.rs`
- **Source revision:** `7a569d782b661df3a80986fb78063b66ec1c244b`
- **Consumed artifact:** `openframe_agent_lib`
- **Source link:** [Tool Ops implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_ops.rs)
