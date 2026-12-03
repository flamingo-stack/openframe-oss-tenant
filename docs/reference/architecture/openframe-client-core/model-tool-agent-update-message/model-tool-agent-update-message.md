# Model Tool Agent Update Message

## Overview

The Model Tool Agent Update Message module defines the wire-format data structures used to describe updates for a tool agent and its associated assets. It is implemented in the OpenFrame OSS Library Rust client and consumed at runtime by the OpenFrame client included in OpenFrame OSS Tenant.

The module contains two serializable models:

- `ToolAgentUpdateMessage`, the top-level update command for one tool agent.
- `AssetUpdate`, an optional per-asset update embedded in the command.

The models are data contracts rather than an update executor. They carry identity, target versions, platform-specific download configuration, and executable-file metadata. Update orchestration belongs to surrounding client services such as the Tool Agent Update Service and tool-updater components.

## Source And Ownership

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library version `v0.0.5`. The source is maintained outside this repository:

[Tool Agent Update Message source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_agent_update_message.rs)

Within the OpenFrame OSS Tenant runtime, this model is part of the Rust `openframe-client` application and participates in the client-side tool update flow.

## Responsibilities

The module is responsible for:

1. Representing the tool agent identifier and requested agent version.
2. Carrying one or more `DownloadConfiguration` values for selecting a compatible download.
3. Optionally describing asset-level updates.
4. Preserving the JSON field naming convention expected by the wire protocol.
5. Providing Serde serialization and deserialization for message transport.

The module does not download files, compare versions, install assets, restart tools, or publish results. Those concerns are handled by neighboring client models and services.

## Architecture Overview

`ToolAgentUpdateMessage` is the envelope. It owns the agent-level update information and optionally contains a collection of `AssetUpdate` records. Each asset record can provide its own version and download configurations, allowing the message to express both a broad agent update and more specific asset instructions.

```mermaid
flowchart TD
    Source["Remote Update Command"] --> Envelope["ToolAgentUpdateMessage"]
    Envelope --> Agent["Tool Agent Identity and Version"]
    Envelope --> Configs["Agent Download Configurations"]
    Envelope --> Assets["Optional AssetUpdate Collection"]
    Assets --> Asset["Asset Identity and Version"]
    Assets --> AssetConfigs["Optional Asset Download Configurations"]
    Configs --> Selector["Download Configuration Selection"]
    AssetConfigs --> Selector
    Selector --> Updater["Client Tool Update Flow"]
```

## Data Model

### Tool Agent Update Message

`ToolAgentUpdateMessage` has four public fields:

| Field | Rust type | Wire name | Meaning |
| --- | --- | --- | --- |
| `tool_agent_id` | `String` | `toolAgentId` | Identifies the tool agent to update. |
| `version` | `String` | `version` | Target version for the tool agent. |
| `download_configurations` | `Vec<DownloadConfiguration>` | `downloadConfigurations` | Required list of download options or platform configurations for the agent update. |
| `assets` | `Option<Vec<AssetUpdate>>` | `assets` | Optional asset-specific update instructions. |

The collection of download configurations is required by the Rust type and is represented as an array on the wire. The `assets` field is optional and can be omitted when the update has no asset-level instructions.

### Asset Update

`AssetUpdate` describes one asset belonging to the tool agent:

| Field | Rust type | Wire name | Meaning |
| --- | --- | --- | --- |
| `asset_id` | `String` | `assetId` | Identifies the asset to update. |
| `version` | `Option<String>` | `version` | Optional target version for the asset. |
| `executable` | `bool` | `executable` | Indicates whether the asset is executable. Defaults to `false` when absent during deserialization. |
| `download_configurations` | `Option<Vec<DownloadConfiguration>>` | `downloadConfigurations` | Optional asset-specific download options. |

Asset-level download configurations are independent from the required agent-level list. A consumer should therefore distinguish between an omitted asset list, an asset with no asset-specific configurations, and an asset with an explicitly supplied list.

## Serialization Contract

Both structures use Serde with `rename_all = "camelCase"`. Rust field names are consequently converted to camelCase in serialized and deserialized payloads:

```json
{
  "toolAgentId": "agent-123",
  "version": "4.2.0",
  "downloadConfigurations": [],
  "assets": [
    {
      "assetId": "asset-456",
      "version": "4.2.0",
      "executable": true,
      "downloadConfigurations": []
    }
  ]
}
```

The example shows the field naming and nesting contract. The concrete shape of each entry in `downloadConfigurations` is defined by the `DownloadConfiguration` model imported from the client model package; this module only stores those values.

### Optionality And Defaults

The wire contract has several deliberate distinctions:

- `assets` may be absent or present with an array of asset updates.
- An asset `version` may be absent when the update does not specify an asset-level target version.
- Asset `downloadConfigurations` may be absent when the agent-level configurations are sufficient or when another layer supplies the download information.
- `executable` is a non-optional boolean and uses `#[serde(default)]`, so an omitted field deserializes to `false`.
- `downloadConfigurations` on `ToolAgentUpdateMessage` is non-optional and must be represented as a vector.

These distinctions allow the receiver to tell the difference between required envelope data and optional per-asset overrides without introducing sentinel strings or nullable booleans.

## Component Interaction

The models sit between message transport and update orchestration. The transport layer deserializes an incoming payload into `ToolAgentUpdateMessage`. The update service can then inspect the agent identity, target version, and optional asset records before selecting an appropriate download configuration and invoking platform-specific update logic.

```mermaid
sequenceDiagram
    participant Transport as "Message Transport"
    participant Model as "ToolAgentUpdateMessage"
    participant Service as "Tool Agent Update Service"
    participant Selector as "Configuration Selector"
    participant Updater as "Tool Updater"

    Transport->>Model: Deserialize camelCase payload
    Model-->>Service: Provide typed update envelope
    Service->>Service: Inspect agent and asset targets
    Service->>Selector: Select compatible download configuration
    Selector-->>Service: Return selected configuration
    Service->>Updater: Apply agent or asset update
    Updater-->>Service: Report update outcome
```

The sequence describes the module's architectural position. The model itself performs only serialization and deserialization; it does not initiate any of the calls shown after the typed envelope is produced.

## Update Processing Flow

A consumer can process the message in the following order:

1. Deserialize the incoming payload.
2. Validate or resolve `toolAgentId` and the target `version` at the service layer.
3. Select a compatible entry from `downloadConfigurations`.
4. If `assets` is present, evaluate each `AssetUpdate` independently.
5. Prefer an asset-specific version or configuration when the update policy supports overrides.
6. Use the `executable` flag to apply the correct installation and launch treatment.
7. Delegate downloading, replacement, restart, and result publication to the update services.

```mermaid
flowchart TD
    Receive["Receive Payload"] --> Decode["Deserialize ToolAgentUpdateMessage"]
    Decode --> Validate["Validate Agent Identity and Target"]
    Validate --> AgentConfig["Resolve Agent Download Configuration"]
    AgentConfig --> HasAssets{{"Assets Present?"}}
    HasAssets -->|"No"| ApplyAgent["Apply Agent Update"]
    HasAssets -->|"Yes"| Iterate["Process Each AssetUpdate"]
    Iterate --> AssetVersion["Resolve Optional Asset Version"]
    AssetVersion --> AssetConfig["Resolve Optional Asset Configuration"]
    AssetConfig --> Executable["Apply Executable Metadata"]
    Executable --> ApplyAsset["Apply Asset Update"]
    ApplyAgent --> Result["Publish Update Result"]
    ApplyAsset --> Result
```

## Compatibility And Versioning

The message carries target versions as strings. This module does not define comparison rules, normalization, downgrade policy, or compatibility checks. Consumers should apply the client version-comparison and update-policy logic appropriate to the agent or asset being processed.

`DownloadConfiguration` values provide the input for platform and installation selection, but this module does not interpret them. Platform matching, download, extraction, replacement, locking, restart handling, and rollback remain outside the data model.

## Error Handling Considerations

Because the structures derive `Deserialize`, malformed payloads can fail during decoding before update processing begins. Typical service-level checks should include:

- Missing or empty agent and asset identifiers.
- An empty or unusable agent-level download configuration list.
- Unsupported platform or installation configuration.
- Missing asset version when the selected update policy requires one.
- Invalid combinations of executable metadata and installation behavior.

The `executable` default is intentionally permissive for backward-compatible payloads: omission means `false`, not an input error. Whether a missing optional version or asset configuration is acceptable depends on the surrounding update service's policy.

## Relationship To Neighboring Client Concerns

The module's responsibilities align with the broader OpenFrame client structure:

- Tool update services consume typed update information and coordinate the update operation.
- Download configuration models describe candidate artifacts and installation characteristics.
- Tool installation and updater components perform file and process operations.
- Tool connection and installed-tool models represent the tool's runtime and inventory state.
- Delivery and result models are used by the surrounding client flow to acknowledge or report processing outcomes.

Those concerns are intentionally not duplicated here. `ToolAgentUpdateMessage` and `AssetUpdate` remain focused on the update command's transport representation.

## Testing Guidance

Tests for this module should focus on contract behavior rather than downloading or installation:

1. Serialize a complete message and verify camelCase field names.
2. Deserialize a message with no `assets` field.
3. Deserialize an asset without `version` or `downloadConfigurations`.
4. Deserialize an asset without `executable` and verify that it becomes `false`.
5. Verify that multiple asset records retain their order.
6. Verify that agent-level and asset-level download configuration arrays remain distinct.
7. Reject malformed values that cannot be represented by the declared Rust types.

## Summary

The Model Tool Agent Update Message module is the typed boundary for tool-agent update instructions. `ToolAgentUpdateMessage` supplies the update envelope, while `AssetUpdate` supplies optional per-asset overrides. Serde camelCase mapping makes the Rust structures interoperable with the client message protocol, and explicit optionality preserves the difference between agent-wide defaults and asset-specific instructions. Operational update behavior belongs to the services and platform components that consume these models.
