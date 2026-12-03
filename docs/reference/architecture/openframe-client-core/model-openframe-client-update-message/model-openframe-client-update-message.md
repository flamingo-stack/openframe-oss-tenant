# Model Openframe Client Update Message

The Model Openframe Client Update Message module defines the wire-level payload used to describe an available OpenFrame client update. It is implemented by the `OpenFrameClientUpdateMessage` Rust struct in the upstream OpenFrame OSS Library and is consumed at runtime through the `openframe_agent_lib` client artifact.

The model is intentionally small: it carries the target client version and the platform-specific download configurations that can be used to obtain that version. It does not perform downloading, installation, validation, process replacement, or restart management. Those responsibilities belong to the surrounding client update services and platform updater components.

## Module Location And Ownership

| Item | Value |
| --- | --- |
| Runtime library | `openframe_agent_lib` |
| Upstream source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) |
| Source file | `clients/openframe-client/src/models/openframe_client_update_message.rs` |
| Source revision | `7a569d782b661df3a80986fb78063b66ec1c244b` |
| Consuming service | OpenFrame OSS Tenant, through the OpenFrame client |
| Related model | `DownloadConfiguration` from `download_configuration` |

The OpenFrame OSS Tenant repository consumes the upstream Rust client library at the pinned Cargo version recorded for `openframe_agent_lib` in its ecosystem metadata. The model itself is defined upstream rather than duplicated in this repository.

## Purpose And Responsibilities

`OpenFrameClientUpdateMessage` provides a stable, serializable boundary between an update producer and the OpenFrame client update pipeline.

Its responsibilities are to:

- identify the requested or available client version through `version`;
- carry one or more candidate `DownloadConfiguration` values through `download_configurations`;
- support JSON serialization for outbound messages and deserialization for inbound messages;
- preserve platform-specific download information without embedding update execution logic.

Its non-responsibilities are equally important. The struct does not decide which configuration matches the current operating system, download an artifact, write an executable, launch an updater, or report installation status. Those operations are represented by adjacent client models and services in the broader `openframe-client-core` module.

## Architecture Overview

The model sits at the contract layer of the client update path. A producer supplies the target version and available download options. The client deserializes the payload, selects or processes a suitable configuration, and passes the update into the update service and platform-specific updater flow.

```mermaid
flowchart LR
    Producer["Update Producer"] -->|"Serialized Update Message"| Message["OpenFrameClientUpdateMessage"]
    Message -->|"Contains"| Config["DownloadConfiguration"]
    Message -->|"Target Version"| UpdateService["OpenFrame Client Update Service"]
    Config -->|"Platform Options"| Selector["Configuration Selection"]
    Selector --> Updater["Platform Updater"]
    UpdateService --> Updater
```

The diagram describes the model's contract role, not an implementation claim about a single call chain. The supplied source defines the data structure and derives serialization behavior; the actual update orchestration is implemented elsewhere in the client library.

## Data Model

The struct has two public fields:

| Field | Rust Type | Serialized Name | Meaning |
| --- | --- | --- | --- |
| `version` | `String` | `version` | Target OpenFrame client version represented by the message. |
| `download_configurations` | `Vec<DownloadConfiguration>` | `downloadConfigurations` | Ordered collection of download options associated with the target version. |

The type derives `Debug`, `Clone`, `Serialize`, and `Deserialize`. Consequently, callers can inspect and duplicate the value in memory and can convert it to or from the supported serialized representation using Serde.

### Version

`version` is a required string field. The model does not parse or compare the version itself. Version comparison and precedence decisions are handled by the client update logic and version utilities outside this model.

Because the field is a plain `String`, the message can carry the version format selected by the surrounding protocol. Consumers should treat it as protocol data and avoid assuming a particular numeric representation unless that contract is established by the producer and update service.

### Download Configurations

`download_configurations` is a required vector. Each entry is a `DownloadConfiguration`, which supplies the details needed to describe a downloadable client artifact for a platform or installation mode.

The vector allows a single update message to advertise multiple candidates. Selection, operating-system matching, folder extraction behavior, and version overrides are responsibilities associated with the download-configuration model and update workflow, not with `OpenFrameClientUpdateMessage` itself.

The source does not impose a non-empty constraint on the vector. An empty collection is therefore representable at the Rust type level, although producers should only emit it when an empty candidate set has a defined meaning for the consuming protocol.

## Serialization Contract

The struct uses `#[serde(rename_all = "camelCase")]`. Rust field names are therefore translated to camelCase in serialized payloads:

```json
{
  "version": "1.2.3",
  "downloadConfigurations": []
}
```

The exact fields nested inside `downloadConfigurations` are defined by `DownloadConfiguration`. They should be documented and validated according to that model's contract rather than inferred from this wrapper message.

Deserialization expects the same camelCase field names by default. The message has no optional fields, defaults, custom serializer, validation hook, or version migration logic in the supplied implementation.

## Data Flow

```mermaid
sequenceDiagram
    participant Source as "Update Producer"
    participant Client as "OpenFrame Client"
    participant Model as "OpenFrameClientUpdateMessage"
    participant Service as "Client Update Service"
    participant Platform as "Platform Updater"
    Source->>Client: "Send serialized update payload"
    Client->>Model: "Deserialize camelCase fields"
    Model-->>Client: "Version and download configurations"
    Client->>Service: "Pass update contract"
    Service->>Platform: "Apply platform-specific update"
    Platform-->>Service: "Update outcome"
```

This flow separates contract handling from execution. The model is created during deserialization or directly by Rust code, then read by the update path. It contains no methods, side effects, network calls, filesystem operations, or process-control behavior.

## Component Relationships

The closest relationships in the supplied module tree are:

- **Model Download Configuration**: supplies the element type for `download_configurations`.
- **OpenFrame Client Info**: represents the client's installed version and update status, which are conceptually related to the target `version` but are not fields of this message.
- **OpenFrame Client Update Service**: applies or reserves client updates after the message has been interpreted.
- **Update Handler Service**: manages update-state handling around boot attempts, pending updates, and failures.
- **Platform Updater Launcher**: starts the platform-specific updater after an update has been accepted.
- **Binary Writer And Cleanup Services**: support executable replacement and cleanup during update execution.

These components belong to the broader `openframe-client-core` module tree. The current module should remain a data contract and should not absorb orchestration or platform behavior from those neighboring components.

```mermaid
flowchart TD
    Contract["OpenFrameClientUpdateMessage"] --> Version["Target Version"]
    Contract --> Options["Download Configurations"]
    Options --> Matching["Platform Matching"]
    Version --> State["Client Update State"]
    Matching --> Reservation["Update Reservation"]
    Reservation --> Launch["Updater Launch"]
    Launch --> Replacement["Binary Replacement"]
    Replacement --> Report["Updated Client Status"]
```

## Typical Processing Lifecycle

1. An update producer constructs a payload containing a target `version` and one or more download configurations.
2. The OpenFrame client receives the serialized payload through its configured messaging or service boundary.
3. Serde deserializes the camelCase payload into `OpenFrameClientUpdateMessage`.
4. The client update workflow evaluates the available configurations against the current platform and installation context.
5. The update service reserves or applies the selected update.
6. Platform-specific updater code downloads, stages, replaces, or launches the new client binary as required.
7. Separate client information and update-state services record the resulting status.

The model is involved only in steps two through four as the representation of the incoming contract. It does not define the outcome state machine.

## Construction And Inspection

The struct has no custom constructor in the supplied source. Rust code can construct it directly with both required fields:

```rust
use openframe_agent_lib::models::download_configuration::DownloadConfiguration;
use openframe_agent_lib::models::openframe_client_update_message::OpenFrameClientUpdateMessage;

let update = OpenFrameClientUpdateMessage {
    version: "1.2.3".to_owned(),
    download_configurations: Vec::<DownloadConfiguration>::new(),
};
```

The example demonstrates the shape of the value. A production caller should populate the vector with valid `DownloadConfiguration` instances rather than an empty collection.

## Compatibility And Validation Considerations

When producing or consuming this message:

- use `downloadConfigurations`, not `download_configurations`, at the serialized boundary;
- provide both required top-level fields;
- preserve the version string supplied by the update contract unless the surrounding service explicitly normalizes it;
- validate that a selected download configuration matches the current operating system and installation mode before attempting an update;
- keep update execution, retries, restart handling, and failure recovery outside the model;
- treat additions to `DownloadConfiguration` as a nested-contract change and verify Serde compatibility with existing clients;
- avoid silently changing the field naming policy, because the camelCase mapping is part of the wire contract.

The struct does not itself reject unknown fields, enforce semantic version syntax, require a non-empty configuration list, or guarantee that any configuration is downloadable. Those checks must be performed by the protocol boundary or update service when required.

## Error And Failure Boundaries

The model introduces two principal failure boundaries:

1. **Deserialization failure**: malformed JSON, missing required fields, or an incompatible nested configuration can prevent construction of the value.
2. **Update workflow failure**: a successfully deserialized message can still fail later because no configuration matches the platform, an artifact cannot be downloaded, a binary cannot be replaced, or a restart is unsuccessful.

Keeping these boundaries separate makes failures easier to diagnose. Serialization errors indicate a contract or payload problem. Later update errors indicate operational, platform, or artifact-management problems.

## Testing Guidance

Tests for this module should focus on the contract rather than re-testing the updater implementation:

- serialize a populated value and assert the `downloadConfigurations` field name;
- deserialize a camelCase payload and verify both top-level fields;
- round-trip a value through Serde and compare the resulting fields;
- cover multiple download configurations to preserve ordering and collection behavior;
- verify the behavior expected for an empty configuration vector if the surrounding protocol permits it;
- test malformed or incomplete payloads at the boundary that owns validation.

The available code-graph snapshot reports no tests directly attached to this struct. Because graph coverage is partial, that result should not be interpreted as proof that no indirect or external tests exist.

## Source Reference

The implementation is maintained in the OpenFrame OSS Library:

[View `openframe_client_update_message.rs` in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/openframe_client_update_message.rs)

The source defines `OpenFrameClientUpdateMessage` as a two-field Serde model with camelCase serialization. All update execution behavior described here belongs to surrounding client components and should be verified against their implementations before changing the protocol or lifecycle.
