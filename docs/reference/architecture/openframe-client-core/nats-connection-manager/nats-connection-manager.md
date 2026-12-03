# Nats Connection Manager

The Nats Connection Manager is the OpenFrame client service responsible for establishing, publishing, observing, and replacing the client’s asynchronous NATS connection. It is implemented in the OpenFrame OSS Library and executed by this repository’s `openframe-client` application through the `openframe_agent_lib` artifact.

The manager centralizes connection concerns that would otherwise be scattered across publishers, listeners, and run managers:

- Builds the WebSocket NATS endpoint from the configured server URL.
- Supplies the machine identity, local machine identifier, and access-token headers.
- Reauthenticates when NATS requests a refreshed authentication URL.
- Applies development-only TLS configuration.
- Exposes the current client through a watch channel.
- Notifies subscribers after an established connection is replaced or reconnected.
- Detects an event-loop stall and replaces the client without requiring a process restart.
- Slows reconnect activity while the agent is suspended or deactivated.

## Implementation Source

The implementation belongs to the OpenFrame OSS Library rather than this repository. The pinned library dependency is `openframe_agent_lib` version `v0.0.5`, as recorded in the repository ecosystem metadata. The source file used by this service is [nats_connection_manager.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/nats_connection_manager.rs).

## Role In The Client Runtime

The Nats Connection Manager is an infrastructure service at the center of the client’s NATS-based control plane. Services such as message publishers, command listeners, execution handlers, heartbeat publishers, and log streaming components can obtain the active `async_nats::Client` or subscribe to lifecycle notifications without owning connection creation and recovery themselves.

The manager does not define application message payloads or subjects. Those responsibilities remain with the client models and higher-level services that use the connection. Its responsibility is connection lifecycle and transport health.

```mermaid
flowchart LR
    Config["Agent Configuration"] --> Manager["Nats Connection Manager"]
    Auth["Agent Auth Service"] --> Manager
    TLS["Local TLS Config Provider"] --> Manager
    Deactivation["Deactivation Service"] --> Manager
    Machine["Machine ID Service"] --> Manager
    Manager --> NATS["NATS WebSocket Endpoint"]
    Manager --> Current["Current Client Watch"]
    Manager --> Reconnect["Reconnect Broadcast"]
    Current --> Publishers["Publishers and Listeners"]
    Reconnect --> Publishers
```

## Responsibilities And State

`NatsConnectionManager` is clonable and internally shares its state through `Arc`. Its principal state is:

| State | Purpose |
| --- | --- |
| `client` | A Tokio watch sender containing `None` before initialization or an `Arc<Client>` after connection. Replacing the value makes the new client observable to watch subscribers. |
| `last_activity` | A mutex-protected timestamp used by the watchdog to distinguish a responsive connection from a stalled event loop. |
| `reconnect_tx` | A Tokio broadcast sender used to notify subscribers after a connection has already been established and a later `Connected` event occurs. |
| `nats_server_url` | The configured base server URL. The manager appends `/ws/nats` to create the WebSocket endpoint. |
| `config_service` | Supplies the server-assigned machine identity and access token. |
| `tls_config_provider` | Creates the TLS client configuration used in local mode. |
| `initial_configuration_service` | Determines whether local-mode TLS behavior should be enabled. |
| `auth_service` | Performs reauthentication when the NATS authentication callback is invoked. |
| `deactivation` | Indicates whether the client is suspended and therefore should avoid aggressive reconnect or reauthentication activity. |
| `machine_id_service` | Supplies the local machine identifier sent as a custom WebSocket header. |

The manager uses two notification mechanisms with different semantics:

- `on_client_replaced` returns a watch receiver for the current client value. Consumers can observe the actual `Arc<Client>` replacement.
- `subscribe_reconnect` returns a broadcast receiver for reconnect events. The event carries no payload and is intended as a lifecycle signal after the initial connection.

## Construction And Notification APIs

### `new`

`new` receives the configured NATS server URL and the services needed for configuration, authentication, TLS, deactivation, and machine identity. It initializes:

- An empty client watch channel.
- A reconnect broadcast channel with capacity 16.
- An activity timestamp set to the construction time.

The constructor does not connect to NATS. Callers must invoke `connect` explicitly and may then start the watchdog with `start_connection_watchdog`.

### `on_client_replaced`

This method returns a `watch::Receiver<Option<Arc<Client>>>`. The receiver initially contains `None`. Once `connect` succeeds, the manager publishes an `Arc<Client>`. Every subsequent successful replacement publishes another client value.

This channel is appropriate for components that need to retain or refresh a reference to the active NATS client.

### `subscribe_reconnect`

This method creates a new broadcast receiver. The broadcast signal is emitted only when an `Event::Connected` event arrives after the first successful connection event. The first connection is intentionally not reported as a reconnect.

Consumers should treat the signal as a prompt to refresh connection-dependent state, resubscribe, or restart work that depends on a recovered NATS transport. The signal can be missed if a receiver is not active or falls behind the broadcast buffer, so it should not be treated as durable state.

### `get_client`

`get_client` reads the latest value from the watch channel and clones the `Arc<Client>`. Before `connect` succeeds, it returns an error with the message that the NATS client is not initialized and that `connect` must be called first.

The method returns the client handle rather than waiting for a connection. Callers that need to wait for a replacement should use the watch receiver returned by `on_client_replaced`.

## Connection Establishment

The `connect` method performs the complete connection setup and stores the resulting client only after `async_nats` successfully connects.

```mermaid
flowchart TD
    Start["connect"] --> Identity["Read Machine Identity"]
    Identity --> Endpoint["Build /ws/nats Endpoint"]
    Endpoint --> Options["Build NATS Connect Options"]
    Options --> Headers["Add Machine ID and Bearer Headers"]
    Headers --> Auth["Configure Reauthentication Callback"]
    Auth --> Mode{"Local Mode?"}
    Mode -->|"Yes"| LocalTLS["Create Development TLS Config"]
    Mode -->|"No"| Connect["Connect With async-nats"]
    LocalTLS --> Connect
    Connect --> Replace["Publish Arc<Client>"]
    Replace --> Activity["Record Activity"]
    Activity --> Done["Return Success"]
```

### Endpoint And Identity

The configured base URL is extended with `/ws/nats`. The manager uses two machine identifiers for separate purposes:

- The configured machine ID is passed to `async_nats::ConnectOptions::name`, naming the NATS connection.
- The local machine ID is sent in the `MACHINE_ID_HEADER` WebSocket header.

The NATS connection also uses the fixed device credentials `machine` and an empty password. The access token is supplied separately through the WebSocket `Authorization` header when a usable token is available.

### Reconnect Policy

The connection options enable initial connection retry and unlimited reconnect attempts. Normal reconnect attempts use a five-second delay. Each attempt updates the activity timestamp and emits a warning containing the attempt number and server URL.

When the deactivation service reports suspension, the reconnect callback returns a five-minute delay instead. This limits repeated gateway traffic during a period when reconnecting is not expected to succeed. The watchdog also observes the same suspended state and grants a matching grace period.

### Access-Token Headers

The WebSocket header callback asks `AgentConfigurationService` for the current access token. If the token is non-empty and can be represented as a valid header value, it is sent as:

```text
Authorization: Bearer <access-token>
```

If no usable token is available, the callback returns an empty header map and logs a warning. It does not fail the callback, allowing the server to decide whether an unauthenticated connection is acceptable.

### Reauthentication

The NATS authentication callback invokes the agent authentication service when NATS requests reauthentication. The callback has three important safeguards:

1. If the client is suspended, it returns an authentication error immediately and avoids contacting the gateway.
2. Otherwise, it waits up to 10 seconds for `AgentAuthService::reauthenticate`.
3. It converts authentication failures and timeouts into `async_nats::AuthError` values suitable for the NATS callback.

A successful reauthentication returns the same NATS connection URL, allowing the connection process to continue with refreshed credentials.

### Local-Mode TLS

The manager adds a TLS client configuration only when `InitialConfigurationService::is_local_mode` returns true. The configuration is created by `LocalTlsConfigProvider`. Failure to create the development TLS configuration is returned with contextual error information.

In non-local mode, no manager-created TLS configuration is added; the standard connection configuration is used.

### Client Publication

After `async_nats::ConnectOptions::connect` succeeds, the client is wrapped in `Arc` and published through the watch sender. The activity timestamp is then refreshed. If connection setup fails, the existing watch value is not replaced by a new client.

## Connection Events And Reconnect Signals

The event callback logs every NATS event. An internal `AtomicBool` tracks whether a `Connected` event has already been observed for this connection attempt. When a later `Connected` event arrives, the manager sends one unit value through the reconnect broadcast channel.

```mermaid
sequenceDiagram
    participant Manager as Nats Connection Manager
    participant Nats as async-nats
    participant Consumer as Connection Consumer
    Manager->>Nats: Connect to WebSocket endpoint
    Nats-->>Manager: Connected event
    Manager->>Manager: Mark initial connection observed
    Manager-->>Consumer: Publish current client through watch
    Nats-->>Manager: Later Connected event
    Manager->>Manager: Recognize reconnect
    Manager-->>Consumer: Broadcast reconnect signal
```

The initial successful `connect` also publishes the client directly. The broadcast channel is therefore reserved for later connection events rather than initial readiness.

## Connection Watchdog

`start_connection_watchdog` launches a detached Tokio task. It does not block the caller and does not return a join handle. The task probes every 15 seconds using a delayed missed-tick policy.

The watchdog uses NATS byte counters and activity timestamps rather than only the nominal connection state. This is important because a client can appear connected while its event loop is no longer processing traffic.

```mermaid
flowchart TD
    Tick["Wait 15 Seconds"] --> Schedule{"Probe Gap Above 45 Seconds?"}
    Schedule -->|"Yes"| Rearm["Re-arm and Refresh Activity"]
    Rearm --> Tick
    Schedule -->|"No"| Suspended{"Suspended or Within Grace Period?"}
    Suspended -->|"Yes"| Grace["Refresh Activity and Skip Check"]
    Grace --> Tick
    Suspended -->|"No"| Client["Read Current Client"]
    Client -->|"Unavailable"| Tick
    Client -->|"Available"| Stats["Read Inbound and Outbound Bytes"]
    Stats --> Active{"Counters Changed?"}
    Active -->|"Yes"| Healthy["Refresh Activity and Reset Healthy State"]
    Healthy --> Tick
    Active -->|"No"| Idle["Measure Idle Duration"]
    Idle --> Window{"Idle Exceeds Stall Window?"}
    Window -->|"No"| Tick
    Window -->|"Yes"| Replace["Drop Client and Call connect"]
    Replace --> Result{"Replacement Succeeded?"}
    Result -->|"Yes"| Widen["Widen Stall Window"]
    Result -->|"No"| Log["Log Replacement Failure"]
    Widen --> Tick
    Log --> Tick
```

### Probe Scheduling Protection

If a probe is delayed by more than 45 seconds, the watchdog assumes the task itself was not scheduled reliably. It refreshes activity, resets the healthy-period marker, and continues without judging the connection. This prevents a scheduler pause from being misclassified as a NATS stall.

### Suspension Grace Period

When the deactivation service reports suspension, the watchdog sets a grace deadline five minutes into the future. While the deadline is active, it refreshes activity and skips stall detection. This complements the reconnect callback’s five-minute delay and prevents a suspended client from being replaced repeatedly.

### Activity Detection

The watchdog obtains the current client and reads its inbound and outbound byte counters using relaxed atomic loads. A change in either counter counts as activity and refreshes `last_activity`.

Reconnect callbacks and successful connection establishment also refresh this timestamp. Consequently, connection attempts themselves prevent an immediate false-positive stall decision while the transport is recovering.

### Stall Replacement

The initial stall window is 90 seconds. If the byte counters remain unchanged and the activity timestamp is older than the current window, the watchdog:

1. Logs the idle duration, connection state, and replacement count.
2. Drops its client reference.
3. Refreshes the activity timestamp.
4. Calls `connect` to create and publish a replacement client.
5. Resets the observed byte counters.

A successful replacement widens the next stall window by multiplying it by three, up to a maximum of 30 minutes. If the connection remains healthy for at least 90 seconds, the window returns to the minimum. This adaptive behavior reduces repeated replacement attempts when a remote or local condition causes prolonged inactivity.

## Timing Constants

| Constant | Value | Meaning |
| --- | ---: | --- |
| `SUSPENDED_RECONNECT_DELAY` | 5 minutes | Delay between reconnect attempts while suspended and watchdog grace duration. |
| `PROBE_INTERVAL` | 15 seconds | Watchdog probe interval. |
| `MAX_PROBE_GAP` | 45 seconds | Scheduling gap above which the watchdog re-arms without judging the client. |
| `MIN_STALL_WINDOW` | 90 seconds | Initial and healthy-reset stall threshold. |
| `MAX_STALL_WINDOW` | 30 minutes | Upper bound for adaptive stall detection. |
| Ping interval | 10 seconds | NATS protocol ping interval configured in `ConnectOptions`. |
| Reauthentication timeout | 10 seconds | Maximum wait for an auth refresh operation. |
| Reconnect broadcast capacity | 16 events | Number of reconnect notifications buffered for subscribers. |

## Failure And Recovery Behavior

| Condition | Manager behavior |
| --- | --- |
| `connect` called before configuration is available | Returns the configuration error and does not publish a client. |
| NATS initial connection fails | Returns a contextual connection error; configured initial retry behavior remains available to `async-nats`. |
| Access token is missing or malformed | Logs a warning and attempts the WebSocket handshake without an authorization header. |
| Reauthentication requested while suspended | Returns an authentication error without calling the gateway. |
| Reauthentication fails | Converts the service error to `async_nats::AuthError`. |
| Reauthentication exceeds 10 seconds | Returns a timeout `AuthError`. |
| Local TLS configuration cannot be created | Returns a contextual TLS configuration error. |
| Current client has not been initialized | `get_client` returns an initialization error. |
| Watchdog detects a stalled event loop | Drops the observed client and attempts to replace it with `connect`. |
| Watchdog replacement fails | Logs the failure and continues probing on the next interval. |
| Watchdog task is delayed for more than 45 seconds | Refreshes its baseline and avoids declaring a stall. |

## Integration Guidance

Components using this service should follow these boundaries:

- Use `connect` for initial connection setup and explicit replacement; do not construct a second NATS client independently.
- Use `get_client` when an operation needs the current client immediately and can handle the not-initialized error.
- Use `on_client_replaced` when a long-running component must observe the current client value.
- Use `subscribe_reconnect` when a component needs a lightweight signal to refresh subscriptions or transport-dependent state after reconnect.
- Treat reconnect notifications as ephemeral signals, not as proof that a particular subscription or application workflow has completed.
- Start the watchdog once for the manager’s lifetime. The method spawns a task and is not itself a one-shot connection check.
- Avoid treating an unchanged byte count as proof that the server is unavailable. The manager deliberately waits through the adaptive stall window and suspension grace period before replacement.

## Operational Observability

The service emits structured tracing events for the major lifecycle transitions:

- Initial connection attempts include the configured server URL.
- Reconnect attempts include the attempt number and server URL.
- NATS events are logged as they arrive.
- Missing access tokens produce a warning.
- Reauthentication start, success, failure, and timeout are logged.
- Watchdog scheduling gaps are reported separately from connection stalls.
- Stall replacements include idle time, connection state, and cumulative replacement count.
- Successful and failed client replacements are logged independently.

These events help distinguish authentication failures, intentional suspension, scheduler starvation, transport inactivity, and ordinary reconnect behavior.

## Design Considerations

### Shared Client Ownership

The manager stores clients as `Arc<Client>` so multiple publishers and listeners can use the same underlying connection without taking ownership of the manager itself. The watch channel also makes replacement atomic from the perspective of observers: consumers receive either the previous client or the newly published client value.

### Separation Of Initial Connection And Reconnect

The initial connection is represented by the client watch value. Reconnects are represented by a broadcast event. Keeping these channels separate prevents every initial consumer from being mistaken for a recovery action while still allowing existing consumers to react when the transport is replaced.

### Conservative Stall Detection

The watchdog combines byte-counter changes, callback activity, suspension state, and scheduler-gap detection. This avoids replacing a healthy but idle connection, replacing a suspended client too aggressively, or blaming NATS for a Tokio scheduling pause.

### Known Implementation Boundary

The source contains a noted future area for token fallback and connection retry behavior. Current behavior relies on the configured `async-nats` retry settings, the access-token header callback, and the reauthentication callback described above.

## Related Runtime Concepts

The Nats Connection Manager participates in the broader OpenFrame client runtime through the following concepts:

- Agent configuration supplies server, machine, and token information.
- Agent authentication refreshes credentials when the NATS server requests reauthentication.
- Deactivation state controls reconnect backoff and watchdog grace behavior.
- Local TLS configuration supports development-mode connections.
- Higher-level publishers and listeners consume the current client and reconnect lifecycle signals.
- NATS message models and service-specific publishers define the subjects and payloads carried over this transport.

This module therefore acts as the transport lifecycle boundary: it owns connection health and replacement, while the surrounding client services own the meaning of messages sent over NATS.
