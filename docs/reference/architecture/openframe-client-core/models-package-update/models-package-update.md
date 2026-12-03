# Models Package Update

The Models Package Update module defines the wire contract for a package-update order received by the OpenFrame client. It represents one backend request to update a package, including the target package, the requested update behavior, the request correlation identifier, and the source of the request.

The module is part of the `openframe-client-core` client library. It is implemented in the upstream OpenFrame OSS Library and is consumed at runtime by this repository's client service. The source file is [`package_update.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_update.rs).

## Purpose And Scope

Models Package Update is a data-model module rather than an updater implementation. Its responsibilities are to:

- Define the `PackageUpdateMessage` envelope carried by the client command pipeline.
- Identify the message kind as `package-update` through `PACKAGE_UPDATE_KIND`.
- Describe whether an order is automatic or manual through `SourceKind`.
- Preserve the optional source origin, including administrator-initiated and user-initiated updates.
- Express whether the client should wait for the application to close or force a close and relaunch through `UpdateMode`.
- Provide the `is_user` convenience predicate used to recognize user-originated updates.

The module does not download packages, stop applications, install assets, publish status, or decide whether an order may run. Those behaviors belong to the surrounding package-manager command and service layers, including the package-update command handler, package-manager update run manager, order store, status reporter, and update gate.

## Architectural Position

The client receives a package-update command through its delivery and command-listener infrastructure. The command payload is deserialized into `PackageUpdateMessage`; downstream services then use its fields to coordinate installation and status reporting.

```mermaid
flowchart LR
    Backend["OpenFrame Backend"] -->|"package-update delivery"| Delivery["Client Delivery Envelope"]
    Delivery --> Listener["Package Update Command Handler"]
    Listener --> Model["PackageUpdateMessage"]
    Model --> Manager["Package Manager Update Run Manager"]
    Manager --> Orders["Package Update Order Store"]
    Manager --> Gate["Update Gate"]
    Manager --> Installer["Package Installation Workflow"]
    Installer --> Status["Package Update Status Message"]
    Status --> Publisher["Result And Status Publisher"]
```

The delivery envelope is separate from the model defined here. The source comments specify that the delivery reference rides on the same envelope, while `PackageUpdateMessage` contains the order-specific fields.

## Data Model

### Package Update Message

`PackageUpdateMessage` is serializable and deserializable, cloned, comparable, and equality-comparable. Its fields use camelCase names on the wire because the structure is annotated with `serde(rename_all = "camelCase")`.

| Field | Rust type | Wire behavior | Meaning |
|---|---|---|---|
| `request_id` | `String` | Required, `requestId` | Correlates the order with the originating request and later results. |
| `source` | `UpdateSource` | Required, `source` | Describes how and, when available, by whom the update was initiated. |
| `package` | `PackageRef` | Required, `package` | Identifies the package to update. The package reference is defined by the neighboring package-reference model. |
| `mode` | `UpdateMode` | Required, `mode` | Selects wait-for-close or force-close behavior. |
| `countdown_seconds` | `Option<u64>` | Optional, `countdownSeconds` | Supplies a countdown for a forced update when one is provided. It is omitted during serialization when absent. |

The module does not validate the semantic relationship between `mode` and `countdown_seconds` at construction time. Consumers are responsible for applying the operational policy appropriate to the selected mode and source.

### Update Mode

`UpdateMode` is serialized as an uppercase snake-case enum value:

- `WAIT`: Install when the application is not running and do not close it.
- `FORCE`: Close the application after the countdown, install the update, and relaunch it.

The enum is copyable and equality-comparable, so command handlers can safely inspect it without transferring ownership of the value.

### Update Source

`UpdateSource` identifies the broad origin of an order:

| Field | Rust type | Wire behavior | Meaning |
|---|---|---|---|
| `kind` | `SourceKind` | Required | Whether the order is automatic or manual. |
| `origin` | `Option<SourceOrigin>` | Optional, omitted when absent | A more specific initiator when the sender provides one. |

`UpdateSource` itself uses camelCase field names. Its enum values use uppercase snake case.

### Source Kind

`SourceKind` has two wire values:

- `AUTO`: An automatically generated update order.
- `MANUAL`: An explicitly requested update order.

`SourceKind` describes the category of the order, not necessarily the identity of the person or subsystem that initiated it.

### Source Origin

`SourceOrigin` has two wire values:

- `ADMIN`: An administrator-initiated update.
- `USER`: The end user's own “Update now” action from the client prompt.

The `USER` variant has an important policy implication: the source comment identifies it as the only origin permitted to use a zero-second countdown. The model records that origin but does not itself enforce the countdown rule.

## Wire Representation

A representative payload shape is shown below. The exact package reference fields are intentionally not expanded here because they belong to the package-reference model.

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

The example illustrates the naming and enum conventions defined by the Rust attributes. The valid contents of `package` depend on `PackageRef`, and senders may omit `origin` and `countdownSeconds` when those values are not applicable.

## Request Processing Flow

```mermaid
sequenceDiagram
    participant Backend as Backend
    participant Envelope as Delivery Envelope
    participant Handler as Package Update Handler
    participant Model as PackageUpdateMessage
    participant Manager as Update Run Manager
    participant Store as Order Store
    participant Status as Status Reporter

    Backend->>Envelope: Send package-update order
    Envelope->>Handler: Deliver command and delivery reference
    Handler->>Model: Deserialize payload
    Model-->>Handler: requestId, source, package, mode, countdown
    Handler->>Manager: Submit update order
    Manager->>Store: Persist or supersede order
    Store-->>Manager: Order state
    Manager->>Status: Report accepted, waiting, progress, or completion state
```

The model is therefore a boundary object. Deserialization happens before package-update orchestration, while serialization is used when the client forwards or records model data as part of its messaging and result flows.

## Source And User Classification

The `is_user` method is defined on `UpdateSource`:

```rust
pub fn is_user(&self) -> bool {
    self.origin == Some(SourceOrigin::User)
}
```

This is an exact origin check. It returns `true` only when `origin` is `Some(SourceOrigin::User)`; it returns `false` for `None`, `Admin`, and any other source classification. It does not inspect `kind`, so a source with `kind = AUTO` and `origin = USER` would still be classified as user-originated by this method. Whether such a combination is valid is a responsibility of the producer or higher-level validation layer.

Consumers can use this predicate when applying source-sensitive policies, such as countdown handling, prompt-driven behavior, or user-facing status messages. They should avoid reimplementing the comparison so that the origin rule remains centralized.

## Relationships With Neighboring Components

The module participates in a wider package lifecycle:

- **Package reference model:** Supplies `PackageRef`, which identifies the package targeted by the order. Models Package Update owns the order envelope but not package identity semantics.
- **Package update command handler:** Receives the delivered command and translates it into an update operation.
- **Package manager update run manager:** Coordinates execution, restart signals, and order supersession after the message has been accepted.
- **Package update order store:** Tracks submitted, pending, installing, and completed order state.
- **Update gate:** Determines whether an application or package update can proceed based on runtime conditions.
- **Package update status model:** Represents waiting, completion, failure, and holder information reported back to the backend.
- **Result store and delivery services:** Preserve and publish outcomes when delivery is delayed, retried, or awaiting restart.

These components are listed in the supplied `openframe-client-core` module tree. This document focuses on the shared input contract and does not duplicate their execution or persistence behavior.

## Serialization And Compatibility Rules

The following rules are part of the public contract:

1. Structure fields use camelCase wire names.
2. Enum values use uppercase snake case.
3. `countdownSeconds` is optional and omitted when the Rust value is `None`.
4. `origin` is optional and omitted when the Rust value is `None`.
5. Unknown compatibility behavior is not declared by this module; callers should use the serializer and deserializer configuration of the containing client library rather than assuming unknown fields are accepted.
6. `PACKAGE_UPDATE_KIND` is the stable message-kind discriminator and has the value `package-update`.

Because these types derive `Serialize` and `Deserialize`, producers and consumers should evolve fields through explicit schema changes rather than relying on positional or undocumented representations.

## Operational Scenarios

### Wait Mode

A `WAIT` order requests installation only after the target application is no longer running. The client should not close the application to satisfy the order. This mode is suitable when preserving user activity is more important than applying the update immediately.

### Force Mode With Countdown

A `FORCE` order may include `countdownSeconds`. The surrounding update workflow uses the countdown to give the application an opportunity to notify the user before closing, installing, and relaunching.

### User-Initiated Immediate Update

A source with `origin = USER` represents the end user's update-now action. The source documentation explicitly reserves zero countdowns for this origin. Enforcement belongs to the command and update-policy layers, while `is_user` provides the shared classification primitive.

### Automatic Update

A source with `kind = AUTO` represents an automatically generated order. The model does not define scheduling, eligibility, or retry behavior; those concerns belong to the package manager and update gate.

## Testing Considerations

The source includes a test module through `package_update_tests.rs`. Tests for this module should protect the wire contract and source policy, especially:

- Required fields round-trip through serialization and deserialization.
- `request_id` is emitted as `requestId`.
- `countdown_seconds` is emitted as `countdownSeconds` when present and omitted when absent.
- `origin` is omitted when absent.
- `WAIT` and `FORCE` serialize to their uppercase snake-case values.
- `AUTO`, `MANUAL`, `ADMIN`, and `USER` serialize to their expected wire values.
- `is_user` returns true only for `Some(SourceOrigin::User)`.
- A package reference remains embedded under the `package` field without being confused with the delivery reference.

## Maintenance Guidance

When changing this module, preserve the distinction between transport shape and execution policy. Adding a field changes the client message contract; changing enum names or serde attributes can break interoperability with the backend and other OpenFrame client versions. Policy changes, such as allowing additional origins to use a zero countdown, should be implemented and documented in the package-update orchestration layer as well as reflected in model tests.

The module is published as part of the upstream Rust client artifact assembled by this repository. Keep the source version and the tenant's consumed artifact version aligned when changing the contract, and verify corresponding package-update handlers, status models, and backend listeners before releasing a compatibility-sensitive change.
