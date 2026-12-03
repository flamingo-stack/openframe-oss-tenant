# Models Tool Connection Message

The Models Tool Connection Message module defines the wire-format payload used to describe a tool connection associated with an OpenFrame client agent. It is a small Rust data model with two required string fields: the tool classification and the agent-specific tool identifier.

The implementation is provided by the OpenFrame OSS Library and runs as part of this repository's OpenFrame client. The model is serialized and deserialized with Serde using camelCase field names, making it suitable for JSON messages exchanged between the client and the surrounding OpenFrame services.

## Purpose And Scope

The Models Tool Connection Message module provides a stable contract for messages that identify a connected tool. It is responsible for:

- Representing the tool type in `toolType`.
- Representing the agent-local or agent-associated tool identifier in `agentToolId`.
- Converting between the Rust representation and serialized payloads through Serde.
- Preserving debuggability through the derived `Debug` implementation.

The module does not contain connection management, persistence, transport, validation, retry behavior, or lifecycle orchestration. Those concerns belong to the surrounding client services, including the tool connection message publisher, tool connection processing manager, and tool connection service listed in the module tree.

## Source And Ownership

The definition is located in the OpenFrame OSS Library rather than in this repository's local source tree:

- Source file: [tool_connection_message.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_connection_message.rs)
- Consuming client: `openframe-client`
- Consumed artifact: `openframe_agent_lib` version `0.0.5`
- Rust type: `ToolConnectionMessage`

This repository assembles and runs the client component; changes to the model itself should therefore be coordinated with the OpenFrame OSS Library contract.

## Architecture Overview

The model sits at the boundary between tool-connection lifecycle logic and message transport. Producers construct a `ToolConnectionMessage`, Serde encodes it for transport, and a receiving component can decode the same camelCase payload back into the Rust type.

```mermaid
flowchart LR
    ProcessingManager["Tool Connection Processing Manager"] -->|"Builds connection event"| MessageModel["Tool Connection Message"]
    ToolService["Tool Connection Service"] -->|"Provides connection context"| ProcessingManager
    MessageModel -->|"Serde JSON camelCase"| Publisher["Tool Connection Message Publisher"]
    Publisher -->|"Transport handled by client messaging"| ClientBoundary["OpenFrame Client Boundary"]
```

The diagram describes the module's architectural position, not additional behavior implemented by the model. The supplied source defines only the data structure and serialization traits.

## Data Model

`ToolConnectionMessage` is a public Rust struct with two public fields:

| Rust field | Serialized field | Type | Meaning |
|---|---|---|---|
| `tool_type` | `toolType` | `String` | The type or classification of the connected tool. |
| `agent_tool_id` | `agentToolId` | `String` | The identifier used to associate the tool with the client agent. |

Both fields are required by the struct definition. Because they are `String` values rather than optional values, callers must provide a value for each field when constructing the model. The source does not define field-level validation or constrain the accepted text values.

## Serialization Contract

The type derives `Serialize` and `Deserialize` and applies `#[serde(rename_all = "camelCase")]` at the struct level. Consequently, the Rust snake_case names are exposed as camelCase names in serialized data.

A representative JSON shape is:

```json
{
  "toolType": "example-tool",
  "agentToolId": "agent-tool-123"
}
```

The example illustrates the field names and value types defined by the source. The implementation does not prescribe a particular tool-type vocabulary or identifier format.

### Serialization Behavior

```mermaid
sequenceDiagram
    participant Producer as Tool Connection Producer
    participant Model as Tool Connection Message
    participant Serde as Serde Serializer
    participant Transport as Message Transport
    Producer->>Model: Populate toolType and agentToolId values
    Model->>Serde: Serialize the Rust struct
    Serde->>Transport: Emit camelCase payload
    Transport->>Serde: Receive payload at a consumer
    Serde->>Model: Deserialize into ToolConnectionMessage
```

The model is transport-neutral. It does not choose a broker, subject, endpoint, acknowledgement policy, or retry strategy. Those decisions are made by the client components that publish or consume the message.

## Component Responsibilities

### Tool Connection Message

`ToolConnectionMessage` is the contract object. Its responsibilities are limited to:

- Holding the tool type.
- Holding the agent tool identifier.
- Supporting structured debug output.
- Supporting Serde serialization and deserialization.

### Tool Connection Message Publisher

The module tree identifies `ToolConnectionMessagePublisher` and its `publish` operation as the surrounding publishing component. That component is the appropriate place to document transport setup, message subjects, delivery behavior, and error handling. The supplied model source does not establish those details.

### Tool Connection Processing Manager

The module tree identifies `ToolConnectionProcessingManager`, including `run` and `run_new_tool`. This component is the likely orchestration boundary for processing newly discovered or changed tool connections. The model supplies the payload shape used at that boundary but does not itself perform processing.

### Tool Connection Service

The module tree identifies `ToolConnectionService` with operations for reading, saving, and deleting tool connections. That service represents connection state management around the message contract. The message model should be treated as a transport or event representation, not as a persistence model, because no persistence annotations or storage methods appear in the supplied source.

## Data Flow

A typical data flow through the surrounding client is:

1. Tool-connection processing identifies a tool and its agent-associated identifier.
2. A producer populates `tool_type` and `agent_tool_id`.
3. Serde maps those fields to `toolType` and `agentToolId`.
4. The publisher sends the resulting payload through the client's configured messaging boundary.
5. A consumer deserializes the payload into a compatible model.

```mermaid
flowchart TD
    Discovery["Tool Connection Discovery"] --> State["Tool Connection State"]
    State --> Build["Construct Tool Connection Message"]
    Build --> Encode["Serialize With Serde"]
    Encode --> Payload["camelCase JSON Payload"]
    Payload --> Publish["Publish Through Client Boundary"]
    Publish --> Consume["Consumer Deserializes Message"]
```

Only the construction and serialization contract are directly defined by the supplied source. Discovery, state management, publication, and consumption are surrounding responsibilities represented by the broader module tree.

## Invariants And Limitations

The source establishes the following invariants:

- Both `tool_type` and `agent_tool_id` exist on every successfully constructed value.
- Both fields are UTF-8 Rust strings.
- Serialized field names use camelCase.
- The type can be serialized and deserialized by Serde.

The source does not establish the following rules:

- Whether either string may be empty.
- Whether tool types come from a fixed enumeration.
- Whether identifiers are globally unique.
- Whether the message represents creation, update, deletion, or a heartbeat.
- Which transport subject or endpoint carries the message.
- Whether messages require acknowledgements, deduplication, or ordering.

Consumers should apply any additional validation required by their protocol or business workflow rather than assuming it is enforced by this model.

## Compatibility Considerations

Because the serialized names are part of the wire contract, changing `toolType` or `agentToolId` would be a compatibility-sensitive change. Adding or removing fields, changing a field's type, or changing optionality can also affect producers and consumers.

When evolving the model:

- Preserve the existing camelCase names unless all consumers are migrated together.
- Coordinate changes with the OpenFrame OSS Library version consumed by the client.
- Verify both serialization and deserialization paths.
- Check the surrounding publisher and processing components for assumptions about message semantics.
- Add or update contract tests at the transport boundary when the message shape changes.

## Testing Guidance

Tests for this module should focus on contract behavior rather than transport implementation:

- Serialize a populated value and verify `toolType` and `agentToolId` appear with the expected camelCase names.
- Deserialize a representative camelCase payload and verify both Rust fields are populated.
- Verify that missing required fields are rejected during deserialization, unless the model is intentionally changed to provide defaults or optional values.
- Verify round-trip behavior for representative identifiers and tool types.

The supplied source does not include test components, so transport-level and integration-level behavior should be documented with the publisher or processing components when those implementations are inspected.

## Summary

Models Tool Connection Message is the compact data contract for identifying a tool connection in the OpenFrame client. Its only defined behavior is Serde-backed representation of `toolType` and `agentToolId`; connection discovery, storage, publication, delivery, and processing remain outside the model and belong to the surrounding client services.
