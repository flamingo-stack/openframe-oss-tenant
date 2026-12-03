# Services Machine Timezone Run Manager

The Services Machine Timezone Run Manager is a background coordinator in the OpenFrame client. It periodically resolves the host machine's IANA timezone and reports it to the OpenFrame backend through NATS. It also republishes the timezone after a NATS reconnect so the backend can recover the machine's current state without requiring a client restart.

The implementation is provided by the `openframe_agent_lib` client library and is defined in [`machine_timezone_run_manager.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_timezone_run_manager.rs).

## Purpose and Responsibilities

The Services Machine Timezone Run Manager has four responsibilities:

1. Wait until the NATS client is connected before beginning reporting.
2. Trigger timezone checks on a five-minute interval.
3. Trigger an immediate check when the NATS connection manager reports a reconnect.
4. Publish a resolved timezone with a bounded 30-second timeout.

The manager does not determine the timezone itself and does not construct the wire message itself. Those responsibilities are delegated to the Device Data Fetcher and Machine Timezone Publisher respectively.

## Module Position

The module belongs to the OpenFrame client service layer. Its dependencies form a narrow pipeline:

```mermaid
flowchart LR
    RunManager["Services Machine Timezone Run Manager"] --> DeviceFetcher["Device Data Fetcher"]
    RunManager --> ConnectionManager["NATS Connection Manager"]
    RunManager --> TimezonePublisher["Machine Timezone Publisher"]
    TimezonePublisher --> ConfigService["Agent Configuration Service"]
    TimezonePublisher --> NatsPublisher["NATS Message Publisher"]
    NatsPublisher --> ConnectionManager
    NatsPublisher --> JetStream["NATS JetStream"]
    ConfigService --> MachineId["Configured Machine ID"]
```

The manager is an orchestration component. It owns scheduling, reconnect handling, duplicate suppression, and timeout behavior, while the publisher owns serialization and transport details.

## Core Components

### MachineTimezoneRunManager

`MachineTimezoneRunManager` is a clonable coordinator containing three collaborators:

- `MachineTimezonePublisher`, which sends the timezone report.
- `DeviceDataFetcher`, which resolves the local system timezone.
- `NatsConnectionManager`, which exposes the current connection and reconnect notifications.

The struct is intentionally lightweight. Its long-running work is performed by an asynchronous task spawned by `start`.

### new

`MachineTimezoneRunManager::new` accepts the publisher, device data fetcher, and NATS connection manager, then stores them without performing I/O or starting a task.

This constructor makes the scheduling policy independently testable from the collaborators that perform system inspection and messaging.

### start

`MachineTimezoneRunManager::start` logs that the manager is starting and spawns the manager's asynchronous `run` loop. It returns immediately; callers do not await the reporting loop directly.

The spawned task owns a clone of the manager. Consequently, the collaborators must remain usable for the lifetime of the task, and the manager continues operating independently of the caller after `start` returns.

## Scheduling and Run Loop

The run loop combines two asynchronous events:

- A Tokio interval that ticks every 300 seconds.
- A broadcast receiver subscribed to NATS reconnect events.

Before entering that event loop, the manager polls every 500 milliseconds until `get_client` returns a client whose connection state is `Connected`.

```mermaid
flowchart TD
    Start["start() called"] --> Spawn["Spawn asynchronous run loop"]
    Spawn --> Wait["Wait for connected NATS client"]
    Wait --> Ready["Subscribe to reconnect events and create interval"]
    Ready --> Trigger{{"Interval tick or reconnect?"}}
    Trigger --> Resolve["Resolve system timezone"]
    Resolve --> Available{{"Timezone available?"}}
    Available -->|"No"| Skip["Log warning and skip report"]
    Skip --> Trigger
    Available -->|"Yes"| Reconnect{{"Reconnect-triggered or changed?"}}
    Reconnect -->|"No"| Trigger
    Reconnect -->|"Yes"| Publish["Publish timezone with 30-second timeout"]
    Publish --> Outcome{{"Publish succeeded?"}}
    Outcome -->|"Yes"| Remember["Remember last successfully sent timezone"]
    Outcome -->|"No"| LogError["Log failure or timeout"]
    Remember --> Trigger
    LogError --> Trigger
```

Tokio intervals tick immediately on their first `tick` in the standard interval behavior. Therefore, once the NATS connection is ready, the manager can perform an initial report without waiting for the full five-minute period.

## Timezone Resolution

`DeviceDataFetcher::get_timezone` delegates to the `iana_time_zone` provider. When resolution succeeds, it returns the system timezone as a string, such as an IANA timezone identifier. When resolution fails, it logs a warning and returns `None`.

A missing timezone is non-fatal. The manager skips that reporting cycle and waits for the next interval tick or reconnect event. It does not publish an empty or fabricated timezone value.

## Publication Flow

The Machine Timezone Publisher performs the following steps:

1. Reads the configured machine ID from the Agent Configuration Service.
2. Creates a `MachineTimezoneMessage` containing the resolved timezone.
3. Serializes the message with Serde JSON.
4. Builds the subject `machine.{machine_id}.timezone`.
5. Publishes the serialized message using `publish_acked`.
6. Waits for the JetStream acknowledgement before returning success.

```mermaid
sequenceDiagram
    participant Manager as Machine Timezone Run Manager
    participant Fetcher as Device Data Fetcher
    participant Publisher as Machine Timezone Publisher
    participant Config as Agent Configuration Service
    participant Nats as NATS Message Publisher
    participant Stream as NATS JetStream

    Manager->>Fetcher: Resolve system timezone
    Fetcher-->>Manager: IANA timezone or no value
    Manager->>Publisher: publish_timezone(timezone)
    Publisher->>Config: get_machine_id()
    Config-->>Publisher: machine ID
    Publisher->>Publisher: Serialize MachineTimezoneMessage
    Publisher->>Nats: publish_acked(subject, bytes)
    Nats->>Stream: Publish to machine.machine-id.timezone
    Stream-->>Nats: JetStream acknowledgement
    Nats-->>Publisher: Success
    Publisher-->>Manager: Success
```

The message payload is represented by `MachineTimezoneMessage` and contains one field:

| Field | Type | Meaning |
| --- | --- | --- |
| `timezone` | `String` | The system timezone resolved by the client |

The subject includes the configured machine ID, not a value generated by the run manager. The manager therefore relies on the Agent Configuration Service having valid registration data before a report can succeed.

## Duplicate Suppression

The manager keeps an in-memory `last_sent` value containing the most recently published timezone that completed successfully.

For a normal interval tick, a timezone equal to `last_sent` is skipped. This avoids repeatedly publishing unchanged data every five minutes. The value is updated only after the publisher returns success, so a failed or timed-out publication does not count as delivered.

Reconnect events intentionally bypass this duplicate check. Even when the timezone has not changed, a reconnect causes the manager to republish the current value. This supports recovery after a connection interruption or backend restart.

```mermaid
stateDiagram-v2
    [*] --> WaitingForConnection
    WaitingForConnection --> ReportingReady: NATS connected
    ReportingReady --> Resolving: Interval tick
    ReportingReady --> Resolving: Reconnect event
    Resolving --> ReportingReady: Timezone unavailable
    Resolving --> Suppressed: Interval and timezone unchanged
    Suppressed --> ReportingReady: Next trigger
    Resolving --> Publishing: Changed or reconnect
    Publishing --> ReportingReady: Publish acknowledged
    Publishing --> ReportingReady: Publish failed or timed out
```

## Reconnect Handling

The manager subscribes to the NATS connection manager's broadcast channel before waiting for the initial connection. The connection manager emits a reconnect notification when an already-established NATS connection becomes connected again.

The receiver treats both of these outcomes as a reconnect trigger:

- A normal broadcast message.
- `RecvError::Lagged`, which means one or more notifications were missed.

Treating a lagged receiver as a trigger is safe because the desired action is to send the current timezone, not to replay each individual reconnect event.

If the broadcast channel is closed, the manager logs an error and terminates its run loop. It does not attempt to recreate the subscription or spawn a replacement task.

## Connection Readiness

Initial readiness is checked by repeatedly calling `NatsConnectionManager::get_client` and inspecting the returned client's connection state. The manager waits when:

- No client has been initialized yet.
- A client exists but is not in the `Connected` state.

The wait interval is 500 milliseconds. Once the state is connected, the manager proceeds to its normal interval and reconnect event handling.

This readiness gate prevents an avoidable initial publication attempt before the NATS transport is available. Publication can still fail later if the connection is lost during a report, because connection state may change between the readiness check and the publish operation.

## Timeout and Failure Semantics

Each call to `publish_timezone` is wrapped in a 30-second Tokio timeout. The outcomes are handled as follows:

| Outcome | Manager behavior |
| --- | --- |
| Publication succeeds and receives an acknowledgement | Store the timezone in `last_sent` |
| Publisher returns an error | Log the error and retain the previous `last_sent` value |
| Thirty-second timeout expires | Log that NATS may be disconnected and retain the previous `last_sent` value |
| Timezone cannot be resolved | Log a warning and skip the cycle |
| Reconnect receiver closes | Log an error and stop the run loop |

The manager does not crash or stop after an individual resolution or publication failure. It returns to the event loop and retries on a later interval or reconnect event. A reconnect-triggered attempt can therefore retry a previously failed report immediately when the transport becomes available again.

## Lifecycle and Shutdown Considerations

`start` creates a detached Tokio task and exposes no explicit stop method. The run loop normally remains active for the lifetime of the client process. Its explicit termination path is closure of the NATS reconnect broadcast channel.

Because interval ticks and reconnect notifications are selected concurrently, a reconnect can cause a report without waiting for the next scheduled interval. If an interval tick and reconnect notification become ready together, either trigger may be selected, but the duplicate policy still preserves the intended behavior: a reconnect-triggered report is not suppressed, while an ordinary unchanged interval report is suppressed.

## Observability

The module emits the following operational signals through tracing:

- An informational message when the manager starts.
- A warning when the system timezone cannot be resolved.
- An error when the reconnect channel closes.
- An error when timezone publication fails.
- An error when the publication timeout expires.

The Machine Timezone Publisher separately logs a successful report with the resolved timezone and destination subject. Together, these messages distinguish resolution failures, transport failures, timeouts, and successful delivery.

## Dependencies and Ownership

| Dependency | Role in this module |
| --- | --- |
| `DeviceDataFetcher` | Resolves the local system timezone through the IANA timezone provider |
| `MachineTimezonePublisher` | Creates, serializes, and publishes the timezone report |
| `NatsConnectionManager` | Provides connection readiness and reconnect notifications |
| `AgentConfigurationService` | Supplies the configured machine ID through the publisher |
| `NatsMessagePublisher` | Publishes the serialized message and waits for a JetStream acknowledgement |
| `MachineTimezoneMessage` | Defines the JSON payload shape |
| Tokio | Supplies task spawning, intervals, sleeps, selection, and timeout control |

The run manager itself has no direct dependency on a database, HTTP endpoint, filesystem, or platform-specific timezone command. Its externally visible delivery path is the NATS subject generated by the Machine Timezone Publisher.

## Configuration and Operational Expectations

The implementation defines its timing constants internally:

- Timezone polling interval: 300 seconds.
- Publication timeout: 30 seconds.
- Initial connection polling interval: 500 milliseconds.

No runtime configuration interface is exposed by this module for changing those values. Operators should therefore treat the cadence and timeout as library behavior unless the upstream implementation changes.

For a report to be delivered, the client must have:

- A connected NATS client.
- A resolvable local system timezone.
- A configured machine ID.
- A functioning JetStream publication path capable of returning an acknowledgement.

## Source References

- [Services Machine Timezone Run Manager implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_timezone_run_manager.rs)
- [Machine Timezone Publisher implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_timezone_publisher.rs)
- [Device Data Fetcher implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/device_data_fetcher.rs)
- [NATS Connection Manager implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/nats_connection_manager.rs)
