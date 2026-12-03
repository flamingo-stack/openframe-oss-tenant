# Result Store Ledger

The Result Store Ledger is the delivery-state journal for the OpenFrame client result store. It records the lifecycle of command or task deliveries, preserves the result message that must be published, and keeps enough state to recover safely after an agent restart.

The module is implemented by the `openframe_agent_lib` artifact consumed by the OpenFrame client. Its source is [`ledger.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/result_store/ledger.rs).

## Purpose And Scope

Result Store Ledger coordinates three related concerns:

- **Delivery lifecycle tracking:** It records whether a delivery is in flight, deferred, waiting for restart, or settled.
- **Restart and ownership recovery:** It converts interrupted work into failed results and identifies deferred work that no longer has an owner.
- **Durable result publication:** It writes settled `DeliveryResultMessage` values to the result outbox through the surrounding Result Store.
- **Sequence protection:** It remembers the latest applied sequence for a delivery type and target on a specific machine registration.
- **Retention:** It removes expired terminal records and unreadable records while preserving active in-flight work for explicit restart recovery.

The module does not itself perform network publication. The result outbox runner and a `ResultPublisher` are responsible for delivering queued records. The ledger makes those records durable and repeatable until the outbox pipeline handles them.

## Position In The Client

The module belongs to the client service layer beneath the broader `openframe-client-core` module. It collaborates with the Result Store core, the result outbox run manager, delivery result models, and services that receive or settle delivery work.

```mermaid
flowchart LR
    Producer["Delivery Producer"] -->|"accept or settle"| Ledger["Result Store Ledger"]
    Ledger --> Store["Result Store"]
    Store --> Outbox["Durable Result Outbox"]
    Outbox --> Runner["Result Outbox Run Manager"]
    Runner --> Publisher["Result Publisher"]
    Publisher --> Backend["OpenFrame Backend"]
    Restart["Client Restart"] -->|"recover deliveries"| Ledger
    Sequence["Delivery Sequence Consumer"] -->|"read or record sequence"| Ledger
```

The ledger is therefore a consistency boundary between local work ownership and backend-visible outcomes. A delivery can be settled locally before publication succeeds, and the outbox can retry publication without losing the terminal state.

## Core Data Model

### Delivery Reference

A `DeliveryRef` identifies the logical work being tracked:

| Field | Meaning |
| --- | --- |
| `delivery_type` | Delivery category, serialized on the wire as `type`. |
| `target_id` | Target entity associated with the delivery. |
| `dispatch_id` | Unique dispatch identifier and primary ledger key. |
| `sequence` | Optional ordering value supplied by the producer. |

A `DeliveryResultMessage` combines the reference with a `DeliveryResult` outcome and an optional error description. Settled messages are stored in the ledger and, when appropriate, written to the result outbox under a key derived from `dispatch_id`.

### Ledger State

`LedgerState` is serialized using snake case and has four variants:

| State | Meaning | Normal transition |
| --- | --- | --- |
| `InFlight` | The client has accepted the delivery and work is currently owned. | `AwaitingRestart`, `Deferred`, or `Settled` |
| `AwaitingRestart` | Work was deliberately left for restart-related settlement. | `Settled` |
| `Deferred` | Work is no longer being actively processed, but may still be owned by another client operation. | `Settled` when ownership is lost |
| `Settled(message)` | A terminal result has been recorded. | Terminal |

Each ledger row also stores the delivery subject and `updated_at_secs`. The subject is needed to recreate the result publication entry when a delivery is settled after recovery.

### Applied Sequence

Sequence state is stored separately from delivery state. An `AppliedSequence` contains:

- `machine_id`, which scopes the sequence to a client registration or machine identity.
- `sequence`, which is the greatest sequence accepted for that delivery key.

The sequence key is the combination of `delivery_type` and `target_id`. The `dispatch_id` is not part of this key because sequence ordering applies to the logical delivery stream rather than to one dispatch instance.

## Storage Layout

The module uses two `redb` tables in the `ResultStore` database:

| Table | Key | Value | Role |
| --- | --- | --- | --- |
| `delivery_ledger` | `dispatch_id` | JSON-encoded ledger record | Durable lifecycle and terminal-result state |
| `delivery_sequence` | `delivery_type:target_id` | JSON-encoded applied sequence | Duplicate and out-of-order sequence protection |

The surrounding `ResultStore` owns the optional database handle and provides the asynchronous database execution boundary. Ledger operations use read transactions for queries and write transactions for mutations, committing each mutation before returning success.

```mermaid
flowchart TD
    API["Ledger API"] --> DB["ResultStore Database"]
    DB --> LedgerTable["delivery_ledger"]
    DB --> SequenceTable["delivery_sequence"]
    LedgerTable --> Record["LedgerRecord JSON"]
    SequenceTable --> Applied["AppliedSequence JSON"]
    Record --> OutboxEntry["delivery:dispatch_id"]
```

## Delivery Lifecycle

### Accepting Work

`delivery_accept` creates or replaces the row for a `dispatch_id`. The caller supplies the subject, `DeliveryRef`, and initial `LedgerState`, normally `InFlight`. The method stamps the current time and commits the row in a write transaction.

The method does not enqueue a result because acceptance represents work beginning, not work completion.

### Leaving Active Work

`delivery_await_restart` and `delivery_defer` both operate only on rows currently in `InFlight`:

1. Load the row by dispatch identifier.
2. Check that its state is still `InFlight`.
3. Change it to `AwaitingRestart` or `Deferred`.
4. Refresh `updated_at_secs`.
5. Commit the change.

The state guard prevents a late transition from overwriting a result that has already been settled.

### Settling Work

`delivery_settle` stores a terminal result and queues it for publication. `delivery_record` stores a terminal result without queueing it, for cases where the result was already published directly. Both paths retain the settled row so repeated observations of the same dispatch can be answered consistently.

For queued settlement, the outbox key is `delivery:<dispatch_id>`. The outbox value is the serialized `DeliveryResultMessage`, and the ledger row stores the same message inside `LedgerState::Settled`.

```mermaid
stateDiagram-v2
    [*] --> InFlight
    InFlight --> AwaitingRestart: delivery_await_restart
    InFlight --> Deferred: delivery_defer
    InFlight --> Settled: delivery_settle
    AwaitingRestart --> Settled: settle_awaiting_restart
    Deferred --> Settled: settle_orphaned
    InFlight --> Settled: recover_deliveries
    Settled --> [*]
```

## Restart And Ownership Recovery

### Interrupted Work

`recover_deliveries` selects every `InFlight` row and settles it as `Failed` with the fixed error text `interrupted by agent restart`. This makes a process restart visible to the backend rather than leaving work permanently ambiguous.

If the store is disabled, recovery is a no-op and returns zero. Otherwise, the method returns the number of deliveries that it settled and emits an informational log when at least one delivery was interrupted.

### Awaiting Restart

`delivery_settle_awaiting_restart` selects rows that are both:

- in `AwaitingRestart`, and
- associated with the requested delivery type.

It settles each selected row with the supplied result and optional error. The method returns the `DeliveryRef` values that were changed, allowing the caller to correlate the recovery action with its work queue.

### Orphaned Deferred Work

`delivery_settle_orphaned` handles deferred rows after the caller determines which dispatches are still owned. It selects rows that are:

- in `Deferred`,
- for the requested delivery type, and
- absent from the supplied set of owned dispatch identifiers.

Selected rows become failed with the fixed error text `the agent lost the work it took on`. This allows the backend to retry work that no longer has a local owner.

```mermaid
sequenceDiagram
    participant Client as Client Process
    participant Ledger as Result Store Ledger
    participant Outbox as Result Outbox
    participant Backend as OpenFrame Backend
    Client->>Ledger: accept delivery as InFlight
    Client->>Ledger: defer or await restart
    Client->>Ledger: process restarts
    Client->>Ledger: settle selected rows as Failed
    Ledger->>Outbox: write delivery result
    Outbox->>Backend: publish result
    Backend-->>Outbox: acknowledge publication
```

## Sequence Handling

`applied_sequence` reads the sequence row for a delivery type and target. It returns the stored sequence only when the stored `machine_id` matches the requested machine. If no row exists or the machine identity differs, it returns `0`.

Returning `0` for a missing or mismatched registration means a new registration does not inherit ordering state from a previous machine identity. The caller can therefore accept the first sequence for that registration.

`record_applied_sequence` writes a sequence only when it is newer than the currently stored sequence for the same machine. An equal or lower sequence is ignored. If the stored row belongs to another machine, the new machine and sequence replace it.

```mermaid
flowchart TD
    Start["Receive Delivery Sequence"] --> Read["Read type and target sequence"]
    Read --> Match{"Machine ID matches?"}
    Match -->|"No"| Accept["Treat applied sequence as 0"]
    Match -->|"Yes"| Compare["Compare incoming sequence"]
    Accept --> Apply["Apply incoming sequence"]
    Compare --> Newer{"Incoming sequence is newer?"}
    Newer -->|"Yes"| Apply
    Newer -->|"No"| Ignore["Keep stored sequence"]
    Apply --> Record["Record machine and sequence"]
```

## Retention And Corruption Behavior

Before settled rows are written or selected for bulk settlement, the module runs `prune_expired_ledger`:

- Terminal rows older than `DELIVERY_LEDGER_TTL_SECS` are removed.
- Unreadable rows are removed.
- `InFlight` rows are never removed by age, because restart recovery must be able to settle them explicitly.

After bulk or normal queued settlement, the module also invokes the Result Store's capacity pruning through `prune_over_cap`. The retention policy therefore has both time-based cleanup for terminal ledger rows and store-capacity cleanup for accumulated results.

A ledger value that cannot be deserialized is treated as absent by lookup and is logged as an unreadable entry. This is a compatibility choice: a newer client may have written a record that an older client cannot decode, particularly after rollback. The cleanup pass removes such entries instead of allowing one malformed row to block the entire ledger scan.

## Public Operations

| Operation | Effect | Return value |
| --- | --- | --- |
| `delivery_accept` | Records a delivery with a caller-provided initial state. | Unit result |
| `delivery_state` | Reads the current state by dispatch identifier. | Optional `LedgerState` |
| `delivery_await_restart` | Moves active work to `AwaitingRestart`. | Unit result |
| `delivery_defer` | Moves active work to `Deferred`. | Unit result |
| `delivery_settle` | Stores and queues a terminal result. | Unit result |
| `delivery_record` | Stores a terminal result without queueing it. | Unit result |
| `recover_deliveries` | Fails all active rows interrupted by restart. | Number settled |
| `delivery_settle_awaiting_restart` | Settles restart-waiting rows of one delivery type. | Settled delivery references |
| `delivery_settle_orphaned` | Fails deferred rows not present in the active ownership set. | Settled delivery references |
| `applied_sequence` | Reads sequence state for a delivery stream and machine. | Sequence, or `0` |
| `record_applied_sequence` | Stores only a newer sequence for the machine. | Unit result |

All operations return `anyhow::Result` and therefore expose database, serialization, and transaction failures to their callers.

## Interaction With The Result Outbox

The ledger uses the Result Store core's outbox writer rather than publishing directly. This separation provides a durable handoff:

1. Serialize the `DeliveryResultMessage`.
2. Write it under `delivery:<dispatch_id>` when queueing is requested.
3. Store the same message in the ledger as `Settled`.
4. Let the `ResultOutboxRunManager` obtain pending entries.
5. Use a `ResultPublisher` to publish raw or acknowledged messages.
6. Retain or remove the outbox entry according to the result store's delivery policy.

This ordering ensures that a successful local settlement is not lost merely because the client is offline or the publisher fails after the ledger transaction commits.

## Operational Considerations

- **Restart ordering:** Invoke `recover_deliveries` during client startup after the Result Store is available and before treating old in-flight work as active.
- **Ownership reconciliation:** Supply the complete set of currently owned dispatch identifiers to `delivery_settle_orphaned`; an incomplete set can intentionally cause work to be marked failed.
- **Machine identity:** Keep machine identifiers stable for a registration. A changed identifier deliberately resets the sequence baseline.
- **Duplicate delivery:** Use `delivery_state` and the persisted `dispatch_id` to avoid treating a repeated dispatch as new work.
- **Offline operation:** Do not interpret a successful ledger write as proof that the backend has received the result. Publication remains the responsibility of the outbox runner.
- **Retention tuning:** The effective terminal-record lifetime is controlled by `DELIVERY_LEDGER_TTL_SECS`; changing it affects cleanup of settled and deferred recovery records, not active in-flight rows.

## Failure And Compatibility Boundaries

The module is designed to fail the individual operation when its transaction or serialization work fails. It does not silently convert database failures into delivery failures. By contrast, unreadable persisted rows are intentionally isolated and treated as absent so the rest of the ledger remains usable.

The implementation also relies on the surrounding Result Store for database availability. When that store is disabled, recovery and bulk recovery methods return an empty result, while operations that require `with_db` surface the store's normal database availability behavior.

## Summary

Result Store Ledger is the durable state machine behind client delivery reliability. It records ownership, preserves terminal outcomes, recovers interrupted or orphaned work, protects ordered delivery streams, and hands results to the durable outbox. Its central invariant is that an active row is never aged out automatically, while terminal outcomes remain available long enough for duplicate handling and reliable publication.
