# Services Nats Connection Manager

The Services Nats Connection Manager module owns the OpenFrame client’s long-lived connection to the NATS server. It creates and publishes an `async_nats::Client`, supplies authentication and machine identity to the WebSocket transport, reacts to token refresh and reconnect events, and replaces a client when its event loop appears stalled.

The implementation is provided by the OpenFrame OSS Library and runs as part of the `openframe-client` service in OpenFrame OSS Tenant. The tenant consumes the `openframe_agent_lib` Cargo artifact from the OpenFrame OSS Library at version `v0.0.5`; the source implementation is [`nats_connection_manager.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/nats_connection_manager.rs).

## Purpose and Responsibilities

The Services Nats Connection Manager provides a single coordination point for NATS connectivity:

- Builds a WebSocket NATS connection at `{nats_server_url}/ws/nats`.
- Assigns the server-visible NATS connection name from the configured machine ID.
- Sends the locally managed machine ID as a custom `MACHINE_ID_HEADER` header.
- Adds a bearer access token to the WebSocket handshake when one is available.
- Reauthenticates through `AgentAuthService` when `async_nats` requests a refreshed authorization URL.
- Applies development-only TLS configuration for local mode.
- Exposes the current client through a watch channel so dependent services can observe replacement.
- Broadcasts reconnect notifications after the first successful connection.
- Monitors traffic and replaces a stalled client with a newly connected client.
- Reduces reconnect pressure while the device is suspended or deactivated.

The module does not publish application messages itself. Message-specific behavior belongs to consumers such as the NATS message publisher, log streaming, command listeners, and heartbeat or report publishers.

## Position in the Client

The manager is a shared infrastructure service beneath the client’s higher-level services. Those services obtain the current `async_nats::Client` from `get_client()` or subscribe to replacement and reconnect signals. Configuration, authentication, deactivation state, TLS setup, and machine identity are injected when the manager is constructed.

```mermaid
flowchart LR
    Config["Agent Configuration Service"] --> Manager["Services Nats Connection Manager"]
    Auth["Agent Auth Service"] --> Manager
    TLS["Local TLS Config Provider"] --> Manager
    Initial["Initial Configuration Service"] --> Manager
    Deactivation["Deactivation Service"] --> Manager
    Machine["Machine ID Service"] --> Manager
    Manager --> NATS["NATS Server over WebSocket"]
    Manager --> Publisher["NATS Message Publisher"]
    Manager --> Listeners["Command and Remote Access Listeners"]
    Manager --> Logging["NATS Log Streaming"]
    Manager --> Reports["Heartbeat and Report Publishers"]
```

## Architecture Overview

`NatsConnectionManager` is cheaply cloneable because its mutable connection state is held behind shared synchronization primitives:

- `watch::Sender<Option<Arc<Client>>>` stores the current client and notifies replacement observers.
- `broadcast::Sender<()>` emits reconnect events to any number of subscribers.
- `Arc<Mutex<Instant>>` records the most recent observed activity for watchdog decisions.
- The injected services provide credentials, TLS settings, suspension state, and machine identity without making the manager responsible for persistence.

```mermaid
classDiagram
    class NatsConnectionManager {
        +new(serverUrl, config, initialConfig, auth, tls, deactivation, machineId)
        +connect() Result
        +get_client() Result~Arc_Client~
        +subscribe_reconnect() Receiver
        +on_client_replaced() Receiver
        +start_connection_watchdog()
    }
    class AgentConfigurationService {
        +get_machine_id()
        +get_access_token()
    }
    class AgentAuthService {
        +reauthenticate()
    }
    class LocalTlsConfigProvider {
        +create_tls_config()
    }
    class DeactivationService {
        +is_suspended()
    }
    class Client {
        +statistics()
        +connection_state()
    }
    NatsConnectionManager --> AgentConfigurationService : reads identity and token
    NatsConnectionManager --> AgentAuthService : refreshes authorization
    NatsConnectionManager --> LocalTlsConfigProvider : local mode only
    NatsConnectionManager --> DeactivationService : controls backoff and grace
    NatsConnectionManager --> Client : stores current connection
```

## Construction and Shared State

### `new`

`new` receives the NATS server URL and all service dependencies. It initializes:

- An empty current-client watch channel.
- A reconnect broadcast channel with capacity 16.
- The activity timestamp to the construction time.
- The fixed NATS device credentials: username `machine` and an empty password.

The empty client state is intentional. Calling `get_client()` before `connect()` returns an error explaining that the client must be initialized first.

### Connection Observers

`on_client_replaced()` returns a `watch::Receiver<Option<Arc<Client>>>`. A receiver first observes the initial `None` value and subsequently observes each client installed by `connect()`. Consumers that retain a receiver can react when the watchdog replaces a connection.

`subscribe_reconnect()` returns a broadcast receiver. The manager emits one event when a connection becomes `Connected` after a previous connection has already been established. The first successful connection does not emit a reconnect event.

A broadcast receiver that falls behind the channel capacity can miss a notification. The current client watch channel is the authoritative mechanism for observing the actual client value.

## Connection Establishment

The `connect()` method performs the following sequence:

1. Reads the server-assigned machine ID from `AgentConfigurationService`.
2. Reads the local machine ID from `MachineIdService`.
3. Builds the WebSocket endpoint by appending `/ws/nats` to the configured server URL.
4. Creates `async_nats::ConnectOptions` with the device username, empty password, unlimited reconnects, and retry on initial connection.
5. Registers reconnect delay, connection event, reauthentication, and WebSocket header callbacks.
6. Adds development TLS configuration only when `InitialConfigurationService::is_local_mode()` is true.
7. Connects asynchronously.
8. Publishes the resulting client through the watch channel and records activity.

```mermaid
sequenceDiagram
    participant Caller as Client Startup
    participant Manager as NATS Connection Manager
    participant Config as Agent Configuration Service
    participant Machine as Machine ID Service
    participant Auth as Agent Auth Service
    participant NATS as NATS Server

    Caller->>Manager: connect()
    Manager->>Config: get_machine_id()
    Config-->>Manager: server-assigned machine ID
    Manager->>Machine: get()
    Machine-->>Manager: local machine ID
    Manager->>Config: get_access_token() during handshake
    Config-->>Manager: bearer token or no token
    Manager->>NATS: Connect to /ws/nats with identity and headers
    alt Token renewal requested
        NATS->>Manager: auth URL callback
        Manager->>Auth: reauthenticate()
        Auth-->>Manager: refreshed credentials
        Manager-->>NATS: connection URL
    end
    NATS-->>Manager: Connected
    Manager-->>Caller: connection established
    Manager->>Manager: publish client and record activity
```

### Identity and Authentication

The manager deliberately uses two machine identifiers for different purposes:

- The configured machine ID is passed to `ConnectOptions::name`, allowing the NATS server to name the connection.
- The local machine ID is sent using `MACHINE_ID_HEADER` in the WebSocket handshake.

The WebSocket header callback reads the current access token. A non-empty token is encoded as `Authorization: Bearer {token}`. If no usable token exists, the callback returns an empty header map rather than failing the callback; this allows the server to return an authentication response that can trigger the reauthentication path.

The reauthentication callback is bounded by a 10-second timeout. It refuses to reauthenticate while the device is suspended, preventing repeated gateway requests during suspension. Authentication failures and timeouts are converted to `async_nats::AuthError` values so the NATS reconnect machinery can handle them.

### TLS Behavior

Production-style configuration uses the normal `async_nats` TLS behavior. In local mode, `LocalTlsConfigProvider::create_tls_config()` supplies an explicit client TLS configuration. Failure to create that configuration stops connection setup with contextual error information.

## Reconnect and Suspension Policy

The connection options enable retry on initial connection and unlimited reconnect attempts. Ordinary reconnect attempts use a five-second delay and log the attempt number and server URL.

When `DeactivationService::is_suspended()` is true, the reconnect callback returns a five-minute delay instead. The callback cannot stop the internal NATS reconnect loop, so this delay is the module’s pressure-reduction mechanism. The watchdog also grants a suspension grace period of the same duration and does not judge the connection during that period.

```mermaid
flowchart TD
    Start["Reconnect attempt"] --> Suspended{{"Device suspended?"}}
    Suspended -->|"Yes"| Slow["Wait five minutes"]
    Suspended -->|"No"| Fast["Wait five seconds"]
    Slow --> Retry["Retry NATS connection"]
    Fast --> Retry
    Retry --> Connected{{"Connected event"}}
    Connected -->|"Initial connection"| Ready["Publish client"]
    Connected -->|"Later connection"| Notify["Broadcast reconnect"]
    Notify --> Ready
```

## Connection Watchdog

`start_connection_watchdog()` launches a Tokio task that probes every 15 seconds. It is designed to detect an event loop that remains nominally connected but stops making progress.

### Activity Detection

The watchdog compares the client’s cumulative inbound and outbound byte counters with the values from the previous probe. Any change counts as activity and updates the shared activity timestamp. The watchdog also updates that timestamp when it is intentionally ignoring a long scheduling gap or suspension grace period.

A probe gap greater than 45 seconds is treated as a scheduling problem rather than a connector failure. The watchdog re-arms its health window and does not replace the client based on that probe.

### Stall Detection and Replacement

The initial stall window is 90 seconds. When the byte counters remain unchanged and the recorded idle duration reaches that window, the watchdog:

1. Logs the idle duration, connection state, and replacement count.
2. Drops its reference to the current client.
3. Records activity to avoid immediately retriggering on the old timestamp.
4. Calls `connect()` to create and publish a replacement client.
5. Resets the observed byte counters.
6. Widens the stall window by a factor of three after a successful replacement, capped at 30 minutes.

After at least 90 seconds of healthy activity, the stall window returns to 90 seconds. This adaptive behavior prevents repeated replacement storms when an external condition causes several consecutive stalled clients.

```mermaid
stateDiagram-v2
    [*] --> Monitoring
    Monitoring --> Monitoring: Byte counters change
    Monitoring --> Grace: Suspension or scheduler gap
    Grace --> Monitoring: Grace period ends
    Monitoring --> Suspect: No byte activity reaches stall window
    Suspect --> Monitoring: Activity resumes
    Suspect --> Replacing: Client considered stalled
    Replacing --> Monitoring: connect succeeds, window widens
    Replacing --> Monitoring: connect fails, retry on next probe
```

## Public API

| Component | Role |
|---|---|
| `NatsConnectionManager` | Shared owner of connection configuration, client state, reconnect signals, and watchdog state. |
| `new` | Constructs an unconnected manager with injected client services. |
| `connect` | Establishes or replaces the NATS connection and publishes the resulting client. |
| `get_client` | Returns the current client or an initialization error. |
| `on_client_replaced` | Subscribes to the watch channel carrying the current optional client. |
| `subscribe_reconnect` | Subscribes to reconnect notifications after the initial connection. |
| `start_connection_watchdog` | Starts the background stalled-connection monitor. |

The helper functions `nats_auth_headers`, `reauthenticate_for_nats`, `widen_stall_window`, `note_activity`, and `since_activity` implement internal policy and are not part of the public service interface.

## Operational Flow

A normal client lifecycle is:

1. Construct the manager during client startup.
2. Start the connection watchdog once for the manager instance.
3. Call `connect()` and wait for successful initialization.
4. Pass `get_client()` results to message publishers and listeners, or subscribe to client replacement events for long-lived consumers.
5. Allow `async_nats` to handle ordinary reconnects.
6. Let the event callback notify reconnect-aware services after later successful connections.
7. Let the watchdog replace a connection only when traffic remains idle beyond the adaptive stall window.

The manager does not itself shut down the watchdog. Its task runs for the lifetime of the Tokio runtime, so application shutdown must be coordinated by the surrounding client runtime.

## Failure Handling and Diagnostics

Important log and error conditions include:

- `Failed to connect to NATS server`: initial or replacement connection construction failed.
- `NATS reconnect attempt`: the internal client is retrying after a disconnect.
- `No usable access token; connecting to NATS without it`: the handshake has no non-empty bearer token.
- `Reauthentication failed` or `Reauthentication timed out`: token renewal could not complete.
- `NATS event loop stalled; replacing the client`: the watchdog found no observed traffic for the current stall window.
- `Failed to replace stalled NATS client`: the watchdog’s replacement attempt failed; the next probe can try again.

For troubleshooting, verify the resolved NATS server URL, WebSocket reachability at `/ws/nats`, local-versus-production TLS mode, access-token availability, machine identity persistence, and the deactivation state. A lack of byte-counter changes is not by itself proof of a network outage because a healthy but idle connection can be replaced only after the configured stall window.

## Design Constraints

- The manager uses a WebSocket transport rather than a raw NATS TCP endpoint.
- Reconnects are intentionally unlimited, with delay policy controlled by `async_nats` callbacks.
- Authentication is performed at handshake time and can be refreshed asynchronously.
- Suspension suppresses reauthentication and slows retries to avoid gateway and connection storms.
- Client replacement is observable, but application consumers must reacquire the client after replacement rather than assuming an `Arc<Client>` remains current.
- The implementation is a library-provided runtime component. OpenFrame OSS Tenant supplies and deploys the client service, while connection behavior and the Rust service implementation come from the OpenFrame OSS Library.
