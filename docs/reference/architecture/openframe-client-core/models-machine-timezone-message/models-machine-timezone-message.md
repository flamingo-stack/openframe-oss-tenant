# Models Machine Timezone Message

## Overview

The Models Machine Timezone Message module defines the serialized payload used by the OpenFrame client to report a machine's current timezone. It is a small Rust data model in the `openframe_agent_lib` artifact, consumed by the client runtime and associated with the machine-timezone publishing workflow.

The model deliberately contains only one field, `timezone`, represented as a `String`. Its primary responsibility is data representation and serialization. Discovering the timezone, scheduling reports, connecting to NATS, and publishing the message are responsibilities of other client components.

Source implementation: [machine_timezone_message.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/machine_timezone_message.rs).

## Module Context

Models Machine Timezone Message belongs to the `openframe-client-core` model layer. The module tree identifies these adjacent runtime components:

- `services-device-data-fetcher` provides the client-side machine data collection boundary, including timezone retrieval.
- `services-machine-timezone-publisher` owns the publishing operation for timezone information.
- `services-machine-timezone-run-manager` controls the recurring or lifecycle-driven execution of timezone reporting.
- `services-nats-message-publisher` provides the general message-publishing mechanism used by client services.

The model does not implement or enforce those workflows. It supplies the strongly typed value that can be handed from the collection and publishing layers to serialization.

## Responsibilities And Boundaries

### Responsibilities

- Represent a machine timezone as a named field.
- Provide a serializable Rust value through Serde's `Serialize` trait.
- Preserve the timezone as text without imposing a timezone database, offset format, or platform-specific discovery algorithm.
- Act as a transport model between client services and the message-publishing layer.

### Non-Responsibilities

- Reading the operating system timezone.
- Validating whether the timezone string is an IANA identifier, an offset, or another wire representation.
- Selecting a NATS subject.
- Managing retries, acknowledgements, persistence, scheduling, or connectivity.
- Converting the message into a server-side domain object.

## Type Definition

The implementation is equivalent to the following Rust type:

```rust
use serde::Serialize;

#[derive(Debug, Serialize)]
pub struct MachineTimezoneMessage {
    pub timezone: String,
}
```

### Derives And Visibility

- `Debug` enables diagnostic formatting during development and operational troubleshooting.
- `Serialize` enables conversion into a Serde-supported wire format, such as JSON, selected by the surrounding publisher.
- `pub struct` makes the model available to the rest of the client library.
- `pub timezone: String` gives callers ownership of the textual value and allows the payload to be serialized under the key `timezone`.

No constructor, accessor, parser, validator, deserializer, or custom serialization implementation is defined in the module. Callers construct the value directly and supply the string obtained from the platform or service layer.

## Data Contract

| Field | Rust Type | Required | Serialized Key | Meaning |
| --- | --- | --- | --- | --- |
| `timezone` | `String` | Yes | `timezone` | The machine timezone reported by the client. |

The field is not an `Option<String>`, so every `MachineTimezoneMessage` instance contains a string. The model itself does not establish whether an empty string is acceptable or which naming convention should be used. Those semantics must be maintained by the producer that obtains the machine timezone and by the consumer that interprets the serialized message.

## Serialization Behavior

Because the structure derives `Serialize` and has no Serde rename attributes, the field name is emitted as `timezone` by default. For example, a JSON serializer would produce a payload with this shape:

```json
{
  "timezone": "America/Los_Angeles"
}
```

The example illustrates the wire shape rather than prescribing a validation rule. The source model accepts any Rust `String`; the actual value format is determined by the upstream timezone-discovery implementation and the receiving contract.

```mermaid
flowchart LR
    Source["Machine Timezone Source"] --> Model["MachineTimezoneMessage"]
    Model --> Serialize["Serde Serialization"]
    Serialize --> Payload["Serialized Payload"]
```

## Runtime Relationship

The client-side flow can be understood as four distinct stages:

1. The device-data service obtains the machine timezone.
2. The machine-timezone publisher creates or receives a `MachineTimezoneMessage`.
3. Serde serializes the model for transport.
4. The message-publishing infrastructure sends the resulting payload through the configured transport.

The run manager is the lifecycle boundary that starts the reporting activity. It may invoke the publisher according to the client’s scheduling and startup policy, but those policies are outside this model.

```mermaid
flowchart TD
    RunManager["Machine Timezone Run Manager"] --> Publisher["Machine Timezone Publisher"]
    Publisher --> Fetcher["Device Data Fetcher"]
    Fetcher --> Model["MachineTimezoneMessage"]
    Model --> Serializer["Serde Serializer"]
    Serializer --> Nats["NATS Message Publisher"]
    Nats --> Backend["OpenFrame Backend"]
```

The exact subject, envelope, delivery mode, and acknowledgement behavior are not defined in `MachineTimezoneMessage`. They belong to the publisher and transport layers.

## Component Interaction

```mermaid
sequenceDiagram
    participant R as Run Manager
    participant P as Timezone Publisher
    participant D as Device Data Fetcher
    participant M as MachineTimezoneMessage
    participant N as NATS Publisher

    R->>P: Trigger timezone report
    P->>D: Request machine timezone
    D-->>P: Return timezone text
    P->>M: Construct message
    M-->>P: Serializable model
    P->>N: Publish serialized payload
    N-->>P: Return transport result
```

This sequence describes the role of the model without attributing behavior to it: construction and serialization are model-adjacent operations, while collection and delivery remain service responsibilities.

## Construction And Usage Pattern

A producer can construct the model directly because both the structure and its field are public:

```rust
use openframe_agent_lib::models::machine_timezone_message::MachineTimezoneMessage;

let message = MachineTimezoneMessage {
    timezone: detected_timezone,
};
```

The surrounding publisher then serializes the value using the serialization mechanism required by its transport contract. The model does not expose a module-specific constructor, so there is no built-in normalization or validation step between the caller and the payload.

## Error And Edge-Case Considerations

The module contains no fallible functions and does not return a module-specific error. Operational concerns therefore appear at its boundaries:

- **Unavailable timezone:** the producer must decide how to handle an inability to read the machine timezone before constructing the model.
- **Empty or malformed value:** the model can hold the value because it is an unrestricted `String`; validation, if required, belongs to the producer or receiving service.
- **Serialization failure:** Serde serialization errors arise from the selected serializer and surrounding payload context, not from a validation routine in this model.
- **Transport failure:** publish retries, reconnection, and acknowledgement handling belong to the NATS and service layers.
- **Stale data:** freshness is controlled by the run manager and publisher cadence, not by the data structure.

## Testing And Maintenance Guidance

When changing this model, preserve the wire contract unless a coordinated protocol change is intended:

- Keep the serialized key `timezone` stable for compatibility.
- Treat changing the field type or adding required fields as a transport-contract change.
- Add serialization coverage at the publisher or model test boundary when the project’s test layout supports it.
- Test representative timezone values, including a named regional timezone and any format explicitly accepted by the receiving service.
- Keep platform-specific timezone discovery outside this model so the structure remains portable across client operating systems.

A focused test should verify that a populated value serializes with the expected key and value. Tests for scheduling, NATS delivery, retries, and operating-system discovery should remain in their respective service or integration layers.

## Design Summary

Models Machine Timezone Message is intentionally a thin transport model. Its stable contract is the public `timezone` string and its Serde serialization behavior. The surrounding OpenFrame client supplies the value, determines when it is reported, and manages delivery. Keeping those concerns separate allows platform-specific collection and transport behavior to evolve without coupling them to the message representation.
