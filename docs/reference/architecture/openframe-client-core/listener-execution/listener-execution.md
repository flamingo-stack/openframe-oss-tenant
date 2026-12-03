# Listener Execution

The Listener Execution module is the NATS message-consumption and result-delivery boundary for the OpenFrame client. It subscribes to machine-scoped execution subjects, converts wire messages into executable requests, acknowledges receipt, delegates scripts to the execution service, and publishes execution results.

The implementation is supplied by the `openframe_agent_lib` client library in the OpenFrame OSS Library and is run by this repository's OpenFrame client. The source file is [execution_listener.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/execution_listener.rs).

## Purpose And Scope

Listener Execution coordinates four concerns:

- **Subscription:** creates a machine-specific NATS subscription for the execution message kind represented by the generic message type `M`.
- **Dispatch:** parses each payload, applies the message type's privilege policy, and sends one or more requests to `ExecutionService`.
- **Acknowledgement:** emits an `ExecutionAck` as soon as the request has been parsed and converted into execution requests.
- **Result delivery:** stores or publishes acknowledgements and results, using the durable result store when enabled and an in-memory retry path otherwise.

It does not define script execution itself. Platform-specific execution belongs to `ExecutionService` and its executor dependencies. It also does not own long-term NATS connection management; it observes `NatsConnectionManager` and resubscribes when the active client is replaced.

## Architectural Position

Listener Execution sits between the control-plane message transport and local execution. The listener is instantiated with concrete service dependencies, while the generic `M` type supplies the message-specific wire format, subject kind, result kind, durability choice, and privilege policy.

```mermaid
flowchart LR
    ControlPlane["Control Plane"] -->|"NATS execution message"| Nats["NATS Connection"]
    Nats --> Listener["ExecutionListener<M>"]
    Listener -->|"parse and convert"| Requests["Execution Requests"]
    Requests --> Executor["ExecutionService"]
    Executor --> Result["RMM Result"]
    Listener -->|"receipt"| Ack["Execution Acknowledgement"]
    Result --> Store["ResultStore"]
    Store --> Publisher["NATS Message Publisher"]
    Result --> Publisher
```

The surrounding client supplies the following collaborators:

| Collaborator | Responsibility in Listener Execution |
| --- | --- |
| `NatsConnectionManager` | Provides the current NATS client and signals client replacement. |
| `NatsMessagePublisher` | Publishes raw or stream-acknowledged messages and exposes the maximum payload size. |
| `ExecutionService` | Executes individual `ExecutionRequest` values and returns `RmmResult` values. |
| `AgentConfigurationService` | Provides the machine identifier used in subjects and acknowledgements. |
| `ResultStore` | Journals outbound work, stores completed results, and supports recovery and later flushing. |
| `Notify` values | Wake the result-outbox machinery and optionally notify tests or lifecycle coordinators that a message was handled. |

## Core Components

### `ExecutionListener<M>`

`ExecutionListener<M>` owns the listener dependencies and is cloneable. Clones share service handles, the result store, and notification objects through their respective clone and `Arc` implementations. The `PhantomData<fn() -> M>` marker associates the listener with the message type without storing a message instance.

The implementation requires `M` to implement `ExecutionMessage + 'static`. The trait determines the following message-specific behavior:

- `KIND`: the inbound subject suffix and logging kind.
- `RESULT_KIND`: the outbound result subject suffix.
- `DURABLE`: whether the listener should use the journaled execution path when the result store is enabled.
- `PRIVILEGE_POLICY`: the privilege policy copied onto every converted request.
- Payload parsing and conversion through `from_payload` and `to_requests`.

### `new`

`new` assembles the listener from its transport, execution, configuration, and persistence dependencies. It starts without a handled-message notification. The optional notification can be added fluently with `on_message_handled`.

### `on_message_handled`

`on_message_handled` stores an `Arc<Notify>` and returns the listener. After a message's execution path has been scheduled and delivery work has been initiated, `handle_message` calls `notify_one`. This hook is useful for lifecycle coordination and tests; it is not the result-delivery acknowledgement mechanism.

### `start`

`start` spawns a long-lived Tokio task and returns its `JoinHandle`. The task repeatedly invokes the private listener loop:

1. Log that the listener is starting.
2. Subscribe to the current machine subject.
3. Process messages until the stream ends or the NATS client is replaced.
4. Log the exit condition.
5. Wait for `RECONNECTION_DELAY_MS`.
6. Reconnect and subscribe again.

The outer loop intentionally continues after listener errors, unexpected stream termination, and client replacement. Consequently, a returned join handle represents a continuously retrying background task rather than one bounded subscription attempt.

### `on_message_handled` And `start` Lifecycle

The listener has two separate lifecycle signals:

- NATS client replacement causes the active subscription loop to exit so a new client can be obtained.
- The optional handled notification is emitted after the current message has been processed far enough to execute or enqueue its outbound work.

Neither signal means that every result has reached the server. Durable delivery may still be pending in `ResultStore` after the handled notification fires.

## Subscription And Reconnection Flow

The private `listen` method obtains a replacement watcher and the current NATS client from `NatsConnectionManager`. It reads the machine ID from `AgentConfigurationService` and constructs the subject:

```text
machine.<machine_id>.<M::KIND>
```

The subscription stream is inspected for logging, then passed to `run_unbounded`. The listener waits for either the stream task to finish or the connection manager's replacement watcher to change.

```mermaid
sequenceDiagram
    participant L as Listener Execution
    participant C as NATS Connection Manager
    participant A as Agent Configuration
    participant N as NATS Server
    participant S as Subscription
    L->>C: Get current client
    L->>A: Get machine ID
    L->>N: Subscribe to machine ID and message kind
    N-->>S: Deliver execution messages
    C-->>L: Signal client replacement
    L->>S: Stop current listen attempt
    L->>L: Wait for reconnection delay
    L->>C: Obtain replacement client
```

`run_unbounded` receives stream items and spawns one Tokio task per item. Messages are therefore handled concurrently, without an internal queue-size limit in this module. Ordering between separate messages is not guaranteed by the listener.

## Message Handling Flow

For each NATS message, `handle_message` performs these operations:

1. Decode the payload lossily as UTF-8.
2. Parse the payload with `M::from_payload`.
3. Log and skip malformed messages without terminating the subscription.
4. Extract the execution ID and optional schedule ID.
5. Convert the message into requests with `M::to_requests`.
6. Apply `M::PRIVILEGE_POLICY` to every request.
7. Send an `ExecutionAck` through the outbound delivery path.
8. Select the durable or non-durable execution path.
9. Notify the optional handled-message watcher.

The schedule ID is represented as `-` in log fields when a message does not supply one. Script IDs use the same placeholder for logging and journal keys when a request has no script ID.

```mermaid
flowchart TD
    Receive["Receive NATS message"] --> Decode["Decode payload as UTF-8"]
    Decode --> Parse["Parse with message type M"]
    Parse -->|"Invalid"| Skip["Log and skip message"]
    Parse -->|"Valid"| Convert["Convert to execution requests"]
    Convert --> Policy["Apply privilege policy"]
    Policy --> Ack["Acknowledge receipt"]
    Ack --> Durable{{"Durable execution enabled?"}}
    Durable -->|"Yes"| Journal["Journal batch"]
    Durable -->|"No"| Execute["Execute requests"]
    Journal --> Execute
    Execute --> Complete["Encode and deliver results"]
    Complete --> Notify["Notify handled-message watcher"]
```

## Receipt Acknowledgement

The acknowledgement is created before scripts are executed. It contains:

- The execution ID.
- The machine ID.
- The optional schedule ID.
- All script IDs present in the converted requests.

It is serialized as JSON and delivered with a stable key of `ack:<execution_id>` to:

```text
machine.<machine_id>.<EXECUTION_ACK_KIND>
```

Serialization failure is logged and does not abort script handling. The acknowledgement uses the same result-store or fallback-publisher policy as other outbound messages.

This is a receipt acknowledgement, not a completion acknowledgement. Completion is represented by the result messages produced after execution.

## Non-Durable Execution Path

The non-durable path is used when `M::DURABLE` is false or when the result store is disabled. Requests are processed one at a time within the message task:

1. Execute the request with `ExecutionService`.
2. Log exit code, timeout state, and execution duration.
3. Encode the `RmmResult` using the current NATS payload limit.
4. Deliver the encoded result using the request's journal key.

When the result store is disabled, `deliver` starts a detached fallback publishing task. That task retries with exponential backoff, capped by the configured maximum delay and attempt count. Subjects that require stream acknowledgement use `publish_acked`; other subjects use `publish_raw`.

```mermaid
flowchart TD
    Request["Execution request"] --> Run["ExecutionService execute"]
    Run --> Encode["Encode result within payload limit"]
    Encode --> StoreEnabled{{"Result store enabled?"}}
    StoreEnabled -->|"Yes"| Enqueue["Enqueue outbound result"]
    StoreEnabled -->|"No"| Fallback["Spawn fallback publisher"]
    Fallback --> Retry["Retry with bounded backoff"]
    Enqueue --> Flush["Notify result flush"]
    Retry --> Published["Publish or report loss"]
```

## Durable Execution Path

The durable path is used when both `M::DURABLE` and `ResultStore::enabled()` are true. It protects execution results against process or connection interruptions by journaling work before execution:

1. Create one `JournalRecord` per request.
2. Record the result subject, execution metadata, machine ID, script ID, and creation timestamp.
3. Call `journal_batch` with the message execution ID.
4. If the batch is already in flight, treat the delivery as a redelivery and skip it.
5. Notify the result-outbox machinery that work is available.
6. Mark each journal entry as started.
7. Execute the request.
8. Encode the result within the publisher payload limit.
9. Persist the completed result in the journal.
10. Notify the result-outbox machinery again so the result can be published.

The batch-level duplicate check prevents a redelivered execution message from starting a second copy while its original batch remains in flight. It is not a general concurrency limit for unrelated execution messages.

```mermaid
flowchart TD
    Requests["Converted requests"] --> Records["Build journal records"]
    Records --> Batch["Journal execution batch"]
    Batch --> Existing{{"Batch already in flight?"}}
    Existing -->|"Yes"| Stop["Skip redelivery"]
    Existing -->|"No"| Mark["Mark request started"]
    Mark --> Execute["Execute request"]
    Execute --> Encode["Encode result"]
    Encode --> Complete["Persist completed result"]
    Complete --> Flush["Notify result flush"]
```

If batch journaling fails, the listener logs the error and falls back to direct best-effort processing. Direct processing still executes every request and calls `deliver`, allowing the result store or fallback publisher to handle each outbound result.

If completion persistence fails after execution, the listener attempts a raw direct publish. On successful direct publication it removes the journal entry. If either publication or cleanup fails, the error is logged for recovery or operational investigation.

## Result Encoding And Delivery

`encode_for_publish` asks `NatsMessagePublisher` for its maximum payload and converts that value through `payload_limit`. `ResultStore::encode_result` then encodes the result within the permitted limit. This keeps the listener aligned with the active transport capacity instead of assuming a fixed message size.

The delivery policy is:

| Result-store state | Delivery behavior |
| --- | --- |
| Enabled | Enqueue the subject and bytes in `ResultStore`, then notify the flush worker. |
| Disabled | Spawn a detached publisher with bounded retries. |
| Durable completion persistence fails | Publish directly, then remove the journal entry if publication succeeds. |
| Outbound enqueue fails | Log the failure and drop that outbound item from this attempt. |

The listener itself does not flush the durable store. A separate result-outbox service is responsible for publishing queued records and recovering pending journal entries.

## Error Handling And Recovery

The listener is designed to keep the subscription alive across individual failures:

- **Malformed payload:** log and skip the message.
- **Acknowledgement serialization failure:** log and continue with execution.
- **NATS subscription failure:** return from the current listen attempt and let `start` retry.
- **NATS client replacement:** stop the current subscription and resubscribe with the replacement client.
- **Journal batch failure:** execute through the direct best-effort fallback.
- **Result completion failure:** attempt direct raw publication and journal cleanup.
- **Fallback publication failure:** retry in memory and log loss after all attempts are exhausted.

The outer reconnection loop has no terminal error branch. This makes the listener resilient, but it also means persistent configuration or transport failures appear as repeated logs and retries rather than as a stopped task.

## Concurrency And Ordering

Each received stream item is passed to a separately spawned Tokio task. Important consequences include:

- Multiple execution messages can run concurrently.
- Results from separate messages can complete out of order.
- The listener does not provide a per-machine or per-execution concurrency limit.
- The result store's batch identity protects durable redelivery, but does not serialize all executions.
- `message_handled` notification indicates handling progress, not global completion of all spawned work.

Operational capacity controls therefore belong in `ExecutionService`, the executor layer, NATS configuration, or the result-store/outbox design rather than in this listener's stream adapter.

## Observability

The module emits structured tracing fields that help correlate transport activity and script outcomes:

- `kind`: the generic message kind.
- `subject`: inbound or outbound NATS subject.
- `execution_id`: logical execution identifier.
- `schedule_id`: schedule identifier or `-`.
- `script_id`: script identifier or `-`.
- `attempt`: fallback publish attempt number.
- `exit_code`, `timed_out`, and `execution_time_ms`: execution outcome fields.

The normal lifecycle messages include listener start, active subscription, message receipt, execution completion, reconnection, client replacement, malformed payloads, journaling failures, and publication retries.

## Configuration And Runtime Assumptions

The listener reads retry and reconnection values from the client update configuration module:

- `RECONNECTION_DELAY_MS` controls the delay between listen attempts.
- `FALLBACK_PUBLISH_INITIAL_RETRY_DELAY_MS` controls the first fallback retry delay.
- `FALLBACK_PUBLISH_MAX_RETRY_DELAY_MS` caps exponential backoff.
- `FALLBACK_PUBLISH_MAX_RETRIES` bounds fallback attempts.

The machine ID must be available from `AgentConfigurationService` before subscription. NATS must support the subjects generated from the machine ID and message-kind constants. The result store and its outbox runner must share compatible journal keys and subject metadata for durable delivery to work correctly.

## Extension Points

A new execution message family can reuse Listener Execution by implementing the `ExecutionMessage` contract. The message implementation should define parsing, request conversion, message and result kinds, durability, and privilege policy. The listener then supplies the common subscription, acknowledgement, execution, journaling, encoding, and retry behavior.

This separation keeps message-schema concerns in the execution model modules while keeping transport and delivery guarantees in Listener Execution. Changes to result persistence, NATS publishing, or local script execution should be made in their respective services unless the listener's orchestration contract also changes.

## Source And Ownership

Listener Execution is runtime code from the OpenFrame OSS Library, consumed by the client artifact in this repository. Refer to the verified upstream source for exact Rust signatures and implementation details: [execution_listener.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/execution_listener.rs).
