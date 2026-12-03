# Tool Connection Message Publisher

The Tool Connection Message Publisher is a small messaging service in the OpenFrame client runtime. It converts a tool connection event into a `ToolConnectionMessage`, derives the machine-scoped NATS subject for that event, and delegates delivery to the shared `NatsMessagePublisher`.

The implementation is supplied by the OpenFrame OSS Library and runs as part of the `openframe-client` service in OpenFrame OSS Tenant. The source file is [tool_connection_message_publisher.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_connection_message_publisher.rs).

## Module Scope

The module has three public entry points or public-facing capabilities:

- `ToolConnectionMessagePublisher`: a cloneable publisher service that owns a `NatsMessagePublisher`.
- `new`: constructs the publisher from an existing NATS publisher dependency.
- `publish`: builds and sends one tool connection message for a machine, agent tool, and tool type.

The module does not establish a NATS connection, persist messages, perform retries, or wait for a broker acknowledgement. Those concerns belong to the injected NATS publisher and the surrounding client services.

## Architectural Position

The publisher is an adapter between tool-connection processing and the client's NATS messaging abstraction. Its input is event information already known by the client. Its output is a publish operation against a machine-specific subject.

```mermaid
flowchart LR
    Processing["Tool Connection Processing"] -->|"machine ID, agent tool ID, tool type"| Publisher["Tool Connection Message Publisher"]
    Publisher -->|"ToolConnectionMessage"| Nats["NATS Message Publisher"]
    Nats -->|"publish operation"| Broker["NATS Broker"]
    Broker -->|"machine-scoped event"| Consumer["Tool Connection Consumer"]
```

The module is part of the `openframe-client-core` service layer in the upstream OpenFrame OSS Library. In this repository, that library is consumed as the `openframe_agent_lib` Cargo artifact, version `v0.0.5`, and is used by the OpenFrame client application.

## Dependencies

### Tool Connection Message

`ToolConnectionMessage` is the payload model imported from the client model layer. The publisher fills its two fields:

| Field | Source | Purpose |
| --- | --- | --- |
| `agent_tool_id` | `publish` argument | Identifies the tool agent associated with the connection event. |
| `tool_type` | `publish` argument | Identifies the kind of connected tool. |

The publisher does not transform, validate, or enrich either value. Any validation requirements therefore need to be enforced by the caller or by the receiving service.

### NATS Message Publisher

`NatsMessagePublisher` is the transport abstraction injected into the module. The publisher calls its asynchronous `publish` method with the derived subject and payload. This keeps subject construction and payload construction local while leaving serialization, connection handling, and transport errors to the shared NATS component.

## Construction

`new` accepts a `NatsMessagePublisher` by value and stores it in the `nats_message_publisher` field. `ToolConnectionMessagePublisher` derives `Clone`, so a constructed instance can be copied into tasks or other client components when the underlying publisher supports cloning.

```rust
let publisher = ToolConnectionMessagePublisher::new(nats_message_publisher);
```

The constructor performs no network operation and has no fallible result. Connectivity is deferred until `publish` invokes the injected transport.

## Publish Contract

The asynchronous `publish` method has the following logical contract:

```text
publish(machine_id, agent_tool_id, tool_type) -> Result<(), anyhow::Error>
```

It performs these operations in order:

1. Builds a subject from `machine_id` using the format `machine.<machine_id>.tool-connection`.
2. Builds a `ToolConnectionMessage` containing `agent_tool_id` and `tool_type`.
3. Passes the subject and message to `NatsMessagePublisher::publish`.
4. Propagates success as `Ok(())`.
5. Adds contextual error text if the delegated publish operation fails.

```mermaid
sequenceDiagram
    participant Caller as Caller
    participant Publisher as Tool Connection Publisher
    participant Nats as NATS Message Publisher
    participant Broker as NATS Broker

    Caller->>Publisher: publish machine ID, agent tool ID, tool type
    Publisher->>Publisher: Build subject
    Publisher->>Publisher: Build ToolConnectionMessage
    Publisher->>Nats: publish subject and message
    Nats->>Broker: Send serialized message
    alt publish succeeds
        Broker-->>Nats: Transport success
        Nats-->>Publisher: Ok
        Publisher-->>Caller: Ok
    else publish fails
        Broker-->>Nats: Transport error
        Nats-->>Publisher: Error
        Publisher-->>Caller: Contextual error
    end
```

## Subject Naming

The private `build_topic_name` helper creates a machine-scoped subject:

```text
machine.<machine_id>.tool-connection
```

For example, a machine identifier of `machine-42` produces:

```text
machine.machine-42.tool-connection
```

The machine identifier is interpolated directly into the subject. The helper does not normalize or escape it, so callers must provide an identifier compatible with the subject naming conventions used by the NATS deployment.

The subject structure provides two useful routing properties:

- **Machine scoping:** consumers can subscribe to events for one machine using its identifier.
- **Event classification:** the `tool-connection` suffix distinguishes this event from other machine-scoped messages.

## Message Construction

The private `build_message` helper creates the payload without changing either input:

```text
ToolConnectionMessage {
    agent_tool_id: agent_tool_id,
    tool_type: tool_type,
}
```

The resulting message describes which agent tool connected and what type of tool it is. Machine identity is carried by the NATS subject rather than duplicated in the payload.

```mermaid
flowchart TD
    Input["Publish arguments"] --> Subject["machine.<machine_id>.tool-connection"]
    Input --> Payload["ToolConnectionMessage"]
    Payload --> AgentTool["agent_tool_id"]
    Payload --> ToolType["tool_type"]
    Subject --> Envelope["NATS publish operation"]
    AgentTool --> Envelope
    ToolType --> Envelope
```

## Error Handling

Transport failures are returned through `anyhow::Result<()>`. The module adds the following context to the delegated error:

```text
Failed to publish tool connection message to topic: <topic>
```

This context includes the exact subject selected for the operation, which helps operators correlate a failure with a machine and event category. The original error remains part of the error chain through `anyhow::Context`.

The current implementation has no local retry or acknowledgement loop. The source contains a TODO indicating that acknowledgement waiting and republishing on failure may be added later. Until then, callers receive the transport result and are responsible for any higher-level recovery policy.

## Data Flow And Ownership

```mermaid
flowchart TD
    MachineId["Machine ID"] --> TopicBuilder["Subject Builder"]
    AgentToolId["Agent Tool ID"] --> MessageBuilder["Message Builder"]
    ToolType["Tool Type"] --> MessageBuilder
    TopicBuilder --> PublishCall["NATS Publish Call"]
    MessageBuilder --> PublishCall
    PublishCall --> Result["Result<(), anyhow::Error>"]
```

The method takes all three strings by value. This gives the publisher ownership of the values while it builds the subject and payload and avoids borrowing them across the asynchronous transport call. The publisher itself borrows its stored NATS dependency through `&self`, allowing the same publisher instance to be reused for multiple events.

## Integration With Tool Connection Processing

The module is adjacent to the broader tool-connection flow represented in the module tree by the Tool Connection Processing Manager and Tool Connection Service:

- A processing component determines that a tool connection event should be handled.
- A tool connection service can provide persistence and retrieval for tool connection state.
- The Tool Connection Message Publisher emits the event notification through NATS.
- Downstream consumers receive the notification on the machine-scoped subject.

Only the publisher's direct behavior is defined in this module. It does not itself read tool connection records, decide when a connection is valid, or manage the lifecycle of a tool process.

```mermaid
flowchart LR
    Manager["Tool Connection Processing Manager"] -->|"connection event"| Publisher["Tool Connection Message Publisher"]
    Manager -->|"connection state operations"| Service["Tool Connection Service"]
    Publisher -->|"machine.<id>.tool-connection"| Nats["NATS Messaging"]
    Service -->|"stored tool connections"| Manager
```

## Operational Characteristics

| Characteristic | Behavior |
| --- | --- |
| Execution model | Asynchronous Rust method. |
| Transport | Delegated to the injected `NatsMessagePublisher`. |
| Subject | `machine.<machine_id>.tool-connection`. |
| Payload | `ToolConnectionMessage` with `agent_tool_id` and `tool_type`. |
| Persistence | None in this module. |
| Retry | None in the current implementation. |
| Acknowledgement | Not currently awaited by this module. |
| Error reporting | Returns the underlying error with topic-specific context. |
| Thread or task reuse | Supported through the derived `Clone` implementation, subject to dependency clone behavior. |

## Failure Scenarios

### NATS Transport Failure

If the injected NATS publisher cannot send the message, `publish` returns an error enriched with the target subject. The caller can log or handle the error using the returned `anyhow::Result`.

### Invalid Subject Input

Because the machine identifier is inserted directly into the subject, malformed or unexpected subject characters may result in routing failures or unintended subject names. Subject validation is outside the current module.

### Consumer Unavailability

The module does not inspect whether a consumer is subscribed. Successful delegation to the NATS transport should be treated as a publish result, not as confirmation that a downstream consumer processed the message.

### Duplicate Delivery During Recovery

There is no local deduplication or retry implementation. If a future retry policy is added, downstream consumers should define whether repeated tool connection messages are safe and how duplicates are identified.

## Extension Points

Potential changes should preserve the separation between event preparation and transport:

- Add acknowledgement handling in the publisher or in the shared NATS abstraction.
- Add bounded retry and backoff at a layer that understands delivery guarantees.
- Validate machine identifiers before subject construction.
- Extend `ToolConnectionMessage` only when all producers and consumers agree on the wire contract.
- Add structured observability around subject, publish latency, and failure classification without exposing sensitive credentials.

Any retry or acknowledgement enhancement should explicitly document its delivery semantics, because the current method provides a one-shot asynchronous publish contract.

## Source And Version Context

The implementation documented here is from the OpenFrame OSS Library source file at commit `7a569d782b661df3a80986fb78063b66ec1c244b`. OpenFrame OSS Tenant consumes the related `openframe_agent_lib` artifact at version `v0.0.5`. The module therefore documents library behavior as run by the tenant's OpenFrame client rather than a standalone tenant-local implementation.
