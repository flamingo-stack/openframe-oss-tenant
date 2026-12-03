# Model Package Adopt

## Introduction

The Model Package Adopt module defines the wire-level message used when the OpenFrame client is asked to adopt an already-present package. It is a small Rust data model in the `openframe_agent_lib` artifact, consumed at runtime by the OpenFrame client distributed by OpenFrame OSS Tenant.

The module does not perform adoption, package discovery, installation, or status reporting. It deserializes an incoming `package-adopt` command into a strongly typed `PackageAdoptMessage` value so that listener and package-manager components can process the request consistently.

## Module Position

Model Package Adopt belongs to the OpenFrame client model layer. Its primary relationships are:

- The command-listener layer receives the external command and selects the package-adoption handler.
- The package-adoption handler consumes the decoded message.
- The package-manager adoption service performs the operational work.
- Package reference data is represented by the shared `PackageRef` model.
- Adoption results are reported through the package-adopt status model and the client delivery or message-publishing infrastructure.

The implementation is supplied by the OpenFrame OSS Library and packaged as `openframe_agent_lib`. OpenFrame OSS Tenant pins that Cargo dependency to version `v0.0.5`.

## Source And Ownership

The implementation is maintained in the OpenFrame OSS Library rather than in this repository:

[Package Adopt source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_adopt.rs)

The source defines one public constant and one public message structure:

- `PACKAGE_ADOPT_KIND`: the wire discriminator, with the value `package-adopt`.
- `PackageAdoptMessage`: the deserialization target for an adoption request.

## Architecture Overview

```mermaid
flowchart LR
    CommandBus["Command Message"] --> Decoder["Serde Decoder"]
    Decoder --> Message["PackageAdoptMessage"]
    Message --> Handler["Package Adopt Handler"]
    Handler --> Runner["Package Adopt Runner"]
    Runner --> PackageManager["Package Manager"]
    Runner --> Status["Package Adopt Status"]
    Status --> Publisher["Client Message Publisher"]
```

The model is deliberately positioned between transport decoding and command handling. It carries request data but has no dependency on the package manager's execution policy.

## Data Model

`PackageAdoptMessage` is a public Rust struct with three fields.

| Field | Rust Type | Required | Meaning |
| --- | --- | --- | --- |
| `request_id` | `String` | Yes | Correlates the adoption command with processing and status reporting. |
| `package` | `PackageRef` | Yes | Identifies the package to adopt. The concrete package-reference rules belong to the shared package reference model. |
| `bundle_id` | `Option<String>` | No | Carries an optional bundle identifier when the package belongs to or is associated with an application bundle. |

The model derives `Debug`, `Clone`, `PartialEq`, `Eq`, and `Deserialize`. These traits support diagnostic logging, safe value passing, equality-based tests, and decoding from the incoming wire representation.

## Wire Representation

The structure uses Serde's `camelCase` rename policy. Rust field names therefore map to these wire names:

| Rust Field | Wire Field |
| --- | --- |
| `request_id` | `requestId` |
| `package` | `package` |
| `bundle_id` | `bundleId` |

The command discriminator is separate from the structure's fields. A transport envelope or command router uses `package-adopt` to identify the message kind, while the message body contains the request data.

A representative JSON body is:

```json
{
  "requestId": "request-123",
  "package": {
    "name": "example-package"
  },
  "bundleId": "com.example.application"
}
```

The nested `package` object is illustrative. Its exact shape is defined by `PackageRef`, so consumers must not assume that the example lists every supported package-reference field.

## Deserialization Flow

```mermaid
sequenceDiagram
    participant Transport as Command Transport
    participant Router as Command Router
    participant Serde as Serde Decoder
    participant Model as PackageAdoptMessage
    participant Handler as Package Adopt Handler

    Transport->>Router: Receive package-adopt command
    Router->>Serde: Decode camelCase body
    Serde-->>Router: PackageAdoptMessage value
    Router->>Handler: Dispatch decoded message
    Handler-->>Router: Adoption processing outcome
```

Deserialization succeeds when the required fields are present and the nested `package` value matches the `PackageRef` contract. The model itself does not define domain validation or execute a package operation; those responsibilities remain with the command handler and package-manager adoption service.

## Field Semantics

### Request ID

`request_id` is a required string used for correlation. A handler can use it to associate the command with an adoption status message, logs, delivery records, or retries. The model does not impose a format, uniqueness policy, or length constraint on the value.

### Package Reference

`package` is a required `PackageRef`. This indirection keeps package identity rules in the shared package-reference model instead of duplicating them in every package command. The adoption message therefore describes which package is being adopted without embedding package-manager execution logic.

### Bundle ID

`bundle_id` is optional because not every package is associated with an application bundle. When present, downstream components may use it to distinguish an application bundle from a standalone package. When absent, consumers must handle the package as having no supplied bundle identifier rather than treating absence as a decoding error.

## Command Processing Boundaries

The following responsibilities are intentionally outside Model Package Adopt:

- Determining whether the package is installed or eligible for adoption.
- Selecting a platform-specific package manager.
- Acquiring locks or preventing conflicting package operations.
- Updating local package-manager state.
- Retrying an adoption operation.
- Constructing success or failure status messages.
- Publishing results over the client transport.

Those concerns are handled by the surrounding listener, package-manager, status, and publishing components. Keeping the message model passive allows the same wire contract to be used by different processing paths.

## Error And Compatibility Considerations

Because `PackageAdoptMessage` derives only `Deserialize` for wire conversion, transport-level decoding errors are reported by the caller that invokes Serde. Typical failure conditions include:

- Missing `requestId`.
- Missing `package`.
- A `package` value that cannot be decoded as `PackageRef`.
- Incorrect JSON types for any field.
- A wire payload that uses field names other than the expected camelCase names.

`bundleId` may be omitted because it is optional. The message model does not document a default bundle identifier and should not invent one during decoding.

The `package-adopt` discriminator is part of the protocol contract. Producers and routers must preserve that exact value when classifying adoption commands.

## Interaction With Status Reporting

An adoption request and its outcome are separate protocol concepts. `PackageAdoptMessage` carries the input command, while the package-adopt status model carries processing state or failure information. A typical correlation path is:

```mermaid
flowchart TD
    Input["Package Adopt Command"] --> Decode["Decode Message"]
    Decode --> Correlate["Read Request ID"]
    Correlate --> Adopt["Attempt Package Adoption"]
    Adopt --> Success{{"Adoption Succeeds?"}}
    Success -->|"Yes"| SuccessStatus["Publish Success Status"]
    Success -->|"No"| FailureStatus["Publish Failure Status"]
    SuccessStatus --> Delivery["Settle Delivery"]
    FailureStatus --> Delivery
```

The `request_id` is the stable correlation value across these stages. The message itself does not retain mutable state about the attempt.

## Testing Implications

The source file includes a module test declaration for `package_adopt_tests.rs`. Tests for this model should focus on the protocol boundary rather than package-manager behavior. Useful cases include:

- Decoding a valid payload with all fields.
- Decoding a valid payload without `bundleId`.
- Verifying camelCase field names such as `requestId` and `bundleId`.
- Rejecting payloads that omit required fields.
- Rejecting an invalid nested package reference.
- Comparing cloned values and equivalent decoded values where equality is relevant.

Execution behavior, retries, package-manager selection, and status transitions should be tested in their respective handler and service modules rather than duplicated in model tests.

## Operational Flow

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Decoding
    Decoding --> Decoded: valid body
    Decoding --> Rejected: invalid body
    Decoded --> Dispatched
    Dispatched --> Processing
    Processing --> Reported
    Rejected --> Reported
    Reported --> [*]
```

The model participates only in the `Decoding` to `Decoded` transition. The remaining states describe the surrounding command-processing lifecycle and are included to show where the model fits, not to imply that the struct owns those transitions.

## API Summary

| Item | Kind | Contract |
| --- | --- | --- |
| `PACKAGE_ADOPT_KIND` | Constant | Exact command kind: `package-adopt`. |
| `PackageAdoptMessage` | Struct | Required `request_id` and `package` fields plus optional `bundle_id`. |
| Serde naming | Attribute | Converts Rust snake_case fields to camelCase wire names. |
| Deserialization | Derived trait | Uses `serde::Deserialize` to create the message from the transport body. |

## Maintenance Guidance

When changing this module, preserve the protocol boundary deliberately:

1. Confirm whether a field change affects producers, routers, handlers, or status correlation.
2. Preserve `requestId`, `package`, and `bundleId` compatibility unless a protocol migration is planned.
3. Reuse `PackageRef` for package identity instead of introducing a second package schema.
4. Keep operational behavior in the package-adoption handler or package-manager service.
5. Update model tests for both the presence and absence of optional fields.
6. Verify the pinned OpenFrame OSS Library artifact when changing the source contract consumed by OpenFrame OSS Tenant.

## Summary

Model Package Adopt is the typed input contract for package-adoption commands in the OpenFrame client. It identifies a request, carries a shared package reference, optionally carries an application bundle identifier, and exposes the `package-adopt` wire discriminator. Its passive design separates message decoding from package-manager execution and status reporting, making it a stable protocol model for the broader client command pipeline.
