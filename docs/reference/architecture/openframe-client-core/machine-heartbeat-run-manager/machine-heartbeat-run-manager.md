# Machine Heartbeat Run Manager

The Machine Heartbeat Run Manager is the background scheduling component for the OpenFrame client machine-heartbeat path. It owns a Tokio task that periodically asks a `MachineHeartbeatPublisher` to publish a heartbeat and bounds each publish attempt with a timeout.

The implementation is supplied by the OpenFrame OSS Library and is consumed at runtime by the OpenFrame client. The source file is [machine_heartbeat_run_manager.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_heartbeat_run_manager.rs).

## Purpose And Scope

The Machine Heartbeat Run Manager provides three responsibilities:

- Store the `MachineHeartbeatPublisher` used for outbound heartbeat delivery.
- Start a detached asynchronous run loop with `start`.
- Schedule heartbeat attempts every 60 seconds and stop an individual attempt from blocking longer than 30 seconds.

It does not construct heartbeat payloads, authenticate with NATS, persist heartbeat state, or retry an individual publish explicitly. Those concerns belong to the publisher and its lower-level client services.

## Module Position

The module is part of the `openframe-client` service layer in the `openframe_agent_lib` artifact. In this repository, that artifact is consumed from the OpenFrame OSS Library at version `v0.0.5`.

The immediate collaborator is the Machine Heartbeat Publisher. The publisher contains an `NatsMessagePublisher`, an `AgentConfigurationService`, and an atomic heartbeat counter. The manager is therefore a scheduler and failure boundary around the publisher rather than the component that defines the heartbeat message itself.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> Manager["Machine Heartbeat Run Manager"]
    Manager --> Publisher["Machine Heartbeat Publisher"]
    Publisher --> NatsPublisher["NATS Message Publisher"]
    NatsPublisher --> NatsConnection["NATS Connection Manager"]
    Publisher --> Config["Agent Configuration Service"]
    NatsConnection --> Auth["Authentication And TLS Services"]
```

## Core API

### `MachineHeartbeatRunManager`

`MachineHeartbeatRunManager` is a cloneable wrapper around a `MachineHeartbeatPublisher`:

```rust
#[derive(Clone)]
pub struct MachineHeartbeatRunManager {
    publisher: MachineHeartbeatPublisher,
}
```

Cloning the manager clones the publisher handle. The run loop itself also clones the publisher before spawning, allowing the caller to return immediately while the background task owns the resources it needs.

### `new`

```rust
pub fn new(publisher: MachineHeartbeatPublisher) -> Self
```

`new` performs no scheduling or network activity. It stores the supplied publisher and returns a manager ready to start.

### `start`

```rust
pub fn start(&self)
```

`start` is non-blocking. It logs that the manager is starting, clones the publisher, and launches an asynchronous task using `tokio::spawn`. It does not return a task handle, so callers cannot directly await completion or cancel the spawned loop through this API.

Calling `start` more than once creates more than one independent heartbeat loop. The implementation does not contain a started flag or a duplicate-start guard; lifecycle wiring should therefore invoke it once per client runtime.

## Timing And Failure Boundaries

The manager defines two fixed timing constants:

| Constant | Value | Meaning |
| --- | ---: | --- |
| `HEARTBEAT_INTERVAL` | 60 seconds | Delay between scheduled interval ticks |
| `HEARTBEAT_TIMEOUT` | 30 seconds | Maximum time awaited for one publish attempt |

The loop creates a Tokio interval and waits for each tick. On every tick, it awaits `publish_heartbeat` through `tokio::time::timeout`.

```mermaid
flowchart TD
    Start["start called"] --> Spawn["Spawn Tokio task"]
    Spawn --> Tick["Wait for interval tick"]
    Tick --> Attempt["Call publish_heartbeat"]
    Attempt --> Deadline{{"Completes within 30 seconds?"}}
    Deadline -->|"Yes, success"| Next["Wait for next 60-second tick"]
    Deadline -->|"Yes, error"| LogError["Log publish failure"]
    Deadline -->|"No"| LogTimeout["Log timeout and NATS warning"]
    LogError --> Next
    LogTimeout --> Next
    Next --> Tick
```

Tokio intervals begin with an immediately available first tick by default. Consequently, the first heartbeat attempt is normally made when the spawned task reaches its first `tick`, followed by subsequent ticks on the 60-second interval. The manager does not add an initial 60-second delay of its own.

The timeout applies to the current publish future. When it expires, the manager records the timeout and continues the loop; it does not terminate the task or add a separate backoff schedule.

## Processing Flow

The complete control flow for one cycle is:

1. The client constructs a `MachineHeartbeatPublisher` and passes it to `MachineHeartbeatRunManager::new`.
2. Client startup calls `start`.
3. `start` writes an informational log entry and spawns the run loop.
4. The loop waits for a Tokio interval tick.
5. The loop invokes `publisher.publish_heartbeat()`.
6. The call is bounded by a 30-second timeout.
7. A successful publish produces no additional log entry.
8. A publisher error produces an error log containing the error value.
9. A timeout produces an error log stating that the heartbeat timed out and NATS may be disconnected.
10. The loop waits for the next interval tick and repeats.

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Manager as Run Manager
    participant Publisher as Heartbeat Publisher
    participant NATS as NATS Publisher

    Runtime->>Manager: start()
    Manager->>Manager: spawn background task
    Manager->>Manager: wait for interval tick
    Manager->>Publisher: publish_heartbeat()
    Publisher->>NATS: publish heartbeat message
    alt publish succeeds
        NATS-->>Publisher: success
        Publisher-->>Manager: Ok(())
        Manager->>Manager: wait for next tick
    else publisher returns an error
        Publisher-->>Manager: Err(error)
        Manager->>Manager: log publish failure
        Manager->>Manager: wait for next tick
    else publish exceeds timeout
        Manager->>Manager: log timeout
        Manager->>Manager: wait for next tick
    end
```

## Data And Transport Boundary

The manager does not receive a heartbeat payload directly. It delegates to `MachineHeartbeatPublisher`, whose associated model is `MachineHeartbeatMessage`. That model contains a `session_id` field, while the publisher also has access to agent configuration and a heartbeat counter.

The transport path can therefore be represented as follows:

```mermaid
flowchart TD
    Timer["Tokio Interval"] --> RunManager["Machine Heartbeat Run Manager"]
    RunManager --> HeartbeatPublisher["Machine Heartbeat Publisher"]
    HeartbeatPublisher --> Message["Machine Heartbeat Message"]
    Message --> Session["Session Identity"]
    HeartbeatPublisher --> Counter["Heartbeat Counter"]
    HeartbeatPublisher --> MessagePublisher["NATS Message Publisher"]
    MessagePublisher --> Connection["NATS Connection Manager"]
    Connection --> Server["NATS Server"]
```

The exact subject, serialization, and acknowledgment behavior are owned by the publisher and NATS message-publishing layers. The run manager only observes the resulting `Result` and applies scheduling and timeout policy.

## Error Handling And Resilience

The manager distinguishes two failure classes:

- **Publisher failure:** `publish_heartbeat` completes with `Err`. The manager logs `Failed to send heartbeat` with the error and continues scheduling future attempts.
- **Timeout:** The publish future does not complete within 30 seconds. The manager logs `Heartbeat timed out - NATS may be disconnected` and continues scheduling future attempts.

There is no panic path in the shown loop for a normal publish failure. A failed or timed-out cycle does not stop later cycles, which allows recovery when the NATS connection becomes available again.

The implementation does not provide:

- Exponential backoff or a failure-count threshold.
- A health state exposed to callers.
- A shutdown signal or join handle.
- A success log for every heartbeat.
- A separate retry within the 30-second attempt window.

These omissions are important when diagnosing behavior: continued scheduling is the recovery mechanism, while connection recovery and transport-level behavior are delegated to the NATS services.

## Lifecycle And Concurrency

The run manager is designed to live for the lifetime of the client process:

- `new` is synchronous and inexpensive.
- `start` returns immediately after scheduling the task.
- The spawned loop runs until the Tokio runtime shuts down or the task is otherwise terminated by runtime-level cancellation.
- Each iteration waits for one publish future, with a maximum wait of 30 seconds, before returning to the interval.

Because `start` takes `&self` and does not consume the manager, it can be called from broader startup code without transferring ownership of the manager. Because it has no cancellation API, graceful shutdown must be coordinated by the surrounding client runtime and Tokio runtime lifecycle.

## Operational Observability

The manager emits the following log events:

| Event | Level | Condition |
| --- | --- | --- |
| `Starting machine heartbeat run manager` | Info | The background task is being started |
| `Failed to send heartbeat: ...` | Error | The publisher returns an error |
| `Heartbeat timed out - NATS may be disconnected` | Error | The 30-second timeout expires |

A successful heartbeat is intentionally silent at this layer. Operators should correlate the manager's timeout and publish-error messages with NATS connection-manager logs and the publisher's transport metrics when investigating missed heartbeats.

## Configuration And Extension Points

The interval and timeout are compile-time constants in the implementation. They are not read from the client configuration at runtime. Changing scheduling policy therefore requires a library code change unless a future version exposes these values as configuration.

Potential extension points include:

- Injecting configurable interval and timeout durations.
- Returning a task handle for controlled shutdown and test synchronization.
- Adding cancellation through a shared shutdown signal.
- Recording success, failure, and timeout metrics.
- Adding bounded backoff while preserving periodic liveness checks.
- Preventing duplicate loops when `start` is called repeatedly.

Any such change should preserve the manager's current separation of concerns: heartbeat construction and transport belong to the publisher, while scheduling belongs to the run manager.

## Testing Considerations

Tests for the module should focus on observable scheduling and failure behavior rather than NATS internals. Useful scenarios include:

- Constructing a manager with a publisher and starting it without blocking the caller.
- Verifying that the publisher is invoked after the first interval tick.
- Returning `Ok(())` and confirming that the loop remains alive for later ticks.
- Returning an error and confirming that a later attempt is still scheduled.
- Holding the publish future open beyond 30 seconds and confirming that the timeout path logs an error and allows a subsequent cycle.
- Verifying that starting the manager twice results in two loops, if that behavior is intentional, or adding a guard if it is not.
- Exercising runtime shutdown to ensure the detached task does not outlive the client runtime unexpectedly.

Time-based tests should use a controllable Tokio time source where possible. Logging assertions should account for the fact that successful cycles do not emit a manager-level log entry.

## Summary

The Machine Heartbeat Run Manager is a small but important liveness component. It converts the publisher's one-shot heartbeat operation into a continuously scheduled background process, bounds transport stalls with a 30-second timeout, and keeps trying after ordinary errors or timeouts. Its behavior is intentionally narrow: the publisher and NATS services own identity, message creation, authentication, connection management, and delivery, while this module owns periodic execution and failure isolation.
