# Models Tool Agent Update Message

The Models Tool Agent Update Message module defines the serialized data contract used to describe an update for a tool agent and, optionally, updates for assets associated with that tool agent. It is implemented in the OpenFrame client library and consumed at runtime by the client-side tool-agent update workflow.

The module contains two Rust data types:

- `ToolAgentUpdateMessage`, the top-level update request.
- `AssetUpdate`, an optional per-asset update nested inside the request.

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. The source is available in [`tool_agent_update_message.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_agent_update_message.rs).

## Purpose And Scope

The Models Tool Agent Update Message module is a schema-only boundary between update orchestration and the client-side updater. It describes:

- Which tool agent should be updated.
- The requested tool-agent version.
- The platform-specific download options for that version.
- Optional updates for one or more installed assets.
- The platform-specific download options and optional version for each asset.

The module does not download files, select an operating-system configuration, verify an artifact, stop a running tool, install an update, or publish an outcome. Those responsibilities belong to the surrounding client services, including the tool-agent update, tool installation, tool operation, and download workflows.

## Module Ownership And Runtime Context

The source type is defined in the OpenFrame OSS Library's Rust OpenFrame client. This repository consumes that library through the `openframe_agent_lib` Cargo artifact. Within the client module tree, the message is most closely related to:

- The tool-agent update service, which exposes the update-processing boundary.
- Download configuration models, which provide the platform-specific artifact metadata used by this message.
- Tool installation and tool updater services, which can act on the requested versions and assets.
- Installed-tool and tool-connection models, which represent the local state that an update operation may reconcile.
- Delivery and result-store services, which can provide durable handling for asynchronous update outcomes.

These relationships describe the architectural context of the model; the two types in this module do not themselves invoke those services.

## Architecture Overview

```mermaid
flowchart LR
    ControlPlane["Update Request Producer"] --> Message["ToolAgentUpdateMessage"]
    Message --> Agent["Tool Agent Update Service"]
    Message --> Asset["AssetUpdate Entries"]
    Message --> Config["DownloadConfiguration Entries"]
    Agent --> Installer["Tool Installation Or Updater"]
    Agent --> State["Installed Tool And Update State"]
    Agent --> Result["Delivery Or Result Reporting"]
```

`ToolAgentUpdateMessage` is the message boundary. `AssetUpdate` and `DownloadConfiguration` provide nested data only; operational behavior begins after another component deserializes the message.

## Data Model

### Tool Agent Update Message

`ToolAgentUpdateMessage` is serialized with camel-case field names and contains four fields:

| Field | Rust type | Wire name | Required | Meaning |
| --- | --- | --- | --- | --- |
| `tool_agent_id` | `String` | `toolAgentId` | Yes | Identifier of the tool agent being updated. |
| `version` | `String` | `version` | Yes | Target version for the tool agent. |
| `download_configurations` | `Vec<DownloadConfiguration>` | `downloadConfigurations` | Yes | Candidate download metadata for supported platforms or installation contexts. |
| `assets` | `Option<Vec<AssetUpdate>>` | `assets` | No | Optional asset-level update instructions. |

The required fields are ordinary owned strings or a vector. The `assets` field is optional at the message level, allowing a request to contain only a tool-agent update or to include additional asset updates.

### Asset Update

`AssetUpdate` is also serialized with camel-case field names and contains four fields:

| Field | Rust type | Wire name | Required | Meaning |
| --- | --- | --- | --- | --- |
| `asset_id` | `String` | `assetId` | Yes | Identifier of the asset to update. |
| `version` | `Option<String>` | `version` | No | Requested asset version, when the update is version-specific. |
| `executable` | `bool` | `executable` | No | Whether the asset is executable. Missing values deserialize as `false`. |
| `download_configurations` | `Option<Vec<DownloadConfiguration>>` | `downloadConfigurations` | No | Asset-specific download metadata, when it differs from or supplements the top-level configuration. |

The `executable` field has a default during deserialization. Consequently, producers may omit it and consumers receive `false`. Unlike the top-level configuration list, an asset's download configuration list may be absent.

## Download Configuration Dependency

Both the top-level message and each asset can carry `DownloadConfiguration` values. The dependency supplies the information needed to select and materialize a downloadable artifact:

| Configuration field | Role in update processing |
| --- | --- |
| `os` | Identifies the target operating system. |
| `fileName` | Names the downloaded source file. |
| `targetFileName` | Names the installed target and can represent a nested extraction path. |
| `link` | Provides the artifact location. |
| `installationType` | Distinguishes standard, GUI application, and service installation behavior. |
| `bundleId` | Optionally identifies an application bundle. |
| `serviceName` | Optionally identifies a system service. |
| `minOsVersion` | Optionally constrains the configuration to a minimum operating-system version. |

The download configuration model also exposes platform matching and folder-extraction checks. Those checks are outside this module: the update workflow can use them after deserializing the message to choose a compatible configuration and determine how an artifact should be staged.

## Serialization Contract

Both structs derive Serde serialization and deserialization and use `rename_all = "camelCase"`. Rust field names therefore map to camel-case wire names. For example, `tool_agent_id` becomes `toolAgentId`, and `download_configurations` becomes `downloadConfigurations`.

An illustrative payload is:

```json
{
  "toolAgentId": "agent-123",
  "version": "2.4.0",
  "downloadConfigurations": [
    {
      "os": "windows",
      "fileName": "tool-agent.zip",
      "targetFileName": "tool-agent.exe",
      "link": "https://downloads.example.invalid/tool-agent.zip",
      "installationType": "Standard"
    }
  ],
  "assets": [
    {
      "assetId": "asset-456",
      "version": "5.1.0",
      "executable": true,
      "downloadConfigurations": []
    }
  ]
}
```

The payload is illustrative rather than a published endpoint example. The concrete artifact URL, enum representation, and surrounding envelope are determined by the producer and the consuming client protocol.

## Deserialization Defaults And Optionality

The module distinguishes between omitted values and explicitly supplied values:

1. `assets` may be omitted from the top-level message. A consumer must handle the absence of asset updates.
2. `AssetUpdate.version` may be omitted when the asset update does not carry an explicit version.
3. `AssetUpdate.download_configurations` may be omitted when no asset-specific configuration list is supplied.
4. `AssetUpdate.executable` defaults to `false` when omitted because of `#[serde(default)]`.
5. `download_configurations` on `ToolAgentUpdateMessage` is not optional. A valid deserialized message always has a vector, although that vector may be empty unless higher-level validation imposes a non-empty requirement.

The model does not define validation for identifiers, version syntax, URLs, operating-system names, or configuration completeness. Such validation must be applied by the receiving workflow or by a higher-level protocol layer.

## Update Processing Flow

The following flow shows how the model participates in a typical client-side update operation without assigning operational behavior to the data types themselves.

```mermaid
flowchart TD
    Receive["Receive Serialized Update"] --> Decode["Deserialize ToolAgentUpdateMessage"]
    Decode --> SelectAgent["Read Tool Agent Identifier And Version"]
    SelectAgent --> SelectConfig["Select Compatible DownloadConfiguration"]
    SelectConfig --> ApplyAgent["Apply Tool Agent Update"]
    Decode --> HasAssets{{"Asset Updates Present?"}}
    HasAssets -->|"Yes"| IterateAssets["Process AssetUpdate Entries"]
    HasAssets -->|"No"| Report["Record Update Result"]
    IterateAssets --> AssetConfig["Select Asset Download Configuration"]
    AssetConfig --> ApplyAsset["Apply Asset Update"]
    ApplyAgent --> Report
    ApplyAsset --> Report
```

The decision to process assets, the order of operations, locking, restart behavior, rollback behavior, and result publication are not encoded by `ToolAgentUpdateMessage` or `AssetUpdate`.

## Component Interaction

```mermaid
sequenceDiagram
    participant Producer as Update Producer
    participant Client as OpenFrame Client
    participant Model as Message Model
    participant Updater as Tool Agent Update Service
    participant Installer as Installation Workflow
    Producer->>Client: Send serialized update message
    Client->>Model: Deserialize camel-case payload
    Model-->>Updater: Provide tool-agent and asset update data
    Updater->>Updater: Choose compatible download configuration
    Updater->>Installer: Stage or install requested artifacts
    Installer-->>Updater: Return operation outcome
    Updater-->>Client: Record or publish update result
```

This sequence is a conceptual integration view. The model provides no methods for receiving messages, selecting configurations, or publishing outcomes.

## API Surface

### `ToolAgentUpdateMessage`

`ToolAgentUpdateMessage` is a public serializable and deserializable struct. Its public fields make it suitable for construction by producers and direct inspection by consumers.

Primary responsibilities:

- Carry the target tool-agent identifier.
- Carry the requested tool-agent version.
- Carry top-level download configurations.
- Optionally carry asset updates.

### `AssetUpdate`

`AssetUpdate` is a public serializable and deserializable struct nested by `ToolAgentUpdateMessage`.

Primary responsibilities:

- Identify an asset.
- Optionally specify an asset version.
- Declare whether the asset is executable.
- Optionally provide asset-specific download configurations.

Neither type exposes constructors, methods, validation functions, or update operations in the provided implementation.

## Error And Compatibility Considerations

Consumers integrating this model should account for the following:

- Missing required fields cause Serde deserialization to fail unless a higher-level envelope supplies them before deserialization.
- Unknown fields are not rejected by the shown definitions because no `deny_unknown_fields` attribute is present. This permits additive fields at this model boundary, subject to the surrounding protocol's compatibility policy.
- The `executable` default is asymmetric with the other optional fields: omission has a defined semantic value of `false`.
- Version values are strings and are not normalized or compared by this module. Version precedence belongs to the update workflow.
- A download configuration list can be empty. Consumers that require an actionable update must validate that a compatible entry exists before attempting installation.
- Optional asset configuration data should not be confused with the required top-level configuration list. They represent separate scopes of download metadata.

## Testing And Verification Guidance

Tests for integrations around this module should verify:

1. Camel-case serialization of all fields.
2. Deserialization of a message without `assets`.
3. Deserialization of an asset without `version` or `downloadConfigurations`.
4. The default value of `executable` when the field is omitted.
5. Preservation of multiple top-level and asset-level download configurations.
6. Rejection or handling of missing `toolAgentId`, `version`, or `downloadConfigurations` according to the higher-level protocol.
7. Separation between model decoding and platform-specific configuration selection.

The source file is part of the versioned `openframe_agent_lib` dependency rather than a local implementation in this repository. Changes to the wire contract should therefore be coordinated with the library version consumed by the OpenFrame client and with every producer that emits the message.

## Summary

The Models Tool Agent Update Message module is a compact, Serde-backed wire model for tool-agent and asset update instructions. `ToolAgentUpdateMessage` defines the top-level update request, while `AssetUpdate` adds optional per-asset instructions. Both rely on `DownloadConfiguration` for platform-specific artifact metadata, leaving selection, installation, concurrency, restart, and result handling to the surrounding OpenFrame client services.
