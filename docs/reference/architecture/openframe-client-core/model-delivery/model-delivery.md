# Model Delivery

The Model Delivery module defines the delivery protocol used by the OpenFrame client to identify a dispatched operation and report its lifecycle result. It is a small, serialization-focused Rust model under `openframe_agent_lib`, consumed by the client runtime that this repository executes.

The module does not perform dispatch, retries, persistence, or transport itself. Instead, it provides the shared data contract that connects delivery producers, operation handlers, result storage, and result publishers. The implementation is maintained in the OpenFrame OSS Library at [delivery.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/delivery.rs).

## Purpose and Scope

Model Delivery standardizes four related concerns:

- Identifying a delivery through its type, target, dispatch identifier, and optional sequence.
- Representing whether a delivery was acknowledged, completed, or failed.
- Encoding an optional human-readable error or status detail.
- Deriving the NATS subject used to publish the result for a machine.

The model is used by the client-side delivery and result workflow. A handler can acknowledge receipt before work finishes, then publish a final completion or failure result. The separate `DeliveryResult` value makes that distinction explicit without embedding transport or execution behavior in the model.

## Architecture Overview

Model Delivery sits at the boundary between operation-specific services and the messaging/result infrastructure. Operation services create or receive a `DeliveryRef`, result handling creates a `DeliveryResultMessage`, and the publisher uses `delivery_result_subject` to route the serialized message.

```mermaid
flowchart LR
    Dispatch["Dispatched operation"] --> DeliveryRef["DeliveryRef"]
    DeliveryRef --> Handler["Operation handler"]
    Handler --> ResultMessage["DeliveryResultMessage"]
    ResultMessage --> Serializer["Serde JSON serialization"]
    Serializer --> Subject["Machine delivery-result subject"]
    Subject --> Publisher["Result publisher"]
    ResultMessage --> Ledger["Result ledger or outbox"]
```

The model belongs to the client library dependency rather than to a Java service in this repository. The tenant deployment supplies the client runtime and its messaging environment; the delivery types define the payload exchanged by that runtime.

## Core Types

### DeliveryRef

`DeliveryRef` is the identity and routing context for one delivery. Its fields are serialized in camelCase:

| Field | Type | Meaning |
| --- | --- | --- |
| `delivery_type` | `String` | Operation category. The wire name is `type`. |
| `target_id` | `String` | Identifier of the target object or resource. |
| `dispatch_id` | `String` | Identifier for the dispatch instance. |
| `sequence` | `Option<i64>` | Optional ordering or retry sequence. It is omitted from JSON when absent. |

The type is `Clone`, `Debug`, `PartialEq`, `Eq`, `Serialize`, and `Deserialize`, making it suitable for message construction, comparison, logging, and wire transport.

The library declares these delivery-type constants:

| Constant | Wire value | Intended operation |
| --- | --- | --- |
| `CLIENT_UPDATE_DELIVERY_TYPE` | `CLIENT_UPDATE` | OpenFrame client update delivery. |
| `PACKAGE_UPDATE_DELIVERY_TYPE` | `PACKAGE_UPDATE` | Package update delivery. |
| `PACKAGE_ADOPT_DELIVERY_TYPE` | `PACKAGE_ADOPT` | Package adoption delivery. |

`DELIVERY_RESULT_KIND` is the subject suffix `delivery.result`, not a delivery type. It identifies the result message category used by the subject builder.

### DeliveryResult

`DeliveryResult` is a closed result state serialized with screaming snake case:

- `Acked` becomes `ACKED` and indicates that the delivery was received or accepted.
- `Done` becomes `DONE` and indicates that processing reached a terminal successful or explicitly reported state.
- `Failed` becomes `FAILED` and indicates that processing could not complete successfully.

The enum is copyable and equality-comparable, which supports state checks and deterministic tests.

### DeliveryResultMessage

`DeliveryResultMessage` is the wire envelope containing:

- `delivery`: the `DeliveryRef` that identifies the operation.
- `result`: the `DeliveryResult` state.
- `error`: an optional string with a failure reason or additional status detail. The field is omitted when absent.

The message is serializable and deserializable and derives `Clone`, `Debug`, and `PartialEq`. It is therefore the primary payload for a delivery-result publication.

## Constructors and Result Helpers

The implementation exposes a general constructor and specialized helpers:

| Function | Behavior |
| --- | --- |
| `new(delivery, result, error)` | Creates a message with an explicitly selected result and optional error. |
| `acked(delivery)` | Creates an `ACKED` message without an error. |
| `done(delivery)` | Creates a `DONE` message without an error. |
| `failed(delivery, reason)` | Creates a `FAILED` message and converts the supplied reason into a `String`. |
| `not_supported(delivery, detail)` | Creates a `DONE` message whose error contains `NOT_SUPPORTED: ` followed by the supplied detail. |

`not_supported` deliberately uses `DONE` rather than `FAILED`. This communicates that the client handled the delivery and produced a terminal response, while the error field explains that the requested capability is unavailable.

## Wire Representation

The following example illustrates the shape produced by serialization. Optional fields are shown only when populated.

```json
{
  "delivery": {
    "type": "PACKAGE_UPDATE",
    "targetId": "tool-42",
    "dispatchId": "dispatch-8f2",
    "sequence": 3
  },
  "result": "FAILED",
  "error": "package installation returned a non-zero exit code"
}
```

For an acknowledgement without a sequence or error, the optional fields are omitted:

```json
{
  "delivery": {
    "type": "CLIENT_UPDATE",
    "targetId": "client-17",
    "dispatchId": "dispatch-9a1"
  },
  "result": "ACKED"
}
```

The contract relies on Serde attributes rather than custom conversion logic. `DeliveryRef` uses camelCase field names, `delivery_type` is renamed to `type`, and `DeliveryResult` uses screaming snake case values.

## Subject Derivation

`delivery_result_subject(machine_id)` returns a machine-scoped subject in this form:

```text
machine.<machine_id>.delivery.result
```

For example, a machine identifier of `machine-17` produces:

```text
machine.machine-17.delivery.result
```

The function only derives the subject string. Connection management, subscription setup, publication acknowledgement, and retry behavior remain responsibilities of the surrounding client services.

```mermaid
sequenceDiagram
    participant Operation as Operation handler
    participant Model as Model Delivery
    participant Store as Result store or outbox
    participant Bus as NATS transport
    Operation->>Model: Create DeliveryResultMessage
    Model-->>Operation: Serialize delivery result
    Operation->>Store: Record or enqueue result
    Operation->>Model: Derive machine delivery-result subject
    Model-->>Operation: machine.<machine_id>.delivery.result
    Operation->>Bus: Publish serialized message
```

## Delivery Lifecycle

A typical lifecycle has two observable result points:

1. A consumer accepts the delivery and emits `ACKED`.
2. The operation reaches a terminal state and emits `DONE` or `FAILED`.

The model does not enforce that sequence. It permits callers to construct any `DeliveryResultMessage`, so lifecycle ordering, duplicate suppression, persistence, and recovery must be implemented by the caller and the result-store components.

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Acknowledged: ACKED
    Received --> Completed: DONE
    Received --> Failed: FAILED
    Acknowledged --> Completed: work succeeds
    Acknowledged --> Failed: work fails
    Completed --> [*]
    Failed --> [*]
```

## Integration Responsibilities

### Producers

A delivery producer supplies a `DeliveryRef` with stable identifiers. The `delivery_type` should use one of the defined operation constants when the operation belongs to a known delivery category. `target_id` identifies the affected resource, while `dispatch_id` distinguishes one dispatch from another. `sequence` should be populated only when the producer and consumer use sequence-aware ordering or retry semantics.

### Handlers

Handlers use the helper constructors for consistent result creation. They should use `acked` when acceptance is the intended signal, `done` for terminal completion, and `failed` when processing cannot complete. They should preserve the original `DeliveryRef` in every result so downstream consumers can correlate the response.

### Result Storage and Publishing

Result storage may journal or queue a message before transport publication. Publishing code derives the machine subject and serializes the message. If the transport is unavailable, the surrounding outbox or retry mechanism is responsible for recovery; Model Delivery contains no retry policy.

### Consumers

Consumers should interpret `ACKED`, `DONE`, and `FAILED` as protocol states rather than as Rust-specific enum names. They should treat `error` as optional, and should not assume it is populated for every failed or unsupported operation. For unsupported operations, consumers can inspect the `NOT_SUPPORTED: ` prefix in the error detail.

## Error and Compatibility Semantics

- Missing `sequence` is valid and is represented by an omitted JSON property.
- Missing `error` is valid and is represented by an omitted JSON property.
- `FAILED` is the explicit processing-failure state.
- `DONE` with an error can represent a terminal, handled condition such as unsupported functionality.
- The delivery reference is always present in a result message, preserving correlation even when processing fails.
- Adding new delivery types does not change the result envelope, but both producers and consumers must agree on the new `type` value.
- Adding a new result state would be a wire-protocol change and requires coordinated consumer updates.

## Operational Considerations

When diagnosing delivery behavior, inspect the following values together:

1. `delivery.type` to identify the operation family.
2. `delivery.targetId` to identify the affected resource.
3. `delivery.dispatchId` to correlate a single dispatch attempt.
4. `delivery.sequence` when ordering or retries are involved.
5. `result` to distinguish acceptance, completion, and failure.
6. `error` for failure or unsupported-operation details.
7. The derived `machine.<machine_id>.delivery.result` subject to verify routing.

Because the subject is machine-scoped, an incorrect machine identifier routes an otherwise valid message to the wrong subject. Because correlation fields are strings, validation of identifier format remains outside this module.

## Design Summary

Model Delivery is intentionally minimal: it defines stable identifiers, result states, serialization rules, helper constructors, and subject derivation. It does not own transport, execution, persistence, retries, or lifecycle enforcement. This separation lets the OpenFrame client use the same delivery contract across client updates, package updates, and package adoption while allowing each surrounding service to apply its own operational behavior.
