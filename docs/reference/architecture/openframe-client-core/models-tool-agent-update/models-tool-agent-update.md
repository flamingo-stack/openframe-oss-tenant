# Models Tool Agent Update

## Overview

The Models Tool Agent Update module defines the wire-format data model used when the OpenFrame client receives an update instruction for a managed tool agent. It is implemented in the OpenFrame OSS Library's Rust client and consumed at runtime by this repository's OpenFrame client artifact.

The module contains two serializable structures:

- `ToolAgentUpdateMessage`, the envelope describing the target tool agent, desired version, platform download options, and optional asset-level updates.
- `AssetUpdate`, the optional per-asset update instruction containing an asset identity, an optional version, an executable flag, and optional platform-specific download options.

The module is deliberately focused on transport modeling. It does not download artifacts, stop processes, install binaries, or publish update results. Those responsibilities belong to the client services and platform components that interpret this message.

## Source And Ownership

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. The tenant repository assembles and runs the client rather than defining this Rust model locally.

Source file: [tool_agent_update_message.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_agent_update_message.rs)

The repository ecosystem records the OpenFrame OSS Library dependency at version `7.0.11` for the Maven-side service artifacts and the `openframe_agent_lib` dependency at version `v0.0.5` for the Rust client integration. The source link above identifies the exact implementation revision supplied for this documentation context.

## Module Responsibilities

### Message Contract

`ToolAgentUpdateMessage` provides the top-level contract for a tool-agent update request. Its fields are:

| Field | Rust Type | Serialized Name | Meaning |
| --- | --- | --- | --- |
| `tool_agent_id` | `String` | `toolAgentId` | Identity of the tool agent whose managed software should be updated. |
| `version` | `String` | `version` | Desired version for the tool agent update. |
| `download_configurations` | `Vec<DownloadConfiguration>` | `downloadConfigurations` | Required set of platform or packaging instructions used to locate and obtain the update. |
| `assets` | `Option<Vec<AssetUpdate>>` | `assets` | Optional asset-specific update instructions. |

The vector of download configurations is required, even when the message has no asset-specific entries. The optional `assets` field allows the producer to omit asset-level detail when the update can be represented entirely by the top-level version and download configuration.

### Asset-Level Overrides

`AssetUpdate` refines the update request for one asset. Its fields are:

| Field | Rust Type | Serialized Name | Meaning |
| --- | --- | --- | --- |
| `asset_id` | `String` | `assetId` | Identity of the asset to update. |
| `version` | `Option<String>` | `version` | Optional asset-specific version. When absent, the consumer may use the enclosing update version according to its update policy. |
| `executable` | `bool` | `executable` | Whether the asset is treated as executable by the consumer. |
| `download_configurations` | `Option<Vec<DownloadConfiguration>>` | `downloadConfigurations` | Optional asset-specific download instructions. |

The `executable` field has a serde default. Consequently, a payload that omits this field deserializes it as `false`, preserving compatibility with senders that do not provide executable metadata.

## Serialization Contract

Both structures derive `Serialize` and `Deserialize`, so the same Rust types support outbound encoding and inbound decoding. Both use `camelCase` field naming through `#[serde(rename_all = "camelCase")]`.

A representative JSON shape is:

```json
{
  "toolAgentId": "agent-123",
  "version": "3.4.0",
  "downloadConfigurations": [],
  "assets": [
    {
      "assetId": "tool-binary",
      "version": "3.4.0",
      "executable": true,
      "downloadConfigurations": []
    }
  ]
}
```

The empty arrays in this example are illustrative only. The actual contents and semantics of each `DownloadConfiguration` are defined by the adjacent download-configuration model in the OpenFrame client library.

### Compatibility Characteristics

- Field names on the wire use camel case, while Rust member names use snake case.
- `assets` may be absent or explicitly null because it is optional.
- Asset `version` may be absent or explicitly null because it is optional.
- Asset `downloadConfigurations` may be absent or explicitly null because it is optional.
- Missing `executable` values become `false` during deserialization because of `#[serde(default)]`.
- `toolAgentId`, the top-level `version`, and top-level `downloadConfigurations` are non-optional in the Rust contract and should be supplied by producers.

## Relationship To The Download Configuration Model

The module imports `DownloadConfiguration` from the client model layer. That type is used at two levels:

1. `ToolAgentUpdateMessage.download_configurations` supplies the update-wide download choices.
2. `AssetUpdate.download_configurations` optionally supplies choices specific to one asset.

This arrangement allows a consumer to resolve an update using common platform metadata while still supporting asset-specific packaging or download behavior. The update model does not duplicate the configuration fields; it composes the existing download-configuration contract instead.

```mermaid
flowchart LR
    Producer["Update Producer"] -->|"serializes camelCase JSON"| Envelope["ToolAgentUpdateMessage"]
    Envelope -->|"contains"| DownloadConfig["DownloadConfiguration"]
    Envelope -->|"optionally contains"| AssetList["AssetUpdate List"]
    AssetList -->|"may contain"| AssetConfig["Asset DownloadConfiguration List"]
    Envelope -->|"consumed by"| UpdateService["Tool Agent Update Service"]
```

## Runtime Architecture

The module sits at the boundary between messaging and update execution. The broader client tree identifies the following integration areas:

- The tool-agent update service processes update requests and publishes installed versions.
- Tool-operation coordination prevents conflicting installation, restart, or update work.
- Tool installation, kill, restart, and updater components apply the requested change on the host platform.
- Installed-tool models and services provide the local inventory that can be reconciled with the update message.
- The NATS connection and message-publishing services provide the transport path used by the client runtime.

Only the two model definitions are implemented in this module. The relationships below describe the architectural role established by the module tree and component names, not additional behavior implemented in the model file.

```mermaid
flowchart TD
    Transport["Client Message Transport"] --> Decode["Deserialize ToolAgentUpdateMessage"]
    Decode --> Model["Models Tool Agent Update"]
    Model --> Service["Tool Agent Update Service"]
    Service --> Guard["Tool Operations Guard"]
    Guard --> Kill["Tool Kill Service"]
    Kill --> Install["Tool Installation Service"]
    Install --> Restart["Tool Restart Service"]
    Restart --> Inventory["Installed Tools Service"]
    Service --> Publish["Publish Installed Versions"]
```

## Update Message Data Flow

The expected data flow is a contract transformation followed by platform-specific execution:

```mermaid
sequenceDiagram
    participant Source as Update Source
    participant Client as OpenFrame Client
    participant Model as Update Model
    participant Service as Tool Update Service
    participant Platform as Platform Updater
    participant Reporter as Version Publisher
    Source->>Client: Sends tool-agent update payload
    Client->>Model: Deserializes camelCase fields
    Model-->>Service: Provides typed update request
    Service->>Service: Resolves asset and download configuration
    Service->>Platform: Applies platform-specific update operations
    Platform-->>Service: Returns update outcome
    Service->>Reporter: Publishes installed versions
```

The model itself is passive: deserialization creates typed values, and consumers decide how to apply precedence between top-level and asset-level fields. In particular, the source code does not define a fallback algorithm for an absent asset version or asset download configuration.

## Update Processing States

The message does not contain a status field. Progress, failure, retry, and restart state are maintained by neighboring update and delivery components rather than by `ToolAgentUpdateMessage` or `AssetUpdate`.

A conceptual processing path is:

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Decoded: valid payload
    Received --> Rejected: decode failure
    Decoded --> Resolved: configuration selected
    Resolved --> Applying: update operation begins
    Applying --> Published: installed versions reported
    Applying --> Failed: platform or installation error
    Failed --> [*]
    Published --> [*]
    Rejected --> [*]
```

This state diagram represents the surrounding client workflow. The model module only defines the typed data passed from `Received` to `Decoded` and `Resolved`.

## Consumer Guidance

### Reading The Envelope

Consumers should first use `tool_agent_id` to identify the managed tool agent and `version` as the update-wide target. The required top-level `download_configurations` collection should be evaluated against the current operating system and installation type before an artifact is selected.

### Reading Asset Updates

When `assets` is present, each asset should be matched by `asset_id`. Consumers should treat an asset version and asset download configuration as optional inputs. They should not assume that every asset has its own version or configuration.

Because the model does not specify precedence, the consuming update service must define whether asset-level values override envelope-level values, whether missing values inherit from the envelope, or whether an incomplete asset entry is rejected.

### Handling Executable Assets

The `executable` flag is false when omitted. Consumers that install or launch an asset should use the decoded value rather than infer executability from a filename. This keeps executable handling explicit while retaining backward compatibility with older payloads.

## Validation And Error Boundaries

The structures use plain strings, vectors, options, and a boolean. The source file contains no custom validation, version comparison, operating-system matching, or filesystem checks. As a result:

- An empty string is representable for either required string field at the Rust type level.
- An empty download-configuration vector is representable.
- Semantic checks must be performed by the receiving service.
- Platform matching and extraction decisions belong to the download-configuration and updater layers.
- Installation safety, locking, process shutdown, and restart behavior belong to the corresponding tool services.

This separation keeps wire compatibility independent from host-platform policy, but it also means that producers and consumers must agree on semantic requirements outside the model definition.

## Security And Reliability Considerations

The model carries identifiers, versions, and download instructions but does not authenticate, authorize, or verify artifacts. Those controls must be enforced by the surrounding authenticated client session, transport layer, download implementation, and installation pipeline.

Consumers should additionally:

- Validate that the message targets the expected tool-agent identity.
- Restrict selected download configurations to supported operating systems and installation types.
- Verify downloaded content before replacement or execution.
- Serialize competing tool operations through the client update and tool-operation coordination services.
- Persist or publish outcomes using the surrounding delivery and result mechanisms when required.

## Scope Summary

| Concern | Owned By This Module | Owned By Surrounding Client Components |
| --- | --- | --- |
| Update message shape | Yes | No |
| Camel-case wire naming | Yes | No |
| Optional asset metadata | Yes | No |
| Default executable value | Yes | No |
| Artifact selection policy | No | Yes |
| Download and extraction | No | Yes |
| Process shutdown and restart | No | Yes |
| Installation and rollback | No | Yes |
| Authentication and authorization | No | Yes |
| Update status and result delivery | No | Yes |

## Key Takeaways

1. Models Tool Agent Update is a serialization boundary, not an update engine.
2. `ToolAgentUpdateMessage` carries the target tool agent, update-wide version, required download configurations, and optional asset updates.
3. `AssetUpdate` supports per-asset versions and download configurations and defaults omitted executability to `false`.
4. All fields are encoded with camelCase names for wire compatibility.
5. The surrounding client services are responsible for validation, platform selection, downloading, installation, restart coordination, and reporting.
