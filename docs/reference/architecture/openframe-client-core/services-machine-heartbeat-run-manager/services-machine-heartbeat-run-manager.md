# Services Machine Heartbeat Run Manager

The Services Machine Heartbeat Run Manager module schedules the OpenFrame client’s periodic machine liveness signal. It owns the long-running Tokio task that invokes the [machine heartbeat publisher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_heartbeat_publisher.rs), limits how long each publish attempt may run, and keeps the task alive when an individual heartbeat fails.

This module is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs inside the tenant’s OpenFrame client image. The tenant consumes the library at version `v0.0.5`.

## Purpose and Responsibilities

The Services Machine Heartbeat Run Manager has a deliberately narrow responsibility boundary:

- Construct a run manager around a `MachineHeartbeatPublisher`.
- Start a detached asynchronous background task.
- Trigger heartbeat publication every 60 seconds.
- Allow at most 30 seconds for each publication attempt.
- Log publication errors and timeouts without terminating the scheduling loop.

The manager does not construct the heartbeat payload, resolve the machine identifier, select the NATS subject, or own NATS reconnection. Those responsibilities remain in the publisher and its lower-level services.

## Module Location and Ownership

The implementation is provided by OpenFrame OSS Library at [`clients/openframe-client/src/services/machine_heartbeat_run_manager.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_heartbeat_run_manager.rs).

| Item | Value |
| --- | --- |
| Rust type | `MachineHeartbeatRunManager` |
| Constructor | `MachineHeartbeatRunManager::new(publisher)` |
| Scheduler entry point | `MachineHeartbeatRunManager::start()` |
| Interval | 60 seconds |
| Per-attempt timeout | 30 seconds |
| Execution model | Detached Tokio task |
| Downstream transport | NATS through `NatsMessagePublisher` |
| Tenant runtime artifact | `openframe_agent_lib` `v0.0.5` |

## Architecture Overview

The manager is the scheduling layer between client startup and the machine heartbeat publication path. The publisher supplies the work to perform; the manager supplies cadence and timeout policy.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] -->|"constructs and starts"| RunManager["Machine Heartbeat Run Manager"]
    RunManager -->|"every 60 seconds"| Publisher["Machine Heartbeat Publisher"]
    Publisher -->|"reads machine ID and builds payload"| Config["Agent Configuration Service"]
    Publisher -->|"publishes machine heartbeat"| NatsPublisher["NATS Message Publisher"]
    NatsPublisher --> Connection["NATS Connection Manager"]
    Connection --> Nats["NATS Server"]
```

## Core Components

### MachineHeartbeatRunManager

`MachineHeartbeatRunManager` is a clonable wrapper containing one dependency: a `MachineHeartbeatPublisher`. Cloning the manager or the captured publisher preserves access to the same publisher-owned services while allowing the scheduler task to own its captured value independently of the caller’s stack frame.

The type contains no mutable scheduling state outside the Tokio interval created by `start()`. It also does not expose a stop method or return a task handle.

### new

`new` accepts a `MachineHeartbeatPublisher` and stores it in the manager. Construction performs no network operation and does not start background work.

```rust
let manager = MachineHeartbeatRunManager::new(publisher);
```

The publisher itself is assembled with an `NatsMessagePublisher` and an `AgentConfigurationService`. Its `publish_heartbeat` method obtains the machine ID, creates a `MachineHeartbeatMessage`, serializes it, and publishes it to a machine-specific subject.

### start

`start` performs two actions:

1. Clone the publisher for the asynchronous task.
2. Spawn a Tokio task containing the recurring scheduling loop.

The method returns immediately after spawning the task. Because it returns no `JoinHandle`, callers cannot directly await completion, cancel the task, or observe a task panic through this API. The task normally remains active for the lifetime of the Tokio runtime.

## Timing and Execution Semantics

The scheduler uses `tokio::time::interval` with a 60-second period. The first `tick` follows Tokio interval semantics and is immediately ready when the interval is created. Consequently, the first heartbeat attempt is scheduled when the spawned task reaches its first `interval.tick().await`, followed by regular ticks at the configured interval.

Each tick wraps `publish_heartbeat` in a 30-second timeout:

- A successful publication returns `Ok(())`; the loop proceeds to the next tick without logging.
- A publisher error is logged as `Failed to send heartbeat: ...`; the loop proceeds.
- A timeout is logged as `Heartbeat timed out - NATS may be disconnected`; the loop proceeds.

A failed or slow attempt does not permanently disable future heartbeats. The timeout also prevents a stalled NATS operation from occupying the scheduling task indefinitely.

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Manager as Run Manager
    participant Publisher as Heartbeat Publisher
    participant NATS as NATS Transport

    Runtime->>Manager: start()
    Manager->>Manager: Spawn background task
    Manager->>Manager: Wait for interval tick
    Manager->>Publisher: publish_heartbeat(), timeout 30 seconds
    Publisher->>NATS: Publish heartbeat
    alt Publish succeeds
        NATS-->>Publisher: Success
        Publisher-->>Manager: Ok
    else Publish returns an error
        NATS-->>Publisher: Error
        Publisher-->>Manager: Err
        Manager->>Manager: Log failure and continue
    else Publish exceeds timeout
        Manager->>Manager: Log timeout and continue
    end
    Manager->>Manager: Wait for the next 60-second tick
```

## Heartbeat Publication Flow

The run manager does not define the wire message. The publication path supplied by the adjacent publisher service is:

1. `MachineHeartbeatPublisher::publish_heartbeat` asks `AgentConfigurationService` for the machine ID.
2. It creates a `MachineHeartbeatMessage` using `MachineHeartbeatMessage::new()`.
3. The message contains the current client session identifier in `session_id`.
4. The message is serialized to JSON.
5. The publisher builds the subject `machine.{machine_id}.heartbeat`.
6. `NatsMessagePublisher` sends the JSON through the current NATS connection.
7. On success, the publisher records the heartbeat in its heartbeat counter and logs the publication.

```mermaid
flowchart TD
    Tick["Scheduler Tick"] --> Timeout["Apply 30-Second Timeout"]
    Timeout --> Publish["publish_heartbeat()"]
    Publish --> MachineId["Get Machine ID"]
    MachineId --> Message["Create Machine Heartbeat Message"]
    Message --> Serialize["Serialize JSON"]
    Serialize --> Subject["Build machine.{machine_id}.heartbeat Subject"]
    Subject --> Transport["Publish Through NATS"]
    Transport --> Outcome{{"Publication Outcome?"}}
    Outcome -->|"Success"| Continue["Log or Record Success"]
    Outcome -->|"Publisher Error"| Error["Log Error"]
    Outcome -->|"Timeout"| TimedOut["Log Timeout"]
    Continue --> Next["Continue Scheduling"]
    Error --> Next
    TimedOut --> Next
```

## Failure Handling and Availability

The module treats heartbeat failure as a recoverable condition. Both explicit publisher errors and timeout errors are handled inside the loop, so neither condition exits the background task. This is important for transient NATS outages: once the underlying connection manager has a usable client again, a later tick can publish another heartbeat.

The timeout message specifically identifies a possible NATS disconnection, but it is diagnostic rather than a recovery action. Reconnection, authentication, TLS setup, and connection replacement are owned by `NatsConnectionManager` and the NATS publishing stack.

The implementation does not retry immediately after an error. Recovery is naturally paced by the next interval tick. It also does not back off dynamically, persist missed heartbeats, or queue an undelivered heartbeat in this scheduling layer.

## Lifecycle and Shutdown

`start` launches work but provides no explicit cancellation mechanism. Lifecycle behavior therefore depends on the Tokio runtime and the broader client process:

- The task starts only when `start` is called.
- The task continues while the Tokio runtime remains alive.
- The task is dropped when the runtime shuts down or the process exits.
- There is no manager-level `stop` or `shutdown` method in this module.

A caller integrating this manager should start it after the publisher and required client configuration are available. It should not start multiple instances for the same client process unless duplicate heartbeat traffic is intentional, because each instance creates its own scheduling loop.

## Configuration and Constants

The timing values are private compile-time constants in the implementation:

| Constant | Value | Effect |
| --- | --- | --- |
| `HEARTBEAT_INTERVAL` | `Duration::from_secs(60)` | Delay between scheduler ticks |
| `HEARTBEAT_TIMEOUT` | `Duration::from_secs(30)` | Maximum duration of one publication attempt |

They are not read from tenant YAML, environment variables, or runtime configuration in this module. Changing these values requires changing and rebuilding the library implementation.

## Observability

The manager emits the following operational signals through `tracing`:

- An informational message when the run manager starts.
- An error when `publish_heartbeat` returns an error.
- An error when the 30-second timeout expires.

Successful attempts are silent at the manager level. The publisher may separately log successful heartbeat publication and maintain its heartbeat counter. When diagnosing missing heartbeats, inspect the manager’s timeout or publish-error logs together with NATS connection-manager logs and the publisher’s machine ID resolution.

## Dependency Boundaries

The module depends directly on the publisher abstraction and Tokio time primitives. Its runtime dependency chain is broader:

```mermaid
flowchart TD
    Manager["Machine Heartbeat Run Manager"] --> Publisher["Machine Heartbeat Publisher"]
    Publisher --> Config["Agent Configuration Service"]
    Publisher --> Payload["Machine Heartbeat Message"]
    Publisher --> MessagePublisher["NATS Message Publisher"]
    MessagePublisher --> ConnectionManager["NATS Connection Manager"]
    ConnectionManager --> Auth["Agent Authentication and TLS Services"]
    ConnectionManager --> Server["NATS Server"]
```

This separation keeps scheduling policy independent from transport details. The manager can enforce a bounded attempt duration without needing to know whether the NATS client is connected, reconnecting, authenticated, or using TLS.

## Operational Considerations

- **Duplicate schedulers:** Start one manager per client runtime to avoid duplicate heartbeat streams.
- **Long publish durations:** A publication that approaches 30 seconds is treated as unhealthy even if it might eventually complete; the next interval remains responsible for future liveness signals.
- **Transient outages:** Errors do not stop the loop, so later ticks can recover automatically when the transport recovers.
- **Configuration failures:** If the machine ID cannot be read, the publisher returns an error and the manager logs it; the manager does not repair configuration.
- **Shutdown:** Because no cancellation handle is exposed, graceful shutdown must be coordinated by the owning runtime or Tokio runtime lifecycle.
- **Subject ownership:** Consumers should use the publisher-defined `machine.{machine_id}.heartbeat` subject contract rather than deriving a different subject in this module.

## Summary

The Services Machine Heartbeat Run Manager is a small but important availability component in the OpenFrame client. It turns the publisher’s one-shot heartbeat operation into a continuously scheduled, bounded operation. Its 60-second cadence, 30-second timeout, and error-continuing loop provide a resilient liveness signal while leaving identity, payload, transport, authentication, and reconnection concerns to their dedicated services.
