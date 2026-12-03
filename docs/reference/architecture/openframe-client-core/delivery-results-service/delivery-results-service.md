# Delivery Results Service

The Delivery Results Service is the OpenFrame client component responsible for settling delivery outcomes and sending them to the tenant backend. It runs in the Rust client library supplied by the OpenFrame OSS Library and is assembled into the client runtime used by OpenFrame OSS Tenant.

The service converts a delivery outcome into a machine-scoped NATS message. Depending on result-store availability and the lifecycle of the client process, it either persists the result for reliable outbox delivery or publishes it immediately. The implementation is provided by [`delivery_results.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/delivery_results.rs).

## Purpose And Scope

Delivery Results Service provides three related responsibilities:

- Select an outbox-backed or test-only in-memory sink.
- Persist delivery results when the durable result store is enabled.
- Publish results to the machine-specific NATS subject with result-dependent delivery guarantees.

The service does not execute the delivered operation, interpret the operation payload, or decide whether a delivery succeeded. Those decisions are represented by `DeliveryResultMessage`, which contains a delivery reference, a `DeliveryResult` value, and an optional error string.

## Position In The Client Runtime

The service belongs to the `openframe-client-core` service layer. It depends on the delivery model, the NATS message publisher, and the result store. The tenant repository consumes this functionality through the `openframe_agent_lib` artifact published by the OpenFrame OSS Library.

```mermaid
flowchart LR
    Execution["Client Operation"] --> Result["Delivery Result Message"]
    Result --> Service["Delivery Results Service"]
    Service --> Decision{{"Result Store Enabled?"}}
    Decision -->|"Yes"| Outbox["Durable Result Outbox"]
    Decision -->|"No"| Publish["NATS Publisher"]
    Outbox --> Flush["Outbox Flush Signal"]
    Outbox --> Publish
    Publish --> Subject["Machine Delivery Result Subject"]
```

## Core Components

### DeliveryResults

`DeliveryResults` is a cloneable façade around the selected sink. Its public constructor is:

```rust
pub fn new(
    publisher: NatsMessagePublisher,
    store: Arc<ResultStore>,
    flush: Arc<Notify>,
) -> Self
```

The constructor creates an outbox sink containing:

- `NatsMessagePublisher` for NATS publication.
- `Arc<ResultStore>` for durable result storage and replay.
- `Arc<Notify>` for waking the result-outbox run manager after a result is queued.

In test builds, `in_memory` creates a sink backed by a mutex-protected vector of `DeliveryResultMessage` values. This isolates service behavior from NATS and persistent storage.

### settle

`settle` is the normal asynchronous settlement operation:

```rust
pub async fn settle(&self, machine_id: &str, message: DeliveryResultMessage) -> bool
```

Its behavior is:

1. If the result store is enabled, call the outbox queue path.
2. If the result store is disabled, publish the message directly.
3. In test builds, append the message to the in-memory collection.
4. Return `true` only when the selected operation succeeds.

When queueing succeeds, the service records the message through `delivery_settle` and calls `Notify::notify_one` so an outbox worker can attempt publication. A persistence failure is logged and returns `false`.

### settle_now

`settle_now` is an internal lifecycle-sensitive operation used when the agent may be removed immediately after reporting its result:

```rust
pub(crate) async fn settle_now(
    &self,
    machine_id: &str,
    message: DeliveryResultMessage,
) -> bool
```

It always attempts publication first. If publication fails and the result store is enabled, it falls back to queueing the message. If publication succeeds and the result store is enabled, it also records the published result with `delivery_record`, allowing repeat or recovery handling without marking it as a newly pending settlement.

This ordering prevents the result from waiting behind an outbox worker that may no longer be running after agent removal.

### send

`send` is the internal publication boundary:

```rust
pub(crate) async fn send(
    &self,
    machine_id: &str,
    message: &DeliveryResultMessage,
) -> Result<()>
```

It delegates to the outbox publisher in production and appends a clone to the in-memory test sink when tests are enabled. The outbox publisher serializes the message as JSON, selects the appropriate NATS publish mode, and applies the configured flush timeout.

## Delivery Message Model

A `DeliveryResultMessage` has the following logical shape:

```rust
pub struct DeliveryResultMessage {
    pub delivery: DeliveryRef,
    pub result: DeliveryResult,
    pub error: Option<String>,
}
```

`error` is omitted during serialization when it is absent. The result enum has three outcomes:

| Result | Meaning | Publication mode |
|---|---|---|
| `Acked` | The client acknowledges receipt or acceptance of a delivery. | Best-effort raw publication. |
| `Done` | The delivery completed successfully. | Acknowledged publication. |
| `Failed` | The delivery completed unsuccessfully. | Acknowledged publication. |

The implementation intentionally treats `Acked` differently from terminal results. The source comment describes this as best effort because a result is only considered durable after the stream has stored it. `Done` and `Failed` use the acknowledged publisher operation so the client can receive broker-level confirmation.

## NATS Subject Routing

The service derives the destination subject from the machine identifier using `delivery_result_subject`:

```text
machine.<machine_id>.<delivery-result-kind>
```

The exact delivery-result kind is defined by the shared delivery model. Callers should provide the machine identifier associated with the active agent; the service does not validate or normalize that identifier before constructing the subject.

```mermaid
flowchart TD
    Machine["Machine Identifier"] --> SubjectBuilder["delivery_result_subject"]
    Message["Delivery Result Message"] --> Json["JSON Serialization"]
    SubjectBuilder --> Publish["NATS Publication"]
    Json --> Publish
    Publish --> Broker["Tenant NATS Stream"]
```

## Outbox And Reliability Behavior

The outbox path is selected when `ResultStore::enabled()` returns true. The result store receives the message through `delivery_settle`, which stores the settled record and prunes entries when necessary. After persistence, the service signals the outbox run manager with `flush.notify_one()`.

This creates a durable handoff:

```mermaid
sequenceDiagram
    participant Caller
    participant Service as Delivery Results Service
    participant Store as Result Store
    participant Worker as Outbox Worker
    participant Publisher as NATS Publisher
    participant Stream as Tenant Stream
    Caller->>Service: settle(machine_id, message)
    Service->>Store: delivery_settle(subject, message)
    Store-->>Service: Stored
    Service->>Worker: notify_one()
    Service-->>Caller: true
    Worker->>Store: Load pending result
    Worker->>Publisher: Publish result
    Publisher->>Stream: Send to machine subject
```

If persistence fails, `settle` returns `false` and logs that the backend may close the delivery on timeout. If direct publication fails, the service logs the publication error and returns `false`.

## Immediate Settlement Flow

Immediate settlement is intentionally different from normal settlement:

```mermaid
flowchart TD
    Start["settle_now Called"] --> Direct["Publish Immediately"]
    Direct --> Published{{"Published?"}}
    Published -->|"Yes"| Record{{"Result Store Enabled?"}}
    Published -->|"No"| Fallback{{"Result Store Enabled?"}}
    Fallback -->|"Yes"| Queue["Queue Result In Outbox"]
    Fallback -->|"No"| Failed["Return False"]
    Record -->|"Yes"| Repeat["Record For Repeats"]
    Record -->|"No"| Success["Return True"]
    Queue --> QueueResult["Return Queue Outcome"]
    Repeat --> Success
```

A successful immediate publication is reported as successful even if the secondary record-for-repeats operation fails. That secondary failure is logged as a warning rather than changing the publication result. If immediate publication fails, queueing is attempted only when the result store is enabled.

## Timeout And Error Handling

Publication is wrapped in a timeout using `FLUSH_PUBLISH_TIMEOUT_SECS` from the client update configuration. A timeout is converted into an error equivalent to `publish timed out`, so callers receive the same boolean failure result as they would for serialization, connection, or broker errors.

The service logs the dispatch identifier and result for operational diagnosis:

- Successful queueing logs `Delivery result queued`.
- Successful publication logs `Delivery result published`.
- Persistence failures log `Failed to persist delivery result`.
- Publication failures log `Failed to publish delivery result`.
- Secondary recording failures in `settle_now` log a warning while preserving the successful publication outcome.

The boolean return value is therefore an operational acknowledgement of the selected handoff, not a guarantee that the remote backend has completed processing the delivery.

## Sink Selection And Testability

Production instances always use `Sink::Outbox`. The test-only `Sink::Memory` variant avoids network and filesystem dependencies and stores messages in an `Arc<Mutex<Vec<DeliveryResultMessage>>>`.

The in-memory sink is useful for verifying:

- The message passed to `settle` is retained.
- The service returns success for test publication.
- `send` stores a cloned message.
- The result model and optional error field survive the service boundary.

The memory sink does not model NATS acknowledgement behavior, publication timeouts, result-store pruning, or outbox recovery. Those behaviors require integration coverage around the production sink.

## Operational Invariants

Maintainers should preserve these invariants when changing the service:

1. Every production result is addressed to the subject derived from the supplied machine identifier.
2. `Acked` uses best-effort raw publication, while `Done` and `Failed` use acknowledged publication.
3. Enabled result storage is preferred for normal `settle` calls.
4. `settle_now` publishes before queueing because the client may be removed immediately afterward.
5. A successful queue operation wakes the outbox worker.
6. A publication timeout is treated as a failed publication.
7. A secondary persistence failure after successful immediate publication must not report the publication as failed.
8. The service must not expose the mutable production sink or bypass the result-store abstraction.

## Integration Boundary

The Delivery Results Service is a library component rather than an HTTP endpoint or independently deployed process. At runtime, it participates in the OpenFrame client’s delivery lifecycle and communicates with the tenant platform through NATS. Its immediate collaborators are the shared delivery models, `NatsMessagePublisher`, `ResultStore`, and the result-outbox runner.

The implementation source and the authoritative dependency context are maintained in the OpenFrame OSS Library at the version used by the tenant client. For changes to message fields, subjects, acknowledgement semantics, or persistence states, update the shared delivery model and result-store contracts together with this service.

## Summary

Delivery Results Service provides the reliability boundary between client-side delivery processing and tenant-side result consumption. It supports durable outbox delivery when available, direct publication when persistence is disabled, and an immediate publication path for shutdown-sensitive results. Its result-dependent NATS semantics, bounded publication timeout, and explicit fallback behavior make delivery outcomes observable without coupling delivery execution to the transport implementation.
