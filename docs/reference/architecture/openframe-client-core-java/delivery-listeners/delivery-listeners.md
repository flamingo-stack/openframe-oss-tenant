# Delivery Listeners

## Purpose

The Delivery Listeners module is the event-ingestion boundary for machine delivery work in the OpenFrame client. It is supplied by the `openframe-client-core` artifact from the OpenFrame OSS Library and runs inside this repository's `openframe-client` service.

The module handles two complementary flows:

- `DeliveryDispatchListener` consumes delivery hand-off commands from Kafka, validates and materializes them into local delivery requests, and forwards them to the local delivery sink.
- `DeliveryResultListener` consumes delivery lifecycle reports from NATS JetStream, validates them, and applies acknowledgements, completions, and failures through the delivery tracker.

Together, the listeners connect centralized delivery scheduling with the machine-local execution pipeline and return execution state to the delivery tracking system.

## Source Components

The implementation is provided by the following upstream files:

- [`DeliveryDispatchListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/delivery/DeliveryDispatchListener.java)
- [`DeliveryResultListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/delivery/DeliveryResultListener.java)

The consuming artifact is `com.openframe.oss:openframe-client-core:7.0.11`.

## Architecture Overview

The module has separate transport adapters for inbound dispatches and outbound results. Kafka carries delivery commands into the client service. NATS JetStream carries result messages back from machine agents. Shared delivery contracts, metrics, persistence, and tracking components provide consistency across both paths.

```mermaid
flowchart LR
    Scheduler["Central Delivery Scheduler"] --> Kafka["Kafka Dispatch Topic"]
    Kafka --> Dispatch["Delivery Dispatch Listener"]
    Dispatch --> Registry["Delivery Spec Registry"]
    Dispatch --> Sink["Local Delivery Sink"]
    Sink --> Agent["Machine Agent"]
    Agent --> Nats["NATS JetStream Result Subject"]
    Nats --> Result["Delivery Result Listener"]
    Result --> Tracker["Delivery Tracker"]
    Tracker --> State["Delivery State"]
    Dispatch --> Ledger["Processed Command Repository"]
    Dispatch --> Metrics["Delivery Metrics"]
    Result --> Metrics
```

## Runtime Responsibilities

### Dispatch Ingestion

`DeliveryDispatchListener` is a Spring component that is enabled only when both of the following conditions hold:

- `spring.oss-tenant.kafka.enabled` is `true`.
- `openframe.delivery.dispatch-topic` is non-empty.

It listens to the configured Kafka topic using the configured `openframe.delivery.dispatch-group` consumer group and the delivery-specific container factory. The consumer group is expected to include the tenant identity because the Kafka tenant is shared across the environment.

For each received `DeliveryDispatchMessage`, the listener:

1. Records that a dispatch was received.
2. Checks that the audience, machine targeting information, command payload, and embedded `delivery` block are present.
3. Converts the embedded delivery block into a `DeliveryRef`.
4. Rejects incomplete delivery references.
5. Uses the delivery type to resolve a registered `DeliverySpec`.
6. Converts the command into the payload class declared by that specification.
7. Builds a `DeliveryRequest` containing the delivery type, target identifier, machine identifier, audience, typed payload, and due time.
8. Passes the request to `LocalDeliverySink`.
9. Persists the dispatch identifier in `ProcessedCommandRepository` after local acceptance.

The listener deliberately treats malformed or incomplete messages as rejected input. A malformed message is logged and skipped. A persistence failure is not swallowed, allowing Kafka processing to retry until the processed-command record can be written.

### Result Ingestion

`DeliveryResultListener` extends the shared `AbstractJetStreamPushListener`. It subscribes to the delivery result stream and subject filter defined by `DeliveryResultMessage`, using the following stable consumer identity:

- Consumer name: `delivery-result-processor-v1`
- Delivery group: `delivery-result`
- Delivery subject: `machine.delivery.result.delivery`

For each NATS message, the listener:

1. Decodes the message body as UTF-8.
2. Extracts the machine identifier from the NATS subject.
3. Deserializes the body into `DeliveryResultMessage`.
4. Validates the delivery reference and result value.
5. Routes `ACKED`, `DONE`, and `FAILED` results to the corresponding `DeliveryTracker` operation.
6. Acknowledges permanently invalid messages so they do not remain in the stream indefinitely.
7. Leaves unexpected processing failures unacknowledged, allowing the JetStream delivery policy to retry them.

## Dispatch Validation and Idempotency

Dispatch validation occurs at two levels. The outer message must identify an audience, include a command payload, and provide a machine identifier unless the audience is `EVERY_MACHINE`. The embedded delivery reference must contain a delivery type, target identifier, and dispatch identifier.

The dispatch identifier is also the idempotency key. Before forwarding a command, the listener checks `ProcessedCommandRepository.existsById(dispatchId)`. A previously processed dispatch increments duplicate metrics and is skipped. A new dispatch is sent to the local sink and then recorded with the current timestamp.

This ordering gives the listener an explicit hand-off boundary: the command is considered processed only after the local sink accepts it and the processed-command record is saved. If saving fails, the exception propagates so the transport can retry rather than silently losing the idempotency record.

```mermaid
flowchart TD
    Receive["Receive Kafka Dispatch"] --> Outer["Validate Message Envelope"]
    Outer -->|"invalid"| RejectIncomplete["Record Incomplete Rejection"]
    Outer -->|"valid"| Ref["Convert Delivery Reference"]
    Ref --> RefCheck["Validate Type, Target, And Dispatch ID"]
    RefCheck -->|"invalid"| RejectRef["Record Incomplete Rejection"]
    RefCheck -->|"valid"| Duplicate["Check Processed Command Repository"]
    Duplicate -->|"exists"| Skip["Record Duplicate And Skip"]
    Duplicate -->|"new"| Resolve["Resolve Delivery Specification"]
    Resolve --> Convert["Convert Command To Typed Payload"]
    Convert --> Accept["Accept At Local Delivery Sink"]
    Accept --> Save["Save Processed Command"]
    Save --> Complete["Dispatch Complete"]
```

## Result State Transitions

Result messages carry a `DeliveryRef` and a result enum. The listener does not implement delivery business rules itself; it delegates state changes to `DeliveryTracker`, preserving a single tracking policy for acknowledgements, completion, and failure handling.

| Result | Tracker operation | Meaning |
| --- | --- | --- |
| `ACKED` | `acknowledge(delivery, machineId)` | The machine accepted the delivery. |
| `DONE` | `done(delivery, machineId)` | The machine completed the delivery. |
| `FAILED` | `fail(delivery, machineId, error)` | The machine failed the delivery and supplied an error. |

```mermaid
stateDiagram-v2
    [*] --> Dispatched
    Dispatched --> Acknowledged: ACKED
    Acknowledged --> Completed: DONE
    Dispatched --> Failed: FAILED
    Acknowledged --> Failed: FAILED
    Completed --> [*]
    Failed --> [*]
```

## Error Handling and Acknowledgement Policy

The two transports use different acknowledgement strategies because their failure semantics differ.

### Kafka Dispatches

- Incomplete envelopes are rejected, logged, and returned from the listener.
- Invalid JSON conversion or invalid delivery data is rejected as malformed.
- Rejected messages are not treated as successful deliveries; they are excluded from local processing and counted in metrics.
- Repository failures propagate from the listener, preserving retry behavior for the processed-command write.

### NATS Results

- Incomplete result reports are classified as `incomplete`, logged, and acknowledged.
- JSON and argument conversion failures are classified as `malformed`, logged, and acknowledged.
- Unexpected exceptions are logged without an explicit acknowledgement, allowing the JetStream consumer to retry according to its configuration.
- Successfully applied results are acknowledged after the tracker operation returns.

This distinction prevents permanently bad agent messages from blocking a stream while retaining retry behavior for transient processing failures.

## Configuration Surface

The listeners rely on configuration supplied by the consuming `openframe-client` service. The relevant properties are:

| Property | Used by | Role |
| --- | --- | --- |
| `spring.oss-tenant.kafka.enabled` | `DeliveryDispatchListener` | Enables or disables Kafka delivery dispatch consumption. |
| `openframe.delivery.dispatch-topic` | `DeliveryDispatchListener` | Selects the Kafka topic containing dispatch messages and controls listener activation when empty. |
| `openframe.delivery.dispatch-group` | `DeliveryDispatchListener` | Selects the tenant-aware Kafka consumer group. |
| Delivery result stream and subject constants | `DeliveryResultListener` | Select the NATS JetStream stream, subject filter, and delivery subject. |

The Kafka listener also depends on `DeliveryDispatchListenerConfiguration.CONTAINER_FACTORY`, which supplies the transport-specific listener configuration. The NATS listener obtains its connection from the service container and delegates stream setup and message delivery mechanics to `AbstractJetStreamPushListener`.

## Dependencies and Collaborators

| Collaborator | Responsibility in this module |
| --- | --- |
| `DeliverySpecRegistry` | Maps a delivery type to the specification and payload class needed to deserialize a command. |
| `LocalDeliverySink` | Receives a typed local delivery request for machine-side execution. |
| `ObjectMapper` | Converts command JSON into delivery references and registered payload types, and parses result reports. |
| `DeliveryMetrics` | Counts received, duplicate, and rejected dispatches and rejected results. |
| `ProcessedCommandRepository` | Stores dispatch identifiers to make Kafka hand-off idempotent. |
| `NatsTopicMachineIdExtractor` | Extracts the target machine identifier from the NATS subject. |
| `DeliveryTracker` | Applies acknowledgement, completion, and failure state transitions. |
| `AbstractJetStreamPushListener` | Provides the common NATS JetStream push-consumer lifecycle. |

These collaborators are part of the upstream OpenFrame OSS Library integration used by the service. The listeners themselves remain thin transport and validation adapters rather than owning delivery execution, persistence policy, or state-machine rules.

## Observability

The module exposes delivery processing outcomes through `DeliveryMetrics` and structured logs.

Dispatch metrics include:

- Dispatches received.
- Duplicate dispatches skipped.
- Dispatches rejected as `incomplete`.
- Dispatches rejected as `malformed`.

Result metrics include:

- Results rejected as `incomplete`.
- Results rejected as `malformed`.

Logs include delivery type and dispatch identifier for duplicate hand-offs, machine identifier and payload context for incomplete reports, and subject and payload context for malformed NATS results. Operators should correlate these logs with Kafka consumer retries, JetStream redelivery, and repository availability when diagnosing delivery issues.

## End-to-End Flow

```mermaid
sequenceDiagram
    participant Scheduler as "Delivery Scheduler"
    participant Kafka as "Kafka"
    participant Client as "OpenFrame Client"
    participant Agent as "Machine Agent"
    participant Nats as "NATS JetStream"
    participant Tracker as "Delivery Tracker"

    Scheduler->>Kafka: Publish delivery dispatch
    Kafka->>Client: Deliver command
    Client->>Client: Validate and deduplicate dispatch
    Client->>Agent: Accept local delivery request
    Client->>Client: Persist processed dispatch
    Agent->>Nats: Publish ACKED, DONE, or FAILED result
    Nats->>Client: Deliver result report
    Client->>Tracker: Apply delivery state transition
    Client->>Nats: Acknowledge result message
```

## Operational Considerations

- Keep the dispatch topic and consumer group tenant-aware. The listener comments explicitly identify the risk of rebalancing every client service when tenants share a Kafka environment.
- Do not enable dispatch consumption without configuring a non-empty dispatch topic. The conditional expression intentionally preserves the pre-delivery behavior when the topic is absent.
- Treat duplicate dispatch metrics as an idempotency signal rather than automatically as an error. Duplicates can occur during transport retries, while the repository check prevents repeated local hand-off.
- Investigate repeated incomplete or malformed rejections at the producer or agent contract boundary.
- Investigate unacknowledged unexpected NATS failures separately from permanently invalid reports. The former are eligible for retry, while the latter are intentionally acknowledged and counted.
- Preserve the stable NATS consumer and delivery-group names unless the stream migration plan explicitly accounts for redelivery and consumer state.

## Module Boundary

The Delivery Listeners module ends at the transport and tracking boundaries:

- It does not execute commands directly; `LocalDeliverySink` owns the next local-processing step.
- It does not define every delivery payload; `DeliverySpecRegistry` supplies the type-specific payload contract.
- It does not persist the full delivery lifecycle; `DeliveryTracker` owns result application.
- It does not configure the complete Kafka or NATS infrastructure; the consuming service and shared listener infrastructure provide those concerns.

This separation allows new delivery types and local execution strategies to be added behind shared contracts without changing the transport listeners, provided their specifications and result references satisfy the existing validation rules.
