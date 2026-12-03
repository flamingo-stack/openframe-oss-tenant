# Machine Timezone Run Manager

The Machine Timezone Run Manager is a background task in the OpenFrame client that periodically discovers the host machine's IANA timezone and reports it to the OpenFrame platform. It is implemented in the `openframe_agent_lib` artifact consumed by this repository's `openframe-client` application.

The manager combines three responsibilities:

- Waiting until the NATS client is connected before beginning reports.
- Polling the local operating system for its current timezone.
- Publishing the timezone on a machine-specific NATS subject when the value is new or NATS has reconnected.

The implementation is provided by the OpenFrame OSS Library at [machine_timezone_run_manager.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_timezone_run_manager.rs).

## Purpose and Scope

A machine's timezone is runtime device metadata. It can change independently of the OpenFrame client, and a previously published value may become unavailable to downstream consumers after a NATS reconnect. The Machine Timezone Run Manager addresses both cases without publishing the same stable value on every polling cycle.

The module owns scheduling and delivery decisions. It does not itself determine the machine identifier, serialize the wire message, or create the NATS connection:

- `DeviceDataFetcher::get_timezone` resolves the local timezone.
- `MachineTimezonePublisher::publish_timezone` obtains the machine ID, creates a `MachineTimezoneMessage`, and publishes it with acknowledgement.
- `NatsConnectionManager` exposes the current client and broadcasts reconnect events.

## Architecture Overview

```mermaid
flowchart LR
    Scheduler["Machine Timezone Run Manager"] --> Fetcher["Device Data Fetcher"]
    Scheduler --> Connection["NATS Connection Manager"]
    Scheduler --> Publisher["Machine Timezone Publisher"]
    Fetcher --> Host["Operating System Timezone"]
    Connection --> NATS["NATS Client"]
    Publisher --> Config["Agent Configuration Service"]
    Publisher --> Message["Machine Timezone Message"]
    Publisher --> NATS
    NATS --> Platform["OpenFrame Platform"]
```

The manager is a coordinator rather than a data store. Its only state is the last timezone successfully sent during the lifetime of its run task. This state is used to suppress unchanged periodic reports.

## Core Components

### Machine Timezone Run Manager

`MachineTimezoneRunManager` is a cloneable coordinator containing:

- A `MachineTimezonePublisher` for acknowledged delivery.
- A `DeviceDataFetcher` for local timezone discovery.
- A `NatsConnectionManager` for connection readiness and reconnect notifications.

Its public methods are:

- `new(publisher, device_data_fetcher, nats_connection_manager) -> Self`: constructs the coordinator from its collaborators.
- `start(&self)`: logs startup and spawns the asynchronous run loop using a clone of the manager.

The actual loop is private, so callers start the service but do not directly control individual polling iterations.

### Device Data Fetcher

`DeviceDataFetcher::get_timezone` calls the `iana_time_zone` library to resolve the operating system timezone. On success it returns an IANA timezone string such as `America/New_York`. On failure it logs a warning and returns `None`.

A missing timezone is non-fatal. The manager skips that reporting attempt and continues waiting for the next interval or reconnect event.

### Machine Timezone Publisher

`MachineTimezonePublisher::publish_timezone` performs the wire-level operation:

1. Reads the machine ID from the agent configuration service.
2. Builds a `MachineTimezoneMessage` containing the timezone string.
3. Serializes the message with `serde_json`.
4. Constructs the subject `machine.<machine-id>.timezone`.
5. Sends the payload through `NatsMessagePublisher::publish_acked`.

The publisher returns an error if configuration lookup, serialization, or acknowledged NATS delivery fails. The run manager records the timezone as sent only when this operation completes successfully.

### NATS Connection Manager

`NatsConnectionManager::get_client` supplies the current NATS client, while `subscribe_reconnect` returns a broadcast receiver for reconnect notifications. The run manager uses both interfaces:

- Before scheduling reports, it repeatedly checks that a client exists and reports `State::Connected`.
- During normal operation, it treats a reconnect notification as an immediate reason to republish the current timezone.

## Timing and State

The implementation defines three timing constants:

| Constant | Value | Role |
| --- | --- | --- |
| `TIMEZONE_POLL_INTERVAL` | 300 seconds | Maximum normal interval between timezone checks after scheduling begins |
| `TIMEZONE_PUBLISH_TIMEOUT` | 30 seconds | Maximum time allowed for an acknowledged timezone publish |
| `CONNECT_WAIT_POLL` | 500 milliseconds | Delay between connection readiness checks |

The loop maintains `last_sent: Option<String>`. This value changes only after a successful publish. Consequently:

- The first usable timezone is published.
- An unchanged timezone is skipped on an ordinary interval tick.
- A changed timezone is published on the next interval tick.
- A reconnect causes the current timezone to be published even when it equals `last_sent`.
- A failed or timed-out publish remains eligible for a later attempt.

## Startup and Connection Readiness

Calling `start` does not block the caller. It logs that the manager is starting and launches `run` with `tokio::spawn`.

The spawned task subscribes to reconnect notifications and then waits for a connected NATS client. The readiness check requires both of the following:

1. `get_client` succeeds.
2. The client's connection state is `State::Connected`.

If either condition is false, the task sleeps for 500 milliseconds and checks again. No timezone report is attempted while this startup wait is in progress.

```mermaid
flowchart TD
    Start["Start manager"] --> Spawn["Spawn asynchronous run task"]
    Spawn --> Subscribe["Subscribe to reconnect events"]
    Subscribe --> Check["Get current NATS client"]
    Check --> Connected{"Connected?"}
    Connected -->|"No"| Wait["Sleep 500 milliseconds"]
    Wait --> Check
    Connected -->|"Yes"| Schedule["Begin interval and event loop"]
```

## Run Loop Behavior

Once NATS is connected, the manager creates a five-minute Tokio interval and waits for one of two events:

- The interval ticks, indicating a normal poll.
- The reconnect receiver produces an event, indicating that the current timezone should be re-established on the messaging connection.

A successful reconnect event and a lagged broadcast receiver are both treated as reconnect triggers. A closed reconnect channel is terminal for this task: the manager logs an error and returns.

```mermaid
sequenceDiagram
    participant Manager as Machine Timezone Run Manager
    participant Nats as NATS Connection Manager
    participant Fetcher as Device Data Fetcher
    participant Publisher as Machine Timezone Publisher
    participant Bus as NATS

    Manager->>Nats: Wait for connected client
    Nats-->>Manager: Connected
    loop Every five minutes or after reconnect
        Manager->>Fetcher: Resolve local timezone
        Fetcher-->>Manager: IANA timezone or no value
        alt Timezone unavailable
            Manager->>Manager: Log warning and skip attempt
        else Stable interval value
            Manager->>Manager: Skip duplicate value
        else New value or reconnect
            Manager->>Publisher: Publish timezone with timeout
            Publisher->>Bus: Publish acknowledged message
            Bus-->>Publisher: Acknowledgement or error
            Publisher-->>Manager: Success or failure
        end
    end
```

## Reporting Process

The reporting decision follows this order:

1. Wait for either an interval tick or a reconnect notification.
2. Resolve the current system timezone.
3. Skip the cycle if timezone resolution fails.
4. If the event was an ordinary interval and the timezone equals `last_sent`, skip the cycle.
5. Call `publish_timezone` with a 30-second timeout.
6. Update `last_sent` only after successful acknowledged delivery.
7. Log errors for publisher failures or timeout expiration, then continue the loop.

```mermaid
flowchart TD
    Event["Interval tick or reconnect event"] --> Resolve["Resolve system timezone"]
    Resolve --> Available{"Timezone available?"}
    Available -->|"No"| Skip["Warn and skip cycle"]
    Available -->|"Yes"| Reconnect{"Reconnect event?"}
    Reconnect -->|"No"| Same{"Equals last sent?"}
    Reconnect -->|"Yes"| Publish["Publish with 30-second timeout"]
    Same -->|"Yes"| SkipDuplicate["Skip duplicate report"]
    Same -->|"No"| Publish
    Publish --> Result{"Publish succeeded?"}
    Result -->|"Yes"| Remember["Remember timezone as last sent"]
    Result -->|"No"| Log["Log error and retain prior state"]
```

## NATS Subject and Payload

For a machine ID of `abc123`, the publisher targets the following subject:

```text
machine.abc123.timezone
```

The serialized message contains the resolved timezone:

```json
{
  "timezone": "America/New_York"
}
```

The exact machine ID source and message type belong to the publisher and model components in the OpenFrame OSS Library. The run manager passes only the resolved timezone string and does not construct the subject itself.

## Error Handling and Recovery

The manager is designed to keep running through transient failures:

- **Timezone resolution failure:** Logs a warning and waits for the next event.
- **Publisher failure:** Logs the error and leaves `last_sent` unchanged, allowing a later retry.
- **Publish timeout:** Logs that NATS may be disconnected and continues running.
- **Lagged reconnect receiver:** Treats the event as a reconnect and republishes the current timezone. This favors restoring remote state over suppressing a possibly missed notification.
- **Closed reconnect receiver:** Logs an error and terminates the run task because reconnect coordination is no longer available.
- **NATS unavailable at startup:** Polls until a connected client becomes available.

There is no explicit shutdown signal or cancellation handle in this module. Lifecycle cancellation is therefore provided by the Tokio task runtime or by process shutdown rather than by a public manager method.

## Concurrency Model

`start` launches one background task per invocation. The manager is `Clone`, and the spawned task owns its clone, allowing the caller to return immediately. The collaborators are also held by value and are used asynchronously through their service interfaces.

The run loop has one sequential reporting path. It does not start a second publish while the current publish is waiting for acknowledgement, and the 30-second timeout bounds that wait. The interval and reconnect receiver are multiplexed with `tokio::select!`, so a reconnect notification can wake the task without waiting for the next five-minute interval tick.

## Operational Characteristics

- **Normal report cadence:** At most one attempted report per five-minute interval when the timezone changes or has not yet been reported.
- **Duplicate suppression:** Stable timezone values are not repeatedly sent on ordinary interval ticks.
- **Reconnect repair:** A reconnect triggers a fresh report even when the timezone is unchanged.
- **Delivery semantics:** The publisher uses acknowledged NATS delivery, so the manager records success only after the publisher confirms completion.
- **Local discovery:** Timezone data is resolved from the host running the OpenFrame client, not from server configuration.
- **Failure behavior:** Errors are logged and the task continues unless the reconnect channel closes.

## Maintenance Notes

When modifying this module, preserve the following invariants:

1. Do not update `last_sent` before acknowledged publication succeeds.
2. Keep reconnect-triggered publication independent of duplicate suppression.
3. Retain a bounded timeout around the asynchronous publish operation.
4. Continue after local timezone lookup and publish failures.
5. Treat a closed reconnect channel as a deliberate termination condition rather than repeatedly retrying a receiver that cannot produce events.

Changes to the wire subject, payload schema, machine ID lookup, or acknowledgement behavior should be made with the corresponding publisher and message-model components in the OpenFrame OSS Library, because the run manager intentionally delegates those concerns.

## Source and Ownership

The Machine Timezone Run Manager is consumed by the `openframe-client` service in OpenFrame OSS Tenant but is implemented upstream in the OpenFrame OSS Library. The repository ecosystem records the client library dependency as `openframe_agent_lib` version `v0.0.5`; the Rust source used for this module is linked above at the pinned source revision.
