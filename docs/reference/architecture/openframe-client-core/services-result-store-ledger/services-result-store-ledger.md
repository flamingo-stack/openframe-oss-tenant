# Services Result Store Ledger

## Introduction

The Services Result Store Ledger module is the durable delivery-state journal used by the OpenFrame client result store. It records the lifecycle of command or work deliveries, preserves the subject needed to publish a result, and coordinates recovery when the client restarts or loses ownership of deferred work.

The module is implemented in the OpenFrame OSS Library and consumed by this repository's OpenFrame client. Its source is [`ledger.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/result_store/ledger.rs).

The ledger is intentionally coupled to the result-store outbox rather than being a standalone message broker. A state transition to a terminal result writes both the settled ledger record and, when appropriate, an outbox entry in one redb write transaction. This design lets the outbox runner publish results after a process restart without losing the delivery decision.

## Purpose And Responsibilities

The Services Result Store Ledger module is responsible for:

- Persisting delivery records keyed by `dispatch_id`.
- Tracking whether a delivery is in flight, waiting for restart, deferred, or settled.
- Converting work that was interrupted by an agent restart into failed delivery results.
- Converting abandoned deferred work into failed results so the backend can retry it.
- Settling work that was deliberately held until restart.
- Recording and reading per-registration applied sequence numbers.
- Writing settled results to the result-store outbox when publication is still required.
- Expiring old terminal ledger records while retaining in-flight records for restart recovery.
- Treating records written by an incompatible newer version as unreadable rather than allowing them to corrupt normal operation.

It does not execute commands, publish messages directly, or decide whether a delivery is accepted by the backend. Those responsibilities belong to the surrounding client services, delivery models, result store, and outbox runner.

## Position In The Client

The module is a child of the OpenFrame client services area and is part of the `openframe_agent_lib` artifact supplied by OpenFrame OSS Library version `v0.0.5`. At runtime, the client combines this ledger with the result-store core and the result outbox run manager.

The result-store core owns the redb database and outbox primitives. The ledger adds delivery-specific tables and lifecycle operations. The result outbox run manager consumes queued settled results and sends them through a `ResultPublisher` implementation. Delivery result models provide the wire-level delivery reference and result message.

```mermaid
flowchart LR
    CommandService["Client Work Service"] -->|"accept delivery"| Ledger["Services Result Store Ledger"]
    Ledger -->|"persist state"| Database["redb Result Store"]
    Ledger -->|"settle result"| Outbox["Result Store Outbox"]
    Outbox --> Runner["Result Outbox Run Manager"]
    Runner --> Publisher["Result Publisher"]
    Publisher --> Backend["Backend Delivery Endpoint"]
    Ledger -->|"read and write sequence"| Sequence["Delivery Sequence Table"]
```

## Data Model

### Delivery Reference

Each ledger record contains a `DeliveryRef` with these fields:

| Field | Meaning |
| --- | --- |
| `delivery_type` | The delivery category. It is serialized on the wire as `type`. |
| `target_id` | The target or registration-specific identity for the delivery. |
| `dispatch_id` | The unique delivery identifier and primary ledger key. |
| `sequence` | An optional ordering number supplied by the producer. |

The ledger also stores the delivery's subject and the time of the latest state change. The subject is retained so recovery-generated results can be placed on the correct outbox subject even if the original work is no longer running.

### Ledger Record

A private `LedgerRecord` has four persisted values:

| Value | Purpose |
| --- | --- |
| `subject` | Messaging subject used when the settled result is queued. |
| `delivery` | The complete `DeliveryRef`. |
| `state` | Current `LedgerState`. |
| `updated_at_secs` | Unix timestamp used for terminal-record retention. |

Records are serialized as JSON bytes in the `delivery_ledger` redb table. The record key is `dispatch_id`.

### Ledger States

`LedgerState` is serialized using snake-case names and has four variants:

- `InFlight`: the client owns the delivery and work is still active.
- `AwaitingRestart`: the delivery is no longer active in this process and is intentionally waiting for restart-related settlement.
- `Deferred`: the delivery has been released by the current worker but remains recoverable until ownership is resolved.
- `Settled(DeliveryResultMessage)`: the delivery has a terminal result, including the original delivery reference, result status, and optional error text.

```mermaid
stateDiagram-v2
    [*] --> InFlight
    InFlight --> AwaitingRestart: delivery_await_restart
    InFlight --> Deferred: delivery_defer
    InFlight --> Settled: restart recovery
    AwaitingRestart --> Settled: delivery_settle_awaiting_restart
    Deferred --> Settled: delivery_settle_orphaned
    InFlight --> Settled: delivery_settle
    Settled --> [*]
```

The transition helpers only change a record from `InFlight` to `AwaitingRestart` or `Deferred`. If the record is missing or is already in another state, the operation is a no-op and still commits successfully. This prevents a late transition from overwriting a terminal decision.

### Applied Sequence

The `delivery_sequence` table stores an `AppliedSequence` record containing:

- `machine_id`: the registration or machine identity that applied the sequence.
- `sequence`: the greatest sequence accepted for that identity and delivery key.

The sequence key is composed as `delivery_type:target_id`. A sequence is therefore scoped to a delivery type and target, with the machine identity used to determine whether the stored value belongs to the current registration.

## Storage Layout

The module defines two redb tables:

| Table | Key | Value |
| --- | --- | --- |
| `delivery_ledger` | `dispatch_id` | Serialized `LedgerRecord` |
| `delivery_sequence` | `delivery_type:target_id` | Serialized `AppliedSequence` |

The result outbox uses a derived key of the form `delivery:dispatch_id`. Ledger settlement and outbox insertion occur in the same write transaction when the result must still be published. This gives the result store a durable handoff boundary: after a successful commit, the settled state and the queued result agree.

The underlying `ResultStore` may be disabled or unavailable in a degraded configuration. Operations that explicitly check `enabled()` return an empty result or zero in that case, while ordinary database operations propagate their `Result` error to the caller.

## Public Operations

### Delivery Acceptance And State Inspection

#### `delivery_accept`

Creates or replaces the ledger record for a delivery. The caller supplies the subject, `DeliveryRef`, and initial `LedgerState`; the method stamps `updated_at_secs` with the current time and commits the record.

This operation is the normal entry point for registering work before execution. Because the record is keyed by `dispatch_id`, accepting the same identifier again replaces the prior serialized record.

#### `delivery_state`

Reads a record by `dispatch_id` and returns its state. A missing record returns `None`. An unreadable JSON record is also treated as absent after a warning is emitted.

### Leaving Active Work

#### `delivery_await_restart`

Moves an in-flight delivery to `AwaitingRestart`. This is useful when work should not be settled immediately but should be resolved by a later restart-aware path.

#### `delivery_defer`

Moves an in-flight delivery to `Deferred`. Deferred rows remain visible to later ownership reconciliation. They are not immediately reported as failed.

Both methods use the private `leave_in_flight` helper, which conditionally updates only records currently in `InFlight`.

### Settling Results

#### `delivery_settle`

Stores a terminal `DeliveryResultMessage`, queues it in the result outbox, and prunes the ledger if it exceeds the result store's configured capacity. The method is used when the result has not yet been published directly.

#### `delivery_record`

Stores a terminal result without adding a new outbox entry. It is intended for a result that was already published directly, while retaining the settled ledger row for duplicate handling and later state inspection.

#### `delivery_settle_awaiting_restart`

Selects `AwaitingRestart` records matching a supplied delivery type, settles each with the supplied result and optional error, and returns the affected `DeliveryRef` values. Each selected row also produces a queued outbox result.

#### `delivery_settle_orphaned`

Selects `Deferred` records of a supplied delivery type whose `dispatch_id` is not present in the caller's `owned` set. These deliveries are marked failed with the fixed error message `the agent lost the work it took on`, allowing the backend to run them again.

The `owned` set is evaluated by `dispatch_id`; it represents work still owned by the current reconciliation pass.

### Restart Recovery

#### `recover_deliveries`

When the result store is enabled, selects every `InFlight` record and settles it as failed with the fixed error message `interrupted by agent restart`. It returns the number of affected deliveries and logs the count when at least one delivery was recovered.

In-flight rows are deliberately exempt from TTL pruning. This ensures that a process restart can still find and settle work that was active when the previous process stopped.

```mermaid
flowchart TD
    Start["Client Starts"] --> Enabled{{"Result Store Enabled?"}}
    Enabled -->|"no"| Done["Return zero recovered deliveries"]
    Enabled -->|"yes"| Scan["Scan delivery_ledger"]
    Scan --> Select["Select InFlight records"]
    Select --> Settle["Create failed result"]
    Settle --> Queue["Write settled row and outbox entry"]
    Queue --> Count["Return recovered count"]
```

### Applied Sequence Operations

#### `applied_sequence`

Reads the sequence for a delivery type and target. If no sequence exists, or if the stored sequence belongs to a different `machine_id`, it returns `0`. The zero value means that no sequence was applied for the current registration and any sequence can be accepted.

#### `record_applied_sequence`

Persists a sequence for the delivery key unless an existing record for the same machine has an equal or newer sequence. This makes recording idempotent and prevents sequence regression. A record for a different machine is replaced by the new machine's value.

## Settlement And Outbox Flow

The normal settlement path is transactional:

1. Begin a redb write transaction.
2. Prune expired or unreadable non-in-flight ledger records.
3. If queuing is enabled, write a serialized `DeliveryResultMessage` to the outbox under `delivery:dispatch_id`.
4. Write the ledger record with `LedgerState::Settled` and a fresh timestamp.
5. Commit the transaction.
6. Prune entries over the result-store capacity after the transaction completes.

The same flow is used by direct settlement and by recovery helpers. The difference is the selection predicate and the result status supplied by the caller.

```mermaid
sequenceDiagram
    participant Worker as Client Worker
    participant Ledger as Services Result Store Ledger
    participant DB as redb Database
    participant Runner as Result Outbox Run Manager
    participant Backend as Backend
    Worker->>Ledger: delivery_accept
    Ledger->>DB: Store InFlight record
    Worker->>Ledger: delivery_settle
    Ledger->>DB: Write outbox entry and Settled record
    DB-->>Ledger: Commit succeeds
    Runner->>DB: Read pending outbox entry
    Runner->>Backend: Publish DeliveryResultMessage
    Backend-->>Runner: Publish outcome
```

A directly published result follows `delivery_record` instead. It writes only the settled ledger record and does not enqueue a duplicate outbox message.

## Retention And Corruption Handling

The `prune_expired_ledger` helper runs during writes that settle results. It removes records when either of these conditions is true:

- The serialized record cannot be decoded.
- The record is not `InFlight` and its age exceeds `DELIVERY_LEDGER_TTL_SECS`.

The retention clock uses `updated_at_secs` and the current Unix time with saturating subtraction. In-flight records are never removed by this TTL pass because they are needed by restart recovery.

If JSON decoding fails, the module logs a warning containing the dispatch identifier and treats the record as absent. This behavior supports rollback compatibility: a binary that cannot understand a newer record does not attempt to interpret partial state. The next pruning pass can remove the unreadable row.

## Failure And Idempotency Semantics

- Database and serialization failures are returned through `anyhow::Result`.
- State transitions out of `InFlight` are conditional, so repeated or late transition calls do not overwrite settled state.
- Repeated sequence recordings do not lower the stored sequence for the same machine.
- Recovery settlement is repeat-safe because only matching non-settled states are selected.
- `delivery_settle` may queue a result and then prune over-capacity entries after commit; capacity pruning is separate from the atomic settlement transaction.
- `delivery_record` preserves a directly published result without causing a second publication.
- An unreadable ledger row does not crash a read; it is logged and interpreted as absent.
- Disabled storage causes restart and reconciliation operations to return empty outcomes rather than attempting persistence.

## Integration With Neighboring Client Services

The module's closest collaborators in the module tree are:

- **Services Result Store Core**: supplies `ResultStore`, database access, outbox writing, timestamps, capacity handling, and recovery primitives.
- **Services Result Outbox Run Manager**: drains queued settled results and invokes the configured `ResultPublisher`.
- **Services Delivery Results**: provides the client-side sink that receives or forwards delivery outcomes.
- **Models Delivery**: defines `DeliveryRef`, `DeliveryResult`, and `DeliveryResultMessage`, which are the ledger's durable payload types.
- **Services Execution** and other work services: create and complete work whose delivery lifecycle is recorded here.
- **Services Registration Processor** and registration-related services: establish the machine identity used by applied-sequence tracking.

These relationships describe runtime responsibilities only. The ledger does not require the caller to be a particular work-service implementation; it operates on the generic delivery reference, subject, and state supplied by the caller.

## Operational Guidance

When diagnosing a delivery that appears stuck:

1. Inspect the `dispatch_id` with `delivery_state`.
2. If the state is `InFlight`, determine whether the client has restarted or whether the owning worker is still active.
3. If the state is `AwaitingRestart`, run the delivery-type-specific restart settlement path.
4. If the state is `Deferred`, reconcile the current owned dispatch identifiers and settle orphaned records.
5. If the state is `Settled`, inspect the result outbox and the outbox run manager's publisher path rather than re-running the work immediately.
6. For ordering issues, compare `delivery_type`, `target_id`, `machine_id`, and the stored applied sequence.

The module exposes no network endpoint or command-line interface. Its observable behavior is the persisted ledger state, queued outbox entries, recovery logs, and returned delivery references or counts.

## Summary

The Services Result Store Ledger module provides the durable state machine behind client delivery reliability. It separates active work ownership from terminal result publication, preserves enough context to recover after restarts, prevents stale workers from overwriting newer decisions, and records sequence progress per delivery target and machine. Together with the result-store core and outbox runner, it forms the client-side reliability boundary between local execution and backend result delivery.
