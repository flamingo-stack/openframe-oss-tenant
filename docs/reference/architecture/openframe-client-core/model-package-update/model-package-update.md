# Model Package Update

The Model Package Update module defines the wire-level contract for a package update order delivered from the backend to the OpenFrame client. It captures the request identity, target package, update behavior, and provenance of the request. The module is implemented in the `openframe_agent_lib` client artifact and is consumed at runtime by the OpenFrame client packaged by OpenFrame OSS Tenant.

Source implementation: [package_update.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_update.rs)

## Purpose And Scope

Model Package Update is a data-model module rather than an update executor. Its responsibilities are to:

- Represent one backend-issued package update order.
- Identify the package and correlate the order with a `request_id`.
- Express whether the update should wait for the application to close naturally or force a close after a countdown.
- Preserve whether the order was generated automatically or manually.
- Distinguish administrative actions from an end user's own “Update now” request.
- Provide stable serialization and deserialization names for the client/backend wire contract.

The module does not download packages, stop applications, install package contents, restart services, or publish update status. Those behaviors belong to the command handlers and package-manager services that interpret this model elsewhere in the client.

## Module Position In The Client

The model sits between message delivery and package-update execution. A delivered command is decoded into `PackageUpdateMessage`; downstream listeners and package-manager components can then apply the requested policy.

```mermaid
flowchart LR
    Backend["Backend"] -->|"package-update order"| Envelope["Delivery envelope"]
    Envelope --> Decode["Deserialize PackageUpdateMessage"]
    Decode --> Handler["Package update command handler"]
    Handler --> Manager["Package update run manager"]
    Manager --> Installer["Package installation workflow"]
    Manager --> Status["Package update status"]
```

The module itself owns the contract at the `Decode` boundary. The handler and manager are represented here as consumers in the broader client architecture; their implementation is outside this model file.

## Core Data Model

### Package Update Message

`PackageUpdateMessage` is the top-level command payload. It uses camel-case field names when serialized and contains five required fields plus one optional field:

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `requestId` | `String` | Yes | Correlation identifier for the update order. |
| `source` | `UpdateSource` | Yes | Kind and optional origin of the request. |
| `package` | `PackageRef` | Yes | Reference to the package being updated. The package reference is defined by the neighboring package-reference model. |
| `mode` | `UpdateMode` | Yes | Controls whether the client waits or forces the update. |
| `countdownSeconds` | `u64` | No | Optional countdown used by force-style updates, particularly user-originated requests. |

The Rust field `request_id` is serialized as `requestId`. The optional countdown is omitted from serialized output when it is not present and defaults to `None` when absent from input.

### Update Mode

`UpdateMode` is serialized as an uppercase snake-case enum value:

| Variant | Wire value | Behavior |
| --- | --- | --- |
| `Wait` | `WAIT` | Install when the application is not running and do not close it. |
| `Force` | `FORCE` | Close the application after the countdown, install the update, and relaunch it. |

The mode is a policy choice carried by the order. It does not itself perform application lifecycle operations.

### Update Source

`UpdateSource` describes how an order was initiated:

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `kind` | `SourceKind` | Yes | Broad classification: automatic or manual. |
| `origin` | `SourceOrigin` | No | More specific origin when one is available. |

The `origin` field is optional and is omitted during serialization when it is `None`.

### Source Kind

`SourceKind` uses uppercase snake-case wire values:

- `AUTO`: the order was produced by an automatic update process.
- `MANUAL`: the order was initiated as a manual action.

### Source Origin

`SourceOrigin` uses uppercase snake-case wire values:

- `ADMIN`: the request originated from an administrator action.
- `USER`: the request originated from the end user's own “Update now” action.

The `USER` origin has a specific contract implication: it is the only origin documented by this model as being allowed to use a zero countdown. Consumers should therefore validate countdown and origin combinations according to the package-update policy rather than treating `countdownSeconds` as an unrestricted value.

## Serialization Contract

The model uses Serde annotations to keep Rust naming conventions separate from the external message contract:

- Struct fields use `camelCase` names on the wire.
- Enum variants use `SCREAMING_SNAKE_CASE` values on the wire.
- Optional `origin` and `countdownSeconds` fields are omitted when absent.
- `PackageUpdateMessage` is serializable and deserializable, allowing the same contract to be used for inbound commands and test fixtures.
- The message kind constant is `package-update` and identifies the command category used by the surrounding delivery system.

A representative payload shape is:

```json
{
  "requestId": "request-123",
  "source": {
    "kind": "MANUAL",
    "origin": "USER"
  },
  "package": {
    "name": "example-package"
  },
  "mode": "FORCE",
  "countdownSeconds": 30
}
```

The `package` object above is illustrative only. Its complete structure is owned by `PackageRef`, so package identifiers and package-manager-specific fields must follow that model's contract.

## Request Processing Flow

The following flow shows how the model's fields participate in a typical update decision without attributing execution behavior to this module:

```mermaid
flowchart TD
    Receive["Receive package-update message"] --> Deserialize["Deserialize message fields"]
    Deserialize --> Validate["Validate request and package reference"]
    Validate --> Source["Inspect source kind and origin"]
    Source --> Mode["Inspect update mode"]
    Mode --> WaitMode{{"Mode is WAIT?"}}
    WaitMode -->|"Yes"| WaitPolicy["Defer installation until the app is not running"]
    WaitMode -->|"No"| ForcePolicy["Apply countdown and force-close policy"]
    WaitPolicy --> Execute["Hand off to package-update execution"]
    ForcePolicy --> Execute
    Execute --> Report["Publish outcome through update status flow"]
```

`Validate` and `Execute` are conceptual integration points. The model supplies the data needed by those stages but does not expose validation or execution functions of its own.

## Component Relationships

### Delivery Relationship

The source code documents that a package update order travels in the same delivery envelope as its `DeliveryRef`. This means `requestId` identifies the update request while the surrounding delivery infrastructure can separately track acknowledgement and settlement.

```mermaid
classDiagram
    class DeliveryEnvelope {
        delivery reference
        package-update payload
    }
    class PackageUpdateMessage {
        requestId: String
        source: UpdateSource
        package: PackageRef
        mode: UpdateMode
        countdownSeconds: Option~u64~
    }
    class UpdateSource {
        kind: SourceKind
        origin: Option~SourceOrigin~
        is_user()
    }
    class PackageRef {
        package identity
    }
    class UpdateMode {
        WAIT
        FORCE
    }
    class SourceKind {
        AUTO
        MANUAL
    }
    class SourceOrigin {
        ADMIN
        USER
    }
    DeliveryEnvelope *-- PackageUpdateMessage
    PackageUpdateMessage *-- UpdateSource
    PackageUpdateMessage *-- PackageRef
    PackageUpdateMessage --> UpdateMode
    UpdateSource --> SourceKind
    UpdateSource --> SourceOrigin
```

### Package Reference Relationship

`PackageUpdateMessage.package` is a `PackageRef`, which keeps package identity separate from update policy. This separation allows the update command to describe both what should change and how the client should coordinate the change without embedding package-manager lookup logic in the message model.

### Status Relationship

The module tree contains a separate package-update status model. The update request model represents intent; the status model represents progress and result. Keeping these contracts separate prevents an inbound order from being confused with an execution outcome.

## `is_user` Helper

`UpdateSource::is_user` returns `true` only when `origin` is exactly `Some(SourceOrigin::User)`. It returns `false` for:

- `origin: None`;
- `origin: Some(SourceOrigin::Admin)`; and
- any source whose broad `kind` is automatic or manual but whose origin is not `USER`.

The helper deliberately checks the specific origin rather than the broad source kind. A manual request is not automatically a user request, and an automatic request cannot be classified as user-originated unless its explicit origin says so.

```rust
let user_initiated = update.source.is_user();
```

Consumers can use this predicate when applying user-specific countdown or interaction policy, while preserving the original `kind` and `origin` values for auditing and reporting.

## State And Policy Interpretation

The model carries policy inputs, not mutable update state. A consumer can interpret the fields as follows:

| Input combination | Interpretation |
| --- | --- |
| `mode = WAIT` | Do not close the running application; wait for a safe installation point. |
| `mode = FORCE` with a positive countdown | Notify or wait for the specified countdown, then apply the forced update policy. |
| `source.origin = USER` with a zero countdown | A user-originated “Update now” order, explicitly permitted by the source contract. |
| `source.origin = ADMIN` | An administrative origin; apply administrator-specific authorization and policy outside this model. |
| `source.origin = None` | No fine-grained origin was supplied; use the broad `SourceKind` and surrounding policy. |

These interpretations do not replace validation in the command or package-manager layers. In particular, the presence of an optional countdown does not by itself establish that a force update is valid.

## Error And Compatibility Considerations

The model contains no custom error type or normalization routine. Compatibility therefore depends on the shared Serde contract and on consumers handling the following cases deliberately:

- Missing required fields should be treated as malformed messages by the deserialization boundary.
- Missing `origin` and `countdownSeconds` are valid because both fields are optional.
- Unknown enum values require the surrounding message-processing layer to decide whether to reject, quarantine, or report the message.
- A package reference that cannot be resolved should be reported by the package-management layer, not silently interpreted by this model.
- Countdown semantics should be checked against `UpdateMode` and source policy before execution.

## Testing Focus

The source file includes a colocated test module at `package_update_tests.rs`. Tests for this module should protect the wire contract and policy helpers, including:

1. Camel-case serialization of `request_id` and `countdown_seconds`.
2. Uppercase snake-case serialization of all enum variants.
3. Omission and defaulting behavior for optional `origin` and `countdownSeconds`.
4. Round-trip serialization and deserialization of complete messages.
5. `is_user` behavior for user, administrator, and absent origins.
6. Preservation of the optional countdown when it is zero or positive.
7. Stable representation of the `package-update` message kind.

## Operational Boundaries

Model Package Update should remain a small, dependency-light contract layer. Changes to it can affect:

- Backend producers that publish package update orders.
- Client listeners that deserialize and dispatch the order.
- Package-manager workflows that apply wait or force semantics.
- Status and delivery reporting that correlate outcomes with `requestId`.
- Compatibility fixtures and integration tests across the OpenFrame client.

When adding a field or enum variant, update the producer and consumer contracts together and add serialization tests. When changing the meaning of `USER`, `ADMIN`, `WAIT`, or `FORCE`, review the corresponding execution and status workflows rather than changing this model in isolation.

## Summary

Model Package Update is the typed command contract for package updates in the OpenFrame client. `PackageUpdateMessage` combines a request identifier, package reference, source metadata, update mode, and optional countdown. `UpdateSource::is_user` provides the narrow user-origin check needed for user-specific policy, while Serde annotations establish the external camel-case and uppercase snake-case representation. The module defines intent and wire compatibility; delivery, installation, application lifecycle, and status handling remain responsibilities of surrounding client components.
