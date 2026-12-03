# Result Store Core

The Result Store Core module provides durable local storage for client execution results and interrupted-work recovery. It is implemented in the OpenFrame OSS Library's Rust client and runs as part of this repository's OpenFrame client application. The store uses an embedded `redb` database to protect result delivery across process restarts, constrain transport payloads, and degrade safely when local durability is unavailable.

The module is centered on `ResultStore`, with `JournalRecord` describing work that may be interrupted and `ResultPublisher` defining the transport boundary used by the surrounding outbox and delivery services.

## Purpose And Responsibilities

Result Store Core has five primary responsibilities:

- **Journal in-flight work:** Record scheduled execution metadata before execution begins.
- **Recover interrupted work:** Convert journal records left by a restart into explicit failed results.
- **Persist outbound results:** Store result metadata and payload bytes until a separate publisher successfully delivers them.
- **Enforce payload limits:** Serialize results within the effective NATS transport limit and mark truncated output.
- **Remain operational under storage failure:** Quarantine a database that cannot be opened, retry creation, and finally continue without durability if recovery fails.

The module does not publish messages itself. `ResultPublisher` describes the asynchronous raw and acknowledged publishing operations used by the result outbox processing layer.

## Module Context

The code is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library, pinned by this repository at version `0.0.5` for the Cargo dependency. The source implementation is available in [result_store.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/result_store.rs).

Within the client service layer, Result Store Core works alongside the result outbox run manager and the result-store ledger. The core store handles execution journals and payload outbox entries. The ledger, in the same upstream result-store area, tracks delivery state such as in-flight, awaiting restart, deferred, and settled outcomes.

```mermaid
flowchart LR
    Execution["Execution Service"] --> Journal["Result Store Journal"]
    Journal --> Recovery["Restart Recovery"]
    Execution --> Encode["Result Encoding"]
    Encode --> Outbox["Durable Result Outbox"]
    Outbox --> Runner["Result Outbox Run Manager"]
    Runner --> Publisher["Result Publisher"]
    Publisher --> Nats["NATS Result Subject"]
    Ledger["Result Store Ledger"] -.-> Runner
```

## Architecture Overview

`ResultStore` owns an optional shared `redb::Database`. The database is opened once and shared through `Arc`, while blocking database operations are executed with Tokio's `spawn_blocking`. This keeps synchronous embedded-database work away from asynchronous service tasks.

The database contains five tables:

| Table | Role |
| --- | --- |
| `journal` | Stores serialized `JournalRecord` values for executions that have not yet been completed. |
| `outbox_meta` | Stores each pending result's subject and creation timestamp. |
| `outbox_payload` | Stores the serialized result bytes keyed by the same outbox key. |
| Delivery ledger | Stores delivery state and settled delivery messages. |
| Delivery sequence | Stores the monotonic sequence used by the delivery ledger. |

The final two tables are opened by the Result Store Core database initializer for the ledger implementation. Ledger behavior is exposed through `LedgerState` and related delivery operations in the upstream result-store ledger component.

```mermaid
flowchart TD
    Store["ResultStore"] --> Database["Embedded redb Database"]
    Database --> JournalTable["journal"]
    Database --> MetaTable["outbox_meta"]
    Database --> PayloadTable["outbox_payload"]
    Database --> LedgerTable["Delivery Ledger"]
    Database --> SequenceTable["Delivery Sequence"]
    JournalTable --> Restart["Recovery Results"]
    MetaTable --> Pending["Pending Keys"]
    PayloadTable --> Bytes["Result Payload Bytes"]
```

## Data Model

### Journal Record

`JournalRecord` captures the information required to report an interrupted execution:

- `subject`: destination used when the resulting failure is placed in the outbox.
- `execution_id`: execution or command identifier.
- `schedule_id`: optional schedule identifier.
- `machine_id`: originating machine identifier.
- `script_id`: optional script identifier.
- `started`: whether execution was marked as started before the restart.
- `created_at_secs`: creation time in Unix seconds.

The journal key is produced by `entry_key`. It is the execution identifier by itself when no script identifier exists, or the execution identifier followed by a colon and script identifier when one does exist. This permits multiple script-specific records to be associated with a batch while retaining a compact lookup key.

### Outbox Metadata And Payload

Each pending result is represented by two records with the same key:

1. `outbox_meta` contains the destination subject and creation timestamp.
2. `outbox_payload` contains the serialized result bytes.

This separation allows pending-result enumeration without loading every payload. `pending_keys` returns keys and subjects, while `load_payload` retrieves bytes only when the publisher is ready to send them.

## Result Lifecycle

A normal execution follows this sequence:

1. The caller journals a batch with `journal_batch` before execution. Re-journaling an existing batch is idempotent and returns `false`.
2. As an individual execution begins, `journal_mark_started` updates its record.
3. The result is serialized with `encode_result` and bounded by `payload_limit`.
4. `complete` writes the result to both outbox tables and removes the corresponding journal entry in one write transaction.
5. The outbox runner enumerates `pending_keys`, loads each payload, and publishes through the `ResultPublisher` boundary.
6. After successful delivery, the caller removes the key with `remove`.

For paths that must persist a result before completion cleanup, `enqueue` writes the outbox entry without removing the journal record. This supports recovery-oriented workflows where journal deletion must happen only after the result has been safely staged.

```mermaid
sequenceDiagram
    participant Exec as Execution Service
    participant Store as Result Store
    participant DB as redb Database
    participant Run as Outbox Run Manager
    participant Pub as Result Publisher

    Exec->>Store: journal_batch(execution_id, records)
    Exec->>Store: journal_mark_started(key)
    Exec->>Store: encode_result(result, limit)
    Exec->>Store: complete(key, subject, bytes)
    Store->>DB: Write outbox metadata and payload
    Store->>DB: Remove journal record
    Run->>Store: pending_keys()
    Run->>Store: load_payload(key)
    Run->>Pub: publish result bytes
    Run->>Store: remove(key)
    Store->>DB: Remove metadata and payload
```

## Restart Recovery

`recover` scans the journal when the client starts. Every remaining record represents work that was not completed before the previous process ended. The method creates an `RmmResult` with:

- an empty standard output and standard error,
- exit code `85`,
- zero execution time,
- `timed_out` set to `false`, and
- an explanatory error message.

The error distinguishes two cases:

- **Not started:** The journal record was never marked started, so the result reports `not executed: agent restarted earlier in batch`.
- **Started:** Execution began but did not produce a durable completion, so the result reports `interrupted by agent restart; outcome unknown`.

Each recovery result is encoded and passed to `complete`, which moves it from the journal into the outbox. Recovery therefore preserves the delivery contract: interrupted work becomes a normal pending result rather than disappearing silently.

```mermaid
flowchart TD
    Start["Client Restart"] --> Recover["recover()"]
    Recover --> Scan["Read Journal Records"]
    Scan --> Started{{"Record Started?"}}
    Started -->|"No"| NotStarted["Create Not-Executed Result"]
    Started -->|"Yes"| Interrupted["Create Interrupted Result"]
    NotStarted --> Encode["Encode Within Payload Limit"]
    Interrupted --> Encode
    Encode --> Complete["complete()"]
    Complete --> Pending["Pending Outbox Result"]
```

## Payload Management

`ResultPublisher::max_payload` allows the transport layer to report its current maximum message size. `payload_limit` subtracts configured headroom from that value so protocol overhead does not consume the entire transport allowance. If no transport maximum is available, it uses `NATS_PAYLOAD_FALLBACK_BYTES` and still subtracts `NATS_PAYLOAD_HEADROOM_BYTES`.

`encode_result` first serializes the complete `RmmResult`. If it is too large, it clones the result, sets the error to `output truncated: exceeded transport size limit`, and progressively shrinks standard output first and standard error second. Truncation removes approximately one quarter of the remaining string on each iteration and respects UTF-8 character boundaries. If output cannot be reduced further, the resulting serialized value is returned as-is.

This behavior preserves the result envelope and makes truncation explicit, while ensuring that oversized command output does not prevent result publication.

## Storage Initialization And Degraded Mode

`open_or_degrade` attempts to create or open the database and initializes all required tables in a write transaction. If opening fails, it renames the existing path with a `.redb.corrupt` extension and retries.

If the retry also fails, `ResultStore` is created with no database handle. In this mode:

- `enabled` returns `false`.
- Database-dependent operations return an error through `with_db`.
- `recover` returns zero rather than attempting database access.
- The client can continue without local result durability, allowing higher-level services to decide how to report or handle the degraded condition.

This is a deliberate availability-over-durability fallback. The implementation logs each transition so operators can distinguish a healthy store, a quarantined store, and a client running without persistence.

## Capacity And Retention

Every `enqueue` and `complete` operation calls `prune_over_cap`. That helper invokes `prune_oldest` with `OUTBOX_MAX_ENTRIES` as the retention limit. When the outbox exceeds the limit, entries are sorted by `created_at_secs`, and the oldest entries are deleted from both metadata and payload tables in one transaction.

`prune_oldest` can also be called directly with a custom `keep_newest` value. It returns the number of removed entries. `len` reports the number of metadata entries, which is the number of pending outbox keys when the two outbox tables are consistent.

Because pruning discards the oldest results, the capacity limit is a bounded-storage safeguard rather than an infinite queue guarantee. Delivery monitoring should account for the warning emitted when results are dropped because the outbox is over capacity.

## Public API Summary

| API | Function |
| --- | --- |
| `open_or_degrade` | Open the embedded store, quarantine an unusable database, retry, or enter non-durable mode. |
| `enabled` | Report whether a database handle is available. |
| `journal_batch` | Insert a batch of journal records once, returning whether insertion occurred. |
| `has_batch` | Check whether any journal key belongs to an execution batch. |
| `journal_mark_started` | Mark a journaled execution as started. |
| `journal_remove` | Remove a journal record explicitly. |
| `enqueue` | Persist an outbox subject and payload while retaining any journal record. |
| `complete` | Persist an outbox subject and payload and remove the journal record atomically. |
| `recover` | Convert journal records left by a restart into pending failure results. |
| `pending_keys` | List pending outbox keys and their subjects. |
| `load_payload` | Load the payload for one pending key. |
| `remove` | Delete a pending result's metadata and payload. |
| `len` | Return the number of pending metadata entries. |
| `prune_oldest` | Keep only the newest requested number of outbox entries. |
| `payload_limit` | Calculate the usable transport size after headroom. |
| `encode_result` | Serialize and truncate an `RmmResult` to a byte limit. |
| `entry_key` | Build a stable key from an execution identifier and optional script identifier. |
| `now_secs` | Return the current Unix timestamp in seconds. |

## Concurrency And Transaction Boundaries

The store is safe to share between asynchronous tasks through its internal `Arc<Database>`. Each operation opens its own read or write transaction. Write operations commit changes explicitly, and related metadata changes are grouped where consistency matters:

- `complete` writes metadata, writes payload, and removes the journal entry in one transaction.
- `remove` deletes metadata and payload in one transaction.
- `prune_oldest` deletes both representations of each selected key in one transaction.
- Database calls run in blocking tasks so embedded database access does not block the asynchronous runtime.

The store does not provide a distributed lock or remote replication mechanism. Its durability boundary is the local `redb` file and its transaction log.

## Failure Handling And Operational Considerations

Maintainers should consider the following behaviors when diagnosing result delivery:

- A missing or corrupt database can cause the store to quarantine the original file and start fresh, which sacrifices records that were not recoverable from that file.
- A successful `open_or_degrade` call does not guarantee that every later write will succeed; callers still receive operation-level errors.
- A disabled store means results cannot be durably staged locally. The surrounding client should surface this condition through its service health and logging paths.
- Outbox pruning intentionally removes oldest entries when capacity is exceeded. The warning log includes the number dropped and the configured cap.
- Recovery reports interrupted work as failed with a stable exit code and explicit error text, rather than retrying scripts automatically.
- Payload truncation can remove command output, but the result remains identifiable through execution, machine, script, and schedule identifiers.

## Relationship To The Result Store Ledger

The Result Store Ledger is a related persistence component initialized by the same database. Its `LedgerState` models delivery state as `InFlight`, `AwaitingRestart`, `Deferred`, or `Settled` with a `DeliveryResultMessage`. Ledger operations record and settle delivery outcomes, while Result Store Core manages the execution journal and serialized result outbox.

Together they separate two concerns:

- **Execution durability:** Did the client finish and stage an execution result?
- **Delivery durability:** Did the staged or acknowledged delivery reach its destination, and what should happen after a restart?

This separation lets the result outbox runner coordinate local result storage with transport acknowledgements without embedding transport-specific state into `JournalRecord`.

## Source And Version

- Implementation: [OpenFrame OSS Library `result_store.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/result_store.rs)
- Runtime artifact: `openframe_agent_lib`, consumed at version `0.0.5`
- Primary repository role: OpenFrame OSS Tenant runs the client and its supporting services
