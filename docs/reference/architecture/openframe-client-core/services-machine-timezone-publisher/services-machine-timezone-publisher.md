# Services Machine Timezone Publisher

The Services Machine Timezone Publisher module reports the client machine's IANA timezone to the OpenFrame backend over NATS. It combines the locally resolved timezone with the persisted machine identity, serializes the result as JSON, and publishes it to a machine-specific subject with acknowledgement handling.

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and runs as part of the OpenFrame client in this repository. The source implementation is available in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_timezone_publisher.rs).

## Module Scope

The module has one focused responsibility:

1. Obtain the machine ID from `AgentConfigurationService`.
2. Wrap the supplied timezone in `MachineTimezoneMessage`.
3. Serialize the message with `serde_json`.
4. Publish the serialized payload to `machine.<machine_id>.timezone` through `NatsMessagePublisher`.
5. Return success only after the acknowledged publish completes.

Timezone discovery is outside this publisher. The adjacent device-data functionality resolves the operating system timezone, while the machine-timezone run manager coordinates when publishing occurs.

## Architecture Overview

```mermaid
flowchart LR
    DeviceData["Device Data Fetcher"] -->|"timezone string"| RunManager["Machine Timezone Run Manager"]
    RunManager --> Publisher["Machine Timezone Publisher"]
    Config["Agent Configuration Service"] -->|"machine ID"| Publisher
    Publisher --> Message["Machine Timezone Message"]
    Publisher --> Nats["NATS Message Publisher"]
    Nats --> Subject["machine.<machine_id>.timezone"]
    Subject --> Backend["OpenFrame Backend"]
```

The publisher is a small application service rather than a timezone-detection component. Its collaborators provide the identity and transport boundaries required to turn a local value into a backend event.

## Core Components

### MachineTimezonePublisher

`MachineTimezonePublisher` is a clonable service containing two dependencies:

- `NatsMessagePublisher`, which owns the NATS publishing path.
- `AgentConfigurationService`, which supplies the persisted machine ID.

The type does not store timezone state. Each call receives the timezone explicitly, allowing the caller to decide when the local value should be sampled and reported.

### new

`new(nats_publisher, config_service) -> MachineTimezonePublisher` constructs the publisher with its transport and configuration dependencies. Construction performs no network operation, machine-ID lookup, or timezone resolution.

### publish_timezone

`publish_timezone(&self, timezone: &str) -> anyhow::Result<()>` performs one report operation. It propagates failures from machine-ID retrieval, JSON serialization, and acknowledged NATS publishing through `anyhow::Result`.

### MachineTimezoneMessage

`MachineTimezoneMessage` is the wire payload model. It contains one field:

| Field | Type | Meaning |
| --- | --- | --- |
| `timezone` | `String` | The timezone value supplied by the caller, normally an IANA timezone identifier. |

The publisher serializes this model to JSON. For example, a value of `America/New_York` produces a payload equivalent to:

```json
{
  "timezone": "America/New_York"
}
```

## Dependencies and Boundaries

### Agent Configuration Service

The publisher calls `get_machine_id()` for every report. This ensures the subject is built from the currently available persisted identity rather than from an independently cached value. If configuration cannot provide the machine ID, publishing stops before message construction is sent to NATS.

### NATS Message Publisher

The publisher calls `publish_acked(subject, bytes)`. The acknowledged variant makes the report operation asynchronous and confirms that the transport accepted the message before `publish_timezone` returns successfully.

The publisher does not create or manage the NATS connection itself. Connection lifecycle, reconnection, and client replacement belong to the NATS connection and message-publishing services.

### Device Data Fetcher

The device-data layer exposes timezone discovery through `get_timezone()`. It returns an optional string: successful IANA resolution yields `Some(timezone)`, while a lookup failure logs a warning and yields `None`. The publisher itself accepts a string and therefore assumes the caller has already handled the unavailable-timezone case.

### Machine Timezone Run Manager

`MachineTimezoneRunManager` groups the publisher with `DeviceDataFetcher` and `NatsConnectionManager`. This composition indicates the run-manager boundary is responsible for coordinating discovery, transport readiness, and repeated execution. The publisher remains limited to a single report operation.

## Publish Flow

```mermaid
sequenceDiagram
    participant Runner as Machine Timezone Run Manager
    participant Fetcher as Device Data Fetcher
    participant Publisher as Machine Timezone Publisher
    participant Config as Agent Configuration Service
    participant Nats as NATS Message Publisher
    participant Backend as OpenFrame Backend

    Runner->>Fetcher: Resolve system timezone
    Fetcher-->>Runner: Optional timezone value
    Runner->>Publisher: publish_timezone(timezone)
    Publisher->>Config: get_machine_id()
    Config-->>Publisher: machine ID or error
    Publisher->>Publisher: Build message and serialize JSON
    Publisher->>Nats: publish_acked(subject, payload)
    Nats->>Backend: Publish machine timezone event
    Backend-->>Nats: Acknowledgement
    Nats-->>Publisher: Publish result
    Publisher-->>Runner: Success or error
```

If timezone discovery returns no value, the caller can skip the publisher call. If the call is made, the publisher does not visibly validate or normalize the input before serialization.

## Subject and Payload Contract

The subject is constructed as:

```text
machine.<machine_id>.timezone
```

The `<machine_id>` segment comes from `AgentConfigurationService`. The final subject is therefore machine-specific and allows backend consumers to associate the event with the originating client.

The payload contains only the `timezone` property. The publisher does not add timestamps, machine IDs, client versions, or platform metadata to the body; machine identity is conveyed by the subject.

## Processing and Error Behavior

The operation has three failure boundaries:

1. **Configuration lookup:** `get_machine_id()` can fail. No NATS publish is attempted when the machine ID is unavailable.
2. **Serialization:** `serde_json::to_vec()` can fail. Although the current message contains a string field and is expected to serialize normally, the error is still propagated.
3. **Transport acknowledgement:** `publish_acked()` can fail when the NATS path cannot publish or acknowledge the event. The error is propagated to the caller.

A successful return means the acknowledged publish operation completed. The method logs an informational message containing the reported timezone and the destination subject after publishing succeeds.

There is no retry loop, backoff, deduplication, or persistence queue in this module. Retry and scheduling behavior, if required, belongs to the run-manager or broader client-service layers.

## Lifecycle and Runtime Integration

The publisher is created by dependency injection through `new`. It can be cloned because the service derives `Clone`, which supports sharing it with asynchronous coordination code without adding publisher-specific mutable state.

A typical runtime lifecycle is:

```mermaid
flowchart TD
    Start["Run manager starts"] --> Ready{"Timezone available?"}
    Ready -->|"No"| Skip["Skip report and retain caller control"]
    Ready -->|"Yes"| Lookup["Read machine ID"]
    Lookup --> Build["Build JSON message"]
    Build --> Publish["Publish with acknowledgement"]
    Publish --> Result{"Publish completed?"}
    Result -->|"Yes"| Log["Log reported timezone"]
    Result -->|"No"| Error["Return transport error"]
    Lookup -->|"Failure"| Error
    Build -->|"Failure"| Error
```

The `Ready` decision is shown at the orchestration boundary because `DeviceDataFetcher::get_timezone()` returns an optional value. `MachineTimezonePublisher` itself begins at the `Lookup` step and expects a `&str`.

## Operational Considerations

- **Identity:** A valid machine ID is required to construct the destination subject.
- **Timezone format:** The device-data resolver uses the `iana_time_zone` crate, so normal inputs are IANA timezone identifiers. The publisher does not enforce that format itself.
- **Transport readiness:** NATS connection availability is handled by the injected publishing infrastructure, not by this module.
- **Acknowledgement:** Callers should treat a returned error as an unsuccessful report unless the surrounding service explicitly provides retry behavior.
- **Observability:** Successful reports emit an informational log with the timezone and subject. Configuration, serialization, and transport errors are returned for higher-level logging or recovery.
- **Data placement:** The machine ID is placed in the NATS subject, while the payload contains only the timezone value.

## API Summary

| Component | Responsibility | Result |
| --- | --- | --- |
| `MachineTimezonePublisher::new` | Assemble configuration and NATS dependencies | `MachineTimezonePublisher` |
| `MachineTimezonePublisher::publish_timezone` | Publish one machine timezone report | `anyhow::Result<()>` |
| `MachineTimezoneMessage` | Represent the serialized event body | `{ "timezone": String }` |

## Related Runtime Components

The module participates in the following runtime path from the supplied client library:

- `DeviceDataFetcher::get_timezone` discovers the local timezone.
- `MachineTimezoneRunManager` owns the publisher, device-data fetcher, and NATS connection manager for coordinated execution.
- `AgentConfigurationService::get_machine_id` supplies the machine identity used in the subject.
- `NatsMessagePublisher::publish_acked` performs the acknowledged delivery.

These components are part of the `openframe_agent_lib` dependency consumed by the OpenFrame client. Their source implementation and exact version should be consulted in the OpenFrame OSS Library when transport, scheduling, or persistence behavior needs to be changed.
