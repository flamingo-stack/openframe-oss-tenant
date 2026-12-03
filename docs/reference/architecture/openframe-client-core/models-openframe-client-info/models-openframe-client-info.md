# Models Openframe Client Info

The Models Openframe Client Info module defines the durable status record for the installed OpenFrame client. It is a small Rust data-model module with two public types: `OpenFrameClientInfo`, which stores the client version and installation metadata, and `ClientUpdateStatus`, which describes the client update lifecycle.

The module is supplied by the `openframe_agent_lib` Cargo artifact from OpenFrame OSS Library and is used by the OpenFrame client runtime in this repository. The source file is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/openframe_client_info.rs).

## Module Scope

Models Openframe Client Info is a serialization boundary, not an update engine. It does not perform version comparison, download binaries, replace executables, or persist records by itself. Those responsibilities belong to surrounding client services, especially the OpenFrame client information and update services represented in the module tree.

Its responsibilities are to:

- represent the currently installed client version;
- optionally represent the version the client is moving toward;
- report whether an update is current, in progress, complete, or failed;
- identify the active client binary path; and
- retain timestamps for update checks and successful updates.

## Position in the OpenFrame Client

The model belongs to the `openframe-client-core` client library. The surrounding runtime can read or update this record while coordinating startup, update application, binary replacement, and recovery. The model also provides the stable shape that can cross persistence or messaging boundaries through Serde serialization.

```mermaid
flowchart LR
    UpdateService["OpenFrame Client Update Service"] --> InfoService["OpenFrame Client Info Service"]
    InfoService --> ClientInfo["OpenFrame Client Info"]
    ClientInfo --> Storage["Configuration or Local State"]
    InfoService --> Binary["Client Binary"]
    UpdateService --> Status["Client Update Status"]
    Status --> ClientInfo
```

The diagram describes the model's role rather than a direct call graph. The supplied components establish the model types; the names of the surrounding services indicate the orchestration responsibilities that consume and modify the record.

## Public Types

### Client Update Status

`ClientUpdateStatus` is a serializable enum describing the state of an OpenFrame client update.

| Variant | Wire representation | Meaning |
| --- | --- | --- |
| `Current` | `current` | The installed client is considered current and no update is pending. |
| `Updating` | `updating` | An update operation is in progress or has been reserved for application. |
| `Updated` | `updated` | An update has completed successfully. |
| `Failed` | `failed` | The most recent update attempt did not complete successfully. |

The enum derives `Default`, and its default value is `Current`. This makes a newly created `OpenFrameClientInfo` record conservative: it begins in a non-updating state unless the caller explicitly records another state.

The `lowercase` Serde rename policy applies to all variants. Consumers must therefore use lowercase strings when exchanging serialized data, rather than Rust's title-cased variant names.

### OpenFrame Client Info

`OpenFrameClientInfo` is a serializable aggregate containing the client installation's version, update, and executable-location metadata.

| Field | Rust type | Optional | Description |
| --- | --- | --- | --- |
| `current_version` | `String` | No | Version currently associated with the installed client. |
| `target_version` | `Option<String>` | Yes | Version targeted by an update, when an update target has been selected. |
| `status` | `ClientUpdateStatus` | No | Current update lifecycle state. Defaults to `Current`. |
| `binary_path` | `String` | No | Filesystem path of the client binary used by the installation. |
| `last_update_check` | `Option<String>` | Yes | Timestamp or timestamp-like value recorded for the latest update check. The model does not constrain its format. |
| `last_updated` | `Option<String>` | Yes | Timestamp or timestamp-like value recorded after an update. The model does not constrain its format. |

The struct also derives `Default`. Its default values are empty strings for the required string fields, `None` for optional fields, and `Current` for `status`. Callers that persist or publish the default value should populate `current_version` and `binary_path` before treating it as a complete installation record.

## Data Shape and Serialization

Both public types derive `Serialize` and `Deserialize`, allowing the record to be encoded and decoded by the client runtime. They also derive `Clone`, `Debug`, and equality traits appropriate for value objects. `OpenFrameClientInfo` derives `Default`; `ClientUpdateStatus` derives `Default` with `Current` as the selected variant.

The effective serialized object has this conceptual shape:

```json
{
  "current_version": "1.2.3",
  "target_version": "1.3.0",
  "status": "updating",
  "binary_path": "/opt/openframe/openframe-client",
  "last_update_check": "2026-01-15T10:30:00Z",
  "last_updated": "2025-12-20T08:00:00Z"
}
```

The example illustrates the field shape only. The model does not validate semantic version syntax, filesystem path validity, or timestamp syntax. It also does not provide defaults for missing serialized fields beyond what Serde's normal struct deserialization permits; producers should emit the complete record expected by their consumer.

## Update Lifecycle

The status and version fields work together to describe an update without embedding update mechanics in the model.

```mermaid
stateDiagram-v2
    [*] --> Current
    Current --> Updating: target selected
    Updating --> Updated: replacement succeeds
    Updating --> Failed: replacement fails
    Updated --> Current: new version confirmed
    Failed --> Updating: retry begins
    Failed --> Current: failure cleared or rollback completed
```

A typical state transition sequence is:

1. The client starts with `status: current` and a populated `current_version`.
2. An update coordinator selects a release and records its version in `target_version`.
3. The coordinator changes `status` to `updating` before downloading, staging, or replacing the binary.
4. On success, it records the resulting version in `current_version`, records `last_updated`, and changes the status to `updated`.
5. After the new version is confirmed during a later reconciliation, the record can return to `current`.
6. If the operation fails, the coordinator changes the status to `failed`; it may retain `target_version` to support diagnostics or a retry.

These steps are an integration contract inferred from the available fields and the surrounding service names. The model itself does not enforce legal transitions.

## Reconciliation Semantics

The model supports two related but distinct observations:

- **Desired state:** `target_version` records the version an update operation intends to install.
- **Observed state:** `current_version` records the version currently associated with the installation.

This distinction enables a reconciliation service to detect incomplete work. For example, a non-empty `target_version` combined with a different `current_version` can indicate that an update is pending, interrupted, or failed. A matching current and target version can be cleared or normalized by the surrounding service after successful confirmation.

Because versions are plain strings, comparison rules are outside this module. Callers must apply the client runtime's version-comparison policy rather than assuming that lexical string comparison is correct.

## Timestamp Semantics

`last_update_check` and `last_updated` are optional strings rather than a dedicated timestamp type. This keeps the model flexible across persistence and transport boundaries, but it places format and timezone responsibilities on callers.

Recommended producer behavior is:

- write a consistent, unambiguous timestamp representation;
- update `last_update_check` when checking for a release, even when no update is available;
- update `last_updated` only after the new binary has been successfully applied and validated; and
- preserve `None` when an event has never occurred rather than manufacturing a timestamp.

The type definition does not itself guarantee any of these behaviors.

## Persistence and Runtime Interaction

The model is intended to be read and changed by the client-information service. A representative interaction is:

```mermaid
sequenceDiagram
    participant Coordinator as Update Coordinator
    participant Info as Client Info Service
    participant Record as OpenFrame Client Info
    participant Disk as Local State
    Coordinator->>Info: Request current client information
    Info->>Disk: Read serialized record
    Disk-->>Info: Record or missing state
    Info-->>Coordinator: Current version and update status
    Coordinator->>Info: Set target version and updating status
    Info->>Record: Modify value object
    Info->>Disk: Serialize and save record
    Coordinator->>Info: Report update result
    Info->>Record: Set status and timestamps
    Info->>Disk: Persist reconciled record
```

The sequence identifies the boundaries exposed by the available type and service names. It does not imply that storage is necessarily a particular file format or that every update operation is synchronous.

## Invariants and Caller Responsibilities

The data structure has few enforced invariants. Integrators should maintain the following logical rules:

- `current_version` should describe the binary at `binary_path`.
- `target_version` should describe an intended update, not an arbitrary historical version.
- `status: updating` should correspond to an active or recoverable update operation.
- `status: updated` should only be published after the replacement has succeeded.
- `last_updated` should not move backward during reconciliation.
- A failed update should remain diagnosable through its status and, when useful, its target version.
- Paths and timestamps should be normalized by the service that produces them.

None of these rules is encoded in constructors, setters, or validation methods because this module contains only the enum and struct definitions.

## Error Handling and Compatibility

There are no fallible methods in the supplied components. Serialization, deserialization, persistence, and update validation errors are handled by the callers.

Compatibility considerations include:

- adding a new enum variant can require consumers to handle a new lowercase wire value;
- renaming a field changes the serialized contract unless an explicit Serde rename is introduced;
- changing optional fields to required fields can make older records fail to deserialize; and
- changing the timestamp or version representation would affect every persistence and messaging boundary that uses the record.

Changes to this module should therefore be reviewed together with the OpenFrame client information service, update service, persistence code, and any API or message consumers.

## Source And Ownership

- **Providing artifact:** `openframe_agent_lib`.
- **Owning source repository:** OpenFrame OSS Library.
- **Source module:** `clients/openframe-client/src/models/openframe_client_info.rs`.
- **Language:** Rust.
- **Public components:** `ClientUpdateStatus` and `OpenFrameClientInfo`.

The source implementation is available at [openframe_client_info.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/openframe_client_info.rs).
