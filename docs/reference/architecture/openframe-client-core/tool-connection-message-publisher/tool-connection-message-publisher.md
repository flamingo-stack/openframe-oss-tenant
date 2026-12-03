# Tool Connection Message Publisher

The Tool Connection Message Publisher module reports that a tool connection is available for a machine. It converts a machine identifier and tool metadata into a machine-scoped NATS subject and a `ToolConnectionMessage`, then delegates delivery to the shared `NatsMessagePublisher`.

The implementation belongs to the OpenFrame OSS Library Rust client and is consumed at runtime by this repository's OpenFrame client. The source file is [Tool Connection Message Publisher source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_connection_message_publisher.rs).

## Module Role

Tool Connection Message Publisher is a small outbound messaging adapter. It has three responsibilities:

1. Accept the machine, agent-tool, and tool-type identifiers supplied by the caller.
2. Build the destination subject using the machine identifier.
3. Build and publish a `ToolConnectionMessage` through the injected NATS publisher.

It does not manage tool state, establish the NATS connection, persist messages, or interpret acknowledgements. Those concerns remain outside this module and are supplied through the `NatsMessagePublisher` dependency.

## Ownership And Runtime Context

- **Source artifact:** `openframe_agent_lib` from the OpenFrame OSS Library.
- **Source module:** `clients.openframe-client.src.services.tool_connection_message_publisher`.
- **Runtime host:** the OpenFrame client in this repository.
- **Consumed artifact version:** `openframe_agent_lib` `v0.0.5` according to the repository ecosystem facts.
- **Primary transport:** NATS through `NatsMessagePublisher`.

The module is part of the broader client service layer. Related responsibilities include tool connection processing, tool connection persistence, and NATS connection management, but those services are not implemented here.

## Architecture Overview

The publisher follows dependency injection: construction receives an already configured `NatsMessagePublisher`, and publication uses that instance without creating a connection locally.

```mermaid
flowchart LR
    Caller["Tool Connection Caller"] --> Publisher["ToolConnectionMessagePublisher"]
    Publisher --> Subject["Machine-Scoped NATS Subject"]
    Publisher --> Message["ToolConnectionMessage"]
    Publisher --> Nats["NatsMessagePublisher"]
    Nats --> Transport["NATS Transport"]
```

### Component Responsibilities

| Component | Responsibility | Boundary |
|---|---|---|
| `ToolConnectionMessagePublisher` | Coordinates subject construction, message construction, and publication. | This module. |
| `ToolConnectionMessage` | Carries the agent-tool identifier and tool type. | Model supplied by the OpenFrame client library. |
| `NatsMessagePublisher` | Performs the underlying NATS publication. | Shared client messaging service. |
| NATS transport | Delivers the serialized message to subscribers. | External messaging infrastructure. |

## Public API

### `ToolConnectionMessagePublisher`

`ToolConnectionMessagePublisher` is cloneable and contains one field: an injected `NatsMessagePublisher`.

```rust
pub struct ToolConnectionMessagePublisher {
    nats_message_publisher: NatsMessagePublisher,
}
```

The field is private, so callers interact with the publisher through its constructor and publication method rather than configuring transport details directly.

### `new`

```rust
pub fn new(nats_message_publisher: NatsMessagePublisher) -> Self
```

`new` stores the supplied NATS publisher and returns a ready-to-use `ToolConnectionMessagePublisher`. It performs no network operation and does not validate the dependency beyond accepting its type.

### `publish`

```rust
pub async fn publish(
    &self,
    machine_id: String,
    agent_tool_id: String,
    tool_type: String,
) -> anyhow::Result<()>
```

`publish` performs the complete message assembly and send operation:

- `machine_id` determines the destination subject.
- `agent_tool_id` becomes the message's `agent_tool_id` field.
- `tool_type` becomes the message's `tool_type` field.
- The asynchronous operation returns success only when the delegated `publish` call succeeds.
- Failures are returned as `anyhow::Error` values with topic-specific context.

The method takes owned `String` values. It consumes those values while constructing the subject and message, which keeps the implementation straightforward and avoids retaining caller-owned data.

## Message Contract

The message is created as follows:

```rust
ToolConnectionMessage {
    agent_tool_id,
    tool_type,
}
```

The module therefore publishes two pieces of tool metadata:

| Field | Source | Meaning |
|---|---|---|
| `agent_tool_id` | `publish` argument | Identifier of the tool agent connection. |
| `tool_type` | `publish` argument | Type or classification of the connected tool. |

The module does not add a timestamp, machine identifier, status field, correlation identifier, or retry metadata to the message body. The machine identity is encoded in the subject instead.

## Subject Naming

The private `build_topic_name` function applies this fixed subject template:

```text
machine.<machine_id>.tool-connection
```

For example, a machine identifier of `machine-42` produces the subject `machine.machine-42.tool-connection`.

```mermaid
flowchart TD
    Input["machine_id"] --> Template["machine.<machine_id>.tool-connection"]
    Template --> Subject["NATS Subject"]
    Agent["agent_tool_id"] --> Body["ToolConnectionMessage"]
    Type["tool_type"] --> Body
    Subject --> Publish["NATS Publish"]
    Body --> Publish
```

The implementation uses string formatting directly. No escaping, normalization, validation, or empty-value handling is performed in this module. Subject validity is therefore dependent on the identifier supplied by the caller and on the behavior of the downstream NATS publisher.

## Publication Flow

The end-to-end operation is intentionally linear:

1. The caller invokes `publish` with the machine ID, agent-tool ID, and tool type.
2. The publisher constructs the machine-specific subject.
3. The publisher constructs the `ToolConnectionMessage` payload.
4. The injected `NatsMessagePublisher` receives the subject and message.
5. The asynchronous NATS operation completes.
6. The publisher returns `Ok(())` on success or an enriched error on failure.

```mermaid
sequenceDiagram
    participant Caller
    participant Publisher
    participant NatsPublisher
    participant NATS
    Caller->>Publisher: publish(machine_id, agent_tool_id, tool_type)
    Publisher->>Publisher: Build subject
    Publisher->>Publisher: Build ToolConnectionMessage
    Publisher->>NatsPublisher: publish(subject, message)
    NatsPublisher->>NATS: Send message
    NATS-->>NatsPublisher: Success or failure
    NatsPublisher-->>Publisher: Result
    Publisher-->>Caller: Ok or contextual error
```

## Error Handling

The delegated publication result is wrapped with context containing the destination subject:

```rust
.context(format!(
    "Failed to publish tool connection message to topic: {}",
    topic
))
```

This preserves the underlying error while making the failing destination visible to logs and callers. The module does not catch, retry, suppress, or transform the error into a domain-specific result.

A failure can therefore originate from the underlying NATS publisher or transport. The contextual message identifies the attempted topic, which is useful when multiple machines are being processed concurrently.

## Delivery Semantics And Limitations

The current implementation delegates once and returns the delegated result. The source contains a TODO indicating that acknowledgement-aware retry behavior is intended but not yet implemented:

```text
TODO: wait for ack and publish again if failed
```

Consequently:

- The module does not itself wait for a message acknowledgement.
- The module does not retry failed publication.
- Repeated calls may produce repeated messages.
- Reliability and connection recovery depend on `NatsMessagePublisher` and the surrounding client services.

Any change to delivery semantics should preserve the existing subject and payload contract unless consumers are updated together.

## Integration Boundaries

The module sits between tool-connection lifecycle logic and the shared NATS messaging layer:

```mermaid
flowchart TD
    Processing["Tool Connection Processing"] --> Publisher["Tool Connection Message Publisher"]
    Processing --> State["Tool Connection State"]
    Publisher --> NatsService["NatsMessagePublisher"]
    NatsService --> Connection["NATS Connection Management"]
    Connection --> Broker["NATS Broker"]
    Broker --> Consumers["Tool Connection Consumers"]
```

The module tree identifies a `Tool Connection Processing Manager`, a `Tool Connection Service`, a `NATS Connection Manager`, and the shared `NATS Message Publisher` as neighboring client responsibilities. Their exact orchestration is outside the supplied source file; this module only exposes the publication boundary described above.

## Operational Considerations

### Subject Observability

Because the machine identifier is part of the subject, operational logs and NATS monitoring can identify the target machine from the topic. The error context uses the same subject, keeping failure diagnostics aligned with transport routing.

### Input Quality

Callers should provide stable, subject-safe machine identifiers and meaningful tool metadata. This module does not reject empty strings or sanitize subject components.

### Dependency Configuration

NATS server configuration, authentication, reconnect behavior, and connection lifecycle are not configured by `ToolConnectionMessagePublisher`. They must be configured before construction of the injected `NatsMessagePublisher`.

### Concurrency

The publisher borrows itself immutably during `publish` and is cloneable. The source does not impose a local serialization or locking policy. Concurrency behavior is therefore governed by the injected publisher and the caller's task scheduling.

## Maintenance Guidance

When modifying this module, verify the following invariants:

1. The subject remains machine-scoped and ends with `tool-connection` unless the consumer contract is intentionally versioned.
2. `agent_tool_id` and `tool_type` remain mapped to the corresponding message fields.
3. Publication failures retain the destination topic in their error context.
4. Transport setup remains outside this module.
5. Any acknowledgement or retry implementation defines duplicate-delivery behavior explicitly.
6. Changes are checked against the OpenFrame OSS Library source because this module is implemented in that upstream artifact and run by the client in this repository.

## Summary

Tool Connection Message Publisher is a focused adapter for publishing tool-connection notifications. It builds the subject `machine.<machine_id>.tool-connection`, creates a `ToolConnectionMessage` containing the agent-tool ID and tool type, and sends both through the injected NATS publisher. Its current contract is single-attempt asynchronous delegation with contextual error propagation and no module-local acknowledgement or retry handling.
