# Models Delivery

The Models Delivery module defines the wire-level contract used by the OpenFrame client to report the lifecycle of remotely dispatched operations. It is implemented in the OpenFrame OSS Library and assembled into this repository's OpenFrame client through the `openframe_agent_lib` Cargo artifact.

The module is intentionally small, but it is a coordination boundary between command producers, client-side workers, durable result handling, and server-side consumers. It identifies a delivery, records whether the delivery was acknowledged, completed, or failed, and provides the NATS subject used to publish the result.

## Module Context

Models Delivery belongs to the `openframe-client-core` module family. The surrounding client contains services that create and process delivery outcomes, including delivery result settlement, result outbox processing, and result-store ledger transitions. Models Delivery does not execute an operation or persist a result. Instead, it supplies the shared data types and subject naming convention that those services use.

The implementation comes from the following verified source file:

- [Models Delivery implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/delivery.rs) in the OpenFrame OSS Library.

The OpenFrame OSS Tenant consumes the library's `openframe_agent_lib` artifact at version `v0.0.5`. The tenant publishes and runs client applications that use this contract at runtime.

## Responsibilities

Models Delivery has four primary responsibilities:

1. Identify a dispatched operation with `DeliveryRef`.
2. Represent the delivery lifecycle with `DeliveryResult`.
3. Package the reference, lifecycle state, and optional diagnostic text in `DeliveryResultMessage`.
4. Derive the machine-scoped NATS subject used for delivery-result publication.

It also centralizes the supported delivery-type constants for client updates, package updates, and package adoption.

## Architecture Overview

The module sits between client services that perform work and transport or persistence components that report its outcome.

```mermaid
flowchart LR
    Producer["Delivery Producer"] -->|"Creates DeliveryRef"| Worker["Client Operation Worker"]
    Worker -->|"Builds DeliveryResultMessage"| Results["Delivery Results Service"]
    Results -->|"Persists or queues"| Store["Result Store and Outbox"]
    Store -->|"Publishes"| Subject["machine.<machineId>.delivery.result"]
    Subject --> Consumer["Server-Side Delivery Consumer"]
    Delivery["Models Delivery"] -.->|"Defines shared contract"| Worker
    Delivery -.->|"Defines shared contract"| Results
    Delivery -.->|"Defines subject format"| Subject
```

The client-side operation worker may acknowledge receipt before the operation is complete. A later completion or failure message can refer to the same delivery through its dispatch identifier and optional sequence number. The result-store and outbox layers can then preserve ordering and retry publication without changing the wire contract defined here.

## Core Data Model

### Delivery Reference

`DeliveryRef` identifies one delivery attempt or logical delivery record.

| Field | Serialized name | Type | Purpose |
| --- | --- | --- | --- |
| `delivery_type` | `type` | `String` | Classifies the operation, such as `CLIENT_UPDATE`, `PACKAGE_UPDATE`, or `PACKAGE_ADOPT`. |
| `target_id` | `targetId` | `String` | Identifies the target resource or operation subject. |
| `dispatch_id` | `dispatchId` | `String` | Correlates the result with the server-side dispatch request. |
| `sequence` | `sequence` | `Option<i64>` | Optionally identifies an ordered result position or revision. It is omitted from serialized output when absent. |

The structure uses camel-case field serialization and renames `delivery_type` to the wire field `type`. This keeps Rust naming idiomatic while preserving the external contract.

### Delivery Result

`DeliveryResult` is a serialized status enum with screaming-snake-case values:

| Rust variant | Wire value | Meaning |
| --- | --- | --- |
| `Acked` | `ACKED` | The client accepted or received the delivery. |
| `Done` | `DONE` | The client reached a terminal successful or explicitly handled state. |
| `Failed` | `FAILED` | Processing failed and diagnostic information may be supplied. |

The enum derives copy, equality, serialization, and deserialization behavior, making it suitable for state comparisons and transport messages.

### Delivery Result Message

`DeliveryResultMessage` combines a `DeliveryRef` and a `DeliveryResult` with an optional error string.

| Field | Type | Serialization behavior |
| --- | --- | --- |
| `delivery` | `DeliveryRef` | Required. |
| `result` | `DeliveryResult` | Required. |
| `error` | `Option<String>` | Optional and omitted when absent. |

The `error` field is deliberately available for both ordinary failures and protocol-level detail. The `not_supported` constructor uses it to preserve a terminal `DONE` result while marking the reason with the `NOT_SUPPORTED:` prefix.

## Delivery Types

The source defines constants for the delivery categories currently understood by the client contract:

| Constant | Value | Use |
| --- | --- | --- |
| `CLIENT_UPDATE_DELIVERY_TYPE` | `CLIENT_UPDATE` | Delivery of an OpenFrame client update. |
| `PACKAGE_UPDATE_DELIVERY_TYPE` | `PACKAGE_UPDATE` | Delivery of a package update request. |
| `PACKAGE_ADOPT_DELIVERY_TYPE` | `PACKAGE_ADOPT` | Delivery of a package adoption request. |

These constants prevent producers and consumers from independently spelling delivery types and provide stable values for matching, routing, and reporting.

## Constructors And Helpers

`DeliveryResultMessage` exposes small constructors for the common lifecycle states:

- `acked(delivery)` creates an `ACKED` message without an error.
- `done(delivery)` creates a `DONE` message without an error.
- `failed(delivery, reason)` creates a `FAILED` message and converts the supplied reason into an owned string.
- `not_supported(delivery, detail)` creates a `DONE` message whose error is `NOT_SUPPORTED: <detail>`.
- `new(delivery, result, error)` is the general constructor used by the convenience methods.

The constructors do not mutate the delivery reference or infer missing identifiers. Callers are responsible for supplying the correlation fields required by the server contract.

## Subject Naming

`delivery_result_subject(machine_id)` returns a machine-scoped subject using the constant delivery-result kind:

```text
machine.<machine_id>.delivery.result
```

For example, a machine identifier of `machine-42` produces the subject `machine.machine-42.delivery.result`.

The subject is generated rather than stored in each message, so a `DeliveryResultMessage` contains the delivery payload while the publishing layer derives the transport destination from the machine identity.

```mermaid
sequenceDiagram
    participant D as "Delivery Dispatcher"
    participant C as "OpenFrame Client"
    participant R as "Delivery Results Service"
    participant O as "Result Outbox"
    participant N as "NATS"
    D->>C: Send delivery with dispatchId
    C->>R: Create ACKED result
    R->>O: Enqueue DeliveryResultMessage
    O->>N: Publish machine-scoped result subject
    N-->>D: Delivery acknowledgement observed
    C->>R: Create DONE or FAILED result
    R->>O: Enqueue terminal result
    O->>N: Publish terminal result
```

## Lifecycle Semantics

A delivery normally progresses through these conceptual stages:

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Acknowledged: acked
    Received --> Completed: done
    Received --> Failed: failed
    Acknowledged --> Completed: done
    Acknowledged --> Failed: failed
    Completed --> [*]
    Failed --> [*]
```

The enum itself does not enforce legal transitions. Transition policy belongs to the services and ledger components that consume the model. This separation allows the same message contract to support immediate completion, acknowledgement followed by completion, retry handling, and recovery of results that were queued before a restart.

## Serialization Contract

The module uses Serde for JSON-compatible serialization and deserialization.

Important wire rules are:

- `DeliveryRef` uses camel-case field names.
- `delivery_type` is emitted as `type`.
- `DeliveryResult` values use screaming snake case.
- `sequence` is omitted when it is `None`.
- `error` is omitted when it is `None`.
- All required fields must be present when deserializing a message.

A representative successful acknowledgement is:

```json
{
  "delivery": {
    "type": "PACKAGE_UPDATE",
    "targetId": "tool-17",
    "dispatchId": "dispatch-abc",
    "sequence": 3
  },
  "result": "ACKED"
}
```

A representative failure is:

```json
{
  "delivery": {
    "type": "CLIENT_UPDATE",
    "targetId": "client-1",
    "dispatchId": "dispatch-def"
  },
  "result": "FAILED",
  "error": "Update package could not be applied"
}
```

The examples illustrate the serialization shape defined by the source. They are not additional protocol variants.

## Integration With Client Services

The broader client module tree shows several consumers of this contract:

- The delivery-results service settles delivery outcomes and is the natural owner of result interpretation.
- The result-store ledger records delivery acceptance, deferral, settlement, and recovery states.
- The result outbox run manager coordinates background publication and retry behavior.
- NATS publishing services provide transport delivery after the subject has been derived.
- Command handlers and operation services produce outcomes for client updates, package updates, and package adoption.

Models Delivery should remain independent of these services. It should not acquire persistence, network, retry, or platform-specific behavior. Those concerns belong to the surrounding client services and infrastructure modules.

## Failure And Compatibility Considerations

### Failed Results

Use `failed` when the delivery operation cannot complete successfully and the reason should be reported. The reason is stored as a string without additional normalization, so callers should provide concise, non-sensitive diagnostics.

### Unsupported Operations

Use `not_supported` when the client has received a recognized delivery but cannot perform the requested operation. The helper reports `DONE` and places a machine-readable prefix in `error`. Consumers should preserve the detail rather than treating the message as an ordinary successful completion.

### Optional Sequence Values

The optional `sequence` field allows producers to include ordering information without forcing all message types to carry it. Consumers must tolerate its absence and should not assume that a missing sequence means zero.

### Correlation

`dispatch_id` is the primary correlation value for a dispatched request. `target_id` identifies the affected resource, while `delivery_type` identifies the operation category. These values should be retained when creating follow-up results so acknowledgements and terminal outcomes remain correlated.

## Operational Flow

The following process summarizes the intended use of the module:

```mermaid
flowchart TD
    Start["Delivery Received"] --> Ref["Construct DeliveryRef"]
    Ref --> Classify["Classify Delivery Type"]
    Classify --> Execute["Execute Client Operation"]
    Execute --> Decision{"Operation Accepted?"}
    Decision -->|"No"| Failure["Create FAILED Result"]
    Decision -->|"Yes"| Ack["Create ACKED Result"]
    Ack --> Complete{"Operation Finished?"}
    Complete -->|"Yes"| Done["Create DONE Result"]
    Complete -->|"No"| Queue["Retain Correlation State"]
    Queue --> Finish["Create Terminal Result"]
    Failure --> Publish["Queue and Publish Result"]
    Done --> Publish
    Finish --> Publish
```

The `Decision` and `Complete` steps are implemented by higher-level client services. Models Delivery supplies the values used at the result-producing steps and defines the shape passed to the publication pipeline.

## Testing Guidance

Tests around this module should verify the stable contract rather than implementation details:

1. Serialize and deserialize every `DeliveryResult` value.
2. Verify camel-case serialization of `DeliveryRef` and the `type` rename.
3. Verify omission of absent `sequence` and `error` fields.
4. Verify that `failed` preserves the supplied reason.
5. Verify that `not_supported` produces a `DONE` result with the `NOT_SUPPORTED:` prefix.
6. Verify subject generation for ordinary machine identifiers.
7. Verify round-trip serialization of messages with and without optional fields.
8. Verify that delivery references retain `dispatch_id`, `target_id`, and delivery type across acknowledgement and terminal messages.

## Boundaries And Non-Responsibilities

Models Delivery does not:

- Validate whether a delivery type is supported by a particular client version.
- Execute updates, package operations, or adoption actions.
- Establish or reconnect NATS connections.
- Persist messages or implement an outbox.
- Decide whether a result is retryable.
- Enforce lifecycle transition ordering.
- Authenticate the sender or recipient.

Keeping these boundaries clear allows the model to remain a stable, reusable contract across the Rust client and the services that consume its results.

## Summary

Models Delivery is the client-side delivery-result contract for OpenFrame. `DeliveryRef` provides correlation, `DeliveryResult` provides lifecycle state, and `DeliveryResultMessage` provides the serialized envelope. The helper constructors standardize common outcomes, while `delivery_result_subject` standardizes machine-scoped NATS routing. Runtime behavior such as execution, persistence, retry, and settlement is delegated to the surrounding client services that assemble this model into the OpenFrame client.
