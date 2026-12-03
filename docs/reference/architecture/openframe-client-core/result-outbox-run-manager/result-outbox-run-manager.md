# Result Outbox Run Manager

The Result Outbox Run Manager is the background delivery loop for durable result records in the OpenFrame client. It reads pending entries from the Result Store and republishes them through a `ResultPublisher` until they are successfully delivered and removed. This provides a recovery path for results that could not be published during the original execution flow.

The module is implemented in the OpenFrame OSS Library and is consumed at runtime by the OpenFrame client from the `openframe_agent_lib` artifact. The implementation source is available in [result_outbox_run_manager.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/result_outbox_run_manager.rs).

## Purpose and Scope

The Result Outbox Run Manager coordinates three concerns:

- Detecting whether durable result storage is enabled.
- Waking on a periodic interval or an explicit notification.
- Delivering pending result payloads with the correct acknowledgement mode, payload-size protection, and retry behavior.

It does not define the result journal format, persist result records, or implement the transport itself. Those responsibilities belong to the Result Store and the injected `ResultPublisher` implementation.

## Architecture Overview

The manager is a small orchestration component. It owns shared references to a `ResultStore`, a publisher, and a Tokio `Notify`. Calling `start` creates an asynchronous task that continues until the client process stops.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Manager["Result Outbox Run Manager"]
    Manager --> Store["Result Store"]
    Manager --> Publisher["Result Publisher"]
    Manager --> Notify["Tokio Notify"]
    Store --> Durable["Durable Result Outbox"]
    Publisher --> Transport["Result Transport"]
```

### Component Responsibilities

| Component | Responsibility in the Outbox Flow |
|---|---|
| `ResultOutboxRunManager` | Starts and coordinates the background flush loop. |
| `ResultStore` | Reports whether durability is enabled, lists pending keys, loads payloads, and removes delivered or invalid entries. |
| `ResultPublisher` | Exposes the maximum transport payload size and publishes raw or acknowledgement-required messages. |
| `Notify` | Requests an immediate flush instead of waiting for the next periodic interval. |
| `requires_stream_ack` | Selects whether a pending result uses acknowledgement-aware publishing. |
| `OUTBOX_FLUSH_INTERVAL_SECS` | Controls the periodic flush interval. The value is supplied by the library configuration. |
| `FLUSH_PUBLISH_TIMEOUT_SECS` | Bounds each publish attempt. The value is supplied by the library configuration. |

## Construction and Lifecycle

`ResultOutboxRunManager::new` receives `Arc` references to the store, publisher, and notification primitive. The manager does not create or replace these dependencies, which allows the client to share the same store and transport infrastructure with other services.

`ResultOutboxRunManager::start` performs an early durability check:

1. If `ResultStore::enabled` returns false, the manager logs that the result store is not durable and exits without spawning a task.
2. If durability is enabled, it clones the dependencies and spawns a Tokio task.
3. The task waits for either the configured interval or a notification.
4. It reads and processes the current pending-key set.
5. It repeats indefinitely.

```mermaid
stateDiagram-v2
    [*] --> NotStarted
    NotStarted --> Disabled: store is not durable
    NotStarted --> Waiting: start and store is durable
    Waiting --> Flushing: interval tick or notification
    Flushing --> Waiting: batch processing complete
    Flushing --> Waiting: pending-key read fails
    Disabled --> [*]
```

The method returns immediately after scheduling the task. It does not provide a join handle or a synchronous completion result, so callers should treat startup as fire-and-forget.

## Flush Process

Each flush cycle follows a bounded, ordered sequence:

1. Wait for a timer tick or `Notify::notified`.
2. Call `ResultStore::pending_keys`.
3. If the pending-key lookup fails, log the error and abandon the current cycle.
4. Query `ResultPublisher::max_payload` and normalize it through `payload_limit`.
5. Process each `(key, subject)` pair.
6. Load the payload associated with the key.
7. Remove entries whose payload no longer exists.
8. Skip entries larger than the permitted payload size.
9. Choose acknowledgement-aware or raw publishing based on the subject.
10. Apply the configured publish timeout.
11. Remove successfully delivered entries.
12. Leave failed or timed-out entries in the outbox for a later cycle.

```mermaid
flowchart TD
    Wait["Wait for interval or notification"] --> Keys["Read pending keys"]
    Keys --> KeysOk{"Pending keys read?"}
    KeysOk -->|"No"| LogKeys["Log error and retry next cycle"]
    KeysOk -->|"Yes"| Limit["Resolve publisher payload limit"]
    Limit --> Load["Load next payload"]
    Load --> Exists{"Payload exists?"}
    Exists -->|"No"| RemoveMissing["Remove stale outbox entry"]
    Exists -->|"Yes"| Size{"Within payload limit?"}
    Size -->|"No"| Skip["Skip entry and continue"]
    Size -->|"Yes"| Mode{"Subject requires stream acknowledgement?"}
    Mode -->|"Yes"| Ack["Publish with acknowledgement"]
    Mode -->|"No"| Raw["Publish raw payload"]
    Ack --> Outcome{"Publish succeeds?"}
    Raw --> Outcome
    Outcome -->|"Yes"| Remove["Remove delivered entry"]
    Outcome -->|"No or timeout"| Retry["Keep entry for next cycle"]
    RemoveMissing --> Next["Process next entry"]
    Skip --> Next
    Remove --> Next
    Retry --> Next
    Next --> Load
    LogKeys --> Wait
```

## Publishing Semantics

The manager uses the subject to select the transport operation:

- Subjects for which `requires_stream_ack` is true use `ResultPublisher::publish_acked`.
- All other subjects use `ResultPublisher::publish_raw`.

Both operations receive the original subject and the loaded byte payload. Each operation is wrapped in a timeout created from `FLUSH_PUBLISH_TIMEOUT_SECS`. A successful publish is not considered fully settled until the corresponding outbox key is removed.

This separation allows the same manager to handle result subjects with different delivery guarantees without embedding transport-specific rules in the outbox loop.

## Reliability and Failure Handling

### Pending-Key Lookup Failure

If `pending_keys` fails, the manager logs an error and skips the current flush. It does not attempt to process a partial result set. The next timer tick or notification starts a new lookup.

### Missing Payload

If `load_payload` returns `Ok(None)`, the entry is treated as stale and removed. This prevents a key without an associated payload from remaining in the outbox indefinitely.

### Payload Load Error

If loading a payload returns an error, the manager logs a warning and breaks out of the current key-processing loop. Remaining entries are deferred to the next cycle. Breaking, rather than continuing, avoids repeatedly advancing through a store that may currently be unavailable or inconsistent.

### Oversized Payload

The manager compares the payload length with `payload_limit(publisher.max_payload().await)`. An oversized entry is logged and skipped without removal. This allows other healthy entries to proceed, while preserving the oversized record for later inspection or a future configuration change.

### Publish Error

A publisher error leaves the key in the outbox and processing continues with the next key. The entry is retried during a later interval or notification-triggered flush.

### Publish Timeout

A publish that exceeds `FLUSH_PUBLISH_TIMEOUT_SECS` is logged as timed out and retained for retry. The timeout prevents one unresponsive transport operation from holding the entire run manager indefinitely.

### Removal Failure After Delivery

If publishing succeeds but `ResultStore::remove` fails, the manager logs a warning. Because the entry could not be removed, it remains eligible for a later attempt and may be delivered again. Consumers of the result transport should therefore tolerate the duplicate-delivery behavior implied by durable retry processing.

## Interaction With the Result Store

The manager depends on the Result Store as an outbox abstraction rather than accessing its persistence layer directly. The relevant operations are:

- `enabled` — determines whether a durable outbox is available.
- `pending_keys` — returns pending keys and their subjects.
- `load_payload` — retrieves the bytes for a key.
- `remove` — deletes a key after successful delivery or stale-entry detection.

The store owns persistence and recovery concerns. The manager owns scheduling, transport selection, timeouts, and per-entry delivery decisions.

```mermaid
sequenceDiagram
    participant Run as Result Outbox Run Manager
    participant Store as Result Store
    participant Pub as Result Publisher
    participant Bus as Result Transport

    Run->>Store: pending_keys()
    Store-->>Run: key and subject pairs
    Run->>Pub: max_payload()
    Pub-->>Run: transport limit
    Run->>Store: load_payload(key)
    Store-->>Run: payload bytes
    Run->>Pub: publish_raw or publish_acked
    Pub->>Bus: publish subject and bytes
    Bus-->>Pub: success or failure
    Pub-->>Run: publish outcome
    Run->>Store: remove(key) after success
```

## Concurrency Model

The manager uses Tokio primitives and shared ownership:

- `Arc<ResultStore>` and `Arc<P>` allow the spawned task to outlive the `start` call safely.
- `P` must implement `ResultPublisher`, `Send`, `Sync`, and `'static` for the spawned task.
- `Arc<Notify>` provides a low-cost wake-up path for producers or coordinating services that know new outbox work is available.
- The loop processes the returned keys sequentially. A slow publish can delay later entries, but the per-publish timeout bounds that delay.

The implementation does not create one task per outbox record and does not expose parallel flush configuration. This keeps ordering and store mutation behavior straightforward, at the cost of serial processing within one cycle.

## Operational Observability

The manager emits structured log messages through `tracing` for the principal lifecycle and failure states:

- Durable storage disabled.
- Manager startup.
- Pending-key lookup failures.
- Payload-load failures.
- Oversized payloads.
- Publish failures.
- Publish timeouts.
- Successful delivery followed by outbox-removal failure.

The log fields include the outbox key, subject, payload size, and error details where those values are available. Operators can use these messages to distinguish storage failures, transport failures, configuration-size problems, and cleanup failures.

## Design Invariants

The implementation maintains the following invariants during normal operation:

1. A result is removed only after its publish operation reports success, except for a key whose payload is already missing.
2. A failed or timed-out publish remains retryable.
3. An oversized result does not prevent other pending results from being attempted.
4. A non-durable result store does not create a background flusher.
5. Every publish attempt is bounded by the configured timeout.
6. Stream-acknowledged subjects use the acknowledgement-aware publisher operation.

## Configuration Considerations

The module reads `OUTBOX_FLUSH_INTERVAL_SECS` and `FLUSH_PUBLISH_TIMEOUT_SECS` from the library's update configuration. Their values are not hard-coded in this module. Changes to those settings affect scheduling and retry responsiveness for every client using this manager.

The effective payload limit is obtained from the publisher and passed through `payload_limit`. Consequently, transport capacity and outbox delivery behavior are coupled: a payload that cannot fit within the publisher's limit is retained and skipped rather than sent.

## Source Components

The module's public implementation surface consists of:

- `ResultOutboxRunManager` — stores the shared dependencies for the background flusher.
- `new` — constructs a manager from a result store, publisher, and notification handle.
- `start` — validates durability and starts the asynchronous flush loop.

The module runs as part of the OpenFrame client supplied by the OpenFrame OSS Library. The tenant repository consumes that client functionality through the pinned `openframe_agent_lib` dependency rather than defining a tenant-local implementation of the manager.
