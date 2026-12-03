# Model Download Configuration

## Introduction

The Model Download Configuration module defines the platform-specific metadata needed to download and install an OpenFrame client or tool asset. It is implemented in the `openframe_agent_lib` artifact from the OpenFrame OSS Library and is executed by this repository's OpenFrame client.

The module has two responsibilities:

- Represent a serialized download record, including the operating system, source URL, local file names, installation mode, and optional platform constraints.
- Resolve small pieces of installation policy locally, such as whether an archive must be extracted as a folder, whether a configuration applies to the current operating system, and whether a version override can be applied to its URL.

Source implementation: [download_configuration.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/download_configuration.rs).

## Module Position

Model Download Configuration is a data-model module in the Rust OpenFrame client. It does not perform network access, archive extraction, file writes, or installation itself. Those operations are delegated to higher-level client services, particularly the GitHub download service and tool installation flows.

The model is consumed at runtime through the `openframe_agent_lib` artifact, pinned by this repository to version `v0.0.5` of the Cargo package `openframe_agent_lib`.

```mermaid
flowchart LR
    ConfigSource["Serialized download metadata"] --> Model["DownloadConfiguration"]
    Model --> Selection["OS and version selection"]
    Model --> Download["Download and extraction service"]
    Model --> Install["Tool or client installation"]
    OsModel["OsVersionNumber"] --> Model
```

## Responsibilities and Boundaries

### In Scope

- Deserialize and serialize download configuration records using the module's wire-format conventions.
- Select a standard, GUI application, or service installation type.
- Identify configurations intended for Windows, macOS, or Linux.
- Detect target file names that represent paths inside an archive.
- Apply a version substitution to a download URL without mutating the original configuration.
- Parse optional minimum operating-system versions without rejecting an otherwise usable record when the value is blank or malformed.

### Out of Scope

- Downloading bytes from `link`.
- Verifying checksums or signatures.
- Extracting archives.
- Registering a service or application bundle.
- Choosing a configuration from a collection.
- Persisting configuration records.

## Architecture Overview

The module is intentionally small and policy-oriented. `DownloadConfiguration` stores the metadata, while `InstallationType` describes how a resolved asset should be installed. The helper methods expose decisions needed by download and installation orchestration without coupling this model to platform-specific executors.

```mermaid
flowchart TD
    Input["Download record"] --> Deserialize["Serde deserialization"]
    Deserialize --> Configuration["DownloadConfiguration"]
    Configuration --> OsCheck["matches_current_os()"]
    Configuration --> ExtractionCheck["is_folder_extraction()"]
    Configuration --> VersionResolution["with_version_override()"]
    OsCheck --> Installer["Platform-aware installer"]
    ExtractionCheck --> Extractor["Archive extraction decision"]
    VersionResolution --> Downloader["Resolved download URL"]
    Installer --> Result["Installed asset"]
    Extractor --> Result
    Downloader --> Result
```

## Data Model

### InstallationType

`InstallationType` is a serialized enum with three variants:

| Variant | Wire value | Meaning |
| --- | --- | --- |
| `Standard` | `STANDARD` | Default installation behavior for a normal executable or package. |
| `GuiApp` | `GUI_APP` | Installation behavior for a graphical application bundle or equivalent. |
| `Service` | `SERVICE` | Installation behavior for a system service. |

The enum derives `Default`, and `Standard` is the default variant. It uses `SCREAMING_SNAKE_CASE` for serialization and deserialization.

### DownloadConfiguration

`DownloadConfiguration` uses `camelCase` field names on the wire and contains the following fields:

| Rust field | Wire name | Type | Default or optional behavior |
| --- | --- | --- | --- |
| `os` | `os` | `String` | Required operating-system identifier. |
| `file_name` | `fileName` | `String` | Required source file or archive name. |
| `target_file_name` | `targetFileName` | `String` | Required target name. Also accepts `agentFileName` and `assetFileName` as deserialization aliases. |
| `link` | `link` | `String` | Required download URL or source link. |
| `installation_type` | `installationType` | `InstallationType` | Defaults to `STANDARD` when omitted. |
| `bundle_id` | `bundleId` | `Option<String>` | Optional application bundle identifier. Omitted when absent during serialization. |
| `service_name` | `serviceName` | `Option<String>` | Optional service name. Omitted when absent during serialization. |
| `min_os_version` | `minOsVersion` | `Option<OsVersionNumber>` | Optional minimum operating-system version. Blank and invalid string values are treated as absent. |

The `bundle_id` and `service_name` fields are useful for platform-specific installation modes. The model stores them but does not interpret or apply them itself.

## Wire Format

A representative serialized record has this shape:

```json
{
  "os": "windows",
  "fileName": "openframe-client.zip",
  "targetFileName": "openframe-client/openframe-client.exe",
  "link": "https://downloads.example.invalid/openframe-client-1.2.3.zip",
  "installationType": "SERVICE",
  "serviceName": "OpenFrameClient",
  "minOsVersion": "10.0.19045"
}
```

The URL in this example is illustrative only and is not a verified project endpoint. The model accepts the string; a higher-level download service is responsible for validating and using the actual source.

### Compatibility Aliases

For deserialization, `target_file_name` accepts all of the following wire names:

- `targetFileName`, the canonical camel-case field name.
- `agentFileName`, a legacy or agent-oriented name.
- `assetFileName`, an asset-oriented name.

Serialization uses the canonical `targetFileName` name because the aliases are declared only for deserialization.

## Core Operations

### `is_folder_extraction`

`is_folder_extraction()` checks the path structure of `target_file_name`. It returns `true` when the path has more than one component, which indicates that the downloaded archive is expected to provide a folder or nested path rather than a single top-level file.

This is a structural check, not an archive inspection. It does not confirm that the path exists, that the archive is valid, or that extraction is safe.

Examples:

| `target_file_name` | Result | Interpretation |
| --- | --- | --- |
| `client.exe` | `false` | Treat as a single target file. |
| `bin/client` | `true` | Treat as a nested or folder extraction target. |
| `OpenFrame.app/Contents/MacOS/client` | `true` | Treat as an application-bundle path. |

### `matches_current_os`

`matches_current_os()` compares the configuration's `os` value with the compile-time target operating system.

Supported target mappings are:

| Rust target family | Expected value |
| --- | --- |
| Windows | `windows` |
| macOS | `macos` |
| Linux | `linux` |

The comparison is case-insensitive. Unsupported operating systems return `false`, and an unknown configuration value also returns `false`. The method does not use `min_os_version`; operating-system version gating is a separate concern for the caller.

### `with_version_override`

`with_version_override(original, override_version)` returns a cloned configuration with a potentially rewritten `link`.

The URL is changed only when:

1. `original` is non-empty, and
2. `original` differs from `override_version`.

When those conditions hold, the method replaces occurrences of `original` in the link with `override_version`. If the original text is not present, the method leaves the link unchanged and emits a warning. The source configuration is never modified.

This is a textual substitution, not a semantic URL-version parser. Callers should therefore provide a version string that is specific enough to avoid replacing unrelated occurrences in the link.

### Minimum Operating-System Version Parsing

`min_os_version` uses a custom lenient deserializer:

1. A missing or explicit null value becomes `None`.
2. A blank or whitespace-only string becomes `None`.
3. A valid string is parsed into `OsVersionNumber`.
4. An invalid string is ignored, a warning is emitted through `tracing`, and the field becomes `None`.

This behavior allows older or imperfect metadata to remain loadable. It also means that callers must treat `None` as “no usable minimum version supplied,” not necessarily as proof that no minimum version was intended.

## Runtime Data Flow

The model participates in a larger asset-selection flow. The exact selection policy belongs to the caller, but the model provides the predicates and transformation shown below.

```mermaid
sequenceDiagram
    participant Source as Metadata source
    participant Resolver as Configuration resolver
    participant Model as DownloadConfiguration
    participant Downloader as Download service
    participant Installer as Installation service
    Source->>Resolver: Provide candidate configurations
    Resolver->>Model: Deserialize each record
    Resolver->>Model: Check matches_current_os()
    Model-->>Resolver: Accept or reject by OS
    Resolver->>Model: Apply with_version_override() when required
    Model-->>Resolver: Return resolved configuration copy
    Resolver->>Downloader: Request download using link
    Downloader->>Model: Use is_folder_extraction()
    Model-->>Downloader: Select file or folder extraction path
    Downloader->>Installer: Provide downloaded asset and metadata
```

## Integration with the OpenFrame Client

The surrounding `openframe-client-core` tree supplies the operational layers that can use this model:

- The GitHub download service owns downloading, archive handling, and configuration lookup for the current operating system.
- Tool installation services use installation metadata to install reserved or remotely requested tools.
- Tool update flows can use version overrides when resolving a requested asset version.
- Platform-specific installation modules handle service, GUI application, and standard installation mechanics.
- Operating-system version models provide the `OsVersionNumber` type used by the optional minimum-version field.

These relationships describe the module's role in the client architecture. The Model Download Configuration module itself remains platform-neutral apart from recognizing the three supported operating-system labels.

## Decision Flow

```mermaid
flowchart TD
    Start["Candidate configuration"] --> OsMatch{"OS matches current target?"}
    OsMatch -->|"No"| Reject["Ignore candidate"]
    OsMatch -->|"Yes"| VersionGate["Evaluate minimum OS version"]
    VersionGate -->|"Not eligible"| Reject
    VersionGate -->|"Eligible or unspecified"| Override{"Version override requested?"}
    Override -->|"No"| UseOriginal["Use original link"]
    Override -->|"Yes"| CloneAndReplace["Clone and replace URL version"]
    UseOriginal --> TargetType["Inspect target file path"]
    CloneAndReplace --> TargetType
    TargetType -->|"Single file"| DownloadFile["Download file"]
    TargetType -->|"Nested path"| ExtractFolder["Download and extract archive"]
```

The minimum-version gate is shown as an orchestration decision because `DownloadConfiguration` stores the value but does not expose a method that performs version comparison. The caller must apply the project’s `OsVersionNumber` comparison policy.

## Invariants and Edge Cases

- `InstallationType` always has a value after deserialization because it defaults to `Standard`.
- `target_file_name` is required, even though legacy aliases can provide its wire value.
- `matches_current_os()` is false for unsupported compile targets and unknown configuration values.
- OS matching ignores letter case but does not normalize punctuation, aliases, or distribution names.
- `is_folder_extraction()` relies on path components and does not inspect the downloaded archive.
- `with_version_override()` is immutable from the caller’s perspective: it returns a clone.
- A version override that cannot find the original version leaves the URL unchanged and produces a warning.
- Invalid `minOsVersion` strings do not fail the complete configuration deserialization; they are discarded with a warning.
- Non-string input for `minOsVersion` is subject to the underlying optional-string deserializer and may fail deserialization rather than being silently converted.

## Testing Considerations

Tests for this module should cover the serialization contract and the pure helper behavior:

1. Default `installationType` deserializes to `Standard`.
2. All three installation types use their expected screaming-snake-case values.
3. `targetFileName`, `agentFileName`, and `assetFileName` populate the same field.
4. Missing optional fields serialize and deserialize correctly.
5. Blank, valid, and invalid `minOsVersion` values produce the expected outcomes.
6. Single-file and nested-path target names return the correct extraction decision.
7. OS comparison is case-insensitive and rejects unsupported values.
8. Version replacement returns a new configuration, handles empty and equal versions, and preserves the link when the original version is absent.

The source file declares a sibling test module at `download_configuration_tests.rs`; that test file is part of the upstream OpenFrame OSS Library source rather than this repository.

## Operational Guidance

When adding or changing download metadata:

- Use canonical camel-case field names for newly produced records.
- Prefer a precise `targetFileName` that reflects the installed artifact layout.
- Set `installationType` explicitly when the asset is a GUI application or service.
- Supply `bundleId` and `serviceName` only when the selected installation mode needs them.
- Treat `minOsVersion` as an eligibility hint that must be enforced by the caller.
- Ensure the version token used for an override appears unambiguously in `link`.
- Keep platform identifiers aligned with `windows`, `macos`, and `linux`, because those are the values recognized by `matches_current_os()`.

## Summary

Model Download Configuration is the typed contract between asset metadata and OpenFrame client installation orchestration. It standardizes wire-format compatibility, platform filtering, archive-layout detection, installation mode selection, and non-destructive URL version resolution. Network, extraction, and installation concerns remain outside the model, allowing the same configuration logic to support the client’s platform-specific services without embedding platform operations in the data layer.
