# Result Store Core

Result Store Core is the durable result-persistence boundary used by the OpenFrame client. It records execution work before delivery, stores serialized outcomes in a local Redb database, recovers interrupted work after a restart, and exposes pending results to the outbox delivery loop.

The module is implemented by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is run by this repository's OpenFrame client. The verified implementation source is [result_store.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/result_store.rs).

## Purpose And Scope

Result Store Core addresses the reliability gap between script execution and message delivery:

- **Journal execution batches** before or during execution so an agent restart does not silently lose work.
- **Encode results within transport limits**, truncating standard output or standard error when necessary.
- **Persist an outbox entry** containing a destination subject and serialized payload.
- **Recover unfinished journal entries** into explicit failure outcomes after restart.
- **Expose pending entries** to the result outbox run manager for publication and eventual removal.
- **Degrade safely** to an in-memory-only mode when the local database cannot be opened.
- **Bound local storage** by pruning the oldest outbox entries after writes.

The module does not itself publish messages. Publication is abstracted by `ResultPublisher`; the result outbox run manager coordinates reading, publishing, acknowledgement, and removal.

## Position In The Client

Result Store Core is part of the OpenFrame client service layer. It works with the result outbox run manager, the result store ledger, execution result models, and the publisher abstraction.

```mermaid
flowchart LR
    Exec["Execution Service"] -->|"journal batch"| Store["Result Store Core"]
    Store -->|"persist unfinished work"| Journal["Execution Journal"]
    Exec -->|"complete result"| Store
    Store -->|"store subject and payload"| Outbox["Durable Outbox"]
    Outbox --> Manager["Result Outbox Run Manager"]
    Manager --> Publisher["Result Publisher"]
    Publisher -->|"publish and acknowledge"| Nats["NATS Delivery"]
    Manager -->|"settle or retry"| Ledger["Result Store Ledger"]
    Store -->|"recover after restart"| Recovery["Recovery Outcomes"]
    Recovery --> Outbox
```

The execution-facing parts of the client produce `RmmResult` values. The result store converts those values to bounded JSON bytes and persists them under a deterministic key. The delivery side consumes the outbox through the publisher interface. The ledger tracks delivery state separately from the journal and payload tables.

## Main Components

### ResultStore

`ResultStore` owns an optional shared Redb database handle:

```rust
pub struct ResultStore {
    db: Option<Arc<Database>>,
}
```

The optional handle is intentional. A successfully opened store is durable; a store that cannot be opened after quarantine and retry remains available as a non-durable object whose database operations return an error. Callers can inspect `enabled()` before relying on persistence.

The database is initialized with five tables:

| Table | Responsibility |
| --- | --- |
| `journal` | Tracks execution records that have not yet been converted into outbox results. |
| `outbox_meta` | Stores each pending key, destination subject, and creation timestamp. |
| `outbox_payload` | Stores the serialized result bytes for each pending key. |
| `delivery_ledger` | Stores delivery lifecycle state managed by the ledger companion. |
| `delivery_sequence` | Stores the applied delivery sequence managed by the ledger companion. |

`OUTBOX_META` and `OUTBOX_PAYLOAD` are deliberately separate. Metadata can be enumerated to discover pending work, while payload bytes are loaded only for a selected key.

### JournalRecord

`JournalRecord` captures the information needed to turn interrupted execution into a recoverable result:

| Field | Meaning |
| --- | --- |
| `subject` | Destination subject for the eventual result. |
| `execution_id` | Execution identity supplied by the execution workflow. |
| `schedule_id` | Optional schedule identity. |
| `machine_id` | Machine that ran or was expected to run the execution. |
| `script_id` | Optional script identity. |
| `started` | Whether execution had been marked as started. |
| `created_at_secs` | Creation time represented as Unix seconds. |

The `started` flag distinguishes work that was interrupted after starting from work that remained unstarted when the agent restarted.

### ResultPublisher

`ResultPublisher` is the transport adapter required by the outbox runner:

```rust
pub trait ResultPublisher: Send + Sync {
    fn publish_raw(&self, subject: &str, bytes: &[u8]) -> impl Future<Output = Result<()>> + Send;
    fn publish_acked(&self, subject: &str, bytes: &[u8]) -> impl Future<Output = Result<()>> + Send;
    fn max_payload(&self) -> impl Future<Output = Option<usize>> + Send;
}
```

The store only depends on this contract, not on a concrete NATS client. `publish_raw` supports non-acknowledged transport operations, `publish_acked` supports delivery-confirmed operations, and `max_payload` allows result encoding to honor the active transport limit.

### Result Store Ledger

The sibling Result Store Ledger component models delivery state with `LedgerState` values such as `InFlight`, `AwaitingRestart`, `Deferred`, and `Settled`. Result Store Core initializes the ledger tables, while ledger operations record acceptance, deferral, settlement, and recovery of delivery state. This separation keeps execution journaling and transport-delivery bookkeeping distinct.

### Result Outbox Run Manager

The Result Outbox Run Manager owns a shared `ResultStore`, a shared publisher, and a notification handle. It is the operational consumer of `pending_keys()`, `load_payload()`, and `remove()`. Result Store Core supplies durable storage and atomic mutations; the run manager supplies scheduling and publication policy.

## Storage Lifecycle

The normal lifecycle has two durable phases. First, execution is represented in the journal. Once an outcome is available, the outcome is written to the outbox and the journal record is removed in one write transaction.

```mermaid
stateDiagram-v2
    [*] --> Journaled
    Journaled --> Started: journal_mark_started
    Started --> Completed: complete
    Journaled --> Completed: complete
    Completed --> PendingOutbox: outbox metadata and payload saved
    PendingOutbox --> Published: publisher accepts result
    Published --> Removed: remove
    Removed --> [*]
    Journaled --> Recovered: agent restart
    Started --> Recovered: agent restart
    Recovered --> PendingOutbox: synthesized failure result
```

### Creating A Journal Batch

`journal_batch(execution_id, records)` inserts a group of `JournalRecord` values only when the execution does not already have a journal entry. Batch detection treats either the exact execution identifier or a key beginning with `execution_id:` as evidence that the batch exists. This makes repeated batch creation idempotent.

Each supplied record is serialized as JSON and inserted into the `journal` table under its caller-provided key. The entire insertion is committed as one Redb write transaction.

### Marking Work As Started

`journal_mark_started(key)` loads the record, sets `started` to `true`, serializes it, and replaces the existing value. If the key is absent, the operation commits without creating a new record.

This marker is important during recovery. A restarted agent reports different failure text depending on whether the execution had begun:

- `not executed: agent restarted earlier in batch`
- `interrupted by agent restart; outcome unknown`

### Completing Work

`complete(key, subject, bytes)` writes the outbox metadata and payload, then removes the corresponding journal entry within the same write transaction. This prevents the durable state from simultaneously presenting the same item as both unfinished execution and completed pending delivery.

`enqueue(key, subject, bytes)` writes an outbox entry without touching the journal. It is appropriate when the caller is already outside the journal-based execution transition.

## Result Encoding And Transport Limits

`payload_limit(max_payload)` converts an optional transport maximum into a usable result limit. If the publisher does not report a maximum, the store uses `NATS_PAYLOAD_FALLBACK_BYTES`. It subtracts `NATS_PAYLOAD_HEADROOM_BYTES` with saturating arithmetic so the application retains space for transport overhead.

`encode_result(result, max_bytes)` follows this strategy:

1. Serialize the complete `RmmResult` to JSON.
2. Return the complete JSON when it fits.
3. Clone the result and set its error to `output truncated: exceeded transport size limit`.
4. Shrink `stdout` by roughly one quarter plus one character at a time.
5. Once standard output is empty, shrink `stderr` using the same strategy.
6. Preserve valid UTF-8 boundaries while truncating.
7. Return the smallest serialized form available when no further output can be removed.

```mermaid
flowchart TD
    Start["RmmResult"] --> Encode["Serialize JSON"]
    Encode --> Fits{"Fits transport limit?"}
    Fits -->|"yes"| Full["Return complete bytes"]
    Fits -->|"no"| Mark["Set truncation error marker"]
    Mark --> Stdout{"stdout has content?"}
    Stdout -->|"yes"| ShrinkOut["Shrink stdout at UTF-8 boundary"]
    ShrinkOut --> Reencode["Serialize again"]
    Reencode --> Fits
    Stdout -->|"no"| Stderr{"stderr has content?"}
    Stderr -->|"yes"| ShrinkErr["Shrink stderr at UTF-8 boundary"]
    ShrinkErr --> Reencode
    Stderr -->|"no"| ReturnSmall["Return smallest available bytes"]
```

The algorithm prioritizes retaining the result envelope and error marker while reducing diagnostic output. It never cuts through the middle of a UTF-8 code point.

## Restart Recovery

`recover()` is a startup-oriented operation. When durability is disabled, it returns zero without attempting recovery. Otherwise it reads every journal record, creates an `RmmResult` with exit code `85`, zero execution time, empty output streams, and a restart-specific error, then calls `complete()` for each record.

The recovery result retains the original execution, machine, script, and schedule identifiers and uses the journal's original subject. Consequently, interrupted work becomes ordinary pending outbox work and can follow the same publication path as a normal result.

```mermaid
sequenceDiagram
    participant Client as "OpenFrame Client"
    participant Store as "Result Store Core"
    participant Journal as "Execution Journal"
    participant Outbox as "Durable Outbox"
    participant Runner as "Result Outbox Run Manager"

    Client->>Store: recover()
    Store->>Journal: read unfinished records
    Journal-->>Store: JournalRecord values
    Store->>Store: build restart failure results
    Store->>Outbox: complete each key and subject
    Store->>Journal: remove each recovered record
    Runner->>Store: pending_keys()
    Store-->>Runner: recovered pending results
```

## Outbox Operations

| Operation | Durable effect | Typical use |
| --- | --- | --- |
| `enqueue` | Writes metadata and payload, then prunes over-cap entries. | Add a result that is already ready for delivery. |
| `complete` | Writes metadata and payload and removes the journal key atomically. | Finish a journaled execution. |
| `pending_keys` | Enumerates keys and subjects from outbox metadata. | Discover work for the delivery loop. |
| `load_payload` | Reads one payload by key. | Load bytes immediately before publication. |
| `remove` | Deletes metadata and payload for a key. | Remove a settled or successfully delivered result. |
| `len` | Counts metadata entries. | Observe outbox size. |
| `prune_oldest` | Deletes oldest entries until only `keep_newest` remain. | Enforce capacity or perform maintenance. |

Outbox writes call `prune_over_cap()`, which keeps `OUTBOX_MAX_ENTRIES` newest entries. Pruning orders metadata by `created_at_secs` and removes both metadata and payload for each selected key. If pruning fails, the write remains committed and the failure is logged as a warning.

## Keys And Idempotency

`entry_key(execution_id, script_id)` produces a stable key:

- With a script identifier: `execution_id:script_id`
- Without a script identifier: `execution_id`

The same key is used to correlate journal entries and outbox entries. Batch detection separately recognizes the execution identifier prefix, allowing a batch containing multiple script-specific keys to be treated as already journaled.

Stable keys support retries and restart handling, but callers should still coordinate delivery settlement through the ledger and outbox runner rather than assuming that a write implies network delivery.

## Durability And Degraded Mode

`open_or_degrade(path)` first creates or opens the Redb database and initializes all required tables. If opening fails, it attempts to rename the existing file with a `.redb.corrupt` extension and retries creation. If the retry also fails, it logs the failure and returns a store with no database handle.

This behavior favors continued client operation over startup failure. The trade-off is explicit: in degraded mode, result persistence is unavailable and calls that require the database return `result store is not durable`. `enabled()` lets callers detect this condition.

All database work is moved to Tokio's blocking thread pool through `with_db()`. This prevents synchronous Redb transactions from blocking asynchronous client tasks. Database errors and task-join errors are propagated with context.

## Error And Capacity Semantics

- A missing database is reported as a durability error rather than silently creating an in-memory queue.
- A missing journal key passed to `journal_mark_started` is a no-op.
- A missing payload returns `None` from `load_payload`.
- Outbox metadata and payload are removed together by `remove`.
- Capacity pruning may discard the oldest pending results by design; the operation emits a warning with the number dropped.
- Recovery converts journal entries into explicit result failures instead of deleting them without notification.
- Result truncation is deterministic for a given result and byte limit, subject to JSON serialization output.

## Operational Flow

The following view summarizes the complete path from execution to delivery and restart recovery.

```mermaid
flowchart TD
    Batch["Execution batch"] --> JournalBatch["journal_batch"]
    JournalBatch --> Mark["journal_mark_started"]
    Mark --> Execute["Run script"]
    Execute --> Result["Build RmmResult"]
    Result --> Limit["payload_limit"]
    Limit --> Encode["encode_result"]
    Encode --> Complete["complete"]
    Complete --> Pending["Pending outbox"]
    Pending --> Discover["pending_keys"]
    Discover --> Load["load_payload"]
    Load --> Publish["ResultPublisher"]
    Publish --> Settle["Ledger settlement"]
    Settle --> Remove["remove"]
    Mark --> Restart["Agent restart"]
    Restart --> Recover["recover"]
    Recover --> Complete
```

## Related Module Responsibilities

The module tree identifies several adjacent components that participate in the overall workflow:

- **Result Store Ledger** tracks delivery state and applied delivery sequencing; it is not a replacement for the execution journal.
- **Result Outbox Run Manager** drives pending-result publication using a `ResultPublisher` implementation.
- **Delivery Results** represents delivery outcomes such as acknowledged, completed, or failed results.
- **Execution Service** produces the execution work and result data that Result Store Core persists.
- **NATS Message Publisher** supplies the transport-facing publisher implementation used by the client.

These responsibilities are intentionally separated: Result Store Core owns local durable state, the publisher owns transport calls, and the ledger owns delivery state transitions.

## Maintenance Guidance

When changing this module, preserve the following invariants:

1. Journal and outbox transitions that represent one logical completion should remain in one write transaction.
2. Metadata and payload must be written and removed as a pair.
3. Recovery must preserve the original identifiers and subject so the result remains routable.
4. Encoded results must remain valid JSON and valid UTF-8 within the selected byte limit.
5. Redb operations must continue to run through the blocking task boundary.
6. Capacity enforcement must remove payloads as well as metadata.
7. Database schema initialization must include both core outbox tables and ledger tables.
8. Degraded mode must remain observable through `enabled()` and meaningful errors.

## Source And Version Context

Result Store Core is sourced from the OpenFrame OSS Library implementation linked above. In this repository's ecosystem, the library dependency is consumed through the `openframe_agent_lib` client artifact, while the tenant repository packages and runs the OpenFrame client service. The source link is pinned to the implementation revision used for this documentation context.
