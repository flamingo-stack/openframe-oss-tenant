# Models Openframe Client Update Message

The Models Openframe Client Update Message module defines the wire-level payload used to request an OpenFrame Client binary update. It is a small Rust data-model module in the `openframe_agent_lib` client library, consumed at runtime by this repository's OpenFrame Client service.

The model carries two pieces of information:

- The requested target client version.
- The platform-specific download configurations from which the client can obtain and install that version.

This module does not download files, compare versions, launch an updater, or persist update state. Those responsibilities belong to the surrounding client update, download, installation, and state-management services.

## Source And Ownership

The implementation is maintained in the OpenFrame OSS Library rather than this repository:

[OpenFrame Client Update Message source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/openframe_client_update_message.rs)

The OpenFrame OSS Tenant repository consumes the library's `openframe_agent_lib` artifact at version `v0.0.5` through the OpenFrame Client runtime.

## Purpose And Responsibilities

`OpenFrameClientUpdateMessage` is a serializable and deserializable command model. Its responsibilities are deliberately narrow:

1. Represent the requested client version as a string.
2. Represent one or more `DownloadConfiguration` entries.
3. Convert Rust field names to camelCase on the wire.
4. Support both outbound serialization and inbound deserialization through Serde.

The model is therefore the boundary between an update instruction and the client-side update workflow. It supplies update intent and candidate artifacts, while the update service determines how to validate, download, stage, apply, and recover from the update.

## Type Definition

```rust
use super::download_configuration::DownloadConfiguration;
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct OpenFrameClientUpdateMessage {
    pub version: String,
    pub download_configurations: Vec<DownloadConfiguration>,
}
```

### Public Fields

| Field | Rust type | Wire name | Meaning |
| --- | --- | --- | --- |
| `version` | `String` | `version` | Target version that the client should obtain or apply. |
| `download_configurations` | `Vec<DownloadConfiguration>` | `downloadConfigurations` | Candidate downloads, normally differentiated by operating system and installation metadata. |

The vector preserves the message's list semantics: a request may contain multiple configurations so the client can select the entry applicable to its current platform and installation mode.

## Serialization Contract

The `camelCase` Serde attribute applies to the struct's fields when converting the model to or from the wire representation. Consequently, the Rust field `download_configurations` is represented as `downloadConfigurations`.

A representative JSON shape is:

```json
{
  "version": "1.2.3",
  "downloadConfigurations": [
    {
      "os": "windows",
      "fileName": "openframe-client.exe",
      "targetFileName": "openframe-client.exe",
      "link": "https://artifacts.example.invalid/openframe-client.exe",
      "installationType": "standard"
    }
  ]
}
```

The URL in this example is illustrative only and is not an operational endpoint. The model itself does not validate or dereference the link.

The actual nested `DownloadConfiguration` type includes platform and installation metadata such as:

- `os`, identifying the target operating system.
- `file_name`, identifying the downloaded artifact.
- `target_file_name`, identifying the name expected by the installer or updater.
- `link`, identifying the artifact location.
- `installation_type`, describing how the artifact is installed.
- Optional `bundle_id`, `service_name`, and minimum operating-system version constraints.

The nested type also accepts legacy aliases for the target filename during deserialization, including `agentFileName` and `assetFileName`. That compatibility behavior belongs to `DownloadConfiguration`, not to `OpenFrameClientUpdateMessage` itself.

## Architectural Position

The module sits in the client message-model layer. It is upstream of update orchestration and downstream of whichever control-plane or command path constructs the update request.

```mermaid
flowchart LR
    ControlPlane["Update instruction source"] --> Message["OpenFrameClientUpdateMessage"]
    Message --> Configs["DownloadConfiguration entries"]
    Message --> UpdateService["OpenFrameClientUpdateService"]
    Configs --> Selection["Platform and installation selection"]
    Selection --> Download["Download and staging workflow"]
    UpdateService --> State["Update state and recovery"]
    UpdateService --> Runtime["Client runtime and tool coordination"]
```

The model does not own any of the boxes after message construction. It is a data carrier that allows the surrounding workflow to remain decoupled from the message transport and wire format.

## Update Request Flow

The expected conceptual flow is:

```mermaid
sequenceDiagram
    participant Source as Update instruction source
    participant Model as Client update message
    participant Handler as Client update handler
    participant Service as Client update service
    participant Config as Download configuration
    participant Updater as Updater workflow
    Source->>Model: Construct or deserialize target version and configurations
    Model-->>Handler: Provide typed update request
    Handler->>Service: Forward update request
    Service->>Config: Select configuration for current platform
    Config-->>Service: Return applicable artifact metadata
    Service->>Updater: Download, stage, and apply selected artifact
    Updater-->>Service: Report update outcome
```

This sequence describes the model's integration boundary, not an assertion that the model invokes the handler or service directly. The Rust struct has no methods beyond trait-derived behavior.

## Relationship To The Client Update Workflow

The module is closely related to the following components in the OpenFrame Client implementation:

- `DownloadConfiguration` supplies the nested artifact and platform metadata.
- `OpenFrameClientUpdateService` owns the update operation and coordinates download, update state, last-known-good handling, tool coordination, and update failure processing.
- `ClientUpdateHandler` adapts an incoming client-update command to the update service.
- `OpenFrameClientInfo` represents persisted or reported update status, including current and target versions.
- `UpdateState` and the update state service track incomplete or in-progress update work outside this message model.
- Platform updater launchers and binary writers apply the selected artifact on the target operating system.

These components should not be duplicated in this module. The message should remain stable even if the implementation of downloading, staging, restart coordination, or rollback changes.

## Component Interaction

```mermaid
flowchart TD
    Incoming["Incoming client update command"] --> Handler["ClientUpdateHandler"]
    Handler --> Service["OpenFrameClientUpdateService"]
    Service --> Message["OpenFrameClientUpdateMessage"]
    Message --> Version["Target version"]
    Message --> Candidates["Download configurations"]
    Candidates --> Gate["Current OS and installation checks"]
    Gate --> Github["Artifact download service"]
    Github --> Staging["Update staging"]
    Service --> Info["Client information service"]
    Service --> UpdateState["Update state service"]
    Service --> LastGood["Last-known-good service"]
    Staging --> Launcher["Platform updater launcher"]
    Launcher --> Result["Updated client or recovery path"]
```

The diagram distinguishes message contents from orchestration dependencies. The message provides `Version` and `Download configurations`; services own all side effects and recovery decisions.

## Platform Selection Semantics

The message can carry configurations for more than one operating system. Consumers should treat the list as candidate configuration data and select an entry using the rules implemented by the download-configuration layer, including current-OS matching and installation-type handling.

A conceptual selection process is:

```mermaid
flowchart TD
    Start["Receive update message"] --> HasVersion{{"Target version present?"}}
    HasVersion -->|"no"| Reject["Reject or report invalid update request"]
    HasVersion -->|"yes"| Iterate["Inspect download configurations"]
    Iterate --> OsMatch{{"Configuration matches current OS?"}}
    OsMatch -->|"no"| Next["Try next configuration"]
    Next --> Iterate
    OsMatch -->|"yes"| InstallMatch{{"Installation metadata is compatible?"}}
    InstallMatch -->|"no"| Next
    InstallMatch -->|"yes"| Select["Select artifact configuration"]
    Select --> Apply["Pass to update workflow"]
```

The exact error and fallback behavior is owned by the consuming update service. The model does not enforce non-empty versions, uniqueness of configurations, or the presence of a matching platform entry through custom validation code.

## Invariants And Non-Invariants

### Invariants Provided By The Type

- The `version` field is always present in a successfully constructed value.
- The download configuration collection is always represented as a vector, even when it is empty.
- The type supports cloning, debugging, serialization, and deserialization through derived traits.
- The public wire naming convention is camelCase.

### Properties Not Enforced By The Type

- The version string is not parsed or compared by this struct.
- The vector is not required to be non-empty.
- URLs are not checked for reachability or scheme validity.
- A configuration is not guaranteed to match the host operating system.
- Duplicate configurations are not removed.
- The message does not authenticate, authorize, or encrypt its contents.

Validation and policy decisions must therefore occur at the message boundary or in the update orchestration services.

## Error Handling Considerations

Serde can reject malformed input when the payload cannot be mapped to the declared fields or when a nested `DownloadConfiguration` fails to deserialize. Once a value has been constructed, this model has no fallible methods and does not produce update-operation errors itself.

Operational failures occur later and should be reported by the consuming workflow, for example when:

- No configuration matches the current operating system.
- The artifact cannot be downloaded or extracted.
- The target path cannot be written.
- A running process prevents replacement.
- The updater cannot restart or complete its boot verification.

Keeping these failures outside the message type prevents transport-level data structures from becoming coupled to platform-specific recovery logic.

## Testing Guidance

Tests for this module should focus on the serialization boundary and nested data preservation:

1. Deserialize a camelCase payload containing one configuration.
2. Serialize a populated message and verify `downloadConfigurations` is emitted.
3. Round-trip a message containing multiple configurations.
4. Preserve optional nested configuration fields when present.
5. Verify malformed payloads fail deserialization rather than silently producing a partial message.
6. Test compatibility aliases through `DownloadConfiguration` tests, while keeping message-level tests focused on the containing vector.

Selection, downloading, restart, rollback, and persisted status behavior should be tested in their respective service and platform components rather than in this data-model module.

## Maintenance Notes

When changing this model:

- Treat `version` and `downloadConfigurations` as wire-contract fields.
- Consider compatibility with existing producers and older clients before renaming fields.
- Keep Rust naming idiomatic and rely on the existing camelCase Serde policy for transport naming.
- Update nested configuration handling in `DownloadConfiguration` rather than adding platform logic here.
- Coordinate changes with the client update handler, update service, and any server-side producer of the message.
- Avoid adding side effects or network calls to the model.

## Summary

Models Openframe Client Update Message is the typed, Serde-backed envelope for OpenFrame Client update instructions. It identifies the target version and carries platform-specific download configurations. Its value is architectural simplicity: transport and update intent are modeled in one stable structure, while platform selection, artifact retrieval, installation, restart, status reporting, and recovery remain responsibilities of the surrounding OpenFrame Client services.
