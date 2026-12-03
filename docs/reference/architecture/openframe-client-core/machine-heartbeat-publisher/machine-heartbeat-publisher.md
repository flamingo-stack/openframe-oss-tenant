# Machine Heartbeat Publisher

The Machine Heartbeat Publisher is a Rust service in the OpenFrame client runtime. It creates and publishes a lightweight liveness message for the installed machine through NATS. The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and is run by this repository's OpenFrame client.

Its responsibilities are intentionally narrow:

- Read the persisted machine identifier from `AgentConfigurationService`.
- Create a `MachineHeartbeatMessage` containing the current client session identifier.
- Publish the serialized message to the machine-specific NATS subject.
- Track successful sends in process memory and emit periodic health-oriented logs.

The publisher does not schedule itself. `MachineHeartbeatRunManager` owns the recurring task and invokes `publish_heartbeat` at the configured interval.

## Ownership And Source

| Item | Value |
| --- | --- |
| Runtime | OpenFrame client |
| Language | Rust |
| Library artifact | `openframe_agent_lib` |
| Upstream source file | [`machine_heartbeat_publisher.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_heartbeat_publisher.rs) |
| Primary type | `MachineHeartbeatPublisher` |
| Public operations | `new`, `publish_heartbeat` |
| Message subject pattern | `machine.<machine_id>.heartbeat` |
| Transport | NATS |

The tenant repository consumes the upstream OpenFrame OSS Library at the pinned `openframe_agent_lib` version `v0.0.5`. The source link above is the authoritative implementation reference because this module is assembled from that library rather than defined locally in the tenant repository.

## Role In The Client Architecture

The publisher sits between client identity/configuration and the NATS transport. A run manager supplies lifecycle scheduling, while the message model supplies the wire payload.

```mermaid
flowchart LR
    RunManager["Machine Heartbeat Run Manager"] -->|"publish_heartbeat()"| Publisher["Machine Heartbeat Publisher"]
    Publisher -->|"get_machine_id()"| Config["Agent Configuration Service"]
    Publisher -->|"new()"| Message["Machine Heartbeat Message"]
    Publisher -->|"publish(subject, payload)"| Nats["NATS Message Publisher"]
    Nats --> Broker["NATS Server"]
    Message --> Nats
```

### Component Responsibilities

| Component | Responsibility in this flow |
| --- | --- |
| `MachineHeartbeatRunManager` | Starts a Tokio task, waits for each heartbeat interval, applies a timeout, and reports failures. |
| `MachineHeartbeatPublisher` | Coordinates identity lookup, payload creation, subject construction, publication, and logging. |
| `AgentConfigurationService` | Provides the persisted machine identifier used to route the heartbeat. |
| `MachineHeartbeatMessage` | Represents the payload and captures the current client session identifier. |
| `NatsMessagePublisher` | Serializes the payload, obtains a NATS client, publishes the message, and flushes the client. |
| NATS server | Receives the machine-scoped heartbeat subject for downstream processing. |

## Data Model

`MachineHeartbeatMessage` contains one field:

| Field | Type | Meaning |
| --- | --- | --- |
| `session_id` | `String` | The current client session identifier, obtained when `MachineHeartbeatMessage::new` is called. |

The model constructor delegates to the client session facility and converts the returned session identifier to an owned string. The publisher then serializes the model with `serde_json` before handing it to the NATS publisher.

A representative payload shape is:

```json
{
  "session_id": "<current-client-session-id>"
}
```

The exact session identifier is runtime-generated and should not be treated as a stable machine identity. Machine routing is performed by the subject, using the persisted machine identifier separately from the payload.

## Subject Construction

For a machine identifier `M`, `publish_heartbeat` constructs the subject:

```text
machine.M.heartbeat
```

For example, if the configured machine identifier is `machine-123`, the subject is:

```text
machine.machine-123.heartbeat
```

The machine identifier comes from `AgentConfigurationService::get_machine_id`, which loads the client configuration and returns its `machine_id` value. The publisher does not generate, normalize, or replace that identifier.

## Publish Flow

The successful execution path is synchronous in its preparation steps and asynchronous at the transport boundary.

```mermaid
sequenceDiagram
    participant R as Machine Heartbeat Run Manager
    participant P as Machine Heartbeat Publisher
    participant C as Agent Configuration Service
    participant M as Machine Heartbeat Message
    participant N as NATS Message Publisher
    participant B as NATS Server
    R->>P: publish_heartbeat()
    P->>C: get_machine_id()
    C-->>P: machine_id
    P->>M: new()
    M-->>P: session_id payload
    P->>P: serialize payload and build subject
    P->>N: publish(subject, message_json)
    N->>B: publish and flush
    B-->>N: transport result
    N-->>P: success or error
    P->>P: log heartbeat after successful publish
    P-->>R: Result
```

The implementation logs the heartbeat only after the NATS publish returns successfully. Therefore, a failed lookup, serialization operation, publish, or flush does not increment the heartbeat counter or produce the healthy heartbeat message.

## Construction And State

`MachineHeartbeatPublisher::new` receives two collaborators:

- A cloneable `NatsMessagePublisher` for transport.
- An `AgentConfigurationService` for machine identity.

It also initializes an `Arc<AtomicU64>` counter at zero. The shared atomic allows cloned publisher instances to contribute to the same in-process send count without requiring a mutex.

```mermaid
classDiagram
    class MachineHeartbeatPublisher {
        -NatsMessagePublisher nats_publisher
        -AgentConfigurationService config_service
        -Arc~AtomicU64~ heartbeat_count
        +new(nats_publisher, config_service) MachineHeartbeatPublisher
        +publish_heartbeat() Result
        -log_heartbeat(machine_id)
    }
    class MachineHeartbeatMessage {
        +String session_id
        +new() MachineHeartbeatMessage
    }
    class AgentConfigurationService {
        +get_machine_id() Result~String~
    }
    class NatsMessagePublisher {
        +publish(subject, payload) Future~Result~
    }
    MachineHeartbeatPublisher --> AgentConfigurationService
    MachineHeartbeatPublisher --> NatsMessagePublisher
    MachineHeartbeatPublisher ..> MachineHeartbeatMessage : creates
```

## Scheduling And Failure Boundaries

The publisher itself has no loop, interval, retry policy, or timeout. Those concerns belong to `MachineHeartbeatRunManager`:

1. The manager clones the publisher.
2. It starts a Tokio task.
3. It waits for the heartbeat interval.
4. It calls `publish_heartbeat` under a heartbeat timeout.
5. It logs an error when the operation returns an error.
6. It logs a separate timeout error when NATS does not complete within the allowed time.
7. It continues the loop for the next interval.

```mermaid
flowchart TD
    Start["Heartbeat Task Starts"] --> Wait["Wait for heartbeat interval"]
    Wait --> Invoke["Call publish_heartbeat()"]
    Invoke --> Decision{{"Publish completes?"}}
    Decision -->|"Yes"| Healthy["Record success and continue"]
    Decision -->|"Error"| Error["Log publish failure and continue"]
    Decision -->|"Timeout"| Timeout["Log timeout and continue"]
    Healthy --> Wait
    Error --> Wait
    Timeout --> Wait
```

This separation means a single failed heartbeat does not terminate the manager's task. Recovery is achieved by continuing to attempt future heartbeats; connection establishment and reconnection are handled by the NATS connection layer rather than by this publisher.

## NATS Delivery Semantics

`NatsMessagePublisher::publish` provides the transport behavior used by the heartbeat publisher:

1. Serialize the supplied value as JSON.
2. Obtain the current NATS client from the connection manager.
3. Publish to the requested subject.
4. Flush the client.
5. Return success only when the publish and flush complete.

In this module, the payload is already converted to a JSON string before calling the publisher. The transport abstraction is generic and can serialize values, so this path effectively passes the serialized heartbeat JSON through the transport layer. Any error is propagated using `Result<()>`.

The module does not request an acknowledgment, persist an outbox record, or deduplicate messages. Delivery is therefore best understood as a periodic liveness signal whose success is determined by the NATS publish and flush operations.

## Logging And Observability

The private `log_heartbeat` method uses an atomic counter and two log levels:

- Every successful send increments `heartbeat_count` with relaxed atomic ordering.
- On the first send and then every 60 sends, it emits an `info` message containing the machine identifier, total count, and compile-time `OPENFRAME_VERSION`.
- Other successful sends emit a `debug` message containing the machine identifier.

The 60-send threshold is controlled by the internal `HEARTBEAT_LOG_INTERVAL` constant. It affects log volume only; it does not affect heartbeat frequency or delivery.

The healthy log includes:

```text
Heartbeat healthy for machine: <machine_id> (<count> total sent, running version: <OPENFRAME_VERSION>)
```

The run manager separately reports transport errors and timeouts. Together, these logs distinguish successful periodic operation from failed or stalled publication.

## Error Propagation

`publish_heartbeat` returns an error when any of these operations fails:

- Reading the client configuration or machine identifier.
- Constructing or serializing the heartbeat message.
- Publishing to NATS.
- Flushing the NATS client.

The method does not catch or transform these errors. The run manager receives the result and logs the failure, while preserving the recurring task for later attempts.

Because logging occurs after publication, the in-memory count represents successful calls through the publisher's transport boundary, not merely attempted calls. The count is process-local and resets when the client process restarts.

## Lifecycle And Operational Expectations

The Machine Heartbeat Publisher is expected to be created during OpenFrame client service initialization and shared with the heartbeat run manager. It depends on the following runtime conditions:

- The client has a readable configuration containing a machine identifier.
- A current client session identifier can be produced.
- The NATS connection manager can provide a connected client.
- The configured NATS subject namespace accepts `machine.<machine_id>.heartbeat` messages.

The publisher does not own shutdown behavior. The task that invokes it is owned by the run manager and follows the broader client service lifecycle.

## Design Constraints

- **Machine identity is configuration-backed.** The publisher does not derive identity from hostname, operating-system metadata, or process state.
- **Session identity is payload-backed.** Each message is created afresh, so the payload reflects the current client session.
- **Routing is subject-based.** The machine identifier is embedded in the NATS subject rather than in the heartbeat payload.
- **No local persistence.** Failed heartbeats are not queued by this module.
- **No internal retry loop.** Retries occur because the run manager invokes the publisher again at the next interval.
- **Clone-safe counters.** Cloned publishers share the atomic count through `Arc`.
- **Transport completion includes flush.** A publish is considered successful only after the NATS client flush completes.

## Testing And Maintenance Guidance

When changing this module, preserve the boundaries between message creation, identity lookup, scheduling, and transport. Tests or diagnostics should validate at least the following behaviors:

1. A configured machine identifier produces the expected `machine.<machine_id>.heartbeat` subject.
2. A new message contains a session identifier.
3. A successful NATS publish causes the heartbeat log counter to advance.
4. Configuration, serialization, publish, and flush errors are returned to the caller.
5. The run manager continues after a failed or timed-out heartbeat.
6. The periodic `info` log is emitted on the first successful send and at the configured 60-send cadence.

The upstream source file is the verified implementation reference for this module and its neighboring client services: [`machine_heartbeat_publisher.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_heartbeat_publisher.rs).