# Model Os Info Report Message

The Model Os Info Report Message module defines the serialized operating-system information payload produced by the OpenFrame client. It is a small Rust data model in the upstream OpenFrame OSS Library and is consumed at runtime by this repository's OpenFrame client.

The message carries two pieces of information:

- An operating-system version represented by `OsVersionNumber`.
- An optional operating-system build string that is omitted from serialized output when it is empty.

## Module Role

Model Os Info Report Message is a wire-model module rather than a service or transport implementation. It does not collect operating-system data, publish messages, perform validation, or manage retries. Those responsibilities belong to surrounding client services, while this module supplies the serializable contract they can pass to a publisher.

The implementation is provided by the `openframe_agent_lib` artifact from the OpenFrame OSS Library at version `v0.0.5` in the Cargo dependency graph recorded for this repository.

## Source And Ownership

- **Upstream repository:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- **Source file:** [os_info_report_message.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/os_info_report_message.rs)
- **Rust module:** `openframe_agent_lib::models::os_info_report_message`
- **Primary type:** `OsInfoReportMessage`
- **Related type:** `OsVersionNumber`

## Architecture Overview

The type sits between platform information collection and the client's message-publishing path. The module itself only defines the payload boundary.

```mermaid
flowchart LR
    PlatformInfo["Platform OS Information"] --> VersionValue["OsVersionNumber"]
    VersionValue --> ReportModel["OsInfoReportMessage"]
    BuildValue["OS Build String"] --> ReportModel
    ReportModel --> Serializer["Serde Serialization"]
    Serializer --> Publisher["OS Info Report Publisher"]
    Publisher --> Transport["Client Message Transport"]
```

The exact collection and transport implementations are outside this module. The diagram shows the contract boundary implied by the model and its `Serialize` implementation, not an additional API exposed by the file.

## Data Model

### `OsInfoReportMessage`

`OsInfoReportMessage` is a public Rust struct with `Debug` and `Serialize` derives. Its fields are serialized using camel-case names because the type is annotated with `serde(rename_all = "camelCase")`.

| Rust Field | Rust Type | Serialized Name | Serialization Behavior |
| --- | --- | --- | --- |
| `os_version` | `OsVersionNumber` | `osVersion` | Always included according to the struct-level serialization rules. |
| `os_build` | `String` | `osBuild` | Omitted when the string is empty. |

The source does not define a constructor or validation method for this type. Callers construct the value directly and provide the version and build values they want represented.

### `OsVersionNumber`

`OsVersionNumber` is the version value nested inside the report. The inspected definition stores:

- `text: String`, the textual version representation.
- `parts: Vec<u32>`, parsed numeric components.

Those fields are private to the version type. Model Os Info Report Message treats `OsVersionNumber` as an opaque value and does not parse, compare, or normalize it.

## Serialization Contract

The message uses Serde's derived serializer:

1. Rust field names are transformed to camel case.
2. The required version field is serialized as `osVersion`.
3. The build field is serialized as `osBuild` when non-empty.
4. An empty `os_build` value is omitted because of `skip_serializing_if = "String::is_empty"`.

For example, a populated value has the following representative JSON shape:

```json
{
  "osVersion": "<serialized OsVersionNumber>",
  "osBuild": "<build identifier>"
}
```

When the build string is empty, the `osBuild` property is not emitted:

```json
{
  "osVersion": "<serialized OsVersionNumber>"
}
```

The exact JSON representation of `osVersion` depends on the serialization implementation available for `OsVersionNumber`. The `OsInfoReportMessage` definition does not expose that implementation, so consumers should use the library's type rather than assuming that the version is always encoded as a plain string.

## Data Flow

```mermaid
sequenceDiagram
    participant Collector as Platform Information Collector
    participant Model as OsInfoReportMessage
    participant Serde as Serde Serializer
    participant Publisher as OS Info Report Publisher
    participant Transport as Client Transport
    Collector->>Model: Provide OsVersionNumber and build string
    Model->>Serde: Serialize report model
    Serde-->>Publisher: Encoded OS information payload
    Publisher->>Transport: Publish encoded payload
    Transport-->>Publisher: Transport outcome
```

This flow describes the model's expected position in the client. The model does not itself invoke the collector, serializer, publisher, or transport.

## Field Semantics

### Operating-System Version

`os_version` is the primary identity of the operating-system release represented by the report. It is typed as `OsVersionNumber`, which keeps version-specific representation and parsing concerns in a dedicated type. This prevents the report model from depending on a particular version-string parsing strategy.

Because the field is not marked optional and has no skip rule, callers should treat it as required when creating a report.

### Operating-System Build

`os_build` carries a more specific build identifier when the platform provides one. It is a `String`, allowing platform-specific build formats to pass through without additional interpretation in this module.

An empty build value has a defined wire-level meaning: no `osBuild` property is serialized. This keeps reports compact and distinguishes an unavailable build from a non-empty build identifier without transmitting an empty string.

## Component Interaction

```mermaid
classDiagram
    class OsInfoReportMessage {
        +OsVersionNumber os_version
        +String os_build
        +Serialize serialize()
    }
    class OsVersionNumber {
        -String text
        -Vec~u32~ parts
    }
    class OsInfoReportPublisher {
        +publish()
    }
    OsInfoReportMessage *-- OsVersionNumber : contains
    OsInfoReportPublisher --> OsInfoReportMessage : publishes
```

The publisher relationship is architectural: the module tree identifies an `os-info-report-publisher` service alongside this model, while the supplied source file itself contains only the model definition. The class diagram therefore does not imply a method call or field that is declared in `os_info_report_message.rs`.

## Construction And Usage

A caller can construct the model directly after obtaining an `OsVersionNumber` from the client platform layer. The example below illustrates the ownership boundary without prescribing constructors or conversion methods that are not present in the supplied component code.

```rust
let report = OsInfoReportMessage {
    os_version,
    os_build,
};

let payload = serde_json::to_vec(&report)?;
```

The example assumes that `os_version` and `os_build` have already been prepared by the caller and that the caller has the required Serde JSON dependency. The model itself does not expose a `new` function or a publishing method.

## Process Rules

```mermaid
flowchart TD
    Start["OS information is available"] --> BuildModel["Construct OsInfoReportMessage"]
    BuildModel --> CheckBuild{{"Is os_build empty?"}}
    CheckBuild -->|"Yes"| OmitBuild["Omit osBuild during serialization"]
    CheckBuild -->|"No"| IncludeBuild["Serialize osBuild"]
    OmitBuild --> Serialize["Serialize osVersion and available fields"]
    IncludeBuild --> Serialize
    Serialize --> Publish["Pass encoded payload to publisher"]
```

The decision in this flow is implemented by Serde's `skip_serializing_if` attribute. It is not a runtime branch exposed as a function in the module.

## Boundaries And Non-Responsibilities

Model Os Info Report Message deliberately excludes the following concerns:

- Detecting the current operating system.
- Reading registry, kernel, package-manager, or platform metadata.
- Parsing or comparing version strings.
- Selecting a reporting interval.
- Choosing a NATS subject or other transport destination.
- Authenticating the client.
- Retrying failed publication.
- Persisting the last successfully reported value.

These concerns should remain in the surrounding client services and platform modules. Keeping them outside the model preserves a stable, serialization-focused contract.

## Compatibility Considerations

- **Field names are wire-facing:** changing the camel-case names would change the serialized contract.
- **Build omission is intentional:** replacing the skip rule with ordinary string serialization would cause empty `osBuild` properties to appear.
- **Version representation is delegated:** consumers should not replace `OsVersionNumber` with an untyped string unless the upstream contract explicitly changes.
- **Additional fields require review:** adding fields to a serialized struct can affect downstream consumers, schema expectations, and compatibility testing.
- **No deserialization contract is declared here:** the supplied type derives `Serialize`, but not `Deserialize`. This module therefore documents an outbound report model rather than an inbound parser.

## Testing Guidance

Tests for this module should focus on the observable serialization contract:

1. A populated build serializes under the `osBuild` key.
2. An empty build does not produce an `osBuild` key.
3. The version appears under the `osVersion` key.
4. The nested version representation remains consistent with `OsVersionNumber`.
5. Debug formatting remains available for diagnostics because the type derives `Debug`.

Tests should avoid duplicating platform-detection behavior here because that behavior is not implemented by the model.

## Operational Summary

At runtime, Model Os Info Report Message is the compact outbound representation of client operating-system information. The OpenFrame client gathers or receives platform values, creates the model, serializes it with Serde, and delegates delivery to the surrounding reporting and transport services. Its most important contract details are the camel-case wire names and omission of an empty build value.
