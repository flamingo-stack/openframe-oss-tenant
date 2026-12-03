# Model Machine Heartbeat Message

The Model Machine Heartbeat Message module defines the small, session-aware payload that the OpenFrame client uses to announce that a machine is still connected. It is implemented in the Rust client library consumed by this repository's `openframe-client` application.

The module has one data type, `MachineHeartbeatMessage`, and one constructor, `new`. The type is intentionally narrow: machine identity and transport routing are supplied by the heartbeat publisher, while this message carries the client session identity.

**Source:** [machine_heartbeat_message.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/machine_heartbeat_message.rs)

## Module Context

The Model Machine Heartbeat Message belongs to the `openframe-client-core` client library in the OpenFrame OSS Library. At runtime, it participates in a periodic publishing pipeline:

1. The machine heartbeat run manager starts a Tokio task.
2. The task invokes the machine heartbeat publisher at a fixed interval.
3. The publisher obtains the persisted machine identifier for subject routing.
4. `MachineHeartbeatMessage::new` captures the process session identifier.
5. The message is serialized and published through NATS.

The resulting NATS subject is formed as `machine.{machine_id}.heartbeat`. The message itself does not contain `machine_id`; keeping routing outside the payload separates the transport address from the session data.

## Responsibilities

- Represent a heartbeat payload with a stable `sessionId` field on the wire.
- Create a message using the current client process session.
- Support JSON serialization and deserialization through Serde.
- Provide a `Default` implementation equivalent to `MachineHeartbeatMessage::new`.
- Remain independent of machine configuration, scheduling, and NATS connection management.

The module does not schedule heartbeats, discover the machine identifier, manage reconnects, or perform network I/O.

## Architecture Overview

```mermaid
flowchart LR
    RunManager["Machine Heartbeat Run Manager"] -->|"periodic trigger"| Publisher["Machine Heartbeat Publisher"]
    Publisher -->|"read machine ID"| Config["Agent Configuration Service"]
    Publisher -->|"construct payload"| Message["Machine Heartbeat Message"]
    Message -->|"sessionId"| Serializer["Serde JSON"]
    Serializer -->|"publish"| Nats["NATS Message Publisher"]
    Nats --> Subject["machine.{machine_id}.heartbeat"]
```

### Component Boundaries

| Component | Role in the heartbeat flow | Owned concern |
|---|---|---|
| `MachineHeartbeatMessage` | Payload model | Stores the session identifier and defines its JSON representation |
| `MachineHeartbeatMessage::new` | Payload factory | Reads the process session identifier and initializes the model |
| `agent_session::session_id` | Session source | Lazily creates and then reuses a UUID for the client process |
| `MachineHeartbeatPublisher` | Message producer | Gets the machine ID, serializes the payload, and sends it |
| `MachineHeartbeatRunManager` | Scheduler | Runs heartbeat publication periodically with a timeout |
| `NatsMessagePublisher` | Transport adapter | Serializes payloads, obtains a NATS client, publishes, and flushes |

## Data Model

`MachineHeartbeatMessage` is a public Rust struct with a single public field:

| Rust field | Wire field | Type | Meaning |
|---|---|---|---|
| `session_id` | `sessionId` | `String` | Identifier for the current client process session |

The `#[serde(rename_all = "camelCase")]` attribute converts the Rust snake-case field name to the camel-case JSON field name. A representative logical message is:

```json
{
  "sessionId": "5f2d2c0e-7c20-4a44-9df2-0d1f4f5bd3a1"
}
```

The UUID above is illustrative only. The constructor obtains the actual value from the session service at runtime.

## Construction and Session Semantics

`MachineHeartbeatMessage::new()` constructs the message as follows:

```mermaid
flowchart TD
    Start["MachineHeartbeatMessage::new()"] --> Session["agent_session::session_id()"]
    Session --> Lookup{"Session already initialized?"}
    Lookup -->|"no"| Generate["Generate UUID v4"]
    Lookup -->|"yes"| Reuse["Reuse process session UUID"]
    Generate --> Store["Store in process-global session cell"]
    Store --> Build["Build message with session_id"]
    Reuse --> Build
    Build --> Return["Return MachineHeartbeatMessage"]
```

The session identifier is obtained from a lazily initialized process-global value. Consequently:

- Multiple heartbeat messages from one running client process use the same session identifier.
- A newly started client process obtains a new UUID session identifier.
- The model constructor does not read or mutate the persisted machine identifier.
- The constructor has no fallible result because session initialization returns a static string.

This distinction is important operationally: the machine identifier addresses the device in the NATS subject, while the session identifier distinguishes the current client run or connection lifecycle.

## Serialization Contract

The type derives `Serialize` and `Deserialize`, so it can be used at both message publication and message-consumption boundaries. Its serialization contract is defined by two details:

- The field is named `sessionId` in JSON because of the camel-case Serde rule.
- The value is a string and is not transformed by the model.

The model itself does not add timestamps, status values, machine metadata, health metrics, or version information. Consumers should therefore treat the heartbeat as a liveness/session signal rather than a complete machine inventory record.

The heartbeat publisher shown in the client pipeline first converts the model to JSON text. It then passes that value to the generic NATS publisher, whose generic implementation also serializes its argument before publishing and flushing. This is a transport-layer behavior rather than a responsibility of the model. Any change to that path should verify whether the receiving side expects a JSON object or a serialized JSON string.

## Publication Flow

```mermaid
sequenceDiagram
    participant Scheduler as Heartbeat Run Manager
    participant Producer as Heartbeat Publisher
    participant Config as Agent Configuration Service
    participant Model as Heartbeat Message
    participant Nats as NATS Publisher
    participant Broker as NATS Broker
    Scheduler->>Producer: publish_heartbeat()
    Producer->>Config: get_machine_id()
    Config-->>Producer: machine_id
    Producer->>Model: new()
    Model->>Model: Read process session ID
    Model-->>Producer: MachineHeartbeatMessage
    Producer->>Nats: Publish heartbeat payload
    Nats->>Broker: Publish machine.{machine_id}.heartbeat
    Nats->>Broker: Flush
    Broker-->>Nats: Publish completion
    Nats-->>Producer: Result
    Producer-->>Scheduler: Success or error
```

The run manager wraps each publication attempt in a heartbeat timeout. A failed publication is logged, and the periodic task continues to the next interval. A timeout is logged as a possible NATS disconnection. The model does not retry or back off; those policies belong to the surrounding service and connection layers.

## API Reference

### `MachineHeartbeatMessage`

Public payload type defined in `openframe-oss-lib.clients.openframe-client.src.models.machine_heartbeat_message`.

- Derives `Debug`, `Serialize`, and `Deserialize`.
- Implements `Default` by calling `new`.
- Exposes `session_id: String`.
- Serializes using camel-case field names.

### `MachineHeartbeatMessage::new`

Creates a heartbeat message from the current process session.

**Inputs:** None.

**Returns:** A `MachineHeartbeatMessage` whose `session_id` is the value returned by `agent_session::session_id()`.

**Side effects:** If the process session has not yet been initialized, the session service generates and stores a UUID v4. The constructor does not perform network or filesystem operations.

### `Default::default`

Returns the same logical result as `MachineHeartbeatMessage::new()`. It exists for idiomatic Rust construction and does not introduce a separate default payload.

## Lifecycle and Failure Behavior

The model construction path is intentionally simple and non-fallible. Errors occur outside this module:

- Machine ID lookup can fail in the heartbeat publisher.
- JSON serialization can fail at the publishing boundary, although this model contains only a string field.
- NATS client acquisition, publication, or flush can fail in the transport layer.
- The heartbeat timeout can expire when the NATS connection is unavailable or unresponsive.

The run manager reports these publication failures and continues its scheduled loop. No error state is stored in `MachineHeartbeatMessage`.

## Security and Privacy Considerations

The payload contains a session UUID, which is an identifier rather than a credential. It should still be handled as operational telemetry because it can correlate heartbeat messages from the same client process. The model contains no access token, refresh token, machine secret, hostname, or user-provided command data.

Transport security and authorization are outside this module and are determined by the client's NATS connection configuration and authentication services. Consumers should validate the subject namespace and treat an unexpected session value as invalid input rather than using the heartbeat as an authentication proof.

## Testing Considerations

The source file declares a colocated test module at `machine_heartbeat_message_tests.rs`. Tests for this module should verify the stable behavioral contract rather than a hard-coded UUID:

- `new` produces a message with a non-empty session identifier.
- Repeated construction within one process uses the same session identifier.
- `Default::default()` is equivalent to `new()` for session identity.
- Serialization emits `sessionId`, not `session_id`.
- Deserialization accepts the expected camel-case payload.

Integration tests around the publisher should separately verify subject construction, publication, flush behavior, timeout handling, and the payload representation expected by NATS consumers.

## Operational Interpretation

A heartbeat indicates that the client was able to execute the publication path for a given session. It does not, by itself, prove that:

- all client subsystems are healthy;
- the machine is reachable through remote access;
- the client has current configuration;
- the machine identifier is newly generated; or
- a consumer has successfully processed the message.

Those conclusions require the surrounding client services and the receiving OpenFrame services to provide their own health, acknowledgement, and registration signals.

## Source and Version Context

This module is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. The repository ecosystem records the library dependency at version `7.0.11`. The source link above is pinned to the exact source revision represented by the provided component.
