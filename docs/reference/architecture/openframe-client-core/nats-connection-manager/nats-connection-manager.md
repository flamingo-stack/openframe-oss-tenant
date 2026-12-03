# Nats Connection Manager

The Nats Connection Manager is the OpenFrame client service responsible for creating, publishing, monitoring, and replacing the client’s NATS connection. It centralizes connection credentials, access-token authentication, local-development TLS configuration, reconnect signaling, and stalled-connection recovery.

The module is implemented in the OpenFrame OSS Library and runs as part of the OpenFrame client through the `openframe_agent_lib` artifact. The tenant repository consumes that artifact at version `v0.0.5`.

## Purpose And Scope

The Nats Connection Manager provides a single connection lifecycle abstraction for client services that communicate through NATS. Its responsibilities are to:

- Build an `async_nats` connection to the client gateway’s WebSocket NATS endpoint.
- Supply the server-assigned machine name and the locally persisted machine identifier.
- Attach a bearer access token when one is available.
- Reauthenticate when the NATS client requests an authentication URL refresh.
- Apply development-only TLS settings.
- Expose the current client to dependent services through a watch channel.
- Notify subscribers after an established connection is replaced by a later connection.
- Detect an event loop stall and replace the client.
- Reduce reconnect pressure while the device is suspended or deactivated.

The service does not publish application messages itself. Message-specific behavior belongs to consumers such as the Nats Message Publisher and the client’s logging, heartbeat, execution, and listener services.

## Location And Ownership

- **Implementation:** `clients/openframe-client/src/services/nats_connection_manager.rs`
- **Owning artifact:** `openframe_agent_lib`
- **Source repository:** [OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/nats_connection_manager.rs)
- **Runtime:** OpenFrame client process
- **Primary external library:** `async_nats`

The implementation is supplied by OpenFrame OSS Library rather than defined locally in OpenFrame OSS Tenant. This document describes the behavior assembled into the tenant’s client runtime.

## Architecture Overview

The manager is a shared, cloneable service. It owns a replaceable `async_nats::Client`, configuration and authentication collaborators, and two notification channels. The channels separate two concerns: observing the current client and reacting specifically to reconnect replacement events.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> Manager["Nats Connection Manager"]
    Manager --> Nats["NATS WebSocket Endpoint"]
    Manager --> Config["Agent Configuration Service"]
    Manager --> Auth["Agent Auth Service"]
    Manager --> TLS["Local TLS Config Provider"]
    Manager --> Initial["Initial Configuration Service"]
    Manager --> Deactivation["Deactivation Service"]
    Manager --> Machine["Machine ID Service"]
    Manager --> Current["Current Client Watch Channel"]
    Manager --> Reconnect["Reconnect Broadcast Channel"]
    Current --> Consumers["NATS Consumers"]
    Reconnect --> Consumers
```

### Collaborator Responsibilities

| Collaborator | Use In This Module |
| --- | --- |
| `AgentConfigurationService` | Reads the server-assigned machine ID and access token. |
| `AgentAuthService` | Performs token reauthentication during an NATS authentication callback. |
| `LocalTlsConfigProvider` | Creates a TLS client configuration for local mode. |
| `InitialConfigurationService` | Determines whether local mode is active. |
| `DeactivationService` | Identifies suspended operation and changes reconnect behavior. |
| `MachineIdService` | Supplies the local machine ID sent in the `MACHINE_ID_HEADER` header. |
| `async_nats::Client` | Provides the live NATS connection and byte statistics. |
| Tokio `watch` channel | Publishes the current optional client and client replacements. |
| Tokio `broadcast` channel | Announces reconnects after the first successful connection. |

## Core State

`NatsConnectionManager` contains the following state:

- `client`: An `Arc<watch::Sender<Option<Arc<Client>>>>`. It starts as `None` and is replaced with a shared client after `connect` succeeds.
- `last_activity`: A mutex-protected `Instant` used by the watchdog to measure how long the connection has been inactive.
- `reconnect_tx`: A bounded broadcast sender with capacity 16. It emits only when a connection succeeds after an earlier connection was already established.
- `nats_server_url`: The configured server base URL. The manager appends `/ws/nats` to create the connection URL.
- Service collaborators: Configuration, authentication, TLS, initial-configuration, deactivation, and machine-ID services.

The manager is `Clone`, but clones share the same client channel, activity timestamp, and reconnect sender. Cloning therefore creates additional handles to one connection lifecycle rather than independent connection managers.

## Public API

### `new`

`new` constructs the manager and initializes its channels. The current client is initially absent, and the activity timestamp is initialized to the current time. The reconnect channel is created with a capacity of 16 notifications.

The constructor receives all runtime collaborators explicitly, which keeps connection setup and recovery logic dependent on services rather than global state.

### `connect`

`connect` performs one complete connection attempt:

1. Reads the server-assigned machine ID from the agent configuration service.
2. Reads the local machine ID from the machine ID service.
3. Builds the endpoint by appending `/ws/nats` to `nats_server_url`.
4. Configures the NATS client name as the server-assigned machine ID.
5. Uses the fixed NATS device credentials: user `machine` and an empty password.
6. Enables retry on initial connection and unlimited reconnect attempts.
7. Registers reconnect-delay, event, authentication, and WebSocket-header callbacks.
8. Adds local TLS configuration only when initial configuration reports local mode.
9. Connects through `async_nats`.
10. Replaces the current client in the watch channel and records activity.

A failed connection returns an error with the context `Failed to connect to NATS server`; it does not publish a client to consumers.

### `get_client`

`get_client` returns the current `Arc<Client>`. If `connect` has not succeeded, it returns an error explaining that the NATS client is not initialized and that `connect()` must be called first.

The watchdog uses this method before inspecting connection statistics. Consumers can use it when they need the current live client, while `on_client_replaced` is available when they need to react to replacement.

### `on_client_replaced`

`on_client_replaced` returns a `watch::Receiver<Option<Arc<Client>>>`. A receiver observes the current client value and receives an update whenever `connect` publishes a new client, including the initial client.

This channel is appropriate for long-lived consumers that must switch to the newest client after a stall recovery.

### `subscribe_reconnect`

`subscribe_reconnect` returns a broadcast receiver for reconnect events. The event is emitted only after the manager has already connected once and then receives a later `Event::Connected` notification. The initial successful connection does not produce a reconnect notification.

This distinction prevents consumers from treating initial startup as a recovery event.

### `start_connection_watchdog`

`start_connection_watchdog` spawns a Tokio task that probes the connection every 15 seconds. The task runs independently of the caller and continues until the process or task is stopped.

The watchdog watches for stalled event-loop activity rather than merely checking the nominal connection state. It compares the client’s inbound and outbound byte counters between probes and replaces the client when the counters remain unchanged beyond the current stall window.

## Connection Configuration

The `async_nats::ConnectOptions` configuration establishes the following behavior:

| Option | Behavior |
| --- | --- |
| Connection name | Uses the server-assigned machine ID. |
| NATS credentials | Uses user `machine` with an empty password. |
| Initial retries | Retries the initial connection. |
| Reconnect count | Allows unlimited reconnect attempts. |
| Reconnect delay | Normally waits five seconds between attempts. |
| Suspended delay | Waits five minutes between attempts while suspended. |
| Ping interval | Sends or expects protocol pings every ten seconds. |
| WebSocket endpoint | Connects to `{server URL}/ws/nats`. |
| Machine header | Adds the local machine ID under `MACHINE_ID_HEADER`. |
| Authorization header | Adds `Bearer {access token}` when a usable token exists. |

The reconnect delay callback also records activity. This prevents an active reconnect cycle from being mistaken for an entirely idle connection by the watchdog.

## Authentication And Headers

### Access-Token Header

The WebSocket header callback calls `AgentConfigurationService::get_access_token`. If the result is non-empty and can be converted to a valid header value, the manager inserts an `Authorization` header containing a bearer token.

If no usable token is available, the callback returns an otherwise empty header map and logs a warning. It deliberately does not return an error: an error from this callback would prevent the authentication URL callback from handling a gateway-issued authentication challenge.

### Reauthentication

The authentication URL callback invokes `AgentAuthService::reauthenticate` unless the client is suspended. Reauthentication is limited to ten seconds:

```mermaid
flowchart TD
    Challenge["NATS Authentication Challenge"] --> Suspended{{"Client Suspended?"}}
    Suspended -->|"Yes"| LocalFailure["Return Authentication Error"]
    Suspended -->|"No"| Reauth["Run Reauthentication With 10 Second Timeout"]
    Reauth --> Outcome{{"Reauthentication Succeeds?"}}
    Outcome -->|"Yes"| RetryURL["Return NATS Connection URL"]
    Outcome -->|"No"| AuthFailure["Return Authentication Error"]
    Outcome -->|"Timeout"| TimeoutFailure["Return Timeout Authentication Error"]
```

Suspension intentionally causes local authentication failure instead of repeatedly contacting the gateway. This works with the longer reconnect delay to reduce load while the client is suspended.

### Local-Mode TLS

The manager checks `InitialConfigurationService::is_local_mode`. When local mode is enabled, it asks `LocalTlsConfigProvider` for a development TLS configuration and attaches it to the NATS connection options. In non-local mode, no custom TLS configuration is added by this module.

## Connection Lifecycle

The normal lifecycle is:

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Manager as Nats Connection Manager
    participant Config as Configuration Services
    participant Nats as NATS Server
    participant Consumer as NATS Consumer
    Runtime->>Manager: Construct with service collaborators
    Runtime->>Manager: connect()
    Manager->>Config: Read machine IDs and connection settings
    Manager->>Nats: Connect to /ws/nats with headers and callbacks
    Nats-->>Manager: Connected client
    Manager->>Manager: Publish client through watch channel
    Manager-->>Consumer: Current client becomes available
    Runtime->>Manager: start_connection_watchdog()
    Nats-->>Manager: Reconnect event after connection loss
    Manager-->>Consumer: Broadcast reconnect notification
```

The client is placed into the watch channel only after `async_nats` returns a successful client. Consumers therefore never receive a partially initialized client from this manager.

## Watchdog And Stall Recovery

The watchdog uses these timing constants:

- Probe interval: 15 seconds.
- Maximum acceptable probe gap: 45 seconds.
- Initial and reset stall window: 90 seconds.
- Maximum stall window: 30 minutes.
- Suspended reconnect delay and watchdog grace period: five minutes.

At each probe, the watchdog performs the following checks:

1. Measures how long it has been since the previous watchdog tick.
2. If scheduling was delayed by more than 45 seconds, re-arms its health state and does not judge the connection.
3. If the device is suspended, grants a five-minute grace period.
4. Gets the current client; if none exists, waits for a later probe.
5. Reads inbound and outbound byte counters from `client.statistics()`.
6. Records activity when either counter changes.
7. Measures the idle duration when counters do not change.
8. Replaces the client when idle time reaches the current stall window.

When replacing a stalled client, the watchdog drops its local client reference, calls `connect`, publishes the new client through the watch channel, and resets its byte-counter baseline. A successful replacement widens the next stall window by a factor of three, up to 30 minutes. Sustained healthy traffic resets the window to 90 seconds after at least 90 seconds of healthy activity.

```mermaid
flowchart TD
    Tick["Probe Every 15 Seconds"] --> Gap["Measure Scheduler Gap"]
    Gap --> GapCheck{{"Gap Greater Than 45 Seconds?"}}
    GapCheck -->|"Yes"| Rearm["Re-arm Health State"]
    GapCheck -->|"No"| Suspension["Check Suspension Grace"]
    Rearm --> Tick
    Suspension --> Grace{{"Within Grace Period?"}}
    Grace -->|"Yes"| MarkActive["Record Activity"]
    Grace -->|"No"| Client["Get Current NATS Client"]
    MarkActive --> Tick
    Client --> Available{{"Client Available?"}}
    Available -->|"No"| Tick
    Available -->|"Yes"| Stats["Read Inbound And Outbound Bytes"]
    Stats --> Changed{{"Counters Changed?"}}
    Changed -->|"Yes"| Healthy["Record Activity And Continue"]
    Changed -->|"No"| Idle["Measure Idle Duration"]
    Healthy --> Tick
    Idle --> Stall{{"Idle Reaches Stall Window?"}}
    Stall -->|"No"| Tick
    Stall -->|"Yes"| Replace["Connect And Replace Client"]
    Replace --> Window["Widen Stall Window After Success"]
    Window --> Tick
```

### Why Byte Counters Are Used

The watchdog does not rely only on `connection_state()`. A connection can remain nominally present while its event loop is no longer making progress. Changes in inbound or outbound byte counters provide a simple activity signal. The manager also updates activity during reconnect attempts and grace periods so expected recovery behavior is not confused with a stall.

### Scheduler-Delay Protection

Tokio scheduling can be delayed by process suspension, host load, or other runtime conditions. If a probe observes a gap greater than 45 seconds, the watchdog records activity and resets its healthy period rather than immediately replacing the client. This avoids false positives caused by a delayed watchdog task.

## Reconnect Signaling

There are two distinct notification paths:

1. **Client watch updates:** Every successful `connect` call replaces the optional client in the watch channel. Consumers can obtain the new client directly.
2. **Reconnect broadcasts:** The `Event::Connected` callback sends on the broadcast channel only after the first connection has already occurred. Consumers can use this event to rebuild subscriptions or refresh connection-dependent state.

The manager does not itself resubscribe application subjects. It exposes the signal required for higher-level services to perform that work.

## Error And Suspension Behavior

The module applies conservative failure behavior:

- Initial connection failures are returned to the caller with context.
- Reauthentication failures become `async_nats::AuthError` values.
- Reauthentication timeouts fail after ten seconds.
- Suspended clients skip reauthentication and use a five-minute reconnect delay.
- A missing client produces an explicit initialization error from `get_client`.
- A failed watchdog replacement is logged and retried by a later watchdog cycle.
- A missing access token does not prevent connection setup; the manager logs a warning and continues without the authorization header.

This design lets the client remain resilient to transient network failures while avoiding aggressive retry behavior when the device is known to be suspended.

## Integration Guidance

A client service integrating with the manager should follow this pattern conceptually:

1. Construct the manager with the configured NATS server URL and required service dependencies.
2. Call `connect` before requesting the current client.
3. Start the watchdog once the manager is part of the long-lived client runtime.
4. Use `get_client` for immediate access to the current connection.
5. Use `on_client_replaced` when a service must switch to a new client instance.
6. Use `subscribe_reconnect` when a service must react to reconnect events, such as rebuilding subscriptions.
7. Treat the optional watch value as absent until the first successful connection.

Consumers should not assume that an `Arc<Client>` remains the current client forever. A watchdog replacement can publish a newer client, so long-lived consumers should observe the replacement channel when their subscriptions or state are tied to a particular client instance.

## Operational Considerations

- The NATS endpoint is derived from configuration by appending `/ws/nats`; this module does not expose or validate a separate route configuration.
- The local machine ID header and server-assigned connection name intentionally represent different identifiers.
- The client uses unlimited reconnect attempts, so process-level shutdown must stop the owning runtime or task when appropriate.
- The reconnect channel has bounded capacity. Subscribers should consume notifications promptly and treat a notification as a signal to inspect current state rather than as a durable event log.
- Stall replacement increases the stall window after successful recovery, limiting repeated replacement churn when a host repeatedly exhibits slow or intermittent progress.
- Access tokens are read at header-callback time, allowing reconnects to use the latest persisted token.

## Testing Surface

The source includes a test-only `use_client_for_tests` helper that injects an `async_nats::Client` into the manager’s watch channel. This supports tests that need to exercise consumers or watchdog behavior without performing a complete production connection setup.

The helper is compiled only for tests and is not part of the runtime API. Production code should use `connect` and the public observation methods.

## Related Runtime Responsibilities

The Nats Connection Manager is infrastructure for several client concerns but deliberately keeps their responsibilities separate:

- Message publishing belongs to the Nats Message Publisher.
- Log streaming uses the logging NATS streaming service.
- Execution, remote-access, heartbeat, timezone, and inventory services define their own message payloads and subjects.
- Authentication and token persistence belong to the agent authentication and configuration services.
- Device suspension policy belongs to the deactivation service.

Those services depend on the connection lifecycle without duplicating connection establishment, authentication-header construction, or stall recovery.

## Summary

Nats Connection Manager provides the OpenFrame client’s resilient NATS transport boundary. It creates a WebSocket NATS client with machine identity and bearer authentication, supports local TLS, refreshes authentication when required, exposes client replacement through Tokio channels, and uses activity-based watchdog recovery to replace stalled connections. Suspension-aware backoff and bounded reconnect signaling keep recovery behavior responsive without creating unnecessary gateway or NATS load.
