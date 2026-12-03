# Models Package Adopt

## Overview

The Models Package Adopt module defines the wire model for a package-adoption command handled by the OpenFrame client. It represents a request to take ownership of, or begin managing, an already identified package on an endpoint. The model is intentionally small: it carries a request identifier, a package reference, and an optional application bundle identifier.

The implementation is provided by the `openframe_agent_lib` client library in the OpenFrame OSS Library. This repository consumes that library through the OpenFrame client and uses the model at the boundary between command delivery, package-management execution, and adoption-status reporting.

Source: [package_adopt.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_adopt.rs)

## Purpose And Scope

Models Package Adopt has three responsibilities:

- Define the message kind constant, `package-adopt`.
- Deserialize an incoming camelCase payload into `PackageAdoptMessage`.
- Carry the package identity and optional bundle context needed by the client-side adoption flow.

The module does not perform installation, package discovery, authorization, persistence, or status publication. Those responsibilities belong to the command handler, package-adoption runner, package-manager services, and status model that consume this message.

## Position In The Client Architecture

The message is an input model in the OpenFrame client’s package-management pipeline. A command listener receives a package-adoption command, the `PackageAdoptHandler` delegates work to `PackageAdoptRunner`, and the runner uses the message’s package reference to coordinate the adoption operation. Completion or failure is represented separately by the package-adoption status model.

```mermaid
flowchart LR
    CommandBus["Command Delivery"] --> Listener["Command Listener"]
    Listener --> Handler["PackageAdoptHandler"]
    Handler --> Runner["PackageAdoptRunner"]
    Runner --> Message["PackageAdoptMessage"]
    Message --> PackageRef["PackageRef"]
    Runner --> Manager["Package Manager"]
    Manager --> Status["Package Adopt Status"]
```

The module belongs to the `openframe-client-core` library family. Its immediate model dependency is `PackageRef`, while its operational neighbours are the package-adopt command handler and the package-manager adoption service.

## Data Model

`PackageAdoptMessage` is a Rust structure with Serde deserialization enabled. The `rename_all = "camelCase"` annotation means JSON properties use camelCase even though Rust field names are also compatible with the current names.

| Field | Rust Type | Required | Meaning |
| --- | --- | --- | --- |
| `request_id` | `String` | Yes | Correlates the adoption request with command processing and its eventual status messages. |
| `package` | `PackageRef` | Yes | Identifies the package to be adopted through a supported package-manager reference. |
| `bundle_id` | `Option<String>` | No | Supplies optional application-bundle context, useful when adoption concerns a bundled application. |

The type derives `Debug`, `Clone`, `PartialEq`, `Eq`, and `Deserialize`. These traits support diagnostics, safe message copying, equality-based tests, and deserialization from the command payload.

```rust
#[derive(Debug, Clone, PartialEq, Eq, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct PackageAdoptMessage {
    pub request_id: String,
    pub package: PackageRef,
    pub bundle_id: Option<String>,
}
```

## Message Kind

The module declares the protocol discriminator:

```rust
pub const PACKAGE_ADOPT_KIND: &str = "package-adopt";
```

Consumers should use this value when routing a command to the package-adoption handler. The constant prevents independently implemented consumers from duplicating the literal and reduces the risk of mismatched command names.

## Package Reference Variants

`PackageAdoptMessage` delegates package identity to `PackageRef`. The available variants identified by the client model are:

| Variant | Identity | Typical Package Manager Context |
| --- | --- | --- |
| `Winget` | `id` | Windows package identity. |
| `Brew` | `kind` and `name` | Homebrew package or cask identity. |
| `Choco` | `id` | Chocolatey package identity. |

```mermaid
classDiagram
    class PackageAdoptMessage {
        +String request_id
        +PackageRef package
        +Option~String~ bundle_id
    }
    class PackageRef {
        <<enum>>
        Winget
        Brew
        Choco
    }
    class BrewKind {
        <<enum>>
    }
    PackageAdoptMessage --> PackageRef : identifies
    PackageRef --> BrewKind : uses for Brew
```

The adoption message does not flatten manager-specific fields into its own schema. This keeps routing and package identity separate from the command envelope and allows each package-manager implementation to interpret its own reference variant.

## Request Lifecycle

The expected lifecycle is a request-response correlation flow. The message enters through command delivery, is decoded into `PackageAdoptMessage`, and is handed to the adoption runner. The runner can then use `request_id` when emitting an outcome represented by `PackageAdoptStatusMessage`.

```mermaid
sequenceDiagram
    participant Source as Command Source
    participant Listener as Command Listener
    participant Handler as PackageAdoptHandler
    participant Runner as PackageAdoptRunner
    participant Manager as Package Manager
    participant Reporter as Status Reporter
    Source->>Listener: Deliver package-adopt payload
    Listener->>Handler: Route by message kind
    Handler->>Runner: Submit adoption request
    Runner->>Manager: Resolve package reference and adopt
    Manager-->>Runner: Adoption outcome
    Runner->>Reporter: Publish correlated status
    Reporter-->>Source: Return request_id and state
```

The model itself only guarantees the input shape. Validation of whether a package reference is supported, present on the machine, or safe to adopt is performed outside this module.

## Status Correlation

The companion status model contains `request_id`, `machine_id`, a timestamp, an adoption state, and a human-readable message. The shared `request_id` is the key relationship between the incoming command and the reported result.

```mermaid
flowchart TD
    Request["PackageAdoptMessage"] --> RequestId["request_id"]
    RequestId --> Operation["Adoption Operation"]
    Operation --> Outcome["AdoptOutcome or AdoptFailReason"]
    Outcome --> Status["PackageAdoptStatusMessage"]
    Status --> Correlation["Request Correlation"]
```

A consumer should preserve `request_id` unchanged while processing the request. It should not use `bundle_id` as the primary correlation key because the field is optional and identifies application context rather than the command instance.

## Deserialization Contract

Incoming payloads are expected to follow the camelCase wire convention. A representative shape is:

```json
{
  "requestId": "request-123",
  "package": {
    "id": "example.package"
  },
  "bundleId": "com.example.Application"
}
```

The exact nested `package` representation depends on the selected `PackageRef` variant. The example illustrates the envelope shape only; callers must provide the fields required by the selected package-manager variant.

Deserialization fails when required fields are absent or when the nested package reference cannot be decoded into a supported `PackageRef` variant. Because `bundle_id` is optional, its absence is valid and should be treated as no bundle context.

## Component Interactions

### Command Handler

`PackageAdoptHandler` owns or receives a shared `PackageAdoptRunner`. Its role is command-facing orchestration: it connects the listener’s command context to the package-adoption service without making the message model responsible for execution.

### Package-Adoption Runner

`PackageAdoptRunner` is the execution-side consumer of the message. Its presence of shared dependencies and a started guard indicates that adoption processing is coordinated as a managed client operation. The model supplies the request data; the runner controls when and how it is submitted.

### Package Manager

The package-manager layer interprets the `PackageRef`, selects the appropriate package-manager integration, and determines whether adoption can proceed. Manager-specific behavior should remain in that layer rather than being added to `PackageAdoptMessage`.

### Status Reporting

The status model communicates progress or completion using adoption state and failure-reason types. The message model and status model should evolve together when the protocol changes, especially when adding new package-manager variants or correlation fields.

## Validation And Error Boundaries

Models Package Adopt has a deliberately narrow validation boundary:

1. **Schema validation** is performed by Serde while decoding required fields and the nested `PackageRef`.
2. **Protocol routing** uses `PACKAGE_ADOPT_KIND` to select the package-adoption command path.
3. **Capability validation** belongs to the package manager and adoption runner, including whether the manager supports adoption and whether the package can be resolved.
4. **Operational outcome reporting** belongs to the package-adopt status flow.

This separation prevents transport decoding from being coupled to platform-specific package-manager behavior.

## Compatibility Considerations

When changing this model, preserve the following compatibility rules:

- Keep the wire discriminator `package-adopt` stable unless all producers and consumers are upgraded together.
- Treat `request_id` as a required correlation field.
- Add optional fields when possible to preserve compatibility with older senders.
- Add new `PackageRef` variants in a way that does not alter the serialized representation of existing variants.
- Keep camelCase field names on the wire.
- Update adoption-status handling when request semantics change so failures remain attributable to the original request.

The derived `PartialEq` and `Eq` implementations also make serialized-model changes observable in unit tests, so protocol changes should include corresponding fixture updates.

## Testing Guidance

The source file declares a colocated test module through `package_adopt_tests.rs`. Tests for this module should focus on the protocol boundary:

- Deserialize a valid message with a required request identifier and package reference.
- Deserialize a valid message without `bundleId`.
- Confirm camelCase field names are accepted.
- Reject payloads without `requestId` or `package`.
- Reject unsupported or malformed package-reference variants.
- Verify equality and cloning behavior where message fixtures are compared.
- Preserve the `package-adopt` discriminator used by command routing.

Execution tests for package presence, manager support, adoption side effects, retries, and status publication belong with the handler and package-manager service rather than with this data model.

## Operational Summary

Models Package Adopt is the typed command envelope for package adoption in the OpenFrame client. It connects command routing to package-manager execution while preserving a stable request correlation key and allowing optional application-bundle context. Its implementation comes from the OpenFrame OSS Library’s `openframe_agent_lib` client artifact, and its principal downstream collaborators are `PackageAdoptHandler`, `PackageAdoptRunner`, `PackageRef`, and the package-adoption status model.
