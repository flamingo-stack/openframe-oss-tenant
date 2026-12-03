# Package Manager Package Update Orders

The Package Manager Package Update Orders module is the durable order store for package-update requests handled by the OpenFrame client. It accepts update messages, applies sequence and dispatch deduplication, preserves delivery references for later acknowledgements, and coordinates pending work with the package-update worker.

The implementation is supplied by the OpenFrame OSS Library and runs as part of the `openframe_agent_lib` client artifact consumed by OpenFrame OSS Tenant. The source is [`orders.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/package_update/orders.rs).

## Responsibilities

The module has five primary responsibilities:

- **Durable queuing:** Persist accepted orders with an atomic file write so pending work can be recovered after a client restart.
- **Request identity:** Track a request by its request ID and sequence number, while tracking each delivery dispatch that must eventually receive a result.
- **Ordering:** Expose manual orders before automatic orders, and older orders before newer orders within the same source class.
- **Coalescing:** Attach repeated deliveries to an existing pending request and replace an older pending request for the same package when appropriate.
- **Completion memory:** Remember recently completed sequences and failed dispatches to prevent stale or duplicate work.

The module stores *what should be done*, not the execution progress of the package manager. Installation execution, update policy, and status publication are handled by surrounding package-manager services.

## Position in the Client

Package update commands arrive through the client command-listener path and are represented by the package-update message model. The Package Manager Package Update Orders module then provides a persisted boundary between command intake and the package-update run manager.

```mermaid
flowchart LR
    CommandListener["Package Update Command Handler"] --> Message["Package Update Message"]
    Message --> Orders["Package Manager Package Update Orders"]
    Orders --> RunManager["Package Update Run Manager"]
    RunManager --> Installer["Package Manager Execution"]
    Installer --> Status["Package Update Status"]
    Status --> Delivery["Delivery Result Handling"]
    Orders --> Disk["Atomic JSON State"]
    Disk --> Orders
```

The surrounding components named in the module tree provide the following integration points:

- **Package Update Command Handler:** Receives command deliveries and submits them to the order store.
- **Package Update Run Manager:** Selects pending orders, marks an order as installing, executes the update, and calls `finish` with a terminal or retryable ending.
- **Package Update Status:** Reports rejected or superseded work and complements the delivery references returned by `finish`.
- **Package Manager Core:** Supplies package identity and package-manager abstractions used to compare package requests.
- **Package Update Models:** Supply `PackageUpdateMessage`, `PackageRef`, `UpdateSource`, `UpdateMode`, and failure-reason types.

## Architecture Overview

`OrderStore` owns synchronized in-memory state and a notification primitive. The serialized state is written to the configured path. The `installing` marker is intentionally transient: it prevents a replacement from interrupting an active installation but is not restored as an active install after restart.

```mermaid
flowchart TD
    Submit["submit"] --> Lock["Mutex-protected Orders"]
    Lock --> Validate["Validate Sequence and Identity"]
    Validate --> Deduplicate["Deduplicate or Attach"]
    Deduplicate --> Persist["Atomic Persist"]
    Persist --> Notify["Notify Waiting Worker"]
    Lock --> Pending["pending and get"]
    Lock --> Lifecycle["start_installing and finish"]
    Lifecycle --> Persist
    Load["load"] --> Read["Read or Quarantine JSON"]
    Read --> Lock
```

## Core Data Types

### Order

`Order` is the persisted representation of one accepted package-update request. It contains:

| Field | Purpose |
| --- | --- |
| `request_id` | Stable identity of the requested operation. |
| `sequence` | Monotonic request sequence used for stale-request detection. |
| `source` | Source and source kind, including manual or automatic origin. |
| `package` | Package identity and manager-specific reference. |
| `mode` | Requested update mode. |
| `countdown_seconds` | Resolved countdown used by a force-style operation. |
| `received_at` | Arrival time used for ordering within a source class. |
| `revision` | Incremented when a newer sequence updates an existing pending request. |
| `deliveries` | Dispatch references that must be answered when the order ends. |

The `revision` field is defaulted during deserialization for compatibility with older state files. A re-send that does not carry a newer sequence does not change the mode, countdown, or revision.

### Ending

`Ending` describes how the delivery engine views completion:

- `Done` means the request needs no further run. This includes successful installation, already-current packages, and permanent refusal.
- `Retry` carries a failure reason and message when a later dispatch may fix the problem. Existing deliveries are marked failed, and a new dispatch is required to run the request again.

### Submitted

`submit` returns a `Submitted` outcome that lets the caller distinguish intake behavior:

| Outcome | Meaning |
| --- | --- |
| `Accepted` | A new order was accepted, or a pending order was updated by a newer sequence. |
| `Attached` | A repeat delivery joined an existing pending request without changing its request data. |
| `AlreadyFailed` | The dispatch was previously recorded as failed and is not run again. |
| `Stale` | The sequence is no newer than a completed request with the same request ID. |
| `Superseded(Order)` | The new order was accepted and an older pending order for the same package was removed. |

## Submission Semantics

The `submit` operation is the module's main consistency boundary. It requires a sequence from the delivery reference and returns an error if the package update has no sequence.

```mermaid
flowchart TD
    Receive["Receive Delivery"] --> Sequence{{"Sequence present?"}}
    Sequence -->|"No"| Reject["Return Error"]
    Sequence -->|"Yes"| Machine["Check Machine Identity"]
    Machine --> Failed{{"Dispatch already failed?"}}
    Failed -->|"Yes"| Already["Already Failed"]
    Failed -->|"No"| Existing{{"Pending request exists?"}}
    Existing -->|"Yes"| Compare["Compare Sequences"]
    Compare -->|"Older or equal"| Attach["Attach Delivery"]
    Compare -->|"Newer"| Revise["Replace Request Data and Bump Revision"]
    Existing -->|"No"| Finished{{"Completed sequence is newer or equal?"}}
    Finished -->|"Yes"| Stale["Stale"]
    Finished -->|"No"| Replace["Replace Same-Package Pending Order"]
    Revise --> Save["Persist and Notify"]
    Attach --> Save
    Replace --> Save
```

### Machine Identity Isolation

The store records the machine ID alongside its orders. If a submission arrives for a different non-empty machine ID, the previous machine's pending, completed, and failed memories are discarded and a new state is started for the new machine. The transient installation marker is retained only as an in-memory field while the transition occurs.

This prevents a restored or reused state file from applying one machine's package-update history to another machine.

### Existing Request Handling

When the request ID is already pending:

1. The delivery is appended only if its dispatch ID is not already known.
2. A sequence less than or equal to the pending sequence produces `Attached`.
3. A newer sequence replaces the source, package, mode, countdown, and sequence, increments `revision`, and produces `Accepted`.

When the request ID is not pending, the store checks the recent completed list. A sequence less than or equal to the remembered completed sequence produces `Stale`.

### Same-Package Replacement

A new request with a different request ID can replace an older pending request when their package references match. The active installation is excluded from replacement: if the older request is currently marked by `start_installing`, it remains in control of the package until it finishes. A replaced order is returned in `Superseded(Order)` so the caller can report its outcome.

## Ordering And Concurrency

`pending(machine_id)` returns a snapshot, not a live view. Orders are sorted by `Order::priority`:

1. Manual source before automatic source.
2. Earlier `received_at` before later arrival.
3. Request ID as a deterministic tie-breaker.

All state access is protected by a mutex. If a mutex was poisoned, the implementation recovers the contained state rather than failing every later operation. Persistence is performed while the state transition is prepared, and successful submissions publish a notification after the new state has been installed.

The `changed` notification is edge-oriented for the worker: callers wait asynchronously, and a notification made while nobody is waiting is retained by Tokio's notification primitive until a waiter consumes it.

## Installation Lifecycle

The run manager uses three operations to coordinate execution:

- `start_installing(request_id)` marks a still-pending request as active and returns `true`. It returns `false` when the request was already removed or superseded.
- `stop_installing()` clears the active marker.
- `finish(request_id, ending)` removes the request, records completion memory, persists the resulting state on a best-effort basis, notifies waiters, and returns the delivery references owed a response.

```mermaid
sequenceDiagram
    participant Worker as Package Update Run Manager
    participant Store as Order Store
    participant File as State File
    Worker->>Store: pending(machine_id)
    Store-->>Worker: Ordered snapshot
    Worker->>Store: start_installing(request_id)
    Store-->>Worker: Accepted or not pending
    Worker->>Worker: Execute package update
    alt Permanent completion
        Worker->>Store: finish(request_id, Done)
        Store->>File: Persist finished sequence
        Store-->>Worker: Delivery references
    else Retryable failure
        Worker->>Store: finish(request_id, Retry)
        Store->>File: Persist failed dispatch IDs
        Store-->>Worker: Delivery references
    end
```

If `finish` cannot find the request, it clears the active marker when necessary and returns an empty delivery list. This makes completion idempotent from the caller's perspective without fabricating acknowledgements for an order that is no longer owned by the store.

## Persistence And Recovery

`load(path)` reads the state through `read_json_or_quarantine`. A valid file restores pending orders and recent completion memories. A missing, malformed, or quarantined file causes the store to log a warning and start with default state rather than preventing the client from starting.

Updates are serialized as pretty JSON and written through `atomic_write`. The persisted state includes:

- Machine ID.
- Pending orders.
- Recently completed request IDs and sequences.
- Dispatch IDs whose attempts failed.

The active `installing` request is skipped during serialization. Consequently, after a process restart, a previously active pending order is available for recovery and can be selected again by the worker. The implementation explicitly favors recovery after a crash over permanently losing an in-flight order.

The remembered completion and failed-dispatch lists are bounded to the most recent 100 entries by `FINISHED_MEMORY`. This limits state growth while preserving a recent stale-sequence and duplicate-failure window.

## Completion And Retry Behavior

```mermaid
flowchart LR
    Active["Active Order"] --> Result{{"Execution Result"}}
    Result -->|"Done"| Completed["Remember Request and Sequence"]
    Result -->|"Retry"| Failed["Remember Dispatch IDs as Failed"]
    Completed --> LateDone["Late Same-or-Older Sequence Becomes Stale"]
    Failed --> Repeat["Repeated Failed Dispatch Does Not Run"]
    Failed --> NewDispatch["New Dispatch May Submit a Retry"]
```

For `Done`, the request's sequence is remembered. A late delivery for the same request with an equal or older sequence is rejected as stale. For `Retry`, the order's existing dispatch IDs are remembered as failed, but the request is not placed back into the pending queue. A later retry must arrive as a new dispatch, which prevents an old delivery from creating an unbounded retry loop.

## Notifications And Worker Coordination

The store notifies the package-update worker after successful submission and after completion. The worker can combine `pending` snapshots with `changed().await` to avoid polling continuously:

1. Read the current pending snapshot.
2. Select the first eligible order.
3. Attempt `start_installing`.
4. Run the package operation.
5. Call `finish` and settle the returned deliveries.
6. Wait for the next change when no order is available.

The notification does not carry an order payload. The persisted and mutex-protected state remains the source of truth, which avoids losing an update when multiple changes occur close together.

## Failure Boundaries

The module deliberately treats different failures differently:

- **Missing sequence:** Submission fails immediately because stale-order protection cannot operate without a sequence.
- **State-file read failure:** Loading logs the problem and starts with an empty state.
- **State-file write failure during submission:** The submission returns an error and does not install the new in-memory state.
- **State-file write failure during finish:** The in-memory completion transition is retained and a warning is logged. A restart may therefore re-run a completed order once, which is safer than losing the pending transition in memory.
- **Mutex poisoning:** The poisoned state is recovered and reused.
- **Unknown completion request:** No delivery references are returned, preventing duplicate result settlement.

## Operational Considerations

- Place the order-state file in a directory writable by the client service and protected from other users.
- Preserve the file across normal client restarts if pending package updates must survive process replacement.
- Treat a quarantined or missing file as a recovery event: recent stale and failed-dispatch memory will be lost, while the client remains able to accept new work.
- Use the returned `Order` from `Superseded` to settle the displaced request; otherwise its deliveries can remain unresolved.
- Use the delivery references returned by `finish` to publish exactly one terminal response for each dispatch associated with the order.

## Component Reference

| Component | Role |
| --- | --- |
| `Order` | Serializable accepted package-update request. |
| `Ending` | Terminal or retryable completion classification. |
| `Submitted` | Intake decision returned by `submit`. |
| `OrderStore` | Synchronized, persisted order state and change notification. |
| `load` | Restores state from disk or initializes an empty store. |
| `submit` | Validates, deduplicates, coalesces, persists, and signals a request. |
| `pending` | Returns machine-scoped orders in execution priority order. |
| `get` | Looks up one pending request by request ID. |
| `start_installing` | Reserves a pending request for execution. |
| `stop_installing` | Clears the transient active-install marker. |
| `finish` | Removes an order, records completion memory, and returns owed deliveries. |
| `changed` | Awaits a state-change notification. |

## Source And Scope

This documentation describes the Rust implementation in the OpenFrame OSS Library at commit `7a569d782b661df3a80986fb78063b66ec1c244b`. In OpenFrame OSS Tenant, the implementation is executed through the consumed `openframe_agent_lib` artifact rather than being reimplemented in the tenant repository.
