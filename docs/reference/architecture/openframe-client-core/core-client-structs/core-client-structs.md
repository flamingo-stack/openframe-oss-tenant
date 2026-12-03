# Core Client Structs

The Core Client Structs module defines the top-level Rust client state and the configuration values used to assemble and run the OpenFrame endpoint client. It is implemented in the OpenFrame OSS Library's `openframe-client` crate and consumed here through the `openframe_agent_lib` artifact.

Rather than implementing one isolated feature, this module acts as the composition root for client startup. It owns the client configuration, constructs the HTTP and NATS communication layers, wires registration and authentication, installs command and execution listeners, initializes reporting and update services, and keeps the client process alive.

## Module Scope

The module is provided by `clients/openframe-client/src/lib.rs` in the OpenFrame OSS Library. The source used by this service is available at [the upstream `lib.rs` implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/lib.rs).

The module exposes:

- `ServerConfig`, `ClientConfig`, `MetricsConfig`, and `SecurityConfig`, which describe runtime configuration domains.
- `ClientConfiguration`, which groups those domains and supplies defaults.
- `Client`, which owns the initialized services, listeners, managers, and stores.
- `Client::new`, which performs synchronous construction and health validation.
- `Client::start`, which performs ordered asynchronous startup and then supervises the running process.
- The crate-level `run` entry point, re-exported from the CLI module.

The module belongs to the `openframe-client-core` client subsystem. Its neighboring clients and services provide the behavior that `Client` composes; this module provides the lifecycle boundary and shared ownership graph.

## Architecture Overview

`Client` is an aggregate root. Most fields are concrete services or listener instances, while shared state is passed through `Arc`, `RwLock`, service-specific handles, and synchronization primitives. The construction phase establishes dependencies without starting long-running work. The startup phase then activates those components in an order that respects authentication, connectivity, recovery, and restart constraints.

```mermaid
flowchart LR
    Config["ClientConfiguration"] --> Root["Client"]
    Root --> Storage["Directory and Persistent Stores"]
    Root --> Transport["HTTP and NATS Transport"]
    Root --> Identity["Registration and Authentication"]
    Root --> Commands["Command Listeners"]
    Root --> Execution["Execution Listeners"]
    Root --> Operations["Tool, Package, and Update Managers"]
    Root --> Reports["Heartbeat and Inventory Reports"]
    Root --> Recovery["Result Outbox and Last-Known-Good Recovery"]
```

## Configuration Model

### `ServerConfig`

`ServerConfig` contains server-facing settings:

- `url`: the configured server address.
- `check_interval`: the server or update-check interval in seconds.
- `update_url`: an optional update endpoint.

### `ClientConfig`

`ClientConfig` contains client identity and presentation settings:

- `id`: the client identifier.
- `log_level`: the tracing level used during logging initialization.
- `update_channel`: the selected update channel, such as `stable`.

### `MetricsConfig`

`MetricsConfig` controls metrics collection:

- `enabled`: whether metrics are enabled.
- `collection_interval`: the collection interval in seconds.

### `SecurityConfig`

`SecurityConfig` controls TLS behavior:

- `tls_verify`: whether TLS certificates are verified.
- `certificate_path`: an optional certificate path.

### `ClientConfiguration`

`ClientConfiguration` groups the four configuration sections under `server`, `client`, `metrics`, and `security`. It is wrapped in `Arc<RwLock<_>>` inside `Client`, allowing shared asynchronous reads and coordinated updates.

The default configuration uses the following values:

| Setting | Default |
| --- | --- |
| Server URL | `https://api.openframe.org` |
| Server check interval | `3600` seconds |
| Client identifier | A newly generated UUID |
| Log level | `info` |
| Update channel | `stable` |
| Metrics | Enabled |
| Metrics interval | `60` seconds |
| TLS verification | Enabled |
| Certificate path | Empty |

The server URL in this default value is a configuration fallback. During construction, the active endpoint is derived from the persisted initial configuration service and is used to build the HTTP and WebSocket/NATS URLs.

## `Client` Responsibilities

The `Client` structure holds the complete runtime graph for the endpoint process. Its fields fall into several functional groups.

### Configuration and Platform State

- `config` stores the in-memory `ClientConfiguration`.
- `directory_manager` resolves secured, log, installation, and development directories.
- `initial_configuration_service` reads persisted bootstrap settings.
- `agent_configuration_service` manages persisted registration and authentication data.
- `installed_tools_service` tracks installed tools.

When `OPENFRAME_DEV_MODE` is present, construction uses development directories. Otherwise, it uses the normal installation directories. A directory health check runs before network clients and services are created.

### Communication and Identity

- `registration_processor` coordinates agent registration.
- `auth_processor` coordinates initial authentication.
- `nats_connection_manager` owns the authenticated NATS connection lifecycle.
- `remote_access_message_listener` reacts to remote-access traffic.
- `log_key_service` obtains and manages the log-streaming key.
- `remote_access_mode_service` applies remote-access mode configuration.
- `deactivation_service` handles server-directed pause, stop, restart, or uninstall behavior.

The HTTP clients are built with a machine identifier and configured timeouts. One client serves API operations and another serves downloads. The active server URL comes from persisted initial configuration, while NATS uses the corresponding secure WebSocket URL.

### Command and Execution Handling

The client creates command listeners for:

- Feature flag changes.
- Tool installation, update, and uninstall.
- Client update and uninstall.
- Package adoption and optional package auto-update.
- Restart coordination.

It also creates typed execution listeners for command, script, bootstrap script, software script, and scheduled script messages. All execution listeners share the execution service, NATS publisher, configuration service, result store, and flush notification. This gives different message types a common delivery and persistence path while preserving type-specific handling.

### Tool, Package, and Update Operations

The aggregate owns managers and services for:

- Running, stopping, restarting, and locking tools.
- Processing tool connections.
- Installing and uninstalling tools.
- Updating tool agents.
- Applying package adoption and package updates.
- Updating the OpenFrame client itself.
- Cleaning up interrupted or stale updates.
- Maintaining a last-known-good startup anchor.

Package auto-update and OS update reporting are feature-gated. The feature flag service is loaded from the secured directory before those optional managers are created.

### Reporting and Observability

The client owns publishers and run managers for:

- Machine heartbeat.
- Hostname reports.
- Operating-system information reports.
- Machine timezone reports.
- Package manager reports.
- Optional operating-system update reports.
- Installed tool and tool-agent version reports.
- Log streaming.

Metrics initialization is performed near the end of startup, after the service graph has been created and the primary listeners have been activated.

### Durable Results and Recovery

`ResultStore` is opened from `scheduled_outbox.redb` in the secured directory. If it cannot operate normally, `open_or_degrade` provides the degraded behavior represented by the store API. The outbox is recovered before new execution listeners accept work, and `ResultOutboxRunManager` is started immediately afterward.

This ordering prevents a new execution batch from racing with recovery of results left by an interrupted process.

## Construction Flow

`Client::new` is synchronous from the caller's perspective and returns `anyhow::Result<Self>`. It does not start listeners or background loops. Instead, it validates local prerequisites and builds the dependency graph.

```mermaid
flowchart TD
    Start["Client::new"] --> Defaults["Create default configuration"]
    Defaults --> Directories["Select development or installed directories"]
    Directories --> Health["Run directory health check"]
    Health --> Bootstrap["Load initial and agent configuration"]
    Bootstrap --> Machine["Get or create machine identifier"]
    Machine --> Http["Build API and download HTTP clients"]
    Http --> Identity["Create registration and authentication services"]
    Identity --> Nats["Create NATS connection and publishing services"]
    Nats --> Tools["Create tool, package, and update services"]
    Tools --> Listeners["Create command and execution listeners"]
    Listeners --> Stores["Open result store and recovery dependencies"]
    Stores --> Aggregate["Return initialized Client"]
```

### Construction Stages

1. **Configuration and directories**: A default configuration is placed behind an asynchronous read-write lock. Development mode changes the directory provider before the first health check.
2. **Bootstrap state**: Initial configuration, agent configuration, deactivation, and machine identity services are created.
3. **Transport**: API and download HTTP clients are created with separate timeout constants. Registration, authentication, tool API, and log-key clients reuse the appropriate HTTP client.
4. **Messaging**: The NATS connection manager, TLS provider, NATS publisher, and message publishers are assembled.
5. **Operational services**: Tool lifecycle, package management, update handling, result persistence, reporting, and self-healing services are constructed.
6. **Listeners**: Command and execution listeners are built with shared command context, restart gates, result storage, and notification handles.
7. **Aggregate assembly**: All components are stored in `Client`, but no long-running process is started until `start` is called.

Errors during required initialization are enriched with context such as failed directory, configuration, tool, update, or result-store initialization. This makes construction failures actionable without leaving a partially started client.

## Startup Flow

`Client::start` is asynchronous and is responsible for activating the assembled graph. Startup is intentionally ordered rather than parallel because several components require credentials, NATS connectivity, or recovered state.

```mermaid
sequenceDiagram
    participant Process
    participant Client
    participant Auth
    participant NATS
    participant Recovery
    participant Listeners

    Process->>Client: start()
    Client->>Client: Start deactivation supervisor
    Client->>Client: Reconcile version and record boot state
    Client->>Client: Initialize log streaming
    Client->>Client: Process registration
    Client->>Auth: Process initial authentication
    Auth-->>Client: Agent token available
    Client->>Client: Start token refresh and remote-access mode
    Client->>NATS: Connect and start watchdog
    NATS-->>Client: Connection ready
    Client->>Recovery: Recover result outbox
    Recovery-->>Client: Recovery complete or degraded
    Client->>Listeners: Start command and execution listeners
    Listeners-->>Client: Listeners active
    Client->>Client: Start reports, managers, metrics, and self-healing
    Client->>Process: Keep running until externally stopped
```

### Startup Ordering

1. **Deactivation first**: The deactivation supervisor starts before authentication so server-directed stop or uninstall commands can be drained even if authentication blocks.
2. **Platform and boot state**: Platform failure actions are restored where supported. Client version state, boot markers, last-known-good state, and boot-attempt records are updated.
3. **Log streaming**: Log streaming is initialized before registration and authentication because its construction depends on persisted configuration and installed-tool state.
4. **Registration and authentication**: The client registers if needed, authenticates, and only then starts the log-key service and token refresh manager.
5. **NATS connectivity**: The client connects to NATS, starts the connection watchdog, and publishes running-version and installed-version information.
6. **Pending updates**: A pending update from a previous run is handled after NATS is available. Failure is logged, but does not block the rest of client startup.
7. **Command listeners**: Feature flags, package operations, tool operations, and client lifecycle handlers are started.
8. **Periodic work**: Heartbeat, timezone, package reporting, optional OS update reporting, and package runners are started.
9. **Result recovery**: Interrupted scheduled results are recovered before the outbox flusher and execution listeners start.
10. **Execution listeners**: The five typed execution listeners begin accepting work.
11. **Tool and health services**: Tool running, mesh self-healing, tool connection processing, logging, metrics, and periodic health checks are activated.
12. **Supervision**: The method enters a one-second sleep loop and keeps the process alive. Service-manager restart handling is delegated to a detached process when the restart gate is triggered.

## Data and Control Flow

The normal runtime path combines server messages, local services, and durable result handling.

```mermaid
flowchart LR
    Server["OpenFrame Server"] --> Http["HTTP API Clients"]
    Server --> Nats["NATS Connection"]
    Http --> Identity["Registration and Authentication"]
    Nats --> Publisher["NATS Message Publisher"]
    Nats --> Incoming["Command and Execution Listeners"]
    Incoming --> Services["Tool, Package, Update, and Execution Services"]
    Services --> Store["Result Store"]
    Store --> Outbox["Result Outbox Manager"]
    Outbox --> Publisher
    Publisher --> Server
    Services --> Reports["Heartbeat and Inventory Publishers"]
    Reports --> Publisher
```

### Shared Runtime Invariants

- Network-dependent services use the machine identifier and persisted configuration selected during construction.
- Authentication precedes NATS connection and token-dependent log-key startup.
- Execution results can be journaled locally and flushed after connectivity is available.
- Restart requests are gated by running tools, scripts, package upgrades, and pending client updates.
- Feature flags determine whether package auto-update and OS update reporting managers are present.
- A failure in non-critical startup work is generally logged and allowed to continue, while required construction or connection failures return an error.

## Platform-Specific Behavior

The core aggregate is cross-platform, but some fields and startup actions are conditionally compiled:

- macOS and Windows create a `ChatChannelService` for local chat-channel behavior.
- Platform service failure actions are restored during startup.
- The executor module is available on Unix and Windows.
- Directory, service-manager, detached-process, TLS, and tool-launch behavior is delegated to platform modules rather than embedded in the configuration structs.

This keeps `Client` as the common lifecycle coordinator while platform modules supply operating-system details.

## Failure Handling and Recovery

Construction uses `Result` and contextual errors for required dependencies. Startup uses two patterns:

- **Fail-fast startup**: registration, authentication, NATS connection, log-stream initialization, and listener startup return errors when they cannot be initialized.
- **Log-and-continue startup**: version reconciliation, boot markers, pending update handling, result recovery, and version publication log failures and continue where the client can remain useful.

The restart gate prevents disruptive restarts while work is active. If a restart is requested, `start` launches the installed service through a detached process, waits for a bounded handoff period, and exits with the configured self-restart exit code so the service manager can complete the restart.

## Extension and Maintenance Guidance

When changing this module:

1. Add new shared configuration to the appropriate configuration struct rather than embedding ad hoc values in services.
2. Construct dependencies in `Client::new`, but start background work only in `Client::start`.
3. Preserve authentication and NATS ordering for components that require tokens or subscriptions.
4. Preserve result-store recovery before execution listeners become active.
5. Consider restart safety when adding long-running work, package operations, or update behavior.
6. Use the existing `Arc`, `RwLock`, notification, latch, and service-handle patterns for shared state.
7. Keep platform-specific fields and startup logic behind the existing conditional compilation boundaries.
8. Add contextual errors for new required construction steps and log-and-continue handling for optional startup tasks.

## Component Summary

| Component | Role in Core Client Structs |
| --- | --- |
| `ClientConfiguration` | Aggregates server, client, metrics, and security settings. |
| `Client` | Owns the complete endpoint runtime graph. |
| `Client::new` | Validates local state and constructs all required services and listeners. |
| `Client::start` | Activates the graph in dependency-safe order and supervises the process. |
| `ServerConfig` | Stores server endpoint and update-check settings. |
| `ClientConfig` | Stores client identity, logging, and update-channel settings. |
| `MetricsConfig` | Controls metrics enablement and collection frequency. |
| `SecurityConfig` | Controls TLS verification and certificate configuration. |
| `PackageUpdate` | Groups optional package-update command listening and execution. |
| `PackageAdopt` | Groups package-adoption command listening and execution. |

## Source and Ownership

The implementation documented here belongs to the `openframe_agent_lib` artifact from the OpenFrame OSS Library. OpenFrame OSS Tenant consumes that client library at the dependency version recorded by the repository's build configuration. The source link above is the authoritative implementation reference for the structs, constructor, startup sequence, and conditional compilation behavior described in this document.
