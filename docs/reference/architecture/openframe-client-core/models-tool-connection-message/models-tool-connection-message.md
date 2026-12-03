# Models Tool Connection Message

The Models Tool Connection Message module defines the wire-format payload that the OpenFrame client publishes when it reports a tool connection. It is a small Rust data model with two identifiers: the tool type and the tool-specific agent identifier.

The module is implemented in the OpenFrame OSS Library and is consumed at runtime by this repository's OpenFrame client. The source file is [`tool_connection_message.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_connection_message.rs).

## Purpose and Scope

`ToolConnectionMessage` is the boundary object between local tool-connection processing and the NATS message publisher. It provides a serializable and deserializable representation of the connection event; it does not publish messages, persist connection state, validate identifiers, or manage retries.

The module has one core component:

- `openframe-oss-lib.clients.openframe-client.src.models.tool_connection_message::ToolConnectionMessage`

The model is part of the `openframe_agent_lib` client artifact, consumed by the OpenFrame client at version `0.0.5` in the repository dependency graph.

## Data Model

`ToolConnectionMessage` is a public Rust struct with two public `String` fields:

| Field | Wire name | Meaning |
| --- | --- | --- |
| `tool_type` | `toolType` | The type or category of the installed tool. |
| `agent_tool_id` | `agentToolId` | The identifier assigned to the tool instance by the agent or backend. |

The structure derives `Debug`, `Serialize`, and `Deserialize`. Its `serde` configuration uses `rename_all = "camelCase"`, so Rust snake-case field names become camel-case JSON properties.

### Serialized Shape

A valid serialized payload has this conceptual shape:

```json
{
  "toolType": "example-tool",
  "agentToolId": "agent-tool-123"
}
```

The example illustrates the field names and structure only. The module does not constrain the accepted string values or provide defaults.

## Architecture Overview

The model sits between tool lifecycle processing and the NATS transport. The processing manager receives an installed-tool record, the publisher builds a `ToolConnectionMessage`, and the NATS message publisher serializes and sends it to the machine-specific topic.

```mermaid
flowchart LR
    InstalledTool["Installed Tool"] --> Processing["Tool Connection Processing Manager"]
    Processing --> Publisher["Tool Connection Message Publisher"]
    Publisher --> Message["Tool Connection Message"]
    Message --> Nats["NATS Message Publisher"]
    Nats --> Topic["Machine-Specific NATS Topic"]
```

The model itself has no dependency on the processing manager or the transport. Those services depend on the model's shape when constructing or transmitting the event.

## Component Relationships

### Tool Connection Processing Manager

`ToolConnectionProcessingManager::run_new_tool` is the entry point for newly installed tools. It skips a tool when `tool_type` is empty because the backend rejects empty tool types. It also prevents duplicate processing for the same tool and can wake an existing processing loop for immediate republishing.

After those lifecycle checks, the manager processes the installed tool and supplies the relevant tool identifiers to `ToolConnectionMessagePublisher::publish`.

### Tool Connection Message Publisher

`ToolConnectionMessagePublisher` owns a `NatsMessagePublisher`. Its `publish` method accepts:

- `machine_id`, used to build the destination topic;
- `agent_tool_id`, placed into the message as `agentToolId`;
- `tool_type`, placed into the message as `toolType`.

The publisher constructs the message and forwards it to NATS. If publication fails, it returns an error containing the destination topic. The current implementation notes a future improvement to wait for an acknowledgement and retry when publication fails.

```mermaid
sequenceDiagram
    participant Manager as Tool Connection Processing Manager
    participant Publisher as Tool Connection Message Publisher
    participant Model as Tool Connection Message
    participant NATS as NATS Message Publisher

    Manager->>Publisher: publish(machineId, agentToolId, toolType)
    Publisher->>Model: Build payload
    Model-->>Publisher: Serializable message
    Publisher->>NATS: Publish to machine topic
    NATS-->>Publisher: Result
    Publisher-->>Manager: Success or error
```

### Tool Connection Record

`ToolConnection` is a separate model used by the client-side connection service. It contains `tool_agent_id`, `agent_tool_id`, and a `published` flag. That record represents local tracking state, while `ToolConnectionMessage` represents the outbound wire payload. The message does not include the local `published` state or the tool agent identifier field.

This separation keeps transport data smaller and prevents local publication bookkeeping from becoming part of the external message contract.

## Data Flow

The normal data flow is:

1. A tool is installed and represented by `InstalledTool`.
2. The processing manager checks that the tool has a non-empty `tool_type`.
3. The manager coordinates duplicate suppression and processing-loop wake-up behavior.
4. The publisher receives the machine identifier, tool type, and agent tool identifier.
5. The publisher constructs `ToolConnectionMessage`.
6. Serde serializes `tool_type` as `toolType` and `agent_tool_id` as `agentToolId`.
7. The NATS publisher sends the serialized payload to the machine-specific topic.
8. Publication success or failure is returned to the processing path.

```mermaid
flowchart TD
    Start["Newly Installed Tool"] --> Validate{{"Tool Type Present?"}}
    Validate -->|"No"| Skip["Skip Connection Publish"]
    Validate -->|"Yes"| Coordinate["Coordinate Processing"]
    Coordinate --> Build["Build Tool Connection Message"]
    Build --> Serialize["Serialize as camelCase JSON"]
    Serialize --> Publish["Publish through NATS"]
    Publish --> Result{{"Publish Succeeds?"}}
    Result -->|"Yes"| Complete["Return Success"]
    Result -->|"No"| Error["Return Error with Topic Context"]
```

## Serialization Contract

The serialization contract is defined by the struct-level Serde annotation rather than by custom serialization code:

- Rust `tool_type` is encoded as JSON `toolType`.
- Rust `agent_tool_id` is encoded as JSON `agentToolId`.
- Both fields are required struct fields during deserialization.
- Values are strings; no enum, format, length, or character validation is defined here.
- Unknown JSON properties are governed by the default Serde behavior because the model does not opt into deny-unknown-fields handling.

Consumers should treat the camel-case names as the wire contract. Renaming either Rust field without preserving the Serde mapping would change the message contract.

## Error and Reliability Boundaries

The model cannot fail independently during construction because it contains only owned strings and has no fallible constructor. Fallibility enters at the transport boundary:

- Serialization can fail according to the configured NATS publisher and serialization path.
- NATS publication errors are propagated by `ToolConnectionMessagePublisher::publish`.
- The publisher currently reports failure with topic context.
- Acknowledgement waiting and retry behavior are not implemented in the publisher's current flow.

The processing manager handles empty tool types before publication, but callers constructing `ToolConnectionMessage` directly are not protected by model-level validation.

## Operational Considerations

### Identifier Consistency

`agent_tool_id` must identify the same installed tool whose connection is being reported. The model does not cross-check it against an `InstalledTool` or a persisted `ToolConnection` record, so that consistency must be maintained by the caller.

### Empty Values

The processing manager explicitly avoids publishing an empty `tool_type`. The data model itself permits an empty string because both fields are plain `String` values. Code that bypasses the processing manager should apply equivalent validation when required by the backend contract.

### Compatibility

Any change to field names, Serde casing, or field types can affect consumers of the NATS message. Compatibility-sensitive changes should be evaluated together with the tool connection publisher, the receiving backend, and any deserializers of the message.

## Testing Guidance

Tests for this module should focus on the stable wire contract and its boundaries:

1. Serialize a populated `ToolConnectionMessage` and verify `toolType` and `agentToolId`.
2. Deserialize the same camel-case payload and verify both Rust fields.
3. Confirm that missing required fields are rejected during deserialization.
4. Confirm that the processing path does not publish an installed tool with an empty `tool_type`.
5. Test publisher error propagation at the NATS boundary, including topic context.

The model has no business logic beyond serialization metadata, so lifecycle and retry tests belong with the processing manager and message publisher rather than with the model itself.

## Summary

Models Tool Connection Message is the client-side wire model for reporting a tool connection. It deliberately remains small: two required string identifiers, Serde-derived serialization, and camel-case wire names. Tool lifecycle validation, duplicate coordination, persistence, topic construction, transport, and reliability behavior are implemented by surrounding client services rather than by this module.
