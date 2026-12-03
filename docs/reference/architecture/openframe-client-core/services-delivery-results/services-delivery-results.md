# Services Delivery Results

## Introduction

The Services Delivery Results module is the client-side delivery-result boundary for the OpenFrame agent. It accepts the outcome of a delivery, selects a durable or direct transport path, and publishes the result to the machine-scoped NATS subject consumed by backend services.

The implementation is provided by the OpenFrame OSS Library and executed by this repository's OpenFrame client. The source file is [`delivery_results.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/delivery_results.rs).

The module is intentionally small, but it sits at an important reliability boundary. A result can be sent immediately, persisted in the result store for later flushing, or recorded after an immediate send so repeated delivery results can be recognized and recovered.

## Responsibilities

The Services Delivery Results module is responsible for:

- Constructing a delivery-result sink with a NATS publisher, result store, and flush notification.
- Routing normal settlements through the persistent result outbox when that store is enabled.
- Publishing directly when the result store is disabled.
- Sending `Acked` results with best-effort publication semantics.
- Sending terminal results such as `Done` and `Failed` with acknowledged publication semantics.
- Applying the configured publish timeout to each direct send.
- Notifying the result-outbox runner after a result has been persisted.
- Providing an in-memory sink for tests without requiring NATS or a local result database.

It does not execute the original delivery, interpret command payloads, or decide whether a delivery succeeded. Those concerns belong to the delivery producer and the execution services. This module transports and, when configured, durably records the already-determined outcome.

## Module Position

The module runs inside `openframe-client-core`, an artifact supplied by the OpenFrame OSS Library and consumed by the tenant's client runtime. Its immediate collaborators are:

- `DeliveryResultMessage`, which carries the delivery reference, outcome, and optional error.
- `delivery_result_subject`, which derives the machine-scoped NATS subject.
- `NatsMessagePublisher`, which performs direct and acknowledged NATS publication.
- `ResultStore`, which persists settled results when the outbox is enabled.
- The result-outbox run manager, which can be notified that persisted results are ready to flush.

```mermaid
flowchart LR
    Producer["Delivery Producer"] --> Results["Services Delivery Results"]
    Results --> Decision{{"Result Store Enabled?"}}
    Decision -->|"Yes"| Store["Result Store"]
    Store --> Flush["Result Outbox Runner"]
    Flush --> Publisher["NATS Message Publisher"]
    Decision -->|"No"| Publisher
    Publisher --> Subject["Machine Delivery-Result Subject"]
    Subject --> Backend["OpenFrame Backend"]
```

## Core Types And Operations

### `DeliveryResults`

`DeliveryResults` is a cloneable façade around a private `Sink`. In production, the sink contains an `Outbox`; in tests, it can contain an in-memory vector of `DeliveryResultMessage` values.

The façade keeps callers independent of the selected delivery mechanism. Callers invoke `settle` rather than knowing whether the result will be persisted or sent directly.

### `Outbox`

The production outbox groups three dependencies:

- A `NatsMessagePublisher` for transport.
- An `Arc<ResultStore>` for durable result storage and recovery.
- An `Arc<Notify>` used to wake the flushing path after persistence.

The outbox has separate internal operations for queueing, publishing, and sending. This separation makes the reliability policy explicit: queueing persists a result, publishing chooses the NATS acknowledgement mode, and sending applies serialization and timeout handling.

### `DeliveryResultMessage`

A delivery-result message contains:

| Field | Meaning |
| --- | --- |
| `delivery` | The delivery reference, including the dispatch identity used in logs and repeat handling. |
| `result` | The outcome: `Acked`, `Done`, or `Failed`. |
| `error` | An optional failure description serialized only when present. |

The result subject is derived from the machine identifier using the form `machine.<machine_id>.<delivery_result_kind>`. The subject is therefore isolated per machine rather than shared across all clients.

## Construction And Sink Selection

`DeliveryResults::new` creates the production sink from a publisher, result store, and flush notifier. The dependencies are stored behind reference-counted handles where asynchronous tasks may share them.

The test-only `in_memory` constructor creates a memory-backed sink and returns both the façade and the vector used to inspect submitted messages. This avoids coupling unit tests to NATS, persistence, or timing behavior.

```mermaid
flowchart TD
    Create["DeliveryResults::new"] --> Outbox["Create Outbox"]
    Outbox --> Publisher["Store NATS Publisher"]
    Outbox --> Store["Store Result Store"]
    Outbox --> Notify["Store Flush Notifier"]
    Test["Test Setup"] --> Memory["Create In-Memory Sink"]
    Memory --> Messages["Collect Delivery Results"]
```

## Settlement Behavior

### Normal Settlement

`settle` is the standard operation for reporting a delivery result.

1. The sink is selected.
2. For the production outbox, the result store is checked.
3. If persistence is enabled, the message is passed to `ResultStore::delivery_settle` under the machine's delivery-result subject.
4. A successful persistence operation wakes the flush notifier and returns `true`.
5. If persistence is disabled, the message is sent immediately through NATS.
6. A direct publish succeeds only when serialization and the bounded NATS operation succeed.

A persistence failure is logged and returns `false`. A direct publication failure is also logged and returns `false`. The boolean therefore reports whether this module accepted the result through its selected path, not whether a remote backend has completed downstream processing.

```mermaid
flowchart TD
    Settle["settle(machine_id, message)"] --> Enabled{{"Store Enabled?"}}
    Enabled -->|"Yes"| Persist["Persist Settled Result"]
    Persist --> Persisted{{"Persistence Succeeded?"}}
    Persisted -->|"Yes"| Wake["Notify Flush Runner"]
    Wake --> True["Return true"]
    Persisted -->|"No"| FalsePersist["Log Persistence Failure"]
    FalsePersist --> False["Return false"]
    Enabled -->|"No"| Publish["Publish Directly"]
    Publish --> Published{{"Publish Succeeded?"}}
    Published -->|"Yes"| True
    Published -->|"No"| FalsePublish["Log Publish Failure"]
    FalsePublish --> False
```

### Immediate Settlement

The implementation also provides an internal immediate path for lifecycle operations where the agent may be removed immediately after reporting. This path publishes first instead of waiting for the normal outbox flush.

If the immediate publish fails and the result store is enabled, it falls back to queueing the result. If publication succeeds and persistence is enabled, it records the result for repeat handling. This preserves an audit or recovery record without making the caller wait for the outbox runner.

### Test Settlement

The test-only memory sink appends the message to a mutex-protected vector and returns success. The same sink is used by the internal send operation, so tests can inspect both normal settlement and direct-send behavior without a broker.

## Publication Semantics

The internal send operation serializes the complete `DeliveryResultMessage` to JSON and publishes it to the subject returned by `delivery_result_subject(machine_id)`.

The outcome controls the NATS publication method:

| Outcome | Publication method | Semantics |
| --- | --- | --- |
| `Acked` | Raw publish | Best effort. The result is an acknowledgement signal and does not wait for a NATS stream acknowledgement. |
| `Done` | Acknowledged publish | The publisher waits for the broker or stream acknowledgement according to its implementation. |
| `Failed` | Acknowledged publish | The failure result receives the same durable publication treatment as other terminal results. |

Every send is bounded by `FLUSH_PUBLISH_TIMEOUT_SECS`. A timeout is converted into an error, logged by the caller, and reported as an unsuccessful send. This prevents a blocked broker operation from holding the client indefinitely.

```mermaid
sequenceDiagram
    participant Client as Delivery Client
    participant Results as Services Delivery Results
    participant Store as Result Store
    participant Nats as NATS Publisher
    participant Backend as Backend Consumer
    Client->>Results: settle(machine_id, message)
    alt Result store enabled
        Results->>Store: delivery_settle(subject, message)
        Store-->>Results: Persisted
        Results-->>Client: true
        Results->>Nats: Flush persisted result
    else Result store disabled
        Results->>Nats: Serialize and publish
        alt Acked outcome
            Nats-->>Results: Best-effort send
        else Done or Failed outcome
            Nats->>Backend: Publish with acknowledgement
            Backend-->>Nats: Stream acknowledgement
        end
        Nats-->>Results: Send result
        Results-->>Client: true or false
    end
```

## Reliability And Failure Handling

The module uses two complementary delivery strategies:

- **Durable-first strategy:** When the result store is enabled, normal settlement writes to the local result store before the outbox runner publishes the message. This protects results across transient NATS or backend failures.
- **Direct strategy:** When the result store is disabled, normal settlement publishes immediately. This is useful for deployments that do not enable local result persistence, but it provides no local replay buffer.

The following behaviors are significant for maintainers:

- Queue persistence and direct publication are both asynchronous.
- A successful queue operation wakes the flush path with `Notify::notify_one`.
- Queue failures do not silently become direct publishes during normal settlement. The operation returns `false`, preserving the distinction between durable acceptance and direct transport.
- Immediate settlement is intentionally different: it tries direct publication first and only then falls back to persistence when possible.
- Logging includes the dispatch identifier and result value, which supports correlation without logging the entire message payload.
- Publish timeouts are treated as failures rather than retried inside this module. Recovery or subsequent flushing belongs to the result-store and outbox-runner layers.

## State And Data Flow

```mermaid
flowchart LR
    Message["Delivery Result Message"] --> Encode["JSON Serialization"]
    Encode --> Subject["machine.<machine_id>.<result_kind>"]
    Subject --> Acked{{"Outcome Is Acked?"}}
    Acked -->|"Yes"| BestEffort["Raw NATS Publish"]
    Acked -->|"No"| Confirmed["Acknowledged NATS Publish"]
    BestEffort --> Outcome["Publish Outcome"]
    Confirmed --> Outcome
    PersistPath["Persistent Settlement"] --> Journal["Result Store Record"]
    Journal --> Wakeup["Flush Notification"]
    Wakeup --> Encode
```

The persistent path is especially important for terminal delivery outcomes. The result store's ledger exposes delivery-settlement operations, while the result-outbox runner is responsible for later dispatch. Services Delivery Results coordinates those layers but does not implement their journal format or recovery algorithm.

## Operational Considerations

### Configuration

The publish timeout is controlled by `FLUSH_PUBLISH_TIMEOUT_SECS` in the client update configuration. Changing this value affects the maximum time allowed for each direct result publication and each outbox flush send.

The result-store enabled state determines whether normal settlements are persisted or sent directly. Operators should treat disabling the result store as a change in delivery durability, not merely a performance setting.

### Observability

The module emits informational logs when a result is queued or published. It emits error logs when persistence or publication fails and warning logs when an immediate publish succeeds but recording the result for repeats fails.

The dispatch identifier is the primary correlation field. It should be used with the machine identifier and result value when investigating missing or duplicated delivery results.

### Testing

The memory sink is the preferred unit-test seam for code that only needs to verify that a result was submitted. Integration tests that validate NATS acknowledgement behavior, timeout handling, or result-store recovery should exercise the production outbox dependencies separately.

## Related Components

The following components in the OpenFrame client participate in the surrounding delivery-result lifecycle:

- `models-delivery` defines `DeliveryResult`, `DeliveryResultMessage`, and the machine-scoped subject helper.
- `services-result-store-core` provides result persistence, journaling, recovery, and payload handling.
- `services-result-store-ledger` tracks delivery settlement state and applied sequences.
- `services-result-outbox-run-manager` drives the asynchronous flush of persisted results.
- `services-nats-message-publisher` provides raw and acknowledged NATS publication.
- `services-execution` and listener command handlers produce delivery outcomes that can be submitted here.

These components are part of the same OpenFrame client library assembly. Their source files should be consulted for persistence schema, recovery state transitions, command execution, and broker connection details; Services Delivery Results remains the boundary that chooses how an already-created result enters that pipeline.

## Summary

Services Delivery Results provides a narrow, reliability-aware API for reporting delivery outcomes. It combines machine-scoped NATS subjects, outcome-specific acknowledgement semantics, optional durable outbox persistence, bounded publication time, and a test-only memory sink. The result is a delivery path that can operate directly in lightweight deployments while supporting replay-oriented behavior when the result store is enabled.
