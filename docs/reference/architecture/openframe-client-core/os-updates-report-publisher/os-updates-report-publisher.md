# Os Updates Report Publisher

The **Os Updates Report Publisher** module publishes a machine's operating-system update inventory from the OpenFrame client to the tenant platform. It enriches the report with the machine identity, derives a machine-scoped NATS subject, protects the transport from oversized payloads, and waits for an acknowledged NATS publish before reporting success.

The module is implemented in the `openframe_agent_lib` client library and runs as part of this repository's OpenFrame client service. Its primary implementation is [`report_publisher.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_updates/report_publisher.rs).

## Purpose And Responsibilities

Os Updates Report Publisher has a narrow publishing responsibility:

- Obtain the current machine identifier from `AgentConfigurationService`.
- Convert the supplied `MachineOsUpdatesMessage` to JSON.
- Calculate the usable NATS payload limit from the publisher's advertised maximum.
- Preserve the report's general metadata while removing update items when the serialized report is too large.
- Mark an omitted update list with `ListConfidence::TooLarge`.
- Publish the final JSON to the machine-scoped `os-updates` subject with acknowledgement.
- Log the published size and selected report state after the publish succeeds.

It does not discover operating-system updates itself. Inventory collection and report construction happen upstream, while transport and delivery acknowledgement are delegated to the NATS publisher.

## Module Context

The module belongs to the OpenFrame client service's operating-system update reporting path. The surrounding components represented in the module tree divide the work into distinct stages:

- **Platform OS Updates** reads platform-specific update information.
- **Platform OS Updates Windows Read** reads the Windows inventory.
- **Os Updates Report** transforms Windows inventory and manageability into a `MachineOsUpdatesMessage`.
- **Os Updates Report Publisher** serializes and delivers that message.
- **Os Updates Report Run Manager** owns the recurring or triggered execution boundary and holds the publisher.
- **NATS Message Publisher** performs the acknowledged NATS delivery.
- **Agent Configuration Service** supplies the persisted machine identifier.

The current implementation is in the upstream OpenFrame OSS Library artifact consumed by this repository at version `0.0.5` for the Rust client library. The service-level Maven artifacts in this repository use the OpenFrame OSS Library dependencies pinned at version `7.0.11` where applicable.

## Architecture Overview

```mermaid
flowchart LR
    Inventory["OS Update Inventory"] --> Report["Os Updates Report"]
    Report --> Message["MachineOsUpdatesMessage"]
    Message --> Publisher["Os Updates Report Publisher"]
    Config["Agent Configuration Service"] --> Publisher
    Nats["NATS Message Publisher"] --> Publisher
    Publisher --> Subject["machine.<machine-id>.os-updates"]
    Subject --> Tenant["OpenFrame Tenant"]
```

The publisher is an adapter between the client-side report model and the NATS transport. It depends on two injected services rather than constructing either service internally:

| Dependency | Role | Usage |
| --- | --- | --- |
| `AgentConfigurationService` | Provides machine identity | `get_machine_id()` determines the subject namespace. |
| `NatsMessagePublisher` | Provides payload limits and delivery | `max_payload()` sizes the report and `publish_acked()` delivers it. |

## Core Components

### `OsUpdatesReportPublisher`

`OsUpdatesReportPublisher` is a cloneable service object containing the NATS publisher and agent configuration service. Its state is intentionally small, which allows the run manager or other client orchestration code to retain and share the publisher without duplicating transport or configuration state.

### `new`

`new(nats_publisher, config_service)` constructs the publisher from its two runtime dependencies. Construction performs no network operation, machine lookup, serialization, or validation. Those actions are deferred until `publish` is called.

### `publish`

`publish(message)` is asynchronous and returns an `anyhow::Result<()>`. It performs the complete delivery operation:

1. Reads the machine ID.
2. Builds the subject `machine.<machine-id>.os-updates`.
3. Computes the effective payload limit.
4. Serializes the report.
5. Optionally removes the update list if the payload is too large.
6. Publishes the resulting bytes with acknowledgement.
7. Emits a summary log after acknowledgement.

A machine-ID lookup failure, JSON serialization failure, or NATS delivery failure is returned to the caller.

## Message Model

`MachineOsUpdatesMessage` is the report envelope consumed by the publisher. The model includes:

| Field | Meaning |
| --- | --- |
| `reported_at` | Time at which the source inventory was reported. |
| `platform` | Operating-system platform represented by the report. |
| `architecture` | Optional native architecture. |
| `os_version` | Optional operating-system version. |
| `os_build` | Optional operating-system build. |
| `os_product_name` | Optional product name. |
| `os_update_authorization` | Authorization state associated with update reporting. |
| `manageability` | Whether the device can be managed for OS updates. |
| `state` | Optional update state, flattened into the serialized object. |

The optional state contains update-specific information such as scan state, patch state, and the update set. The publisher does not interpret those values during normal delivery; it only replaces the update set when payload-size protection is required.

## Report Construction Before Publishing

The report-building stage creates the message from a Windows inventory and a manageability result. It carries system facts such as architecture, version, build, and product name into the message. When the device is manageable and system facts are available, it also creates the update state. Otherwise, the report can be published without an update state.

```mermaid
flowchart TD
    Read["Read Windows Inventory"] --> Facts["Extract System Facts"]
    Facts --> Manageability["Evaluate Manageability"]
    Manageability --> Decision{{"Manageable and System Facts Available?"}}
    Decision -->|"Yes"| State["Build Update State"]
    Decision -->|"No"| NoState["Omit Update State"]
    State --> Envelope["Build Machine OS Updates Message"]
    NoState --> Envelope
    Envelope --> Publish["Publish Report"]
```

The publisher therefore receives an already-formed domain message. Inventory reading, Windows registry or signal interpretation, and update-state calculation are outside this module's direct responsibility.

## Subject Naming

The subject is generated from the configured machine ID and the constant `os-updates` suffix:

```text
machine.<machine-id>.os-updates
```

This naming scheme scopes each report to one machine while keeping all OS update reports under a recognizable suffix. The machine ID is not taken from the message body; it is read from `AgentConfigurationService` at publish time. Consequently, a missing or unreadable machine ID prevents publication rather than producing an unscoped subject.

## Payload Size Protection

NATS imposes a maximum message size. The publisher obtains the transport's maximum through `NatsMessagePublisher::max_payload()` and passes it through `payload_limit` to obtain the usable limit. The report is serialized before the size comparison, so the check applies to the actual JSON bytes sent over the wire.

The normal path preserves the complete serialized report:

```mermaid
flowchart TD
    Start["Receive Report"] --> Limit["Calculate Usable Payload Limit"]
    Limit --> Encode["Serialize Report to JSON"]
    Encode --> Size{{"JSON Size Within Limit?"}}
    Size -->|"Yes"| AckPublish["Publish with Acknowledgement"]
    AckPublish --> Success["Log Successful Report"]
```

If the serialized report exceeds the limit, the publisher takes a controlled degradation path:

1. Emits a warning containing the original byte count and limit.
2. If the report has state, replaces its update set with an empty item collection and `ListConfidence::TooLarge`.
3. Re-serializes the modified message.
4. Publishes the reduced report with acknowledgement.

```mermaid
flowchart TD
    Oversize["JSON Size Exceeds Limit"] --> Warn["Warn With Size and Limit"]
    Warn --> HasState{{"Report Has Update State?"}}
    HasState -->|"Yes"| Mark["Set Confidence to Too Large"]
    HasState -->|"No"| Reencode["Re-encode Existing Metadata"]
    Mark --> Remove["Remove Update Items"]
    Remove --> Reencode
    Reencode --> Publish["Publish Reduced Report"]
```

The fallback removes only the update list. It retains the report envelope and its other state and system metadata whenever the message contains state. If no state is present, there is no update list to remove, so the message is re-encoded and sent as-is. The implementation does not perform a second size check after reduction; the transport publisher remains responsible for the final delivery result.

## Delivery And Acknowledgement

The final JSON bytes are sent using `publish_acked`. This makes acknowledgement part of the method's success condition: `publish` returns `Ok(())` only after the NATS publisher reports successful acknowledged delivery. A transport error is propagated to the caller.

```mermaid
sequenceDiagram
    participant Run as Report Run Manager
    participant Pub as Os Updates Report Publisher
    participant Config as Agent Configuration Service
    participant Nats as NATS Message Publisher
    participant Bus as NATS Subject

    Run->>Pub: publish(message)
    Pub->>Config: get_machine_id()
    Config-->>Pub: machine ID
    Pub->>Nats: max_payload()
    Nats-->>Pub: maximum payload
    Pub->>Pub: serialize and apply size policy
    Pub->>Nats: publish_acked(subject, bytes)
    Nats->>Bus: publish report
    Bus-->>Nats: acknowledgement
    Nats-->>Pub: delivery result
    Pub-->>Run: success or error
```

## Operational Observability

The module produces two relevant log outcomes:

- **Warning:** emitted when the first serialization exceeds the usable payload limit. The log includes the original serialized byte count and the limit.
- **Info:** emitted after acknowledged publication. The log includes the final byte count, manageability, patch state, scan state, and the generated subject.

The info log reads patch and scan state from the final message. Therefore, it describes the reduced message when the oversized-payload fallback was used, while still identifying the report's manageability and delivery subject.

## Failure Behavior

| Failure point | Behavior |
| --- | --- |
| Machine ID lookup | Return the configuration error; no subject is published. |
| Initial JSON serialization | Return the serialization error. |
| Oversized payload with state | Warn, remove update items, mark confidence as `TooLarge`, and retry serialization. |
| Oversized payload without state | Re-encode the unchanged message and attempt delivery. |
| Acknowledged NATS publish | Return the transport or acknowledgement error. |
| Successful publish | Log the final report summary and return success. |

The method does not internally retry a failed publish. Retry policy, scheduling, and invocation lifecycle belong to the run manager or higher-level client orchestration.

## Data Flow Summary

```mermaid
flowchart LR
    Source["Platform Inventory"] --> Builder["OS Updates Report Builder"]
    Builder --> Envelope["Machine OS Updates Message"]
    Envelope --> Serialize["JSON Serialization"]
    Serialize --> Check["Payload Limit Check"]
    Check -->|"Within Limit"| Full["Full Report"]
    Check -->|"Too Large"| Reduced["Metadata Without Update Items"]
    Full --> Ack["Acknowledged NATS Publish"]
    Reduced --> Ack
    Ack --> MachineSubject["Machine-Scoped Subject"]
```

## Integration Notes

- The caller should provide a message that is ready for serialization and delivery.
- The configuration service must have a usable machine ID before reporting can succeed.
- The NATS connection and acknowledgement behavior are provided by the injected publisher, not configured inside this module.
- Consumers should treat `ListConfidence::TooLarge` as an explicit indication that update items were intentionally omitted because of transport limits, not as evidence that no updates exist.
- The report remains machine-scoped through the subject even when the update list is reduced.

## Source And Ownership

The implementation belongs to the OpenFrame OSS Library and is consumed by the OpenFrame client in this repository. Refer to the verified upstream source for implementation details and tests:

- [Os Updates Report Publisher source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_updates/report_publisher.rs)

This module documentation describes the behavior visible from the supplied implementation and its directly related components. Deployment configuration, subject consumers, and scheduling details should be documented by the client runtime and tenant services that own those concerns.
