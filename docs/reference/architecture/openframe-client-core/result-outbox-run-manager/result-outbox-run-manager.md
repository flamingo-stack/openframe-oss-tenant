# Result Outbox Run Manager

The Result Outbox Run Manager is the background delivery loop for durable execution and service results in the OpenFrame client. It watches a [`ResultStore`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/result_store.rs) for pending result entries, publishes each entry through a `ResultPublisher`, and removes an entry only after successful publication.

The module is implemented in the OpenFrame OSS Library and consumed by this repository's OpenFrame client. Its source is [`result_outbox_run_manager.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/result_outbox_run_manager.rs).

## Purpose And Responsibilities

The Result Outbox Run Manager provides an asynchronous retry boundary between local result persistence and NATS-backed delivery. Its responsibilities are:

- Starting a background Tokio task only when the result store is durable and enabled.
- Waking periodically according to `OUTBOX_FLUSH_INTERVAL_SECS`.
- Waking immediately when its `Notify` handle is signalled.
- Reading pending outbox keys and their destination subjects.
- Enforcing a payload limit derived from the publisher's advertised maximum.
- Selecting acknowledged or raw publication based on the destination subject.
- Applying `FLUSH_PUBLISH_TIMEOUT_SECS` to every publication attempt.
- Removing successfully delivered entries.
- Leaving failed or timed-out entries available for a later retry.
- Skipping oversized entries so one unhealthy result does not block smaller healthy results.

It does not create result records, encode result payloads, or define the outbox journal. Those responsibilities belong to the Result Store and the services that enqueue results.

## Architectural Context

The module belongs to the `openframe-client-core` service layer and is assembled from the `openframe_agent_lib` artifact supplied by the OpenFrame OSS Library. The manager coordinates three concerns: durable local storage, transport publication, and wake-up scheduling.

```mermaid
flowchart LR
    Producer["Result Producer"] --> Store["Result Store"]
    Store --> Outbox["Durable Result Outbox"]
    Outbox --> Manager["Result Outbox Run Manager"]
    Signal["Notify Signal"] --> Manager
    Clock["Tokio Interval"] --> Manager
    Manager --> Publisher["Result Publisher"]
    Publisher --> Transport["NATS Transport"]
    Manager --> Cleanup["Remove Delivered Entry"]
    Cleanup --> Outbox
```

The manager receives an `Arc<ResultStore>`, an `Arc<P>` where `P` implements `ResultPublisher`, and an `Arc<Notify>`. Shared ownership allows the spawned task to continue using these dependencies after `start` returns.

## Core Components

### `ResultOutboxRunManager`

`ResultOutboxRunManager<P>` is generic over the publisher implementation. The generic constraint requires the publisher to be `Send`, `Sync`, and `'static` for use inside the spawned asynchronous task.

Its fields are:

| Field | Type | Role |
| --- | --- | --- |
| `store` | `Arc<ResultStore>` | Reads pending entries, loads payloads, checks durability, and removes delivered or stale entries. |
| `publisher` | `Arc<P>` | Supplies the transport maximum and publishes raw or acknowledged messages. |
| `notify` | `Arc<Notify>` | Allows another service to request an outbox flush without waiting for the next interval. |

### `new`

`new(store, publisher, notify)` constructs the manager and stores the three shared dependencies. Construction does not start a task or perform I/O.

### `start`

`start()` performs the enablement check, clones the dependencies, logs startup, and spawns the long-lived Tokio task. It returns immediately; the flush loop runs independently.

If `store.enabled()` is false, `start` logs that the result store is not durable and returns without spawning the flusher. This prevents a background loop from operating when durable outbox semantics are unavailable.

## Flush Lifecycle

Each loop iteration waits for either the configured interval or a notification. It then reads all pending keys and processes them in the order returned by the store.

```mermaid
flowchart TD
    Start["Start Manager"] --> Enabled{"Durable Store Enabled?"}
    Enabled -->|"No"| Disabled["Log Disabled And Return"]
    Enabled -->|"Yes"| Spawn["Spawn Tokio Flush Task"]
    Spawn --> Wait["Wait For Interval Or Notify"]
    Wait --> Keys["Read Pending Keys"]
    Keys -->|"Read Error"| RetryKeys["Log Error And Wait Again"]
    Keys -->|"Read Success"| Limit["Calculate Payload Limit"]
    Limit --> Entry["Load Next Entry"]
    Entry -->|"Missing"| RemoveMissing["Remove Stale Key"]
    Entry -->|"Load Error"| StopBatch["Log Warning And End Batch"]
    Entry -->|"Loaded"| Size{"Within Payload Limit?"}
    Size -->|"No"| Skip["Warn And Skip Entry"]
    Size -->|"Yes"| Ack{"Subject Requires Stream Ack?"}
    Ack -->|"Yes"| PublishAck["Publish With Ack"]
    Ack -->|"No"| PublishRaw["Publish Raw"]
    PublishAck --> Outcome{"Published Successfully?"}
    PublishRaw --> Outcome
    Outcome -->|"Yes"| Remove["Remove Entry"]
    Outcome -->|"No Or Timeout"| Keep["Keep Entry For Retry"]
    Remove --> More{"More Entries?"}
    RemoveMissing --> More
    Skip --> More
    Keep --> More
    StopBatch --> Wait
    More -->|"Yes"| Entry
    More -->|"No"| Wait
    RetryKeys --> Wait
```

## Processing Rules

### Pending-Key Discovery

`store.pending_keys().await` is the first operation after a wake-up. A storage error is logged at error level and causes the manager to abandon that batch. No entries are removed in this case, so they remain candidates for the next wake-up.

### Payload Limit Calculation

The manager calls `publisher.max_payload().await` and passes the result to `payload_limit`. The helper uses the publisher's maximum when available, otherwise it uses the transport fallback, then subtracts reserved headroom with saturating arithmetic. The resulting limit protects the transport from messages that are too large after protocol overhead is considered.

An entry whose byte length exceeds the calculated limit is warned about and skipped. It is not removed. The skip is intentional: the entry cannot currently be delivered, but leaving it in place preserves the record for inspection or later handling while allowing subsequent entries to proceed.

### Publication Mode Selection

`requires_stream_ack(subject)` determines whether the result needs the acknowledged publication path. The predicate returns true for subjects ending in execution acknowledgements, delivery results, package-update status, or package-adopt status kinds.

- A matching subject uses `publisher.publish_acked(subject, bytes)`.
- Any other subject uses `publisher.publish_raw(subject, bytes)`.

The manager does not inspect or transform the payload bytes before publication.

### Timeout And Retry Behavior

Both publication paths are wrapped in a timeout of `FLUSH_PUBLISH_TIMEOUT_SECS`:

- A successful publication is followed by `store.remove(key).await`.
- A publisher error leaves the entry in the outbox and retries it on a later wake-up.
- A timeout leaves the entry in the outbox and retries it on a later wake-up.
- If removal fails after publication succeeds, the manager logs a warning. The payload may therefore be attempted again on a later pass, depending on the store's state.

A payload-load error ends the current batch immediately with a warning. This avoids advancing through a potentially inconsistent store state. A missing payload is treated as a stale key and removed before processing continues.

## Component Interaction

```mermaid
sequenceDiagram
    participant Wake as "Interval Or Notify"
    participant Manager as "Result Outbox Run Manager"
    participant Store as "Result Store"
    participant Publisher as "Result Publisher"
    participant Nats as "NATS Transport"

    Wake->>Manager: "Wake flush loop"
    Manager->>Store: "pending_keys()"
    Store-->>Manager: "Keys and subjects"
    Manager->>Publisher: "max_payload()"
    Publisher-->>Manager: "Maximum payload or fallback"
    Manager->>Store: "load_payload(key)"
    Store-->>Manager: "Payload bytes"
    Manager->>Publisher: "publish_raw or publish_acked"
    Publisher->>Nats: "Publish within timeout"
    Nats-->>Publisher: "Transport result"
    Publisher-->>Manager: "Success or error"
    Manager->>Store: "remove(key) after success"
```

## Configuration And Scheduling

The manager uses two configuration constants from `crate::config::update_config`:

| Constant | Use |
| --- | --- |
| `OUTBOX_FLUSH_INTERVAL_SECS` | Duration between periodic flush attempts. |
| `FLUSH_PUBLISH_TIMEOUT_SECS` | Maximum time allowed for one raw or acknowledged publication. |

The `Notify` path supplements, rather than replaces, periodic flushing. A producer or result-store integration can use notification to reduce delivery latency after enqueueing a result. The periodic interval remains important for recovery when a notification is missed or when entries were persisted before the manager started.

## Reliability And Failure Isolation

The manager is designed around at-least-once delivery behavior for entries that remain in the durable store:

1. The entry is loaded before publication.
2. Publication is attempted with a bounded timeout.
3. The entry is removed only after a successful publisher result.
4. Errors and timeouts preserve the entry for a later attempt.

The design also isolates several failure classes:

- A pending-key read failure affects only the current wake-up.
- A payload-load failure stops the current batch but does not discard entries.
- An oversized entry is skipped rather than blocking all later entries.
- A publication failure affects the current entry and does not terminate the manager task.
- A cleanup failure is observable through a warning while the successful publication is retained as the outcome of that attempt.

Because the spawned loop has no explicit shutdown branch, its lifetime is tied to the Tokio runtime and the task's ownership of its cloned dependencies. Service shutdown should therefore be coordinated at the broader client-runtime level.

## Operational Observability

The manager emits structured tracing messages for the following conditions:

| Level | Event |
| --- | --- |
| `info` | Durable result storage is unavailable and the flusher is disabled. |
| `info` | The result outbox manager starts. |
| `error` | Pending keys cannot be read. |
| `warn` | A payload cannot be loaded. |
| `warn` | An entry is larger than the permitted payload size. |
| `warn` | A delivered entry cannot be removed. |
| `warn` | Publication fails. |
| `warn` | Publication times out. |

Publication failures and timeouts include the entry key and subject where available. Oversized entries include the key and byte size, which helps distinguish transport configuration problems from transient connectivity failures.

## Integration Guidance

When integrating or changing this module:

- Construct it with the same `ResultStore` used by the result-producing services so the manager sees the correct journal.
- Provide a publisher whose `max_payload`, raw publication, and acknowledged publication methods share the client's active transport connection.
- Signal the supplied `Notify` after enqueueing results when low-latency delivery is required.
- Preserve the remove-after-success rule unless the delivery contract explicitly changes.
- Treat `ResultPublisher` implementations as transport adapters; keep persistence and retry policy in the manager and result store.
- Test both acknowledged and raw subjects, timeout handling, oversized payloads, missing payloads, and removal failures.

## Source And Ownership

The implementation is maintained in the OpenFrame OSS Library at commit `7a569d782b661df3a80986fb78063b66ec1c244b`. The OpenFrame OSS Tenant consumes the library's `openframe_agent_lib` client implementation. The repository's pinned ecosystem metadata identifies the Rust library dependency as `openframe_agent_lib` version `v0.0.5`.
