# Models Hostname Report Message

## Overview

The Models Hostname Report Message module defines the small, serializable payload used by the OpenFrame client to report a device hostname. Its implementation is supplied by the OpenFrame OSS Library and consumed at runtime by the `openframe-client` component in this repository.

The module contains one public Rust data model:

- `HostnameReportMessage`, with a single `hostname` field of type `String`.

The model is intentionally transport-focused. It does not collect the hostname, publish messages, validate input, or manage retries. Those responsibilities belong to the client services that create and deliver the message.

## Ownership And Runtime Context

The implementation comes from the OpenFrame OSS Library source file [`hostname_report_message.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/hostname_report_message.rs). In this repository, the model is part of the `openframe-client-core` client artifact and is assembled through the pinned `openframe_agent_lib` dependency from OpenFrame OSS Library.

At runtime, the model sits between device-information collection and client message publication:

```mermaid
flowchart LR
    Collector["Device Data Fetcher"] --> Builder["Hostname Report Message"]
    Builder --> Serializer["Serde Serialization"]
    Serializer --> Publisher["Hostname Report Publisher"]
    Publisher --> Transport["Client Message Transport"]
```

The module itself implements only the model and serialization contract shown in the center of this flow.

## Data Model

### Hostname Report Message

`HostnameReportMessage` is a public Rust struct with one field:

| Field | Type | Purpose |
|---|---|---|
| `hostname` | `String` | The hostname reported for the client machine. |

The struct derives `Debug` and `Serialize`:

- `Debug` supports diagnostic output and logging during development or troubleshooting.
- `Serialize` allows the message to be encoded by the surrounding client pipeline before publication.

The source does not define a custom serialized field name, validation rule, default value, constructor, or subject constant. Consequently, the serialized field is represented by the Rust field name `hostname` under the default Serde behavior.

## Architecture

The module is a leaf model in the client library. It has no internal subcomponents and no service lifecycle of its own.

```mermaid
flowchart TD
    Model["Hostname Report Message"]
    Model --> Field["hostname: String"]
    Model --> Debug["Debug Derive"]
    Model --> Serialize["Serialize Derive"]
    Field --> Payload["Hostname Report Payload"]
    Serialize --> Payload
```

### Responsibilities

The module is responsible for:

1. Providing a strongly typed representation of a hostname report.
2. Keeping the payload shape stable for the client-side reporting path.
3. Exposing Serde serialization support to the caller.
4. Supporting debug formatting through the derived `Debug` implementation.

The module is not responsible for:

- Determining the local hostname.
- Reading operating-system metadata.
- Loading client configuration.
- Selecting a NATS or HTTP destination.
- Performing authentication.
- Retrying failed publication.
- Persisting an unsent report.
- Validating whether a hostname is empty or canonical.

## Data Flow

The surrounding client architecture includes a device-data fetcher and a hostname-report publisher. Based on the available component boundaries, the expected flow is:

```mermaid
sequenceDiagram
    participant Fetcher as Device Data Fetcher
    participant Message as Hostname Report Message
    participant Serializer as Serde Serializer
    participant Publisher as Hostname Report Publisher
    participant Transport as Message Transport
    Fetcher->>Message: Provide hostname value
    Message->>Serializer: Serialize hostname payload
    Serializer-->>Publisher: Encoded report
    Publisher->>Transport: Publish report
    Transport-->>Publisher: Delivery result
```

The model does not perform an asynchronous operation in this sequence. Construction, encoding, and delivery are controlled by the caller.

## Integration With Related Client Components

The module belongs to the `openframe-client-core` model layer and is adjacent to other client reporting models, including machine heartbeat, machine timezone, operating-system information, and operating-system update reports.

The most relevant runtime collaborators named in the module tree are:

- **Device Data Fetcher**: Provides hostname information alongside other machine attributes. It is the likely source of the value assigned to `hostname`.
- **Hostname Report Publisher**: Owns the reporting operation that creates or receives this model and sends it to the OpenFrame backend.
- **NATS Message Publisher**: Provides the shared client-side publication mechanism when the hostname report uses the client messaging channel.
- **Initial Configuration Service**: Supplies client configuration such as organization or machine context to higher-level services. The model itself does not contain those fields.
- **Machine ID Service**: Maintains the client machine identity independently of the reported hostname. A hostname is therefore an attribute report, not a replacement for the machine identifier.

These relationships describe the architectural boundary; the `HostnameReportMessage` source itself contains no imports or calls to those services.

## Serialization Contract

The implementation uses the following Rust shape:

```rust
use serde::Serialize;

#[derive(Debug, Serialize)]
pub struct HostnameReportMessage {
    pub hostname: String,
}
```

This establishes a minimal serialization contract:

- The payload is an object rather than a scalar value.
- The object contains one public property named `hostname`.
- The value is owned text, so the message can outlive the source value used to construct it.
- No optionality is expressed by the type. The caller always supplies a `String`.
- No additional metadata is encoded by this model.

A representative serialized shape is:

```json
{
  "hostname": "workstation-01"
}
```

The example illustrates the default shape implied by `Serialize`; the module does not provide a schema version or a wire subject in the source shown here.

## Construction And Usage

The module exposes no constructor function. Callers construct the public struct directly:

```rust
let report = HostnameReportMessage {
    hostname: hostname_value,
};
```

The value can then be passed to the serialization and publication layer used by the client. Construction should remain close to the service that owns hostname collection so that this model stays free of platform-specific logic.

## Error And Reliability Boundaries

There are no fallible functions or error types in this module. Reliability concerns are therefore delegated to the caller:

| Concern | Owning Layer |
|---|---|
| Hostname discovery failure | Device-information or platform layer |
| Invalid or unavailable client configuration | Client configuration and service layers |
| Serialization failure | The serialization caller and transport adapter |
| Connection or publication failure | NATS connection and message publisher services |
| Retry, persistence, or delivery settlement | Reporting and result-store services |

Because the field is a non-optional `String`, callers that cannot obtain a hostname must decide whether to omit publication, provide an empty value, or apply another policy. No such policy is encoded in `HostnameReportMessage`.

## Operational Considerations

Hostname values can identify a machine and may be visible in backend telemetry or administrative interfaces. Producers and transport layers should therefore apply the repository's normal authentication, authorization, and logging policies. The model itself does not redact or normalize the value.

When troubleshooting a hostname report, inspect the layers in this order:

1. Confirm that the device-data collection layer obtains the expected hostname.
2. Confirm that the publisher constructs the message with the expected value.
3. Confirm that Serde serialization produces the `hostname` property.
4. Confirm that the client transport is connected and accepts the publication.
5. Confirm delivery handling in the reporting or result-tracking layer.

## Testing Guidance

Tests for this module should focus on the stable data contract rather than service behavior:

- Construct a message with a representative hostname.
- Verify that debug formatting is available if diagnostics depend on it.
- Serialize the message and verify that the payload contains exactly the expected `hostname` property.
- Cover hostnames containing common punctuation such as hyphens, where relevant to the platform contract.
- Keep transport, retry, and hostname-discovery tests in their owning service modules.

## Summary

Models Hostname Report Message is a deliberately small boundary object in the OpenFrame client. It carries one hostname as an owned string and derives Serde serialization so higher-level client services can publish the report. Collection, configuration, transport, delivery, and reliability behavior remain outside the model, preserving a clear separation between payload definition and client operations.
