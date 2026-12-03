# Models Tool Connection

The Models Tool Connection module defines the persisted and transported relationship between an OpenFrame client tool agent and the corresponding locally managed tool. It is a small Rust data model used by the OpenFrame Client runtime to identify a tool, associate it with its tool agent, and record whether the connection has been published.

The implementation is supplied by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is consumed by this repository's OpenFrame Client applications. The dependency is pinned to version `7.0.11` in the tenant ecosystem.

## Purpose and Scope

The Models Tool Connection module provides one contract:

- `ToolConnection` — a serializable, cloneable, comparable record containing tool-agent identity, local tool identity, and publication state.

The module does not perform network calls, persistence, validation, installation, or lifecycle orchestration. Those responsibilities belong to the surrounding client services, including tool-connection processing, message publishing, and tool-connection storage services.

## Source and Ownership

The model is defined in the OpenFrame OSS Library rather than in this repository:

- [Tool Connection source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_connection.rs)
- Artifact: `openframe_agent_lib`
- Consumed by: OpenFrame Client applications in OpenFrame OSS Tenant
- Language: Rust

## Architecture Overview

`ToolConnection` sits at the boundary between tool identity data and the services that process or publish that data. The model itself remains passive; callers construct it, serialize or deserialize it, and hand it to the relevant service layer.

```mermaid
flowchart LR
    AgentRuntime["OpenFrame Client Runtime"] --> ToolConnection["ToolConnection Model"]
    ToolConnection --> Processing["Tool Connection Processing"]
    ToolConnection --> Storage["Tool Connection Storage"]
    ToolConnection --> Publisher["Tool Connection Publisher"]
    Processing --> Storage
    Processing --> Publisher
```

The surrounding service names reflect the client module tree. Their orchestration and transport behavior are outside the implementation shown for this module.

## Data Model

### `ToolConnection`

`ToolConnection` is a public Rust struct with three public fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `tool_agent_id` | `String` | Identifier of the tool agent associated with the connection. |
| `agent_tool_id` | `String` | Identifier of the tool managed by that agent. |
| `published` | `bool` | Whether the connection has been marked as published by the surrounding workflow. |

The model derives `Default`, so a caller can construct an empty record and populate its fields. It also derives `Debug`, `Clone`, `PartialEq`, and `Eq`, supporting diagnostics, duplication, and value-based comparisons.

```text
ToolConnection
├── tool_agent_id: String
├── agent_tool_id: String
└── published: bool
```

## Serialization Contract

The struct derives `serde::Serialize` and `serde::Deserialize`. As a result, it can participate in the OpenFrame Client's existing serialization boundaries without defining custom encoding logic in this module.

The serialized representation contains the three field names shown below:

```json
{
  "tool_agent_id": "agent-identifier",
  "agent_tool_id": "tool-identifier",
  "published": false
}
```

The example illustrates the field shape only. The module does not impose a particular transport such as HTTP, NATS, or a file format; the caller determines where serialization is used.

## Lifecycle and Data Flow

A typical tool-connection workflow can be understood as four stages. The exact triggering message and persistence policy are implemented by the surrounding client services.

```mermaid
flowchart TD
    Input["Tool Connection Input"] --> Construct["Construct ToolConnection"]
    Construct --> Process["Process or Reconcile Connection"]
    Process --> Persist["Persist Connection State"]
    Process --> Publish["Publish Connection State"]
    Persist --> Mark["Update published State"]
    Publish --> Mark
```

1. **Construction** — a caller supplies the tool agent and tool identifiers.
2. **Processing** — the tool-connection processing layer can reconcile a new or existing connection.
3. **Persistence** — the tool-connection service can save or remove records identified by the tool agent.
4. **Publication** — the message-publishing layer can publish the connection and use `published` to represent publication state.

The model does not itself decide when a record is new, when it should be deleted, or when it is safe to publish.

## Component Interaction

The module tree identifies three adjacent client responsibilities that use the same domain concept:

- **Tool Connection Processing Manager** coordinates processing and has operations for general runs and newly discovered tools.
- **Tool Connection Service** provides collection-oriented operations such as retrieving all connections, saving a connection, and deleting connections by tool-agent identifier.
- **Tool Connection Message Publisher** publishes connection information to the client messaging boundary.

These components are consumers of the model concept. They should remain responsible for workflow decisions, while `ToolConnection` should remain a stable data contract.

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Processor as Processing Manager
    participant Model as ToolConnection
    participant Store as Connection Service
    participant Publisher as Message Publisher
    Runtime->>Processor: Provide tool connection event
    Processor->>Model: Build or update connection value
    Processor->>Store: Save connection
    Processor->>Publisher: Publish connection state
    Publisher-->>Processor: Publication outcome
```

## Identity Semantics

The two string identifiers form the logical identity of a connection:

- `tool_agent_id` identifies the agent-side tool integration.
- `agent_tool_id` identifies the associated tool instance or definition from the agent's perspective.

The struct does not enforce uniqueness, normalize casing, reject empty strings, or validate identifier formats. Any such constraints must be applied by the caller or by a higher-level service before persistence or publication.

The `published` flag is state, not identity. Two records with the same identifiers can differ in publication state and therefore compare as unequal through the derived `PartialEq` implementation.

## State Transitions

The model contains only a boolean publication marker, so its conceptual state machine is intentionally small:

```mermaid
stateDiagram-v2
    [*] --> Unpublished
    Unpublished --> Published: Set published to true
    Published --> Unpublished: Reset publication state
    Published --> [*]
    Unpublished --> [*]
```

The transitions are conceptual. `ToolConnection` exposes no methods that perform transitions; callers update the public `published` field according to their workflow.

## Construction and Use

Because the struct derives `Default`, a caller can initialize it incrementally. Rust code using the model can follow this pattern:

```rust
let connection = ToolConnection {
    tool_agent_id: "agent-identifier".to_owned(),
    agent_tool_id: "tool-identifier".to_owned(),
    published: false,
};
```

The model's public fields also allow callers to update publication state after a successful or retried publishing workflow:

```rust
let mut connection = ToolConnection::default();
connection.tool_agent_id = "agent-identifier".to_owned();
connection.agent_tool_id = "tool-identifier".to_owned();
connection.published = true;
```

These snippets describe the public Rust shape shown in the source. Error handling, retries, storage, and transport behavior are not part of this module.

## Design Characteristics

### Passive Contract

The module contains no methods beyond trait implementations generated by derives. This keeps domain data independent from transport and service concerns.

### Value Semantics

`Clone`, `PartialEq`, and `Eq` make the record suitable for copying into asynchronous workflows and comparing before or after reconciliation.

### Serde Compatibility

Serialization and deserialization are derived rather than manually implemented. Any compatibility changes to field names or types therefore affect all consumers that exchange this record.

### Explicit Publication State

The `published` flag allows surrounding workflows to distinguish a connection that has been recorded from one that has also been announced. It does not provide timestamps, delivery identifiers, retry counts, or failure details.

## Operational Considerations

- Treat both identifier fields as required logical inputs even though the Rust type permits empty strings.
- Preserve the exact serialized field names when exchanging records across process or persistence boundaries.
- Update `published` only according to the publisher's acknowledged workflow; the model does not verify delivery.
- Avoid placing network, database, or installation logic in this model. Those concerns belong to the client services that consume it.
- When changing the struct, review tool-connection processing, storage, and publishing consumers together because serialization and equality behavior can change at the same time.

## Summary

Models Tool Connection is the shared value object for associating a tool agent with a managed tool and tracking whether that association has been published. Its implementation is deliberately minimal: three public fields, standard Rust value semantics, and Serde support. The OpenFrame Client's processing, storage, and publishing services provide the lifecycle around this contract.
