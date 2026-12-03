# Model Tool Connection Message

The Model Tool Connection Message module defines the wire-level message used by the OpenFrame client to describe a tool connection. It is a small Rust data-transfer model with two required string fields: the tool's type and its agent-specific identifier.

The model is implemented in the OpenFrame OSS Library and is consumed at runtime by this repository's OpenFrame client. Its source is the `openframe_agent_lib` artifact at [tool_connection_message.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_connection_message.rs).

## Purpose

The Model Tool Connection Message provides a stable serialization boundary between client-side tool-connection processing and the service or messaging infrastructure that receives the message. It carries enough information to identify the connected tool without embedding connection-management behavior in the model itself.

The module is intentionally limited in scope:

- It defines one public data structure, `ToolConnectionMessage`.
- It supports serialization and deserialization through Serde.
- It uses camelCase field names on the wire.
- It does not validate identifiers, open connections, publish messages, or persist state.

## Component Overview

The module contains the following component:

| Component | Kind | Responsibility |
| --- | --- | --- |
| `ToolConnectionMessage` | Rust struct | Represents a tool connection event or payload with a tool type and agent tool identifier. |

The structure is declared with both `Serialize` and `Deserialize`, allowing it to be used for outbound payloads and inbound payload interpretation. The `Debug` implementation supports diagnostic logging and test inspection.

## Data Model

`ToolConnectionMessage` contains two required public fields:

| Field | Rust Type | Serialized Name | Meaning |
| --- | --- | --- | --- |
| `tool_type` | `String` | `toolType` | The category or type of tool associated with the connection. |
| `agent_tool_id` | `String` | `agentToolId` | The identifier assigned to the tool by the agent or client installation. |

Both fields are owned strings. The model therefore owns its payload values after construction and does not borrow data from the caller.

### Rust Definition

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct ToolConnectionMessage {
    pub tool_type: String,
    pub agent_tool_id: String,
}
```

The `rename_all = "camelCase"` attribute changes the external representation without changing Rust naming conventions. Consumers should therefore use `toolType` and `agentToolId` in serialized JSON or equivalent Serde-supported formats.

## Serialization Contract

A representative serialized payload has this shape:

```json
{
  "toolType": "example-tool",
  "agentToolId": "agent-tool-123"
}
```

The example illustrates the field names and structure defined by the model. The module does not prescribe particular values, formats, prefixes, or allowed enumerations for either string.

Deserialization expects the corresponding camelCase names. Because the fields are non-optional, a payload that omits either required property cannot be fully deserialized into `ToolConnectionMessage` without additional Serde configuration outside this module.

## Architecture

The model sits between tool-connection orchestration and transport or service boundaries. The surrounding processing components are responsible for deciding when a message is needed, populating its values, and publishing it. The model only defines the shared payload contract.

```mermaid
flowchart LR
    ToolState["Tool Connection State"] --> Processing["Tool Connection Processing"]
    Processing --> Model["ToolConnectionMessage"]
    Model --> Serialization["Serde Serialization"]
    Serialization --> Transport["Client Transport or Message Bus"]
    Transport --> Consumer["OpenFrame Service Consumer"]
```

In the OpenFrame client module tree, the model is adjacent to the broader tool-connection domain, including the tool connection model, the tool connection service, the tool connection processing manager, and the tool connection message publisher. Those components provide the operational context; `ToolConnectionMessage` remains the data contract used at the message boundary.

## Data Flow

A typical outbound flow is:

1. Tool-connection processing identifies a tool and its agent-specific identifier.
2. The processing layer constructs `ToolConnectionMessage` with owned strings.
3. A publisher or transport adapter serializes the structure.
4. Serde emits camelCase properties, specifically `toolType` and `agentToolId`.
5. The resulting payload is sent to the configured OpenFrame transport.
6. A receiving service deserializes the payload into an equivalent contract or maps it into its own domain model.

```mermaid
sequenceDiagram
    participant Processor as Tool Connection Processing
    participant Message as ToolConnectionMessage
    participant Serde as Serde
    participant Transport as Client Transport
    participant Service as OpenFrame Service
    Processor->>Message: Construct with tool type and agent tool ID
    Processor->>Serde: Request serialization
    Serde-->>Transport: Emit toolType and agentToolId
    Transport->>Service: Deliver connection payload
    Service->>Serde: Deserialize payload
    Serde-->>Service: Provide connection message values
```

## Component Interactions

The model has no methods listed beyond the behavior derived from its traits. Its interactions are consequently determined by callers and integration components:

- **Tool-connection processing** supplies the semantic values.
- **The message publisher** determines the delivery mechanism and publishing policy.
- **Serde** performs the representation conversion.
- **Transport infrastructure** carries the serialized payload.
- **Receiving services** interpret the tool type and agent tool identifier.

```mermaid
flowchart TD
    Manager["Tool Connection Processing Manager"] --> Publisher["Tool Connection Message Publisher"]
    Publisher --> Contract["ToolConnectionMessage"]
    Contract --> Serializer["Serde Serializer"]
    Serializer --> MessageBus["Message Transport"]
    MessageBus --> Receiver["Receiving Service"]
```

The model does not own retries, deduplication, connection state, authentication, or delivery acknowledgements. Those concerns belong to the publisher, transport, or service layers surrounding the model.

## Lifecycle

The message lifecycle is a short transformation from domain information to wire data:

```mermaid
stateDiagram-v2
    [*] --> ValuesAvailable
    ValuesAvailable --> Constructed: Create message
    Constructed --> Serialized: Serialize with Serde
    Serialized --> Delivered: Send through transport
    Delivered --> Consumed: Receiver deserializes
    Consumed --> [*]
```

The structure itself is ephemeral. It does not expose persistence operations or maintain a lifecycle state after serialization. Any retry or replay behavior must be implemented by the message publisher or a result and delivery subsystem.

## Boundaries and Invariants

The module establishes the following contract-level invariants:

- A message has exactly two declared fields.
- Both fields are required and represented as strings.
- Rust field names use snake case.
- External field names use camel case.
- The payload can be serialized and deserialized through Serde.
- The model does not enforce business validation for field contents.

The following behaviors are deliberately outside the module's responsibility:

- Verifying that `tool_type` is a recognized tool.
- Verifying that `agent_tool_id` belongs to the current agent.
- Resolving a tool record or installed asset.
- Establishing or closing a connection.
- Selecting a NATS subject, HTTP route, or other transport destination.
- Handling delivery failure or acknowledgement state.

## Error Considerations

Because the model consists of required strings, construction errors are primarily determined by the caller's input and any validation performed before construction. Deserialization can fail when required fields are absent, when the payload is malformed, or when the external representation cannot be converted to the expected string values.

Serialization of the structure itself is straightforward because both fields are directly serializable strings. Transport failures, authentication failures, and downstream validation failures occur outside this module and should be handled by the relevant publisher or service boundary.

## Testing Guidance

Tests for this module should focus on the serialization contract and structural behavior:

- Construct a message with representative values.
- Serialize it and verify the output uses `toolType` and `agentToolId`.
- Deserialize a valid camelCase payload and verify both Rust fields.
- Confirm that missing required properties are rejected by the deserializer.
- Confirm that values containing ordinary identifier characters round-trip unchanged.

Tests should not attribute transport, persistence, or connection-management behavior to this model. Those behaviors require tests in the corresponding publisher, processing manager, or service components.

## Operational Considerations

The model carries identifiers that may be used to associate a tool connection with an agent installation. Callers should avoid logging complete payloads at an overly broad log level if identifiers are considered sensitive in the deployment environment. The structure itself performs no redaction or access control.

Compatibility depends on preserving the two serialized property names. Renaming either field or changing the Serde naming policy can break consumers even if the Rust API remains compilable. Changes to the payload should therefore be coordinated with the publishers and receiving services that use the `openframe_agent_lib` contract.

## Dependency Context

This module is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and is used by the OpenFrame client runtime. The tenant repository consumes the corresponding OpenFrame client library at the pinned library version recorded by the repository's dependency metadata. The source implementation documented here is external to this repository, so the source link above points to the library repository rather than to a tenant-repository path.

## Summary

Model Tool Connection Message is a deliberately small, transport-ready contract. `ToolConnectionMessage` identifies a tool by its type and agent tool ID, serializes those values as `toolType` and `agentToolId`, and leaves processing, publication, validation, and delivery concerns to the surrounding OpenFrame client services.
