# Models Machine Timezone

The Models Machine Timezone module defines the wire model used by the OpenFrame client to report a machine's system timezone. It is intentionally small: the module contains one serializable Rust structure, `MachineTimezoneMessage`, with a single `timezone` field.

The model is part of the `openframe_agent_lib` client artifact consumed by OpenFrame OSS Tenant. The surrounding client services resolve the operating system timezone, construct this message, serialize it as JSON, and publish it through NATS for machine-level processing.

## Purpose And Scope

Models Machine Timezone provides the boundary type between local timezone discovery and the client messaging layer. Its responsibilities are limited to:

- Representing a machine timezone as a string.
- Providing a stable serialization shape through Serde.
- Carrying the value used by the machine-timezone publisher.

It does not discover the timezone, validate the timezone identifier, determine the machine ID, select the NATS subject, or publish messages. Those responsibilities belong to adjacent client services in the OpenFrame OSS Library.

## Source And Artifact Context

The implementation is maintained in the OpenFrame OSS Library and is run by this repository's OpenFrame client. The source file is [`machine_timezone_message.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/machine_timezone_message.rs).

The repository ecosystem identifies `openframe_agent_lib` as a consumed Cargo artifact. The model therefore participates in the tenant's client runtime through the library dependency rather than being implemented locally in the tenant service.

## Data Model

### MachineTimezoneMessage

`MachineTimezoneMessage` is a public Rust structure with one public field:

| Field | Rust Type | Serialized Key | Description |
|---|---|---|---|
| `timezone` | `String` | `timezone` | The system timezone value resolved by the client. |

The type derives `Debug` and `Serialize`. `Debug` supports diagnostic logging and inspection, while `Serialize` allows the publisher to encode the structure as JSON. The model does not derive `Deserialize`, which reflects its role as an outbound client message rather than an inbound command or persisted record.

The implementation is equivalent to:

```rust
use serde::Serialize;

#[derive(Debug, Serialize)]
pub struct MachineTimezoneMessage {
    pub timezone: String,
}
```

## Serialization Contract

Serde serializes the structure as a JSON object with one property. For example, a timezone value of `America/New_York` produces the following logical payload:

```json
{
  "timezone": "America/New_York"
}
```

The model preserves the timezone string supplied by the caller. No normalization, fallback, timezone database lookup, or format conversion occurs in `MachineTimezoneMessage` itself. Consumers should therefore treat the field as an opaque timezone identifier and apply any domain-specific validation at the receiving boundary.

## Runtime Architecture

The model sits between the device data fetcher and the NATS message publisher. The run manager coordinates the recurring reporting activity, while the publisher supplies the machine identity and constructs the NATS subject.

```mermaid
flowchart TD
    Fetcher["Device Data Fetcher"] -->|"timezone string"| RunManager["Machine Timezone Run Manager"]
    RunManager -->|"publish request"| Publisher["Machine Timezone Publisher"]
    Publisher -->|"construct"| Message["MachineTimezoneMessage"]
    Message -->|"Serde JSON"| Payload["JSON Payload"]
    Publisher -->|"machine ID"| Config["Agent Configuration Service"]
    Publisher -->|"acked publish"| Nats["NATS Message Publisher"]
    Payload --> Nats
    Nats -->|"machine.<id>.timezone"| Backend["OpenFrame Backend"]
```

### Component Responsibilities

| Component | Responsibility | Relationship To Models Machine Timezone |
|---|---|---|
| Device Data Fetcher | Resolves the operating system timezone with the `iana_time_zone` library. | Supplies the string used to populate `timezone`. |
| Machine Timezone Run Manager | Starts the asynchronous timezone reporting loop and coordinates its dependencies. | Initiates the reporting operation. |
| Machine Timezone Publisher | Obtains the machine ID, creates the message, serializes it, and publishes it. | Directly constructs and sends the model. |
| Agent Configuration Service | Provides the persisted machine ID. | Contributes the subject identity, not the payload field. |
| NATS Message Publisher | Sends the serialized bytes and awaits an acknowledgement. | Transports the serialized model. |

## Data Flow

The available client components show the following outbound path:

```mermaid
sequenceDiagram
    participant Run as Machine Timezone Run Manager
    participant Fetch as Device Data Fetcher
    participant Pub as Machine Timezone Publisher
    participant Config as Agent Configuration Service
    participant Model as MachineTimezoneMessage
    participant Nats as NATS Message Publisher

    Run->>Fetch: Resolve system timezone
    Fetch-->>Run: Optional timezone string
    Run->>Pub: Publish resolved timezone
    Pub->>Config: Get machine ID
    Config-->>Pub: Machine ID
    Pub->>Model: Construct with timezone
    Model-->>Pub: Serializable message
    Pub->>Nats: Publish acknowledged JSON
    Nats-->>Pub: Publish result
```

The device data fetcher returns `Some(String)` only when the system timezone lookup succeeds. On lookup failure it logs a warning and returns `None`; the run manager can consequently avoid publishing an incomplete timezone report. The model itself cannot represent absence because its field is a required `String`, not an `Option<String>`.

## Publishing Contract

The adjacent publisher constructs the subject using the machine identifier:

```text
machine.<machine-id>.timezone
```

It then performs the following operations:

1. Calls the agent configuration service to obtain the machine ID.
2. Creates `MachineTimezoneMessage` with the supplied timezone string.
3. Serializes the message with `serde_json::to_vec`.
4. Publishes the bytes through the acknowledged NATS path.
5. Logs the reported timezone and subject after the publish operation succeeds.

The acknowledgement is part of the publisher's delivery behavior. A serialization error or NATS publishing error is returned to the caller instead of being hidden by the model.

## Process Lifecycle

The machine-timezone run manager owns the long-running orchestration. Its `start` operation logs startup and spawns the manager's asynchronous run task. This keeps scheduling and connection coordination outside the data model.

```mermaid
stateDiagram-v2
    [*] --> NotStarted
    NotStarted --> Running: start
    Running --> Resolving: reporting cycle
    Resolving --> Publishing: timezone available
    Resolving --> Running: timezone unavailable
    Publishing --> Running: publish acknowledged
    Publishing --> Running: publish failed
    Running --> Stopped: client shutdown
    Stopped --> [*]
```

The exact reporting interval and retry policy are owned by the run manager and are not defined by `MachineTimezoneMessage`. The model remains reusable for every reporting cycle.

## Error And Edge-Case Behavior

- **Timezone lookup failure:** The device data fetcher returns no value and logs the lookup error. No model can be created from that failed lookup without an explicit fallback supplied by another component.
- **Empty string input:** The structure permits an empty `String`; it does not enforce non-empty values. Validation, if required, belongs in the caller or receiving service.
- **Unexpected timezone format:** The model accepts any string. It does not prove that the value is an IANA timezone identifier.
- **Serialization failure:** The publisher propagates the Serde error from JSON encoding.
- **NATS failure:** The publisher propagates the transport or acknowledgement error. The model has no retry, buffering, or persistence behavior.
- **Machine identity failure:** The publisher cannot form its machine-specific subject if the configuration service cannot provide a machine ID.

## Design Characteristics

### Minimal Outbound DTO

The structure is deliberately a data-transfer object rather than a domain service. It contains no methods, validation rules, timestamps, machine ID, operating-system metadata, or reporting status. This keeps the wire contract stable and leaves operational concerns to the services that own them.

### Ownership Of Runtime Concerns

The division of responsibilities is explicit:

```mermaid
flowchart LR
    Discovery["Timezone Discovery"] --> Model["MachineTimezoneMessage"]
    Model --> Encoding["JSON Encoding"]
    Encoding --> Delivery["Acknowledged NATS Delivery"]
    Delivery --> Observation["Backend Machine State"]
    Discovery -.->|"Device Data Fetcher"| Discovery
    Encoding -.->|"Serde"| Encoding
    Delivery -.->|"NATS Publisher"| Delivery
```

The model is the contract at the center of the flow, not the owner of the flow itself.

## Maintenance Guidance

When changing this module, preserve the following compatibility expectations:

- Keep the serialized property name `timezone` unless the backend contract is changed in lockstep.
- Treat additions as wire-contract changes because downstream consumers may deserialize the JSON object.
- Avoid embedding machine identity or transport metadata in the model; those values are currently represented by the NATS subject and publisher context.
- Keep timezone acquisition and validation outside the structure so platform-specific discovery remains isolated in the device data fetcher.
- Update integration tests and backend handling when changing the field type or serialization shape.

## Summary

Models Machine Timezone is the outbound message contract for machine timezone reporting in the OpenFrame client. `MachineTimezoneMessage` contains one required string, derives Serde serialization, and is transformed into JSON by the machine-timezone publisher. The surrounding client services resolve the local timezone, associate the report with a machine-specific NATS subject, and deliver the acknowledged message to the OpenFrame backend.
