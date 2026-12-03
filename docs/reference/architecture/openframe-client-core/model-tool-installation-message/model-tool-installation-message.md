# Model Tool Installation Message

The Model Tool Installation Message module defines the wire model used by the OpenFrame client to receive instructions for installing or reinstalling a managed tool and its related assets. It is implemented in the OpenFrame OSS Library and consumed at runtime by the OpenFrame client included in OpenFrame OSS Tenant.

The model is deliberately focused on transport and normalization concerns: it describes the target tool, platform-specific download options, command arguments, optional service metadata, and the assets needed to complete installation. It also exposes helpers for selecting effective versions and matching local filenames to the current operating system.

## Module Provenance

The implementation is provided by the `openframe_agent_lib` Rust artifact from OpenFrame OSS Library, pinned by OpenFrame OSS Tenant through the library dependency line for version `v0.0.5`. The source file is available at [tool_installation_message.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_installation_message.rs).

This module is a data contract rather than an installation executor. Installation behavior is performed by client-side services after a message has been decoded. The message provides those services with the identifiers, versions, assets, paths, and command parameters required to perform the operation.

## Responsibilities

The Model Tool Installation Message module is responsible for:

- Representing a tool installation or reinstallation request.
- Preserving the tool-agent and tool identifiers used to correlate an operation.
- Carrying tool-level download configurations and optional command arguments.
- Describing zero or more installable assets and each asset's source.
- Selecting an effective tool or asset version when a version override exists.
- Representing platform-specific local filenames and determining whether one applies to the current operating system.
- Encoding asset sources as the wire values `TOOL_API` and `GITHUB`.

It does not download files, execute commands, validate permissions, stop services, or persist installation state.

## Architectural Position

The message sits at the boundary between control-plane instructions and client-side tool-management execution. A server-side workflow produces or forwards the message, the OpenFrame client deserializes it, and tool installation components interpret the model to retrieve and install the requested software.

```mermaid
flowchart LR
    ControlPlane["Control Plane"] -->|"Installation Message"| Client["OpenFrame Client"]
    Client --> Decode["Deserialize Tool Installation Message"]
    Decode --> Resolve["Resolve Effective Versions and Platform Assets"]
    Resolve --> Download["Download Tool or Assets"]
    Download --> Execute["Execute Installation Commands"]
    Execute --> State["Record Installation Outcome"]
```

The model itself is shared library code. In this repository, the relevant runtime boundary is the client artifact that consumes the OpenFrame OSS Library's `openframe_agent_lib` implementation.

## Data Model

### Tool Installation Message

`ToolInstallationMessage` is the top-level request object. Rust serialization uses camel-case field names, so the wire representation uses names such as `toolAgentId`, `toolId`, `toolType`, and `downloadConfigurations`.

| Field | Type | Wire Behavior | Purpose |
| --- | --- | --- | --- |
| `tool_agent_id` | `String` | Required, serialized as `toolAgentId` | Identifies the managed tool agent associated with the request. |
| `tool_id` | `String` | Required, serialized as `toolId` | Identifies the tool being installed. |
| `tool_type` | `String` | Required, serialized as `toolType` | Describes the tool category or implementation type. |
| `version` | `String` | Required | Requested tool version before override resolution. |
| `reinstall` | `bool` | Required | Indicates whether the operation is a reinstall. |
| `download_configurations` | `Vec<DownloadConfiguration>` | Defaults to an empty list when absent; serialized as `downloadConfigurations` | Platform or distribution-specific download definitions. |
| `installation_command_args` | `Option<Vec<String>>` | Omitted when absent; serialized as `installationCommandArgs` | Arguments supplied to the installation command. |
| `uninstallation_command_args` | `Option<Vec<String>>` | Omitted when absent; serialized as `uninstallationCommandArgs` | Arguments associated with removing an existing installation. |
| `run_command_args` | `Vec<String>` | Required | Arguments used when starting or running the installed tool. |
| `tool_agent_id_command_args` | `Option<Vec<String>>` | Omitted when absent; serialized as `toolAgentIdCommandArgs` | Optional arguments used to pass the tool-agent identifier to a command. |
| `assets` | `Option<Vec<Asset>>` | Omitted when absent; serialized as `assets` | Optional supporting files or binaries required by the installation. |
| `service_name` | `Option<String>` | Omitted when absent; serialized as `serviceName` | Optional operating-system service name. |

The distinction between an absent optional field and an empty required collection is significant. `download_configurations` and `run_command_args` are always represented in the Rust model, while optional command arguments, assets, and service metadata may be omitted from the serialized message.

### Asset

`Asset` describes a file associated with the tool installation. Assets can be independently versioned, platform-filtered, sourced from the tool API or GitHub, and marked executable.

| Field | Type | Wire Behavior | Purpose |
| --- | --- | --- | --- |
| `id` | `String` | Required | Identifies the asset and is also used for version override lookup. |
| `local_filename_configuration` | `Vec<LocalFilenameConfig>` | Required, serialized as `localFilenameConfiguration` | Maps operating systems to local filenames. |
| `source` | `AssetSource` | Required | Selects the upstream source category for the asset. |
| `path` | `Option<String>` | Serialized as `path` when present | Provides an optional path associated with the asset. |
| `executable` | `bool` | Defaults to `false` when absent | Marks whether the downloaded asset should be treated as executable. |
| `download_configurations` | `Option<Vec<DownloadConfiguration>>` | Omitted when absent; serialized as `downloadConfigurations` | Provides asset-specific download rules. |
| `version` | `Option<String>` | Omitted when absent | Stores the asset's original requested version. |

An asset's download configuration is independent from the message-level list. This allows a tool request to provide common defaults while also specifying asset-specific download behavior.

### Local Filename Configuration

`LocalFilenameConfig` associates a filename with an operating-system identifier:

| Field | Type | Wire Behavior | Purpose |
| --- | --- | --- | --- |
| `filename` | `String` | Required | Local filename to use for the asset. |
| `os` | `String` | Required | Operating-system identifier used for matching. |

The `matches_current_os` helper delegates to the shared operating-system matcher. It returns `true` when the configuration's `os` value represents the current client platform.

### Asset Source

`AssetSource` is an enum with two serialized values:

| Rust Variant | Wire Value | Meaning |
| --- | --- | --- |
| `ToolApi` | `TOOL_API` | Retrieve the asset through the tool API path. |
| `Github` | `GITHUB` | Retrieve the asset from GitHub-based distribution metadata or storage. |

The enum uses explicit serde rename values. Consumers should therefore send or expect the uppercase wire values rather than Rust variant names.

## Version Resolution

The model exposes two layers of version information:

1. The original version supplied in the message.
2. The effective version after applying a configured override, when one exists.

### Tool Version

`ToolInstallationMessage::effective_version` looks up an override using `tool_id`. If an override is found, it returns that value; otherwise, it returns the message's `version`.

```mermaid
flowchart TD
    Start["Tool Installation Message"] --> Lookup["Look Up Override by toolId"]
    Lookup --> Found{"Override Found?"}
    Found -->|"Yes"| Override["Use Override Version"]
    Found -->|"No"| Requested["Use Requested version"]
    Override --> Result["Effective Tool Version"]
    Requested --> Result
```

The returned value is a borrowed string, so the helper does not allocate a new version string. The override lookup is performed at call time, meaning callers should use the helper wherever the installation decision needs the effective version rather than assuming that `version` is final.

### Asset Version

`Asset::original_version` returns the asset's optional `version`, or an empty string when no version was provided. `Asset::effective_version` performs an override lookup using the asset `id`; if no override is found, it falls back to `original_version`.

Consequently, an asset without a declared version has an effective version of an empty string unless an override is configured for its identifier.

## Operating-System Selection

Platform selection occurs in two related areas:

- `LocalFilenameConfig::matches_current_os` determines whether a filename mapping applies to the running client.
- `DownloadConfiguration` values, referenced by this model, provide the broader platform-specific download selection used by the client.

A typical asset-selection flow is:

```mermaid
flowchart TD
    Message["Decoded Tool Installation Message"] --> Assets["Read Optional Assets"]
    Assets --> Configs["Read Local Filename Configurations"]
    Configs --> Match{"Configuration Matches Current OS?"}
    Match -->|"Yes"| Filename["Select Local Filename"]
    Match -->|"No"| Next["Try Next Configuration"]
    Next --> Configs
    Filename --> Source["Resolve Asset Source and Download Configuration"]
```

The model does not define fallback ordering beyond preserving the supplied vector order. Code that consumes the model should apply its own documented selection policy when multiple configurations match or when no configuration matches.

## Installation Processing Flow

The model participates in a larger client-side process. The following flow describes the responsibilities visible from the model contract without asserting implementation details outside the supplied component code:

```mermaid
sequenceDiagram
    participant Server as Control Plane
    participant Client as OpenFrame Client
    participant Model as Installation Model
    participant Source as Asset Source
    participant Installer as Installer
    Server->>Client: Send installation request
    Client->>Model: Deserialize camelCase payload
    Client->>Model: Resolve effective tool and asset versions
    Client->>Model: Select current OS filename configuration
    Client->>Source: Retrieve tool or asset
    Source-->>Client: Return downloaded content
    Client->>Installer: Apply command arguments and install content
    Installer-->>Client: Return installation result
```

The `ToolInstallationMessage` type is the input contract for this flow. Installation results are represented by a separate model and are not part of this module's data structures.

## Serialization Contract

The Rust structs derive `Serialize` and `Deserialize`, and the top-level structs use `#[serde(rename_all = "camelCase")]`. Important serialization rules are:

- Required scalar fields must be present for successful deserialization.
- `download_configurations` on `ToolInstallationMessage` defaults to an empty vector when absent.
- `Asset::executable` defaults to `false` when absent.
- Optional fields marked with `skip_serializing_if = "Option::is_none"` are omitted when they contain no value.
- `AssetSource` uses explicit uppercase enum values.
- The model preserves the order of vectors such as command arguments, download configurations, assets, and filename configurations.

A representative payload shape is shown below. It is illustrative and uses only fields defined by the model.

```json
{
  "toolAgentId": "agent-123",
  "toolId": "tool-456",
  "toolType": "remote-management",
  "version": "1.2.3",
  "reinstall": false,
  "downloadConfigurations": [],
  "installationCommandArgs": ["--silent"],
  "runCommandArgs": ["--start"],
  "assets": [
    {
      "id": "tool-helper",
      "localFilenameConfiguration": [
        {
          "filename": "tool-helper.exe",
          "os": "windows"
        }
      ],
      "source": "TOOL_API",
      "executable": true
    }
  ]
}
```

The example is not a complete validation specification. In particular, accepted operating-system names, download configuration fields, and command semantics are defined by the corresponding client models and consuming services.

## Public API Summary

| Component | Role |
| --- | --- |
| `ToolInstallationMessage` | Top-level installation or reinstallation request. |
| `ToolInstallationMessage::effective_version` | Returns the requested tool version after applying a tool-id override. |
| `Asset` | Describes an auxiliary or primary installation asset. |
| `Asset::original_version` | Returns the declared asset version or an empty string. |
| `Asset::effective_version` | Returns the asset version after applying an asset-id override. |
| `LocalFilenameConfig` | Associates an operating-system identifier with a local filename. |
| `LocalFilenameConfig::matches_current_os` | Tests whether the filename configuration applies to the current platform. |
| `AssetSource` | Enumerates the supported asset source categories. |

## Integration Considerations

### Version Overrides

Consumers should use `effective_version` for download and installation decisions. Reading `version` or `Asset::version` directly bypasses the override mechanism represented by this module.

### Optional Assets

`assets: None` means that no asset list was supplied. An explicitly supplied empty list is distinct at the serialization level and may communicate that the request has no assets. Consumers should preserve that distinction if it affects installation behavior.

### Command Arguments

Command argument vectors are modeled as already-tokenized strings. The model does not perform shell quoting, escaping, interpolation, or validation. A caller that executes these arguments must pass them through the appropriate platform-specific execution boundary rather than treating the vector as a single shell command.

### Platform Matching

A filename configuration should be selected only after checking `matches_current_os`. Avoid assuming that the first filename entry is portable across operating systems.

### Source Handling

`AssetSource` identifies the source category but does not download the asset. Source-specific retrieval, authentication, archive handling, and integrity checks belong to the consuming client services.

## Error And Edge-Case Guidance

The model itself does not return a result type from its helper methods, so callers should account for these cases explicitly:

- A missing tool version override falls back to the message's requested version.
- A missing asset version produces an empty original and effective version unless overridden.
- No local filename configuration may match the current operating system.
- Multiple configurations may match; the consuming service must define selection behavior.
- Optional command arguments and service metadata may be absent.
- An absent assets field means the consumer must not assume that an asset collection exists.
- Unknown or malformed wire values can cause deserialization failure before installation processing begins.

## Testing Focus

Tests for consumers of this module should cover:

1. Deserialization of camelCase payloads with all required fields.
2. Omission of optional fields and defaulting of download configurations and executable flags.
3. Serialization omission for `None` optional values.
4. Explicit encoding and decoding of `TOOL_API` and `GITHUB`.
5. Tool and asset version override precedence.
6. Asset version fallback when `version` is absent.
7. Current-operating-system matching for local filenames.
8. Preservation of command-argument and configuration ordering.
9. Handling of no matching filename configuration.
10. Distinguishing an omitted asset list from an explicitly empty asset list where the consuming workflow requires it.

## Boundaries And Non-Responsibilities

The Model Tool Installation Message module does not own:

- Network transport or message delivery.
- Authentication to the control plane, tool API, or GitHub.
- Downloading or extracting archives.
- Installation, update, uninstall, or process-management behavior.
- Service registration or restart coordination.
- Tool state persistence and result publication.
- Validation of command safety or platform permissions.

These boundaries keep the model reusable across the client workflows that interpret the same installation contract.

## Summary

The Model Tool Installation Message module is the typed installation contract for OpenFrame client tool operations. It combines tool identity, requested versions, command arguments, optional service metadata, platform-specific download rules, and asset descriptions. Its helper methods centralize two important normalization rules: configured version overrides take precedence over message versions, and local filenames are selected through current-operating-system matching. The implementation is supplied by OpenFrame OSS Library and runs as part of the OpenFrame client in OpenFrame OSS Tenant.
