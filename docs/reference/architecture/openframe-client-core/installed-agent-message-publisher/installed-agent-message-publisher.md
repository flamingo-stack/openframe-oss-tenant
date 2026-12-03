# Installed Agent Message Publisher

The Installed Agent Message Publisher is a small asynchronous service in the OpenFrame client runtime. It converts an installed-agent version event into an `InstalledAgentMessage` and publishes that message to a machine-specific NATS subject.

The implementation is supplied by the OpenFrame OSS Library and consumed at runtime by the OpenFrame client in this repository. Its source is [`installed_agent_message_publisher.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/installed_agent_message_publisher.rs).

## Purpose And Scope

The Installed Agent Message Publisher has one responsibility: publish the installed agent type and version for a particular machine.

It does not discover installed agents, persist state, establish the NATS connection, or process acknowledgements. Those responsibilities are delegated to the caller and to the injected `NatsMessagePublisher`.

At runtime, the service:

1. Receives a machine identifier, agent type, and version.
2. Builds the subject `machine.<machine_id>.installed-agent`.
3. Builds an `InstalledAgentMessage` containing the agent type and version.
4. Delegates serialization and transport to `NatsMessagePublisher`.
5. Adds topic-specific context to any publication error.

## Architectural Position

The module belongs to the OpenFrame client service layer in the `openframe_agent_lib` artifact. The tenant repository runs this library as part of its client application; the publisher itself is implemented in the upstream OpenFrame OSS Library.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Publisher["Installed Agent Message Publisher"]
    Publisher --> Topic["Machine-Specific NATS Subject"]
    Publisher --> Message["InstalledAgentMessage"]
    Publisher --> Nats["NatsMessagePublisher"]
    Nats --> Broker["NATS Transport"]
```

### Component Responsibilities

| Component | Responsibility | Relationship To This Module |
|---|---|---|
| `InstalledAgentMessagePublisher` | Combines the machine identifier and installed-agent data into a publication | Core component documented here |
| `InstalledAgentMessage` | Carries `agent_type` and `version` | Message value created by the publisher |
| `NatsMessagePublisher` | Performs the underlying NATS publication | Injected dependency |
| Caller | Supplies the machine identifier, agent type, and version | Determines when an update is reported |
| NATS | Carries the message to subscribers | External transport boundary |

## Core Types And Operations

### InstalledAgentMessagePublisher

`InstalledAgentMessagePublisher` is a cloneable wrapper around one `NatsMessagePublisher` instance:

```rust
pub struct InstalledAgentMessagePublisher {
    nats_message_publisher: NatsMessagePublisher,
}
```

The wrapper keeps transport concerns behind the publisher service API. Callers do not need to construct a subject or message value themselves.

### new

```rust
pub fn new(nats_message_publisher: NatsMessagePublisher) -> Self
```

`new` constructs the service with an already configured NATS message publisher. The constructor performs no network operation and does not validate the machine or agent fields, because those values are supplied later to `publish`.

### publish

```rust
pub async fn publish(
    &self,
    machine_id: String,
    agent_type: String,
    version: String,
) -> anyhow::Result<()>
```

`publish` creates and sends one installed-agent message.

| Parameter | Meaning | Used To Build |
|---|---|---|
| `machine_id` | Identifier of the machine reporting the agent | Subject only |
| `agent_type` | Type or identity of the installed agent | Message payload |
| `version` | Reported installed-agent version | Message payload |

The method awaits the injected publisher and returns success only when that publication succeeds. If the underlying operation fails, the error is enriched with the subject that the service attempted to use:

`Failed to publish installed agent message to topic: machine.<machine_id>.installed-agent`

## Subject And Message Contract

### Subject Construction

The private `build_topic_name` operation applies this deterministic format:

```text
machine.<machine_id>.installed-agent
```

For example, a machine identifier of `machine-42` produces:

```text
machine.machine-42.installed-agent
```

The implementation inserts the supplied identifier directly into the subject template. Validation, normalization, and identifier policy therefore belong to the caller or to the wider messaging contract rather than to this module.

### Payload Construction

The private `build_message` operation creates an `InstalledAgentMessage` with exactly two fields:

```rust
InstalledAgentMessage {
    agent_type,
    version,
}
```

The publisher does not add the machine identifier to the payload. Consumers derive the machine scope from the subject.

## Publication Flow

```mermaid
sequenceDiagram
    participant Caller as Client Caller
    participant Publisher as Installed Agent Message Publisher
    participant Nats as NatsMessagePublisher
    participant Broker as NATS Broker

    Caller->>Publisher: publish(machine_id, agent_type, version)
    Publisher->>Publisher: Build machine-specific subject
    Publisher->>Publisher: Build InstalledAgentMessage
    Publisher->>Nats: publish(subject, message)
    Nats->>Broker: Send message
    Broker-->>Nats: Publication result
    Nats-->>Publisher: Success or error
    Publisher-->>Caller: Result with contextual error
```

## Error Handling

The service uses `anyhow::Context` to preserve the underlying publication failure while adding operation-specific information. This gives callers both:

- The original transport or serialization failure from `NatsMessagePublisher`.
- The exact subject associated with the failed publication.

The module does not retry, buffer, acknowledge, or suppress failures. Any retry or durable-delivery behavior must be provided by the caller, the injected NATS publisher, or another client service.

## Delivery Characteristics

The implementation establishes the following delivery characteristics:

- **Asynchronous:** `publish` is an async operation and waits for the injected publisher.
- **Single-message:** Each invocation constructs one message and performs one delegated publication.
- **Machine-scoped:** The subject includes the supplied machine identifier.
- **Transport-independent at the service boundary:** NATS details are hidden behind `NatsMessagePublisher`.
- **No local persistence:** The code contains no file, database, or outbox interaction.
- **No explicit acknowledgement:** The method calls `publish`, not an acknowledgement-specific operation.
- **No local retry policy:** Failures are returned to the caller with context.

These characteristics are limited to the supplied implementation. The concrete behavior of serialization, connection management, and transport-level delivery depends on `NatsMessagePublisher` and the surrounding client runtime.

## Integration Guidance

A caller integrating this service should:

1. Obtain or construct a configured `NatsMessagePublisher` through the client runtime's normal NATS setup.
2. Construct `InstalledAgentMessagePublisher` with that dependency.
3. Call `publish` when the installed agent's type and version are known or have changed.
4. Handle the returned `anyhow::Result<()>` rather than treating invocation as proof of successful delivery.
5. Preserve the machine identifier used for publication so failures can be correlated with client logs and operational state.

The publisher accepts owned `String` values, so callers may need to clone or otherwise transfer ownership of the machine, agent, and version values according to their surrounding lifecycle.

## Operational Considerations

### Subject Observability

The subject is included in the contextual error produced by this module. This makes the machine scope visible when a publication fails, but it also means machine identifiers may appear in error logs if callers log the complete error chain.

### Input Consistency

Because the machine identifier is used only in the subject while agent type and version are used only in the payload, callers should ensure that all three values describe the same reporting event. The module does not cross-check them.

### Dependency Availability

A functioning NATS publication path is required. If the injected publisher is unavailable or cannot publish, this module returns the resulting error and does not attempt an alternate channel.

## Relationship To Nearby Client Services

The module is one of several client-side reporting publishers. Its narrow contract is distinct from publishers that report other machine state:

- A machine heartbeat publisher reports liveness.
- A machine timezone publisher reports timezone information.
- A hostname report publisher reports hostname information.
- An OS information report publisher reports operating-system data.
- The Installed Agent Message Publisher reports an installed agent type and version.

These services may share the same NATS infrastructure, but this module's supplied implementation defines only the installed-agent subject and payload described above. Their scheduling, invocation, and coordination are outside the supplied source file.

## Source And Ownership

The implementation documented here is located in the OpenFrame OSS Library rather than in the tenant repository's local source tree. The tenant runtime consumes the library artifact `openframe_agent_lib`; the ecosystem metadata identifies the upstream OpenFrame OSS Library dependency at version `v0.0.5` for the Cargo client library.

For the authoritative implementation, see [`installed_agent_message_publisher.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/installed_agent_message_publisher.rs).
