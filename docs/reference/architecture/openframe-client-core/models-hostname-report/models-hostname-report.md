# Models Hostname Report

The Models Hostname Report module defines the serialized message used by the OpenFrame client to report the host machine's hostname. It is a small data-contract module in the Rust client library: the contract contains one required field, `hostname`, and derives Serde serialization so the surrounding client services can encode it for transport.

The implementation is provided by the OpenFrame OSS Library and consumed at runtime by this repository's `openframe-client` service. The library artifact is `openframe_agent_lib`, which the OpenFrame OSS Tenant consumes at version `v0.0.5`.

## Purpose and Scope

The Models Hostname Report module is responsible for:

- Representing a hostname report as a strongly typed Rust value.
- Requiring the reported hostname to be a `String`.
- Providing a serializable payload for client-side publishing workflows.
- Keeping the hostname-report contract separate from hostname discovery, scheduling, transport, and persistence concerns.

The module does not discover the hostname, open a network connection, select a message subject, retry delivery, or persist report state. Those concerns belong to the client services and transport components that construct and publish the message.

## Implementation

The module contains one public structure:

| Component | Responsibility |
| --- | --- |
| `HostnameReportMessage` | Holds the hostname to report and derives `Debug` and `Serialize`. |

Its source is [`hostname_report_message.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/hostname_report_message.rs) in the OpenFrame OSS Library.

### Data Contract

`HostnameReportMessage` exposes a single public field:

| Field | Rust type | Required | Meaning |
| --- | --- | --- | --- |
| `hostname` | `String` | Yes | The hostname of the machine represented by the client. |

Because the structure derives Serde's `Serialize` trait, serialization uses the field name `hostname` unless a surrounding serializer or transport layer applies additional configuration. The model does not define aliases, defaults, validation rules, or optionality.

A conceptual serialized representation is:

```json
{
  "hostname": "workstation-01"
}
```

The exact wire encoding, envelope, subject, and transport behavior are not defined in this model file and should be determined from the publisher and messaging configuration.

## Architecture Overview

The module occupies the contract layer between device information collection and message delivery. The surrounding client tree identifies `device-data-fetcher` as the source of hostname information and `hostname-report-publisher` as the service responsible for publishing hostname reports. The model itself remains transport-agnostic.

```mermaid
flowchart LR
    Fetcher["Device Data Fetcher"] -->|"hostname"| Message["Hostname Report Message"]
    Message -->|"Serialize"| Publisher["Hostname Report Publisher"]
    Publisher -->|"Client transport"| Backend["OpenFrame Backend"]
```

### Component Responsibilities

1. **Hostname discovery** obtains the current machine hostname. The model does not call operating-system APIs or perform discovery itself.
2. **Message construction** places the discovered value into `HostnameReportMessage`.
3. **Serialization** converts the structure into the representation expected by the client transport layer.
4. **Publishing** sends the serialized report through the client messaging or service layer.
5. **Backend processing** receives and uses the report as part of machine or device inventory workflows. Backend handling is outside the provided model implementation.

## Data Flow

The expected data flow is intentionally linear: a hostname is collected, wrapped in the model, serialized, and handed to a publisher.

```mermaid
sequenceDiagram
    participant Collector as Device Data Fetcher
    participant Model as Hostname Report Message
    participant Publisher as Hostname Report Publisher
    participant Transport as Client Transport
    Collector->>Model: Provide hostname
    Model-->>Publisher: Construct typed report
    Publisher->>Model: Serialize report
    Model-->>Transport: Encoded hostname payload
    Transport-->>Publisher: Delivery result
```

The provided source does not establish whether publishing is periodic, event-driven, acknowledged, retried, or persisted. Those behaviors must be documented from the relevant publisher and transport implementations rather than inferred from the data model.

## Serialization Behavior

The structure uses the following Rust derives:

- `Debug`, for diagnostic formatting.
- `Serialize`, from Serde, for conversion into a serializer-supported representation.

The model has no custom serialization implementation. Therefore, its serialized object has one property corresponding to its public field:

```rust
use serde::Serialize;

#[derive(Debug, Serialize)]
pub struct HostnameReportMessage {
    pub hostname: String,
}
```

### Validation Characteristics

The model accepts any `String`, including an empty string, because the provided implementation does not enforce content validation. Callers are responsible for deciding whether a hostname is present, normalized, syntactically valid, or suitable for publication.

This separation allows the model to remain a simple wire contract, but it also means that invalid or incomplete values can be represented unless validation is applied by the data-fetching or publishing service.

## Runtime Integration

Within the OpenFrame client architecture, this module is best understood as a shared message type rather than an executable service. Its runtime behavior depends on the components that use it:

- `device-data-fetcher` supplies the hostname value.
- `hostname-report-publisher` is the named client service associated with hostname-report publication.
- The client's transport and messaging services determine encoding, delivery, connection handling, and failure behavior.
- Backend-side services interpret the received report and associate it with a machine or agent.

The module does not own configuration, credentials, NATS connections, retry policy, scheduling, or logging. Keeping these concerns outside the model prevents the data contract from coupling to a particular deployment or transport implementation.

## Error Handling and Reliability

`HostnameReportMessage` does not return errors and does not implement retry or acknowledgement logic. Possible failures occur outside the model, for example:

- Hostname collection may fail or produce an unusable value.
- Serialization may fail depending on the serializer and surrounding payload envelope.
- The publisher may be unable to connect or deliver the message.
- The receiving service may reject the report or fail to associate it with a device.

The model can be safely reconstructed for a retry because it contains only the hostname value. Whether retries are actually performed, and whether duplicate reports are tolerated, is controlled by the publisher and transport layers.

## Testing Considerations

Tests for this module should focus on the contract it owns:

- Constructing a message with a representative hostname.
- Confirming that serialization emits a `hostname` property.
- Confirming that the hostname value is preserved exactly unless an outer serializer transforms it.
- Exercising empty or unusual values if callers rely on the model to accept them.

Tests for collection, scheduling, transport, acknowledgement, and backend persistence belong with their respective services. The provided source contains no validation or custom behavior that would require broader unit-test coverage inside the model itself.

## Maintenance Guidance

When changing `HostnameReportMessage`, review all client code that constructs or serializes hostname reports. In particular:

- Renaming `hostname` is a wire-contract change, not merely an internal refactor.
- Changing `String` to an optional or structured value changes the contract and its compatibility requirements.
- Adding fields may affect consumers that expect the current payload shape.
- Adding validation can shift failures from publication or backend processing into message construction.
- Adding serialization attributes can alter the encoded field names or representation.

The source implementation belongs to the OpenFrame OSS Library, so changes should be coordinated with the library version consumed by OpenFrame OSS Tenant. The repository ecosystem records that the tenant consumes `openframe_agent_lib` at `v0.0.5`; a newer model implementation is not available to this service until its dependency is upgraded.

## Summary

Models Hostname Report is a minimal, serializable Rust data contract for communicating a machine hostname. It deliberately contains no discovery or delivery logic. The surrounding client services supply the hostname and publish the encoded message, while the backend determines how the report is consumed. This narrow responsibility makes the module easy to reuse, but places correctness, validation, and reliability responsibilities on its callers and transport infrastructure.
