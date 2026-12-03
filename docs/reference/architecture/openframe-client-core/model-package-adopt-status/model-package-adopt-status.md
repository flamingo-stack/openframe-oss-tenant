# Model Package Adopt Status

## Overview

The Model Package Adopt Status module defines the wire-level status message emitted after the OpenFrame client processes a package-adoption request. It gives the control plane a machine-scoped, serialized record of whether adoption completed or failed, the resulting adoption outcome, whether a restart is required, and a human-readable message.

The module is implemented in the OpenFrame OSS Library and is consumed at runtime by the OpenFrame client. Its source of truth is [`package_adopt_status.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_adopt_status.rs).

## Role in the OpenFrame Client

Model Package Adopt Status is a protocol model rather than an adoption engine. It does not locate packages, invoke a package manager, change package ownership, or restart applications. Those operations are performed by the client’s package-adoption and command-processing services. This module provides the stable event contract those services can publish after an operation reaches a terminal state.

The surrounding client flow contains two relevant boundaries:

- An adoption command is received by the client command listener and handled by the package-adoption command path.
- The package-manager adoption service performs or coordinates adoption and reports a terminal result through this status model.

Because the model is serialized with Serde, the same Rust values can be published over the client’s messaging infrastructure without exposing Rust-specific enum syntax to consumers.

## Architecture Overview

```mermaid
flowchart LR
    Command["Package Adoption Command"] --> Handler["Package Adopt Handler"]
    Handler --> Runner["Package Adopt Runner"]
    Runner --> State["Adopt State"]
    State --> Message["Package Adopt Status Message"]
    Message --> Subject["Machine Scoped NATS Subject"]
    Subject --> ControlPlane["OpenFrame Control Plane"]
```

The model sits at the end of the adoption workflow. The handler and runner determine the result; `PackageAdoptStatusMessage` represents and transports that result.

## Core Components

### Package Adopt Status Message

`PackageAdoptStatusMessage` is the top-level serialized event.

| Field | Serialized name | Type | Purpose |
| --- | --- | --- | --- |
| `event_id` | `eventId` | `String` | Identifies this emitted event. |
| `request_id` | `requestId` | `String` | Correlates the status with the adoption request. |
| `machine_id` | `machineId` | `String` | Identifies the client machine that attempted adoption. |
| `at` | `at` | `String` | Carries the event timestamp in the caller-provided representation. |
| `state` | `state` plus variant fields | `AdoptState` | Describes terminal success or failure. The enum is flattened into the message. |
| `message` | `message` | `String` | Human-readable status detail. |

The struct uses `rename_all = "camelCase"`, so Rust field names such as `event_id`, `request_id`, and `machine_id` become `eventId`, `requestId`, and `machineId` on the wire. The `state` enum is flattened, which means its discriminator and payload fields appear alongside the top-level message fields rather than under a nested object.

### Adopt State

`AdoptState` is a tagged enum with a serialized `state` discriminator. Its variant names use `SCREAMING_SNAKE_CASE`, while variant fields use camel case.

#### Done

The `DONE` state indicates that the adoption workflow reached a successful terminal result. It contains:

- `outcome`: an `AdoptOutcome` value.
- `restartRequired`: whether the client or managed application needs a restart before the adopted state is fully effective.

#### Failed

The `FAILED` state indicates that adoption did not complete. It contains:

- `reason`: an `AdoptFailReason` value explaining the terminal failure category.

The model intentionally separates success outcomes from failure reasons. A successful operation can therefore report that a package was already managed, while an unsuccessful operation can distinguish environmental problems such as a missing manager from operational problems such as a timeout.

### Adopt Outcome

`AdoptOutcome` identifies what happened when adoption succeeded:

| Wire value | Meaning |
| --- | --- |
| `ADOPTED_IN_PLACE` | The existing installation was recognized and brought under management without reinstalling it. |
| `REINSTALLED` | The package was installed again as part of bringing it under management. |
| `ALREADY_MANAGED` | The package was already under management, so no adoption change was needed. |

### Adopt Failure Reason

`AdoptFailReason` provides a normalized failure vocabulary:

| Wire value | Interpretation |
| --- | --- |
| `NOT_SUPPORTED` | The requested adoption operation is unsupported for the target. |
| `MANAGER_MISSING` | The required package manager is unavailable. |
| `NO_USER_SESSION` | Adoption requires a user session that is not available. |
| `NOT_FOUND` | The target package or installation could not be found. |
| `IDENTITY_UNKNOWN` | The target identity could not be determined. |
| `IDENTITY_MISMATCH` | The discovered identity does not match the requested package. |
| `NEEDS_ADMIN` | Elevated or administrator privileges are required. |
| `NOT_OLDER` | The target does not meet the age or replacement condition required for adoption. |
| `VERSION_UNKNOWN` | The installed version could not be determined. |
| `APP_RUNNING` | The application is currently running and blocks adoption. |
| `RUNNING_UNKNOWN` | The client could not determine whether the application is running. |
| `RESTART_PENDING` | A restart is already pending and prevents this operation. |
| `MANAGER_ERROR` | The package manager returned an error. |
| `TIMEOUT` | Adoption did not complete within the permitted time. |

These values are intentionally categorical. Detailed diagnostics belong in the human-readable `message` and in the client logs, while consumers can use the enum value for stable automation and reporting.

## Subject Routing

`package_adopt_status_subject(machine_id)` constructs the publication subject from the machine identifier and the constant `PACKAGE_ADOPT_STATUS_KIND`:

```text
machine.<machine_id>.package-adopt.status
```

The subject is machine-scoped. A consumer that subscribes to a specific machine can correlate all adoption-status events for that machine, while the `requestId` field provides operation-level correlation within the stream.

```mermaid
flowchart TD
    MachineId["Machine ID"] --> SubjectBuilder["package_adopt_status_subject"]
    Kind["package-adopt.status"] --> SubjectBuilder
    SubjectBuilder --> Subject["machine.<machine_id>.package-adopt.status"]
    Status["Package Adopt Status Message"] --> Publisher["Client Message Publisher"]
    Subject --> Publisher
    Publisher --> Broker["NATS Subject"]
```

The subject builder only formats the routing key. It does not publish messages or validate the machine identifier.

## Serialization Contract

The message uses Serde serialization with the following rules:

1. Top-level field names are camel case.
2. The `state` enum is represented by a `state` discriminator.
3. State variants are uppercase snake case.
4. Variant fields are camel case.
5. The state payload is flattened into the top-level object.
6. The enums derive `Serialize`, but not `Deserialize` in this module; this file defines an outbound status contract.

A successful status is therefore shaped conceptually like this:

```json
{
  "eventId": "event-123",
  "requestId": "request-456",
  "machineId": "machine-789",
  "at": "2026-01-15T12:00:00Z",
  "state": "DONE",
  "outcome": "ADOPTED_IN_PLACE",
  "restartRequired": false,
  "message": "Package adopted"
}
```

A failed status is shaped conceptually like this:

```json
{
  "eventId": "event-124",
  "requestId": "request-456",
  "machineId": "machine-789",
  "at": "2026-01-15T12:01:00Z",
  "state": "FAILED",
  "reason": "MANAGER_MISSING",
  "message": "The required package manager is unavailable"
}
```

The examples describe the serialization implied by the derive attributes. The source code remains authoritative for exact construction and publication behavior.

## Adoption Status Flow

```mermaid
sequenceDiagram
    participant Control as Control Plane
    participant Handler as Package Adopt Handler
    participant Runner as Package Adopt Runner
    participant Model as Status Model
    participant Nats as NATS Subject

    Control->>Handler: Send adoption request
    Handler->>Runner: Start adoption
    Runner->>Runner: Inspect package and manager
    alt Adoption succeeds
        Runner->>Model: Build DONE with outcome
    else Adoption fails
        Runner->>Model: Build FAILED with reason
    end
    Model->>Nats: Publish machine-scoped status
    Nats-->>Control: Deliver status event
```

The model represents a terminal observation of the runner. It does not itself encode retries, pending states, progress updates, or recovery logic. If a caller retries adoption, each attempt should retain its own request and event correlation as determined by the surrounding service.

## State Model

```mermaid
stateDiagram-v2
    [*] --> Processing
    Processing --> Done: Successful adoption
    Processing --> Failed: Terminal adoption error
    Done --> [*]
    Failed --> [*]
```

`Processing` is shown to explain the workflow, but it is not an `AdoptState` variant. The public model exposes only `DONE` and `FAILED`, because it is a terminal status message.

## Integration Considerations

### Correlation

Consumers should use `requestId` to associate a status with the originating adoption request and `eventId` to identify the emitted event. `machineId` and the subject provide routing and tenancy context, but they do not replace request correlation.

### Restart Handling

`restartRequired` is present only for a successful `DONE` state. Consumers should treat it as an operational instruction or signal, not as evidence that a restart has already happened. The status reports the adoption result and the restart requirement; restart orchestration belongs to the client’s surrounding services.

### Failure Handling

Consumers should branch on the normalized `reason` value for automation and use `message` for operator-facing detail. For example, `NEEDS_ADMIN` can be surfaced as a privilege remediation, while `TIMEOUT` can be handled as a retry or investigation case according to higher-level policy.

### Compatibility

The enum values and field naming rules form the externally visible contract. Adding or renaming variants can affect consumers that deserialize or switch on the status discriminator. Changes should preserve the existing wire values unless a coordinated protocol change is intended.

## Relationship to the Client Package Workflow

Model Package Adopt Status is adjacent to, but distinct from, the package-adoption request model and the package-manager adoption implementation:

- The request side identifies what should be adopted.
- The package manager adoption service determines whether and how the target can be adopted.
- Model Package Adopt Status reports the terminal result.
- The client messaging layer publishes that result on the machine-specific subject.

This separation keeps package-manager behavior independent from the event contract and allows control-plane consumers to process adoption results without knowing the client’s platform-specific implementation details.

## Source Reference

- [OpenFrame OSS Library package adoption status model](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_adopt_status.rs)
