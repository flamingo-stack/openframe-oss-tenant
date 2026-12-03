# Machine Heartbeat Publisher

The Machine Heartbeat Publisher is a Rust service component in the OpenFrame client runtime. It creates and publishes a machine heartbeat message to NATS so the platform can observe that a registered client is still active.

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and is run by this repository's OpenFrame client application. The implementation source is [Machine Heartbeat Publisher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_heartbeat_publisher.rs).

## Purpose and Scope

Machine Heartbeat Publisher has one focused responsibility: publish a serialized heartbeat under the machine-specific NATS subject `machine.<machine-id>.heartbeat`.

It does not schedule repeated execution itself. The module tree identifies Machine Heartbeat Run Manager as the companion component responsible for starting the recurring heartbeat operation. This module performs one publish operation whenever its `publish_heartbeat` method is invoked.

## Position in the Client Architecture

The publisher sits between client configuration, the heartbeat message model, and the shared NATS publishing abstraction.

```mermaid
flowchart LR
    RunManager["Machine Heartbeat Run Manager"] -->|"invokes publish_heartbeat()"| Publisher["Machine Heartbeat Publisher"]
    Config["Agent Configuration Service"] -->|"get_machine_id()"| Publisher
    Message["Machine Heartbeat Message"] -->|"new()"| Publisher
    Publisher -->|"publish(subject, JSON)"| Nats["NATS Message Publisher"]
    Nats -->|"machine.<machine-id>.heartbeat"| Broker["NATS Broker"]
```

The publisher receives its collaborators through `new` rather than constructing them internally. This keeps connection management and machine identity management outside the component.

## Core Components

### Machine Heartbeat Publisher

`MachineHeartbeatPublisher` is a cloneable service object containing:

- A `NatsMessagePublisher` used to send the serialized payload.
- An `AgentConfigurationService` used to obtain the machine identifier.
- An `Arc<AtomicU64>` heartbeat counter used for logging without a non-thread-safe mutable counter.

The counter is shared by clones of the publisher because it is stored inside an `Arc`. The atomic operation uses relaxed ordering because the counter is only used for diagnostic reporting and does not coordinate message delivery or service state.

### Constructor

`new(nats_publisher, config_service) -> MachineHeartbeatPublisher` creates a publisher with the supplied NATS and configuration services. The heartbeat counter starts at zero.

Construction does not perform network I/O, read the machine identifier, serialize a message, or publish a heartbeat.

### Heartbeat Message Model

`MachineHeartbeatMessage::new()` creates the message value that is serialized for publication. The publisher treats this model as an opaque contract: it does not add fields or modify the message after construction.

The precise message fields are defined by the upstream model implementation. This module guarantees that a newly constructed message is serialized with `serde_json` before publication.

### NATS Message Publisher

`NatsMessagePublisher::publish` provides the transport operation. The publisher supplies the topic and JSON string, while connection establishment, NATS client handling, and transport-specific errors remain outside this module.

## Heartbeat Publication Flow

Each call to `publish_heartbeat` follows the same ordered sequence:

1. Request the machine identifier from `AgentConfigurationService`.
2. Construct a new `MachineHeartbeatMessage`.
3. Serialize the message to JSON.
4. Build the machine-specific subject `machine.<machine-id>.heartbeat`.
5. Await the NATS publish operation.
6. Update the local heartbeat count and emit a health log.
7. Return success.

The success log is emitted only after the NATS publish operation completes successfully.

```mermaid
flowchart TD
    Start["publish_heartbeat()"] --> Identity["Read machine ID"]
    Identity --> Message["Create heartbeat message"]
    Message --> Serialize["Serialize as JSON"]
    Serialize --> Subject["Build machine heartbeat subject"]
    Subject --> Publish["Await NATS publish"]
    Publish --> Count["Increment sent counter"]
    Count --> LogDecision{{"Every 60th logging interval?"}}
    LogDecision -->|"Yes"| Info["Emit healthy info log"]
    LogDecision -->|"No"| Debug["Emit debug log"]
    Info --> Success["Return success"]
    Debug --> Success
    Identity -->|"Error"| Failure["Return error"]
    Serialize -->|"Error"| Failure
    Publish -->|"Error"| Failure
```

## Subject Naming

The subject is created with the following format:

```text
machine.<machine-id>.heartbeat
```

For example, if the configuration service returns a machine identifier represented as `abc123`, the publisher targets `machine.abc123.heartbeat`. The identifier is inserted into the subject exactly as returned by the configuration service; this module does not normalize or transform it.

The machine-specific subject allows consumers to distinguish heartbeat traffic from different client machines while retaining a consistent subject pattern.

## Data and Control-Flow Details

### Machine Identity

The machine identifier is read at publication time through `AgentConfigurationService::get_machine_id`. The publisher does not cache the identifier in its own fields. This means each invocation obtains the current value from the configuration service and can surface configuration failures immediately.

### Serialization

The freshly created `MachineHeartbeatMessage` is converted to a JSON string with `serde_json::to_string`. Serialization happens before the NATS call, so an encoding failure cannot result in a publish attempt with a partial or invalid payload.

### Publication

The JSON payload is sent with `NatsMessagePublisher::publish`, and the method awaits the asynchronous result. A transport failure is returned to the caller through the method's `anyhow::Result<()>` return value.

### Completion Semantics

The method returns `Ok(())` only after the NATS publisher reports success and the heartbeat logging step has completed. The component does not implement retries, persistence, acknowledgements, or offline buffering in the shown implementation. Those concerns, if required, belong to the surrounding run manager or transport and delivery services.

## Logging and Health Reporting

The publisher maintains an in-memory count of successfully published heartbeats:

- The counter is incremented after a successful NATS publish.
- The first successful heartbeat is logged at info level.
- Subsequent info-level health messages occur when the count satisfies `count % 60 == 1`, producing counts 1, 61, 121, and so on.
- Other successful publications produce a debug-level message.
- The info message includes the machine identifier, total sent count, and the compile-time `OPENFRAME_VERSION` value.

This design limits repetitive info-level output while retaining a debug trace for every successful send. The counter is process-local and is not persisted across restarts.

```mermaid
sequenceDiagram
    participant R as Run Manager
    participant P as Publisher
    participant C as Configuration Service
    participant N as NATS Publisher
    participant B as NATS Broker
    R->>P: publish_heartbeat()
    P->>C: get_machine_id()
    C-->>P: machine ID
    P->>P: Create and serialize message
    P->>N: publish(machine subject, JSON payload)
    N->>B: Send heartbeat
    B-->>N: Publish result
    N-->>P: Success or error
    P->>P: Increment counter and log
    P-->>R: Result
```

## Error Handling

The method uses an `anyhow::Result<()>` boundary and propagates failures from each fallible operation:

| Operation | Failure Meaning | Publication Attempted? |
|---|---|---|
| `get_machine_id` | The client cannot obtain the machine identity | No |
| `serde_json::to_string` | The heartbeat model cannot be encoded as JSON | No |
| `NatsMessagePublisher::publish` | The NATS publication failed | Yes |

Because logging occurs after the awaited publish call, failed publications do not increment the successful-heartbeat counter and do not emit the healthy info message.

The component itself does not classify errors or apply backoff. Callers can decide whether to retry, report the failure, or stop the heartbeat loop.

## Lifecycle and Concurrency

`MachineHeartbeatPublisher` derives `Clone`, and its heartbeat counter is held in `Arc<AtomicU64>`. This supports sharing the publisher across asynchronous tasks while maintaining one diagnostic count among clones.

The counter is not a delivery ledger. It does not prove that a remote consumer processed a heartbeat, and it does not provide ordering, deduplication, or acknowledgement semantics. The NATS publisher remains responsible for the transport behavior exposed by its `publish` method.

The module has no explicit shutdown method and owns no background task. Its lifecycle is therefore controlled by the caller, identified in the module tree as Machine Heartbeat Run Manager.

## Configuration and Runtime Dependencies

At runtime, the component depends on:

- `AgentConfigurationService`, for the machine identifier.
- `MachineHeartbeatMessage`, for the heartbeat payload contract.
- `NatsMessagePublisher`, for asynchronous message transport.
- `serde_json`, for JSON encoding.
- The compile-time `OPENFRAME_VERSION` environment value, for health log output.

The service is part of the `openframe_agent_lib` client artifact consumed by OpenFrame OSS Tenant at version `v0.0.5` for the Rust client library path. The surrounding client deployment supplies the NATS connection and configuration required by the injected collaborators.

## Operational Considerations

### Monitoring

A healthy info log confirms that the client has completed a NATS publish and records the number of successful sends observed by that process. Debug logs provide per-send visibility when debug logging is enabled.

Absence of a healthy log alone does not identify the failure stage. Operators should correlate client errors with configuration access, serialization, and NATS connectivity diagnostics from the surrounding client services.

### Restart Behavior

The heartbeat count resets when the client process restarts. The next successful publication is therefore reported as count 1 and produces an info-level health message.

### Identity Changes

Because the machine identifier is read for every publication, any change made by the configuration service affects the subject used by the next heartbeat. The publisher does not migrate or reconcile old subjects itself.

## Design Boundaries

Machine Heartbeat Publisher intentionally excludes the following responsibilities:

- Scheduling or selecting the heartbeat interval.
- Establishing or repairing the NATS connection.
- Registering the machine or obtaining credentials.
- Defining the heartbeat payload schema.
- Persisting heartbeat state.
- Retrying failed publications.
- Consuming or acknowledging heartbeat messages.

Keeping these concerns outside the publisher makes the component a small, testable adapter from client state to a NATS message. Changes to scheduling belong in Machine Heartbeat Run Manager, changes to transport belong in NATS Message Publisher, and changes to the payload contract belong in Machine Heartbeat Message.

## Source Reference

The implementation documented here is maintained in the OpenFrame OSS Library:

- [Machine Heartbeat Publisher source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_heartbeat_publisher.rs)
