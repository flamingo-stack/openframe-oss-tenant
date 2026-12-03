# Machine Timezone Publisher

The Machine Timezone Publisher module reports the client machine's IANA timezone to the OpenFrame messaging system. It is a small, asynchronous publishing service in the Rust OpenFrame client. The service obtains the machine identity from persisted agent configuration, wraps the timezone in a wire model, serializes it as JSON, and publishes the payload with acknowledgement through NATS.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact, consumed by this repository's OpenFrame client. The documented source is [machine_timezone_publisher.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_timezone_publisher.rs).

## Purpose And Scope

Machine Timezone Publisher has one responsibility: publish the current timezone associated with a client machine. It does not discover the timezone itself, persist the report, manage the NATS connection, or schedule repeated execution. Those concerns are supplied by neighboring client services:

- `DeviceDataFetcher` resolves the operating system timezone through the IANA timezone library.
- `MachineTimezoneRunManager` coordinates when a timezone report is collected and published.
- `AgentConfigurationService` supplies the persisted machine identifier.
- `NatsMessagePublisher` provides the acknowledged NATS publishing abstraction.
- `MachineTimezoneMessage` defines the serialized payload shape.

This separation keeps the publisher deterministic and easy to reuse from the client runtime.

## Module Location And Artifact

| Item | Value |
| --- | --- |
| Source module | `openframe-oss-lib.clients.openframe-client.src.services.machine_timezone_publisher` |
| Rust source file | `clients/openframe-client/src/services/machine_timezone_publisher.rs` |
| Runtime owner | OpenFrame client |
| Consumed artifact | `openframe_agent_lib` |
| Artifact version | `v0.0.5` |
| Message transport | NATS |
| Message subject pattern | `machine.<machine-id>.timezone` |
| Payload encoding | JSON |

## Architecture Overview

The publisher sits between client-side identity/configuration and the NATS transport. Timezone discovery and scheduling are intentionally outside the publisher.

```mermaid
flowchart LR
    Fetcher["Device Data Fetcher"] -->|"IANA timezone string"| Runner["Machine Timezone Run Manager"]
    Runner -->|"publish_timezone(timezone)"| Publisher["Machine Timezone Publisher"]
    Config["Agent Configuration Service"] -->|"machine ID"| Publisher
    Publisher -->|"MachineTimezoneMessage JSON"| Nats["NATS Message Publisher"]
    Nats -->|"acknowledged publish"| Subject["machine.<machine-id>.timezone"]
```

## Core Components

### Machine Timezone Publisher

`MachineTimezonePublisher` is a clonable service object containing two collaborators:

- `nats_publisher: NatsMessagePublisher`, used to send the encoded message.
- `config_service: AgentConfigurationService`, used to retrieve the machine ID.

The type does not contain mutable report state. Each call constructs a fresh message and derives its destination from the current configured machine ID.

### Constructor

`MachineTimezonePublisher::new(nats_publisher, config_service) -> MachineTimezonePublisher` stores the two required collaborators and returns a ready-to-use publisher. Construction performs no I/O, configuration lookup, serialization, or network operation.

### Timezone Publishing Operation

`MachineTimezonePublisher::publish_timezone(&self, timezone: &str) -> anyhow::Result<()>` performs the complete publication transaction:

1. Calls `AgentConfigurationService::get_machine_id()`.
2. Creates `MachineTimezoneMessage` with `timezone` copied into an owned `String`.
3. Serializes the message with `serde_json::to_vec`.
4. Builds the subject `machine.<machine-id>.timezone`.
5. Calls `NatsMessagePublisher::publish_acked` with the subject and JSON bytes.
6. Logs the reported timezone and subject at info level.
7. Returns success only after the acknowledged publish completes.

The method propagates configuration, serialization, and publishing failures through `anyhow::Result`; it does not convert failures into a successful result or silently retry them.

### Machine Timezone Message

`MachineTimezoneMessage` is the wire model used by the operation. Its payload contains one field:

| Field | Type | Meaning |
| --- | --- | --- |
| `timezone` | `String` | The machine's IANA timezone name, such as `America/New_York` or `Europe/Berlin` |

The source model does not include the machine ID in the JSON body. The machine ID is encoded in the NATS subject instead.

## Data Flow

```mermaid
sequenceDiagram
    participant D as Device Data Fetcher
    participant R as Machine Timezone Run Manager
    participant P as Machine Timezone Publisher
    participant C as Agent Configuration Service
    participant N as NATS Message Publisher
    participant S as Machine Timezone Subject
    D->>R: Return optional IANA timezone
    R->>P: publish_timezone(timezone)
    P->>C: get_machine_id()
    C-->>P: machine ID or error
    P->>P: Build MachineTimezoneMessage
    P->>P: Serialize message as JSON
    P->>N: publish_acked(subject, bytes)
    N->>S: Publish machine ID scoped report
    S-->>N: Publish acknowledgement
    N-->>P: Return success or error
    P-->>R: Return Result
```

## Publication Process

The following process describes the successful path and the failure boundaries exposed by the implementation.

```mermaid
flowchart TD
    Start["Receive timezone string"] --> Identity["Read machine ID"]
    Identity --> IdentityCheck{{"Machine ID available?"}}
    IdentityCheck -->|"No"| ConfigError["Return configuration error"]
    IdentityCheck -->|"Yes"| Build["Build timezone message"]
    Build --> Encode["Serialize message as JSON"]
    Encode --> EncodeCheck{{"Serialization succeeds?"}}
    EncodeCheck -->|"No"| SerializationError["Return serialization error"]
    EncodeCheck -->|"Yes"| Subject["Create machine-scoped subject"]
    Subject --> Publish["Publish with acknowledgement"]
    Publish --> PublishCheck{{"Acknowledgement succeeds?"}}
    PublishCheck -->|"No"| PublishError["Return NATS error"]
    PublishCheck -->|"Yes"| Log["Write informational log"]
    Log --> Done["Return success"]
```

## Message Contract

For a timezone value of `Europe/Berlin` and a machine ID of `machine-123`, the destination subject is:

```text
machine.machine-123.timezone
```

The serialized JSON body is equivalent to:

```json
{
  "timezone": "Europe/Berlin"
}
```

The exact machine ID format is owned by `AgentConfigurationService`; this module treats it as an opaque string and interpolates it into the subject.

## Dependency Responsibilities

### Device Data Fetcher

`DeviceDataFetcher::get_timezone()` obtains the system timezone through `iana_time_zone::get_timezone()`. It returns `Some(timezone)` when resolution succeeds and `None` after logging a warning when resolution fails. Machine Timezone Publisher receives only the successfully resolved string and therefore does not define fallback behavior for an unavailable timezone.

### Machine Timezone Run Manager

`MachineTimezoneRunManager` owns a `MachineTimezonePublisher`, a `DeviceDataFetcher`, and a `NatsConnectionManager`. Its role is orchestration: it determines when to collect timezone data and when to invoke the publisher. The publisher itself remains a one-shot operation and has no scheduling loop.

### Agent Configuration Service

`AgentConfigurationService` provides `get_machine_id()`. The publisher depends on this service for destination identity, so a missing, corrupt, or otherwise unreadable configuration prevents publication and is returned to the caller as an error.

### NATS Message Publisher

`NatsMessagePublisher::publish_acked` is the transport boundary. Machine Timezone Publisher supplies the fully formed subject and serialized bytes, while the NATS service manages the underlying connection and acknowledgement behavior. Transport errors are propagated unchanged through the `anyhow` result chain.

## Error And Reliability Behavior

Machine Timezone Publisher has three explicit failure points:

1. **Machine identity lookup:** failure prevents subject construction.
2. **JSON serialization:** failure prevents transmission. The current model is simple and expected to serialize successfully, but the error remains part of the API contract.
3. **Acknowledged NATS publication:** failure indicates that the report was not confirmed by the transport abstraction.

There is no retry, backoff, deduplication, or local outbox in this module. Any retry or scheduling policy must be implemented by the caller, such as the run manager or a higher-level client service. The operation returns only after `publish_acked` completes, making acknowledgement part of the success condition.

## Logging And Observability

After a successful publish, the publisher emits an info-level message containing the timezone and subject:

```text
Reported timezone '<timezone>' on <subject>
```

Failures before that log statement return early, so the success log should be interpreted as evidence that the acknowledged publish call completed. The module does not emit metrics or maintain counters directly.

## Concurrency And Object Lifetime

`MachineTimezonePublisher` derives `Clone`, allowing the client runtime to move or share the service across asynchronous tasks when its collaborators permit that usage. The publisher holds no per-call mutable state. Concurrent calls independently:

- read the machine ID,
- construct their own message and byte buffer,
- derive the same machine-scoped subject, and
- delegate transmission to the shared NATS publisher.

Ordering, connection replacement, and transport-level concurrency are responsibilities of `NatsMessagePublisher` and its connection manager.

## Operational Considerations

- The reported value should be an IANA timezone name rather than a display label or numeric UTC offset.
- Because the machine ID is part of the subject, configuration must be available before the client begins reporting machine data.
- Consumers should subscribe to the machine-scoped subject pattern used by the OpenFrame messaging contract rather than expect the machine ID in the JSON body.
- A successful method result means the NATS publisher acknowledged the operation; it does not describe downstream processing after the message is accepted.
- Timezone discovery failures occur before this module is called when `DeviceDataFetcher::get_timezone()` returns `None`.

## Source Reference

Implementation source: [OpenFrame OSS Library machine timezone publisher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_timezone_publisher.rs).
