# Models Package Adopt Status

The Models Package Adopt Status module defines the serialized status event emitted after a package-adoption request is processed by the OpenFrame client. It provides the event subject, the common event envelope, the terminal adoption states, successful adoption outcomes, and failure reasons.

This module is supplied by the `openframe_agent_lib` client library in the OpenFrame OSS Library and is used at runtime by the tenant's OpenFrame client. The documented source is [package_adopt_status.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_adopt_status.rs).

## Purpose and Scope

Models Package Adopt Status is a wire-model module rather than an adoption executor. It does not select a package manager, perform installation work, or decide whether a package can be adopted. Instead, it gives the client a stable representation for reporting the result of that work.

The module has four responsibilities:

- Construct the machine-scoped subject used to publish adoption status events.
- Carry event correlation and timing data through `PackageAdoptStatusMessage`.
- Represent terminal success and failure through `AdoptState`.
- Normalize result and failure values into serialized `SCREAMING_SNAKE_CASE` values.

The module contains no deserialization implementation, persistence layer, network client, retry loop, or direct dependency on a package-manager implementation.

## Position in the Client Architecture

The module belongs to the models portion of `openframe-client`. A package-adoption command is handled elsewhere; that processing code can create a `PackageAdoptStatusMessage` and publish it using the subject returned by `package_adopt_status_subject`.

```mermaid
flowchart LR
    Request["Package Adopt Request"] --> Processor["Package Adoption Processing"]
    Processor --> State["AdoptState"]
    State --> Message["PackageAdoptStatusMessage"]
    Message --> Subject["package_adopt_status_subject"]
    Subject --> Publisher["Client Message Publisher"]
    Publisher --> Broker["Message Transport"]
```

The module is therefore a contract boundary between package-adoption processing and consumers of client status events. The source file is part of the OpenFrame OSS Library, while the client binary in this repository runs the resulting model code.

## Core Components

### PackageAdoptStatusMessage

`PackageAdoptStatusMessage` is the top-level serialized event envelope. Its fields are:

| Field | Rust type | Serialized form | Purpose |
| --- | --- | --- | --- |
| `event_id` | `String` | `eventId` | Identifies this emitted status event. |
| `request_id` | `String` | `requestId` | Correlates the status with the adoption request. |
| `machine_id` | `String` | `machineId` | Identifies the client machine reporting the result. |
| `at` | `String` | `at` | Carries the event timestamp supplied by the caller. |
| `state` | `AdoptState` | Flattened fields | Identifies whether adoption completed or failed and carries the state-specific data. |
| `message` | `String` | `message` | Provides human-readable status context. |

The structure derives `Serialize`, so its primary responsibility is producing the outbound wire representation. It also derives `Debug`, `Clone`, `PartialEq`, and `Eq`, which support diagnostics, copying, and value-based tests.

The `state` field uses `#[serde(flatten)]`. Consequently, the state discriminator and state-specific fields appear at the same level as the envelope fields rather than inside a nested `state` object.

### AdoptState

`AdoptState` is a tagged enum with the serialized discriminator `state`:

- `Done` represents a completed adoption attempt. It contains `outcome` and `restartRequired`.
- `Failed` represents an unsuccessful attempt. It contains `reason`.

The enum uses `rename_all = "SCREAMING_SNAKE_CASE"` for variant values and `rename_all_fields = "camelCase"` for fields. A completed event therefore uses `state: "DONE"`, while a failed event uses `state: "FAILED"`.

### AdoptOutcome

`AdoptOutcome` describes how a successful adoption concluded:

| Variant | Wire value | Meaning |
| --- | --- | --- |
| `AdoptedInPlace` | `ADOPTED_IN_PLACE` | The existing installation was adopted without reinstalling it. |
| `Reinstalled` | `REINSTALLED` | Adoption completed by reinstalling the package or application. |
| `AlreadyManaged` | `ALREADY_MANAGED` | The target was already under management. |

The enum derives `Copy` in addition to the common diagnostic and serialization traits, so outcome values are inexpensive value types.

### AdoptFailReason

`AdoptFailReason` classifies why adoption could not complete:

| Variant | Wire value | Interpretation |
| --- | --- | --- |
| `NotSupported` | `NOT_SUPPORTED` | The target or operation is not supported. |
| `ManagerMissing` | `MANAGER_MISSING` | The required package manager is unavailable. |
| `NoUserSession` | `NO_USER_SESSION` | A required user session is unavailable. |
| `NotFound` | `NOT_FOUND` | The target could not be located. |
| `IdentityUnknown` | `IDENTITY_UNKNOWN` | The target identity could not be determined. |
| `IdentityMismatch` | `IDENTITY_MISMATCH` | The discovered identity does not match the requested identity. |
| `NeedsAdmin` | `NEEDS_ADMIN` | Administrative privileges are required. |
| `NotOlder` | `NOT_OLDER` | The installed target does not meet the expected older-version condition. |
| `VersionUnknown` | `VERSION_UNKNOWN` | The relevant version could not be determined. |
| `AppRunning` | `APP_RUNNING` | The application is currently running. |
| `RunningUnknown` | `RUNNING_UNKNOWN` | The running state could not be determined. |
| `RestartPending` | `RESTART_PENDING` | A restart is already pending. |
| `ManagerError` | `MANAGER_ERROR` | The package manager reported an error. |
| `Timeout` | `TIMEOUT` | The adoption operation exceeded its allowed time. |

Like `AdoptOutcome`, this enum derives `Copy`, making it suitable for compact status classification.

### package_adopt_status_subject

`package_adopt_status_subject(machine_id: &str) -> String` builds the machine-specific subject from the constant kind `package-adopt.status`:

```text
machine.<machine_id>.package-adopt.status
```

For example, a machine identifier of `machine-42` produces the subject `machine.machine-42.package-adopt.status`. The function performs string formatting only; it does not validate, escape, or normalize the supplied machine identifier.

## Wire Format

All model fields use `camelCase` names where field renaming applies, and enum variants use `SCREAMING_SNAKE_CASE`. Because `AdoptState` is flattened, a successful event has this shape:

```json
{
  "eventId": "event-123",
  "requestId": "request-456",
  "machineId": "machine-42",
  "at": "2026-01-15T12:00:00Z",
  "state": "DONE",
  "outcome": "ADOPTED_IN_PLACE",
  "restartRequired": false,
  "message": "Package adopted"
}
```

A failed event has the corresponding failed-state shape:

```json
{
  "eventId": "event-124",
  "requestId": "request-456",
  "machineId": "machine-42",
  "at": "2026-01-15T12:00:05Z",
  "state": "FAILED",
  "reason": "MANAGER_MISSING",
  "message": "The required package manager is unavailable"
}
```

The examples describe the serialized field layout. The Rust model does not impose timestamp parsing or message-content validation: `at` and `message` remain caller-provided strings.

## State and Data Flow

The event lifecycle is terminal from the model's perspective. Processing code determines the result, creates one of the two `AdoptState` variants, embeds it into the event envelope, derives the subject from the machine identifier, and sends the serialized message.

```mermaid
flowchart TD
    Start["Adoption Attempt"] --> Decision{{"Adoption Completed?"}}
    Decision -->|"Yes"| Outcome["Select AdoptOutcome"]
    Outcome --> Done["AdoptState::Done"]
    Done --> Restart["Set restartRequired"]
    Decision -->|"No"| Reason["Select AdoptFailReason"]
    Reason --> Failed["AdoptState::Failed"]
    Restart --> Envelope["Build PackageAdoptStatusMessage"]
    Failed --> Envelope
    Envelope --> Subject["Build machine-scoped subject"]
    Subject --> Serialize["Serialize with Serde"]
    Serialize --> Publish["Publish status event"]
```

The model itself does not transition between states. `Done` and `Failed` are immutable enum values selected by the caller, and `PackageAdoptStatusMessage` is an immutable value after construction unless the caller explicitly replaces or clones it.

## Serialization Rules

The serialization contract is defined by the Serde attributes in the source:

1. `PackageAdoptStatusMessage` is serialized as an object.
2. `AdoptState` supplies a `state` discriminator because it is tagged with `#[serde(tag = "state")]`.
3. `AdoptState` is flattened into the parent object.
4. Enum variants use uppercase names separated by underscores.
5. State-specific fields use camel-case names, including `restartRequired`.
6. The subject is not part of the JSON body; it is computed separately for message routing.

Consumers should treat the discriminator and enum values as contract values rather than display text. In particular, `DONE` and `FAILED` identify the state, while `ADOPTED_IN_PLACE`, `REINSTALLED`, and `ALREADY_MANAGED` identify successful outcomes.

## Integration Boundaries

### Package Adoption Processing

The package-adoption processor is responsible for deciding which `AdoptOutcome` or `AdoptFailReason` applies and for setting `restart_required` when a completed operation requires a restart. Models Package Adopt Status only records that decision.

### Message Publication

A publisher is responsible for using `package_adopt_status_subject` and serializing the message. The model does not open a connection, select a transport, acknowledge delivery, or retry publication.

### Event Consumers

Consumers can correlate events with `requestId`, identify the reporting machine with `machineId`, and branch on `state`. For `DONE`, they can inspect `outcome` and `restartRequired`; for `FAILED`, they can inspect `reason`. The free-form `message` should be treated as explanatory context rather than the machine-readable classification.

## Failure and Restart Semantics

A failed adoption always carries one `AdoptFailReason`; there is no separate retryable flag in this model. Whether a particular reason should be retried, remediated, or surfaced to an operator must be decided by the processing or consuming layer.

A successful adoption always carries `restartRequired`. This makes restart impact explicit even when the outcome is `AlreadyManaged` or `AdoptedInPlace`. The field is not present in the failed variant because restart applicability is only reported for the completed state.

## Operational Considerations

- Preserve `eventId` and `requestId` when forwarding or persisting events so duplicate detection and request correlation remain possible.
- Use the machine-scoped subject generated by the helper rather than reconstructing the kind string in multiple callers.
- Keep enum wire values stable. Changing a variant name or its Serde rename is a protocol change for downstream consumers.
- Do not use `message` as the sole source for automation. Use `state`, `outcome`, and `reason` for machine decisions.
- Treat unknown future enum values as a compatibility concern in consumers, because this version of the model enumerates the currently supported outcomes and reasons.

## Relationship to Adjacent Models

The module is specifically the status counterpart to the package-adoption request and is conceptually related to package references and package-update status models in the broader `openframe-client` model tree. Those modules are not duplicated here: this document covers only the adoption-status event contract defined in `package_adopt_status.rs`.

## Summary

Models Package Adopt Status is a small but important protocol boundary. It turns the result of a package-adoption operation into a machine-scoped event with correlation metadata, explicit terminal state, typed success or failure classification, and a restart signal. Its behavior is intentionally limited to value modeling, subject construction, and Serde serialization; execution, transport, persistence, and retry policy belong to surrounding client services.
