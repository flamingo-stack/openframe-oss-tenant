# Models Tool Installation Message

The Models Tool Installation Message module defines the Rust data model used by the OpenFrame client to receive and interpret a tool-installation request. It describes the target tool, requested version, installation and execution arguments, optional service metadata, and the downloadable assets required to install the tool on the current operating system.

The module is supplied by the `openframe_agent_lib` client library in OpenFrame OSS Library and is run by this repository's `openframe-client` service. The implementation is maintained in [OpenFrame OSS Library's `tool_installation_message.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_installation_message.rs).

## Module Responsibilities

The Models Tool Installation Message module has four primary responsibilities:

- Represent a complete tool-installation command as `ToolInstallationMessage`.
- Represent individual downloadable or API-provided files as `Asset`.
- Describe operating-system-specific local filenames with `LocalFilenameConfig`.
- Identify whether an asset comes from the tool API or GitHub through `AssetSource`.
- Resolve effective versions by applying tool-version overrides before installation.
- Identify whether a local filename configuration applies to the current operating system.

This module is a data-contract layer. It does not download files, execute commands, persist installation state, or perform the installation itself. Those responsibilities belong to the client services and handlers that consume this model, including the tool-installation service and the command-handling path represented in the surrounding OpenFrame client module tree.

## Architectural Context

The model sits between a remote installation request and the client-side installation pipeline. Serialization attributes make the model suitable for JSON message transport while keeping Rust field names idiomatic.

```mermaid
flowchart LR
    ControlPlane["Control Plane Installation Request"] -->|"JSON message"| Message["ToolInstallationMessage"]
    Message --> Assets["Asset Definitions"]
    Message --> Installer["Tool Installation Service"]
    Assets --> Downloader["Tool API or GitHub Download Path"]
    Installer --> Commands["Install, Uninstall, and Run Arguments"]
    Installer --> State["Installed Tool State"]
    Overrides["Tool Version Overrides"] -->|"effective version"| Message
    Overrides -->|"asset version override"| Assets
```

### Runtime Ownership

The type definitions originate in the OpenFrame OSS Library's OpenFrame client implementation. In this repository, the model is part of the client runtime rather than a standalone tenant service endpoint. The client receives the message, selects applicable configurations and assets, resolves versions, and passes the resulting values to installation orchestration.

The surrounding client modules provide the likely integration boundaries:

- A command listener and `ToolInstallationHandler` can deserialize and dispatch the request.
- The tool installation service can use the message to coordinate installation.
- Download configuration and tool API client components can select and retrieve platform-specific assets.
- Installed-tool services can record the result after installation.

The model itself remains independent of those operations and contains no network or filesystem side effects.

## Data Model

### Tool Installation Message

`ToolInstallationMessage` is the top-level command payload. Its serialized representation uses camelCase field names because the struct is annotated with `serde(rename_all = "camelCase")`.

| Field | Rust type | JSON behavior | Purpose |
|---|---|---|---|
| `toolAgentId` | `String` | Required | Identifies the tool agent or managed tool instance receiving the installation. |
| `toolId` | `String` | Required | Identifies the tool definition. It is also the key used for a tool-level version override. |
| `toolType` | `String` | Required | Identifies the category or implementation type of the tool. |
| `version` | `String` | Required | Version requested by the message before override resolution. |
| `reinstall` | `bool` | Required | Indicates whether the operation is intended as a reinstall. |
| `downloadConfigurations` | `Vec<DownloadConfiguration>` | Defaults to an empty list when absent | Describes downloadable configurations that can be selected for the current platform. |
| `installationCommandArgs` | `Option<Vec<String>>` | Omitted when absent | Optional arguments for the installation command. |
| `uninstallationCommandArgs` | `Option<Vec<String>>` | Omitted when absent | Optional arguments for removing or replacing an existing installation. |
| `runCommandArgs` | `Vec<String>` | Required | Arguments used when starting or running the installed tool. |
| `toolAgentIdCommandArgs` | `Option<Vec<String>>` | Omitted when absent | Optional arguments used to provide the tool-agent identifier to a command. |
| `assets` | `Option<Vec<Asset>>` | Omitted when absent | Optional list of auxiliary files or binaries required by the installation. |
| `serviceName` | `Option<String>` | Omitted when absent | Optional operating-system service name associated with the tool. |

The required `runCommandArgs` field is distinct from optional installation and uninstallation arguments. A message can therefore describe a tool that has a required execution command without supplying separate lifecycle command arguments.

### Asset

`Asset` represents a file or auxiliary artifact associated with a tool installation.

| Field | Rust type | JSON behavior | Purpose |
|---|---|---|---|
| `id` | `String` | Required | Identifies the asset and is used as the key for asset-level version overrides. |
| `localFilenameConfiguration` | `Vec<LocalFilenameConfig>` | Required | Maps operating systems to the local filename expected after download or extraction. |
| `source` | `AssetSource` | Required | Selects the upstream source type. |
| `path` | `Option<String>` | Encoded as `null` when absent | Optional path within an archive or asset layout. |
| `executable` | `bool` | Defaults to `false` when absent | Indicates whether the resulting local file should be treated as executable. |
| `downloadConfigurations` | `Option<Vec<DownloadConfiguration>>` | Omitted when absent | Optional asset-specific platform and download rules. |
| `version` | `Option<String>` | Omitted when absent | Original asset version supplied by the message. |

An asset's `executable` flag is deliberately defaulted to `false`, which makes non-executable data files safe when older messages do not include the field.

### Local Filename Configuration

`LocalFilenameConfig` maps a filename to an operating-system identifier:

- `filename` is the local name to use.
- `os` identifies the target operating system using the same operating-system matching convention as download configuration.

`matches_current_os()` delegates to the shared current-operating-system check. It returns `true` when the configuration's `os` value applies to the machine running the client.

### Asset Source

`AssetSource` is a serialized enum with two wire values:

| Rust variant | Wire value | Meaning |
|---|---|---|
| `ToolApi` | `TOOL_API` | Retrieve the asset through the tool API path. |
| `Github` | `GITHUB` | Retrieve the asset from GitHub. |

The wire values are uppercase and are explicitly defined with Serde rename attributes. Consumers should not substitute Rust variant names in JSON payloads.

## Version Resolution

The module exposes both the original version from the message and the effective version after applying runtime overrides.

### Tool Version Resolution

`ToolInstallationMessage::effective_version()` looks up an override using `tool_id`. If an override exists, it takes precedence over the message's `version`; otherwise, the message version is returned.

### Asset Version Resolution

`Asset::original_version()` returns the asset's optional `version` as a string slice. When no version is present, it returns an empty string rather than an optional value.

`Asset::effective_version()` looks up an override using the asset's `id`. The precedence is:

1. An override for the asset identifier.
2. The asset's original `version` value.
3. An empty string when the asset has no version and no override.

This means an asset can inherit a version from the message producer while still allowing a deployment-specific override for a particular asset.

```mermaid
flowchart TD
    Start["Resolve requested version"] --> Scope{{"Tool or asset?"}}
    Scope -->|"Tool"| ToolLookup["Look up override by toolId"]
    Scope -->|"Asset"| AssetLookup["Look up override by asset id"]
    ToolLookup --> ToolOverride{{"Override found?"}}
    ToolOverride -->|"Yes"| ToolVersion["Use override"]
    ToolOverride -->|"No"| MessageVersion["Use message version"]
    AssetLookup --> AssetOverride{{"Override found?"}}
    AssetOverride -->|"Yes"| AssetVersion["Use override"]
    AssetOverride -->|"No"| OriginalVersion["Use original asset version or empty string"]
```

Version resolution is intentionally separated from installation. The model reports the value that downstream orchestration should use; it does not mutate the serialized request.

## Operating-System Selection

Operating-system selection occurs at two levels:

1. `DownloadConfiguration` values on the installation message describe platform-specific download choices.
2. `LocalFilenameConfig` values on each asset describe the local filename for a platform.

The `LocalFilenameConfig::matches_current_os()` method delegates to the shared `is_current_os` helper imported from the download-configuration model. This keeps platform matching consistent between download selection and filename selection.

A typical selection flow is:

```mermaid
sequenceDiagram
    participant Handler as "Command Handler"
    participant Model as "ToolInstallationMessage"
    participant Selector as "Platform Selector"
    participant Asset as "Asset"
    participant Installer as "Tool Installation Service"
    Handler->>Model: Deserialize camelCase payload
    Model-->>Selector: Expose download configurations and assets
    Selector->>Asset: Test local filename configurations
    Asset-->>Selector: Return matching filename
    Selector->>Model: Resolve effective versions
    Model-->>Installer: Provide selected installation inputs
    Installer-->>Handler: Report installation outcome
```

The module does not specify a fallback filename when no `LocalFilenameConfig` matches. A caller must decide how to handle an unsupported operating system or an incomplete asset definition.

## Serialization Contract

The data contract has several compatibility characteristics:

- Struct fields use camelCase in JSON, including `toolAgentId`, `downloadConfigurations`, and `serviceName`.
- Missing `downloadConfigurations` on `ToolInstallationMessage` becomes an empty vector.
- Missing `executable` on `Asset` becomes `false`.
- Optional command arguments, assets, service names, asset download configurations, and asset versions are omitted during serialization when they are not present.
- `Asset.path` is optional but is not marked with `skip_serializing_if`; serializers may therefore emit a null value when it is absent.
- `AssetSource` uses the exact values `TOOL_API` and `GITHUB`.

These rules allow newer producers to add optional installation details without requiring every consumer to populate them, while preserving explicit required fields for tool identity and execution.

## Installation Data Flow

```mermaid
flowchart TD
    Request["Installation Request"] --> Decode["Deserialize ToolInstallationMessage"]
    Decode --> Configs["Select matching download configuration"]
    Decode --> AssetList["Inspect optional asset list"]
    AssetList --> Filename["Select matching local filename"]
    Configs --> Version["Resolve effective tool version"]
    AssetList --> AssetVersion["Resolve effective asset versions"]
    Version --> Plan["Build installation plan"]
    AssetVersion --> Plan
    Filename --> Plan
    Decode --> Args["Collect lifecycle and run arguments"]
    Args --> Plan
    Plan --> Execute["Client-side installation orchestration"]
    Execute --> Result["Installation result and installed-tool state"]
```

## Integration Guidance

Consumers should apply the following practices:

- Treat `tool_agent_id` and `tool_id` as distinct identifiers. The former identifies the managed instance, while the latter identifies the tool definition.
- Call `effective_version()` when selecting the version to install rather than reading `version` directly.
- Call `Asset::effective_version()` for every asset that participates in the installation.
- Use `original_version()` when diagnostics need to distinguish the server-provided value from an override.
- Filter `LocalFilenameConfig` values with `matches_current_os()` before constructing local paths.
- Honor the `AssetSource` value when choosing between tool API retrieval and GitHub retrieval.
- Treat absent optional command vectors as “no command-specific arguments,” not as malformed input.
- Preserve the distinction between absent assets and an empty asset list when higher-level logic needs to distinguish “not specified” from “specified but empty.”
- Validate that a usable platform configuration exists before starting an installation, because this model does not perform fallback selection.

## Error and Edge-Case Considerations

The model is intentionally permissive in several areas, so validation belongs to its callers:

- Empty strings are accepted by the Rust field types for identifiers and versions.
- The asset version fallback is an empty string when no version is supplied.
- Multiple local filename configurations may be supplied; the caller must define behavior if more than one matches.
- No matching operating-system configuration is represented as a boolean result from the matcher rather than as a typed error.
- The enum rejects unknown `AssetSource` wire values during deserialization unless a higher-level compatibility layer handles them first.
- Optional assets may be absent, so installation code must not assume that an asset list exists.
- Version overrides are external to the message and can change the effective installation target without changing the payload itself.

## Component Reference

| Component | Role |
|---|---|
| `ToolInstallationMessage` | Top-level installation command and tool metadata. |
| `Asset` | Downloadable or auxiliary installation artifact. |
| `LocalFilenameConfig` | Operating-system-specific local filename mapping. |
| `AssetSource` | Wire-level source selector for tool API or GitHub. |
| `effective_version` on `ToolInstallationMessage` | Applies a tool-level version override. |
| `original_version` on `Asset` | Returns the server-provided asset version or an empty string. |
| `effective_version` on `Asset` | Applies an asset-level version override. |
| `matches_current_os` on `LocalFilenameConfig` | Tests whether a filename mapping applies to the current operating system. |

## Source And Ownership

This module is implemented by the OpenFrame OSS Library and consumed at runtime by the OpenFrame client distributed with OpenFrame OSS Tenant. The authoritative source is the pinned source file linked in the introduction. Changes to the message shape, wire names, source enum values, or version-resolution behavior should be reviewed as client protocol changes because they can affect both message producers and installation consumers.
