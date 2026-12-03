# Models Download Configuration

## Overview

The Models Download Configuration module defines the platform-aware metadata used by the OpenFrame client to download and install an agent or tool artifact. It belongs to the Rust `openframe-client-core` implementation supplied by the OpenFrame OSS Library and is executed by this repository's client through the `openframe_agent_lib` artifact.

A configuration identifies the target operating system, the downloadable file, the local target name, and the installation strategy. It also provides small, deterministic operations for selecting configurations, deciding whether an archive must be extracted as a folder, and applying a version override to a download URL.

The implementation is in the [OpenFrame OSS Library source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/download_configuration.rs).

## Role in the Client

The module is a data-model boundary between download metadata and the client services that consume that metadata. It does not perform network I/O, archive extraction, filesystem writes, installation, or version lookup itself. Those responsibilities remain with higher-level client services, especially the GitHub download service and tool installation workflows.

The module's responsibilities are:

- Deserialize download metadata from camel-case payloads.
- Apply defaults for omitted installation metadata.
- Preserve compatibility with legacy target-file field names.
- Parse an optional minimum operating-system version without rejecting the entire configuration for malformed input.
- Select configurations for the current supported operating system.
- Detect whether a target name represents a nested archive path.
- Produce a cloned configuration whose URL contains a requested version override.

```mermaid
flowchart LR
    Metadata["Download metadata"] --> Model["DownloadConfiguration"]
    Model --> Selector["Operating-system selection"]
    Model --> Layout["Archive layout decision"]
    Model --> Override["Version URL override"]
    Selector --> Download["Download workflow"]
    Layout --> Download
    Override --> Download
    Download --> Install["Higher-level installation service"]
```

## Architecture

`DownloadConfiguration` is a value object. It contains no mutable shared state and its transformation methods return either a boolean decision or a new configuration. The model uses `serde` for serialization and deserialization and uses `OsVersionNumber` for the optional minimum operating-system version.

`InstallationType` is an enum with three installation strategies:

| Variant | Serialized value | Meaning in this module |
| --- | --- | --- |
| `Standard` | `STANDARD` | The default installation strategy. |
| `GuiApp` | `GUI_APP` | An installation intended to run as a GUI application. |
| `Service` | `SERVICE` | An installation intended to run as a service. |

The enum derives `Default`, and `Standard` is its default variant. `DownloadConfiguration` derives serialization and deserialization traits, is cloneable, and exposes public fields for consumers in the client library.

```mermaid
classDiagram
    class DownloadConfiguration {
        +String os
        +String file_name
        +String target_file_name
        +String link
        +InstallationType installation_type
        +Option~String~ bundle_id
        +Option~String~ service_name
        +Option~OsVersionNumber~ min_os_version
        +is_folder_extraction() bool
        +with_version_override(original, override_version) DownloadConfiguration
        +matches_current_os() bool
    }

    class InstallationType {
        <<enumeration>>
        Standard
        GuiApp
        Service
    }

    class OsVersionNumber {
        <<model>>
    }

    DownloadConfiguration --> InstallationType
    DownloadConfiguration --> OsVersionNumber
```

## Data Model

### Required Fields

| Rust field | Wire name | Type | Description |
| --- | --- | --- | --- |
| `os` | `os` | `String` | Operating-system identifier used by `matches_current_os`. |
| `file_name` | `fileName` | `String` | Name of the downloadable artifact. |
| `target_file_name` | `targetFileName` | `String` | Name or path used for the installed target. The deserializer also accepts `agentFileName` and `assetFileName`. |
| `link` | `link` | `String` | Download URL or URL-like link on which version replacement operates. |

### Optional Fields

| Rust field | Wire name | Type | Default and serialization behavior |
| --- | --- | --- | --- |
| `installation_type` | `installationType` | `InstallationType` | Defaults to `STANDARD` when omitted. |
| `bundle_id` | `bundleId` | `Option<String>` | Defaults to absent and is omitted when absent during serialization. |
| `service_name` | `serviceName` | `Option<String>` | Defaults to absent and is omitted when absent during serialization. |
| `min_os_version` | `minOsVersion` | `Option<OsVersionNumber>` | Defaults to absent and is omitted when absent during serialization. Invalid or blank strings are ignored. |

The structure uses camel-case field names on the wire. `InstallationType` uses screaming snake case instead, so its serialized values are `STANDARD`, `GUI_APP`, and `SERVICE`.

### Compatibility Aliases

The `target_file_name` field is serialized as `targetFileName`, while deserialization accepts all of the following names:

- `targetFileName`
- `agentFileName`
- `assetFileName`

This permits the client to consume metadata produced by older or differently named download producers without duplicating the value in the model.

## Core Operations

### Operating-System Matching

`matches_current_os` delegates to the module-level operating-system matcher. The matcher recognizes the compilation target as follows:

| Compilation target | Expected configuration value |
| --- | --- |
| Windows | `windows` |
| macOS | `macos` |
| Linux | `linux` |
| Any other target | No configuration matches |

Comparison is case-insensitive. Therefore, values such as `LINUX` and `Linux` match a Linux build. No normalization beyond case-insensitive comparison is performed: aliases, version suffixes, and arbitrary platform names do not match.

```mermaid
flowchart TD
    Start["Configuration received"] --> Build["Determine compiled client OS"]
    Build --> Supported{{"Supported target?"}}
    Supported -->|"No"| Reject["Return false"]
    Supported -->|"Yes"| Compare["Compare os ignoring case"]
    Compare --> Match{{"Names equal?"}}
    Match -->|"Yes"| Accept["Return true"]
    Match -->|"No"| Reject
```

### Folder Extraction Detection

`is_folder_extraction` checks the `target_file_name` path component count. It returns `true` when the target contains more than one path component, which indicates that the complete archive needs to be extracted rather than treated as a single file. A simple filename such as `agent.exe` has one component and returns `false`; a nested target such as `bin/agent` has multiple components and returns `true`.

The method uses platform-aware `Path` parsing. Callers should therefore treat the result as a local-path interpretation, not as a general-purpose archive-format parser. The method does not inspect the file extension, verify that the path exists, or extract anything.

### Version Overrides

`with_version_override` clones the configuration and conditionally replaces the original version string in the cloned `link`:

1. If `original` is empty, return an unchanged clone.
2. If `original` equals `override_version`, return an unchanged clone.
3. Otherwise, replace occurrences of `original` in the link with `override_version`.
4. If no replacement occurred, emit a warning and still return the cloned configuration with its original link.

The operation does not mutate the source configuration. It performs a string replacement, so callers should provide a version token that is specific enough to avoid replacing unrelated occurrences in the URL.

```mermaid
flowchart TD
    Begin["Original configuration"] --> Clone["Clone configuration"]
    Clone --> Empty{{"Original version empty?"}}
    Empty -->|"Yes"| Return["Return clone"]
    Empty -->|"No"| Same{{"Versions equal?"}}
    Same -->|"Yes"| Return
    Same -->|"No"| Replace["Replace original in link"]
    Replace --> Found{{"Link changed?"}}
    Found -->|"Yes"| Updated["Return clone with updated link"]
    Found -->|"No"| Warn["Log warning"]
    Warn --> Unchanged["Return clone with original link"]
```

### Minimum Operating-System Version Parsing

`min_os_version` uses a lenient custom deserializer. The incoming value is first treated as an optional string:

- A missing or null value becomes `None`.
- A blank or whitespace-only string becomes `None`.
- A valid `OsVersionNumber` string becomes `Some` with the parsed value.
- An invalid non-blank string is ignored, a warning is emitted through `tracing`, and the field becomes `None`.

This behavior intentionally makes a malformed optional compatibility hint non-fatal to the rest of the download configuration. It does not itself enforce the minimum version; a higher-level selection or installation workflow must interpret the parsed value.

## Data Flow

The normal use of the model separates metadata interpretation from operational work. The model is created from a payload, filtered by operating system, optionally adjusted for a requested version, and then passed to the download or installation layer.

```mermaid
sequenceDiagram
    participant Source as Metadata source
    participant Model as DownloadConfiguration
    participant Service as Download service
    participant Installer as Installation workflow

    Source->>Model: Deserialize configuration
    Model-->>Service: Parsed configuration
    Service->>Model: matches_current_os()
    Model-->>Service: Selection result
    Service->>Model: with_version_override()
    Model-->>Service: Independent resolved clone
    Service->>Service: Download and extract using metadata
    Service->>Installer: Pass artifact and installation metadata
```

## Serialization Contract

A representative wire representation is:

```json
{
  "os": "linux",
  "fileName": "openframe-agent.tar.gz",
  "targetFileName": "bin/openframe-agent",
  "link": "https://example.invalid/downloads/openframe-agent-1.2.3.tar.gz",
  "installationType": "STANDARD",
  "bundleId": null,
  "serviceName": "openframe-agent",
  "minOsVersion": "5.15"
}
```

The example illustrates field naming and enum casing defined by the Rust model. The module does not validate whether a link is reachable, whether a filename exists, or whether an archive is safe to extract.

When serialized, absent optional fields are omitted because `bundle_id`, `service_name`, and `min_os_version` use `skip_serializing_if = "Option::is_none"`. `installation_type` is always representable and defaults to `STANDARD` when absent during deserialization.

## Integration Boundaries

The module is most directly related to the following areas in the supplied module tree:

- The GitHub download service consumes download configurations while locating, downloading, saving, and extracting artifacts.
- Tool installation models provide neighboring asset metadata and operating-system selection concepts.
- Platform directory and binary-writing components provide the filesystem and executable operations that this model deliberately does not perform.
- Tool updater and installation services interpret installation metadata such as standard, GUI application, or service behavior.
- `OsVersionNumber` supplies the parser and value type used by `min_os_version`.

These relationships are conceptual boundaries from the module tree. The Models Download Configuration module remains deliberately small: it expresses download metadata and pure decisions, while orchestration and side effects belong to the surrounding client services.

## Error Handling And Observability

The module has two notable non-fatal behaviors:

- An invalid `minOsVersion` value is ignored after emitting a warning through `tracing`.
- A requested version override that does not alter the link emits a warning and returns an otherwise valid clone.

Other invalid values are not normalized or rejected by the methods shown here. In particular, operating-system mismatches return `false`, and a target path with one component returns `false` for folder extraction. Network, archive, permissions, and installation failures must be handled by the consuming services.

## Testing Considerations

Tests for this module should cover the following observable contract:

- Default installation type is `Standard`.
- All three installation types use screaming snake case on the wire.
- `targetFileName`, `agentFileName`, and `assetFileName` deserialize into `target_file_name`.
- Blank and malformed minimum operating-system versions become `None`.
- Valid minimum versions parse into `Some(OsVersionNumber)`.
- Operating-system matching is case-insensitive for Windows, macOS, and Linux.
- Unsupported compilation targets do not match.
- Single-component and nested target paths produce the expected extraction decision.
- Empty and identical version overrides leave the link unchanged.
- A matching version token changes only the cloned configuration.
- A missing version token leaves the link unchanged and produces a warning.

## Summary

Models Download Configuration is the typed metadata boundary for client-side artifact acquisition. `DownloadConfiguration` captures where an artifact belongs, how it should be installed, and which platform constraints apply. `InstallationType` supplies the installation strategy, while the model methods provide platform selection, archive-layout detection, and non-mutating version resolution. Runtime downloads and installation remain outside the module, allowing higher-level services to compose these decisions with network, filesystem, and platform-specific behavior.
