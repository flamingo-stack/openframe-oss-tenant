# Services Result Outbox Run Manager

The Services Result Outbox Run Manager is the background delivery loop for durable result records in the OpenFrame client. It monitors the result store for pending outbox entries, publishes each entry through a `ResultPublisher`, and removes an entry only after successful publication. This allows result delivery to survive transient publisher, network, or process failures without blocking newer results.

The implementation is supplied by the OpenFrame OSS Library and executed by the OpenFrame client runtime. Source: [result_outbox_run_manager.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/result_outbox_run_manager.rs).

## Responsibilities

The Services Result Outbox Run Manager is responsible for:

- Starting a Tokio background task when the result store is configured for durable operation.
- Waking periodically according to `OUTBOX_FLUSH_INTERVAL_SECS`.
- Waking immediately when its shared `Notify` is signaled.
- Reading pending result keys and their destination subjects from the result store.
- Loading payload bytes and checking them against the publisher's effective payload limit.
- Selecting acknowledged or raw publication based on the destination subject.
- Applying the `FLUSH_PUBLISH_TIMEOUT_SECS` timeout to every publication attempt.
- Removing successfully published entries from the outbox.
- Retrying transient read, publish, and timeout failures on a later wake-up.
- Preventing an oversized entry from blocking otherwise deliverable results.

It does not create result records, define the result message schema, or own the network connection used to publish messages. Those concerns belong to the result store, result-producing services, and the concrete publisher implementation.

## Position in the Client Architecture

The module sits between durable result storage and the client's messaging layer. Result-producing code first persists a result in the result store. The run manager later drains that persisted record through the publisher. The publisher can be implemented by the client's NATS messaging services or another adapter that satisfies the `ResultPublisher` trait.

```mermaid
flowchart LR
    Producers["Result producers"] --> Store["ResultStore"]
    Store --> Outbox["ResultOutboxRunManager"]
    Outbox --> Publisher["ResultPublisher"]
    Publisher --> Transport["Messaging transport"]
    Outbox --> Notify["Tokio Notify"]
    Notify --> Outbox
```

The durable store is the source of truth for pending delivery. The manager's in-memory task state contains only shared references to the store, publisher, and notification primitive, so a process restart can reconstruct work from the persisted outbox.

## Core Types

### `ResultOutboxRunManager<P>`

`ResultOutboxRunManager` is generic over `P`, where `P` implements `ResultPublisher`. It stores three shared dependencies:

- `store: Arc<ResultStore>` — reads pending keys, loads payloads, checks durability, and removes completed entries.
- `publisher: Arc<P>` — reports its maximum payload size and performs raw or acknowledged publication.
- `notify: Arc<Notify>` — provides an event-driven wake-up path in addition to periodic polling.

The `P: 'static` bound on `start` allows the manager's owned references to be moved into the spawned Tokio task.

### `ResultPublisher`

The publisher abstraction exposes three asynchronous operations:

- `publish_raw(subject, bytes)` for messages that do not require stream acknowledgement.
- `publish_acked(subject, bytes)` for messages whose subject represents an acknowledgement-sensitive result.
- `max_payload()` for discovering the transport's current payload capacity.

The run manager does not assume a particular transport implementation. This keeps outbox draining independent of connection management and message transport details.

### `ResultStore`

The result store provides the durable outbox operations used by this module:

- `enabled()` determines whether durable outbox processing is meaningful.
- `pending_keys()` returns pending entry keys and their destination subjects.
- `load_payload(key)` retrieves the bytes for one entry.
- `remove(key)` deletes an entry after delivery, or removes an entry that no longer has a payload.

The store also supplies `payload_limit`, which converts the publisher's optional maximum payload into a safe application limit with transport headroom.

## Construction and Startup

### `new`

`new(store, publisher, notify)` constructs a manager by retaining shared references to its dependencies. Construction does not spawn work and does not access the store.

### `start`

`start` has two startup paths:

1. If `store.enabled()` is false, the method logs that the result store is not durable and returns without creating a task.
2. If the store is enabled, the method clones the dependencies, logs startup, and spawns the asynchronous flush loop.

The method returns immediately after scheduling the task. The background loop owns the cloned references and continues until the Tokio task is cancelled with its runtime.

```mermaid
flowchart TD
    Start["start()"] --> Durable{{"Durable store enabled?"}}
    Durable -->|"No"| Disabled["Log disabled and return"]
    Durable -->|"Yes"| Spawn["Clone dependencies and spawn task"]
    Spawn --> Wait["Wait for timer or notification"]
```

## Flush Cycle

Each cycle begins after either the periodic interval ticks or the shared notification is triggered. The two wake-up mechanisms use a Tokio `select`, so a newly enqueued result can be processed without waiting for the next interval while periodic polling still provides recovery if a notification is missed.

The cycle then performs these steps:

1. Call `pending_keys()`.
2. If reading keys fails, log the error and wait for the next wake-up.
3. Ask the publisher for its maximum payload and derive a safe limit with `payload_limit`.
4. Process each `(key, subject)` pair in the returned order.
5. Load the payload for the key.
6. Remove the key if the store reports that the payload is absent.
7. Skip oversized payloads so they do not block healthy entries.
8. Choose acknowledged or raw publication using `requires_stream_ack(subject)`.
9. Apply the configured publication timeout.
10. Remove the key after a successful publication.

```mermaid
flowchart TD
    Wake["Timer tick or notification"] --> Keys["Read pending keys"]
    Keys -->|"Read failure"| RetryKeys["Log and retry on next wake-up"]
    Keys -->|"Success"| Limit["Calculate payload limit"]
    Limit --> Load["Load next payload"]
    Load -->|"Missing"| RemoveMissing["Remove stale key"]
    Load -->|"Read failure"| RetryLoad["Log and stop this batch"]
    Load -->|"Loaded"| Size{{"Within payload limit?"}}
    Size -->|"No"| Skip["Warn and skip entry"]
    Size -->|"Yes"| Ack{{"Subject requires stream acknowledgement?"}}
    Ack -->|"Yes"| AckPublish["Publish with acknowledgement"]
    Ack -->|"No"| RawPublish["Publish raw"]
    AckPublish --> Outcome{{"Published before timeout?"}}
    RawPublish --> Outcome
    Outcome -->|"Yes"| Remove["Remove delivered entry"]
    Outcome -->|"No"| Retain["Retain for next wake-up"]
```

## Publication Semantics

### Acknowledged Versus Raw Publication

The manager delegates acknowledgement policy to `requires_stream_ack`. A subject requires stream acknowledgement when it ends with one of the execution acknowledgement, delivery result, package update status, or package adopt status suffixes. Such entries use `publish_acked`; all other subjects use `publish_raw`.

This decision is made per entry, allowing one outbox batch to contain both acknowledgement-sensitive results and ordinary messages.

### Timeout Behavior

Both publication variants are wrapped in a timeout created from `FLUSH_PUBLISH_TIMEOUT_SECS`. A timeout is treated as a failed attempt: the entry remains in the store and is retried during a later cycle. The manager does not remove an entry merely because the publisher accepted the call locally; removal occurs only when the timed operation returns success.

### Successful Delivery

When publication returns `Ok(Ok(()))`, the manager calls `store.remove(key)`. If removal fails, the manager logs a warning but does not undo the publication. The record may therefore be attempted again, depending on store recovery and later processing. This favors eventual delivery over silently losing a result, while making duplicate handling an important responsibility for downstream consumers.

## Failure and Recovery Behavior

| Condition | Manager behavior | Entry retained? |
| --- | --- | --- |
| Durable store disabled | Log and do not start the flusher | Not applicable |
| Pending-key read fails | Log and skip the current cycle | Yes |
| Payload is absent | Remove the stale key and continue | No |
| Payload load fails | Log, stop the current batch, retry later | Yes |
| Payload exceeds the safe limit | Warn and skip the entry | Yes |
| Publish returns an error | Warn and continue with later entries | Yes |
| Publish times out | Warn and continue with later entries | Yes |
| Publish succeeds but removal fails | Warn and continue | Usually yes |

A payload-load error breaks the current `for` loop, while a publish error or timeout continues to the next entry. This distinction avoids repeatedly attempting later entries when the store itself cannot reliably provide payload data, but prevents one failed publication from stopping unrelated deliveries.

Oversized entries are deliberately skipped rather than retried immediately. They remain visible in the outbox for remediation, but do not block smaller healthy results. The safe limit is the publisher maximum minus configured transport headroom; when no publisher maximum is available, `payload_limit` uses its fallback capacity before subtracting headroom.

## Concurrency and Lifecycle

The manager uses `Arc` for shared ownership and a Tokio task for asynchronous execution. It does not expose a stop method or maintain an explicit running-state flag. Its lifecycle is therefore tied to the Tokio runtime and the owner of the client process.

The `Notify` instance is expected to be shared with the code that enqueues results. A successful enqueue can signal the manager to flush promptly, while the interval remains the backstop for startup recovery and missed signals. The manager processes entries sequentially within one flush cycle, which keeps store and publisher interactions simple and preserves the returned pending-key order.

## Operational Guidance

When diagnosing result delivery, inspect the following signals and logs:

- Whether the result store was reported as non-durable at startup.
- Whether the manager logged that it started.
- Errors reading pending keys, which indicate a store or persistence problem.
- Payload-load warnings, which can prevent the remainder of a batch from being processed.
- Oversized-entry warnings, which identify entries requiring payload or transport configuration changes.
- Publish failures and timeouts, which identify transport availability or acknowledgement problems.
- Successful publication followed by removal warnings, which indicate possible duplicate delivery after recovery.

The module has no direct configuration setter. Its timing and timeout behavior are controlled by the imported update configuration constants, while the transport ceiling is supplied dynamically by `ResultPublisher::max_payload()`.

## Integration Contract

Implementations integrating this module should ensure that:

- The same durable `ResultStore` is used by result producers and the run manager.
- The publisher's `max_payload()` reflects the actual transport limit, or returns `None` when the fallback limit is appropriate.
- `publish_acked` provides the acknowledgement guarantees expected for execution and status subjects.
- Successful publication is safe to repeat when removal races with shutdown or persistence failure.
- The shared `Notify` is triggered after new durable results become available when low-latency delivery is desired.
- Oversized entries are observable and remediated rather than silently discarded.

## Summary

The Services Result Outbox Run Manager is a durable, retry-oriented delivery worker. It combines periodic polling with notification-driven wake-ups, dynamically enforces publisher payload limits, selects the correct publication mode for each subject, and removes records only after successful delivery. Its design isolates transient transport failures from result production while preserving pending work across client restarts through the result store.
