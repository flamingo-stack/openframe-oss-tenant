# Model Machine Timezone Message

The Model Machine Timezone Message module defines the serialized payload used by the OpenFrame client to report a machine's configured timezone. It is a deliberately small Rust data model: one public string field, derived debug formatting, and serialization support through Serde.

The implementation is provided by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs as part of this repository's OpenFrame client. The source is maintained in [machine_timezone_message.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/machine_timezone_message.rs).

## Purpose And Scope

The Model Machine Timezone Message module provides the wire-model boundary between local machine inspection and message publication. Its responsibilities are limited to:

- Representing a machine timezone as a required `String` value.
- Allowing the value to be serialized by Serde for transport.
- Providing `Debug` output for diagnostics.

The module does not discover the timezone, schedule reports, publish messages, validate timezone identifiers, or persist state. Those concerns belong to the surrounding client services that create and publish the model.

## Architecture Overview

The model sits between the device-data collection path and the message-publication path. The tree identifies `device-data-fetcher` as the component that exposes `get_timezone`, and identifies `machine-timezone-publisher` and `machine-timezone-run-manager` as the components responsible for publishing and scheduling timezone reports. The model itself remains transport-oriented and has no service dependencies.

```mermaid
flowchart LR
    Fetcher["Device Data Fetcher"] -->|"timezone string"| Publisher["Machine Timezone Publisher"]
    Publisher -->|"MachineTimezoneMessage"| Serializer["Serde Serializer"]
    Serializer -->|"serialized payload"| Transport["Client Message Transport"]
    Scheduler["Machine Timezone Run Manager"] -->|"triggers reporting"| Publisher
```

## Data Model

The module defines one public structure:

```rust
use serde::Serialize;

#[derive(Debug, Serialize)]
pub struct MachineTimezoneMessage {
    pub timezone: String,
}
```

### `MachineTimezoneMessage`

`MachineTimezoneMessage` is a public Rust structure with the following contract:

| Field | Rust Type | Required | Meaning |
|---|---|---:|---|
| `timezone` | `String` | Yes | The machine timezone value collected by the client. |

The field is owned rather than borrowed, so a message instance owns the timezone text for as long as the payload is queued, serialized, or published.

### Derived Traits

The structure derives two traits:

- `Debug`: supports diagnostic formatting and inspection during client troubleshooting.
- `Serialize`: allows compatible Serde serializers to convert the structure into the transport representation selected by the caller.

No `Deserialize` implementation is declared. Based on the provided source, this type is intended to be emitted by the client rather than reconstructed from inbound messages.

## Data Flow

A typical reporting path separates collection, model construction, serialization, and transport. The exact scheduling interval and transport subject are outside this module's implementation and should be documented with the corresponding publisher and run-manager components.

```mermaid
sequenceDiagram
    participant RunManager as Machine Timezone Run Manager
    participant Publisher as Machine Timezone Publisher
    participant Fetcher as Device Data Fetcher
    participant Model as MachineTimezoneMessage
    participant Transport as Message Transport

    RunManager->>Publisher: Trigger timezone publication
    Publisher->>Fetcher: Read current timezone
    Fetcher-->>Publisher: Return timezone string
    Publisher->>Model: Construct message
    Publisher->>Transport: Serialize and publish message
```

## Serialization Boundary

Serde serialization exposes the public `timezone` field as the message property. The concrete encoding is chosen by the caller; the source does not prescribe JSON, a NATS codec, or another wire format. Conceptually, a serializer receives a value equivalent to the following structure:

```json
{
  "timezone": "Example/Location"
}
```

The example illustrates the field shape only. The module does not normalize the value or guarantee that a particular timezone database naming convention is used.

## Component Interactions

### Timezone Collection

The `device-data-fetcher` component includes `get_timezone`, which is the identified collection-side integration point. It is responsible for obtaining the local machine's timezone. `MachineTimezoneMessage` does not call this function directly; a higher-level publisher coordinates the interaction.

### Message Publication

The `machine-timezone-publisher` component includes `MachineTimezonePublisher`, its constructor, and `publish_timezone`. This is the identified publication-side integration point. The publisher is expected to create or otherwise use `MachineTimezoneMessage` before sending the report through the client's messaging infrastructure.

### Periodic Execution

The `machine-timezone-run-manager` component includes `MachineTimezoneRunManager`, its constructor, and `start`. This component provides the lifecycle or scheduling boundary for repeated timezone reporting. Scheduling behavior is not encoded in the message model.

### Client Messaging

The OpenFrame client tree also identifies a general NATS message publisher and connection manager. Those components provide transport infrastructure for client messages, while `MachineTimezoneMessage` supplies only the serializable payload. The model should therefore remain independent of connection state, retry policy, acknowledgements, and delivery persistence.

## Process Flow

```mermaid
flowchart TD
    Start["Scheduled Reporting Cycle"] --> Read["Read Local Machine Timezone"]
    Read --> Build["Build MachineTimezoneMessage"]
    Build --> Encode["Serialize With Serde"]
    Encode --> Publish["Publish Through Client Transport"]
    Publish --> Complete["Reporting Cycle Complete"]
```

## Invariants And Edge Cases

The provided implementation establishes only structural invariants:

- A message always contains a `timezone` field.
- The field is represented as an owned string.
- Serialization is available through Serde.

The implementation does not establish these semantic guarantees:

- That the string is non-empty.
- That it is an IANA timezone identifier.
- That it matches the host operating system's current timezone.
- That it includes an offset, daylight-saving information, or a canonical spelling.
- That serialization succeeds for every downstream transport configuration.

Validation, fallback behavior, error handling, and retry behavior must be handled by the collector, publisher, or transport layer. Consumers should avoid inferring stronger guarantees than the model declares.

## Operational Considerations

Because the model contains no mutable state or internal resources, operational behavior is controlled by the surrounding reporting path:

- **Freshness:** determined by when the run manager triggers collection and when the publisher reads the machine state.
- **Delivery:** determined by the client message publisher and connection manager.
- **Retries:** determined by the publication and outbox infrastructure, not by this struct.
- **Observability:** `Debug` support permits the value to be inspected, but logging policy should account for the fact that timezone data describes machine configuration.
- **Compatibility:** changes to the field name or serialized shape can affect server-side consumers and should be coordinated as a wire-contract change.

## Extension Guidance

When extending this model, preserve the distinction between payload data and reporting behavior. Suitable additions may include explicitly required wire fields established by the protocol. Scheduling, transport handles, connection state, retry counters, and filesystem state should remain in their respective service modules.

Any change to `timezone` should be reviewed for:

1. Serialized field-name compatibility.
2. Backward and forward compatibility with server consumers.
3. Whether deserialization is needed for a new inbound use case.
4. Whether semantic validation belongs in the model or at the collection boundary.
5. Whether tests cover both the expected wire shape and representative platform values.

## Testing Strategy

The source provided for this module contains no tests. A focused test suite should verify behavior at the model boundary without duplicating scheduler or transport tests:

- Construct a message with a representative timezone value.
- Serialize it with the production serializer and assert the `timezone` property is present.
- Exercise values containing slash-separated identifiers and offset-style values if those are accepted by the upstream collector.
- Confirm that the serialized field name remains stable across refactoring.
- Keep publication, retry, and scheduling tests in the corresponding service modules.

## Summary

Model Machine Timezone Message is the client-side wire model for a machine timezone report. It defines a single serializable `timezone` string and derives `Debug` for diagnostics. Timezone discovery, periodic execution, transport, validation, and delivery guarantees are intentionally delegated to the surrounding OpenFrame client services supplied by the OpenFrame OSS Library.
