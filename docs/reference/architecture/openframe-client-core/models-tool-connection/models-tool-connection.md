# Models Tool Connection

The Models Tool Connection module defines the persisted and serialized relationship between an OpenFrame client tool agent and the corresponding tool installed or managed by that client. It is a small Rust data model used by the OpenFrame client core to represent connection state and whether that relationship has been published.

The implementation is provided by the OpenFrame OSS Library `openframe_agent_lib` artifact and is consumed at runtime by this repository's OpenFrame client. The source definition is available in [`tool_connection.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_connection.rs).

## Purpose And Scope

The Models Tool Connection module provides one responsibility: a stable, transport-friendly value object for a tool connection.

It records:

- `tool_agent_id`: the identifier of the tool agent associated with the connection.
- `agent_tool_id`: the identifier of the tool from the agent's perspective.
- `published`: whether the connection has been published to the surrounding system.

The module does not establish a network connection, publish messages, persist records, or manage a tool process. Those behaviors belong to the client services and publishers that use this model.

## Source Definition

The model is a Rust structure with serialization, deserialization, equality, cloning, debugging, and default-value support.

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize, PartialEq, Eq, Default)]
pub struct ToolConnection {
    pub tool_agent_id: String,
    pub agent_tool_id: String,
    pub published: bool,
}
```

The structure contains no private fields, constructors, methods, validation routines, or custom serialization logic. Callers can therefore construct and update values directly, subject to the semantic expectations of the services that consume them.

## Architecture Overview

The module sits in the model layer of the OpenFrame client core. Tool-connection services create or retrieve `ToolConnection` values, processing components determine when a new or changed connection should be handled, and the message publisher delivers the resulting state to the wider OpenFrame system.

```mermaid
flowchart LR
    ClientCore["OpenFrame Client Core"] --> Model["ToolConnection Model"]
    Model --> ConnectionService["Tool Connection Service"]
    Model --> Processing["Tool Connection Processing Manager"]
    Processing --> Publisher["Tool Connection Message Publisher"]
    Publisher --> Messaging["Client Messaging Infrastructure"]
    Model --> Storage["Client Tool State"]
```

The model is intentionally independent of these runtime components. This keeps the data contract reusable across storage, processing, and message-publishing boundaries.

## Component Relationships

The module is part of the `models` area of `openframe-client-core` and is related to the following areas in the supplied module tree:

- **Tool Connection Service**: owns operations for retrieving all connections, saving a connection, and deleting connections by tool-agent identifier.
- **Tool Connection Processing Manager**: coordinates processing of existing and newly detected tools. Its `run` and `run_new_tool` operations are natural consumers of connection state.
- **Tool Connection Message Publisher**: publishes connection messages after the client has determined that connection state should be reported.
- **Tool API Client**: supplies the client-side API boundary for retrieving tool assets; that information can participate in the broader tool lifecycle around a connection.
- **Installed Tools Service**: maintains installed-tool records that can be correlated with a tool connection.
- **Tool Connection Message**: provides the message-level envelope or transport model associated with connection publication. The `ToolConnection` value is the connection-state model itself.

These relationships describe the module's position in the client architecture. The supplied source file defines only `ToolConnection`; implementation details of the surrounding services belong to their respective modules.

## Data Model

### Fields

| Field | Rust Type | Meaning | Serialization Role |
|---|---|---|---|
| `tool_agent_id` | `String` | Identifier of the tool agent | Serialized as a required string field |
| `agent_tool_id` | `String` | Identifier of the tool associated with the agent | Serialized as a required string field |
| `published` | `bool` | Publication-state flag for the connection | Serialized as a boolean field |

Both identifiers are represented as owned strings. The model does not impose a format, length, namespace, or relationship between the two identifiers. Such constraints, if required, must be enforced by the caller or by a higher-level service.

### State Semantics

A `ToolConnection` value represents a relationship rather than an operation. Its state can be understood as follows:

1. A tool agent is identified by `tool_agent_id`.
2. A tool belonging to or recognized by that agent is identified by `agent_tool_id`.
3. `published` records whether the connection has been reported through the relevant publication path.

The model does not record timestamps, publication attempts, error details, endpoint information, or connection health. It should not be treated as a complete operational status record.

## Serialization And Runtime Behavior

`ToolConnection` derives `Serialize` and `Deserialize` from Serde. This enables the same structure to cross common client boundaries such as configuration or state files, internal message payloads, and service interfaces that use Serde-compatible formats.

The source does not specify field renaming or a custom representation. Consumers should therefore use the Rust field names as the canonical serialized names unless an enclosing type or serializer applies additional configuration.

The `Clone` derive allows a value to be copied when a service needs to retain or pass connection state across processing steps. `Debug` supports diagnostic logging, while `PartialEq` and `Eq` support exact state comparisons. These comparison traits compare all three fields, including the publication flag.

## Default Value

The `Default` derive creates the following logical value:

```rust
ToolConnection {
    tool_agent_id: String::new(),
    agent_tool_id: String::new(),
    published: false,
}
```

A default value is structurally valid Rust, but empty identifiers are not meaningful connection identities. Callers should populate both identifiers before treating a default-constructed value as a real connection. The source does not provide validation that rejects empty identifiers.

## Connection Processing Flow

The following flow shows how the model can participate in the client tool-connection lifecycle represented by the surrounding module names.

```mermaid
flowchart TD
    Detect["Detect Tool Agent Or Tool"] --> Build["Build ToolConnection"]
    Build --> Load["Load Existing Connection State"]
    Load --> Compare{"Connection Changed?"}
    Compare -->|"No"| Keep["Keep Existing State"]
    Compare -->|"Yes"| Save["Save Connection"]
    Save --> PublishState{"Should Publish?"}
    PublishState -->|"Yes"| Publish["Publish Tool Connection Message"]
    PublishState -->|"No"| Retain["Retain Unpublished State"]
    Publish --> Mark["Represent Published State"]
    Keep --> Complete["Processing Complete"]
    Retain --> Complete
    Mark --> Complete
```

This diagram describes an architectural flow, not a claim that the model itself performs comparison, persistence, or publication. `ToolConnection` is the data passed between those responsibilities.

## Publication-State Flow

The `published` flag gives higher-level code a compact way to distinguish a connection that has already been reported from one that still needs publication. A typical state transition is:

```mermaid
stateDiagram-v2
    [*] --> Unpublished
    Unpublished --> Published: Connection message accepted
    Published --> Unpublished: Connection requires republishing
    Published --> [*]
    Unpublished --> [*]
```

The source model does not expose transition methods. Any transition must be implemented by replacing or mutating the public field in a service-level workflow.

## Invariants And Validation Boundaries

The structure itself guarantees only Rust-level type correctness. It does not guarantee the following conditions:

- `tool_agent_id` is non-empty.
- `agent_tool_id` is non-empty.
- The identifiers refer to existing entities.
- The identifiers belong to the same tenant or client.
- `published` accurately reflects delivery to a remote consumer.
- A connection is unique within a collection.

Those conditions should be established at the boundaries that create, load, compare, persist, or publish the model. Keeping validation outside the model is consistent with the supplied implementation, which contains no custom constructor or validation method.

## Error Handling

The source file defines no error type and no fallible operation. Serialization failures, malformed input, missing records, duplicate connections, and publication failures must therefore be handled by the surrounding caller or transport layer.

A deserializer may reject malformed input before producing a `ToolConnection`, while successfully deserialized values may still contain empty or semantically invalid identifiers. Runtime consumers should distinguish parsing validity from domain validity.

## Usage Guidance

### Constructing A Connection

Populate both identifiers at the point where the relationship is known, and set `published` according to the publication workflow.

```rust
let connection = ToolConnection {
    tool_agent_id: tool_agent_id.to_owned(),
    agent_tool_id: agent_tool_id.to_owned(),
    published: false,
};
```

### Comparing Connection State

Because equality includes every field, a publication-state change makes two otherwise identical connections unequal.

```rust
let identity_changed = previous.tool_agent_id != current.tool_agent_id
    || previous.agent_tool_id != current.agent_tool_id;
let publication_changed = previous.published != current.published;
```

If a caller needs identity-only comparison, it should compare the two identifier fields explicitly rather than relying on derived equality.

### Updating Publication State

Publication state should be updated only after the surrounding publisher has established the appropriate success condition. The model has no built-in acknowledgement or retry semantics.

```rust
connection.published = true;
```

The exact success condition is defined by the publisher and delivery workflow, not by this data structure.

## Testing Considerations

Tests for consumers of this module should cover:

- Serialization and deserialization of populated identifiers.
- Preservation of the `published` flag across serialization.
- Equality when identifiers match and when either identifier differs.
- Equality when only `published` differs.
- Default construction and the resulting empty identifiers and `false` publication flag.
- Consumer behavior for empty identifiers, because the model does not reject them.
- Re-publication or retry behavior in the surrounding service when publication does not complete.

The model's derived traits make it suitable for focused value-based tests without requiring network, filesystem, or process fixtures.

## Operational Boundaries

The Models Tool Connection module does not own:

- Tool installation or uninstallation.
- Tool process startup, shutdown, or restart.
- Tool-agent authentication.
- Network transport or NATS connection management.
- Persistence implementation.
- Message delivery acknowledgement.
- Tenant authorization.

Those concerns must remain in the corresponding client service, infrastructure, or message modules. Keeping these boundaries clear prevents a plain data model from becoming an implicit service layer.

## Summary

Models Tool Connection is a minimal, serializable Rust data contract for associating a tool agent with an agent tool and tracking whether that association has been published. Its public fields and derived traits make it easy to move through the OpenFrame client core, while the absence of validation and side effects leaves lifecycle, persistence, and delivery decisions to higher-level components.
