# Models Tool Uninstall Message

The Models Tool Uninstall Message module defines the wire-level payload used when the OpenFrame client receives a request to uninstall a tool. It is a small Rust data model with one responsibility: deserialize the tool agent identifier from camelCase message data into a strongly typed `String` field.

The implementation is provided by the OpenFrame OSS Library and runs as part of the `openframe_agent_lib` client artifact. In this repository, the model belongs to the `openframe-client-core` client runtime and supports the command-handling and tool-uninstallation paths represented by the surrounding module tree.

## Purpose And Scope

The Models Tool Uninstall Message module provides:

- A `ToolUninstallMessage` structure for uninstall command payloads.
- Serde-based deserialization through the `Deserialize` derive.
- A stable Rust field, `tool_agent_id`, for downstream uninstall logic.
- CamelCase wire compatibility through `#[serde(rename_all = "camelCase")]`.

The module does not perform any uninstall operation. It does not locate a tool, stop a process, remove files, deregister an agent, or publish a result. Those responsibilities belong to the command handler and service layers that consume the decoded message.

## Source And Runtime Ownership

| Aspect | Value |
| --- | --- |
| Source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_uninstall_message.rs) |
| Source file | `clients/openframe-client/src/models/tool_uninstall_message.rs` |
| Runtime artifact | `openframe_agent_lib` |
| Consuming client area | `openframe-client-core` |
| Definition | `ToolUninstallMessage` |
| Serialization library | Serde |
| Wire naming convention | camelCase |

The tenant repository consumes the OpenFrame OSS Library at the pinned `openframe_agent_lib` version recorded in its ecosystem metadata. The source file above is the authoritative implementation for this model.

## Data Model

`ToolUninstallMessage` contains exactly one field:

| Rust Field | Wire Field | Type | Meaning |
| --- | --- | --- | --- |
| `tool_agent_id` | `toolAgentId` | `String` | Identifier of the tool agent targeted by the uninstall request |

Because the field is a non-optional `String`, a successfully deserialized message must provide a compatible value for `toolAgentId`. Validation of whether the identifier exists, is installed, or is currently eligible for removal is outside this model.

### Rust Definition

```rust
use serde::Deserialize;

#[derive(Debug, Clone, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct ToolUninstallMessage {
    pub tool_agent_id: String,
}
```

The derives provide the following capabilities:

- `Debug` supports diagnostic formatting.
- `Clone` allows the decoded value to be copied when command processing needs ownership in more than one stage.
- `Deserialize` allows Serde-compatible input to be converted into the structure.
- `rename_all = "camelCase"` maps the Rust identifier `tool_agent_id` to the wire identifier `toolAgentId`.

## Wire Format

A representative payload has the following shape:

```json
{
  "toolAgentId": "tool-agent-123"
}
```

The payload is intentionally minimal. No version, uninstall mode, reason, asset list, or execution options are represented by this model. Additional command metadata, if present in the surrounding transport envelope, is handled by the message or command infrastructure rather than by this structure.

## Architecture Overview

The model sits between transport deserialization and tool-uninstall orchestration. The model itself is passive; it becomes useful when a command listener decodes an incoming message and passes the resulting identifier to uninstall handling.

```mermaid
flowchart LR
    Transport["Command Transport"] --> Decode["Serde Deserialization"]
    Decode --> Model["ToolUninstallMessage"]
    Model --> Handler["Tool Uninstall Command Handler"]
    Handler --> Service["Tool Uninstall Service"]
    Service --> Tools["Installed Tool State And Local Tool Operations"]
```

The handler and service names in this diagram correspond to the neighboring `listener-command-handlers` and `tool-uninstall-service` areas in the supplied module tree. The model contributes only the typed command input; it does not own the downstream side effects.

## Message Processing Flow

The expected processing boundary can be described as follows:

```mermaid
sequenceDiagram
    participant Source as Command Source
    participant Decoder as Message Decoder
    participant Model as ToolUninstallMessage
    participant Handler as Uninstall Handler
    participant Service as Uninstall Service
    Source->>Decoder: Receive uninstall payload
    Decoder->>Model: Deserialize toolAgentId
    Model-->>Handler: Provide typed tool_agent_id
    Handler->>Service: Request uninstall for target
    Service-->>Handler: Return operation outcome
    Handler-->>Source: Complete command handling
```

This flow distinguishes two concerns:

1. **Input conversion:** Serde converts the camelCase wire field into the Rust field.
2. **Operation execution:** Downstream command and service components decide how to act on the identifier.

## Component Relationships

### Transport And Command Handling

The `listener-command-core` area owns command listener concepts such as command context, handler dispatch, and command outcomes. The `listener-command-handlers` area contains the `ToolUninstallHandler`, which is the natural boundary for interpreting an uninstall command after its payload has been decoded.

This model should remain independent of listener lifecycle concerns. It has no references to connection management, retries, acknowledgements, or command scheduling.

### Tool Uninstall Orchestration

The `tool-uninstall-service` area contains the uninstall operations represented by `ToolUninstallService`, including uninstalling reserved tools and uninstalling all applicable tools. The model supplies the target identifier needed by a handler to select or coordinate tool state; it does not invoke these operations directly.

### Related Tool State

The surrounding client model and service areas represent installed tools, tool connections, tool operations, and process control. Those components can determine whether an identified tool is installed, stop a running process, remove its installation, and update local state. None of those concerns should be added to `ToolUninstallMessage` because doing so would couple a transport DTO to platform and lifecycle behavior.

## Data Flow And Ownership

```mermaid
flowchart TD
    Incoming["Incoming JSON Message"] --> WireName["toolAgentId"]
    WireName --> Serde["Serde Field Mapping"]
    Serde --> RustName["tool_agent_id: String"]
    RustName --> Dispatch["Command Dispatch"]
    Dispatch --> Selection["Target Tool Selection"]
    Selection --> Uninstall["Uninstall Orchestration"]
```

Ownership changes at the model boundary. The decoder creates a `ToolUninstallMessage`; downstream code may borrow or clone its `tool_agent_id` depending on the command API. The model does not retain global state and has no persistence responsibility.

## Validation And Error Boundaries

The implementation exposes structural deserialization only. Consequently, failures fall into separate categories:

| Boundary | Responsibility | Examples |
| --- | --- | --- |
| Wire decoding | Serde and the message consumer | Missing `toolAgentId`, incompatible JSON type, malformed payload |
| Identifier semantics | Command handler or uninstall service | Unknown tool agent, tool not installed, invalid lifecycle state |
| Platform execution | Tool and platform services | Process cannot stop, files cannot be removed, permissions prevent cleanup |
| Result reporting | Command result or delivery infrastructure | Failure to publish completion or retry state |

Keeping these boundaries separate makes the model reusable across transports and prevents infrastructure errors from being confused with payload-shape errors.

## Invariants

The following invariants are established by the definition:

- The public type name is `ToolUninstallMessage`.
- The target identifier is represented as a required `String`.
- The Rust field name is `tool_agent_id`.
- The corresponding wire name is `toolAgentId`.
- The model can be cloned and formatted for debugging.
- The model can be deserialized by Serde.
- The model does not perform side effects.

No invariant is established about the existence or state of the referenced tool agent. Those conditions must be checked by the consumer.

## Extension Guidance

When extending this message, preserve the transport contract deliberately:

1. Add fields only when the uninstall protocol requires information that cannot be derived by the handler or service.
2. Decide whether a new field is required or optional based on backward-compatibility needs.
3. Preserve camelCase wire names unless the external protocol changes.
4. Keep platform operations, persistence, retries, and result publication out of the model.
5. Update consumers and contract tests whenever the payload shape changes.
6. Verify compatibility with older senders before making a field non-optional.

If the protocol needs a discriminator, request identifier, reason, or execution policy, document its ownership and lifecycle separately rather than silently treating it as part of the existing identifier.

## Testing Considerations

Tests for this module should focus on the model contract:

- Deserialize a valid payload containing `toolAgentId`.
- Confirm that the value is available as `tool_agent_id`.
- Reject a payload that omits the required identifier, unless the surrounding decoder supplies a default by design.
- Reject a payload that supplies an incompatible value type.
- Confirm that the camelCase mapping remains stable.
- Confirm that cloning preserves the identifier.

Tests for actual uninstall behavior belong with the command handler, uninstall service, tool state, and platform-operation components. They should cover lookup, running-tool handling, cleanup, permissions, failure reporting, and retry behavior independently from JSON decoding.

## Operational Summary

At runtime, the Models Tool Uninstall Message module is a lightweight contract object in the OpenFrame client. It translates one externally named field into the Rust representation expected by the uninstall command path. Its small surface area is intentional: transport compatibility is centralized here, while authorization, target resolution, state transitions, platform cleanup, and outcome reporting remain in their respective components.
