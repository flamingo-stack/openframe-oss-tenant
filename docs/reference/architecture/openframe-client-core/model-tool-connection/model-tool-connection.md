# Model Tool Connection

The Model Tool Connection module defines the persisted association between an OpenFrame client and one of its tool agents. It is a small Rust data model supplied by the OpenFrame OSS Library and consumed at runtime by the OpenFrame client. The model records the identifiers needed to correlate a tool agent with the client-side tool installation and whether that connection has been published.

The implementation is provided by the `openframe_agent_lib` artifact from the OpenFrame OSS Library at version `v0.0.5`. The source of truth is [`tool_connection.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_connection.rs).

## Purpose And Scope

Model Tool Connection is a transport and persistence model, not a service. It does not establish a network connection, perform registration, publish messages, or manage the lifecycle of a tool. Those responsibilities belong to the surrounding OpenFrame client services.

The model provides a stable, serializable representation for:

- Identifying the remote tool agent with `tool_agent_id`.
- Identifying the locally known tool with `agent_tool_id`.
- Tracking whether the association has been published with `published`.

The module contains one public type:

| Type | Role |
| --- | --- |
| `ToolConnection` | Represents the relationship between a tool agent and a client-side tool, together with its publication state. |

## Architectural Position

The model sits in the OpenFrame client’s model layer. It is used by client-side connection processing and publication components represented in the module tree by the Tool Connection Processing Manager, Tool Connection Message Publisher, and Tool Connection Service. The available component listing establishes these neighboring responsibilities, while the model itself remains deliberately passive.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> Processing["Tool Connection Processing Manager"]
    Processing --> Model["Tool Connection"]
    Model --> Persistence["Tool Connection Service"]
    Model --> Publisher["Tool Connection Message Publisher"]
    Publisher --> Transport["Client Messaging Transport"]
```

The model is supplied by a library rather than implemented directly in this tenant repository. At runtime, the client assembles the library model with service implementations and messaging infrastructure.

## Data Structure

The complete structure is:

```rust
pub struct ToolConnection {
    pub tool_agent_id: String,
    pub agent_tool_id: String,
    pub published: bool,
}
```

### `tool_agent_id`

`tool_agent_id` is a public string identifier for the tool agent associated with the connection. The type does not impose a format, validation rule, or optionality constraint. An empty value is therefore representable at the type level, although validation of identifiers, if required, must occur in a consuming service.

### `agent_tool_id`

`agent_tool_id` is a public string identifier for the corresponding tool known by the OpenFrame client. Like `tool_agent_id`, it is an opaque string at this layer. The model does not resolve the identifier or inspect the associated installation.

### `published`

`published` records whether the connection has been published to the surrounding system. It is a boolean state marker rather than an operation. Changing the value does not itself emit a message or update external state; a consuming service must perform those actions.

## Serialization Contract

`ToolConnection` derives `Serialize` and `Deserialize` from Serde. Consequently, the model can be encoded into and decoded from the serialization formats configured by the consuming client components. The field names exposed by the Rust structure are:

```json
{
  "tool_agent_id": "agent-example",
  "agent_tool_id": "tool-example",
  "published": false
}
```

The example illustrates the field shape only. The source does not define a custom serialization format, aliases, default field names, or validation behavior.

Serialization is important at the boundaries where the client persists connection state or exchanges connection messages. The model itself does not choose the storage medium or message subject.

```mermaid
sequenceDiagram
    participant Processor as Tool Connection Processor
    participant Model as Tool Connection
    participant Store as Connection Store
    participant Publisher as Connection Publisher

    Processor->>Model: Construct or update association
    Processor->>Store: Save serialized model
    Store-->>Processor: Persisted state
    Processor->>Publisher: Provide connection state
    Publisher->>Model: Serialize for publication
```

## Trait Behavior

The type derives the following traits:

| Trait | Implication |
| --- | --- |
| `Debug` | Supports diagnostic formatting. |
| `Clone` | Allows an independent copy of a connection value. |
| `Serialize` | Supports Serde serialization. |
| `Deserialize` | Supports Serde deserialization. |
| `PartialEq` | Supports equality comparisons. |
| `Eq` | Confirms equality is an equivalence relation for this type. |
| `Default` | Provides a default value for all fields. |

Because all fields are public, callers can construct and update the model directly. The derived `Default` implementation uses the Rust defaults for its fields:

```rust
let connection = ToolConnection::default();
```

The resulting value has empty strings for both identifiers and `false` for `published`. This is a type-level convenience and should not be interpreted as a valid, publishable connection without any additional consumer-side checks.

## Connection Lifecycle

The model can represent the state transitions used by surrounding client services, but it does not enforce those transitions. A typical lifecycle is:

```mermaid
stateDiagram-v2
    [*] --> Discovered
    Discovered --> Stored: Associate identifiers
    Stored --> PendingPublication: Not published
    PendingPublication --> Published: Publisher succeeds
    Published --> Stored: Persist updated state
    Stored --> Removed: Connection deleted
    Removed --> [*]
```

The states in this diagram describe how consumers may use the `published` flag and the two identifiers. They are not Rust enum variants and are not enforced by `ToolConnection`.

## Component Interaction

The module tree identifies three directly related client responsibilities:

1. **Tool Connection Processing Manager** receives or coordinates connection work and can create a `ToolConnection` value.
2. **Tool Connection Service** provides collection and persistence operations around connection records, including saving records and deleting records by tool-agent identifier.
3. **Tool Connection Message Publisher** publishes connection information to the wider OpenFrame system.

Their conceptual interaction is:

```mermaid
flowchart TD
    Input["Tool Connection Event"] --> Manager["Tool Connection Processing Manager"]
    Manager --> Build["Build Tool Connection"]
    Build --> Record["Tool Connection"]
    Record --> Service["Tool Connection Service"]
    Service --> Saved["Saved Connection State"]
    Record --> Publish["Tool Connection Message Publisher"]
    Publish --> Message["Published Connection Message"]
```

The model is the shared data shape between these responsibilities. It does not define the event source, persistence implementation, retry policy, message subject, or delivery guarantees.

## Data Flow

A connection-related flow can be understood as three stages:

1. A client component identifies a tool agent and its associated tool.
2. The identifiers are represented by `ToolConnection` and optionally persisted.
3. A publisher serializes the value when the connection must be reported externally, using the publication marker to support surrounding state management.

```mermaid
flowchart LR
    AgentEvent["Agent Or Tool Event"] --> Identifiers["tool_agent_id + agent_tool_id"]
    Identifiers --> Connection["ToolConnection"]
    Connection --> Store["Tool Connection Service"]
    Connection --> Outbound["Serialized Connection Payload"]
    Outbound --> System["OpenFrame Client Messaging Path"]
```

The source file does not specify whether persistence is synchronous or asynchronous, nor does it define how publication failures affect the `published` field. Those behaviors belong to the consuming services.

## Usage Considerations

### Identifier Integrity

The model stores identifiers as unrestricted strings. Consumers should validate that both identifiers are present and correspond to the intended tool and agent before persisting or publishing a record.

### Publication State

The `published` flag is a snapshot of publication state. Consumers should update it only as part of their own successful state-management workflow. Constructing a value with `published: true` does not prove that a message was delivered.

### Equality And Deduplication

Because `ToolConnection` implements `PartialEq` and `Eq`, consumers can compare complete records. Equality includes both identifiers and the publication flag. Two records with identical identifiers but different publication states are not equal.

### Defaults

`ToolConnection::default()` is useful when a caller needs an initialized value, but its empty identifiers are not meaningful connection identities. Code that accepts default values should apply domain validation before treating them as usable records.

### Ownership And Mutation

The fields are owned `String` values, so a connection owns its identifier data and does not borrow from the caller. The fields are public, allowing direct mutation; callers that require invariants must enforce them at their service boundary.

## Error And Validation Boundaries

The source file defines no custom errors and performs no validation. It cannot report:

- Missing or malformed identifiers.
- Duplicate connections.
- Unknown tools or agents.
- Serialization failures.
- Persistence failures.
- Publication or delivery failures.

These concerns should be handled by the related processing, persistence, and publishing components. Keeping them outside the model allows the same data type to be used across storage and messaging boundaries without coupling it to a particular transport or database.

## Dependencies And Runtime Context

The implementation depends directly on Serde’s `Serialize` and `Deserialize` traits. It is part of the OpenFrame OSS Library’s OpenFrame client artifact and is consumed by the client runtime assembled in this repository’s ecosystem.

At the repository level, the tenant publishes the `openframe-client` Maven service artifact at version `1.0.0-SNAPSHOT` and consumes the OpenFrame OSS Library’s `openframe-client-core` functionality at version `7.0.11` for the client-side library integration. The Rust model source is identified in the supplied component metadata as part of the `openframe_agent_lib` artifact at version `v0.0.5`.

```mermaid
flowchart TD
    Serde["Serde Serialization Traits"] --> Library["OpenFrame OSS Library"]
    Library --> AgentLib["openframe_agent_lib"]
    AgentLib --> Model["Tool Connection"]
    Model --> Client["OpenFrame Client Runtime"]
    Client --> Tenant["OpenFrame OSS Tenant Deployment"]
```

## Testing And Verification Guidance

Tests for consumers of Model Tool Connection should focus on the boundaries around this passive data type:

- Confirm that valid identifiers round-trip through the configured serializer.
- Confirm that the default value contains empty identifiers and an unset publication flag.
- Confirm equality behavior when either identifier or the publication flag changes.
- Confirm that connection-processing logic persists the expected identifiers.
- Confirm that publication logic does not mark a connection as published before its own success criteria are met.
- Confirm that deletion by tool-agent identifier removes the intended records without affecting unrelated connections.

The supplied source does not include module-specific test functions, so these behaviors should be verified in the consuming client services and integration tests.

## Summary

Model Tool Connection is the canonical three-field value object for associating a tool agent with a client-side tool and recording publication state. Its responsibilities are intentionally limited to data representation, Serde compatibility, comparison, cloning, debugging, and default construction. Processing, persistence, validation, messaging, retries, and lifecycle decisions remain with the surrounding OpenFrame client components.
