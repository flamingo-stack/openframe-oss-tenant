# Models Tool Installation Message

## Overview

The Models Tool Installation Message module defines the serialized contract used by the OpenFrame client to receive and interpret a tool-installation request. It belongs to the `openframe_agent_lib` client artifact in the OpenFrame OSS Library and is executed by this repository's client applications.

The module describes:

- The target tool and tool agent.
- The requested tool version and whether an installation is a reinstall.
- Platform-specific download options.
- Optional installation, uninstallation, and tool-agent command arguments.
- Optional secondary assets required by the tool.
- The source from which each asset is obtained.
- Platform-specific local filenames and executable metadata.

The implementation is defined in [`tool_installation_message.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_installation_message.rs).

## Module Role

A `ToolInstallationMessage` is a transport model rather than an installer. It carries installation intent from the control plane to the client. Installation services and command handlers consume the model to decide which artifacts to download, which commands to execute, and which local paths or services to manage.

The model is deliberately serializable with Serde. Its `camelCase` representation matches the wire-level message format while Rust code uses idiomatic snake_case field names.

```mermaid
flowchart LR
    ControlPlane["Control Plane"] -->|"Serialized installation message"| Client["OpenFrame Client"]
    Client --> Decode["Serde Deserialization"]
    Decode --> Model["ToolInstallationMessage"]
    Model --> Install["Tool Installation Service"]
    Model --> Assets["Asset Resolution"]
    Assets --> Download["Download And Extraction"]
    Install --> Execute["Platform Executor"]
```

## Core Types

### Tool Installation Message

`ToolInstallationMessage` is the top-level request model. Its fields are:

| Field | Type | Serialization | Purpose |
| --- | --- | --- | --- |
| `tool_agent_id` | `String` | `toolAgentId` | Identifies the tool agent receiving the installation request. |
| `tool_id` | `String` | `toolId` | Identifies the primary tool. |
| `tool_type` | `String` | `toolType` | Describes the tool category or implementation type. |
| `version` | `String` | `version` | Version requested by the message. |
| `reinstall` | `bool` | `reinstall` | Indicates whether the operation should reinstall an existing tool. |
| `download_configurations` | `Vec<DownloadConfiguration>` | `downloadConfigurations` | Lists platform or distribution-specific download rules. Defaults to an empty list when omitted. |
| `installation_command_args` | `Option<Vec<String>>` | `installationCommandArgs` | Optional arguments for the installation command. |
| `uninstallation_command_args` | `Option<Vec<String>>` | `uninstallationCommandArgs` | Optional arguments for uninstalling or replacing the tool. |
| `run_command_args` | `Vec<String>` | `runCommandArgs` | Arguments used when running the installed tool. |
| `tool_agent_id_command_args` | `Option<Vec<String>>` | `toolAgentIdCommandArgs` | Optional arguments used to pass the tool-agent identifier to a command. |
| `assets` | `Option<Vec<Asset>>` | `assets` | Optional supporting assets associated with the tool. |
| `service_name` | `Option<String>` | `serviceName` | Optional operating-system service name for service-based tools. |

Optional fields are omitted during serialization when they contain `None`. This keeps messages compact and distinguishes an absent optional capability from an explicitly supplied empty list.

### Asset

`Asset` describes a downloadable or otherwise supplied file that participates in tool installation. An asset contains:

- `id`: A stable asset identifier and the key used for version-override lookup.
- `local_filename_configuration`: Platform-specific filename mappings.
- `source`: The backend that supplies the asset.
- `path`: An optional path associated with the asset after retrieval or extraction.
- `executable`: Whether the resulting file should be treated as executable. The field defaults to `false` when omitted.
- `download_configurations`: Optional asset-specific download rules.
- `version`: An optional asset version.

Asset-specific download configurations allow an asset to override or refine the top-level tool download behavior. Because the field is optional, consumers must handle assets that inherit behavior from broader installation logic or require no download configuration.

### Local Filename Configuration

`LocalFilenameConfig` maps an operating-system identifier to the filename expected locally:

| Field | Type | Purpose |
| --- | --- | --- |
| `filename` | `String` | Filename to use on the local machine. |
| `os` | `String` | Operating-system identifier associated with the filename. |

The `matches_current_os` method delegates platform matching to the shared download-configuration logic. It returns `true` when the configuration applies to the current client operating system.

### Asset Source

`AssetSource` identifies the supported asset origin. It is serialized as an uppercase wire value:

| Rust Variant | Wire Value | Meaning |
| --- | --- | --- |
| `ToolApi` | `TOOL_API` | Retrieve the asset through the OpenFrame tool API. |
| `Github` | `GITHUB` | Retrieve the asset from GitHub. |

Unknown source values are not represented by a fallback variant in this model, so deserialization callers should treat unsupported values as a message-compatibility error.

## Version Resolution

The module exposes both the version supplied by the message and the version effective for the current client process. Effective versions are resolved through the adjacent `tool_version_overrides` functionality.

### Tool Version

`ToolInstallationMessage::effective_version` checks for a runtime or locally configured override using `tool_id`. If an override exists, it takes precedence over the message's `version`; otherwise, the original message version is returned.

### Asset Version

`Asset::original_version` returns the asset's declared version, or an empty string when the optional `version` field is absent.

`Asset::effective_version` checks for an override using the asset's `id`. If no override exists, it falls back to `original_version`.

This produces two distinct concepts:

1. **Original version**: The value received in the installation message.
2. **Effective version**: The value the client should use after applying local overrides.

```mermaid
flowchart TD
    Request["Installation Request"] --> ToolVersion["Tool Version"]
    ToolVersion --> ToolOverride{{"Tool Override Present?"}}
    ToolOverride -->|"Yes"| EffectiveTool["Effective Tool Version"]
    ToolOverride -->|"No"| MessageTool["Message Tool Version"]
    AssetVersion["Asset Version"] --> AssetOverride{{"Asset Override Present?"}}
    AssetOverride -->|"Yes"| EffectiveAsset["Effective Asset Version"]
    AssetOverride -->|"No"| OriginalAsset["Original Asset Version Or Empty String"]
```

Overrides are keyed independently for the tool and its assets. A tool override therefore does not implicitly change the effective version of every asset, and an asset override does not change the top-level tool version.

## Serialization Contract

All three structs use Serde's `rename_all = "camelCase"` convention. For example, the following conceptual payload uses wire names rather than Rust field names:

```json
{
  "toolAgentId": "agent-123",
  "toolId": "tool-456",
  "toolType": "service",
  "version": "1.2.3",
  "reinstall": false,
  "downloadConfigurations": [],
  "runCommandArgs": ["--foreground"],
  "assets": [
    {
      "id": "tool-binary",
      "localFilenameConfiguration": [
        {
          "filename": "tool",
          "os": "linux"
        }
      ],
      "source": "TOOL_API",
      "path": null,
      "executable": true,
      "version": "1.2.3"
    }
  ]
}
```

The example illustrates the shape of the contract; the module itself does not perform network access, download files, install services, or execute commands.

### Defaults And Omitted Fields

The model applies the following deserialization behavior:

- `download_configurations` defaults to an empty vector when absent.
- `Asset::executable` defaults to `false` when absent.
- `version` on `Asset` may be absent and is represented as `None`.
- Optional command arguments, assets, service names, paths, and download configurations may be absent.
- Optional fields marked with `skip_serializing_if` are omitted when they are `None`.

Consumers should not assume that an absent optional field has the same meaning as an empty vector. In particular, an absent `assets` value means no asset collection was supplied, while an empty collection, if accepted by the surrounding application, explicitly supplies no assets.

## Installation Processing Flow

The model participates in installation processing as follows:

```mermaid
sequenceDiagram
    participant Server as Control Plane
    participant Client as OpenFrame Client
    participant Handler as Installation Handler
    participant Service as Installation Service
    participant Resolver as Version And OS Resolver
    participant Executor as Platform Executor

    Server->>Client: Send ToolInstallationMessage
    Client->>Handler: Deserialize and dispatch message
    Handler->>Resolver: Select effective versions and matching configurations
    Resolver-->>Handler: Resolved tool and asset inputs
    Handler->>Service: Start installation operation
    Service->>Executor: Download, prepare, and execute installation
    Executor-->>Service: Installation outcome
    Service-->>Client: Persist or publish result
```

The exact execution policy belongs to the surrounding client services. This module supplies the data and small interpretation helpers needed by those services.

## Relationships With Client Components

The module is most closely related to these areas of the OpenFrame client:

- **Tool installation processing**: Uses `ToolInstallationMessage` as the input contract for installation requests.
- **Download configuration**: Supplies the shared operating-system matching behavior used by `LocalFilenameConfig` and the message's download configuration entries.
- **Tool version overrides**: Supplies effective-version lookup for tools and assets.
- **Tool installation results**: Represents the complementary result side of the installation lifecycle, while this module represents the request side.
- **Installed tool state**: Records the installed tool and asset state after processing has completed.
- **Tool command handling**: Uses command argument fields and asset metadata when preparing installation or runtime commands.

These relationships are architectural dependencies inferred from the model's direct imports and field responsibilities. The message model itself remains independent of platform-specific execution and persistence.

## Invariants And Consumer Responsibilities

The type definitions do not enforce all operational validity rules. Consumers should validate at the service boundary before executing an installation:

- Ensure identifiers are present and refer to the intended tool agent and tool.
- Validate that the requested or effective version is supported.
- Select a download configuration that matches the current operating system.
- Select a matching local filename before using an asset path.
- Treat executable assets according to the platform's permission and security rules.
- Avoid passing absent optional command arguments as though they were supplied.
- Resolve `AssetSource` before attempting a download.
- Handle unsupported operating systems, missing assets, and invalid source values as explicit failures.
- Coordinate reinstall behavior with running processes, service state, and installation locks.

The module does not guarantee that an asset's `path` exists, that a filename configuration matches the current platform, or that a version override is compatible with the requested tool.

## Error And Compatibility Considerations

Because the structs derive `Deserialize`, malformed payloads can fail before installation begins. Typical compatibility failures include:

- Missing required fields such as `toolAgentId`, `toolId`, `toolType`, `version`, or `runCommandArgs`.
- Invalid data types for command arguments or boolean flags.
- Unsupported `AssetSource` values.
- Unexpected field naming that does not follow the camelCase contract.
- Incompatible nested download-configuration data.

Adding new optional fields is generally more compatible than adding new required fields. Producers and consumers should preserve the existing wire names and source enum values when evolving the contract.

## Summary

The Models Tool Installation Message module is the client-side schema for tool installation intent. It combines tool metadata, command arguments, platform-specific download rules, optional assets, source selection, and version override behavior in a single Serde-compatible model. Its helpers provide deterministic decisions for effective versions and current-operating-system filename matching, while the surrounding installation services remain responsible for validation, downloading, execution, persistence, and result reporting.
