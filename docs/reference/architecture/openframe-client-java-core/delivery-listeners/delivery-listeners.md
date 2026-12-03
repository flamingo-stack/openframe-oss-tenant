# Delivery Listeners

## Overview

The Delivery Listeners module is the message-ingress and result-processing boundary for delivery operations in the OpenFrame client service. It is implemented in the `openframe-client-core` library and executed by this repository's `openframe-client` application.

The module has two complementary responsibilities:

- **Dispatch intake:** Consume delivery hand-off commands from Kafka, validate them, convert them into typed delivery requests, and pass them to the local delivery sink.
- **Result intake:** Consume delivery lifecycle results from NATS JetStream, validate them, and update the delivery tracker with acknowledgement, completion, or failure state.

Together, the listeners connect server-side delivery orchestration with the machine-local execution path while preserving delivery identity, target identity, audience, scheduling information, and processing state.

## Source Components

The implementation is supplied by OpenFrame OSS Library version `7.0.11` through the `com.openframe.oss:openframe-client-core` artifact. The repository runs these components in the OpenFrame client service.

- [DeliveryDispatchListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/delivery/DeliveryDispatchListener.java)
- [DeliveryResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/delivery/DeliveryResultListener.java)

## Architecture Overview

The module uses different transports for the two directions of the delivery protocol. Kafka carries delivery commands into the client service. NATS JetStream carries machine-originated delivery results back into the client service.

```mermaid
flowchart LR
    Orchestrator["Delivery Orchestrator"] -->|"Kafka dispatch message"| Kafka["Kafka Dispatch Topic"]
    Kafka --> Dispatch["DeliveryDispatchListener"]
    Dispatch -->|"typed DeliveryRequest"| Sink["LocalDeliverySink"]
    Sink --> Agent["Machine Agent"]
    Agent -->|"NATS delivery result"| Nats["NATS JetStream"]
    Nats --> Result["DeliveryResultListener"]
    Result -->|"ACKED, DONE, or FAILED"| Tracker["DeliveryTracker"]
    Dispatch --> Ledger["ProcessedCommandRepository"]
```

`DeliveryDispatchListener` is activated only when tenant Kafka is enabled and a dispatch topic is configured. `DeliveryResultListener` is a NATS JetStream push listener whose stream, subject filter, consumer, and delivery subject are fixed by the delivery protocol.

## Delivery Dispatch Listener

### Activation and Subscription

`DeliveryDispatchListener` is a Spring component with conditional activation. It is created only when both of the following conditions are true:

- `spring.oss-tenant.kafka.enabled` is `true`.
- `openframe.delivery.dispatch-topic` is not empty.

Its Kafka listener uses these configuration properties:

- `openframe.delivery.dispatch-topic` selects the incoming dispatch topic.
- `openframe.delivery.dispatch-group` selects the consumer group.
- `DeliveryDispatchListenerConfiguration.CONTAINER_FACTORY` selects the Kafka listener container factory.

The consumer group is intended to include the tenant identity. This prevents a pod restart for one tenant from unnecessarily rebalancing client-service consumers for every tenant sharing the Kafka environment.

### Dispatch Processing Flow

```mermaid
flowchart TD
    Start["Kafka dispatch received"] --> Count["Record dispatch received metric"]
    Count --> MessageCheck{"Message complete?"}
    MessageCheck -->|"No"| RejectIncomplete["Reject as incomplete and return"]
    MessageCheck -->|"Yes"| Extract["Extract delivery block"]
    Extract --> DeliveryCheck{"Delivery reference complete?"}
    DeliveryCheck -->|"No"| RejectDelivery["Reject as incomplete and return"]
    DeliveryCheck -->|"Yes"| Duplicate{"Dispatch ID already processed?"}
    Duplicate -->|"Yes"| Skip["Record duplicate metric and skip"]
    Duplicate -->|"No"| Resolve["Resolve delivery specification"]
    Resolve --> Convert["Convert command to typed payload"]
    Convert --> Build["Build DeliveryRequest"]
    Build --> Accept["Send request to LocalDeliverySink"]
    Accept --> Save["Save processed command timestamp"]
    Save --> Finish["Finish"]
```

The listener processes a `DeliveryDispatchMessage` as follows:

1. Records that a dispatch was received.
2. Checks that the audience exists, the payload exists, and the payload contains a `delivery` field.
3. Requires a machine ID unless the audience is `DeliveryAudience.EVERY_MACHINE`.
4. Converts the `delivery` field into a `DeliveryRef`.
5. Requires the delivery reference to contain a delivery type, target ID, and dispatch ID.
6. Uses the dispatch ID as an idempotency key through `ProcessedCommandRepository`.
7. Resolves the delivery type through `DeliverySpecRegistry`.
8. Converts the full command into the payload class declared by the resolved delivery specification.
9. Builds a `DeliveryRequest` containing the delivery type, target ID, machine ID, audience, typed payload, and due time.
10. Sends the request to `LocalDeliverySink`.
11. Saves the dispatch ID and the current timestamp as a processed command.

The processed-command check occurs before local acceptance. A previously recorded dispatch is treated as a duplicate and is not sent to the local sink again.

### Validation and Failure Semantics

Dispatch validation distinguishes two rejection categories:

- **`incomplete`:** Required message or delivery-reference data is absent.
- **`malformed`:** Jackson conversion or delivery-specification processing raises `IllegalArgumentException` or `JacksonException`.

Rejected dispatches are logged and counted through `DeliveryMetrics`. They are not forwarded to the local sink.

The listener deliberately does not catch every exception. In particular, failures while saving the processed-command record propagate out of the listener, allowing the Kafka delivery to be retried until the processing record is written. This protects the hand-off ledger from silently diverging from local delivery acceptance.

## Delivery Result Listener

### JetStream Subscription

`DeliveryResultListener` extends `AbstractJetStreamPushListener` and subscribes to the delivery-result protocol using these values:

- **Stream:** `DeliveryResultMessage.STREAM`
- **Subject filter:** `DeliveryResultMessage.SUBJECT_FILTER`
- **Consumer name:** `delivery-result-processor-v1`
- **Delivery group:** `delivery-result`
- **Delivery subject:** `machine.delivery.result.delivery`

The listener extracts the machine ID from the NATS subject with `NatsTopicMachineIdExtractor`. It decodes the message body as UTF-8 JSON and deserializes it as a `DeliveryResultMessage`.

### Result Processing Flow

```mermaid
flowchart TD
    Received["JetStream result received"] --> Decode["Extract machine ID and decode JSON"]
    Decode --> Valid{"Result complete?"}
    Valid -->|"No"| BadContract["Record incomplete rejection, log, and acknowledge"]
    Valid -->|"Yes"| ResultType{"Result state"}
    ResultType -->|"ACKED"| Acknowledge["DeliveryTracker.acknowledge"]
    ResultType -->|"DONE"| Done["DeliveryTracker.done"]
    ResultType -->|"FAILED"| Failed["DeliveryTracker.fail with error"]
    Acknowledge --> Ack["Acknowledge NATS message"]
    Done --> Ack
    Failed --> Ack
    Decode -->|"Malformed JSON or argument"| Malformed["Record malformed rejection, log, and acknowledge"]
    Decode -->|"Unexpected processing error"| Retry["Log without explicit acknowledgement"]
```

A result is considered complete only when it contains:

- A delivery reference.
- A delivery type.
- A non-empty target ID.
- A non-empty dispatch ID.
- A result state.

For a valid result, the listener delegates state changes to `DeliveryTracker`:

- `ACKED` calls `acknowledge(delivery, machineId)`.
- `DONE` calls `done(delivery, machineId)`.
- `FAILED` calls `fail(delivery, machineId, report.getError())`.

The machine ID extracted from the NATS subject is passed to every tracker operation, binding the reported state to the machine that emitted it.

### Acknowledgement and Error Semantics

Malformed JSON, illegal arguments, and contract-incomplete results are considered permanently bad inputs. The listener records a rejection metric, logs the payload, and acknowledges the NATS message so the same invalid message is not repeatedly redelivered.

Valid results are acknowledged after the tracker operation returns. Unexpected exceptions are logged without an explicit acknowledgement in the listener. This leaves acknowledgement and redelivery behavior to the underlying JetStream consumer infrastructure and avoids marking an unprocessed result as complete.

## Shared Delivery Identity

Both listeners use `DeliveryRef` as the stable identity for a delivery. Its required fields are:

- **Type:** Identifies the registered delivery specification and result category.
- **Target ID:** Identifies the logical object receiving the delivery.
- **Dispatch ID:** Uniquely identifies the dispatch attempt and supports duplicate suppression.

The dispatch path obtains these values from the Kafka command. The result path obtains them from the agent's NATS result and passes them to `DeliveryTracker`.

```mermaid
flowchart LR
    Ref["DeliveryRef"] --> Type["Delivery type"]
    Ref --> Target["Target ID"]
    Ref --> DispatchId["Dispatch ID"]
    Type --> Registry["DeliverySpecRegistry"]
    DispatchId --> Processed["ProcessedCommandRepository"]
    Ref --> Tracker["DeliveryTracker"]
```

## Metrics and Logging

The listeners expose delivery-handling outcomes through `DeliveryMetrics`:

- Dispatches received.
- Duplicate dispatches skipped.
- Dispatches rejected as incomplete or malformed.
- Results rejected as incomplete or malformed.

Logs include the relevant message, subject, machine ID, dispatch ID, or delivery type where available. Rejection paths are explicit, which makes contract violations distinguishable from infrastructure or persistence failures.

## Configuration and Runtime Dependencies

The module relies on the following runtime collaborators:

| Collaborator | Responsibility |
| --- | --- |
| `DeliverySpecRegistry` | Resolves a delivery type to its typed payload class and delivery specification. |
| `LocalDeliverySink` | Accepts a typed request for local machine execution. |
| `ProcessedCommandRepository` | Records dispatch IDs that have already been handed off. |
| `DeliveryTracker` | Applies acknowledgement, completion, and failure state from machine results. |
| `NatsTopicMachineIdExtractor` | Extracts the reporting machine ID from the NATS subject. |
| `DeliveryMetrics` | Records intake, duplicate, and rejection outcomes. |
| `ObjectMapper` | Converts command and result JSON into protocol objects. |

The dispatch side additionally depends on Kafka configuration and a configured dispatch topic. The result side depends on an available NATS connection and the JetStream resources represented by the delivery message contract.

## Operational Considerations

- Configure `openframe.delivery.dispatch-topic` together with `spring.oss-tenant.kafka.enabled=true` to enable dispatch intake. Without both settings, the dispatch listener is absent and no Kafka delivery hand-off is consumed.
- Use a tenant-scoped `openframe.delivery.dispatch-group` when Kafka is shared across tenants.
- Treat incomplete and malformed rejection metrics as contract or producer defects rather than transient delivery failures.
- Monitor duplicate dispatch counts. Duplicates are expected to be safely skipped when their dispatch IDs are already recorded, but a sudden increase can indicate upstream retries or consumer instability.
- Monitor result rejection metrics and JetStream redelivery behavior separately. Permanently invalid results are acknowledged, while unexpected processing errors are not explicitly acknowledged by this listener.
- Preserve the processed-command repository when operating or migrating the service. It is part of dispatch idempotency and prevents repeated local hand-offs.

## Module Boundaries

The Delivery Listeners module intentionally coordinates protocol intake rather than implementing delivery execution itself. The Kafka listener hands typed work to the local delivery sink, and the NATS listener delegates lifecycle state changes to the delivery tracker. The concrete execution, delivery specification implementations, persistence details, and agent-side producers remain outside the two listener classes.

This separation keeps transport concerns, contract validation, duplicate suppression, local execution hand-off, and result tracking explicit at the service boundary.
