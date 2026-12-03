# Models Package Update Status

## Overview

The Models Package Update Status module defines the wire contract for reporting the lifecycle of a package update on an OpenFrame client. It is implemented in the `openframe_agent_lib` client artifact from OpenFrame OSS Library and is used at runtime by this repository's OpenFrame client services.

The module represents one event in an update request rather than the complete history of that request. Each event identifies the machine, package, request, source, and timestamp, then carries details for exactly one high-level state: waiting, done, or failed.

Source implementation: [package update status model](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_update_status.rs).

## Purpose And Scope

The Models Package Update Status module provides the serialization model for status messages emitted by package-update processing. Its responsibilities are deliberately narrow:

- Define the `package-update.status` message kind.
- Construct the machine-scoped subject used to publish status events.
- Identify the update request and package involved in an event.
- Describe waiting conditions, successful completion, and failure outcomes.
- Preserve optional diagnostic and operational details without emitting empty fields.
- Classify selected failure reasons as retryable.
- Serialize enum values using the protocol's established naming conventions.

The module does not execute package-manager commands, decide whether an update may start, close running applications, or schedule retries. Those behaviors belong to the package-manager and update orchestration services that consume or produce this contract.

## Runtime Context

The repository consumes the OpenFrame OSS Library Maven artifacts at version `7.0.11` and the `openframe_agent_lib` Cargo artifact at version `v0.0.5`. The source file documented here belongs to the client library side of that dependency boundary. In the running client, package-update orchestration creates status values and publishes them through the client's messaging infrastructure.

The surrounding client responsibilities can be understood as four layers:

1. **Update orchestration** decides what operation is being attempted and advances it through its lifecycle.
2. **Package models** identify the package and update source associated with the operation.
3. **Status models** encode the current lifecycle event using this module.
4. **Transport and reporting** publish the encoded message on the machine-scoped status subject.

```mermaid
flowchart LR
    Orchestrator["Package Update Orchestrator"] -->|"Build lifecycle event"| StatusModel["Models Package Update Status"]
    PackageModel["Package Reference And Update Source"] -->|"Identify operation"| StatusModel
    StatusModel -->|"Serialize status message"| Publisher["Client Message Publisher"]
    Publisher -->|"Publish on subject"| StatusStream["Package Update Status Stream"]
```

## Message Contract

### Package Update Status Message

`PackageUpdateStatusMessage` is the top-level event envelope. Its serialized field names use lower camel case because the structure is annotated with `serde(rename_all = "camelCase")`.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `eventId` | `String` | Yes | Unique identifier for this lifecycle event. |
| `requestId` | `String` | Yes | Identifier shared by events belonging to one update request. |
| `machineId` | `String` | Yes | Machine whose package is being updated. |
| `at` | `String` | Yes | Event timestamp represented as a string. The model does not impose a timestamp format. |
| `source` | `UpdateSource` | Yes | Origin or mode of the requested update, defined by the package-update model family. |
| `package` | `PackageRef` | Yes | Package identity, defined by the package-reference model family. |
| `installedVersion` | `Option<String>` | No | Version observed as installed when the event was created. Omitted when unavailable. |
| `availableVersion` | `Option<String>` | No | Version available from the package manager. Omitted when unavailable. |
| `state` | `UpdateStatus` | Yes | High-level lifecycle state. |
| `waiting` | `Option<Waiting>` | No | Detail for a `WAITING` event. Omitted for other states. |
| `done` | `Option<Done>` | No | Detail for a `DONE` event. Omitted for other states. |
| `failed` | `Option<Failed>` | No | Detail for a `FAILED` event. Omitted for other states. |

The optional detail objects use `skip_serializing_if = "Option::is_none"`, so absent details do not appear as `null` fields in serialized output. Deserialization supplies an empty value for optional collections where the model specifies `serde(default)`.

### State Values

`UpdateStatus` has three protocol values. Because it uses `SCREAMING_SNAKE_CASE` serialization, the values on the wire are `WAITING`, `DONE`, and `FAILED`.

```mermaid
stateDiagram-v2
    [*] --> WAITING
    WAITING --> DONE
    WAITING --> FAILED
    DONE --> [*]
    FAILED --> [*]
```

The model does not enforce the state transitions shown in the diagram. It only represents an individual event; orchestration code is responsible for deciding whether a transition is valid and when to emit it.

## Waiting State

The `Waiting` structure explains why an update cannot proceed yet and whether the client is prompting or counting down before continuing.

| Field | Type | Meaning |
| --- | --- | --- |
| `reason` | `WaitReason` | Blocking condition. |
| `phase` | `WaitPhase` | User-facing or operational phase of the wait. |
| `holders` | `Vec<HolderInfo>` | Applications or users currently holding the update gate. Defaults to an empty list when absent during deserialization. |
| `closesAt` | `Option<String>` | Optional time by which the blocking application is expected to close or the waiting phase is expected to end. |

`WaitReason` serializes to one of the following values:

- `APP_RUNNING`: an application that must be closed is running.
- `MANAGER_BUSY`: the package manager is already handling another operation.
- `NO_USER_SESSION`: no interactive user session is available for the required operation.

`WaitPhase` serializes to `PROMPT` or `COUNTDOWN`. A `HolderInfo` value identifies the blocking application with `app` and may include the associated `user`.

## Successful Completion

The `Done` structure records the result and post-update requirements:

| Field | Type | Meaning |
| --- | --- | --- |
| `result` | `DoneResult` | Whether the package was upgraded or was already current. |
| `rebootRequired` | `bool` | Whether the package operation requires a reboot. |
| `relaunched` | `bool` | Whether an application or process was relaunched after the operation. |

`DoneResult` serializes to `UPGRADED` or `ALREADY_LATEST`. This allows consumers to distinguish a successful version change from a successful no-op.

## Failure Reporting

The `Failed` structure contains a normalized reason and optional diagnostics:

| Field | Type | Meaning |
| --- | --- | --- |
| `reason` | `FailReason` | Stable protocol classification of the failure. |
| `exitCode` | `Option<i64>` | Optional process exit code from the package manager or related command. |
| `message` | `Option<String>` | Optional human-readable diagnostic text. |

`FailReason` serializes to the following values:

| Reason | Meaning | Retryable |
| --- | --- | --- |
| `MANAGER_ERROR` | The package manager reported an operational error. | Yes |
| `MANAGER_MISSING` | The required package manager is unavailable. | No |
| `CLOSE_FAILED` | A required application could not be closed. | Yes |
| `TIMEOUT` | The operation or a required wait exceeded its time limit. | Yes |
| `NOT_SUPPORTED` | The requested operation is not supported on the client. | No |
| `SUPERSEDED` | A newer or replacement request took precedence. | No |
| `NOT_INSTALLED` | The target package is not installed. | No |
| `NOT_UPGRADABLE` | The target package cannot be upgraded. | No |

The `retryable` method is the authoritative classification implemented by the model. It returns `true` only for `MANAGER_ERROR`, `TIMEOUT`, and `CLOSE_FAILED`. It returns `false` for all other reasons. A retry controller should use this classification together with its own backoff, deduplication, and request-state rules rather than treating every failure as retryable.

The `name` method returns the stable screaming-snake-case wire name for a failure reason. This is useful when code needs the protocol name without serializing an entire `Failed` value.

## Subject Construction

The `package_update_status_subject` function creates a machine-scoped subject using the following format:

```text
machine.<machine_id>.package-update.status
```

The `PACKAGE_UPDATE_STATUS_KIND` constant supplies the final segment, `package-update.status`. Given a machine identifier, the function inserts it between the `machine.` prefix and the status kind.

```mermaid
flowchart TD
    MachineId["Machine Identifier"] --> SubjectFunction["package_update_status_subject"]
    StatusKind["package-update.status"] --> SubjectFunction
    SubjectFunction --> Subject["machine.machine-id.package-update.status"]
    StatusMessage["PackageUpdateStatusMessage"] --> Publisher["Status Publisher"]
    Subject --> Publisher
```

The function does not validate or normalize the supplied machine identifier. Callers are responsible for providing the identifier in the format expected by the messaging system.

## Event Construction And Publication Flow

A typical lifecycle uses the model as the boundary between package-update execution and message publication:

```mermaid
sequenceDiagram
    participant Request as Update Request
    participant Runner as Package Update Runner
    participant Model as Status Model
    participant Bus as Message Publisher
    participant Consumer as Status Consumer
    Request->>Runner: Start package update
    Runner->>Model: Create WAITING, DONE, or FAILED event
    Model-->>Runner: Serialized event contract
    Runner->>Bus: Publish on machine-scoped subject
    Bus->>Consumer: Deliver package update status
    Consumer-->>Consumer: Reconcile request and display status
```

The model supports multiple events for a single `requestId`. Consumers should use `eventId` to identify an individual event and `requestId` to correlate the lifecycle. The `at` field provides event ordering context, but consumers should not assume that timestamps alone guarantee delivery order.

## Component Relationships

The module has two direct model dependencies supplied by the same client model family:

- `PackageRef` identifies the package being acted on.
- `UpdateSource` identifies where or how the update request originated.

It also has an operational relationship with the package-update execution path:

- Package update runners determine when an event should be emitted.
- Package-manager state and order handling determine whether an event is waiting, successful, or failed.
- A publisher transports the serialized event using the subject created by `package_update_status_subject`.
- Consumers interpret the state-specific detail object and may initiate retry or user-visible remediation.

```mermaid
classDiagram
    class PackageUpdateStatusMessage {
        +String eventId
        +String requestId
        +String machineId
        +String at
        +UpdateSource source
        +PackageRef package
        +UpdateStatus state
        +Waiting waiting
        +Done done
        +Failed failed
    }
    class Waiting {
        +WaitReason reason
        +WaitPhase phase
        +HolderInfo[] holders
        +String closesAt
    }
    class HolderInfo {
        +String app
        +String user
    }
    class Done {
        +DoneResult result
        +bool rebootRequired
        +bool relaunched
    }
    class Failed {
        +FailReason reason
        +int exitCode
        +String message
        +retryable()
        +name()
    }
    PackageUpdateStatusMessage --> Waiting
    PackageUpdateStatusMessage --> Done
    PackageUpdateStatusMessage --> Failed
    Waiting --> HolderInfo
```

## Serialization Conventions

The Rust structures derive `Serialize` and `Deserialize`, making the module suitable for message payloads and persisted or test fixtures. The conventions are consistent across the contract:

- Struct fields use lower camel case on the wire.
- Enum variants use screaming snake case on the wire.
- Optional scalar fields are omitted when absent.
- The `holders` collection defaults to an empty vector when omitted during deserialization.
- The model preserves equality and cloning semantics through derived `PartialEq`, `Eq`, and `Clone` implementations.
- Debug formatting is available through the derived `Debug` implementation.

The source also declares a test module at `package_update_status_tests.rs`. The provided implementation excerpt does not expose the individual test cases, so consumers should treat the Rust type definitions and serialization annotations as the verified contract.

## Operational Guidance

### For Producers

1. Populate the envelope identifiers consistently across all events for one request.
2. Set `state` and populate the matching detail object.
3. Include version fields when the package manager has reliable version information.
4. Use the machine-scoped subject returned by `package_update_status_subject`.
5. Preserve the original failure reason instead of converting every error to `MANAGER_ERROR`.

### For Consumers

1. Correlate events by `requestId` and deduplicate by `eventId` where delivery can be repeated.
2. Treat `waiting` as optional at the type level and inspect it only when `state` is `WAITING`.
3. Use `DoneResult` to distinguish an upgrade from an already-current package.
4. Surface `rebootRequired` and `relaunched` as separate operational outcomes.
5. Retry only reasons classified by `FailReason::retryable`, subject to the consumer's own safety policy.
6. Treat unknown or malformed state detail as a contract error rather than silently assuming success.

## Boundary And Limitations

The Models Package Update Status module is a data-contract module. It does not guarantee that:

- events are delivered exactly once;
- events arrive in timestamp order;
- an operation will eventually leave the waiting state;
- a retry is safe in every environment;
- the optional timestamp, version, exit-code, or message fields use a globally validated format.

Those guarantees, if required, must be provided by the update runner, message transport, persistence layer, and consuming services.

## Summary

The Models Package Update Status module is the client-side protocol model for package update lifecycle events. It combines a stable machine-scoped subject, request and event correlation identifiers, package and source metadata, and state-specific details for waiting, successful, and failed outcomes. Its explicit retryability classification and omission of absent optional fields make the contract suitable for asynchronous reporting while leaving execution and policy decisions to the surrounding package-update services.
