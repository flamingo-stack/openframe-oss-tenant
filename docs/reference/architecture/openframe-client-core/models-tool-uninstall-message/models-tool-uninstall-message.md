# Models Tool Uninstall Message

The Models Tool Uninstall Message module defines the deserialization model used by the OpenFrame client when it receives a request to remove a managed tool. It is a deliberately small boundary type: the message carries the identifier of the tool agent that should be uninstalled, while the command handler and uninstall service perform the operational work.

The implementation belongs to the `openframe_agent_lib` client library and is executed by this repository's OpenFrame client. The source file is available in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_uninstall_message.rs).

## Purpose and Scope

Models Tool Uninstall Message has one responsibility:

- Convert a wire-format uninstall command into a typed Rust value.
- Map the external `toolAgentId` property to the Rust `tool_agent_id` field.
- Provide the target identifier to the command-handling and tool-uninstall layers.

The module does not uninstall a process, remove files, update installed-tool state, publish a result, or communicate with NATS. Those concerns are handled by surrounding client components such as the command handlers, tool-uninstall service, installed-tools service, tool-kill service, and delivery/result infrastructure.

## Source Definition

The model is a public Rust structure with one required string field:

```rust
use serde::Deserialize;

#[derive(Debug, Clone, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct ToolUninstallMessage {
    pub tool_agent_id: String,
}
```

### Derive Traits

| Attribute | Role |
| --- | --- |
| `Debug` | Supports diagnostic logging and troubleshooting. |
| `Clone` | Allows a parsed message to be copied when multiple asynchronous operations need the value. |
| `Deserialize` | Allows Serde to construct the model from a serialized command payload. |
| `rename_all = "camelCase"` | Converts Rust field names to the client protocol's camel-case wire names. |

## Message Contract

The serialized field is `toolAgentId`. The Rust field is `tool_agent_id`.

```json
{
  "toolAgentId": "tool-agent-123"
}
```

The field is a `String`, so the model preserves the identifier as received rather than interpreting it as a numeric value or imposing a format-specific parser. Because no optionality or default is declared, a payload without `toolAgentId` cannot be deserialized into `ToolUninstallMessage` successfully.

### Field Reference

| Wire property | Rust field | Type | Required | Meaning |
| --- | --- | --- | --- | --- |
| `toolAgentId` | `tool_agent_id` | `String` | Yes | Identifies the managed tool agent targeted for removal. |

## Architecture

Models Tool Uninstall Message is the data-contract layer between message transport and tool lifecycle operations. The model is supplied by the library artifact used by the OpenFrame client; the operational consumers run in the same client process.

```mermaid
flowchart LR
    Transport["Command transport"] --> Deserialize["Serde deserialization"]
    Deserialize --> Message["ToolUninstallMessage"]
    Message --> Handler["Tool uninstall command handler"]
    Handler --> Service["Tool uninstall service"]
    Service --> Kill["Tool kill and process cleanup"]
    Service --> Files["Tool files and installation cleanup"]
    Service --> State["Installed-tool state"]
    Handler --> Result["Delivery or execution result"]
```

### Module Relationships

The surrounding module tree identifies the following logical relationships:

- **Listener Command Handlers** receives command messages and selects the appropriate operation. Models Tool Uninstall Message supplies the typed uninstall payload.
- **Services Tool Uninstall** coordinates uninstall operations, including reserved-tool handling and bulk cleanup paths.
- **Services Tool Kill** can stop a running tool before removal.
- **Services Installed Tools** persists or removes records describing installed tool agents.
- **Models Installed Tool** provides the related installation and asset representations used by tool lifecycle code.
- **Models Tool Installation Message** represents installation requests, which are complementary to this uninstall request model rather than a shared parent type.
- **Models Tool Installation Result** and the delivery/result services represent outcome reporting after processing; they are outside this model's definition.

These relationships describe the client architecture without duplicating the implementation details of those modules.

## Message Processing Flow

The model participates in a one-way command flow. The exact transport envelope and result subject are owned by the surrounding listener and delivery components.

```mermaid
sequenceDiagram
    participant Gateway as Command source
    participant Listener as Command listener
    participant Model as ToolUninstallMessage
    participant Handler as Uninstall handler
    participant Service as Tool uninstall service
    participant Store as Installed-tool state
    Gateway->>Listener: Uninstall command payload
    Listener->>Model: Deserialize toolAgentId
    Model-->>Handler: Typed uninstall request
    Handler->>Service: Request removal for tool agent
    Service->>Store: Update or delete installed-tool state
    Service-->>Handler: Uninstall outcome
    Handler-->>Listener: Processing result
```

## Deserialization Behavior

Serde applies the `camelCase` rename rule to the entire structure. Consequently, the following mapping is valid:

```rust
let message: ToolUninstallMessage = serde_json::from_str(
    r#"{"toolAgentId":"tool-agent-123"}"#,
)?;
assert_eq!(message.tool_agent_id, "tool-agent-123");
```

A snake-case property is not the documented wire representation:

```json
{
  "tool_agent_id": "tool-agent-123"
}
```

The model contains no custom validation method. Identifier validation, authorization, existence checks, concurrency control, process termination, and filesystem cleanup must therefore occur after deserialization in the command and service layers.

## Lifecycle and State Boundaries

Models Tool Uninstall Message is immutable in intent after construction: it identifies the requested target, but it does not track progress. Operational state is maintained elsewhere.

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Parsed: toolAgentId deserialized
    Parsed --> Processing: handler accepts request
    Processing --> Completed: uninstall service succeeds
    Processing --> Failed: validation or uninstall error
    Completed --> [*]
    Failed --> [*]
```

The states in this diagram represent the broader command lifecycle, not fields on `ToolUninstallMessage`. The structure itself has only the target identifier.

## Error Handling Considerations

Consumers should distinguish message parsing failures from uninstall failures:

1. **Parsing failure** occurs when the payload cannot be deserialized, for example when `toolAgentId` is absent or has an incompatible JSON type.
2. **Request validation failure** occurs after parsing when the identifier is unauthorized, unknown, malformed according to service policy, or conflicts with another tool operation.
3. **Execution failure** occurs when a running process cannot be stopped, files cannot be removed, or state cannot be persisted.
4. **Reporting failure** occurs when the result cannot be delivered through the client's result or message infrastructure.

Keeping these stages separate prevents the model from becoming coupled to platform-specific uninstall behavior.

## Security and Reliability Boundaries

The model does not authenticate the sender and does not authorize the requested operation. Consumers should apply authorization and tenant/device scoping before performing destructive work. The identifier should also be treated as untrusted input until the service resolves it against known installed-tool records.

The model's narrow shape supports reliable handling because:

- It avoids embedding executable paths or arbitrary shell commands in the request.
- It carries an identifier rather than a caller-selected filesystem location.
- It is independent of operating-system-specific uninstall implementations.
- It can be copied safely when asynchronous handlers need to retain the request.

## Integration Guidance

When adding or changing a consumer:

- Deserialize the command using the shared `ToolUninstallMessage` type rather than recreating an ad hoc payload structure.
- Use `tool_agent_id` after parsing; use `toolAgentId` only at the wire boundary.
- Resolve the identifier through installed-tool or tool-connection state before invoking destructive operations.
- Coordinate with tool-operation locking and process-stopping logic so uninstall does not race installation, update, restart, or execution.
- Publish the operation outcome through the existing delivery/result path instead of adding reporting fields to this model.
- Preserve the required field unless the protocol and all consumers explicitly support optional or versioned requests.

## Testing Focus

Tests for this module should remain contract-focused:

- Deserialize a valid camel-case payload and verify the resulting identifier.
- Reject a payload that omits `toolAgentId`.
- Reject an incompatible value such as an object or array for `toolAgentId`.
- Confirm that the Rust field contains the exact identifier string supplied by the sender.
- Exercise operational success and failure in the command-handler and uninstall-service tests, not in the model itself.

## Dependency and Runtime Context

This module is part of the `openframe_agent_lib` client library consumed by OpenFrame OSS Tenant. The repository ecosystem records the Cargo dependency on `openframe_agent_lib` at version `v0.0.5`; the provided source header identifies the implementation in OpenFrame OSS Library. The module runs inside the client processes built and deployed by this repository, while transport, persistence, and platform-specific cleanup remain the responsibility of the surrounding client components.

## Summary

Models Tool Uninstall Message is the typed protocol boundary for tool-removal commands. Its single required `tool_agent_id` value, exposed as `toolAgentId` on the wire, identifies the target without embedding lifecycle behavior. Command handlers and uninstall services consume the model, enforce policy, stop and remove the tool, update state, and report the resulting outcome.
