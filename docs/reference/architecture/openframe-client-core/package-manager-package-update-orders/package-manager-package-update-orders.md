# Package Manager Package Update Orders

## Introduction

The Package Manager Package Update Orders module is the durable coordination layer for package-update requests handled by the OpenFrame client. It accepts update messages, applies sequence and dispatch deduplication, orders work by urgency, prevents replacement of an install that is already running, and records enough completion history to make retries safe across process restarts.

The module is implemented by the `OrderStore` type and its associated `Order`, `Ending`, and `Submitted` types. It is part of the `openframe_agent_lib` artifact supplied by the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/package_update/orders.rs), and runs inside this repository's OpenFrame client service.

## Purpose And Scope

The module owns the lifecycle of a package-update order, but it does not perform the package-manager operation itself. Its responsibilities are to:

- Persist pending orders as JSON so they survive a client restart.
- Associate every accepted request with its delivery references.
- Reject updates without a delivery sequence.
- Distinguish new requests, attached redeliveries, stale sequences, failed-dispatch repeats, and package-level supersession.
- Prioritize manual updates ahead of automatic updates, then select older orders first.
- Mark the one order currently being installed so a later request for the same package waits instead of interrupting it.
- Wake the package-update worker when the order set changes.
- Return the deliveries that must receive a terminal result when an order finishes.

The package-update runner, status reporting, and package-manager execution are neighboring responsibilities in the client. This module supplies their durable order state and completion decisions rather than duplicating those concerns.

## Architectural Position

`OrderStore` sits between message delivery and the package-update worker. Incoming `PackageUpdateMessage` values arrive with a `DeliveryRef`; the store converts them into persisted `Order` values. The worker queries pending orders, claims an order for installation, performs the package operation, and calls `finish` with either `Ending::Done` or `Ending::Retry`.

```mermaid
flowchart LR
    MessageBus["Package Update Delivery"] -->|"PackageUpdateMessage and DeliveryRef"| Store["OrderStore"]
    Store -->|"persisted pending orders"| Disk["Atomic JSON File"]
    Store -->|"changed notification"| Worker["Package Update Worker"]
    Worker -->|"pending, get, start_installing"| Store
    Worker -->|"finish with terminal outcome"| Store
    Store -->|"delivery references"| Results["Delivery Result Handling"]
```

The store is local to one client process. Its mutable state is protected by a mutex, while `Notify` provides asynchronous change signaling to the worker. The persisted representation excludes the transient `installing` marker because an in-progress installation must be reconsidered after a restart.

## Core Types

### Order

`Order` is the persisted description of one accepted request. It describes what should be installed and the delivery history that led to the request, not the package manager's internal progress.

| Field | Meaning |
| --- | --- |
| `request_id` | Stable identifier for the logical update request. |
| `sequence` | Delivery sequence used to reject older replays after completion. |
| `source` | Whether the request is manual or automatic, plus source metadata. |
| `package` | Package identity and matching information. |
| `mode` | Requested update behavior. |
| `countdown_seconds` | Resolved countdown used for force-style updates. |
| `received_at` | Arrival time used as the secondary ordering key. |
| `revision` | Incremented when a newer version of the same pending request replaces its parameters. |
| `deliveries` | Every distinct dispatch that must be answered when the order ends. |

A resend of a pending request can add a delivery reference without changing the order. A newer sequence for the same request updates the order's package, source, mode, and countdown, and increments `revision`.

### Ending

`Ending` describes the result from the delivery engine's perspective:

- `Done` means the request is complete and must not be run again for the same or an older sequence. This covers a successful install, an already-current package, or a permanent refusal.
- `Retry` carries a `FailReason` and message. The order can be run again, but only under a new dispatch. Existing dispatches are remembered as failed and are not re-executed.

### Submitted

`submit` reports how the incoming delivery was handled:

| Result | Meaning |
| --- | --- |
| `Accepted` | A new order was accepted, or a pending order received a newer sequence. |
| `Attached` | A redelivery was attached to an existing pending request without changing its parameters. |
| `AlreadyFailed` | The dispatch ID already belongs to a failed attempt. |
| `Stale` | The request sequence is no newer than a completed sequence for that request. |
| `Superseded(Order)` | A new order replaced another pending order for the same package. The returned order supplies the displaced deliveries for reporting. |

## State Model

The internal `Orders` value contains four meaningful collections or markers:

- `machine_id` identifies the client instance whose orders are loaded. A changed machine ID clears the previous machine's pending, finished, and failed history while preserving the transient install marker.
- `pending` contains accepted orders waiting to run or currently being installed.
- `finished` retains up to 100 request IDs and their applied sequences for stale-sequence protection.
- `failed` retains up to 100 dispatch IDs that already received a failed outcome.
- `installing` identifies the request currently being installed. It is deliberately not serialized.

The normal lifecycle is:

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Installing: start_installing
    Installing --> Completed: finish Done
    Installing --> RetryableFailure: finish Retry
    Pending --> Superseded: newer same-package order
    Superseded --> [*]
    Completed --> [*]
    RetryableFailure --> [*]
    Pending --> Pending: resend or newer sequence
```

A superseded order is removed from `pending` and returned by `submit`, allowing the caller to report its displaced deliveries. An order being installed cannot be superseded by a later request for the same package; the later order is queued behind it.

## Submission Algorithm

`OrderStore::submit` performs the following steps atomically with respect to other store operations:

1. Extract the delivery sequence. A missing sequence produces an error and does not create an order.
2. Load the current state under the mutex and clone it as a candidate next state.
3. Validate the machine identity. If the identity changed, replace the old durable order state with a new state for the current machine.
4. Reject a dispatch ID already present in `failed` as `AlreadyFailed`.
5. Find a pending order with the same request ID and a completed sequence for that request, if one exists.
6. Reject a non-pending request whose sequence is less than or equal to its completed sequence as `Stale`.
7. If a matching pending request exists, attach a new dispatch reference once, then either keep the existing order as `Attached` or apply the newer sequence as `Accepted`.
8. If no matching request exists, remove a pending order for the same package unless that order is currently installing.
9. Append the new order and return `Accepted` or `Superseded`.
10. Atomically write the candidate state, replace the in-memory state, notify one waiting worker, and return the result.

The store persists before publishing the new in-memory state. Therefore, a successful `submit` has durable state before the worker is notified.

```mermaid
flowchart TD
    Start["Incoming Package Update"] --> Sequence{"Has delivery sequence?"}
    Sequence -->|"No"| Reject["Return error"]
    Sequence -->|"Yes"| Machine["Check machine identity"]
    Machine --> Dispatch{"Dispatch already failed?"}
    Dispatch -->|"Yes"| Failed["Return AlreadyFailed"]
    Dispatch -->|"No"| Request{"Matching pending request?"}
    Request -->|"Yes"| Compare["Compare request sequence"]
    Compare -->|"Not newer"| Attach["Attach delivery and return Attached"]
    Compare -->|"Newer"| Revise["Replace request fields and increment revision"]
    Request -->|"No"| Stale{"Completed sequence is newer or equal?"}
    Stale -->|"Yes"| Old["Return Stale"]
    Stale -->|"No"| Package["Find pending order for same package"]
    Package --> Running{"Is matching order installing?"}
    Running -->|"Yes"| Queue["Keep it and queue new order"]
    Running -->|"No"| Replace["Remove matching order as Superseded"]
    Queue --> Persist["Persist and notify worker"]
    Replace --> Persist
    Attach --> Persist
    Revise --> Persist
```

## Ordering And Scheduling

`pending(machine_id)` returns an empty list for a different machine identity. For the active machine, it clones and sorts orders using `Order::priority`:

1. Manual source before automatic source.
2. Earlier `received_at` before later arrivals.
3. `request_id` as a deterministic final tie breaker.

The returned values are clones, so callers cannot mutate store state without using the store's methods. `get(request_id)` performs a direct lookup among pending orders and returns a cloned order when found.

The package-update worker can wait on `changed()`. Every successful submission and every completion notifies one waiter. Notifications are not persisted, but a notification made before a waiter begins waiting is retained by Tokio's `Notify` behavior, so a change is not lost merely because the worker was between polling and waiting.

## Installation Claiming And Completion

`start_installing(request_id)` checks that the request is still pending and, if so, records it as the current installation. It returns `false` when the request was replaced before the worker claimed it. This check prevents a worker from executing an order that no longer exists.

`stop_installing()` clears the transient marker without changing durable order history. It is useful when installation control must be released independently of terminal completion.

`finish(request_id, ending)` removes the request and returns all delivery references collected for it. The completion path differs by ending:

- For `Done`, the request ID and its final sequence are added to `finished`. A later delivery with the same or an older sequence becomes `Stale`.
- For `Retry`, every dispatch ID attached to the order is added to `failed`. A repeated delivery cannot run the failed attempt again, while a new dispatch can submit a new attempt.

Both memories are bounded to `FINISHED_MEMORY`, which is 100 entries. Older entries are drained from the front once the limit is exceeded. The method updates memory even if persistence of the finished state fails. The implementation logs that persistence failure and continues, which means the in-memory process avoids a retry loop while a later restart may re-run the order once from the last durable state.

```mermaid
sequenceDiagram
    participant Bus as Delivery Source
    participant Store as OrderStore
    participant Worker as Package Update Worker
    participant Disk as JSON State File
    Bus->>Store: submit message and delivery
    Store->>Disk: atomic_write pending order
    Store-->>Worker: changed notification
    Worker->>Store: pending machine ID
    Worker->>Store: start_installing request ID
    Worker->>Worker: execute package update
    Worker->>Store: finish request with Done or Retry
    Store->>Disk: persist completion memory
    Store-->>Bus: delivery references to settle
```

## Persistence And Restart Behavior

`load(path)` reads the JSON state with `read_json_or_quarantine`. If the file is absent, invalid, or cannot be read, the store logs a warning and starts with an empty `Orders` value. A malformed file is handled by the shared file utility's quarantine behavior rather than being allowed to prevent client startup.

Writes use `atomic_write` and pretty-printed JSON. The persisted state includes the machine ID, pending orders, finished request history, and failed dispatch history. The `installing` field is skipped during serialization, so after a restart no order is incorrectly considered actively installed. Pending work remains available for the worker to resume.

The store deliberately uses a bounded replay memory rather than an unbounded journal. This limits local state growth, while the delivery references on each order preserve the fan-out needed to answer every dispatch associated with a request.

## Concurrency And Consistency

The state mutex serializes reads and writes to `Orders`. Methods that mutate state generally clone the current value, make and persist a candidate, then replace the guarded value. This pattern avoids exposing a partially persisted transition.

The mutex is recovered from poisoning with `PoisonError::into_inner`, allowing subsequent operations to inspect the state after a panic in another holder. The asynchronous `changed` notification is separate from the mutex and is used only to wake the worker. It does not carry the order data, so the worker must query the store after waking.

The module does not hold the mutex while running an installation or while waiting for external work. Package execution therefore remains outside the store's critical section, and the `installing` marker provides the necessary package-level coordination.

## Failure And Replay Semantics

| Situation | Store behavior | Operational effect |
| --- | --- | --- |
| Missing delivery sequence | Returns an error | No order is accepted. |
| Duplicate dispatch while pending | Returns `Attached` | One logical order answers multiple deliveries once. |
| Older sequence after completion | Returns `Stale` | The package update is not run again. |
| Same failed dispatch repeated | Returns `AlreadyFailed` | A failed delivery cannot cause an execution loop. |
| New dispatch after a retryable failure | Accepts a new attempt | The caller can deliberately retry. |
| New request for a queued same-package order | Returns `Superseded` | The latest request replaces obsolete queued work. |
| New request while same package is installing | Queues the new order | The active install is allowed to finish first. |
| State file read failure | Starts empty and logs a warning | Startup continues, but durable pending history is unavailable. |
| Completion write failure | Keeps the in-memory transition and logs a warning | The current process avoids looping, while restart recovery may repeat once. |
| Machine identity change | Drops prior machine order state | Orders are not carried between machines. |

## Integration Responsibilities

The surrounding package-update components should use this module in the following way:

- The command or message handler supplies the delivery reference, message, receive time, machine ID, and resolved countdown to `submit`.
- The package-update run manager waits for `changed`, calls `pending`, and selects the first order according to the store's priority policy.
- Before invoking package-manager logic, the runner calls `start_installing` and honors a `false` result by abandoning the stale work item.
- After execution, the runner maps the package operation to `Ending::Done` or `Ending::Retry` and calls `finish`.
- The delivery or status layer uses the returned `DeliveryRef` values to settle each dispatch exactly once.

This separation keeps package selection and replay protection in one place while leaving package-manager behavior, status formatting, and transport concerns to their respective modules.

## Invariants

The implementation maintains these important invariants:

1. A persisted pending order has at least one delivery reference because orders are created from an accepted delivery.
2. A dispatch ID is not appended twice to one pending order.
3. A completed request sequence is remembered only for a bounded period and only for requests that ended with `Done`.
4. A retryable completion marks its existing dispatches failed instead of allowing the same dispatch to run again.
5. At most one request ID is recorded in `installing` at a time.
6. A pending order currently marked as installing is not removed by package-level supersession.
7. The store does not publish a successful state transition to the worker until the candidate state has been written.
8. Orders from a different machine identity are never returned by `pending`.

## Source Reference

The implementation documented here is the `orders.rs` source file in the OpenFrame OSS Library at [openframe-oss-lib `orders.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/package_update/orders.rs). The module is consumed by this repository through the pinned OpenFrame client artifact rather than being implemented locally.
