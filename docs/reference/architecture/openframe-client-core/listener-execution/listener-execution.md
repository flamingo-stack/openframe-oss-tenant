# Listener Execution

The Listener Execution module is the OpenFrame client runtime component that receives execution messages from NATS, converts them into script requests, runs those requests on the managed machine, and publishes execution acknowledgements and results. It is implemented by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is run by this repository's OpenFrame client.

Source implementation: [execution_listener.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/execution_listener.rs)

## Purpose And Scope

Listener Execution provides the message-to-execution boundary for agent-side script execution. Its responsibilities are to:

- Subscribe to a machine-specific execution subject.
- Detect NATS client replacement and resubscribe automatically.
- Parse an execution message through the `ExecutionMessage` trait.
- Apply the message type's privilege policy to each `ExecutionRequest`.
- Acknowledge receipt before running scripts.
- Execute one or more requests through `ExecutionService`.
- Persist outbound results through `ResultStore` when durable delivery is enabled.
- Fall back to bounded in-memory retries when durable result storage is unavailable.
- Notify the result flusher and optional test or lifecycle observers.

The module does not define the script execution engine or the wire-specific message formats. Those concerns are supplied by `ExecutionService` and implementations of `ExecutionMessage`.

## Architectural Context

Listener Execution sits between the NATS transport, the client execution service, and the result-delivery subsystem. The listener is generic over `M`, allowing several execution message kinds to share the same lifecycle while selecting their own subject kind, result kind, durability setting, and privilege policy.

```mermaid
flowchart LR
    ControlPlane["OpenFrame Control Plane"] -->|"NATS execution message"| Nats["NATS Server"]
    Nats --> Connection["NatsConnectionManager"]
    Connection --> Listener["ExecutionListener<M>"]
    Listener --> Parser["ExecutionMessage parser"]
    Parser --> Requests["ExecutionRequest values"]
    Requests --> Executor["ExecutionService"]
    Executor --> Result["RmmResult"]
    Listener --> Ack["ExecutionAck"]
    Ack --> Publisher["NatsMessagePublisher"]
    Result --> Store["ResultStore journal"]
    Store --> Publisher
    Publisher --> Nats
    Config["AgentConfigurationService"] --> Listener
```

The implementation is supplied by `openframe_agent_lib` version `0.0.5`, consumed by the OpenFrame OSS Tenant client. The source file belongs to OpenFrame OSS Library rather than this repository, but its runtime behavior is part of the client assembled here.

## Core Components

### ExecutionListener

`ExecutionListener<M>` owns the collaborators required for the full execution lifecycle:

- `NatsConnectionManager` supplies the current NATS client and reports client replacement.
- `NatsMessagePublisher` publishes acknowledgements and non-journaled results.
- `ExecutionService` runs the requested scripts.
- `AgentConfigurationService` provides the machine identifier used in subjects.
- `Arc<ResultStore>` journals outbound messages and completed results when enabled.
- `Arc<Notify>` named `flush_notify` wakes the result outbox or equivalent flush worker after new durable work is available.
- An optional `message_handled` notification supports coordination with tests or the surrounding client lifecycle.

The `PhantomData<fn() -> M>` marker retains the message type at compile time without storing a value of that type. `ExecutionListener` is cloneable because its collaborators are cloneable handles and shared state.

### ExecutionMessage

`ExecutionMessage` is the wire-format abstraction used by the listener. An implementation supplies:

- `KIND`, the execution subject suffix.
- `RESULT_KIND`, the result subject suffix, defaulting to `KIND`.
- `DURABLE`, which selects the journaled execution path when the result store is enabled.
- `PRIVILEGE_POLICY`, applied to every converted request.
- `from_payload`, which parses the NATS payload.
- `execution_id` and optional `schedule_id` metadata.
- `to_requests`, which expands the message into one or more `ExecutionRequest` values.

This design keeps transport and delivery behavior common while allowing execution message families to impose different policies.

### ExecutionService

`ExecutionService` is the execution boundary. The listener passes each request and the machine identifier to its `execute` method and receives an `RmmResult`. The listener records execution metadata such as exit code, timeout state, and execution time, but it does not interpret or transform the script result beyond payload encoding.

### ResultStore

`ResultStore` is an optional durable outbox and journal. When enabled, it prevents a completed result from being lost solely because the NATS publish operation is delayed or the client restarts. It also provides batch-level duplicate suppression and tracks whether individual scripts have started and completed.

When disabled, the listener publishes asynchronously with bounded exponential backoff. That path is explicitly best effort: after the configured retry count is exhausted, the result is logged as lost.

## Subject Naming

The listener derives subjects from the machine identifier and the generic message type:

- Incoming execution subject: `machine.<machine_id>.<M::KIND>`
- Receipt acknowledgement subject: `machine.<machine_id>.execution_ack`
- Result subject: `machine.<machine_id>.<M::RESULT_KIND>.result`

The acknowledgement payload contains the execution identifier, machine identifier, optional schedule identifier, and all script identifiers present in the request batch. The source defines the acknowledgement suffix through `EXECUTION_ACK_KIND`; the exact value should therefore be treated as a model-level protocol constant rather than duplicated by callers.

## Listener Lifecycle

`new` constructs a listener from its transport, execution, configuration, storage, and notification dependencies. `on_message_handled` returns the listener with an optional notification hook installed.

`start` spawns a Tokio task and returns its join handle. The task continuously invokes the private listening loop. It waits for either the subscription stream to end or the connection manager to report that the current client was replaced. In both cases, and after any error, it waits for `RECONNECTION_DELAY_MS` before subscribing again.

```mermaid
stateDiagram-v2
    [*] --> Starting
    Starting --> Subscribing
    Subscribing --> Active: subscription succeeds
    Subscribing --> Backoff: setup error
    Active --> Handling: message received
    Handling --> Active: handler spawned
    Active --> Resubscribing: NATS client replaced
    Active --> Backoff: stream ends
    Resubscribing --> Backoff
    Backoff --> Subscribing: delay elapsed
```

A replaced NATS client is not treated as a fatal error. The current subscription loop exits and the outer task obtains the replacement client on the next iteration.

## Message Processing Flow

Each received NATS message is handled independently in a spawned Tokio task. The stream consumer continues accepting messages while earlier requests are executing. This provides concurrency, but it also means that execution ordering is not guaranteed by this listener.

```mermaid
sequenceDiagram
    participant Nats as NATS
    participant L as ExecutionListener
    participant C as Config Service
    participant E as ExecutionService
    participant S as ResultStore
    participant P as Publisher

    Nats->>L: Deliver execution payload
    L->>L: Parse M from payload
    L->>L: Convert to requests and apply privilege policy
    L->>L: Publish receipt acknowledgement
    alt Durable message and enabled store
        L->>S: Journal execution batch
        S-->>L: Accepted or already in flight
        loop For each request
            L->>S: Mark script started
            L->>E: Execute request
            E-->>L: Return RmmResult
            L->>S: Complete journal entry with encoded result
        end
        L->>S: Notify result flush
        S->>P: Flush persisted result
        P->>Nats: Publish result
    else Non-durable message or disabled store
        loop For each request
            L->>E: Execute request
            E-->>L: Return RmmResult
            L->>P: Publish or queue result
            P->>Nats: Publish result
        end
    end
```

### Parsing And Request Construction

The payload is decoded lossily as UTF-8 and passed to `M::from_payload`. A parse failure is logged and skipped without stopping the listener. For a valid message, `to_requests` can produce multiple requests. The listener reconstructs each request with `M::PRIVILEGE_POLICY`, overriding the policy supplied by the original conversion.

The execution and schedule identifiers are captured for structured logging. Missing schedule or script identifiers are represented as `-` in logs and subject-independent journal keys, while the original optional values remain optional in protocol structures.

### Receipt Acknowledgement

The listener acknowledges receipt before it begins executing requests. This acknowledgement confirms that the agent accepted the message for processing; it is not a completion result. If acknowledgement serialization fails, the listener logs the error and continues with execution. Delivery of the acknowledgement uses the same result-delivery abstraction as result messages.

### Direct Execution Path

The direct path is selected when the message is non-durable or when the result store is disabled. For every request, the listener:

1. Calls `ExecutionService::execute`.
2. Logs completion metadata.
3. Encodes the `RmmResult` with the current NATS payload limit.
4. Delivers the encoded result.

If the store is disabled, delivery creates a background task that retries publishing up to `FALLBACK_PUBLISH_MAX_RETRIES`. The retry delay doubles until `FALLBACK_PUBLISH_MAX_RETRY_DELAY_MS`. Subjects requiring a stream acknowledgement use `publish_acked`; other subjects use `publish_raw`.

### Durable Execution Path

For durable messages with an enabled store, the listener first creates one `JournalRecord` per request and submits the group through `journal_batch` under the parent execution identifier.

- `Ok(true)` means the batch was accepted and execution proceeds.
- `Ok(false)` means the batch is already in flight, so redelivery is skipped.
- An error means the batch could not be persisted, so the listener falls back to direct best-effort execution and delivery.

For each accepted request, the listener marks the journal entry as started, executes the request, encodes the result, and calls `complete`. Successful completion wakes the result flusher. If completion persistence fails, the listener attempts a direct raw publish and then removes the journal entry only after that publish succeeds. If both persistence and direct publication fail, the failure is logged.

The journal key is generated by `entry_key(request.execution_id, request.script_id)`. This provides per-script tracking within a potentially multi-script execution batch.

## Payload Size And Delivery

Before encoding a result, the listener obtains the publisher's maximum NATS payload size and passes a derived limit to `ResultStore::encode_result`. This keeps result payloads within transport constraints.

The `deliver` method chooses between durable enqueueing and fallback publication:

```mermaid
flowchart TD
    ResultReady["Acknowledgement or result ready"] --> StoreEnabled{{"Result store enabled?"}}
    StoreEnabled -->|"Yes"| Enqueue["Enqueue subject and bytes"]
    Enqueue --> Wake["Notify flush worker"]
    StoreEnabled -->|"No"| AckNeeded{{"Subject requires stream ack?"}}
    AckNeeded -->|"Yes"| AckPublish["Publish with acknowledgement"]
    AckNeeded -->|"No"| RawPublish["Publish raw"]
    AckPublish --> Retry["Retry with bounded backoff"]
    RawPublish --> Retry
    Retry --> Published["Published"]
    Retry --> Lost["Log loss after retry limit"]
```

An enqueue failure is logged and the message is dropped from the durable path. This is distinct from a publish failure after a journal entry has been completed, where the journal remains available for recovery unless the best-effort publish and cleanup both succeed.

## Concurrency And Recovery

The stream handler uses an unbounded spawning pattern: each incoming item is passed to a separate Tokio task. The listener itself remains available for new messages, while `ExecutionService` controls the actual execution behavior and its own running state.

The outer listener task recovers from transport interruption by repeatedly creating a fresh subscription. Durable result handling is complementary to this transport recovery: it protects outbound result delivery and allows result-store workers to retry or recover pending journal entries independently of the subscription loop.

The listener does not expose a shutdown method. Its `start` task is designed to run for the lifetime of the client process; shutdown behavior is therefore governed by the owning service and Tokio task lifecycle.

## Observability

Structured logs include the message kind on listener events and, where available, execution identifier, schedule identifier, script identifier, subject, retry attempt, exit code, timeout state, and execution time. Important operational events include:

- Listener startup and reconnection delay.
- Active subscription subject.
- Payload parsing failures.
- Receipt acknowledgement serialization failures.
- Duplicate durable batches.
- Journal, completion, enqueue, and publish failures.
- Script completion details.
- Exhausted fallback publication retries.

The optional `message_handled` notification is emitted after the message's execution path has completed, including durable journal completion attempts or direct delivery attempts. It is not emitted for a message that fails before `handle_message` reaches its final notification block, such as an unrecoverable internal error returned by a private operation.

## Failure Semantics

| Failure or condition | Behavior |
| --- | --- |
| Invalid execution payload | Log and skip the message. |
| NATS subscription failure | Exit the current listen iteration and retry after the reconnection delay. |
| NATS client replacement | Resubscribe using the replacement client. |
| Acknowledgement serialization failure | Log and continue execution. |
| Durable batch already in flight | Skip redelivered batch. |
| Durable journal failure | Execute and deliver through the direct fallback path. |
| Result completion persistence failure | Try raw publication, then remove the journal entry if publication succeeds. |
| Disabled result store | Publish asynchronously with bounded exponential backoff. |
| Exhausted fallback retries | Log that the message was lost. |
| Missing script or schedule identifier | Use `-` for diagnostic and key-related fallback representation. |

## Integration Guidance

When adding a new execution message family, implement `ExecutionMessage` and provide its kind, result kind, parsing logic, request conversion, privilege policy, and durability choice. The listener can then be instantiated with the existing transport, execution, configuration, and result-store services without duplicating the delivery lifecycle.

When diagnosing delivery issues, first distinguish receipt from completion: an `ExecutionAck` indicates acceptance, while the result subject and result-store state indicate completion delivery. For durable messages, inspect the journal and flush worker before assuming that script execution failed.

## Source And Ownership

The Listener Execution implementation is maintained in the OpenFrame OSS Library source repository and consumed by the OpenFrame OSS Tenant client. This documentation describes the behavior of the supplied library component as assembled by this repository; changes to the implementation should be reviewed against the source file linked above and the corresponding execution, NATS, and result-store model contracts.
