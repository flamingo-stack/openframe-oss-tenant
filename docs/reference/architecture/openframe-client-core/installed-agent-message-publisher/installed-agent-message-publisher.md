# Installed Agent Message Publisher

The Installed Agent Message Publisher is a focused Rust service in the OpenFrame client. It reports that an agent is installed on a machine by building a machine-scoped NATS subject and publishing an `InstalledAgentMessage` containing the agent type and version.

The implementation is supplied by the `openframe_agent_lib` artifact from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/installed_agent_message_publisher.rs) and is run by this repository's OpenFrame client. The repository consumes the library at version `v0.0.5` according to the available ecosystem metadata.

## Purpose And Scope

Installed Agent Message Publisher has three responsibilities:

1. Accept a machine identifier, agent type, and agent version.
2. Derive the machine-specific subject `machine.<machine_id>.installed-agent`.
3. Construct and publish an `InstalledAgentMessage` through `NatsMessagePublisher`.

It does not manage NATS connections, persist delivery state, schedule reports, or interpret agent metadata. Those concerns belong to the injected NATS publisher and to the services that invoke this publisher.

## Position In The Client

The service is part of the OpenFrame client service layer. It sits between an agent-status producer and the shared NATS publishing abstraction. The surrounding client can use the same messaging infrastructure for other machine and tool events, while this service owns the subject and payload shape for installed-agent notifications.

```mermaid
flowchart LR
    Producer["Client Service Orchestration"] --> Publisher["Installed Agent Message Publisher"]
    Publisher --> Nats["NATS Message Publisher"]
    Nats --> Subject["machine.<machine_id>.installed-agent"]
    Nats --> Consumer["OpenFrame Message Consumer"]
```

The consumer is shown as an architectural boundary rather than a named implementation: the supplied source defines the publishing side only.

## Component Structure

### InstalledAgentMessagePublisher

`InstalledAgentMessagePublisher` is a cloneable wrapper around one `NatsMessagePublisher` instance. Its constructor receives that dependency and stores it for later publication.

The wrapper deliberately keeps protocol-specific details close to the service:

- `build_topic_name` defines the subject convention.
- `build_message` maps input values to `InstalledAgentMessage`.
- `publish` coordinates construction, delegation, and error context.

### NatsMessagePublisher

`NatsMessagePublisher` is the injected transport abstraction. Installed Agent Message Publisher calls its `publish` method with the derived subject and typed message. Connection management, serialization, transport behavior, and any common NATS policy are therefore outside this module's implementation.

### InstalledAgentMessage

`InstalledAgentMessage` is the protocol payload. This service populates its two visible fields:

| Field | Source | Meaning |
| --- | --- | --- |
| `agent_type` | `publish` argument | Identifies the installed agent kind. |
| `version` | `publish` argument | Reports the installed agent version. |

The service does not normalize, validate, or infer either value before constructing the message.

## Architecture And Dependencies

```mermaid
flowchart TD
    Service["Installed Agent Message Publisher"] --> Constructor["new"]
    Service --> Publish["publish"]
    Publish --> TopicBuilder["build_topic_name"]
    Publish --> MessageBuilder["build_message"]
    TopicBuilder --> Subject["Machine-scoped NATS subject"]
    MessageBuilder --> Payload["InstalledAgentMessage"]
    Subject --> Transport["NatsMessagePublisher.publish"]
    Payload --> Transport
    Transport --> Result["anyhow::Result<()>"]
```

The direct dependencies are intentionally small:

- `NatsMessagePublisher` provides transport delegation.
- `InstalledAgentMessage` provides the wire-level payload type.
- `anyhow::Context` enriches transport failures with the target subject.

## Public API

### `new`

```rust
pub fn new(nats_message_publisher: NatsMessagePublisher) -> Self
```

Creates a publisher from an existing `NatsMessagePublisher`. The dependency is moved into the service, and the resulting service is cloneable because the wrapper derives `Clone`.

### `publish`

```rust
pub async fn publish(
    &self,
    machine_id: String,
    agent_type: String,
    version: String,
) -> anyhow::Result<()>
```

Publishes one installed-agent notification.

Behavior:

1. Builds `machine.<machine_id>.installed-agent`.
2. Builds `InstalledAgentMessage { agent_type, version }`.
3. Awaits `NatsMessagePublisher::publish`.
4. Returns success when the delegated operation succeeds.
5. Adds `Failed to publish installed agent message to topic: <topic>` to an error when delegation fails.

The method takes ownership of all three strings. It does not return a message identifier, acknowledgment value, or response payload.

## Subject And Payload Contract

### Subject Format

The subject is generated exactly as follows:

```text
machine.<machine_id>.installed-agent
```

For example, a machine identifier of `machine-42` produces:

```text
machine.machine-42.installed-agent
```

The implementation performs direct string interpolation. It does not escape, trim, or otherwise transform `machine_id`; callers are responsible for supplying a subject-safe identifier.

### Payload Construction

The payload contains the values supplied to `publish` without local transformation:

```rust
InstalledAgentMessage {
    agent_type,
    version,
}
```

The exact wire serialization is delegated to `NatsMessagePublisher` and the protocol implementation.

## Publication Flow

```mermaid
sequenceDiagram
    participant Caller as Client Service
    participant Publisher as Installed Agent Message Publisher
    participant Nats as NATS Message Publisher
    participant Bus as NATS Subject

    Caller->>Publisher: publish(machine_id, agent_type, version)
    Publisher->>Publisher: Build subject
    Publisher->>Publisher: Build InstalledAgentMessage
    Publisher->>Nats: publish(subject, message)
    Nats->>Bus: Send serialized message
    Bus-->>Nats: Transport result
    Nats-->>Publisher: Success or error
    Publisher-->>Caller: anyhow::Result
```

The service is asynchronous because the transport operation is asynchronous. The publisher does not create a background task or detach the operation; the caller's future remains pending until the delegated publication completes.

## Error Handling And Delivery Semantics

Installed Agent Message Publisher adds context to a failed NATS publication. The context includes the complete derived subject, which helps identify the target machine during troubleshooting.

The module itself has no visible retry, buffering, persistence, deduplication, or acknowledgment handling. Consequently:

- A successful return means the injected publisher accepted the operation according to its contract.
- A failed return preserves the underlying error while adding subject-specific context.
- Recovery behavior must be implemented by the transport layer or the calling service.
- The service does not expose a separate result state for accepted, queued, or consumed messages.

## Runtime Sequence

```mermaid
flowchart TD
    Start["Caller has installed-agent data"] --> Inputs["Receive machine ID, agent type, and version"]
    Inputs --> Subject["Build machine-scoped subject"]
    Inputs --> Message["Build protocol message"]
    Subject --> Publish["Delegate to NATS publisher"]
    Message --> Publish
    Publish --> Decision{{"Publication succeeds?"}}
    Decision -->|"Yes"| Success["Return Ok"]
    Decision -->|"No"| Error["Attach topic context and return error"]
```

## Operational Considerations

### Machine Identity

The machine identifier is embedded directly in the subject. Stable machine identity is therefore important for consumers that use the subject as a routing boundary. Changes to machine identity result in a different subject, even when the agent type and version are unchanged.

### Agent Version Reporting

The service reports the version provided by its caller. Version discovery and comparison are outside this module, so callers should supply the version they intend OpenFrame to record.

### Transport Availability

Because publication is delegated to `NatsMessagePublisher`, NATS connectivity and transport configuration are prerequisites for successful delivery. When publication fails, the returned context identifies the subject but does not alter the underlying transport error.

### Observability

This module does not emit metrics or logs directly in the supplied implementation. Any logging, tracing, connection diagnostics, or delivery metrics must come from the NATS publisher, the caller, or the broader client runtime.

## Extension Guidance

Changes to this module should preserve the separation between protocol mapping and transport:

- Keep subject construction deterministic and compatible with existing consumers.
- Update `InstalledAgentMessage` and its consumers together when changing payload fields.
- Preserve error context that identifies the target subject.
- Put retries or durable delivery in the shared transport or result-store layer rather than silently adding independent behavior here.
- Add validation only when the protocol contract explicitly requires it, because the current implementation forwards caller-provided values unchanged.

## Source Reference

The authoritative implementation is [installed_agent_message_publisher.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/installed_agent_message_publisher.rs).
