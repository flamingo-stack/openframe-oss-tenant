# Models Machine Heartbeat

The Models Machine Heartbeat module defines the small, serializable message that an OpenFrame client uses to announce that its current machine session is alive. The model contains the client process session identifier and is created by the machine heartbeat publisher before being sent through NATS.

The module is implemented in the OpenFrame OSS Library and consumed at runtime by this repository's OpenFrame client application through the `openframe_agent_lib` artifact. The source implementation is available in [`machine_heartbeat_message.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/machine_heartbeat_message.rs).

## Purpose and Scope

Models Machine Heartbeat has one responsibility: represent the heartbeat payload for a machine session.

It provides:

- `MachineHeartbeatMessage`, a Rust structure with one field, `session_id`.
- `MachineHeartbeatMessage::new`, which obtains the process session identifier from the Agent Session service.
- A `Default` implementation that delegates to `new`.
- Serde serialization and deserialization with camel-case field names, making `session_id` appear as `sessionId` in the message representation.

The module does not schedule heartbeats, resolve machine identity, manage NATS connections, or interpret heartbeat responses. Those responsibilities belong to surrounding services.

## Architecture Overview

The model sits between the session identity provider and the machine heartbeat publishing service. The run manager controls when publication occurs, while the NATS publisher supplies transport.

```mermaid
flowchart LR
    RunManager["Machine Heartbeat Run Manager"] --> Publisher["Machine Heartbeat Publisher"]
    Publisher --> Model["Machine Heartbeat Message"]
    Model --> Session["Agent Session"]
    Publisher --> Config["Agent Configuration Service"]
    Publisher --> Nats["NATS Message Publisher"]
    Config --> MachineId["Machine ID"]
    Nats --> Subject["machine.<machineId>.heartbeat"]
```

The model is therefore a data-contract component rather than a standalone background process. Its only dynamic value is the session identifier returned by the Agent Session service.

## Data Model

### Machine Heartbeat Message

`MachineHeartbeatMessage` is a public Rust structure with the following logical field:

| Field | Rust type | Serialized name | Meaning |
| --- | --- | --- | --- |
| `session_id` | `String` | `sessionId` | Identifier for the current client process session |

The structure derives `Debug`, `Serialize`, and `Deserialize`. Serialization uses the module-level `camelCase` naming rule, so consumers should expect `sessionId` rather than `session_id` in the serialized contract.

A representative serialized shape is:

```json
{
  "sessionId": "<process-session-uuid>"
}
```

The value shown is illustrative; the implementation generates the actual value at runtime.

## Session Identity Semantics

`MachineHeartbeatMessage::new` calls `agent_session::session_id()` and copies the returned value into an owned `String`.

The Agent Session service initializes its identifier lazily with a randomly generated UUID and stores it in a process-wide cell. Consequently:

- The first call creates the session identifier.
- Later calls in the same client process return the same identifier.
- Constructing multiple heartbeat messages during one process lifetime produces the same `sessionId`.
- A new client process receives a new session identifier.

This makes the field suitable for distinguishing a running client session without requiring the heartbeat model to persist state itself.

```mermaid
sequenceDiagram
    participant Run as Heartbeat Run Manager
    participant Pub as Heartbeat Publisher
    participant Msg as Machine Heartbeat Message
    participant Ses as Agent Session
    participant Nats as NATS Publisher

    Run->>Pub: publish_heartbeat()
    Pub->>Msg: new()
    Msg->>Ses: session_id()
    Ses-->>Msg: stable process session ID
    Msg-->>Pub: message with sessionId
    Pub->>Nats: publish heartbeat payload
```

## Construction and Serialization Flow

The construction path is deliberately small:

1. The machine heartbeat run manager invokes the publisher on its configured interval.
2. The publisher obtains the machine ID from the Agent Configuration service.
3. The publisher constructs `MachineHeartbeatMessage` with `new`.
4. The model obtains the current process session ID from the Agent Session service.
5. Serde converts the model using the camel-case naming policy.
6. The publisher sends the resulting payload through the NATS Message Publisher.

```mermaid
flowchart TD
    Start["Heartbeat cycle"] --> GetMachine["Read machine ID"]
    GetMachine --> Construct["Construct MachineHeartbeatMessage"]
    Construct --> GetSession["Read process session ID"]
    GetSession --> Serialize["Serialize as sessionId"]
    Serialize --> Publish["Publish through NATS"]
    Publish --> Complete["Heartbeat cycle complete"]
```

The model itself can be constructed independently of transport. This keeps serialization and session identity concerns testable without requiring a live NATS connection.

## Runtime Collaboration

### Machine Heartbeat Publisher

The Machine Heartbeat Publisher owns the publication operation. Its `publish_heartbeat` method:

- Reads the machine identifier from the Agent Configuration service.
- Creates a new `MachineHeartbeatMessage`.
- Serializes the message.
- Builds the machine-scoped heartbeat subject using the machine identifier.
- Sends the payload through the NATS Message Publisher.
- Records a successful heartbeat in its logging or counting path.

The subject format is `machine.<machineId>.heartbeat`. Models Machine Heartbeat supplies the session-specific payload carried on that subject; it does not create or validate the subject.

### Machine Heartbeat Run Manager

The Machine Heartbeat Run Manager owns recurring execution. Its `start` method spawns an asynchronous task, waits on the configured heartbeat interval, and invokes `publish_heartbeat` with a timeout. Publication failures and timeouts are logged by the run manager rather than represented in `MachineHeartbeatMessage`.

### Agent Session

The Agent Session service owns the lifecycle of the session identifier. The heartbeat model reads that identifier but does not generate, rotate, or persist it.

### NATS Message Publisher

The NATS Message Publisher obtains a client from the NATS connection manager, publishes the subject and serialized payload, and flushes the client. Transport errors are returned to the Machine Heartbeat Publisher and then handled by the run manager's logging path.

## Error and Failure Boundaries

`MachineHeartbeatMessage::new` has no fallible return value because session ID retrieval returns a process-local static string. Failures can occur outside the model at these boundaries:

- Machine ID retrieval can fail before the model is published.
- Message serialization can fail in the publisher pipeline.
- NATS client acquisition, publication, or flushing can fail.
- The heartbeat timeout can expire when the NATS connection is unavailable or unresponsive.

The model contains no retry policy, timeout policy, acknowledgement state, or error field. Those concerns remain in the publisher, run manager, and transport services.

## Compatibility and Contract Considerations

When changing this model, preserve the following externally observable behavior unless all heartbeat producers and consumers are updated together:

- Keep the serialized field name `sessionId`.
- Keep the session identifier stable for the lifetime of a client process.
- Keep the value non-empty and suitable for use as a session correlation identifier.
- Avoid adding transport-specific fields to the model without confirming the heartbeat contract.
- Treat changes to the field type or serialization naming policy as wire-contract changes.

Because the structure derives `Deserialize`, inbound or test fixtures may also be decoded into the model. Deserialization behavior should therefore be considered alongside publication behavior when modifying the schema.

## Testing Considerations

The source file declares a colocated test module at `machine_heartbeat_message_tests.rs`, although the test implementation is not part of the supplied component code. Tests for this module should focus on the model's contract:

- `new` populates a non-empty session identifier.
- Repeated calls to `new` within one process use the same session identifier.
- Serialization emits `sessionId`.
- Deserialization accepts the expected heartbeat representation.
- The `Default` implementation behaves the same as `new`.

Integration tests for the surrounding publisher should separately verify machine-scoped subject construction, NATS publication, timeout handling, and error logging. Those behaviors are outside Models Machine Heartbeat.

## Operational Flow

The complete runtime relationship can be summarized as follows:

```mermaid
flowchart TD
    Timer["Configured heartbeat interval"] --> Run["Machine Heartbeat Run Manager"]
    Run --> Timeout["Publish with timeout"]
    Timeout --> Publisher["Machine Heartbeat Publisher"]
    Publisher --> Identity["Machine ID from configuration"]
    Publisher --> Heartbeat["Machine Heartbeat Message"]
    Heartbeat --> SessionId["Stable process sessionId"]
    Publisher --> Wire["NATS subject machine.<machineId>.heartbeat"]
    Wire --> Result["Success or transport error"]
    Result --> Logs["Heartbeat log or failure log"]
```

## Source and Ownership

Models Machine Heartbeat is sourced from the OpenFrame OSS Library's OpenFrame client implementation. In this repository, it is part of the client runtime delivered through the `openframe_agent_lib` dependency and used by the OpenFrame client service. The authoritative implementation is [`machine_heartbeat_message.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/machine_heartbeat_message.rs).
