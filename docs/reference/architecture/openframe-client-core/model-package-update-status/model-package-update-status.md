# Model Package Update Status

## Introduction

The Model Package Update Status module defines the event contract used by the OpenFrame client to report the lifecycle of a package update request. It is implemented in the `openframe_agent_lib` Rust artifact from the OpenFrame OSS Library and is consumed at runtime by the OpenFrame client.

The module is a transport model rather than an update executor. It describes the package, request, machine, timing, source, current lifecycle state, waiting context, completion result, or failure details. A status event is published on a machine-scoped NATS subject so services can observe progress without depending on the client’s internal package-manager implementation.

Source implementation: [package_update_status.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_update_status.rs).

## Module Role

The module provides four related responsibilities:

- It identifies the status stream with `PACKAGE_UPDATE_STATUS_KIND` and `package_update_status_subject`.
- It defines the envelope shared by every lifecycle event through `PackageUpdateStatusMessage`.
- It models the three top-level states: `WAITING`, `DONE`, and `FAILED`.
- It supplies state-specific payloads and failure classification, including the `retryable` and `name` helpers on `FailReason`.

The package update status model sits between package-update command handling and downstream status consumers. The package-update runner produces lifecycle outcomes, while the message model serializes those outcomes for publication and later processing by server-side or client-side listeners.

## Architecture Overview

```mermaid
flowchart LR
    Request["Package Update Request"] --> Runner["Package Update Runner"]
    Runner --> Model["Package Update Status Message"]
    Model --> Subject["Machine Status Subject"]
    Subject --> Consumers["Status Consumers"]
    Model --> Package["Package Reference"]
    Model --> Source["Update Source"]
```

The model depends on two shared types from the same client model family:

- `PackageRef` identifies the target package.
- `UpdateSource` records where or how the update request originated.

The package update status module does not select packages, execute package-manager commands, close applications, or perform retries. Those behaviors belong to the surrounding package-management and listener services. This module records their externally observable result.

## Status Event Envelope

`PackageUpdateStatusMessage` is serialized with camel-case field names. Its required fields are:

| Field | Type | Purpose |
| --- | --- | --- |
| `eventId` | `String` | Identifies this individual lifecycle event. |
| `requestId` | `String` | Correlates all events for one update request. |
| `machineId` | `String` | Identifies the machine reporting the event. |
| `at` | `String` | Records the event timestamp in the format selected by the surrounding protocol. |
| `source` | `UpdateSource` | Identifies the origin or mode of the update request. |
| `package` | `PackageRef` | Identifies the package being evaluated or updated. |
| `state` | `UpdateStatus` | Selects the active state payload. |

The optional fields are state-specific:

- `installedVersion` reports the version currently installed when available.
- `availableVersion` reports the version available to install when available.
- `waiting` is populated for a waiting event.
- `done` is populated for a successful or no-op completion.
- `failed` is populated for a failed update.

Optional fields use omission semantics: when a value is absent, serialization skips the field instead of emitting a null value. The `holders` collection in a waiting payload defaults to an empty list when omitted.

## Lifecycle States

```mermaid
stateDiagram-v2
    [*] --> WAITING
    WAITING --> WAITING: "Prompt or countdown continues"
    WAITING --> DONE: "Update proceeds"
    WAITING --> FAILED: "Gate or operation fails"
    DONE --> [*]
    FAILED --> [*]
```

`UpdateStatus` contains the following wire values:

| Rust variant | Wire value | Meaning |
| --- | --- | --- |
| `Waiting` | `WAITING` | The update cannot proceed immediately and is waiting on a gate or condition. |
| `Done` | `DONE` | The request reached a terminal completion state. |
| `Failed` | `FAILED` | The request reached a terminal failure state. |

The state enum is intentionally small. Detailed information is carried by the matching `Waiting`, `Done`, or `Failed` object rather than by adding more top-level states.

## Waiting State

The `Waiting` payload explains why an update is paused and how the pause is being presented:

| Field | Type | Purpose |
| --- | --- | --- |
| `reason` | `WaitReason` | The condition preventing immediate progress. |
| `phase` | `WaitPhase` | Whether the client is prompting or counting down. |
| `holders` | `HolderInfo[]` | Applications or users currently holding the update gate. |
| `closesAt` | `String?` | Optional time at which the waiting window is expected to close. |

`WaitReason` supports these conditions:

- `APP_RUNNING`: an application that must be closed is running.
- `MANAGER_BUSY`: the package manager is occupied by another operation.
- `NO_USER_SESSION`: the update requires a user session that is not currently available.

`WaitPhase` distinguishes `PROMPT` from `COUNTDOWN`. A prompt indicates that the client is asking for or awaiting a decision. A countdown indicates that the update is progressing toward an automatic transition.

Each `HolderInfo` identifies an application with `app` and may identify the associated `user`. This makes the waiting event useful for both machine automation and user-facing status displays.

## Completion State

The `Done` payload describes a terminal event that completed without an update error:

| Field | Type | Meaning |
| --- | --- | --- |
| `result` | `DoneResult` | Whether a newer package was installed or the package was already current. |
| `rebootRequired` | `bool` | Whether the operation requires a reboot. |
| `relaunched` | `bool` | Whether a closed application or process was relaunched. |

`DoneResult` has two values:

- `UPGRADED`: the package changed to a newer version.
- `ALREADY_LATEST`: no installation was required because the installed version was current.

This distinction prevents consumers from treating a successful no-op as an upgrade while still representing both outcomes with the terminal `DONE` state.

## Failure State

The `Failed` payload contains a structured reason and optional diagnostic details:

| Field | Type | Purpose |
| --- | --- | --- |
| `reason` | `FailReason` | Stable classification of the failure. |
| `exitCode` | `i64?` | Optional process exit code from the package manager or related operation. |
| `message` | `String?` | Optional human-readable diagnostic text. |

The supported failure reasons are:

| Reason | Meaning | Retryable |
| --- | --- | --- |
| `MANAGER_ERROR` | The package manager reported an operational error. | Yes |
| `MANAGER_MISSING` | The required package manager is unavailable. | No |
| `CLOSE_FAILED` | A required application or process could not be closed. | Yes |
| `TIMEOUT` | The operation or waiting period exceeded its allowed time. | Yes |
| `NOT_SUPPORTED` | The package or operation is unsupported on the current platform. | No |
| `SUPERSEDED` | A newer or replacement request took precedence. | No |
| `NOT_INSTALLED` | The expected installed package was not present. | No |
| `NOT_UPGRADABLE` | The package cannot be upgraded through the selected path. | No |

`FailReason::retryable` returns `true` only for `MANAGER_ERROR`, `TIMEOUT`, and `CLOSE_FAILED`. This is a policy classification for consumers and orchestration code; it does not itself schedule a retry.

`FailReason::name` returns the stable uppercase wire name for each reason. Keeping this mapping explicit avoids coupling serialized names to Rust enum formatting and gives status-stream consumers a consistent value.

## Subject Routing

The constant `PACKAGE_UPDATE_STATUS_KIND` is `package-update.status`. The `package_update_status_subject` function creates a machine-scoped subject using the following pattern:

```text
machine.<machine-id>.package-update.status
```

For example, a machine identifier of `machine-123` produces the subject `machine.machine-123.package-update.status`.

```mermaid
sequenceDiagram
    participant Runner as Package Update Runner
    participant Model as Status Model
    participant Nats as NATS Subject
    participant Consumer as Status Consumer
    Runner->>Model: Create lifecycle event
    Model->>Nats: Publish to machine-scoped subject
    Nats-->>Consumer: Deliver status event
    Consumer->>Consumer: Correlate by requestId
```

The subject includes the machine identifier so consumers can subscribe to one machine’s lifecycle stream. The `requestId` and `eventId` inside the payload provide correlation and event identity independent of transport delivery.

## Serialization Contract

The Rust types derive `Serialize` and `Deserialize`, making the model suitable for JSON message payloads and compatible with the surrounding NATS messaging layer.

Serialization conventions are:

- Struct fields use camel-case names such as `eventId`, `requestId`, `installedVersion`, and `rebootRequired`.
- Enum values use uppercase names with underscores, such as `ALREADY_LATEST` and `MANAGER_MISSING`.
- Absent optional values are omitted.
- An absent `holders` field deserializes to an empty list.
- `PackageUpdateStatusMessage` retains the state-specific object separately from the top-level state discriminator.

Consumers should treat `state` as the discriminator and read only the corresponding detail object. Producers should avoid emitting contradictory combinations, such as a `DONE` state with only a `failed` payload.

## Event Processing Flow

```mermaid
flowchart TD
    Start["Update Request Received"] --> Gate{"Can Update Now?"}
    Gate -->|"No"| Wait["Build Waiting Payload"]
    Wait --> PublishWait["Publish WAITING Event"]
    PublishWait --> Gate
    Gate -->|"Yes"| Execute["Run Package Operation"]
    Execute --> Result{"Operation Result"}
    Result -->|"Success"| Done["Build DONE Payload"]
    Result -->|"Failure"| Failed["Build FAILED Payload"]
    Done --> PublishDone["Publish Terminal Event"]
    Failed --> PublishFailed["Publish Terminal Event"]
```

The module supports repeated waiting events because a request can remain blocked while its phase, holders, or closing time changes. `DONE` and `FAILED` represent terminal observations for that request, while the request-level correlation identifier allows consumers to reconstruct the complete sequence.

## Relationships With Surrounding Components

The module tree places this model alongside the following related areas:

- The package-update command model supplies the incoming update request and its source information.
- The package reference model identifies the package and provides package matching information.
- The package-update command handler receives update commands and initiates processing.
- The package-update run manager coordinates package-manager execution and restart signals.
- The package-update order store tracks submitted, installing, changed, and finished operations.
- The package-update status reporter publishes rejected or superseded outcomes.
- The package manager report publisher forwards package-management information to downstream services.
- The result store and delivery models provide broader delivery durability and acknowledgement behavior.

These components are described here by role because their documentation files were not generated or verified in this run. The source implementation linked above is the verified implementation reference for this module.

## Operational Considerations

### Correlation

Use `requestId` to group all status events for one requested update. Use `eventId` to identify an individual event and prevent duplicate processing where the consumer requires idempotency.

### Retry Decisions

Use `FailReason::retryable` or the corresponding wire classification for a first-level retry policy. Do not retry automatically for permanent conditions such as an absent manager, unsupported package, superseded request, or a package that cannot be upgraded.

### Version Reporting

Treat `installedVersion` and `availableVersion` as optional observations. They may be unavailable during early waiting events or when the package manager cannot provide version data. The completion result remains authoritative for distinguishing an upgrade from an already-current package.

### Waiting Details

A waiting event can contain zero or more holders. An empty holder list does not mean that the update is ready; the `reason` and `phase` fields remain authoritative. `closesAt` is optional and should be treated as an estimate or protocol-defined deadline rather than as proof that an application has closed.

### Forward Compatibility

Consumers should preserve unknown fields when acting as pass-through components and should avoid assuming that every future state-specific field is present. The current model uses explicit enums, so protocol evolution should be coordinated with all status publishers and consumers.

## Summary

Model Package Update Status is the shared wire model for package-update lifecycle reporting in the OpenFrame client. It combines machine and request correlation, package and source identity, state-specific payloads, machine-scoped subject routing, and retry-aware failure classification. Its narrow responsibility keeps package-manager execution separate from status transport while giving downstream systems enough information to display progress, determine terminal outcomes, and make safe retry decisions.
