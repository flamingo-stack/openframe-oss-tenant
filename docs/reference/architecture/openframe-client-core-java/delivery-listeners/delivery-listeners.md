# Delivery Listeners

## Purpose

The Delivery Listeners module is the OpenFrame client-side boundary for remote delivery work. It consumes delivery dispatch commands from Kafka, validates and converts them into local delivery requests, and listens for delivery results on NATS JetStream. The module is implemented by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-client-core` version `7.0.11` and runs inside this repository's `openframe-client` service.

The module has two complementary responsibilities:

- **Delivery Dispatch Listener** receives commands intended for one machine or every machine, validates the delivery envelope, suppresses duplicate dispatches, and hands valid work to the local delivery sink.
- **Delivery Result Listener** receives agent acknowledgements, completions, and failures, validates the result contract, and forwards the state transition to the delivery tracker.

The source files are maintained in the upstream library:

- [DeliveryDispatchListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/delivery/DeliveryDispatchListener.java)
- [DeliveryResultListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/delivery/DeliveryResultListener.java)

## Architecture Overview

Delivery dispatch and delivery result processing use different messaging systems and have different acknowledgement semantics. Kafka provides the inbound dispatch hand-off, while NATS JetStream carries results from the installed client agent.

```mermaid
flowchart LR
    Producer["Delivery Producer"] -->|"Kafka dispatch topic"| Dispatch["Delivery Dispatch Listener"]
    Dispatch -->|"validate and deserialize"| Registry["Delivery Spec Registry"]
    Dispatch -->|"deduplicate"| Processed["Processed Command Repository"]
    Dispatch -->|"accept local request"| Sink["Local Delivery Sink"]
    Sink --> Agent["Local Delivery Agent"]
    Agent -->|"NATS JetStream result"| Result["Delivery Result Listener"]
    Result -->|"acknowledge, complete, or fail"| Tracker["Delivery Tracker"]
    Dispatch --> Metrics["Delivery Metrics"]
    Result --> Metrics
```

## Component Responsibilities

### Delivery Dispatch Listener

`DeliveryDispatchListener` is a Spring component enabled only when both Kafka consumption and a dispatch topic are configured. Its Kafka listener uses the configured dispatch topic and tenant-specific consumer group. The tenant-specific group is important because the Kafka tenant is shared across an environment; without tenant isolation, a pod restart could rebalance unrelated client services.

The listener performs the following sequence:

1. Records that a dispatch was received.
2. Verifies that the message has an audience, a payload, a delivery block, and a machine identifier when the audience is not `EVERY_MACHINE`.
3. Converts the nested `delivery` block into a `DeliveryRef`.
4. Verifies the delivery type, target identifier, and dispatch identifier.
5. Checks `ProcessedCommandRepository` using the dispatch identifier.
6. Resolves a type-specific `DeliverySpec` from `DeliverySpecRegistry`.
7. Converts the complete command into the delivery payload class declared by that specification.
8. Builds a `DeliveryRequest` containing the type, target, machine, audience, payload, and due time.
9. Passes the request to `LocalDeliverySink`.
10. Persists the dispatch identifier as processed after the local hand-off succeeds.

Malformed or incomplete messages are logged and skipped. A persistence failure is not swallowed, allowing the Kafka record to be retried until the processed-command row can be written.

### Delivery Result Listener

`DeliveryResultListener` extends `AbstractJetStreamPushListener` and consumes the delivery-result stream using the `delivery-result-processor-v1` consumer. It filters the delivery-result subject and exposes the delivery group and delivery subject expected by the JetStream listener infrastructure.

For every message, the listener:

1. Extracts the machine identifier from the NATS subject.
2. Decodes the message as UTF-8.
3. Deserializes the payload as `DeliveryResultMessage`.
4. Verifies the delivery reference and result value are complete.
5. Applies the result through `DeliveryTracker`.
6. Acknowledges permanently invalid or successfully processed messages.

The result mapping is explicit:

| Agent result | Tracker operation | Meaning |
|---|---|---|
| `ACKED` | `acknowledge` | The target agent accepted the delivery. |
| `DONE` | `done` | The delivery completed successfully. |
| `FAILED` | `fail` | The delivery failed and may include an error description. |

Malformed and contract-incomplete messages are acknowledged after being recorded as rejected. Unexpected processing failures are logged without being treated as permanently invalid, preserving the possibility of redelivery according to the underlying JetStream policy.

## Dispatch Processing Flow

```mermaid
flowchart TD
    Start["Kafka dispatch received"] --> Received["Record received metric"]
    Received --> Complete["Envelope complete?"]
    Complete -->|"no"| RejectIncomplete["Reject as incomplete"]
    Complete -->|"yes"| ParseRef["Parse delivery reference"]
    ParseRef --> RefComplete["Delivery reference complete?"]
    RefComplete -->|"no"| RejectRef["Reject as incomplete"]
    RefComplete -->|"yes"| Duplicate["Dispatch already processed?"]
    Duplicate -->|"yes"| Skip["Record duplicate and stop"]
    Duplicate -->|"no"| Resolve["Resolve delivery specification"]
    Resolve --> Convert["Convert command to typed payload"]
    Convert --> Accept["Send request to local sink"]
    Accept --> Save["Persist processed dispatch"]
    Save --> End["Dispatch complete"]
    ParseRef -.->|"invalid JSON or argument"| RejectMalformed["Reject as malformed"]
    Convert -.->|"invalid JSON or argument"| RejectMalformed
```

## Result Processing Flow

```mermaid
sequenceDiagram
    participant Agent as "Client Agent"
    participant Nats as "NATS JetStream"
    participant Listener as "Delivery Result Listener"
    participant Tracker as "Delivery Tracker"

    Agent->>Nats: Publish delivery result
    Nats->>Listener: Push result with machine subject
    Listener->>Listener: Extract machine identifier
    Listener->>Listener: Deserialize and validate result
    alt Result is valid
        Listener->>Tracker: Apply ACKED, DONE, or FAILED
        Tracker-->>Listener: Result applied
        Listener->>Nats: Acknowledge message
    else Result is incomplete or malformed
        Listener->>Nats: Acknowledge rejected message
    end
```

## Validation and Failure Semantics

### Dispatch Validation

A dispatch is incomplete when its audience, payload, or `delivery` field is absent. A machine identifier is required for machine-targeted audiences, but is not required for `EVERY_MACHINE`. The delivery reference must contain:

- A non-null delivery type.
- A non-blank target identifier.
- A non-blank dispatch identifier.

Jackson conversion failures and invalid delivery specifications are classified as malformed. Both incomplete and malformed dispatches increment rejection metrics and are logged without being handed to the local sink.

### Result Validation

A result is complete only when it contains a delivery reference with type, target identifier, and dispatch identifier, plus a non-null result value. JSON parsing and argument failures are classified as malformed. Contract violations and unknown result content are classified as incomplete by the listener's validation path.

The result listener acknowledges permanently bad messages so they do not loop indefinitely. Other exceptions are logged separately and follow the delivery behavior of the JetStream infrastructure.

## Idempotency and Ordering

Dispatch idempotency is based on the delivery dispatch identifier. The listener checks `ProcessedCommandRepository` before accepting a command and saves a `ProcessedCommand` immediately after the local sink accepts it. A repeated dispatch therefore records a duplicate metric and does not invoke the sink again.

The check-and-save sequence depends on the repository's persistence behavior and deployment topology. The listener itself provides the duplicate guard, while the processed-command store provides the durable record used by subsequent deliveries.

Result processing is state-oriented rather than duplicate-oriented in this class. `DeliveryTracker` receives the delivery reference, machine identifier, and result transition. Any idempotency or legal-transition enforcement after that boundary belongs to the tracker and its backing services.

## Configuration Surface

The dispatch listener is conditional on these properties:

| Property | Role |
|---|---|
| `spring.oss-tenant.kafka.enabled` | Must be `true` for dispatch consumption to be enabled. |
| `openframe.delivery.dispatch-topic` | Kafka topic consumed by the listener and required to be non-empty. |
| `openframe.delivery.dispatch-group` | Kafka consumer group, expected to include tenant isolation. |
| `DeliveryDispatchListenerConfiguration.CONTAINER_FACTORY` | Spring Kafka container factory used by the listener. |

The result listener obtains its stream, subject, consumer, group, and delivery-subject values from code-level constants and the inherited JetStream listener configuration:

- Stream: `DeliveryResultMessage.STREAM`
- Subject filter: `DeliveryResultMessage.SUBJECT_FILTER`
- Consumer: `delivery-result-processor-v1`
- Delivery group: `delivery-result`
- Delivery subject: `machine.delivery.result.delivery`

## Observability

Both listeners use `DeliveryMetrics` to make message handling visible:

- Dispatch received.
- Dispatch rejected as `incomplete` or `malformed`.
- Duplicate dispatch detected.
- Result rejected as `incomplete` or `malformed`.

Logs include dispatch or result context appropriate to the failure path. Dispatch failures include the rejected message, while result failures include the NATS subject and decoded payload. Sensitive payload content should therefore be considered when configuring log retention and access.

## Runtime Dependencies

The module assembles delivery behavior from the following collaborators supplied by the OpenFrame OSS Library and its related artifacts:

- `DeliveryDispatchMessage` and `DeliveryResultMessage` define transport envelopes and result constants.
- `DeliveryRef`, `DeliveryRequest`, `DeliverySpec`, `DeliveryPayload`, and `DeliveryAudience` define the delivery contract.
- `DeliverySpecRegistry` maps delivery types to typed payload definitions.
- `LocalDeliverySink` bridges accepted dispatches into local client execution.
- `DeliveryTracker` applies agent result transitions.
- `ProcessedCommandRepository` stores dispatch identifiers already handed off.
- `NatsTopicMachineIdExtractor` derives the originating machine from the NATS subject.
- `DeliveryMetrics` records accepted, rejected, and duplicate traffic.

The consuming service uses the pinned `com.openframe.oss:openframe-client-core` library version `7.0.11`. The listener code is therefore library-owned even though it executes as part of this repository's `openframe-client` service.

## Operational Considerations

- Configure the dispatch topic and group together. Leaving the topic empty intentionally disables the Kafka hand-off path.
- Preserve tenant identity in the Kafka group configuration to avoid cross-tenant consumer rebalancing.
- Monitor incomplete and malformed rejection metrics; they indicate producer or agent contract drift rather than transient infrastructure failure.
- Monitor duplicate dispatches separately from rejection counts. Duplicates can be expected during retries, while a sudden increase may indicate offset, retry, or producer issues.
- Treat unexpected result-processing exceptions differently from malformed messages because unexpected failures may require redelivery and investigation.
- Ensure the processed-command store is durable enough to support the required dispatch idempotency window.
