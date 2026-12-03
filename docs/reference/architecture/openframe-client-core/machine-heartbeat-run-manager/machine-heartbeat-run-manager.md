# Machine Heartbeat Run Manager

The Machine Heartbeat Run Manager is the client-side scheduler responsible for keeping a registered machine visibly active. It runs a background Tokio task, invokes the Machine Heartbeat Publisher once per minute, and bounds each publish attempt with a 30-second timeout.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs as part of the OpenFrame client. Its source is [Machine Heartbeat Run Manager](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_heartbeat_run_manager.rs) in the OpenFrame OSS Library.

## Purpose and Responsibilities

The Machine Heartbeat Run Manager has a deliberately narrow responsibility:

- Own a cloneable reference to a Machine Heartbeat Publisher.
- Start an independent asynchronous background loop.
- Trigger heartbeat publication at a fixed 60-second cadence.
- Limit each publication attempt to 30 seconds.
- Log publication errors and timeout conditions without terminating the loop.

It does not construct heartbeat payloads, manage NATS connections, authenticate the client, or decide whether the machine should be deactivated. Those concerns belong to the publisher and the services it uses.

## Position in the Client

The module is a service-layer run manager in the Rust OpenFrame client. It sits between client startup or service orchestration and the Machine Heartbeat Publisher. The publisher in turn owns the message-delivery details and obtains the client configuration needed to identify the machine or session.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] -->|"start()"| RunManager["Machine Heartbeat Run Manager"]
    RunManager -->|"publish_heartbeat()"| Publisher["Machine Heartbeat Publisher"]
    Publisher --> NatsPublisher["NATS Message Publisher"]
    NatsPublisher --> NatsManager["NATS Connection Manager"]
    NatsManager --> Nats["NATS Server"]
    Publisher --> Config["Agent Configuration Service"]
```

The Machine Heartbeat Run Manager is part of the `openframe-client-core` module tree. The implementation itself comes from the `openframe-oss-lib` repository rather than from application-specific code in the tenant repository.

## Core API

### `MachineHeartbeatRunManager`

`MachineHeartbeatRunManager` contains one field:

- `publisher`: a `MachineHeartbeatPublisher` used for every scheduled attempt.

The type derives `Clone`, allowing the run manager or its publisher handle to be retained by surrounding client services without requiring the scheduler to own the only reference.

### `new`

`new(publisher: MachineHeartbeatPublisher) -> MachineHeartbeatRunManager` constructs a run manager around an already configured publisher. Construction performs no I/O and does not start a task.

### `start`

`start(&self)` starts the scheduler. It clones the publisher, logs that the manager is starting, and spawns an asynchronous Tokio task. The method returns immediately after scheduling the task; it does not wait for a heartbeat and does not return a task handle.

Because the spawned task is detached, shutdown and task cancellation are controlled by the surrounding Tokio runtime rather than by a manager-specific stop method.

## Scheduling Behavior

The scheduler uses two fixed durations:

| Setting | Value | Meaning |
| --- | ---: | --- |
| `HEARTBEAT_INTERVAL` | 60 seconds | Time between timer ticks |
| `HEARTBEAT_TIMEOUT` | 30 seconds | Maximum time allowed for one publish attempt |

After `start` creates the task, the task creates a Tokio interval and waits for each tick. At every tick it awaits `publisher.publish_heartbeat()` through a 30-second timeout.

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Manager as Heartbeat Run Manager
    participant Publisher as Heartbeat Publisher
    participant NATS as NATS Publisher

    Runtime->>Manager: start()
    Manager-->>Runtime: return immediately
    Manager->>Manager: create 60-second interval
    Manager->>Manager: await next interval tick
    Manager->>Publisher: publish_heartbeat()
    Publisher->>NATS: publish heartbeat message
    NATS-->>Publisher: publish result
    Publisher-->>Manager: success or error
    Manager->>Manager: log failure if needed
    Manager->>Manager: repeat after next tick
```

The interval and publication loop are intentionally independent from the caller. A slow or unavailable NATS path cannot block the thread that starts the manager indefinitely because every publication is bounded by the timeout.

## Publication Outcomes

The result handling has three branches:

1. **Successful publication**: the publisher returns `Ok(())`. The manager performs no log action and proceeds to the next interval tick.
2. **Publisher failure**: the publisher returns an error. The manager logs `Failed to send heartbeat` together with the error and continues running.
3. **Timeout**: the 30-second timeout expires before publication completes. The manager logs `Heartbeat timed out - NATS may be disconnected` and continues running.

```mermaid
flowchart TD
    Tick["Interval tick"] --> Attempt["Run publish_heartbeat() with 30-second timeout"]
    Attempt --> Outcome{{"Completed before timeout?"}}
    Outcome -->|"No"| Timeout["Log NATS timeout"]
    Outcome -->|"Yes"| Result{{"Publisher returned success?"}}
    Result -->|"Yes"| Continue["Wait for next 60-second tick"]
    Result -->|"No"| Failure["Log publish error"]
    Timeout --> Continue
    Failure --> Continue
    Continue --> Tick
```

Neither an error nor a timeout breaks the loop. This makes the manager suitable for long-lived client processes where temporary network failures should be retried on subsequent ticks.

## Heartbeat Data Path

The manager delegates payload and transport work to the Machine Heartbeat Publisher. The available publisher structure contains a NATS message publisher, an agent configuration service, and an atomic heartbeat counter. The heartbeat model contains a `session_id` field, which identifies the active client session in the message payload.

The resulting conceptual data path is:

```mermaid
flowchart TD
    Timer["60-second timer"] --> Manager["Machine Heartbeat Run Manager"]
    Manager --> Publish["Machine Heartbeat Publisher"]
    Publish --> Session["Session and agent configuration"]
    Publish --> Message["Machine Heartbeat Message"]
    Message --> NatsPublish["NATS Message Publisher"]
    NatsPublish --> Connection["NATS Connection Manager"]
    Connection --> Server["NATS Server"]
```

The run manager does not directly inspect or modify the `MachineHeartbeatMessage`. It also does not directly access the NATS client. This separation keeps scheduling policy independent from payload serialization, authentication, reconnection, and subject selection.

## Lifecycle

### Startup

1. Client orchestration constructs or obtains a configured `MachineHeartbeatPublisher`.
2. It passes the publisher to `MachineHeartbeatRunManager::new`.
3. It invokes `start`.
4. The manager logs `Starting machine heartbeat run manager`.
5. A detached Tokio task begins waiting on the heartbeat interval.

### Steady State

The task repeatedly waits for a timer tick, attempts one publication, handles the result, and returns to the interval loop. Successful and unsuccessful attempts use the same scheduling path.

### Failure and Recovery

A failed or timed-out attempt is reported through the error logger, but the scheduler remains alive. Recovery therefore occurs implicitly when a later tick produces a successful publication. Reconnection itself is outside this module and belongs to the NATS connection management layer.

### Shutdown

There is no public stop method in this module. The task ends when the Tokio runtime shuts down or otherwise cancels the spawned task. Applications that require coordinated shutdown must manage the runtime or the broader client lifecycle around this detached task.

## Concurrency and Reliability Characteristics

- **Non-blocking startup:** `start` spawns the loop and returns without waiting for network activity.
- **Bounded attempts:** an individual publish call cannot remain awaited by this manager for more than 30 seconds.
- **Error isolation:** one failed publication does not terminate future scheduling.
- **Shared publisher handle:** the publisher is cloned into the task, so the manager can safely launch the loop without moving the caller's manager instance.
- **Single scheduler loop:** each manager instance starts one loop per `start` call. Callers should invoke `start` according to the intended client lifecycle to avoid creating duplicate heartbeat loops.
- **Fixed cadence:** the interval is configured as a constant in the implementation; it is not supplied through the manager constructor.

## Observability

The module emits two kinds of operational logs:

- An informational startup message when the scheduler is launched.
- An error message when publication fails or exceeds the timeout.

A timeout log explicitly suggests that NATS may be disconnected. Operators investigating missing heartbeats should therefore correlate these messages with NATS connection-manager logs, client authentication state, and the health of the configured NATS server.

The manager itself does not expose counters, metrics, health state, or the number of consecutive failures. Any heartbeat count or transport-level metrics are maintained by lower-level publisher and client components.

## Design Boundaries

The Machine Heartbeat Run Manager should remain focused on orchestration. Changes to the following concerns belong in their respective components rather than here:

- Heartbeat payload fields: Machine Heartbeat Message.
- Session, machine, or registration data: Agent Configuration Service and related client services.
- NATS subjects, serialization, and publishing: NATS Message Publisher.
- Connection establishment, reconnection, and authentication: NATS Connection Manager.
- Heartbeat frequency or timeout policy: the constants in this run manager, subject to the client's operational requirements.

This division allows transport and payload behavior to evolve without changing the scheduler's lifecycle contract.

## Source Reference

The implementation documented here is the `machine_heartbeat_run_manager.rs` file in the OpenFrame OSS Library, consumed by the OpenFrame client from the `openframe_agent_lib` artifact. Refer to the [source implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_heartbeat_run_manager.rs) for the exact Rust definitions and log messages.
