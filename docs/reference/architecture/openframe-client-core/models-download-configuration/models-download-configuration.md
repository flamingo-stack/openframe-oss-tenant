# Models Download Configuration

The Models Download Configuration module defines the platform-aware metadata used by the OpenFrame client to select, name, and install downloadable artifacts. It is implemented in the upstream `openframe_agent_lib` client library and is consumed by this repository's client runtime.

The module is intentionally a model and policy boundary rather than a downloader. It describes an artifact's operating-system target, source link, destination name, installation mode, and optional platform constraints. Download and extraction services can then use the normalized configuration to decide how an artifact should be handled.

## Source And Ownership

- **Library:** OpenFrame OSS Library
- **Artifact:** `openframe_agent_lib`
- **Source file:** [`download_configuration.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/download_configuration.rs)
- **Language:** Rust
- **Primary consumers in the client:** download, extraction, tool installation, and update flows that receive an `DownloadConfiguration` value

The source file is part of the OpenFrame OSS Library at the version used by the client. This repository assembles and runs that library code; the model itself is not reimplemented in the tenant services.

## Responsibilities

The module provides five related responsibilities:

1. **Represent download metadata** through `DownloadConfiguration`.
2. **Represent installation strategy** through `InstallationType`.
3. **Determine whether the target requires archive-folder extraction** with `is_folder_extraction`.
4. **Apply an artifact version substitution** with `with_version_override`.
5. **Filter configurations by operating system** with `matches_current_os`.

It also provides tolerant deserialization for `minOsVersion`, allowing missing, null, blank, or malformed values to become no minimum-version constraint instead of rejecting the complete configuration.

## Architecture Overview

`DownloadConfiguration` sits between configuration or control-plane input and client-side artifact handling. It does not perform network I/O, archive extraction, filesystem writes, or installation itself.

```mermaid
flowchart LR
    Input["Serialized Download Metadata"] --> Deserialize["Serde Deserialization"]
    Deserialize --> Config["DownloadConfiguration"]
    Config --> OsFilter["matches_current_os()"]
    Config --> Version["with_version_override()"]
    Config --> Target["is_folder_extraction()"]
    OsFilter --> Installer["Client Download or Installation Flow"]
    Version --> Installer
    Target --> Installer
```

The model depends on `OsVersionNumber` for the optional minimum operating-system version. The current module only stores and parses that value; comparison and platform-specific installation behavior remain outside the model.

## Data Model

### DownloadConfiguration

`DownloadConfiguration` is a serializable and deserializable structure using camel-case field names on the wire.

| Rust field | Wire name | Type | Default or optional behavior | Purpose |
| --- | --- | --- | --- | --- |
| `os` | `os` | `String` | Required | Operating-system identifier used by `matches_current_os`. |
| `file_name` | `fileName` | `String` | Required | Name of the downloaded source file or archive. |
| `target_file_name` | `targetFileName` | `String` | Required | Destination name or relative path used after download. |
| `link` | `link` | `String` | Required | Artifact URL or other download link. |
| `installation_type` | `installationType` | `InstallationType` | Defaults to `STANDARD` | Describes standard, GUI application, or service installation. |
| `bundle_id` | `bundleId` | `Option<String>` | Omitted when absent | Optional application bundle identifier. |
| `service_name` | `serviceName` | `Option<String>` | Omitted when absent | Optional operating-system service name. |
| `min_os_version` | `minOsVersion` | `Option<OsVersionNumber>` | Omitted when absent or invalid | Optional minimum operating-system version. |

The `target_file_name` field accepts the legacy or alternate input names `agentFileName` and `assetFileName` through Serde aliases. Serialization uses the canonical `targetFileName` name.

### InstallationType

`InstallationType` is an enum serialized with screaming-snake-case values:

| Rust variant | Wire value | Meaning |
| --- | --- | --- |
| `Standard` | `STANDARD` | A conventional artifact installation. |
| `GuiApp` | `GUI_APP` | An application with a graphical-user-interface installation model. |
| `Service` | `SERVICE` | An operating-system service installation model. |

`Standard` is the default when `installationType` is absent. The model does not itself enforce whether `bundleId` is present for `GUI_APP` or whether `serviceName` is present for `SERVICE`; those checks belong to the installation logic that interprets the configuration.

## Deserialization And Compatibility

The structure derives Serde serialization and deserialization with `rename_all = "camelCase"`. This keeps Rust field names idiomatic while exposing camel-case configuration keys.

`min_os_version` has custom lenient parsing:

1. A missing or null value becomes `None`.
2. A blank or whitespace-only string becomes `None`.
3. A valid string is parsed into `OsVersionNumber`.
4. A malformed non-empty string is ignored, a warning is emitted through `tracing`, and the value becomes `None`.

This behavior makes an invalid minimum-version hint non-fatal. It also means that consumers must treat `None` as "no usable minimum version was provided," not as proof that the artifact supports every operating-system version.

```mermaid
flowchart TD
    Start["Read minOsVersion"] --> Present{{"Value present?"}}
    Present -->|"No"| None["Use None"]
    Present -->|"Yes"| Blank{{"Blank after trimming?"}}
    Blank -->|"Yes"| None
    Blank -->|"No"| Parse{{"Parses as OsVersionNumber?"}}
    Parse -->|"Yes"| VersionValue["Store parsed version"]
    Parse -->|"No"| Warn["Emit tracing warning"]
    Warn --> None
```

## Behavioral Operations

### `matches_current_os`

`matches_current_os` delegates to the module's platform check. The current target operating system is mapped as follows:

- Windows becomes `windows`.
- macOS becomes `macos`.
- Linux becomes `linux`.
- Any other compile target is treated as unsupported by this check.

The configured `os` value is compared case-insensitively. Therefore, values such as `linux`, `LINUX`, and `Linux` match on a Linux build. The method checks only the operating-system family. It does not compare architecture, minimum version, bundle identifiers, service names, or file extensions.

```mermaid
flowchart LR
    ConfigOs["Configured os"] --> Compare["Case-insensitive comparison"]
    CurrentTarget["Compiled target OS"] --> Compare
    Compare --> Match{{"Same supported OS?"}}
    Match -->|"Yes"| Include["Configuration eligible for current OS"]
    Match -->|"No"| Exclude["Configuration not eligible"]
```

### `is_folder_extraction`

`is_folder_extraction` examines `target_file_name` as a filesystem path. It returns `true` when the path has more than one component, indicating that the target is nested or otherwise represents a path rather than a single file name.

Examples of the model's path-shape rule:

| `targetFileName` example | Result | Interpretation |
| --- | --- | --- |
| `agent` | `false` | Single path component. |
| `agent.exe` | `false` | Single executable file name. |
| `bin/agent` | `true` | Nested target path. |
| `App.app/Contents/MacOS/app` | `true` | Application bundle layout. |

The method does not inspect the archive, verify that the path exists, or extract anything. It only classifies the target path based on its components.

### `with_version_override`

`with_version_override` clones the configuration and conditionally replaces a version string in the link:

1. If `original` is empty, the link is unchanged.
2. If `original` equals `override_version`, the link is unchanged.
3. Otherwise, every matching occurrence replaced by the string operation is substituted in the cloned link.
4. If the original string is not present in the link, the method preserves the link and emits a warning.
5. The original configuration remains unchanged.

The method changes only `link`; it does not update `file_name`, `target_file_name`, or any other metadata. Callers should therefore ensure that the replacement version is compatible with the existing file name and installation metadata.

```mermaid
flowchart TD
    Original["Original configuration"] --> Clone["Clone configuration"]
    Clone --> Inputs{{"Original version empty or already equal?"}}
    Inputs -->|"Yes"| Unchanged["Return cloned configuration"]
    Inputs -->|"No"| Replace["Replace original version in link"]
    Replace --> Found{{"Link changed?"}}
    Found -->|"Yes"| Updated["Return configuration with updated link"]
    Found -->|"No"| WarnOverride["Warn and retain original link"]
    WarnOverride --> Unchanged
```

## Typical Selection And Installation Flow

A higher-level client service can use the model in a predictable sequence:

1. Deserialize one or more configurations.
2. Keep configurations whose `matches_current_os` result is `true`.
3. Apply a requested version override when the artifact source is versioned.
4. Inspect `installation_type` and optional platform metadata.
5. Use `is_folder_extraction` to choose between single-file handling and full archive or folder extraction.
6. Pass the resulting configuration to the download and installation implementation.

```mermaid
sequenceDiagram
    participant Source as Configuration Source
    participant Model as Download Configuration
    participant Selector as Client Selector
    participant Installer as Download or Installation Flow
    Source->>Model: Deserialize metadata
    Selector->>Model: Check matches_current_os()
    Model-->>Selector: Accept or reject configuration
    Selector->>Model: Apply with_version_override()
    Model-->>Selector: Return cloned resolved configuration
    Selector->>Model: Check is_folder_extraction()
    Model-->>Selector: Return target shape
    Selector->>Installer: Download and install using resolved metadata
```

## Integration Boundaries

The module is closely related to, but distinct from, the following client concerns:

- **Operating-system version modeling:** `min_os_version` uses `OsVersionNumber`, but this module does not decide whether the current version satisfies that minimum.
- **Download and extraction:** `link`, `file_name`, and `target_file_name` provide inputs to a downloader or extractor, but no HTTP or archive operation occurs here.
- **Installation:** `InstallationType`, `bundle_id`, and `service_name` describe installation intent; platform installers enforce the corresponding details.
- **Version override resolution:** this module performs the string substitution on the link, while the caller determines when an override is appropriate.

Keeping these boundaries narrow allows the same model to be used by multiple client installation paths without coupling it to a particular operating-system implementation.

## Invariants And Caveats

- `os`, `file_name`, `target_file_name`, and `link` are required during deserialization.
- `installation_type` is always populated after deserialization because it defaults to `Standard`.
- Optional fields are omitted during serialization when they are `None`.
- `targetFileName`, `agentFileName`, and `assetFileName` are accepted as input aliases, but output uses `targetFileName`.
- Operating-system matching is case-insensitive but limited to Windows, macOS, and Linux build targets.
- `minOsVersion` parsing is deliberately tolerant and can silently remove an unusable constraint after logging a warning.
- Version overriding is a textual link replacement, not semantic URL parsing or version validation.
- A multi-component target path signals folder extraction, but it does not prove that the downloaded artifact is an archive.
- The model is cloneable; version overrides do not mutate the source configuration.

## Testing Focus

The source module includes a dedicated test module through `download_configuration_tests.rs`. Tests for this module should preserve the observable contracts above, especially:

- Defaulting `InstallationType` to `Standard`.
- Deserializing canonical and aliased target-file-name fields.
- Omitting optional serialized fields when they are absent.
- Accepting valid, blank, missing, and malformed minimum operating-system versions.
- Matching supported operating systems without regard to case.
- Distinguishing single-component target names from nested target paths.
- Returning a cloned configuration for version overrides.
- Warning without changing the link when an expected original version is absent.

## Summary

Models Download Configuration is the typed metadata layer for client artifact selection and installation preparation. `DownloadConfiguration` captures the artifact identity and platform-specific installation hints, while its helper methods provide conservative decisions for operating-system filtering, target-path extraction, and version-link substitution. The module leaves network transfer, archive processing, version eligibility enforcement, and platform installation to higher-level client services.