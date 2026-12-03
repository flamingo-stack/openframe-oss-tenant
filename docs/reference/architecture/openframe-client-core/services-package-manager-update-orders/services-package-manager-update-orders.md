# Services Package Manager Update Orders

## Overview

The Services Package Manager Update Orders module is the durable order book for package-update requests handled by the OpenFrame client. It accepts update messages, applies request sequencing and duplicate-dispatch rules, queues work by priority, coordinates the currently installing package, and records enough terminal history to make retries safe across process restarts.

The module is implemented by the `orders` module in the upstream `openframe_agent_lib` artifact. In this repository, that artifact is consumed by the OpenFrame client runtime. The implementation source is [orders.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/package_update/orders.rs).

This module deliberately stores an order's intent and delivery references, not the progress of the package-manager command itself. Execution and update orchestration belong to the surrounding package-manager update services; the order store provides their durable coordination boundary.

## Responsibilities

The module has five primary responsibilities:

- **Accept requests:** Validate that each delivery has a sequence and classify it as accepted, attached, stale, already failed, or superseding another order.
- **Persist intent:** Atomically write pending orders and terminal memory to a JSON file so accepted work can survive a client restart.
- **Schedule work:** Return pending orders in manual-first, oldest-first order.
- **Protect the active install:** Mark one request as installing so a newer request for the same package is queued behind the active operation rather than replacing it.
- **Settle deliveries:** Return every delivery associated with a request when it ends, while remembering completed sequences and failed dispatch identifiers.

## Position in the Package Update Flow

The module sits between message handling and package-manager execution. A command handler or package-update run manager submits a `PackageUpdateMessage`. The store decides whether the request changes the queue. The update worker observes changes, selects an order, marks it as installing, performs the package operation, and finishes the order with either `Ending::Done` or `Ending::Retry`.

```mermaid
flowchart LR
    Message["Package Update Message"] --> Submit["OrderStore.submit"]
    Submit --> Decision{"Accepted or ignored?"}
    Decision -->|"Accepted, attached, or superseded"| Queue["Durable pending order queue"]
    Decision -->|"Stale or already failed"| End["No new installation"]
    Queue --> Pending["OrderStore.pending"]
    Pending --> Worker["Package Update Worker"]
    Worker --> Start["start_installing"]
    Start --> Install["Package Manager Installation"]
    Install --> Finish["finish"]
    Finish --> Delivery["Delivery Results"]
    Finish --> History["Finished or failed-dispatch memory"]
    History --> Submit
```

## Core Data Model

### Order

`Order` is the persisted representation of one accepted request. It contains:

- `request_id`: Logical identity of the update request.
- `sequence`: Monotonic sequence used to reject old re-sends for a completed request and to replace a pending request with newer intent.
- `source`: Origin and kind of the update, including whether it is manual or automatic.
- `package`: Package identity and matching information used for same-package supersession.
- `mode`: Requested update mode.
- `countdown_seconds`: Resolved countdown, particularly for force-style updates.
- `received_at`: Arrival timestamp used as the secondary scheduling key.
- `revision`: Incremented when a pending request receives newer intent. A re-send with no newer sequence does not change it.
- `deliveries`: Delivery references that must receive an outcome when the order ends.

An order describes **what should be done**, not how far installation has progressed. Runtime-only installation ownership is maintained separately by `OrderStore`.

### OrderStore

`OrderStore` owns:

- `path`: JSON persistence location.
- `state`: Mutex-protected `Orders` state.
- `changed`: Tokio `Notify` signal for workers waiting for queue changes.

The private `Orders` value contains the machine identifier, pending orders, completed request sequences, failed dispatch identifiers, and the request currently installing. The installing request is intentionally skipped during serialization because it represents a transient runtime fact.

### Terminal Outcomes

`Ending` has two meanings:

- `Done`: The request needs no re-run because it completed, was already current, or was permanently refused.
- `Retry`: A failure may be fixed by a later dispatch. The previous dispatches are remembered as failed, and the request must be submitted again under a new dispatch to run again.

### Submission Results

`Submitted` makes queue decisions explicit:

| Result | Meaning |
| --- | --- |
| `Accepted` | A new request was queued, or a pending request was updated with a newer sequence. |
| `Attached` | A delivery was added to an existing pending request without changing its intent. |
| `AlreadyFailed` | The delivery identifier was previously failed and cannot start the request again. |
| `Stale` | The request sequence is not newer than a completed sequence for the same request. |
| `Superseded(Order)` | A pending order for the same package was replaced and returned to the caller for its delivery handling. |

## Submission Semantics

### Machine Isolation

`submit` associates the store with a machine identifier. When a non-empty stored machine identifier differs from the incoming identifier, the store drops the previous machine's pending, finished, and failed request memory and starts a fresh logical state for the new machine. The transient installing marker is preserved while the state is reconstructed.

This prevents a reused order file from applying another machine's request history to the current machine.

### Sequence Handling

Every package update delivery must contain a sequence. Missing sequences produce an error before the request is accepted.

For a request that is already pending:

1. The delivery is added once, based on its dispatch identifier.
2. A sequence less than or equal to the pending sequence produces `Attached`.
3. A higher sequence replaces the request's source, package, mode, countdown, and sequence, increments `revision`, and produces `Accepted`.

For a request that is no longer pending:

- A sequence less than or equal to the remembered completed sequence produces `Stale`.
- Otherwise, a new order is created.

This separates logical request identity from individual delivery identity. Multiple deliveries can wait on one order, but each dispatch is retained for one eventual answer.

### Same-Package Supersession

When a new request has no existing request with the same `request_id`, the store searches pending orders for a matching package. A matching pending order is removed and returned as `Superseded`.

The currently installing order is excluded from this replacement search. It is allowed to finish independently; the new request remains queued afterward. This avoids changing the intent of an operation whose package-manager process has already started.

### Duplicate Failed Dispatches

When `finish` ends an order with `Ending::Retry`, every delivery attached to that order is added to the failed-dispatch memory. A later submission carrying one of those dispatch identifiers returns `AlreadyFailed` and does not execute the order again.

A retry therefore requires a new dispatch identifier. This prevents redelivery loops while still allowing an operator or server to issue a deliberate retry.

## Scheduling and Installation Ownership

`pending` returns only orders belonging to the requested machine identifier. It sorts a cloned list using `Order::priority`:

1. Manual source before automatic source.
2. Earlier `received_at` before later arrivals.
3. Lexicographically smaller `request_id` as a deterministic tie-breaker.

`start_installing` records the request identifier only if it is still pending. It returns `false` when a newer request already replaced the target order. `stop_installing` clears the marker.

The marker is used during submission to protect the active package installation from same-package supersession. It is not persisted, so a restart does not claim that an installation is still running. The surrounding update worker must reconstruct its work from the durable pending queue.

```mermaid
flowchart TD
    Ready["Pending orders"] --> Sort["Manual first, then oldest"]
    Sort --> Select["Worker selects request"]
    Select --> Mark["start_installing"]
    Mark -->|"Still pending"| Active["Installation is active"]
    Mark -->|"No longer pending"| Discard["Selection is obsolete"]
    Active --> NewRequest["New request for same package"]
    NewRequest --> Wait["Keep active order, queue new order"]
    Active --> Stop["stop_installing"]
    Stop --> Finish["finish with Done or Retry"]
```

## Persistence and Recovery

### Loading

`OrderStore::load` reads the configured JSON path with `read_json_or_quarantine`. If the file is absent, malformed, or otherwise unreadable, the store logs a warning and starts with default state. A successfully parsed file reports the number of loaded pending orders.

The use of quarantine-aware JSON reading prevents a corrupt state file from blocking client startup. The trade-off is that an unreadable order file can cause pending work to be reconstructed as empty, so operational logs should be retained when investigating unexpected reprocessing.

### Atomic Writes

Accepted submissions use `persist` before replacing the in-memory state. The serialized state is written through `atomic_write`, which prevents a partially written JSON file from becoming the durable state after a process or machine failure.

Completion persistence is best effort. `finish` updates memory and returns delivery references even if persistence fails, while logging the error. The implementation explicitly favors live-process correctness over blocking delivery settlement on a disk error. After a restart, an unsuccessfully persisted completion can be replayed once from the pending state.

### Bounded Terminal Memory

Completed request sequences and failed dispatch identifiers are each limited to `FINISHED_MEMORY`, which is 100 entries. Old entries are removed from the front when the limit is exceeded. This bounds the state file and mutex-protected memory while preserving a recent replay window.

## End-to-End Processing Flow

```mermaid
sequenceDiagram
    participant Source as Update Source
    participant Store as OrderStore
    participant Worker as Update Worker
    participant Pkg as Package Manager
    participant Results as Delivery Results

    Source->>Store: submit delivery and update message
    Store->>Store: validate sequence and classify request
    Store-->>Source: Submitted result
    Store-->>Worker: changed notification
    Worker->>Store: pending machine orders
    Worker->>Store: start_installing request
    Worker->>Pkg: install or update package
    Pkg-->>Worker: completion or retryable failure
    Worker->>Store: finish request with ending
    Store-->>Worker: delivery references
    Worker->>Results: settle each delivery
```

## Method Reference

### `load`

Creates an `OrderStore` from a path and loads prior `Orders` state. Loading never exposes a partially initialized store; unreadable state falls back to defaults.

### `submit`

Accepts a machine identifier, delivery reference, receive time, package-update message, and resolved countdown. It performs machine isolation, duplicate detection, sequence comparison, pending-order attachment or replacement, same-package supersession, persistence, and change notification.

### `pending`

Returns a sorted snapshot for a machine. It does not expose the internal vector, so callers can sort or inspect the result without holding the store mutex.

### `get`

Returns a cloned pending order by request identifier. It is useful when a worker needs the exact durable intent for one request.

### `start_installing`

Claims a pending request for installation in memory. The return value lets the caller distinguish a valid claim from an order superseded before execution began.

### `stop_installing`

Clears the transient installation marker. Callers should use it when an installation attempt ends or is abandoned before `finish`.

### `finish`

Removes a pending request, updates terminal memory according to `Ending`, attempts persistence, notifies waiters, and returns all delivery references associated with the order. Unknown request identifiers produce an empty result.

### `changed`

Waits for the next queue mutation notification. Notifications are sent after successful submissions and after in-memory completion updates. Tokio `Notify` retains a permit when a change occurs before a worker begins waiting, preventing a missed wake-up.

## Concurrency and Consistency

All state transitions use the same mutex-protected `Orders` value. Submission clones the current state, applies the complete decision to the clone, persists the clone, and then swaps it into memory. This gives accepted submissions a persist-before-publish ordering.

Completion also works from a cloned state, but persistence errors are logged rather than returned because completion has already occurred from the worker's perspective. The mutex guard is released before `changed.notify_one()` so waiting workers are not woken while the state lock is still held.

The design provides process-local serialization and restart-oriented durability. It does not provide cross-process locking around the state file; only one client process should own a given order store path.

## Integration Boundaries

The module relies on shared client models and utilities:

- `PackageUpdateMessage` supplies request identity, package, source, and update mode.
- `DeliveryRef` supplies sequence and dispatch identity and connects an order to delivery settlement.
- `PackageRef::matches` determines whether two pending requests target the same package.
- `SourceKind` determines manual versus automatic scheduling priority.
- `FailReason` describes retryable completion failures.
- `atomic_write` and `read_json_or_quarantine` provide durable state-file handling.
- Tokio `Notify` wakes the package-update worker after queue mutations.

The sibling package-update run manager consumes this store to coordinate execution, while the package-update status component reports rejected or superseded requests. Those components are separate concerns: this module decides order identity and lifecycle, but it does not invoke a package manager, publish status messages, or settle delivery payloads itself.

## Operational Considerations

- Keep the order-state path on durable, writable storage.
- Treat a load warning as significant because the client may start without prior pending orders.
- Ensure only one client process owns a store path.
- Use a new dispatch identifier for an intentional retry after a retryable failure.
- Preserve delivery references until `finish` returns them to the caller.
- Handle a `false` result from `start_installing` as a race with supersession, not as an installation failure.
- Expect at most 100 recent completed sequences and 100 recent failed dispatch identifiers to be retained.
- Monitor persistence warnings after completion; the live process settles deliveries, but a restart may replay work when the completion could not be written.

## Design Summary

Services Package Manager Update Orders is a small state machine with durable intent, bounded replay memory, and explicit delivery fan-out. Its central invariant is that an active package installation is never superseded, while pending intent can be replaced by newer intent for the same package. Sequence checks prevent stale requests from reviving completed work, failed-dispatch memory prevents accidental retry loops, and change notifications keep the execution worker responsive without coupling queue storage to package-manager implementation details.
