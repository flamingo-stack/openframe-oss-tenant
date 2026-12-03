# Models Os Info Report

## Overview

The Models Os Info Report module defines the serialized operating-system information message emitted by the OpenFrame client. It is a small data-contract module in the `openframe_agent_lib` Rust library, consumed at runtime by this repository's OpenFrame client.

The module has one core component:

- `OsInfoReportMessage`: a serializable message containing an operating-system version and an optional build string.

The module does not collect operating-system information, schedule reports, publish messages, or persist state. Those responsibilities belong to surrounding client services. This module supplies the payload shape that those services can construct and serialize.

## Module Location and Ownership

The implementation is maintained in the upstream OpenFrame OSS Library and is assembled into this repository through the `openframe_agent_lib` artifact.

- Source file: [`os_info_report_message.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/os_info_report_message.rs)
- Upstream library version consumed by this repository: `openframe_agent_lib` `v0.0.5`
- Local runtime area: OpenFrame client model and reporting pipeline

Because the implementation is upstream, changes to the message contract should be coordinated with the client publisher and the receiving API or event consumer before updating the dependency version.

## Responsibilities

The module has four contract-level responsibilities:

1. Represent an operating-system information report in a typed Rust structure.
2. Require an `OsVersionNumber` value for the operating-system version.
3. Carry an operating-system build string when one is available.
4. Serialize Rust field names in the wire format expected by OpenFrame services.

It intentionally does not define validation rules, default values, OS detection commands, retry behavior, or transport details.

## Architecture Overview

The module sits at the boundary between platform information and message transport. Platform-specific code determines the current OS details, a reporting service constructs the model, and a publisher sends the serialized payload through the client messaging or API infrastructure.

```mermaid
flowchart LR
    PlatformInfo["Platform OS information"] --> ReportService["OS information report service"]
    ReportService --> Message["OsInfoReportMessage"]
    Message --> Serializer["Serde serialization"]
    Serializer --> Publisher["Client publisher or transport"]
    Publisher --> Backend["OpenFrame backend"]
```

The diagram describes the module's architectural position, not additional behavior implemented in the model file. The provided source confirms the model and its serialization annotations; collection and delivery are represented by neighboring client components in the module tree.

## Core Data Contract

### OsInfoReportMessage

`OsInfoReportMessage` is a public Rust struct with two public fields:

| Field | Rust type | Serialization behavior | Meaning |
|---|---|---|---|
| `os_version` | `OsVersionNumber` | Serialized as `osVersion` | Structured operating-system version information |
| `os_build` | `String` | Serialized as `osBuild` when non-empty | Optional operating-system build identifier |

The structure derives `Debug` and `Serialize`. It does not derive `Deserialize`, so the provided implementation defines an outbound report contract rather than an inbound parsing contract.

The `OsVersionNumber` type is imported from the sibling model module. This module therefore delegates the internal representation of version components to that type instead of duplicating version parsing or comparison logic.

## Serialization Contract

The structure uses Serde's `rename_all = "camelCase"` container attribute. Consequently, the Rust field names become camel-case wire names:

```json
{
  "osVersion": {
    "<version fields>": "<values defined by OsVersionNumber>"
  },
  "osBuild": "<build identifier>"
}
```

The exact nested properties under `osVersion` are defined by `OsVersionNumber` and are not duplicated by this module. The `osBuild` property is omitted when `os_build` is an empty string because the field uses `skip_serializing_if = "String::is_empty"`.

This produces two important wire-level behaviors:

- `osVersion` is always present because `os_version` is required and has no skip condition.
- `osBuild` is conditional and is absent, rather than serialized as an empty string, when no build value is available.

### Serialization Flow

```mermaid
sequenceDiagram
    participant Collector as OS information collector
    participant Reporter as OS report publisher
    participant Model as OsInfoReportMessage
    participant Serde as Serde serializer
    participant Transport as Client transport

    Collector->>Reporter: Provide version and build data
    Reporter->>Model: Construct typed report
    Model->>Serde: Serialize with camelCase names
    Serde->>Serde: Omit osBuild when empty
    Serde->>Transport: Return serialized payload
    Transport-->>Reporter: Report delivery outcome
```

The sequence shows the contract boundary. The model itself only contributes the typed structure and serialization metadata; it does not perform the collection or transport operations.

## Construction and Data Flow

A normal report lifecycle can be described as follows:

1. A platform or system-information component obtains the current operating-system version and build values.
2. The OS information reporting service maps those values into `OsInfoReportMessage`.
3. The message is serialized through Serde.
4. The serialized report is passed to the client's publisher or transport layer.
5. The receiving OpenFrame service interprets `osVersion` and the optional `osBuild` field.

```mermaid
flowchart TD
    Start["Report trigger"] --> Collect["Collect OS version and build"]
    Collect --> Build["Build OsInfoReportMessage"]
    Build --> Serialize["Serialize as camelCase"]
    Serialize --> Check["Is osBuild empty?"]
    Check -->|"Yes"| Omit["Omit osBuild"]
    Check -->|"No"| Include["Include osBuild"]
    Omit --> Send["Send report"]
    Include --> Send
    Send --> Finish["Report available to backend"]
```

## Relationship to Neighboring Client Components

The module tree identifies several neighboring responsibilities around this model:

- The `os-info-report-publisher` service owns report publication orchestration.
- The `system-info` component provides system-level information collection capabilities.
- The `platform-os-version` component represents the current platform OS version.
- The `models-os-version-number` component defines the version value embedded in this message.
- The NATS connection and message publisher services provide transport capabilities for client messages.
- The OpenFrame client application assembles these library components into a runnable client.

These components are related by responsibility, while `OsInfoReportMessage` remains the stable payload model between collection and publication. The model should not absorb scheduling, connection management, retries, or platform-specific detection logic.

## Invariants and Edge Cases

### Required Version

A report always contains an `OsVersionNumber`. Callers cannot represent a missing version with an absent field in this structure. If version discovery is incomplete, the caller must resolve that condition before constructing the message or use whatever fallback behavior is defined by the surrounding reporting service.

### Empty Build

An empty `os_build` value is valid at the Rust model level. During serialization, the field is omitted entirely. Consumers should therefore treat a missing `osBuild` property as the normal representation of an unavailable build, rather than assuming that the property is always present.

### Non-Empty Build

A non-empty build string is serialized as `osBuild`. The model does not normalize, parse, or validate the build identifier; those concerns remain with the producer or receiving contract.

### Version Semantics

The model stores an `OsVersionNumber` but does not compare versions or determine upgrade eligibility. Version ordering and interpretation belong to the version model or higher-level OS update components.

## Error and Reliability Boundaries

There are no fallible methods or explicit error types in the provided implementation. Serialization can still fail because of the nested value or serializer configuration, but the model does not handle those errors. Publication failures, retry policy, acknowledgement handling, and persistence are outside this module and belong to the surrounding client services.

This separation makes the model suitable for reuse by different delivery paths while keeping operational policy in service-layer components.

## Compatibility Considerations

Changes to this structure can affect every producer and consumer of OS information reports. In particular:

- Renaming a Rust field without preserving its wire name changes the external contract.
- Removing `os_version` changes a required field into an incompatible payload.
- Changing the empty-build behavior can cause consumers to receive `osBuild: ""` instead of no `osBuild` property.
- Changing the `OsVersionNumber` type can alter the nested `osVersion` shape.
- Adding fields requires checking whether backend consumers tolerate unknown properties.

The camel-case names `osVersion` and `osBuild` should be treated as public wire-contract names, not implementation details.

## Testing Guidance

Tests for this module should focus on contract behavior rather than transport behavior:

1. Construct a message with a representative `OsVersionNumber` and non-empty build.
2. Serialize it and verify camel-case property names.
3. Construct a message with an empty build and verify that `osBuild` is omitted.
4. Verify that `osVersion` remains present for every valid message.
5. Keep publisher, retry, and connectivity tests in the corresponding service or transport modules.

The provided source does not include test definitions, so this document does not prescribe a particular test file or test harness.

## Operational Notes

The message is part of the OpenFrame client runtime supplied by the upstream OpenFrame OSS Library. The tenant repository consumes that library and packages client functionality with its broader service and deployment components. Updating the upstream model requires validating the dependency version used by the client and checking the report publisher and backend contract together.

## Summary

Models Os Info Report is a focused outbound data contract. `OsInfoReportMessage` requires a structured `OsVersionNumber`, optionally carries an OS build string, and serializes Rust names into the camel-case fields `osVersion` and `osBuild`. Its narrow scope keeps OS discovery, scheduling, publication, and reliability behavior in the surrounding client components while providing a consistent payload boundary for the OpenFrame reporting pipeline.
