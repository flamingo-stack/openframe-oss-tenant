# Models Machine Heartbeat Message

## Overview

The Models Machine Heartbeat Message module defines the small, serializable payload that the OpenFrame client uses to identify its active session when publishing a machine heartbeat. The module is implemented in the upstream OpenFrame OSS Library client code and is consumed at runtime by this repository's OpenFrame client through the `openframe_agent_lib` artifact.

The message currently contains one field, `session_id`. Its constructor obtains the current session identifier from the client session service, so callers do not need to pass session state explicitly.

## Responsibilities

The module has three focused responsibilities:

- Define the `MachineHeartbeatMessage` transport model.
- Populate `session_id` from the process-wide agent session service.
- Serialize and deserialize the model using Serde with camel-case field naming.

It does not establish a connection, publish to NATS, schedule heartbeats, or persist session state. Those concerns belong to the surrounding client services, particularly the machine heartbeat publisher and run manager.

## Source And Ownership

The implementation is provided by the OpenFrame OSS Library at [`machine_heartbeat_message.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/machine_heartbeat_message.rs). The file is part of the `openframe_agent_lib` Rust artifact, which this repository consumes at version `v0.0.5`.

The module's primary definitions are:

- `MachineHeartbeatMessage`: the heartbeat payload structure.
- `MachineHeartbeatMessage::new`: constructs a message with the current session identifier.
- `Default for MachineHeartbeatMessage`: delegates default construction to `new`.

## Data Model

`MachineHeartbeatMessage` is a public Rust structure with one public field:

| Field | Rust type | Wire name | Construction | Purpose |
| --- | --- | --- | --- | --- |
| `session_id` | `String` | `sessionId` | Read from `agent_session::session_id()` by `new` | Identifies the current client session associated with the heartbeat |

The `#[serde(rename_all = "camelCase")]` attribute means the Rust field name is represented as `sessionId` when serialized. Because the same structure derives both `Serialize` and `Deserialize`, the model can be used for both outbound messages and compatible inbound decoding.

A representative serialized shape is:

```json
{
  "sessionId": "current-client-session"
}
```

The value shown is illustrative only. The constructor obtains the actual session identifier at runtime.

## Architecture

The module sits at the boundary between client session state and heartbeat delivery. The model reads session identity during construction, while the heartbeat services decide when and how the resulting payload is published.

```mermaid
flowchart LR
    SessionService["Agent Session Service"] -->|"session_id()"| MessageModel["MachineHeartbeatMessage"]
    MessageModel -->|"Serialize as sessionId"| HeartbeatPublisher["Machine Heartbeat Publisher"]
    HeartbeatRunManager["Machine Heartbeat Run Manager"] -->|"Schedules publish"| HeartbeatPublisher
    HeartbeatPublisher -->|"Uses client messaging infrastructure"| MessageTransport["Message Transport"]
```

### Component Responsibilities

| Component | Relationship to this module |
| --- | --- |
| Agent session service | Supplies the session identifier used by `MachineHeartbeatMessage::new` |
| `MachineHeartbeatMessage` | Holds the session identifier and defines its wire representation |
| Machine heartbeat publisher | Uses the model when preparing a heartbeat for delivery |
| Machine heartbeat run manager | Initiates heartbeat work on its configured schedule |
| Message transport | Delivers the serialized heartbeat to the server-side messaging system |

Only the model and its constructor are implemented in this module. The publisher, scheduler, and transport are neighboring client concerns rather than implementations shown in the supplied source file.

## Construction Flow

The default constructor and the explicit `new` constructor have the same behavior. Both produce a message whose `session_id` is read from the current agent session service.

```mermaid
sequenceDiagram
    participant RunManager as Machine Heartbeat Run Manager
    participant Publisher as Machine Heartbeat Publisher
    participant Model as Machine Heartbeat Message
    participant Session as Agent Session Service
    participant Transport as Message Transport
    RunManager->>Publisher: Trigger heartbeat
    Publisher->>Model: Call new()
    Model->>Session: Request session_id()
    Session-->>Model: Return current session identifier
    Model-->>Publisher: Return message with session_id
    Publisher->>Transport: Serialize and publish message
```

## Serialization Contract

Serialization is governed by two derive attributes and one Serde naming rule:

1. `Serialize` enables conversion of the Rust structure into the outbound wire payload.
2. `Deserialize` enables conversion from a compatible payload back into the Rust structure.
3. `rename_all = "camelCase"` maps `session_id` to `sessionId`.

The model does not define optionality, defaults on individual fields, validation, or versioning metadata. A constructed message always contains a `String` value. Any validation of session state or transport-level acceptance occurs outside this module.

## Lifecycle And State Boundaries

The message is a value object rather than a long-lived state holder:

```mermaid
stateDiagram-v2
    [*] --> Constructed
    Constructed --> Serialized: Publisher prepares heartbeat
    Serialized --> Delivered: Transport accepts payload
    Serialized --> Failed: Transport rejects or fails
    Delivered --> [*]
    Failed --> [*]
```

The module does not cache or mutate the session identifier after construction. If a new message is created after the client session changes, its `session_id` is obtained again from the session service.

## Integration With The Client

The module belongs to the models portion of the OpenFrame client. Its narrow interface allows higher-level services to remain responsible for scheduling and delivery:

- The machine heartbeat run manager controls when heartbeat work runs.
- The machine heartbeat publisher creates or prepares the heartbeat message.
- The agent session service remains the source of the current session identity.
- The messaging layer handles serialization and delivery.

This separation keeps session lookup and wire-shape definition independent from connection management and retry behavior.

## Defaults And Compatibility

`MachineHeartbeatMessage` implements `Default` by calling `new`. Code that uses generic default construction therefore receives the same runtime session-aware payload as code that calls `MachineHeartbeatMessage::new()` directly.

Because the wire field is named `sessionId`, consumers must use that serialized name when exchanging JSON-compatible payloads. Rust callers use `session_id`.

## Testing Considerations

The source file declares a colocated test module in `machine_heartbeat_message_tests.rs`. The supplied component listing does not include the test implementation, so the exact assertions are not documented here.

Tests for this module should preserve the observable contract:

- `new` populates `session_id` from the agent session service.
- `Default::default()` behaves like `new`.
- Serialization emits `sessionId`, not `session_id`.
- Deserialization accepts the model's camel-case wire representation.

## Operational Considerations

A heartbeat message contains only the session identifier. It does not by itself prove that the client is healthy, connected, authorized, or able to process commands. Those conclusions require the receiving service and the surrounding heartbeat delivery behavior to evaluate successful receipt and transport status.

If the session identifier is unavailable or invalid, the resulting behavior is determined by the agent session service and by the publisher or transport layer. This model performs no independent recovery, retry, logging, or validation.

## Summary

Models Machine Heartbeat Message is the client-side wire model for machine heartbeat identity. It captures the current agent session in `session_id`, exposes it as `sessionId` on the wire, and provides both explicit and default construction. Its implementation is intentionally minimal so the machine heartbeat publisher and run manager can own scheduling and delivery while the session service remains the source of identity.
