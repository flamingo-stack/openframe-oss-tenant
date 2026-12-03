# Delivery Results Service

The Delivery Results Service is the OpenFrame client component responsible for reporting the outcome of a delivered command or operation back to the server. It serializes a `DeliveryResultMessage`, routes it to a machine-specific NATS subject, and selects between durable outbox persistence and direct publication according to the availability of the client result store.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs inside this repository's OpenFrame client. Its source is [delivery_results.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/delivery_results.rs).

## Purpose And Responsibilities

The Delivery Results Service provides a small delivery boundary around three concerns:

- **Result construction boundary:** accepts a machine identifier and a `DeliveryResultMessage` containing a delivery reference, result state, and optional error.
- **Transport selection:** sends directly to NATS when the result store is unavailable, or records the result in the durable result outbox when durability is enabled.
- **Delivery guarantees:** uses best-effort core NATS publication for intermediate `Acked` results and JetStream publication with a server acknowledgement for terminal results such as `Done` and `Failed`.

The service does not execute commands, interpret command payloads, or decide the business meaning of a result. Those responsibilities belong to the delivery and execution services that produce `DeliveryResultMessage` values.

## Position In The Client

The service sits between result-producing client workflows and the result transport infrastructure. The result model supplies the wire contract and subject naming, the NATS publisher supplies transport operations, and the result store supplies persistence and later outbox dispatch.

```mermaid
flowchart LR
    Producer["Delivery Or Execution Producer"] --> Facade["Delivery Results Service"]
    Facade --> Decision{{"Result Store Enabled?"}}
    Decision -->|"Yes"| Store["Result Store Delivery Ledger"]
    Store --> Wake["Flush Notification"]
    Wake --> Outbox["Result Outbox Run Manager"]
    Outbox --> Publisher["NATS Message Publisher"]
    Decision -->|"No"| Publisher
    Publisher --> NATS["NATS Or JetStream"]
    NATS --> Backend["OpenFrame Backend"]
```

## Component Structure

### Delivery Results Facade

`DeliveryResults` is a cloneable facade over an internal `Sink`. Cloning shares the underlying outbox state through `Arc`, so callers can retain the service across asynchronous tasks without duplicating the publisher, store, or flush notifier.

The production sink is `Sink::Outbox`, which contains an `Outbox` with:

- `NatsMessagePublisher` for direct or acknowledged publication.
- `Arc<ResultStore>` for durable result storage.
- `Arc<Notify>` to wake the outbox dispatcher after a result is persisted.

A test-only `Sink::Memory` captures messages in an in-memory vector. This keeps service tests independent from NATS and the on-disk result store without changing production behavior.

### Delivery Result Contract

A `DeliveryResultMessage` contains:

| Field | Role |
| --- | --- |
| `delivery` | Delivery reference, including the dispatch identity used for correlation. |
| `result` | One of `Acked`, `Done`, or `Failed`. |
| `error` | Optional failure detail serialized only when present. |

The service derives the destination subject from the machine identifier using the delivery model's subject helper. The resulting shape is `machine.<machine-id>.delivery-result`, with the delivery-result suffix defined by the shared model contract.

### Result Store Integration

When enabled, the `ResultStore` provides a durable delivery ledger and outbox. The normal `settle` path calls `delivery_settle`, which persists the result as a settled delivery and then notifies the outbox runner. This allows the result to survive a temporary transport failure and be retried by the result-outbox subsystem.

The result store can degrade to a disabled state if its database cannot be opened after recovery handling. In that state, `ResultStore::enabled()` returns false and the Delivery Results Service falls back to direct publication.

### NATS Publication Integration

The publisher exposes two relevant transport modes:

- `publish_raw` sends through core NATS and flushes the client connection. This is used for `Acked`, where the result is best effort.
- `publish_acked` sends through JetStream and waits for the stream acknowledgement. This is used for non-`Acked` results, ensuring that terminal results are accepted by the stream before the operation is considered published.

All publication attempts are bounded by `FLUSH_PUBLISH_TIMEOUT_SECS`. A timeout is converted into a failed publication result rather than allowing the task to wait indefinitely.

## Construction And Lifecycle

`DeliveryResults::new` receives already-configured infrastructure and constructs the production outbox sink. It does not open the result store, establish the NATS connection, or start the outbox runner itself. Those lifecycle responsibilities are supplied by the surrounding client composition.

```mermaid
sequenceDiagram
    participant Client as Client Composition
    participant Results as Delivery Results Service
    participant Store as Result Store
    participant Runner as Result Outbox Runner
    participant Pub as NATS Publisher

    Client->>Results: new(publisher, store, flush)
    Client->>Runner: start result dispatch loop
    Note over Results,Runner: Both share the result store and flush notifier
    Client->>Results: settle(machine_id, message)
    Results->>Store: delivery_settle(subject, message)
    Store-->>Results: persisted
    Results->>Runner: notify flush
    Runner->>Pub: publish pending result
```

## Settlement Flow

The public `settle` operation chooses the persistence strategy at call time:

1. It inspects `ResultStore::enabled()`.
2. If enabled, it persists the result through the delivery ledger.
3. On successful persistence, it signals the flush notifier and returns `true`.
4. If persistence fails, it logs the dispatch identifier and result state, then returns `false`.
5. If the store is disabled, it publishes immediately and returns whether publication succeeded.

This makes durable persistence the preferred path. A successful `settle` with an enabled store means the result has been accepted by the local outbox, not necessarily that the backend has already received it.

```mermaid
flowchart TD
    Start["Settle Delivery Result"] --> Enabled{{"Result Store Enabled?"}}
    Enabled -->|"Yes"| Persist["Persist Settled Delivery"]
    Persist --> Persisted{{"Persistence Succeeded?"}}
    Persisted -->|"Yes"| Notify["Notify Outbox Flush"]
    Notify --> ReturnTrue["Return True"]
    Persisted -->|"No"| ReturnFalse["Log Error And Return False"]
    Enabled -->|"No"| Publish["Publish Immediately"]
    Publish --> Published{{"Publication Succeeded?"}}
    Published -->|"Yes"| ReturnTrue
    Published -->|"No"| ReturnFalse
```

## Immediate Settlement For Shutdown Paths

The implementation also provides the crate-visible `settle_now` operation for paths where the agent is about to remove itself and cannot wait for the normal outbox loop. It changes the ordering used by normal settlement:

1. Publish immediately.
2. If publication fails and the result store is enabled, queue the result in the store as a fallback.
3. If publication succeeds and the store is enabled, record the result in the delivery ledger without treating it as a pending outbox item. This preserves the result for repeat handling while avoiding a second ordinary dispatch.
4. Return the publication or fallback outcome.

This path is intentionally different from `settle`: direct publication is attempted first because the caller may terminate before the asynchronous outbox can drain.

## Publication Semantics By Result State

| Result state | Transport | Confirmation | Operational meaning |
| --- | --- | --- | --- |
| `Acked` | Core NATS via `publish_raw` | NATS client flush | Best-effort acknowledgement, suitable for an intermediate delivery acknowledgement. |
| `Done` | JetStream via `publish_acked` | JetStream publish acknowledgement | Terminal successful result accepted by the stream. |
| `Failed` | JetStream via `publish_acked` | JetStream publish acknowledgement | Terminal failure result accepted by the stream. |

The service serializes the complete message before transport. Serialization failure prevents publication and is returned through the internal send operation as an error.

## Error Handling And Observability

The service records structured logs using the delivery dispatch identifier and result state:

- Successful queueing logs `Delivery result queued`.
- Successful direct publication logs `Delivery result published`.
- Store failures log that the backend closes the delivery on timeout, because a missing result can leave the remote delivery unresolved.
- Publication failures log the transport error.
- A failed post-publication ledger record in `settle_now` is warned about, but does not turn an already-published result into a failed settlement. The warning indicates that repeat retention could not be maintained.

Callers should treat a `false` return from `settle` or `settle_now` as an unsuccessful handoff to the local result pipeline. A `true` return from the durable `settle` path means local persistence succeeded; it is not proof that the remote backend has consumed the message.

## Durability And Recovery

The service relies on neighboring result-store behavior for crash recovery and retry:

- `delivery_settle` persists a settled delivery and prunes the store when necessary.
- The result outbox runner is woken through the shared `Notify` instance and can publish pending records later.
- The result ledger can recover in-flight deliveries after a restart and mark interrupted deliveries as failed.
- If the result database is unavailable, the store can operate in a degraded, non-durable mode, causing the service to use direct publication instead.

These behaviors make the service a transport boundary rather than the owner of retry scheduling. Retry and recovery policy remains in the result store and result outbox components.

## Concurrency And Testing

`DeliveryResults` is cloneable and internally uses reference-counted state. Multiple asynchronous producers can therefore share one configured service. The flush notifier is also shared with the outbox runner, allowing a successful persistence operation to wake dispatch promptly without polling.

For tests, `DeliveryResults::in_memory` creates a memory sink and returns both the service and the captured message collection. The test sink appends messages under a mutex and reports success, allowing callers to verify ordering and message contents without requiring a NATS server or database.

## Configuration And Dependencies

The implementation consumes the following dependencies:

| Dependency | Function |
| --- | --- |
| `openframe_agent_lib` delivery models | Defines `DeliveryResult`, `DeliveryResultMessage`, delivery references, and machine-specific subject construction. |
| `ResultStore` | Provides durable settlement, repeat retention, pruning, and recovery support. |
| `NatsMessagePublisher` | Publishes raw core NATS messages or JetStream-acknowledged messages. |
| `tokio::sync::Notify` | Signals the result outbox when a durable result is ready. |
| `FLUSH_PUBLISH_TIMEOUT_SECS` | Bounds each publication attempt. |
| `serde_json` | Encodes the result message for NATS transport. |
| `tracing` | Emits structured success, warning, and error logs. |

In this repository's ecosystem, the client is built against OpenFrame OSS Library version `7.0.11` for the Maven-facing dependency set, while the client library artifact is identified as `openframe_agent_lib`. The source implementation documented here is the OpenFrame OSS Library source linked above; the tenant repository runs it through its OpenFrame client application.

## Operational Guidance

- Prefer `settle` for ordinary delivery completion because it preserves results locally before asynchronous dispatch.
- Use the immediate settlement path only when the client or agent is shutting down and cannot wait for the outbox runner.
- Investigate repeated `false` returns as either result-store persistence failures, NATS connectivity failures, serialization failures, or publication timeouts.
- Treat `Acked` as best effort and use `Done` or `Failed` for terminal outcomes that must be accepted by JetStream.
- Preserve the dispatch identifier in logs and diagnostics because it is the primary correlation value emitted by the service.

## Source Reference

The implementation is maintained in the OpenFrame OSS Library repository:

- [Delivery Results Service source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/delivery_results.rs)

The source reference is intentionally linked to the library repository because this module is supplied by that artifact and consumed by the OpenFrame client in this repository.
