# Model Openframe Client Info

The Model Openframe Client Info module defines the durable status snapshot for an installed OpenFrame client. It is a small Rust data-model module in the upstream `openframe_agent_lib` artifact, used by the OpenFrame client runtime to represent its installed version, update target, executable location, and update timestamps.

The module contains two public types:

- `OpenFrameClientInfo`, the serialized client-information record.
- `ClientUpdateStatus`, the finite set of update states stored in that record.

Source implementation: [openframe_client_info.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/openframe_client_info.rs)

## Module Scope

The Model Openframe Client Info module is a model boundary, not an update executor. It does not download binaries, replace executables, restart services, or perform version comparisons. Those operations belong to surrounding client services. The model supplies a stable value that those services can read, modify, serialize, deserialize, and publish.

The module is part of the `openframe-client-core` tree and is assembled into the client runtime through the upstream `openframe_agent_lib` artifact. The repository ecosystem records that artifact as the Cargo dependency `openframe_agent_lib` at version `v0.0.5`.

## Architecture Overview

The model sits between client lifecycle services and persistence or message boundaries. The module tree identifies `openframe-client-info-service` as the surrounding service that exposes operations such as `get`, `save`, `update_version`, `reconcile_version`, `set_binary_path`, and `set_update_status`. Those service operations are the likely mutation boundary; `OpenFrameClientInfo` is the value being maintained.

```mermaid
flowchart LR
    UpdateFlow["Client Update Flow"] --> InfoService["OpenFrame Client Info Service"]
    InfoService --> InfoModel["OpenFrame Client Info"]
    InfoModel --> Status["Client Update Status"]
    InfoService --> Persistence["Client State Persistence"]
    InfoService --> Reporting["Client Status Reporting"]
```

The model itself has no runtime dependency on a database, message broker, operating-system API, or network client. Its direct code dependencies are Serde's `Serialize` and `Deserialize` traits, which provide the wire and persistence representation.

## Core Components

### OpenFrame Client Info

`OpenFrameClientInfo` is a default-constructible, cloneable, debuggable record with the following fields:

| Field | Type | Optionality | Purpose |
| --- | --- | --- | --- |
| `current_version` | `String` | Required | Version currently associated with the installed client binary. |
| `target_version` | `Option<String>` | Optional | Version the client is intended to reach during an update. |
| `status` | `ClientUpdateStatus` | Required | Current update lifecycle state. Defaults to `Current`. |
| `binary_path` | `String` | Required | Filesystem path associated with the client binary. |
| `last_update_check` | `Option<String>` | Optional | Timestamp or timestamp-like value for the most recent update check. |
| `last_updated` | `Option<String>` | Optional | Timestamp or timestamp-like value for the most recent completed update. |

The source model does not constrain the timestamp strings to a particular date-time type or format. Producers and consumers therefore need to agree on the timestamp convention used by the surrounding client services.

### Client Update Status

`ClientUpdateStatus` is an enum with lowercase Serde representation:

| Rust variant | Serialized value | Meaning |
| --- | --- | --- |
| `Current` | `current` | The installed client is considered current. |
| `Updating` | `updating` | An update is in progress or has been entered into the update phase. |
| `Updated` | `updated` | An update has completed successfully. |
| `Failed` | `failed` | The most recent update attempt failed. |

`Current` is the enum default. Because `OpenFrameClientInfo` also derives `Default`, a default record has an empty `current_version`, an empty `binary_path`, no target version, no timestamps, and `status` set to `Current`. An empty default record should therefore be treated as an initialization value rather than as proof that a real client is current.

## Data Flow

A normal update-information flow is represented by the surrounding service layer. The model records the result of each stage but does not perform the stage itself.

```mermaid
flowchart TD
    Check["Update Check"] --> CheckTime["Record Last Update Check"]
    CheckTime --> Target["Set Target Version"]
    Target --> Begin["Set Status Updating"]
    Begin --> Apply["Apply Client Update"]
    Apply --> Decision{"Update Successful?"}
    Decision -->|"Yes"| Complete["Set Status Updated"]
    Complete --> Version["Set Current Version"]
    Version --> UpdatedTime["Record Last Updated"]
    Decision -->|"No"| Failed["Set Status Failed"]
    UpdatedTime --> Save["Save Client Info"]
    Failed --> Save
    Save --> Report["Expose Or Publish State"]
```

The diagram describes the state contract rather than an implementation guarantee. The supplied model source defines the states and fields, while the exact ordering and persistence behavior are implemented by the client services that own the model.

## Serialization Contract

Both public types derive `Serialize` and `Deserialize`, so the record can cross JSON-like persistence and messaging boundaries supported by the client runtime.

`ClientUpdateStatus` uses `#[serde(rename_all = "lowercase")]`. Consumers must use lowercase status values when handling serialized data. For example, the status value is `updating`, not `Updating`.

A representative serialized shape is:

```json
{
  "current_version": "1.4.0",
  "target_version": "1.5.0",
  "status": "updating",
  "binary_path": "/opt/openframe/openframe-client",
  "last_update_check": "2026-02-03T10:15:00Z",
  "last_updated": null
}
```

The example illustrates the field names and enum encoding defined by the Rust model. The source code does not specify a required version format, path convention, or timestamp format, so those values must be supplied by the consuming service according to its platform and deployment rules.

## Lifecycle Semantics

### Initial State

A newly constructed `OpenFrameClientInfo` value starts with:

- Empty strings for `current_version` and `binary_path`.
- `None` for `target_version`, `last_update_check`, and `last_updated`.
- `ClientUpdateStatus::Current` for `status`.

The default status is convenient for construction but should be interpreted together with the presence or absence of version and path data.

### Update Preparation

Before applying an update, a surrounding service can populate `target_version`, record `last_update_check`, and change `status` to `Updating`. The model permits the target version to be absent, so callers should validate that an update target exists before attempting an update operation.

### Successful Completion

After a successful update, the surrounding service can set `current_version` to the installed version, record `last_updated`, clear or retain `target_version` according to its reconciliation policy, and set `status` to `Updated`. The model does not enforce these transitions.

### Failure Recovery

After a failed update, the surrounding service can set `status` to `Failed` while retaining `target_version` and diagnostic timing information. Retaining the target can help later reconciliation determine what was attempted, but the model does not prescribe whether it must be cleared.

### Reconciliation

The module tree associates version reconciliation with `OpenFrameClientInfoService::reconcile_version` and version mutation with `update_version`. These operations should be understood as service-level policies over this record. The model itself stores strings and does not compare semantic versions or inspect the binary at `binary_path`.

## Component Interaction

```mermaid
sequenceDiagram
    participant Updater as Client Update Service
    participant Info as Client Info Service
    participant Model as OpenFrame Client Info
    participant Store as State Store
    participant Consumer as Status Consumer
    Updater->>Info: Request client state change
    Info->>Model: Read or mutate fields
    Info->>Store: Persist serialized record
    Store-->>Info: Return saved state
    Info-->>Updater: Return update outcome
    Info->>Consumer: Provide current client information
```

This interaction separates responsibilities:

- The update service coordinates an update attempt.
- The client-information service owns model access and mutation policy.
- `OpenFrameClientInfo` defines the data shape.
- Persistence stores the serialized representation.
- Consumers interpret the record for status, diagnostics, or orchestration.

## Invariants And Validation Considerations

The Rust type definitions provide serialization, defaults, cloning, equality, and debugging support, but they do not implement validation. Consumers should apply the following checks at service boundaries:

1. Treat an empty `current_version` as unknown rather than as a valid release version.
2. Treat an empty `binary_path` as incomplete installation metadata.
3. Validate that `target_version` is present before starting a versioned update.
4. Parse timestamp strings using the format agreed by the persistence and reporting layers.
5. Handle unknown or incompatible serialized status values as a compatibility concern when data crosses independently upgraded components.
6. Avoid interpreting `Updated` as proof that the current binary is healthy without checking the broader update and startup state.

These are integration considerations derived from the unconstrained fields in the model; they are not runtime validations performed by the model source.

## Error And Compatibility Boundaries

The model has no methods that return errors. Serialization and deserialization errors are produced by the Serde integration used by the caller. Operational errors such as an inaccessible binary path, failed replacement, unavailable update source, or failed persistence are owned by surrounding services.

The serialized status strings are part of the compatibility surface. Adding a new enum variant requires coordinated handling by every consumer that deserializes or displays `ClientUpdateStatus`. Changing field names, optionality, or timestamp conventions likewise affects persisted records and messages.

## Testing Guidance

Tests for code using this module should cover:

- Default construction and the expected default status.
- Serialization of all four status variants to lowercase values.
- Deserialization of each lowercase status value.
- Round-trip serialization and deserialization of populated client information.
- Records with absent optional fields.
- Records containing failed-update state and a retained target version.
- Compatibility behavior for malformed timestamps, empty required strings, and unsupported status values at the service boundary.

The model's derived `PartialEq` and `Eq` implementations make complete-record equality suitable for focused unit tests and persistence round-trip assertions.

## Operational Role

At runtime, this model supports client self-description and update observability. The surrounding OpenFrame client can use it to answer questions such as:

- Which client version is currently recorded?
- Is an update underway, complete, or failed?
- Which version was targeted?
- Where is the client binary located?
- When was update state last checked or successfully changed?

It does not itself publish those values, initiate an update, or repair an inconsistent record. Those responsibilities remain with the services and publishers represented elsewhere in the `openframe-client-core` module tree.

## Source And Ownership

- **Implementation:** `clients/openframe-client/src/models/openframe_client_info.rs`
- **Upstream repository:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- **Artifact context:** `openframe_agent_lib`, consumed by the OpenFrame client
- **Primary public types:** `OpenFrameClientInfo`, `ClientUpdateStatus`
- **Local repository role:** The OpenFrame OSS Tenant assembles the client runtime and its supporting services; the model implementation is supplied by the upstream library artifact.
