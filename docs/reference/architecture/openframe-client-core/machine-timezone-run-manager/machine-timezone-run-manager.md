# Machine Timezone Run Manager

The Machine Timezone Run Manager is a background coordination service in the OpenFrame client. It periodically resolves the host machine's system timezone and publishes that value through NATS so the platform can maintain current device metadata. It also republishes the timezone after an NATS reconnect, allowing the server-side view to recover after a connection interruption.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is run by this repository's OpenFrame client. The source file is [machine_timezone_run_manager.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_timezone_run_manager.rs).

## Purpose And Responsibilities

The Machine Timezone Run Manager has four responsibilities:

- Wait until the NATS client is connected before beginning reports.
- Poll the local device timezone every five minutes.
- Avoid repeatedly publishing an unchanged timezone during ordinary polling.
- Force a fresh report after reconnection, with a 30-second publication timeout.

The manager does not discover the timezone itself and does not construct the wire message directly. It delegates local discovery to `DeviceDataFetcher` and delivery to `MachineTimezonePublisher`.

## Architecture Overview

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> RunManager["Machine Timezone Run Manager"]
    RunManager --> DeviceFetcher["Device Data Fetcher"]
    DeviceFetcher --> SystemTimezone["Host System Timezone"]
    RunManager --> ConnectionManager["NATS Connection Manager"]
    ConnectionManager --> NatsState["NATS Connection State"]
    RunManager --> Publisher["Machine Timezone Publisher"]
    Publisher --> Message["Machine Timezone Message"]
    Publisher --> Nats["NATS"]
```

The manager is an orchestration layer. The connection manager supplies connection readiness and reconnect notifications, while the publisher owns the transport and configuration details required to send the report.

## Core Components

### Machine Timezone Run Manager

`MachineTimezoneRunManager` is a cloneable service object containing three collaborators:

- `MachineTimezonePublisher` for publishing the resolved timezone.
- `DeviceDataFetcher` for reading the current system timezone.
- `NatsConnectionManager` for checking connection state and subscribing to reconnect events.

The public methods are:

| Method | Role |
| --- | --- |
| `new` | Creates a manager from the publisher, device data fetcher, and NATS connection manager. |
| `start` | Logs startup and spawns the asynchronous run loop without blocking the caller. |
| `run` | Internal asynchronous loop that waits for connectivity, schedules reports, filters duplicates, and handles reconnects. |

### Device Data Fetcher

`DeviceDataFetcher::get_timezone` is the local data source. It returns an optional timezone value. When the operating system timezone cannot be resolved, the manager logs a warning and skips that reporting cycle rather than publishing an incomplete message.

### Machine Timezone Publisher

`MachineTimezonePublisher::publish_timezone` is the delivery boundary. The manager passes the timezone string to this collaborator and treats the operation as successful only when it completes within the configured timeout and returns `Ok(())`.

The publisher assembles a `MachineTimezoneMessage` whose payload contains a single `timezone` field:

```rust
pub struct MachineTimezoneMessage {
    pub timezone: String,
}
```

### NATS Connection Manager

`NatsConnectionManager` provides two inputs used by the run loop:

- `get_client`, used to determine whether a client currently exists and is in the `Connected` state.
- `subscribe_reconnect`, used to receive notifications when the connection is re-established.

The manager treats a reconnect notification as a synchronization trigger, not merely as a transport event: the next available timezone is published even if it matches the value most recently sent before the disconnect.

## Runtime Flow

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Manager as Timezone Run Manager
    participant NatsManager as NATS Connection Manager
    participant Fetcher as Device Data Fetcher
    participant Publisher as Timezone Publisher
    participant Nats as NATS

    Runtime->>Manager: start()
    Manager->>Manager: Spawn asynchronous run loop
    Manager->>NatsManager: get_client()
    NatsManager-->>Manager: Connection state
    loop Until Connected
        Manager->>Manager: Sleep 500 milliseconds
        Manager->>NatsManager: get_client()
        NatsManager-->>Manager: Connection state
    end
    loop Every five minutes or after reconnect
        NatsManager-->>Manager: Reconnect notification or timer tick
        Manager->>Fetcher: get_timezone()
        Fetcher-->>Manager: Optional timezone
        Manager->>Publisher: publish_timezone(timezone)
        Publisher->>Nats: Publish timezone report
        Nats-->>Publisher: Publish result
        Publisher-->>Manager: Success or error
    end
```

## Startup And Connection Readiness

Calling `start` performs two actions:

1. It writes an informational startup log.
2. It spawns `run` on the Tokio runtime using a clone of the manager.

The run loop subscribes to reconnect events before waiting for the initial connection. It then repeatedly calls `get_client` until the client exists and reports `State::Connected`. The polling delay is 500 milliseconds, represented by `CONNECT_WAIT_POLL`.

This startup gate prevents the initial timezone report from racing the creation of the NATS connection. It does not impose a maximum wait duration; if NATS remains unavailable, the task continues waiting.

## Reporting And Deduplication

After connection readiness, the manager creates a five-minute Tokio interval using `TIMEZONE_POLL_INTERVAL`. It stores the last successfully published timezone in `last_sent`.

For each interval tick, the manager:

1. Calls `get_timezone`.
2. Skips the cycle and logs a warning if no timezone is available.
3. Compares the resolved value with `last_sent`.
4. Skips ordinary polling when the value has not changed.
5. Publishes the value when it is new or when the trigger was a reconnect.
6. Updates `last_sent` only after a successful publication.

This means a failed publish does not suppress a later retry: the failed value is not recorded as sent.

```mermaid
flowchart TD
    Tick["Timer Tick Or Reconnect"] --> Resolve["Resolve System Timezone"]
    Resolve --> Available{"Timezone Available?"}
    Available -->|"No"| Warn["Log Warning And Skip"]
    Available -->|"Yes"| Reconnect{"Reconnect Trigger?"}
    Reconnect -->|"Yes"| Publish["Publish With Timeout"]
    Reconnect -->|"No"| Changed{"Timezone Differs From Last Sent?"}
    Changed -->|"No"| Skip["Skip Duplicate"]
    Changed -->|"Yes"| Publish
    Publish --> Result{"Publication Succeeds?"}
    Result -->|"Yes"| Remember["Remember Last Sent Timezone"]
    Result -->|"No"| LogError["Log Error Without Updating State"]
```

## Reconnect Behavior

The manager receives reconnect events through a Tokio broadcast receiver. The `select` operation classifies the event source as follows:

- A timer tick sets `on_reconnect` to `false`.
- A successful reconnect notification sets `on_reconnect` to `true`.
- A lagged broadcast receiver also sets `on_reconnect` to `true`, favoring resynchronization when one or more notifications were missed.
- A closed reconnect channel logs an error and terminates the run loop.

When `on_reconnect` is true, duplicate suppression is bypassed. The current timezone is therefore sent again even when it equals `last_sent`, which re-establishes the report after a transport interruption.

## Error And Timeout Handling

The manager handles failures locally within the background task:

| Condition | Behavior |
| --- | --- |
| System timezone cannot be resolved | Log a warning and skip the current cycle. |
| Publisher returns an error | Log an error and leave `last_sent` unchanged. |
| Publication exceeds 30 seconds | Log a timeout error and leave `last_sent` unchanged. |
| Reconnect broadcast is lagged | Treat the next cycle as a reconnect and publish the current timezone. |
| Reconnect broadcast is closed | Log an error and stop the run loop. |
| NATS is not connected at startup | Continue checking every 500 milliseconds. |

`TIMEZONE_PUBLISH_TIMEOUT` limits the time spent awaiting `publish_timezone` to 30 seconds. The timeout message explicitly indicates that NATS may be disconnected, but the manager itself does not perform a separate reconnect operation; that responsibility belongs to `NatsConnectionManager`.

## Timing Model

The service uses three independent timing values:

| Constant | Value | Purpose |
| --- | ---: | --- |
| `TIMEZONE_POLL_INTERVAL` | 300 seconds | Ordinary timezone polling interval. |
| `TIMEZONE_PUBLISH_TIMEOUT` | 30 seconds | Maximum wait for one publication attempt. |
| `CONNECT_WAIT_POLL` | 500 milliseconds | Delay between initial connection checks. |

A reconnect notification can cause a report between ordinary five-minute ticks. The implementation does not compare timestamps or calculate timezone transitions itself; it samples the current value whenever a timer or reconnect event selects the reporting branch.

## State And Concurrency

The manager is `Clone` because `start` moves a clone into a Tokio task while allowing the caller to retain the original service handle. The run loop owns its `last_sent` state, so duplicate suppression is local to one manager task and requires no shared lock.

The event loop waits on either:

- The interval timer, or
- The reconnect broadcast receiver.

The reporting operation is awaited with a timeout, allowing the task to continue handling future events after a bounded publication failure. No explicit shutdown method is exposed by this module. Normal termination occurs when the reconnect channel is closed or when the process shuts down.

## Integration Boundaries

The Machine Timezone Run Manager fits into the client service layer as follows:

```mermaid
flowchart TD
    ServiceStartup["Client Service Startup"] --> ManagerStart["Machine Timezone Run Manager start()"]
    ManagerStart --> Readiness["Wait For Connected NATS Client"]
    Readiness --> Schedule["Five Minute Polling Loop"]
    Reconnect["NATS Reconnect Event"] --> Schedule
    Schedule --> Fetch["Device Data Fetcher get_timezone()"]
    Fetch --> Publish["Machine Timezone Publisher publish_timezone()"]
    Publish --> Wire["Machine Timezone Message"]
    Wire --> Transport["NATS Transport"]
```

The module should remain focused on scheduling and retry semantics. Changes to timezone detection belong in the device data fetching layer, changes to message shape belong in the machine timezone model, and changes to NATS subject or authentication behavior belong in the publisher and connection layers.

## Operational Considerations

- A timezone report is emitted at most once per five-minute polling interval when the timezone is unchanged, plus an additional report after reconnect.
- A timezone change is detected on the next polling tick unless it coincides with a reconnect-triggered cycle.
- The first report is deferred until NATS is connected.
- A successful publish is the only event that advances deduplication state.
- Reconnect events intentionally override deduplication to restore downstream state.
- Missing timezone data is non-fatal and does not stop the background task.
- The run manager depends on the OpenFrame OSS Library implementation consumed by the OpenFrame client. The repository ecosystem records the upstream Maven libraries at version `7.0.11` and the Cargo `openframe_agent_lib` artifact at version `0.0.5`.

## Source And Ownership

The Machine Timezone Run Manager is implemented in OpenFrame OSS Library rather than in this tenant repository. Use the linked upstream source when reviewing implementation details, changing timing constants, or tracing the publisher and connection-manager contracts. This repository runs the assembled client artifact as part of the OpenFrame tenant deployment.
