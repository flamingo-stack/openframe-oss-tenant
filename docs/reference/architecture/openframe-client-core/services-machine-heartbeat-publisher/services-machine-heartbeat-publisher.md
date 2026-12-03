# Services Machine Heartbeat Publisher

The Services Machine Heartbeat Publisher module sends periodic liveness messages for an OpenFrame client machine. It reads the persisted machine identity, creates a heartbeat payload containing the current client session identifier, publishes that payload through NATS, and emits rate-limited operational logs.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs as part of this repository's OpenFrame client service. The implementation source is [machine_heartbeat_publisher.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_heartbeat_publisher.rs).

## Purpose And Responsibilities

The Services Machine Heartbeat Publisher has four focused responsibilities:

1. Obtain the machine identifier from `AgentConfigurationService`.
2. Create a `MachineHeartbeatMessage` containing the current client session identifier.
3. Publish the serialized message to the machine-specific NATS subject `machine.<machine_id>.heartbeat`.
4. Track successful sends locally and provide one informational health log every 60 heartbeat attempts, with debug logs for the remaining sends.

The publisher does not schedule its own loop. `MachineHeartbeatRunManager` owns the recurring interval and invokes `publish_heartbeat` with a timeout. This separation keeps message construction and delivery independent from lifecycle scheduling.

## Module Context

The module belongs to the `openframe-client-core` service layer of the OpenFrame client. At runtime, the surrounding client assembles it with configuration, session, NATS connectivity, and scheduling services.

The repository consumes the OpenFrame OSS Library's Rust artifact `openframe_agent_lib` at version `v0.0.5`. The heartbeat publisher is therefore library-provided code executed by the tenant's client deployment rather than a locally implemented service in this repository.

```mermaid
flowchart LR
    Config["Agent Configuration Service"] --> Publisher["Services Machine Heartbeat Publisher"]
    Session["Agent Session"] --> Message["Machine Heartbeat Message"]
    Message --> Publisher
    Publisher --> NatsPublisher["NATS Message Publisher"]
    NatsPublisher --> Nats["NATS Server"]
    RunManager["Machine Heartbeat Run Manager"] --> Publisher
```

## Architecture Overview

`MachineHeartbeatPublisher` is a small, cloneable Rust service object with three fields:

| Field | Role |
| --- | --- |
| `nats_publisher` | Provides access to the NATS connection manager and publishes serialized messages. |
| `config_service` | Reads the persisted machine identifier. |
| `heartbeat_count` | Shared atomic counter used to control health-log frequency across clones. |

The constructor, `new`, accepts the NATS publisher and configuration service by value and initializes the counter to zero inside an `Arc<AtomicU64>`. Cloning the publisher preserves the same counter, so the logging cadence is shared by all clones used by asynchronous tasks.

### Collaborating Components

#### Machine Heartbeat Run Manager

`MachineHeartbeatRunManager::start` clones the publisher, starts a Tokio task, and ticks at the configured heartbeat interval. Each tick calls `publish_heartbeat` under `HEARTBEAT_TIMEOUT`. It reports either a publisher error or a timeout, including a likely NATS disconnection in the timeout message.

#### Agent Configuration Service

`AgentConfigurationService::get_machine_id` reads the current client configuration and returns its `machine_id`. A configuration read failure stops the heartbeat operation before a message is created or published.

#### Machine Heartbeat Message

`MachineHeartbeatMessage::new` creates the payload and obtains the current session identifier through the agent-session service. The payload currently contains one field, `session_id`.

#### NATS Message Publisher

`NatsMessagePublisher::publish` serializes the supplied payload, obtains a client from the NATS connection manager, publishes to the requested subject, flushes the client, and returns an error if serialization, connection acquisition, publication, or flushing fails.

## Heartbeat Data Flow

The publisher constructs the subject only after obtaining the machine identifier. The message payload is serialized before it is handed to the NATS publisher. Although the current implementation serializes the payload in `publish_heartbeat` and the generic NATS publisher also supports serialization, the observable contract is the subject and JSON message sent to NATS.

```mermaid
sequenceDiagram
    participant Scheduler as Heartbeat Run Manager
    participant Publisher as Heartbeat Publisher
    participant Config as Agent Configuration Service
    participant Message as Machine Heartbeat Message
    participant Nats as NATS Message Publisher
    participant Server as NATS Server
    Scheduler->>Publisher: publish_heartbeat()
    Publisher->>Config: get_machine_id()
    Config-->>Publisher: machine_id
    Publisher->>Message: new()
    Message-->>Publisher: session_id payload
    Publisher->>Publisher: serialize payload to JSON
    Publisher->>Nats: publish(subject, message_json)
    Nats->>Server: publish machine.<machine_id>.heartbeat
    Server-->>Nats: publish and flush result
    Nats-->>Publisher: success or error
    Publisher->>Publisher: log heartbeat outcome
```

## Public API

### `MachineHeartbeatPublisher::new`

Constructs a publisher from an `NatsMessagePublisher` and an `AgentConfigurationService`. The heartbeat counter starts at zero. The constructor does not connect to NATS or read configuration; those operations are deferred until the first heartbeat.

### `MachineHeartbeatPublisher::publish_heartbeat`

Asynchronously publishes one heartbeat and returns `anyhow::Result<()>`.

The successful path is:

1. Read the machine identifier.
2. Create a `MachineHeartbeatMessage` with the current session identifier.
3. Serialize the message with `serde_json`.
4. Build the subject `machine.<machine_id>.heartbeat`.
5. Publish and flush through `NatsMessagePublisher`.
6. Update the send counter and log the result.

The logging step occurs only after the NATS publish operation succeeds. Consequently, a failed configuration read, serialization operation, NATS connection acquisition, publish, or flush does not increment the successful-send counter.

### Internal `log_heartbeat`

The private logging helper increments `heartbeat_count` with relaxed atomic ordering. When the resulting count is congruent to 1 modulo 60, it writes an informational message containing the machine identifier, total sends, and the compile-time `OPENFRAME_VERSION`. All other successful sends produce a debug message.

The first successful heartbeat is therefore informational, followed by debug-level messages for sends 2 through 60, then another informational message at send 61. This gives operators periodic confirmation without producing an informational log for every interval.

## Message And Subject Contract

### Payload

The current payload model is:

```json
{
  "session_id": "<current-agent-session-id>"
}
```

The session identifier is generated by the agent-session service when `MachineHeartbeatMessage::new` runs. The publisher does not cache the message, so each call obtains a fresh session value.

### NATS Subject

The subject format is:

```text
machine.<machine_id>.heartbeat
```

The machine identifier is taken from the persisted agent configuration. Consumers should treat the machine-specific subject as the routing boundary for heartbeat events; this module does not publish to a shared wildcard subject.

## Process And Failure Behavior

```mermaid
flowchart TD
    Start["Heartbeat interval fires"] --> ReadId["Read machine identifier"]
    ReadId --> IdOk{"Identifier available?"}
    IdOk -->|"No"| ReadFailure["Return configuration error"]
    IdOk -->|"Yes"| Build["Build session heartbeat message"]
    Build --> Encode["Serialize JSON"]
    Encode --> EncodeOk{"Serialization succeeds?"}
    EncodeOk -->|"No"| EncodeFailure["Return serialization error"]
    EncodeOk -->|"Yes"| Publish["Publish and flush through NATS"]
    Publish --> PublishOk{"NATS operation succeeds?"}
    PublishOk -->|"No"| PublishFailure["Return NATS error"]
    PublishOk -->|"Yes"| Count["Increment successful-send counter"]
    Count --> Log["Write informational or debug log"]
    Log --> Done["Heartbeat complete"]
```

The run manager handles returned errors by logging `Failed to send heartbeat`. A timeout is handled separately and is reported as `Heartbeat timed out - NATS may be disconnected`. The publisher itself does not retry, back off, persist an unsent heartbeat, or suppress errors. Retry cadence is consequently governed by the next interval tick in `MachineHeartbeatRunManager`.

## Concurrency And Lifecycle

- `MachineHeartbeatPublisher` derives `Clone`, allowing the run manager to move a clone into a Tokio task.
- The send counter is stored in `Arc<AtomicU64>`, making count updates safe when clones are used concurrently.
- The counter uses `Ordering::Relaxed` because it controls log cadence only; it does not coordinate message delivery or configuration state.
- NATS connection lifecycle is delegated to `NatsMessagePublisher` and its connection manager.
- Heartbeat scheduling and timeout policy are delegated to `MachineHeartbeatRunManager`.
- A successful method return means the NATS publisher completed its publish and flush operations. It does not represent an application-level acknowledgement from a heartbeat consumer.

## Operational Considerations

### Observability

Use informational logs to verify periodic heartbeat health. Debug logs provide per-send detail when debug logging is enabled. The informational message includes the running `OPENFRAME_VERSION`, which helps correlate liveness with the client binary version.

### Configuration

A valid persisted machine identifier is required. If configuration is unavailable or invalid, the publisher cannot derive the subject and returns the configuration error to the run manager.

### NATS Availability

The NATS publisher obtains a client for each send and flushes after publishing. Connection acquisition, publication, and flush failures propagate to the run manager. A timeout indicates that the operation exceeded the run manager's deadline and may indicate a disconnected or unhealthy NATS path.

### Duplicate And Delivery Semantics

This module does not assign a heartbeat event identifier, persist messages, or perform deduplication. Consumers should rely on the machine subject and session identifier for their own liveness and continuity handling. Delivery acknowledgement is not part of `publish_heartbeat`; the method uses the regular NATS publish path.

## Source And Ownership

The implementation documented here is maintained in OpenFrame OSS Library and consumed by the OpenFrame client in this repository. Refer to the verified source file for exact Rust signatures and implementation details: [machine_heartbeat_publisher.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_heartbeat_publisher.rs).
