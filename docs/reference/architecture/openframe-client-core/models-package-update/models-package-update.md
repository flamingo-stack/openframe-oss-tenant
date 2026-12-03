# Models Package Update

The Models Package Update module defines the wire contract for a single package-update order sent from the OpenFrame backend to the Rust OpenFrame client. It does not perform an update itself. Instead, it provides the strongly typed message, package identity, update mode, source metadata, and serialization rules consumed by the package-update listener and package-manager workflow.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library. The source file is [package_update.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_update.rs).

## Purpose And Scope

Models Package Update is the boundary between a remotely delivered package-update command and the client-side update machinery. Its responsibilities are:

- Identify the command kind as `package-update`.
- Carry a backend request identifier for correlation.
- Identify the package manager and package being updated through `PackageRef`.
- Express whether the update waits for the application to close naturally or forces a close and relaunch.
- Preserve the origin of the request when known.
- Optionally carry a countdown before a forced update.
- Serialize and deserialize the contract using the client protocol's casing conventions.

The module intentionally contains no package-manager invocation, process supervision, persistence, retry policy, or status reporting. Those concerns belong to the listener and package-manager services that interpret this model.

## Position In The Client Architecture

The model is part of the `openframe-client-core` model layer and is used by the command-delivery path. A delivery envelope supplies the delivery metadata, while `PackageUpdateMessage` supplies the package-update payload.

```mermaid
flowchart LR
    Backend["OpenFrame Backend"] -->|"package-update payload"| Envelope["Delivery Envelope"]
    Envelope --> Listener["Package Update Listener"]
    Listener --> Message["Package Update Message"]
    Message --> PackageRef["Package Reference"]
    Listener --> Manager["Package Manager Update Workflow"]
    Manager --> Status["Package Update Status"]
```

The model is therefore a protocol object rather than an orchestration component. It gives downstream code enough information to decide how an update should be scheduled, which package-manager-specific identifier to use, and whether the request came from an end user.

## Module Composition

### Package Update Message

`PackageUpdateMessage` is the top-level serialized payload. It contains the following fields:

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `requestId` | `String` | Yes | Correlation identifier for the update order. |
| `source` | `UpdateSource` | Yes | Classification and optional origin of the request. |
| `package` | `PackageRef` | Yes | Package-manager-specific package identity. |
| `mode` | `UpdateMode` | Yes | Safe waiting behavior or forced update behavior. |
| `countdownSeconds` | `u64` | No | Optional countdown used by forced-update handling. |

The Rust field is named `request_id`, but the wire representation is `requestId` because the structure uses `camelCase` serialization. `countdown_seconds` is omitted when it is absent, so an unset countdown does not produce a `null` property during serialization.

```mermaid
classDiagram
    class PackageUpdateMessage {
        +String request_id
        +UpdateSource source
        +PackageRef package
        +UpdateMode mode
        +Option~u64~ countdown_seconds
    }
    class UpdateSource {
        +SourceKind kind
        +Option~SourceOrigin~ origin
        +is_user() bool
    }
    class PackageRef {
        <<enum>>
        Winget
        Brew
        Choco
    }
    class UpdateMode {
        <<enum>>
        Wait
        Force
    }
    class SourceKind {
        <<enum>>
        Auto
        Manual
    }
    class SourceOrigin {
        <<enum>>
        Admin
        User
    }
    PackageUpdateMessage --> UpdateSource
    PackageUpdateMessage --> PackageRef
    PackageUpdateMessage --> UpdateMode
    UpdateSource --> SourceKind
    UpdateSource --> SourceOrigin
```

### Package Reference

`PackageUpdateMessage` delegates package identity to `PackageRef`, defined by the neighboring package-reference model. The available variants are:

- `Winget { id }` for a Windows Package Manager identifier.
- `Brew { kind, name }` for a Homebrew package, including its brew kind.
- `Choco { id }` for a Chocolatey package identifier.

This keeps package-manager-specific fields out of the update message itself. Consumers should match the `PackageRef` variant rather than infer a manager from a free-form string.

## Update Modes

`UpdateMode` is serialized as a screaming-snake-case enum value.

| Rust variant | Wire value | Behavior |
| --- | --- | --- |
| `Wait` | `WAIT` | Install only when the application is not running. The client does not close the application. |
| `Force` | `FORCE` | Close the application after the countdown, install the update, and relaunch it. |

`Wait` represents non-disruptive scheduling. It is appropriate when the update can wait for a natural application exit. `Force` represents an intentional interruption and requires the consumer to apply the countdown policy before closing the application.

The model does not validate whether a countdown is present for `Force`, nor does it calculate a default countdown. Those decisions remain with the package-update handler and run manager.

## Source Metadata

`UpdateSource` separates the broad classification of a request from its optional origin:

- `kind` is required and identifies the request as `Auto` or `Manual`.
- `origin` is optional and can be `Admin` or `User`.

Both enums use screaming-snake-case wire values. The resulting combinations allow a consumer to distinguish, for example, an automatically generated update from a manually initiated update while retaining the actor when the backend provides it.

| Rust value | Wire value |
| --- | --- |
| `SourceKind::Auto` | `AUTO` |
| `SourceKind::Manual` | `MANUAL` |
| `SourceOrigin::Admin` | `ADMIN` |
| `SourceOrigin::User` | `USER` |

`origin` is optional and is omitted from serialized output when it is not set. Consumers should treat a missing origin as unknown rather than assigning an actor that was not present in the message.

### User-Origin Detection

`UpdateSource::is_user` returns `true` only when `origin` is exactly `Some(SourceOrigin::User)`. It does not inspect `kind`, `mode`, or the countdown. Consequently:

- `Manual` with `User` is user-originated.
- `Auto` with `User` is also user-originated if such a combination is received.
- Any source with no origin is not classified as user-originated.
- `Admin` is never classified as user-originated.

This method provides a single predicate for downstream policy code without changing the serialized contract.

## Serialization Contract

The model derives `Serialize` and `Deserialize` and uses these wire conventions:

1. Struct fields use camel case.
2. Enum variants use screaming snake case.
3. Optional fields with no value are omitted when serialized.
4. Unknown validation and operational policy are not implemented by the data model.

A representative payload shape is:

```json
{
  "requestId": "request-123",
  "source": {
    "kind": "MANUAL",
    "origin": "USER"
  },
  "package": {
    "Winget": {
      "id": "Example.Package"
    }
  },
  "mode": "FORCE",
  "countdownSeconds": 30
}
```

The exact tagged representation of `PackageRef` is owned by that model and should be treated as the authoritative package-reference schema. The example illustrates the surrounding message fields and should not be used to handcraft package-manager payloads without consulting the package-reference implementation.

The command kind constant is `PACKAGE_UPDATE_KIND` with the value `package-update`. It identifies the message type in the client command protocol and is distinct from the `mode` and `source.kind` values inside the payload.

## Message Processing Flow

The model participates in a broader flow that begins with delivery and ends with a package-update result. The following sequence describes the model's role without attributing execution behavior to the model itself.

```mermaid
sequenceDiagram
    participant Backend as OpenFrame Backend
    participant Delivery as Delivery Layer
    participant Handler as Package Update Handler
    participant Manager as Package Update Run Manager
    participant Installer as Package Manager
    participant Status as Status Publisher
    Backend->>Delivery: Send package-update order
    Delivery->>Handler: Provide envelope and payload
    Handler->>Handler: Deserialize PackageUpdateMessage
    Handler->>Handler: Inspect source, package, mode, and countdown
    Handler->>Manager: Submit update request
    Manager->>Installer: Apply package-manager-specific update
    Installer-->>Manager: Return update outcome
    Manager->>Status: Publish package-update status
```

The `PackageUpdateMessage` is consumed at the deserialization and policy-inspection steps. The package-update handler is responsible for translating it into an executable request, while the package manager performs the actual installation.

## Interaction With Related Client Concepts

### Package Update Listener

The package-update listener receives the command and is the immediate consumer of this model. It should use the request identifier for correlation, the package reference for selecting the package-manager operation, and the mode and countdown for scheduling behavior.

### Package Manager Update Workflow

The package-manager workflow owns installation coordination, process handling, restart signals, order persistence, and status transitions. Models Package Update supplies its input contract but does not own those lifecycle concerns.

### Package Update Status

The update request model describes intent. The package-update status model describes progress or outcome. A request can therefore contain `mode: FORCE` without implying that the update succeeded; success, failure, waiting, and retryability are reported separately by the status path.

### Package Adopt Models

Package adoption is a separate command and status flow. Although both operations use package references and are handled by package-management services, adoption establishes or reconciles package ownership while update changes an installed package version. The two message types should not be interchanged.

## Behavioral Invariants

The following invariants are established directly by the implementation:

- A package-update message always has a request identifier, source, package reference, and update mode.
- The countdown is optional and represented as a non-negative unsigned integer when present.
- `Wait` does not direct the client to close the application.
- `Force` directs the consumer toward countdown, close, install, and relaunch behavior.
- Source origin is optional.
- `is_user` is true only for the `User` origin.
- Struct and enum casing is part of the wire contract.
- The model is immutable in intent: it describes one order and derives equality traits for value comparisons and tests.

## Error And Validation Boundaries

Models Package Update does not expose custom validation or error types. Deserialization errors are produced by the serialization framework when the incoming shape or value cannot be represented by the Rust types. Operational failures occur later, in the listener, package-manager workflow, installer, or status publisher.

Consumers should validate policy at the point where it is needed. Examples include checking whether a package manager is supported on the current operating system, deciding whether a forced update may proceed, and determining a default countdown when the message omits one.

## Testing Considerations

The implementation includes a dedicated test module through `package_update_tests.rs`. Tests for this model should focus on stable protocol behavior:

- Round-trip serialization and deserialization of all update modes.
- Camel-case field names such as `requestId` and `countdownSeconds`.
- Screaming-snake-case enum values such as `WAIT`, `FORCE`, `AUTO`, and `USER`.
- Omission of `countdownSeconds` when no countdown is supplied.
- Omission of `origin` when the source has no origin.
- Correct `is_user` results for `User`, `Admin`, and absent origins.
- Preservation of package-manager-specific `PackageRef` variants.
- Equality of messages with the same request, source, package, mode, and countdown.

## Operational Summary

Models Package Update is a small but central protocol model. It connects backend update intent to the OpenFrame client's package-update command path while keeping transport representation separate from execution. The top-level message identifies the request, package, source, and update policy; downstream components then apply platform and package-manager behavior and publish the resulting status.
