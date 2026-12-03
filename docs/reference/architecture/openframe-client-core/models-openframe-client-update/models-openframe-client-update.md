# Models Openframe Client Update

## Overview

The Models Openframe Client Update module defines the wire-level message used to request an OpenFrame Client binary update. It is implemented in the OpenFrame OSS Library and consumed at runtime by the OpenFrame Client packaged by OpenFrame OSS Tenant.

The module contains one public Rust model:

- `OpenFrameClientUpdateMessage`, a serializable update request containing the target client version and the download configurations available for that version.

The model is intentionally data-only. It does not download files, select an operating-system asset, change client state, or launch an updater. Those responsibilities belong to the client update service and the platform-specific update components around it.

## Source And Ownership

The model is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library version `v0.0.5`. Its source is available in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/openframe_client_update_message.rs).

Within OpenFrame OSS Tenant, the model runs as part of the `openframe-client` application and supports the client update path exposed by the packaged OpenFrame Client.

## Responsibilities

The module has four primary responsibilities:

1. Represent the version that the client should install.
2. Carry one or more platform-specific download configurations.
3. Provide Serde serialization and deserialization for transport across the client messaging boundary.
4. Keep the update request independent from the download, installation, restart, and recovery implementations.

It does not define an update status. Status values such as `Current`, `Updating`, `Updated`, and `Failed` are represented by the separate OpenFrame Client information model.

## Architecture Overview

`OpenFrameClientUpdateMessage` sits between the message-producing side of the OpenFrame platform and the client-side update orchestration layer. The message carries declarative input; the update service interprets that input and coordinates the operational work.

```mermaid
flowchart LR
    Platform["OpenFrame Platform"] -->|"Update message"| Message["OpenFrameClientUpdateMessage"]
    Message -->|"version and configurations"| UpdateService["OpenFrame Client Update Service"]
    UpdateService --> Download["Download Service"]
    UpdateService --> State["Update State Service"]
    UpdateService --> Launcher["Platform Updater Launcher"]
    Launcher --> Binary["Updated Client Binary"]
```

The source model is upstream of the tenant repository, while the service and platform components that act on it are assembled into the OpenFrame Client runtime. This separation allows the message contract to remain stable while update execution evolves independently.

## Data Model

### OpenFrame Client Update Message

The message is declared as a public Rust struct with two required fields:

| Field | Rust type | Serialized name | Meaning |
| --- | --- | --- | --- |
| `version` | `String` | `version` | Target OpenFrame Client version requested by the sender. |
| `download_configurations` | `Vec<DownloadConfiguration>` | `downloadConfigurations` | Candidate download descriptions for supported operating systems or installation forms. |

The struct derives `Debug`, `Clone`, `Serialize`, and `Deserialize`. These traits allow the message to be logged or inspected during development, copied when required by asynchronous processing, and encoded or decoded at the transport boundary.

The `serde(rename_all = "camelCase")` attribute applies camel-case naming to serialized fields. Consequently, the Rust field `download_configurations` is represented on the wire as `downloadConfigurations`.

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct OpenFrameClientUpdateMessage {
    pub version: String,
    pub download_configurations: Vec<DownloadConfiguration>,
}
```

## Download Configuration Contract

Each entry in `download_configurations` is a `DownloadConfiguration`. The related model describes how the client can obtain and install an artifact for a particular environment.

The available configuration fields are:

| Field | Type | Purpose |
| --- | --- | --- |
| `os` | `String` | Identifies the target operating-system family. |
| `file_name` | `String` | Names the downloaded source file or archive. |
| `target_file_name` | `String` | Names the file expected at the installation target. Deserialization also accepts the legacy aliases `agentFileName` and `assetFileName`. |
| `link` | `String` | Provides the download location. |
| `installation_type` | `InstallationType` | Describes the installation or extraction strategy. It has a default during deserialization. |
| `bundle_id` | `Option<String>` | Optionally identifies an application bundle. |
| `service_name` | `Option<String>` | Optionally identifies a system service. |
| `min_os_version` | `Option<OsVersionNumber>` | Optionally constrains the configuration to a minimum operating-system version. |

The update message therefore supports multiple candidate assets in one request. Selection can be performed by downstream client logic using operating-system matching, installation type, bundle metadata, service metadata, and minimum-version constraints.

## Message Lifecycle

The message lifecycle is declarative and normally follows these stages:

1. An update producer constructs a message with a target version and available artifacts.
2. The message is serialized using camel-case field names.
3. The OpenFrame Client receives and deserializes the message.
4. Client update orchestration evaluates the configurations against the local platform.
5. A suitable artifact is downloaded and staged.
6. Update state, binary replacement, restart, and last-known-good handling are performed by separate services.
7. The running client reports its resulting version or update status through the client information and reporting paths.

```mermaid
sequenceDiagram
    participant Producer as Update Producer
    participant Transport as Message Transport
    participant Client as OpenFrame Client
    participant Service as Update Service
    participant Downloader as Download Service
    participant Updater as Platform Updater

    Producer->>Transport: Publish version and downloadConfigurations
    Transport->>Client: Deliver update message
    Client->>Service: Deserialize and submit request
    Service->>Service: Select compatible configuration
    Service->>Downloader: Download selected artifact
    Downloader-->>Service: Return staged artifact
    Service->>Updater: Launch platform-specific update
    Updater-->>Client: Restart with updated binary
```

## Configuration Selection

The message itself does not select a configuration. It supplies the candidates needed by the client runtime. A consumer should treat the list as an ordered or filterable set of possible artifacts and apply the platform rules implemented elsewhere.

A typical selection process is:

```mermaid
flowchart TD
    Start["Receive update message"] --> Version["Read target version"]
    Version --> Candidates["Inspect download configurations"]
    Candidates --> OsMatch{"Operating system matches?"}
    OsMatch -->|"No"| Next["Try next configuration"]
    OsMatch -->|"Yes"| Minimum["Check minimum OS version"]
    Minimum -->|"Not compatible"| Next
    Minimum -->|"Compatible"| InstallType["Resolve installation type"]
    InstallType --> Metadata["Apply bundle or service metadata"]
    Metadata --> Selected["Stage selected artifact"]
    Next --> Candidates
```

The model does not guarantee that a compatible entry exists. Consumers must handle an empty list, missing platform matches, malformed links, and incompatible minimum-version constraints as update failures or deferred updates according to their surrounding policy.

## Integration With Client Update Services

The OpenFrame Client update service is responsible for turning this data model into an update operation. Its dependencies indicate the operational boundaries around the message:

- Client information management records the target or running version and update status.
- Download handling retrieves and extracts the selected artifact.
- Update state persistence records incomplete or pending work across restarts.
- Last-known-good handling supports recovery after an unsuccessful boot.
- Tool-operation coordination prevents conflicting client or tool activity during replacement.
- Update handling and platform launchers coordinate restart and post-update processing.

```mermaid
flowchart TD
    Request["OpenFrameClientUpdateMessage"] --> Coordinator["OpenFrame Client Update Service"]
    Coordinator --> Info["Client Information"]
    Coordinator --> Download["Download And Extraction"]
    Coordinator --> UpdateState["Persistent Update State"]
    Coordinator --> LastGood["Last-Known-Good Recovery"]
    Coordinator --> ToolOps["Tool Operation Coordination"]
    Coordinator --> Launch["Platform Update Launcher"]
    Launch --> Result["Restart And Reconcile Result"]
    Result --> Info
```

The message model should remain free of service handles, filesystem paths, locks, process identifiers, and runtime state. Keeping those concerns outside the model makes it safe to serialize, persist temporarily, and pass between asynchronous components.

## Serialization Contract

### Outbound Representation

When serialized with Serde, the message uses the following conceptual JSON shape:

```json
{
  "version": "target-version",
  "downloadConfigurations": [
    {
      "os": "operating-system",
      "fileName": "downloaded-file",
      "targetFileName": "installed-file",
      "link": "https://download.example.invalid/client",
      "installationType": "installation-type"
    }
  ]
}
```

The example illustrates field naming only. The exact serialized value of `installationType` depends on the `InstallationType` definition and the selected artifact format. The model does not provide defaults for `version` or `download_configurations`; producers should supply both fields explicitly.

### Inbound Compatibility

Deserialization is governed by the nested `DownloadConfiguration` model as well as this message model. In particular, nested configuration data supports legacy aliases for the target filename and defaults for some optional installation metadata. Consumers should preserve the camel-case contract when producing new messages and should avoid relying on undocumented fields.

## State And Failure Boundaries

The message represents an instruction, not proof that an update succeeded. A successful deserialization only confirms that the request has the expected structural shape. It does not confirm that:

- the requested version is newer than the installed version;
- a configuration matches the current operating system;
- the download link is reachable;
- the artifact is valid or safe to execute;
- the target binary can be replaced;
- the client can restart successfully.

Those checks belong to the update service, download layer, platform adapters, and update recovery services. Update status should be reported through the separate client-information model rather than inferred from the presence of this message.

## Operational Considerations

### Version Handling

`version` is an opaque string at this model boundary. Version comparison, normalization, and downgrade policy must be implemented by the consuming update logic. Producers and consumers should agree on a version format before comparing values.

### Multiple Configurations

A message can include zero, one, or many download configurations because the field is a vector. Producers should include all configurations that may be selected for the target deployment, while consumers should explicitly handle an empty vector.

### Security

The model carries a download link but does not authenticate or verify the referenced artifact. Transport authentication, link policy, certificate validation, artifact integrity checks, permissions, and executable hardening must be enforced by the services that process the request.

### Backward Compatibility

Because the message is a transport contract, changes to field names or nested configuration semantics can affect deployed clients. Additive changes should preserve deserialization behavior where possible. Renaming serialized fields requires coordinated producer and consumer changes.

## Testing Guidance

Tests for this module should focus on contract behavior rather than update execution:

- serialize a message and assert that `downloadConfigurations` uses camel-case naming;
- deserialize a valid message containing multiple configurations;
- verify that an empty configuration list is representable;
- verify that nested filename aliases remain accepted where supported by `DownloadConfiguration`;
- verify round-trip serialization and deserialization for representative platform configurations;
- verify that malformed or missing required fields are rejected by deserialization.

Update workflow tests should be placed with the update service and platform updater components. They should cover configuration selection, download failures, replacement failures, restart behavior, and recovery independently from the message schema tests.

## Summary

Models Openframe Client Update is the compact contract for delivering an OpenFrame Client update request. `OpenFrameClientUpdateMessage` carries a target version and a list of `DownloadConfiguration` candidates using camel-case wire names. It deliberately separates transport data from update execution, allowing the OpenFrame Client update service to select an artifact, download it, persist progress, launch a platform-specific updater, and reconcile the result without expanding the message model's responsibilities.
