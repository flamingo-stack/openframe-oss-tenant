# Models Os Info Report Message

## Overview

The Models Os Info Report Message module defines the client-side message used to report operating-system information. It is implemented in the OpenFrame client library as the `OsInfoReportMessage` Rust struct and is serialized with Serde for transport to the OpenFrame platform.

The message contains:

- An operating-system version represented by `OsVersionNumber`.
- An optional operating-system build string. Empty build strings are omitted from serialized output.

The model is consumed by the `OsInfoReportPublisher`, which owns the client-side publication flow. The model itself is deliberately small: it describes the wire payload, while collection, authentication, transport, scheduling, and error handling remain in surrounding services.

## Source And Ownership

The implementation comes from the OpenFrame OSS Library's `openframe_agent_lib` artifact, which is run by this repository's OpenFrame client:

- Source file: [`os_info_report_message.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/os_info_report_message.rs)
- Rust module: `openframe-oss-lib.clients.openframe-client.src.models.os_info_report_message`
- Primary type: `OsInfoReportMessage`
- Upstream artifact version used by this repository: `openframe_agent_lib` `v0.0.5`

## Role In The Client Architecture

The Models Os Info Report Message module sits between operating-system information collection and message publication. `OsVersionNumber` supplies the structured version value, and `OsInfoReportPublisher` is responsible for sending the resulting message through the client's messaging infrastructure.

```mermaid
flowchart LR
    Collector["Operating-System Information"] --> Version["OsVersionNumber"]
    Version --> Message["OsInfoReportMessage"]
    Build["Operating-System Build"] --> Message
    Message --> Publisher["OsInfoReportPublisher"]
    Publisher --> Transport["Client Message Transport"]
```

The available component definitions establish the model and the publisher's public `publish` entry point. The detailed collection and transport implementations are outside this module.

## Data Model

### OsInfoReportMessage

`OsInfoReportMessage` is a public Rust struct with two public fields:

| Field | Rust type | Serialized name | Serialization behavior |
| --- | --- | --- | --- |
| `os_version` | `OsVersionNumber` | `osVersion` | Always included by this model |
| `os_build` | `String` | `osBuild` | Omitted when the string is empty |

The struct derives `Debug` and `Serialize`. The `serde(rename_all = "camelCase")` attribute converts the Rust field names to camelCase wire names.

### OsVersionNumber

`os_version` is not represented as a plain string by this model. It uses the related `OsVersionNumber` type, whose definition contains a textual version representation and parsed numeric parts:

- `text: String`
- `parts: Vec<u32>`

The Models Os Info Report Message module stores that type directly, preserving the version abstraction for callers and serializers rather than duplicating version parsing logic.

## Serialization Contract

The effective JSON shape is equivalent to the following examples. The exact representation of `osVersion` depends on the `Serialize` implementation of `OsVersionNumber`.

### With A Build Value

```json
{
  "osVersion": "<serialized OsVersionNumber>",
  "osBuild": "<build identifier>"
}
```

### Without A Build Value

When `os_build` is an empty string, Serde skips that field:

```json
{
  "osVersion": "<serialized OsVersionNumber>"
}
```

The omission rule is significant for consumers that distinguish an unknown or unavailable build from a present build with a value. Callers should use an empty string only when they intend the `osBuild` property to be absent from the payload.

## Serialization Flow

```mermaid
flowchart TD
    Start["Report Requested"] --> VersionValue["Provide OsVersionNumber"]
    VersionValue --> BuildValue["Provide osBuild"]
    BuildValue --> Serialize["Serialize With Serde"]
    Serialize --> VersionField["Emit osVersion"]
    Serialize --> BuildCheck{"osBuild Empty?"}
    BuildCheck -->|"Yes"| PayloadWithoutBuild["Omit osBuild"]
    BuildCheck -->|"No"| PayloadWithBuild["Emit osBuild"]
    VersionField --> Payload["OS Information Payload"]
    PayloadWithoutBuild --> Payload
    PayloadWithBuild --> Payload
```

## Publication Interaction

The adjacent `OsInfoReportPublisher` contains an `NatsMessagePublisher` and an `AgentConfigurationService`. Its public `publish` method is asynchronous and catches failures from its internal publication operation, logging a warning when publication fails.

This produces a clear separation of responsibilities:

| Responsibility | Component |
| --- | --- |
| Represent version and build data | `OsInfoReportMessage` |
| Represent the operating-system version value | `OsVersionNumber` |
| Resolve client configuration needed for publication | `AgentConfigurationService` |
| Publish the report through client messaging | `OsInfoReportPublisher` and `NatsMessagePublisher` |
| Handle publication failure at the public publisher boundary | `OsInfoReportPublisher::publish` |

```mermaid
sequenceDiagram
    participant Service as "Client Service"
    participant Publisher as "OsInfoReportPublisher"
    participant Config as "AgentConfigurationService"
    participant Model as "OsInfoReportMessage"
    participant Nats as "NatsMessagePublisher"

    Service->>Publisher: Request OS information publication
    Publisher->>Config: Read publication configuration
    Publisher->>Model: Build report payload
    Model-->>Publisher: Serializable OS report
    Publisher->>Nats: Publish serialized report
    Nats-->>Publisher: Publication result
    Publisher-->>Service: Complete or log warning
```

The sequence describes the component boundary visible from the available definitions. It does not assert a specific subject, schedule, or retry policy because those details are not defined by `OsInfoReportMessage` itself.

## Process Lifecycle

The model is a value object rather than a long-lived process. A typical lifecycle is:

1. Client code obtains the current operating-system version.
2. Client code supplies the available operating-system build string.
3. Client code constructs `OsInfoReportMessage`.
4. Serde serializes the structure using camelCase names.
5. The publisher sends the serialized report through the client messaging layer.
6. Publication errors are handled by the publisher's public boundary, which logs a warning rather than exposing the error from `publish`.

```mermaid
stateDiagram-v2
    [*] --> DataAvailable
    DataAvailable --> MessageConstructed: "Create OsInfoReportMessage"
    MessageConstructed --> Serialized: "Serialize with Serde"
    Serialized --> PublicationAttempted: "Publisher sends report"
    PublicationAttempted --> Published: "Transport succeeds"
    PublicationAttempted --> PublicationWarning: "Transport fails"
    Published --> [*]
    PublicationWarning --> [*]
```

## Invariants And Edge Cases

- `os_version` is required because it is a non-optional field on the struct.
- `os_build` is always present in the Rust value, but it is not always present on the wire.
- An empty `os_build` is omitted by Serde because of `skip_serializing_if = "String::is_empty"`.
- Field names on the wire are camelCase, even though the Rust fields use snake_case.
- The model derives serialization but does not define validation, version comparison, OS detection, retries, or persistence.
- The model carries no explicit timestamp, machine identifier, tenant identifier, or publication status. Such context must be supplied by the surrounding client and transport protocol if required.

## Maintenance Guidance

When changing this model, preserve compatibility deliberately:

- Treat changes to `osVersion` or `osBuild` as wire-contract changes.
- Keep the camelCase naming policy aligned with other client message models.
- Preserve omission semantics unless downstream consumers are explicitly updated to accept an empty `osBuild` value.
- Update the publisher and any receiving implementation together when adding fields.
- Keep OS version parsing and comparison in `OsVersionNumber` rather than embedding it in this message model.

## Summary

The Models Os Info Report Message module is the wire-model boundary for operating-system reports in the OpenFrame client. `OsInfoReportMessage` combines a structured `OsVersionNumber` with an optionally serialized build identifier, then leaves publication to `OsInfoReportPublisher`. Its most important contract details are the camelCase field names and the omission of `osBuild` when its value is empty.
