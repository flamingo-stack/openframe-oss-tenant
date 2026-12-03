# Result Store Ledger

The Result Store Ledger is the delivery-tracking portion of the OpenFrame Client result store. It persists the lifecycle of dispatched work in a local `redb` database, records delivery outcomes in the result outbox, recovers work interrupted by an agent restart, and remembers the highest applied sequence for a delivery target. The implementation is provided by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs inside the OpenFrame Client.

Source implementation: [ledger.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/result_store/ledger.rs)

## Purpose and Scope

The module provides durable coordination between delivery processing and result publication. Its responsibilities are to:

- Record a delivery as accepted, in flight, deferred, awaiting restart, or settled.
- Persist a `DeliveryResultMessage` when work reaches a terminal state.
- Write settled results to the result outbox when they still need publication.
- Distinguish work interrupted by a client restart from work that has become orphaned.
- Recover delivery state after startup without treating a disabled result store as an error.
- Track the last applied sequence per delivery type and target for a machine registration.
- Remove old terminal ledger entries while retaining in-flight entries for restart recovery.

The module does not execute commands, publish messages directly, or decide which delivery is owned by a worker. Those responsibilities belong to the surrounding result-store, delivery-processing, and publisher services. The ledger records the decisions made by those services and supplies durable state for later recovery.

## Position in the Client

The Result Store Ledger is a child of the OpenFrame Client Core service layer. It extends `ResultStore`, whose database handle is optional so the result-store feature can be disabled or degraded. The result outbox runner is responsible for consuming persisted outbox entries through a `ResultPublisher`; the ledger itself only creates or updates those entries.

```mermaid
flowchart LR
    DeliveryWorker["Delivery processing"] -->|"accept or state change"| Ledger["Result Store Ledger"]
    Ledger -->|"persist state"| Database["redb delivery tables"]
    Ledger -->|"settled result"| Outbox["Result outbox"]
    Outbox -->|"published by"| Runner["Result outbox run manager"]
    Runner --> Publisher["Result publisher"]
    Ledger -->|"applied sequence"| Sequence["Delivery sequence table"]
```

The implementation is part of the pinned OpenFrame OSS Library dependency `openframe_agent_lib` version `v0.0.5`, consumed by this repository's OpenFrame Client. The ledger code is therefore assembled into the client rather than implemented in this repository's application modules.

## Persistent Data Model

The ledger uses two `redb` tables. Values are serialized with `serde_json`.

### Delivery Ledger

The `delivery_ledger` table is keyed by `dispatch_id`. Each value is a `LedgerRecord` containing:

- `subject`: the messaging subject used when a settled result is written to the outbox.
- `delivery`: a `DeliveryRef` containing the delivery type, target ID, dispatch ID, and optional sequence.
- `state`: the current `LedgerState`.
- `updated_at_secs`: the last state-change timestamp in seconds.

`DeliveryRef` supplies the identity needed to correlate a result with the backend dispatch. `DeliveryResultMessage` combines that reference with a terminal result and an optional error message.

### Delivery Sequence

The `delivery_sequence` table is keyed by the combination of delivery type and target ID:

```text
<delivery_type>:<target_id>
```

Its value is an `AppliedSequence` record containing the machine ID and the last applied integer sequence. A stored sequence is only returned when its machine ID matches the machine currently asking for it.

```mermaid
flowchart TD
    Dispatch["DeliveryRef"] --> DispatchKey["dispatch_id"]
    DispatchKey --> LedgerTable["delivery_ledger"]
    Dispatch --> SequenceKey["delivery_type + target_id"]
    SequenceKey --> SequenceTable["delivery_sequence"]
    LedgerTable --> Record["LedgerRecord"]
    SequenceTable --> Applied["AppliedSequence"]
```

## Delivery States

`LedgerState` is serialized using snake-case names and has four logical states:

| State | Meaning | Terminal |
| --- | --- | --- |
| `InFlight` | The client has accepted the delivery and work is currently owned or being processed. | No |
| `AwaitingRestart` | Processing has intentionally been left for restart-time settlement. | No |
| `Deferred` | Processing has been postponed and may later be identified as orphaned. | No |
| `Settled(DeliveryResultMessage)` | A terminal result has been recorded, including `Acked`, `Done`, or `Failed` and an optional error. | Yes |

The ledger does not overwrite an in-flight row when `delivery_await_restart` or `delivery_defer` is called unless the row is actually in `InFlight`. This protects later state transitions from changing a row that has already been settled or moved by another operation.

```mermaid
stateDiagram-v2
    [*] --> InFlight: delivery_accept
    InFlight --> AwaitingRestart: delivery_await_restart
    InFlight --> Deferred: delivery_defer
    InFlight --> Settled: delivery_settle
    AwaitingRestart --> Settled: delivery_settle_awaiting_restart
    Deferred --> Settled: delivery_settle_orphaned
    Settled --> Settled: repeat delivery_record
```

## Core Operations

### Accepting and Inspecting Deliveries

`delivery_accept` opens a write transaction, creates a `LedgerRecord`, and commits it under the delivery's dispatch ID. The caller supplies the subject, delivery reference, and initial state. This operation is the durable acceptance point.

`delivery_state` opens a read transaction and returns the state associated with a dispatch ID. Missing rows and rows that cannot be decoded are treated as absent by the internal reader. The operation returns no state when the result store is unavailable through the underlying database path.

### Leaving Work for Later

`delivery_await_restart` changes an in-flight record to `AwaitingRestart`. This state is used when the current process cannot finish the operation safely and wants startup recovery to settle it.

`delivery_defer` changes an in-flight record to `Deferred`. Deferred work remains associated with its delivery reference until a later ownership check determines whether another process still owns it.

Both operations use the shared `leave_in_flight` helper and update the timestamp only when the current state is exactly `InFlight`.

### Settling Results

`delivery_settle` stores a terminal message and queues it for publication. It also prunes the ledger when the operation completes.

`delivery_record` stores a terminal message for a result that has already been published directly. It preserves the settled ledger record for repeat or duplicate handling but does not create an outbox entry.

Both operations eventually use `store_settled`. That helper performs one write transaction which:

1. Prunes expired non-in-flight ledger records.
2. Optionally writes a result outbox entry using the key `delivery:<dispatch_id>`.
3. Stores the delivery as `Settled(message)` with a fresh timestamp.

This transaction couples the outbox write and ledger state update, so a queued settlement is persisted together with its corresponding terminal ledger record.

### Settling Restarted and Orphaned Work

`delivery_settle_awaiting_restart` selects records whose state is `AwaitingRestart` and whose delivery type matches the requested type. Each selected record is settled with the supplied result and optional error, and the function returns the affected `DeliveryRef` values.

`delivery_settle_orphaned` selects `Deferred` records of a requested delivery type whose dispatch IDs are not present in the supplied owned set. Those records are settled as `Failed` with the fixed error message `the agent lost the work it took on`. The owned set prevents the operation from failing work that is still actively owned.

`recover_deliveries` is the broad restart recovery operation. It selects every `InFlight` record, settles it as `Failed`, and uses the fixed error `interrupted by agent restart`. It returns the number of interrupted records. If the result store is disabled, it returns zero without attempting recovery.

```mermaid
sequenceDiagram
    participant Worker as Delivery worker
    participant Ledger as Result Store Ledger
    participant DB as redb
    participant Outbox as Result outbox
    participant Runner as Outbox runner

    Worker->>Ledger: delivery_accept
    Ledger->>DB: write InFlight record
    Worker->>Ledger: delivery_settle
    Ledger->>DB: write Settled record and outbox entry
    Runner->>Outbox: read pending result
    Runner-->>Worker: publication handled
```

## Restart Recovery Flow

Restart recovery intentionally treats an in-flight operation differently from deferred work. An in-flight row is evidence that the previous process was actively responsible for the delivery when it stopped, so `recover_deliveries` reports a failed result. Deferred rows are not settled by this method; they require a delivery-type-specific ownership check through `delivery_settle_orphaned`.

```mermaid
flowchart TD
    Startup["Client startup"] --> Recover["recover_deliveries"]
    Recover --> SelectInflight["Select InFlight rows"]
    SelectInflight --> Interrupted["Settle as Failed"]
    Interrupted --> QueueInterrupted["Write result outbox entries"]
    Startup --> Ownership["Check deferred ownership"]
    Ownership --> Owned["Dispatch ID is owned"]
    Ownership --> Orphaned["Dispatch ID is not owned"]
    Orphaned --> FailOrphaned["Settle as Failed"]
    Owned --> KeepDeferred["Keep Deferred state"]
```

## Sequence Protection

The sequence methods provide per-target monotonicity for delivery streams.

`applied_sequence` looks up the key derived from a delivery type and target ID. If no sequence has been recorded, or if the stored machine ID differs from the supplied machine ID, it returns `0`. A zero value means that no sequence was applied for this registration and the caller may accept any sequence.

`record_applied_sequence` writes a sequence only when the existing record is absent, belongs to another machine, or contains a lower sequence. If the same machine already has an equal or higher sequence, the write is ignored. This makes repeated or out-of-order sequence updates idempotent at the ledger boundary.

```mermaid
flowchart TD
    Incoming["Incoming delivery sequence"] --> Lookup["Read delivery_sequence"]
    Lookup --> SameMachine{{"Same machine?"}}
    SameMachine -->|"No"| AcceptAny["Return 0 to caller"]
    SameMachine -->|"Yes"| Compare{{"Incoming sequence is newer?"}}
    Compare -->|"No"| Ignore["Keep stored sequence"]
    Compare -->|"Yes"| Persist["Persist newer sequence"]
```

The sequence table key does not include the machine ID, but the stored machine ID is part of the value. A registration on a different machine therefore does not inherit the previous machine's sequence value.

## Retention and Corrupt Records

The ledger applies the configured `DELIVERY_LEDGER_TTL_SECS` retention period to records that are not in flight. During ledger writes and settlement scans, `prune_expired_ledger` removes terminal, deferred, or awaiting-restart records whose `updated_at_secs` is older than the configured TTL.

In-flight entries are deliberately excluded from TTL expiration. They remain available for restart recovery rather than disappearing while work may still be active.

If a ledger value cannot be decoded as the current `LedgerRecord` format, the implementation logs a warning and treats it as unreadable. Such entries are removed during pruning and are treated as absent during direct lookup. This behavior supports rollback or downgrade scenarios where a newer client wrote a format an older client cannot read.

## Transaction and Failure Boundaries

The module performs database work through the asynchronous `ResultStore::with_db` boundary and uses `redb` read or write transactions for individual operations. Write operations commit explicitly before returning success.

Important boundaries are:

- `delivery_accept`, state changes, sequence updates, and settlement updates are durable only after their write transaction commits.
- A queued settlement writes the outbox entry and settled ledger record in the same database transaction.
- Outbox publication is outside this module. A successful ledger settlement means the result was persisted for publication, not necessarily delivered to the remote backend.
- A disabled result store causes recovery and delivery-type settlement methods to return empty or zero results rather than failing because no database is available.
- Pruning is invoked after settlement and before selected settlement records are rewritten, so old terminal data does not grow without bound.

## Component Responsibilities

| Component | Responsibility in the Result Store Ledger flow |
| --- | --- |
| `ResultStore` | Owns the optional database handle and supplies the database execution boundary. |
| `LedgerState` | Represents the persisted delivery lifecycle. |
| `DeliveryRef` | Identifies delivery type, target, dispatch, and optional sequence. |
| `DeliveryResultMessage` | Carries a terminal result and optional error for persistence and publication. |
| `ResultOutboxRunManager` | Runs the separate process that publishes results persisted by settlement operations. |
| `DELIVERY_LEDGER` | Stores per-dispatch delivery state and timestamps. |
| `DELIVERY_SEQUENCE` | Stores the latest applied sequence per delivery type and target. |

## Operational Considerations

When diagnosing delivery behavior, inspect the dispatch ID first because it is the primary key in the delivery ledger and the suffix of the outbox key. Then determine whether the row is in flight, deferred, awaiting restart, or settled. For sequence-related behavior, inspect the delivery type, target ID, and machine ID together; a matching numeric sequence alone is not sufficient when the registration machine has changed.

A settled row indicates that the client recorded a terminal outcome locally. It does not by itself prove that a remote consumer received the result. Publication is performed by the result outbox runner after the ledger has persisted the outbox entry.

## Summary

The Result Store Ledger is a durable state machine for client-side delivery results. It combines dispatch identity, lifecycle state, restart-aware recovery, monotonic sequence tracking, retention, and transactional outbox creation. By keeping in-flight work until it can be explicitly recovered and by making terminal result recording idempotent at the dispatch and sequence boundaries, it allows the OpenFrame Client to resume safely across restarts and transient publication failures.
