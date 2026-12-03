# Models Delivery

Models Delivery defines the wire-level data structures and subject naming conventions used by the OpenFrame client to report the outcome of a delivery. It is implemented in the `openframe_agent_lib` Rust library consumed by the client runtime, and it provides a small, serialization-focused contract rather than transport or persistence behavior.

The module correlates an individual delivery with its target and dispatch identifiers, represents the delivery lifecycle result, and constructs the NATS subject used to publish the result. The implementation source is [delivery.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/delivery.rs).

## Purpose and Scope

Models Delivery supports three related responsibilities:

- Identify a delivery through `DeliveryRef`.
- Encode its outcome through `DeliveryResult` and `DeliveryResultMessage`.
- Route the result to a machine-scoped subject through `delivery_result_subject`.

The module does not send messages, subscribe to NATS subjects, retry deliveries, or store delivery state. Those concerns belong to the client services that consume this contract, such as delivery-result handling, result-store processing, and NATS message publishing.

## Architectural Position

Models Delivery sits between delivery-producing client services and the messaging layer. Producers create a `DeliveryResultMessage`; the messaging layer serializes that value and publishes it to the subject returned by `delivery_result_subject`.

```mermaid
flowchart LR
    Producer["Delivery-producing service"] -->|"Builds DeliveryResultMessage"| Model["Models Delivery"]
    Model -->|"Serializes delivery result"| Publisher["NATS message publisher"]
    Model -->|"Builds machine-scoped subject"| Subject["machine.<machineId>.delivery.result"]
    Publisher -->|"Publishes result"| NATS["NATS transport"]
    NATS --> Consumer["Server-side delivery consumer"]
```

The module is part of the `openframe-client-core` dependency tree. Its definitions are supplied by OpenFrame OSS Library version `7.0.11` through the client artifact used by this repository. The model is also conceptually adjacent to client services that settle delivery outcomes and to result-store components that retain delivery state, but it does not depend on their implementation details.

## Core Data Model

### Delivery Reference

`DeliveryRef` identifies the work item whose result is being reported. It is serialized with camel-case field names, except for the delivery type field, which is explicitly emitted as `type`.

| Field | Rust type | Serialized name | Meaning |
| --- | --- | --- | --- |
| `delivery_type` | `String` | `type` | Delivery category, such as `CLIENT_UPDATE`, `PACKAGE_UPDATE`, or `PACKAGE_ADOPT`. |
| `target_id` | `String` | `targetId` | Identifier of the target associated with the delivery. |
| `dispatch_id` | `String` | `dispatchId` | Identifier for the dispatch attempt or command instance. |
| `sequence` | `Option<i64>` | `sequence` | Optional ordering or application sequence. Omitted when absent. |

The optional sequence is configured with `skip_serializing_if = "Option::is_none"`. This keeps messages compact and preserves compatibility with consumers that do not need sequence information.

### Delivery Result

`DeliveryResult` is a closed set of lifecycle outcomes. It uses SCREAMING_SNAKE_CASE on the wire:

| Rust variant | Serialized value | Interpretation |
| --- | --- | --- |
| `Acked` | `ACKED` | The delivery was acknowledged as received or accepted. |
| `Done` | `DONE` | Processing reached a terminal completed state. |
| `Failed` | `FAILED` | Processing failed and may include an explanatory error. |

The enum derives serialization, deserialization, equality, copying, and debugging traits. This makes it suitable for message construction, comparison in tests, and lightweight state transitions without additional conversion code.

### Delivery Result Message

`DeliveryResultMessage` combines a `DeliveryRef` with a `DeliveryResult` and an optional error string:

| Field | Rust type | Serialized name | Meaning |
| --- | --- | --- | --- |
| `delivery` | `DeliveryRef` | `delivery` | Correlation information for the delivery. |
| `result` | `DeliveryResult` | `result` | Current outcome. |
| `error` | `Option<String>` | `error` | Optional detail associated with a failure or unsupported operation. Omitted when absent. |

The message derives `Serialize` and `Deserialize`, so the same shape can be used for outbound publication and inbound processing.

## Delivery Categories and Subject Naming

The source defines three delivery-type constants:

- `CLIENT_UPDATE_DELIVERY_TYPE` with the value `CLIENT_UPDATE`.
- `PACKAGE_UPDATE_DELIVERY_TYPE` with the value `PACKAGE_UPDATE`.
- `PACKAGE_ADOPT_DELIVERY_TYPE` with the value `PACKAGE_ADOPT`.

It also defines `DELIVERY_RESULT_KIND` with the value `delivery.result`. These constants keep category and subject names consistent across client services and prevent duplicated string literals at call sites.

`delivery_result_subject(machine_id)` produces a machine-scoped subject with this format:

```text
machine.<machine_id>.delivery.result
```

For example, a machine identifier of `machine-123` produces the following subject:

```text
machine.machine-123.delivery.result
```

The function performs string formatting only. It does not validate, escape, or normalize the supplied machine identifier, so callers are responsible for providing the identifier format expected by the messaging topology.

## Result Construction API

`DeliveryResultMessage` exposes convenience constructors for the common result states:

- `acked(delivery)` creates an `ACKED` message with no error.
- `done(delivery)` creates a `DONE` message with no error.
- `failed(delivery, reason)` creates a `FAILED` message and converts the supplied reason into an owned `String`.
- `not_supported(delivery, detail)` creates a `DONE` message whose error is prefixed with `NOT_SUPPORTED: `.
- `new(delivery, result, error)` provides the general constructor for all combinations.

The `not_supported` behavior is intentionally represented as `DONE` rather than a separate result variant. The result remains terminal while the error field communicates that the requested delivery operation is not supported by the current client.

## Serialization Examples

A successful completion is represented on the wire as follows:

```json
{
  "delivery": {
    "type": "PACKAGE_UPDATE",
    "targetId": "tool-42",
    "dispatchId": "dispatch-9"
  },
  "result": "DONE"
}
```

A failure with a sequence value includes the optional fields:

```json
{
  "delivery": {
    "type": "CLIENT_UPDATE",
    "targetId": "client-17",
    "dispatchId": "dispatch-10",
    "sequence": 4
  },
  "result": "FAILED",
  "error": "The update package could not be applied"
}
```

Because `error` and `sequence` are omitted when they are `None`, consumers should treat both fields as optional during deserialization. Because the result enum uses explicit uppercase values, consumers should not rely on Rust variant spelling or case-insensitive parsing.

## Delivery Result Flow

The typical flow is to correlate first, construct a result, derive the subject, and then delegate publication to the transport service.

```mermaid
sequenceDiagram
    participant Service as Delivery service
    participant Model as Models Delivery
    participant Publisher as NATS publisher
    participant Broker as NATS
    participant Server as Delivery consumer
    Service->>Model: Create DeliveryRef
    Service->>Model: Construct ACKED, DONE, or FAILED result
    Model-->>Service: DeliveryResultMessage
    Service->>Model: Build machine-scoped subject
    Model-->>Service: machine.<machineId>.delivery.result
    Service->>Publisher: Publish serialized message
    Publisher->>Broker: Send subject and payload
    Broker-->>Server: Deliver result message
```

## State Semantics

Models Delivery exposes three result values, but it does not enforce a transition graph. The meaning of a transition is determined by the service that processes the delivery:

```mermaid
stateDiagram-v2
    [*] --> Acked: Delivery accepted
    Acked --> Done: Processing completed
    Acked --> Failed: Processing failed
    [*] --> Done: Immediate completion
    [*] --> Failed: Immediate failure
    Done --> [*]
    Failed --> [*]
```

`ACKED` is not necessarily terminal: it indicates acceptance and can be followed by `DONE` or `FAILED`. `DONE` and `FAILED` represent terminal reporting outcomes in the model, although retry or recovery policy is outside this module.

## Integration Guidance

When adding a delivery-producing operation:

1. Populate `DeliveryRef` with the delivery category, target identifier, dispatch identifier, and sequence when ordering is required.
2. Use the convenience constructor that matches the outcome rather than manually duplicating result and error conventions.
3. Use `not_supported` when the operation is intentionally unavailable but still needs a terminal response.
4. Derive the subject with `delivery_result_subject` using the machine identifier associated with the client.
5. Pass the resulting message and subject to the existing publisher or result-outbox service.
6. Preserve the identifiers unchanged so server-side consumers can correlate the result with the original dispatch.

The model should remain transport-neutral. New retry behavior, persistence, acknowledgment handling, or publication logic should be implemented in the relevant service layer rather than added to this data module.

## Compatibility Considerations

- Keep the JSON field names stable: `type`, `targetId`, `dispatchId`, `sequence`, `delivery`, `result`, and `error`.
- Add new delivery categories through shared constants when possible so producers use one canonical value.
- Avoid changing existing enum wire values because consumers use them as protocol discriminators.
- Preserve optionality for `sequence` and `error`; making either field mandatory would break older messages and callers.
- Treat the `NOT_SUPPORTED: ` prefix as part of the current error convention when parsing unsupported-operation responses.
- Keep subject construction aligned with `machine.<machine_id>.delivery.result`; changing the subject would disconnect existing subscribers.

## Summary

Models Delivery is the client protocol contract for reporting delivery outcomes. `DeliveryRef` supplies correlation identifiers, `DeliveryResult` supplies the lifecycle state, `DeliveryResultMessage` combines both with optional diagnostic information, and `delivery_result_subject` provides the machine-scoped routing key. The module deliberately keeps these concerns small and deterministic so higher-level client services can manage delivery execution, persistence, retries, and publication independently.
