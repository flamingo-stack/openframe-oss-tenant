# Listener Execution

## Overview

The Listener Execution module is the OpenFrame client’s inbound execution adapter. It subscribes to a machine-scoped NATS subject, converts wire messages into execution requests, acknowledges receipt, runs scripts through the execution service, and publishes execution results.

The implementation is provided by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is run by this repository’s OpenFrame client. The source file is [`execution_listener.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/execution_listener.rs).

The module supports two delivery modes:

- **Durable delivery:** execution results and acknowledgements are journaled in a result store before they are flushed to NATS.
- **Best-effort delivery:** messages are published directly, with bounded in-memory retries when the result store is disabled or unavailable.

## Responsibilities

Listener Execution is responsible for the following runtime tasks:

1. Acquire the current NATS client and subscribe to a machine-specific execution subject.
2. Monitor NATS client replacement so subscriptions can be recreated after reconnection.
3. Parse incoming payloads through the generic execution-message type `M`.
4. Apply the message type’s privilege policy to each generated execution request.
5. Publish an execution acknowledgement before running the requested scripts.
6. Execute requests concurrently as messages arrive.
7. Encode results within the negotiated NATS payload limit.
8. Journal, complete, and flush durable outbound messages when durable storage is enabled.
9. Retry direct publishes with exponential backoff when durable storage is unavailable.
10. Notify an optional observer after a complete inbound message has been handled.

The module does not itself implement script execution, authentication, NATS connection establishment, or result-store flushing. Those responsibilities are supplied through constructor dependencies.

## Position in the Client

Listener Execution sits between the NATS transport and the client execution service. Its generic message parameter allows multiple execution message kinds to use one listener implementation while retaining message-specific parsing, subject naming, durability, result naming, and privilege behavior.

```mermaid
flowchart LR
    ControlPlane["OpenFrame Control Plane"] -->|"NATS execution message"| Nats["NATS Connection"]
    Nats --> Listener["Execution Listener"]
    Listener -->|"parse and normalize"| Requests["Execution Requests"]
    Requests --> Executor["Execution Service"]
    Executor --> Results["RMM Results"]
    Results --> Store["Result Store"]
    Store --> Publisher["NATS Message Publisher"]
    Publisher -->|"execution acknowledgement and result"| Nats
```

## Main Components

### `ExecutionListener<M>`

`ExecutionListener<M>` owns the collaborators required to receive, execute, persist, and publish execution work:

| Field | Role |
| --- | --- |
| `nats_connection_manager` | Supplies the current NATS client and signals when that client is replaced. |
| `nats_message_publisher` | Publishes raw or acknowledgement-aware NATS messages and exposes the maximum payload size. |
| `execution_service` | Executes each normalized `ExecutionRequest` and returns an `RmmResult`. |
| `config_service` | Provides the machine identifier used to construct subjects. |
| `result_store` | Journals outbound messages and completed results when durable delivery is enabled. |
| `flush_notify` | Wakes the result-outbox processing path after new durable work is available. |
| `message_handled` | Optional notification hook used by callers or tests after message processing completes. |
| `_marker` | Keeps the listener generic over the execution message type without storing a value of that type. |

The type parameter `M` must implement `ExecutionMessage` and be `'static`. The implementation relies on that abstraction for the message kind, result kind, durability flag, privilege policy, payload parsing, execution identifiers, schedule identifiers, and conversion into requests.

### Constructor and Configuration

`new` receives all operational dependencies explicitly and initializes the optional completion notification as unset. `on_message_handled` is a builder-style method that attaches an `Arc<Notify>` and returns the configured listener.

The listener is cloneable. Cloning preserves shared service handles, the shared result store, and notification objects, allowing spawned tasks to own independent listener values while retaining common state.

## Subject Naming

Subjects are derived from the machine identifier and the execution message type:

| Message | Subject pattern |
| --- | --- |
| Inbound execution | `machine.<machine_id>.<M::KIND>` |
| Receipt acknowledgement | `machine.<machine_id>.<EXECUTION_ACK_KIND>` |
| Execution result | `machine.<machine_id>.<M::RESULT_KIND>.result` |

The exact values of `M::KIND` and `M::RESULT_KIND` are supplied by the implementation of `ExecutionMessage`. The listener does not hard-code a particular execution category.

## Lifecycle

### Starting the Listener

`start` clones the listener and spawns a long-running Tokio task. The task repeatedly calls the private listening loop. It never treats a stream ending or a listen error as a permanent shutdown:

1. Log that the listener is starting.
2. Subscribe using the current NATS client.
3. Process messages until the stream ends or the client is replaced.
4. Log the termination condition or error.
5. Wait for `RECONNECTION_DELAY_MS`.
6. Start the listening loop again.

The returned `JoinHandle<()>` represents the supervisory task. Because the supervisor loops indefinitely, stopping the listener requires cancellation of that task by its owner or shutdown behavior outside this module.

```mermaid
stateDiagram-v2
    [*] --> Starting
    Starting --> Subscribing
    Subscribing --> Active: subscription succeeds
    Subscribing --> Backoff: subscription or connection error
    Active --> Handling: message received
    Handling --> Active: handler spawned
    Active --> Backoff: client replaced
    Active --> Backoff: stream ends
    Backoff --> Subscribing: delay expires
```

### Subscription and Reconnection

The private `listen` method obtains a client-replacement watcher before acquiring the current client. It subscribes to the machine-scoped subject and then selects between two futures:

- The unbounded stream runner, which ends if the subscription stream ends.
- The replacement watcher, which ends the current listening cycle when the NATS client changes.

A client replacement therefore causes resubscription rather than attempting to use a stale client.

## Message Processing

Each received NATS message is handled independently in a spawned Tokio task. The stream runner itself continues consuming messages while earlier messages are still executing. This provides throughput but intentionally creates an unbounded concurrency model at this layer; concurrency limits, script-level safeguards, and execution coordination belong to the execution service and its collaborators.

```mermaid
sequenceDiagram
    participant N as NATS
    participant L as Execution Listener
    participant P as Execution Message
    participant E as Execution Service
    participant R as Result Store
    participant O as NATS Publisher

    N->>L: Deliver execution payload
    L->>P: Parse payload
    P-->>L: Execution metadata and requests
    L->>O: Publish receipt acknowledgement
    L->>E: Execute each request
    E-->>L: Return RMM result
    alt Durable delivery enabled
        L->>R: Journal batch
        L->>R: Mark request started
        L->>R: Complete result entry
        L->>R: Notify flush worker
    else Best-effort delivery
        L->>O: Publish result with bounded retry
    end
```

### Parsing and Normalization

`handle_message` decodes the payload with lossy UTF-8 conversion and delegates parsing to `M::from_payload`. Invalid messages are logged and skipped without terminating the listener.

For a valid message, the listener extracts:

- An execution identifier.
- An optional schedule identifier, represented as `-` for logging when absent.
- One or more execution requests.

Each request is normalized with `M::PRIVILEGE_POLICY`, overriding the request’s policy with the policy defined by the message type. This ensures that privilege behavior is selected by the trusted message category rather than left solely to payload content.

### Receipt Acknowledgement

The listener acknowledges receipt before executing scripts. The acknowledgement contains the machine identifier, execution identifier, optional schedule identifier, and all request script identifiers that are present.

Acknowledgement serialization failures are logged and do not stop execution. The acknowledgement is delivered through the same durable-or-fallback delivery decision used for other outbound messages, using a key of `ack:<execution_id>`.

### Execution and Logging

For each request, the listener calls `ExecutionService::execute`. On completion it records structured fields including:

- `execution_id`
- `schedule_id`
- `script_id`
- `exit_code`
- `timed_out`
- `execution_time_ms`

A failure while handling one message is logged by the spawned handler and does not terminate the subscription loop.

## Durable Delivery

Durable delivery is selected when both `M::DURABLE` is true and the result store reports that it is enabled.

The listener first creates a journal record for every request. Each record contains the result subject, execution and schedule identifiers, machine identifier, optional script identifier, a `started` flag initialized to false, and a creation timestamp.

The records are submitted as one batch through `journal_batch`:

- `Ok(true)` means the batch was accepted and execution proceeds.
- `Ok(false)` means the batch is already in flight, so the message is treated as a redelivery and skipped.
- `Err` means persistence failed; the listener falls back to direct execution and delivery.

After a successful journal operation, the listener notifies the flush path. It then processes each request by marking the journal entry started, executing the request, encoding the result, and completing the journal entry. Completion also wakes the flush path.

```mermaid
flowchart TD
    Received["Execution message received"] --> Journal["Journal batch"]
    Journal -->|"accepted"| Mark["Mark script started"]
    Mark --> Execute["Execute script"]
    Execute --> Encode["Encode result within payload limit"]
    Encode --> Complete["Complete journal entry"]
    Complete --> Flush["Notify result flush"]
    Journal -->|"already in flight"| Skip["Skip redelivery"]
    Journal -->|"persistence error"| Direct["Execute and publish directly"]
```

### Durable Failure Handling

If a completed result cannot be persisted, the listener attempts a raw best-effort publish. If that publish succeeds, it removes the journal entry. If removal fails, the result has still been delivered but stale journal state may remain for later recovery. If the direct publish fails, both failures are logged.

This path favors delivering the result over preserving a fully consistent journal, while exposing enough logs for recovery and diagnosis.

## Best-Effort Delivery

When durable delivery is not selected, outbound messages are published through `spawn_fallback_publish`:

1. Determine whether the subject requires a stream acknowledgement.
2. Use `publish_acked` for acknowledgement-aware subjects or `publish_raw` otherwise.
3. Retry up to `FALLBACK_PUBLISH_MAX_RETRIES`.
4. Wait between failures using exponential backoff.
5. Cap the delay at `FALLBACK_PUBLISH_MAX_RETRY_DELAY_MS`.
6. Log an error when all retries are exhausted.

The retry task is spawned independently, so the execution handler does not remain blocked while waiting for publish retries. If all attempts fail, the message is lost by design of this fallback path.

## Result Encoding and Payload Limits

Before publishing results, the listener asks the NATS publisher for its maximum payload size and converts that value through `payload_limit`. `ResultStore::encode_result` then encodes the `RmmResult` within that limit. This behavior applies to normal results and to direct fallback paths.

Keeping encoding centralized allows durable and non-durable paths to apply the same payload-size constraint.

## Error Handling and Recovery

The module uses layered recovery boundaries:

| Failure | Behavior |
| --- | --- |
| Invalid execution payload | Log and skip the message. |
| Acknowledgement serialization failure | Log and continue with execution. |
| NATS subscription failure | End the listening cycle and reconnect after the configured delay. |
| NATS client replacement | End the current subscription and resubscribe with the replacement client. |
| Result-store batch already in flight | Skip the redelivery to avoid duplicate execution. |
| Result-store batch persistence failure | Execute and deliver through the direct fallback path. |
| Result completion persistence failure | Publish best effort and attempt journal cleanup. |
| Direct publish failure | Retry in memory with bounded exponential backoff. |
| Handler-level failure | Log the error while keeping the listener alive. |

The listener deliberately does not return an error from a message-specific failure to the subscription supervisor. This isolates malformed messages and individual execution failures from the long-running receive loop.

## Concurrency Model

The listener uses Tokio tasks at three levels:

- The supervisory task created by `start` owns the reconnect loop.
- The stream runner spawns one task per received NATS message.
- The fallback publisher spawns an independent retry task for each direct outbound message.

The result store and notification objects are shared through `Arc` or cloneable service handles. Durable journal keys are generated from execution and script identifiers through `entry_key`, allowing individual request results to be tracked inside a batch.

Because message handling is unbounded at this layer, operators and maintainers should evaluate downstream execution limits when changing request volume, script duration, or retry behavior.

## Observability

Structured tracing identifies the execution message kind on listener lifecycle and error events. Important events include:

- Listener startup and reconnection delay.
- Active subscription subject.
- Message receipt.
- Payload parsing failures.
- Received execution metadata.
- Script completion metrics.
- Duplicate batch suppression.
- Journal and publish failures.
- Exhausted fallback retries.

The `on_message_handled` notification is separate from logging. It is a synchronization hook and is emitted after the durable or non-durable processing branch completes, not merely after the message is received.

## Operational Considerations

- **NATS availability:** client replacement is expected and handled by resubscription. Repeated failures produce a reconnect loop with a fixed configured delay.
- **Duplicate delivery:** durable batches use journal admission to detect an already in-flight execution batch. This protects against re-executing a redelivered batch after it has been accepted.
- **Result durability:** enabling the result store changes delivery from direct publishing to journal-first processing and allows the separate flush path to recover pending results.
- **Payload sizing:** result encoding depends on the publisher’s negotiated maximum payload, so publisher configuration affects execution-result delivery.
- **Privilege policy:** the execution message type controls the policy applied to generated requests. Changes to message-type implementations can therefore change execution privileges.
- **Shutdown:** the listener supervisor has no internal termination branch. Lifecycle owners must cancel its Tokio task as part of client shutdown.

## Public API Summary

| Component | Purpose |
| --- | --- |
| `ExecutionListener<M>::new` | Construct a listener with NATS, execution, configuration, result-store, and notification dependencies. |
| `ExecutionListener<M>::on_message_handled` | Attach an optional completion notification. |
| `ExecutionListener<M>::start` | Spawn the reconnecting listener supervisor and return its join handle. |
| `ExecutionListener<M>::clone` | Create another handle sharing the listener’s operational dependencies. |

The private methods `listen`, `handle_message`, `acknowledge_receipt`, `deliver`, `handle_durable`, and `publish_directly` implement the receive, normalization, acknowledgement, persistence, and fallback workflows described above.

## Related Runtime Concepts

The module is tightly coupled to the following client-side concepts represented in the supplied module tree:

- **Execution models:** define execution messages, requests, acknowledgements, privilege policies, and results.
- **Execution service:** performs the platform-specific script execution.
- **NATS connection management:** supplies clients and replacement notifications.
- **NATS message publishing:** provides raw and acknowledgement-aware publishing plus payload limits.
- **Result store and outbox processing:** journal outbound messages, recover pending work, and flush completed results.
- **Agent configuration:** supplies the machine identifier used in all subjects.

These concepts are intentionally injected rather than constructed inside Listener Execution, keeping the listener focused on message orchestration and delivery policy.
