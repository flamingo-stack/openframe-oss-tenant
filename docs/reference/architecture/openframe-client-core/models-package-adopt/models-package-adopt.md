# Models Package Adopt

The Models Package Adopt module defines the inbound message used when the OpenFrame client is asked to adopt an already-installed package. It is a small Rust data-contract module in the `openframe-client` portion of OpenFrame OSS Library. The model is consumed by the client’s package-adoption flow, including the package-adopt command handler and package-manager adoption service identified in the module tree.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library. The tenant repository consumes the corresponding OpenFrame OSS Library package at version `7.0.11`.

## Purpose

Models Package Adopt provides a stable, deserializable representation of a package-adoption request:

- It identifies the request with `request_id`.
- It carries the package identity through `PackageRef`.
- It optionally associates adoption with a bundle through `bundle_id`.
- It declares the wire-level message kind as `package-adopt`.

The module does not perform adoption, validate package availability, execute a package manager, or publish a result. Those responsibilities belong to the surrounding listener and package-manager services. The module’s responsibility is to define the message shape that those services can receive and interpret consistently.

## Source And Ownership

The implementation is defined in the upstream OpenFrame OSS Library source file [`clients/openframe-client/src/models/package_adopt.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_adopt.rs).

The relevant Rust declarations are:

- `PACKAGE_ADOPT_KIND`: the protocol kind identifier, with the value `package-adopt`.
- `PackageAdoptMessage`: the inbound request structure.
- `PackageRef`: the package identity type imported from the neighboring models module.

## Architecture Overview

Models Package Adopt sits at the boundary between a serialized command and the client’s package-management workflow. The model is intentionally passive: deserialization creates a value, and downstream components decide how to execute the requested adoption.

```mermaid
flowchart LR
    CommandBus["Command or Message Bus"] -->|"package-adopt payload"| Decode["Serde Deserialization"]
    Decode --> Message["PackageAdoptMessage"]
    Message --> Handler["Package Adopt Command Handler"]
    Handler --> Runner["Package Manager Adopt Runner"]
    Runner --> PackageRef["PackageRef Identity"]
    Runner --> Result["Adoption Result and Status"]
```

The package-adopt handler and package-manager adopt runner are adjacent integration points in the module tree. They are not implemented by this model file; they use the model as part of the larger client flow.

## Data Contract

### Message Kind

`PACKAGE_ADOPT_KIND` is a public string constant with the value `package-adopt`. It provides the protocol discriminator associated with this message family. Consumers can use the discriminator when routing or classifying incoming commands.

### Message Fields

`PackageAdoptMessage` has three public fields:

| Rust field | Wire name | Type | Required | Meaning |
| --- | --- | --- | --- | --- |
| `request_id` | `requestId` | `String` | Yes | Correlation identifier for the adoption request. |
| `package` | `package` | `PackageRef` | Yes | Structured identity of the package to adopt. |
| `bundle_id` | `bundleId` | `Option<String>` | No | Optional bundle association for the package. |

The `#[serde(rename_all = "camelCase")]` attribute maps Rust’s snake_case field names to camelCase wire names. Consequently, serialized or received data uses `requestId` and `bundleId`, not `request_id` and `bundle_id`.

A representative payload shape is:

```json
{
  "requestId": "request-123",
  "package": {
    "name": "example-package"
  },
  "bundleId": "optional-bundle"
}
```

The `package` object in this example is illustrative. Its exact fields are defined by `PackageRef`; this module only establishes that a `PackageRef` value is required.

## Rust Type Semantics

`PackageAdoptMessage` derives the following traits:

- `Debug`, for diagnostic formatting.
- `Clone`, for copying a parsed request when multiple processing stages need ownership.
- `PartialEq` and `Eq`, for value comparisons and deterministic tests.
- `Deserialize`, for converting an inbound serialized payload into the Rust model.

The type does not derive `Serialize`. Based on the provided implementation, it is primarily an inbound command model rather than a model intended to emit the same payload format.

## Request Processing Flow

The model participates in a request flow that can be summarized as follows:

```mermaid
flowchart TD
    Start["Incoming Package Adoption Request"] --> Kind["Recognize package-adopt Kind"]
    Kind --> Decode["Deserialize CamelCase Payload"]
    Decode --> Valid["Construct PackageAdoptMessage"]
    Valid --> Dispatch["Dispatch to Package Adopt Handler"]
    Dispatch --> Adopt["Submit Package to Adoption Runner"]
    Adopt --> Inspect["Use PackageRef and Optional Bundle"]
    Inspect --> Complete["Produce Downstream Adoption Outcome"]
```

The model guarantees only the construction step represented by `Valid`. Recognition, dispatch, operational validation, package-manager execution, and outcome reporting are responsibilities of the surrounding components.

## Component Interaction

The module tree shows two direct conceptual consumers in the client package-adoption path:

1. **Listener Command Package Adopt** — exposes `PackageAdoptHandler`, which is the command-side integration point for handling package-adoption commands.
2. **Package Manager Adopt** — exposes `PackageAdoptRunner`, including operations for starting adoption and submitting work.

The expected interaction is:

```mermaid
sequenceDiagram
    participant Bus as Message Source
    participant Handler as Package Adopt Handler
    participant Model as PackageAdoptMessage
    participant Runner as Package Adopt Runner
    Bus->>Handler: Receive package-adopt command
    Handler->>Model: Deserialize request payload
    Model-->>Handler: Return typed message
    Handler->>Runner: Submit package adoption
    Runner-->>Handler: Report adoption outcome
    Handler-->>Bus: Complete command handling
```

This sequence describes the contract boundary rather than an implementation trace. The supplied source file contains only the constant and model declaration; it does not define the handler, runner, acknowledgment, or status behavior.

## Validation And Error Boundaries

The structure imposes a small set of type-level requirements:

- `requestId` must be present and parse as a string.
- `package` must be present and parse as a `PackageRef`.
- `bundleId` may be omitted or represented as a nullable optional value, subject to the surrounding deserializer configuration.
- Unknown-field handling is not configured in this file, so the effective behavior for additional fields depends on the default Serde configuration used by the caller.

Deserialization failures occur before a `PackageAdoptMessage` exists. Package existence, package-manager support, permissions, and adoption policy are later concerns and should not be attributed to this model.

## Relationship To Adjacent Models

Models Package Adopt is part of the client’s package-management message family:

- **Package Ref** supplies the required package identity referenced by `PackageAdoptMessage`.
- **Models Package Adopt Status** represents adoption status and outcome concepts in the broader model tree.
- **Models Package Update** and **Models Package Update Status** cover package-update requests and their results, which are distinct from adoption.
- **Listener Command Package Adopt** provides the command-handling integration point.
- **Package Manager Adopt** performs the operational adoption workflow.

These relationships explain how the model fits into the client architecture without duplicating the behavior of those modules.

## Operational Considerations

### Correlation

`requestId` should be preserved by downstream handlers so adoption activity can be correlated with the originating command and any later status or delivery records.

### Optional Bundle Association

`bundleId` allows the caller to supply additional grouping context without making that context mandatory. Consumers should handle the absent case explicitly rather than assuming every adoption request belongs to a bundle.

### Package Identity

Consumers should treat `package` as an opaque `PackageRef` contract and use the operations defined by the package-reference model. The adoption model does not duplicate package matching or package-manager selection logic.

### Compatibility

The wire contract is sensitive to the camelCase mapping. Producers should send `requestId` and `bundleId`; consumers should avoid relying on Rust field spelling at the protocol boundary.

## Testing Guidance

The source file includes a test module declaration at `package_adopt_tests.rs`, indicating that the model has colocated tests in the upstream library. Tests for this module should focus on contract behavior:

- Successful deserialization of a complete camelCase payload.
- Successful deserialization when `bundleId` is absent.
- Rejection when `requestId` is missing or has the wrong type.
- Rejection when `package` cannot be deserialized as `PackageRef`.
- Equality of independently parsed equivalent messages.
- Preservation of the `package-adopt` discriminator constant.

Tests for package-manager execution, permissions, retries, or status publication belong to the handler and service modules rather than to Models Package Adopt.

## Summary

Models Package Adopt is the typed inbound contract for package adoption in the OpenFrame client. Its single message type, `PackageAdoptMessage`, combines a required request correlation ID, a required `PackageRef`, and an optional bundle ID. Serde maps the Rust representation to camelCase wire data, while the `package-adopt` constant supplies the protocol kind. The model remains deliberately free of execution logic, allowing listener and package-manager components to evolve independently from the message schema.
