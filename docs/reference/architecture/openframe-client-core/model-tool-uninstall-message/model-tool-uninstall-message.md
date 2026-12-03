# Model Tool Uninstall Message

The Model Tool Uninstall Message module defines the wire-level payload used when the OpenFrame client receives a request to uninstall a managed tool. It is a deliberately small Rust data model: the message contains the identifier of the tool agent whose installation should be removed.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and executed by this repository's OpenFrame client. The source is available in [the upstream `tool_uninstall_message.rs` implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_uninstall_message.rs).

## Purpose And Scope

Model Tool Uninstall Message is responsible for:

- Representing an uninstall command after deserialization.
- Defining the JSON field name used on the wire: `toolAgentId`.
- Carrying the target tool-agent identifier to the client-side command handling and uninstall services.

It does not perform uninstallation, stop processes, remove files, publish results, or update the installed-tool registry. Those responsibilities belong to the surrounding client components, including the listener command handlers, Tool Uninstall Service, Tool Kill Service, Installed Tools Service, and delivery/result infrastructure.

## Component Definition

The module exposes one public structure:

| Component | Role |
| --- | --- |
| `ToolUninstallMessage` | Deserialized uninstall request containing `tool_agent_id`. |
| `tool_agent_id: String` | Identifier of the managed tool agent to uninstall. |

The structure derives `Debug`, `Clone`, and `Deserialize`. `Debug` supports diagnostics, `Clone` permits reuse by asynchronous or layered handlers, and `Deserialize` allows the message to be constructed from the command payload received by the client.

## Wire Format

The structure uses Serde's `rename_all = "camelCase"` rule. Rust consumers therefore access `tool_agent_id`, while serialized or deserialized JSON uses `toolAgentId`.

```json
{
  "toolAgentId": "tool-agent-identifier"
}
```

The identifier is modeled as an unrestricted `String`. Validation of whether the identifier is present in the installed-tool store, whether the tool is currently running, and whether the operation is allowed occurs outside this model.

## Architecture Overview

Model Tool Uninstall Message sits at the boundary between a command transport and the client-side tool lifecycle. The model supplies typed input; command handling and services perform the operation.

```mermaid
flowchart LR
    Transport["Command Transport"] --> Decode["Serde Deserialization"]
    Decode --> Message["ToolUninstallMessage"]
    Message --> Handler["Tool Uninstall Command Handler"]
    Handler --> Uninstall["Tool Uninstall Service"]
    Uninstall --> Kill["Tool Kill Service"]
    Uninstall --> Registry["Installed Tools Service"]
    Uninstall --> Result["Delivery And Result Services"]
```

The diagram describes the client-side responsibility boundary represented by the module tree. The model itself ends at the typed message object and has no service dependencies.

## Message Lifecycle

A typical lifecycle is:

1. A remote command is delivered to the OpenFrame client.
2. The client deserializes the payload using the camel-case field mapping.
3. The command listener creates or invokes a tool-uninstall handler with the resulting `ToolUninstallMessage`.
4. The handler passes the target identifier to the Tool Uninstall Service.
5. The uninstall service coordinates process termination, filesystem cleanup, and installed-tool state changes.
6. The operation result is routed through the client delivery and result-store mechanisms when an acknowledgement or completion report is required.

```mermaid
sequenceDiagram
    participant Bus as Command Transport
    participant Client as OpenFrame Client
    participant Handler as Tool Uninstall Handler
    participant Service as Tool Uninstall Service
    participant Store as Installed Tools Service
    participant Results as Delivery And Result Services
    Bus->>Client: Payload with toolAgentId
    Client->>Client: Deserialize into ToolUninstallMessage
    Client->>Handler: Dispatch typed uninstall message
    Handler->>Service: Request uninstall for tool agent
    Service->>Store: Read or update installed-tool state
    Service->>Results: Record operation outcome
    Results-->>Bus: Publish acknowledgement or result
```

## Relationship To Client Components

The surrounding `openframe-client-core` module tree identifies the following conceptual consumers and collaborators:

- **Listener Command Handlers** receive tool lifecycle commands and select the Tool Uninstall Service for this message type.
- **Tool Uninstall Service** owns orchestration for uninstalling reserved or all applicable tools. Model Tool Uninstall Message supplies the target identifier but does not decide which uninstall strategy is used.
- **Tool Kill Service** can stop a running tool before its files or service registration are removed.
- **Tool Operations** provides coordination and busy-state protection so uninstall does not conflict with another tool operation.
- **Installed Tools Service** reads, updates, or deletes the local record associated with the tool-agent identifier.
- **Platform Uninstall** contains operating-system-specific removal behavior and retry handling.
- **Delivery, Result Store, and NATS Message Publisher components** support acknowledgement, durable result handling, and publication after command processing.

These components are described here by responsibility rather than duplicated implementation detail. The current module contributes only the shared input contract.

## Deserialization Contract

The important compatibility rule is the field-name conversion:

| Rust representation | Wire representation | Meaning |
| --- | --- | --- |
| `tool_agent_id` | `toolAgentId` | Target managed tool agent identifier |

A payload using `tool_agent_id` instead of `toolAgentId` does not match the module's declared camel-case contract unless an additional compatibility layer is applied elsewhere. Because the field is a non-optional `String`, a payload that omits `toolAgentId` is expected to fail deserialization rather than produce a partially populated message.

## Error And Validation Boundaries

Model Tool Uninstall Message performs no business validation. In particular, it does not determine whether:

- The identifier is syntactically valid for the deployment.
- A matching installed tool exists.
- The tool is reserved or user-installed.
- The tool is running or locked by another operation.
- The current client has sufficient privileges.
- The uninstall succeeded on the host.

Those checks belong to command handling and tool lifecycle services. This separation keeps the wire model stable while allowing platform-specific and operational policies to evolve independently.

## Operational Considerations

- **Compatibility:** Producers must send the camel-case `toolAgentId` field.
- **Identity semantics:** The identifier is the lookup key supplied to downstream tool-management services; this model does not embed tool name, version, path, or platform information.
- **Asynchronous processing:** The derived `Clone` implementation supports passing the message across asynchronous handler boundaries without changing its contents.
- **Diagnostics:** The derived `Debug` implementation allows the message to be inspected in logs or error contexts. Callers should still apply the client logging policy when handling identifiers.
- **Source ownership:** The module is consumed from the OpenFrame OSS Library's `openframe_agent_lib` artifact, pinned by this repository at version `v0.0.5` according to the repository ecosystem metadata.

## Testing Guidance

Tests for consumers of this model should focus on the contract at the boundary:

1. Deserialize a payload containing `toolAgentId` and assert that `tool_agent_id` contains the same value.
2. Verify that missing required identity data is rejected at deserialization or by the documented command boundary.
3. Exercise handler behavior with an unknown identifier, an already-removed tool, a running tool, and a successful uninstall.
4. Verify that result publication and retry behavior are handled by the delivery/result components rather than by the model.

The model itself has no control flow or side effects, so broad integration coverage belongs in the command-handler and service layers.

## Maintenance Notes

Changes to this structure can affect every producer and consumer of the uninstall command. When modifying it:

- Preserve the `toolAgentId` wire name unless a versioned protocol change is intentional.
- Coordinate changes with the listener command handlers and Tool Uninstall Service.
- Update contract and integration tests for both deserialization and end-to-end command processing.
- Keep host-specific uninstall behavior out of the model.

## Source Reference

- [OpenFrame OSS Library `tool_uninstall_message.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_uninstall_message.rs)
