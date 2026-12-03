# Models Openframe Client Info

## Overview

The Models Openframe Client Info module defines the persisted and serialized status snapshot for the OpenFrame client binary. It is implemented in the OpenFrame OSS Library and consumed at runtime by the OpenFrame client shipped by OpenFrame OSS Tenant.

The model records the installed client version, an optional requested target version, the current update lifecycle state, the binary location, and timestamps for update checks and successful updates. It is a data model rather than an active update engine: update orchestration belongs to the surrounding client services, while this module provides the stable shape used to exchange and retain update information.

Source: [OpenFrame Client Info model](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/openframe_client_info.rs)

## Module Position

The module is a child of the OpenFrame Client Core model layer. Its definitions are part of the Rust `openframe_agent_lib` artifact, consumed by the tenant's OpenFrame client runtime. The module has two public types:

- `ClientUpdateStatus`, an update-state enumeration.
- `OpenFrameClientInfo`, the client update and installation snapshot.

The module has no standalone network or storage behavior. Callers provide persistence, transport, and update policy around the model.

```mermaid
flowchart LR
    Runtime["OpenFrame Client Runtime"] --> Model["Models Openframe Client Info"]
    Model --> Status["ClientUpdateStatus"]
    Model --> Info["OpenFrameClientInfo"]
    Runtime --> Services["Client Update And Info Services"]
    Services --> Model
```

## Responsibilities

### Represent Client Update State

`ClientUpdateStatus` communicates the high-level state of a client update:

| Variant | Meaning |
|---|---|
| `Current` | The client is at its current version. This is the default state. |
| `Updating` | An update is in progress or has been initiated. |
| `Updated` | An update operation has completed successfully. |
| `Failed` | An update operation did not complete successfully. |

The enum derives `Default`, so a newly default-constructed status is `Current`. It also derives `Serialize`, `Deserialize`, `PartialEq`, and `Eq`, allowing callers to serialize it and compare states directly.

### Describe the Installed Client

`OpenFrameClientInfo` groups the client identity and update metadata into one serializable record. It derives `Default`, so all string fields start empty, optional fields start absent, and `status` starts as `Current`.

### Provide A Serialization Contract

Both public types derive Serde serialization and deserialization. `ClientUpdateStatus` uses `#[serde(rename_all = "lowercase")]`, so its wire values are lowercase strings such as `current`, `updating`, `updated`, and `failed`.

`OpenFrameClientInfo` uses its Rust field names as its serialized field names because no field-level rename rules are declared in the source.

## Type Model

```mermaid
classDiagram
    class OpenFrameClientInfo {
        +String current_version
        +Option~String~ target_version
        +ClientUpdateStatus status
        +String binary_path
        +Option~String~ last_update_check
        +Option~String~ last_updated
    }

    class ClientUpdateStatus {
        <<enumeration>>
        Current
        Updating
        Updated
        Failed
    }

    OpenFrameClientInfo --> ClientUpdateStatus : status
```

## Public Types

### ClientUpdateStatus

`ClientUpdateStatus` is a four-state enum for the client binary update lifecycle.

```rust
pub enum ClientUpdateStatus {
    Current,
    Updating,
    Updated,
    Failed,
}
```

The source marks `Current` as the default variant. Because serialization uses lowercase naming, the logical values map to the following wire representation:

```text
Current  -> current
Updating -> updating
Updated  -> updated
Failed   -> failed
```

The model does not encode a failure reason, progress percentage, or error details. Such information must be represented by a surrounding service or another message if required.

### OpenFrameClientInfo

`OpenFrameClientInfo` contains the following fields:

| Field | Rust type | Required in the type | Description |
|---|---|---:|---|
| `current_version` | `String` | Yes | Version currently associated with the installed or running client. |
| `target_version` | `Option<String>` | No | Version the client is expected to reach. Absence means no target is recorded. |
| `status` | `ClientUpdateStatus` | Yes | Current update lifecycle state. Defaults to `Current`. |
| `binary_path` | `String` | Yes | Filesystem path associated with the client binary. |
| `last_update_check` | `Option<String>` | No | Timestamp or timestamp-like value for the most recent update check. The model does not constrain its format. |
| `last_updated` | `Option<String>` | No | Timestamp or timestamp-like value for the most recent completed update. The model does not constrain its format. |

The timestamp fields are strings rather than a dedicated date-time type. Consequently, format validation and timezone conventions are responsibilities of the caller that writes or interprets them.

## Lifecycle And Data Flow

The model supports a state snapshot flow. The surrounding update service can load or construct the snapshot, change its status as work progresses, and save or publish the result. The exact persistence mechanism is outside this module.

```mermaid
flowchart TD
    Start["Client Starts Or Loads State"] --> Snapshot["OpenFrameClientInfo Snapshot"]
    Snapshot --> Check["Update Check"]
    Check --> Decision{{"Update Needed?"}}
    Decision -->|"No"| Current["status = current"]
    Decision -->|"Yes"| Plan["Set target_version"]
    Plan --> Updating["status = updating"]
    Updating --> Outcome{{"Update Succeeds?"}}
    Outcome -->|"Yes"| Updated["status = updated"]
    Outcome -->|"No"| Failed["status = failed"]
    Current --> Save["Persist Or Publish Snapshot"]
    Updated --> Save
    Failed --> Save
```

This flow describes the states available to callers, not an implementation of update orchestration. The model itself does not perform version comparison, download binaries, replace files, restart services, or persist records.

## Serialization Contract

A representative serialized shape is shown below. It illustrates the field names and lowercase status values defined by the source; timestamp values remain opaque strings to the model.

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

A completed update can be represented as follows:

```json
{
  "current_version": "1.5.0",
  "target_version": null,
  "status": "updated",
  "binary_path": "/opt/openframe/openframe-client",
  "last_update_check": "2026-02-03T10:15:00Z",
  "last_updated": "2026-02-03T10:16:12Z"
}
```

Consumers should treat the lowercase enum values as part of the wire contract. Producers should avoid inventing additional status strings because deserialization is defined by the enum variants in this module.

## Integration With OpenFrame Client Services

The module tree identifies `OpenFrameClientInfoService` as the service responsible for operations around this model. Its exposed operations include retrieval, saving, version reconciliation, binary-path assignment, update-status assignment, and version updates. Those operations provide the behavioral boundary around the otherwise passive model.

The module tree also identifies `OpenFrameClientUpdateService` and update-handler components that participate in client update processing. Their relationship to this model can be summarized as follows:

```mermaid
sequenceDiagram
    participant Handler as Update Handler
    participant Update as Client Update Service
    participant Info as Client Info Service
    participant Model as Client Info Model

    Handler->>Update: Start Or Apply Client Update
    Update->>Info: Set Update Status
    Info->>Model: Update Snapshot
    Update->>Info: Update Version And Binary Path
    Info->>Model: Save Snapshot
    Info-->>Handler: Report Current Snapshot
```

The sequence shows the model boundary and the named service responsibilities from the module tree. It does not imply a particular storage backend or transport protocol.

## Defaults And Invariants

The derived defaults establish a predictable initial record:

- `current_version` is an empty string.
- `target_version` is absent.
- `status` is `Current`.
- `binary_path` is an empty string.
- `last_update_check` is absent.
- `last_updated` is absent.

The source does not enforce additional invariants. In particular, it does not require:

- `current_version` to be non-empty.
- `binary_path` to identify an existing file.
- `target_version` to differ from `current_version`.
- timestamp strings to follow a specific format.
- `Updated` to imply that `last_updated` is present.
- `Failed` to include an error message.

These checks belong in the service or application layer that constructs and uses the model.

## Operational Considerations

### Version Handling

The model stores versions as strings and does not compare them. Version ordering, normalization, and reconciliation are handled by higher-level client services or version utilities.

### Filesystem Handling

`binary_path` is descriptive data. The model does not check permissions, existence, platform conventions, or whether the path points to an executable.

### Timestamp Handling

The two timestamp fields are optional strings. Callers should establish one consistent format, preferably with an explicit timezone, before persisting or exchanging records.

### Failure Reporting

`ClientUpdateStatus::Failed` indicates only the broad outcome. Detailed diagnostics should be logged or carried by the update service because this model has no error field.

## Maintenance Guidance

When extending this module:

1. Preserve the lowercase serialization contract for existing `ClientUpdateStatus` variants.
2. Consider backward compatibility before adding, removing, or renaming serialized fields.
3. Keep update behavior in the surrounding services rather than adding side effects to these data types.
4. Define timestamp and version conventions at the service boundary if the model remains string-based.
5. Update all producers and consumers when introducing a new status variant, because deserializers must recognize the new wire value.

## Summary

Models Openframe Client Info is the typed contract for OpenFrame client installation and update metadata. `ClientUpdateStatus` captures the lifecycle state, while `OpenFrameClientInfo` records the current and target versions, binary location, and update timestamps. Serde derives make the types suitable for persistence and message exchange, and the surrounding client information and update services provide the lifecycle behavior that the model intentionally does not contain.
