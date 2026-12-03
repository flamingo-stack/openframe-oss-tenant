# Core Client Structs

## Overview

The Core Client Structs module is the composition root for the OpenFrame desktop and endpoint client. It defines the client-level configuration records, assembles the client’s long-lived services, and controls the order in which registration, authentication, messaging, reporting, command handling, updates, and tool management become active.

The implementation is provided by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. The source is [`clients/openframe-client/src/lib.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/lib.rs). In this tenant, the library dependency is consumed at version `7.0.11`.

Although the module is named Core Client Structs, its responsibility extends beyond data structures. `Client::new` constructs the runtime graph, while `Client::start` performs staged asynchronous startup and then keeps the client process alive.

## Responsibilities

The module has four closely related responsibilities:

1. **Represent top-level configuration** through `ServerConfig`, `ClientConfig`, `MetricsConfig`, `SecurityConfig`, and `ClientConfiguration`.
2. **Provide safe defaults** for a newly constructed client configuration.
3. **Compose runtime services** into one `Client` value with shared ownership and synchronization where required.
4. **Orchestrate startup** so prerequisites such as directories, registration, authentication, NATS connectivity, result recovery, and update handling are initialized in a controlled sequence.

The module does not implement each domain operation itself. Instead, it wires together clients, services, listeners, publishers, run managers, persistence, and platform adapters supplied by the surrounding OpenFrame client library.

## Module Placement

The Core Client Structs module is the root implementation of `openframe-client-core` in the OpenFrame OSS Library. Its neighboring client modules provide specialized behavior that is assembled here:

- The authentication and registration clients provide HTTP-facing identity operations.
- The HTTP client factory creates the HTTP agents used by registration, authentication, downloads, logging, and remote access.
- The command, execution, and remote-access listeners consume NATS traffic after startup.
- The configuration, service, logging, platform, and model modules supply persistence, operating-system integration, observability, and message types.

The module tree supplied for this documentation identifies these relationships; the implementation source linked above is the authoritative source for the exact assembly and startup behavior.

## Configuration Model

### ServerConfig

`ServerConfig` contains server-facing scheduling and update settings:

| Field | Type | Meaning |
| --- | --- | --- |
| `url` | `String` | Server URL value represented in configuration. |
| `check_interval` | `u64` | Interval used for server checks. |
| `update_url` | `Option<String>` | Optional update endpoint or source. |

The default value is `https://api.openframe.org`, a `check_interval` of `3600` seconds, and no explicit update URL.

### ClientConfig

`ClientConfig` contains client identity and local behavior settings:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `String` | A newly generated UUID by default. |
| `log_level` | `String` | Initial logging level, defaulting to `info`. |
| `update_channel` | `String` | Update channel, defaulting to `stable`. |

### MetricsConfig

`MetricsConfig` controls the top-level metrics policy:

| Field | Type | Meaning |
| --- | --- | --- |
| `enabled` | `bool` | Whether metrics are enabled by configuration. Defaults to `true`. |
| `collection_interval` | `u64` | Collection interval in seconds. Defaults to `60`. |

### SecurityConfig

`SecurityConfig` expresses TLS verification and certificate configuration:

| Field | Type | Meaning |
| --- | --- | --- |
| `tls_verify` | `bool` | Enables certificate verification by default. |
| `certificate_path` | `String` | Optional certificate path, empty by default. |

### ClientConfiguration

`ClientConfiguration` groups the four configuration sections into a single serializable value:

```rust
pub struct ClientConfiguration {
    pub server: ServerConfig,
    pub client: ClientConfig,
    pub metrics: MetricsConfig,
    pub security: SecurityConfig,
}
```

The value derives `Debug`, `Clone`, `Serialize`, and `Deserialize`, allowing it to be inspected, copied, and encoded through the library’s configuration boundaries. `Client::new` places the default configuration inside `Arc<RwLock<_>>`, making it shareable and asynchronously readable or writable by the composed runtime.

## Runtime Composition

### Client Structure

`Client` is the aggregate that owns the runtime dependencies required by the OpenFrame client process. Its fields fall into several groups:

| Group | Representative fields | Role |
| --- | --- | --- |
| Configuration and filesystem | `config`, `directory_manager` | Holds mutable top-level settings and resolves client directories. |
| Registration and authentication | `registration_processor`, `auth_processor`, `token_refresh_run_manager` | Registers the agent, authenticates it, and refreshes credentials. |
| Messaging | `nats_connection_manager`, `result_outbox_run_manager`, `result_store` | Establishes NATS connectivity and durably handles result delivery. |
| Command listeners | Feature flag, tool, client, package, and restart listeners | Converts incoming commands into domain actions. |
| Execution | Five typed `ExecutionListener` values | Handles command, script, bootstrap, software, and scheduled-script messages. |
| Tool lifecycle | `tool_run_manager`, `tool_agent_update_service`, `tool_connection_processing_manager` | Runs tools, updates tool agents, processes connections, and coordinates operations. |
| Device reporting | Heartbeat, hostname, OS information, timezone, and package report managers | Publishes device and operational state. |
| Update resilience | `update_handler_service`, `last_known_good_service`, `openframe_client_info_service` | Tracks boot attempts, versions, pending updates, and recovery anchors. |
| Logging and remote access | `log_key_service`, `remote_access_mode_service`, `remote_access_message_listener` | Starts log streaming and responds to remote-access state and traffic. |
| Optional platform integration | `chat_channel_service` on macOS and Windows | Starts the platform-specific chat channel. |

The two private helper structs, `PackageUpdate` and `PackageAdopt`, group a command listener with the corresponding package-management runner. Package updates are optional and are only constructed when the package auto-update feature is enabled. Package adoption is always constructed.

### Ownership And Synchronization

The composition uses `Arc` for shared services and `RwLock` for the top-level configuration. This allows multiple asynchronous components to share configuration or service handles without requiring a single mutable owner. Several services also expose specialized shared state, such as restart gates, running-script state, tool-operation locks, and durable result stores.

The client’s composition boundary is synchronous and fallible: `Client::new() -> Result<Self>`. Runtime activation is asynchronous: `Client::start(&self) -> Result<()>`.

## Architecture

```mermaid
flowchart LR
    Config["ClientConfiguration"] --> Client["Client"]
    Directories["DirectoryManager"] --> Client
    Client --> Identity["Registration and Authentication"]
    Client --> Messaging["NATS Connection and Publishers"]
    Client --> Commands["Command Listeners"]
    Client --> Execution["Execution Listeners"]
    Client --> Tools["Tool and Package Services"]
    Client --> Reports["Heartbeat and Device Reports"]
    Client --> Updates["Update and Recovery Services"]
    Client --> Logging["Log Streaming and Metrics"]
    Messaging --> Commands
    Messaging --> Execution
    Messaging --> Reports
    Identity --> Messaging
    Directories --> Tools
    Directories --> Updates
```

The diagram shows composition rather than network topology. `Client` owns or receives the runtime objects, and the messaging layer supplies the transport used by listeners, execution handlers, publishers, and report managers.

## Construction Flow

`Client::new` performs dependency construction in an order that establishes local prerequisites before remote activity:

1. Creates default top-level configuration.
2. Selects development or normal directories based on the presence of `OPENFRAME_DEV_MODE`.
3. Performs a directory health check.
4. Creates deactivation, initial-configuration, agent-configuration, and machine-ID services.
5. Creates normal and download HTTP clients using the machine ID and the configured local-mode state.
6. Creates registration and authentication clients and their processors.
7. Creates token, NATS, TLS, tool API, logging-key, and remote-access services.
8. Creates installed-tool, connection, update, result-store, and last-known-good services.
9. Builds command listeners and execution listeners.
10. Creates reporting run managers and package-management components.
11. Returns a fully composed `Client` without starting background work.

```mermaid
flowchart TD
    Start["Client::new"] --> Defaults["Create default configuration"]
    Defaults --> Paths["Select and health-check directories"]
    Paths --> LocalConfig["Load initial and agent configuration"]
    LocalConfig --> Identity["Create machine ID and HTTP clients"]
    Identity --> Auth["Build registration and authentication"]
    Auth --> Transport["Build NATS and TLS services"]
    Transport --> Domain["Build tools, updates, logging, and reporting"]
    Domain --> Listeners["Build command and execution listeners"]
    Listeners --> Ready["Return composed Client"]
```

Construction errors are enriched with context for major initialization failures, including configuration services, installed tools, client information, update state, cleanup, and result-store setup.

## Startup Lifecycle

`Client::start` does not simply start every component at once. It establishes prerequisite ordering and deliberately allows some non-critical startup failures to be logged while continuing.

### Pre-Authentication Stage

The deactivation supervisor starts first so deactivation commands can be processed even if startup authentication blocks. Platform chat-channel startup and restoration of saved service failure actions follow where supported. The client then reconciles its version, writes or seeds last-known-good markers, records a boot attempt, and starts NATS log streaming.

### Identity And Transport Stage

Registration and initial authentication run before token-dependent services. After authentication, the client starts log-key handling, token refresh, remote-access mode handling, and the NATS connection watchdog. The running version and installed tool versions are then published.

### Recovery And Command Stage

Pending updates are handled after NATS is connected. Feature flags and package listeners start next, followed by a restart watcher. Heartbeat and timezone managers start, then one-shot hostname and operating-system reports are published.

The result store is recovered before the result outbox flusher and execution listeners. This ordering prevents new execution batches from racing with recovery of interrupted scheduled work.

### Steady-State Stage

Tool installation, update, uninstall, and client lifecycle listeners start before remote-access message handling. Command, script, bootstrap, software, and scheduled-script execution listeners then subscribe. Package and operating-system report managers start, followed by package adoption, tool execution, mesh self-healing, and tool connection processing.

Finally, logging configuration is read, metrics are initialized, and another directory health check is performed. The method then sleeps in a one-second loop, keeping the client process alive.

```mermaid
sequenceDiagram
    participant Client as Client
    participant Identity as Registration and Auth
    participant NATS as NATS Connection
    participant Recovery as Result Recovery
    participant Listeners as Runtime Listeners
    Client->>Client: Start deactivation supervisor
    Client->>Client: Initialize boot and update markers
    Client->>Identity: Register and authenticate
    Identity-->>Client: Agent credentials ready
    Client->>NATS: Connect and start watchdog
    NATS-->>Client: Transport ready
    Client->>Recovery: Recover interrupted results
    Recovery-->>Client: Recovery complete or logged failure
    Client->>Listeners: Start command and execution listeners
    Listeners-->>Client: Runtime processing active
    Client->>Client: Start tool managers and reporting
    Client->>Client: Run health checks and remain alive
```

## Feature-Gated And Platform-Gated Behavior

Two feature flags affect composition:

- `PackageAutoUpdate` controls whether the optional package-update listener and run manager are created and started.
- `OsUpdateReport` controls whether the operating-system update report run manager is created and started.

The chat channel service is compiled and used only for macOS and Windows. The executor module is exposed only on Unix and Windows. These compile-time conditions keep platform-specific behavior outside unsupported targets while leaving the common client composition intact.

## Data And Message Flow

The client receives work through NATS-backed listeners and publishes outcomes through NATS publishers. Execution listeners are typed by message family, which keeps command, script, bootstrap, software, and scheduled-script flows distinct while sharing the same execution service, configuration service, result store, and flush notification.

```mermaid
flowchart TD
    Gateway["OpenFrame Gateway"] --> NATS["NATS Connection Manager"]
    NATS --> Commands["Command Listeners"]
    NATS --> Exec["Typed Execution Listeners"]
    Commands --> Services["Domain Services"]
    Exec --> Runner["Execution Service"]
    Services --> Publisher["NATS Message Publisher"]
    Runner --> Store["Durable Result Store"]
    Store --> Outbox["Result Outbox Run Manager"]
    Outbox --> Publisher
    Publisher --> NATS
    NATS --> Gateway
```

The result store is located beneath the secured directory as `scheduled_outbox.redb`. The package update order store is also persisted beneath the secured directory as `package_updates.json` when package auto-update is enabled. These paths are implementation details of the composition and should be treated as managed application state.

## Configuration And Environment

The following values are visible in this module:

| Setting | Effect |
| --- | --- |
| `OPENFRAME_DEV_MODE` | Selects development directory behavior when present. |
| `ClientConfiguration.server.url` | Default logical server URL in the top-level configuration. |
| Initial configuration server URL | Builds the runtime HTTPS and secure WebSocket endpoints used by registration, authentication, and NATS. |
| `ClientConfiguration.client.log_level` | Read during startup before logging initialization. |
| `ClientConfiguration.metrics` | Describes metrics policy; metrics initialization is invoked during startup. |
| Feature flag state | Enables package auto-update and operating-system update reporting when resolved as enabled. |

The runtime service URL is derived from the initial configuration service and is formatted as `https://{server}` for HTTP clients and `wss://{server}` for NATS. This is distinct from the default value held by `ClientConfiguration`, so operators should distinguish default top-level configuration from persisted initial client configuration.

## Error Handling And Resilience

Construction fails fast when required local services cannot be initialized. During startup, several maintenance operations are best effort: version reconciliation, boot markers, pending-update handling, and result-store recovery log errors and continue. Registration, authentication, NATS connection, listener startup, log streaming initialization, and core manager startup return errors when they cannot establish required runtime behavior.

The restart watcher hands service restarts to a detached process. If the handoff fails, times out, or finishes without stopping the current process, the client logs a warning and exits with the configured self-restart exit code so the service manager can restart it.

The deactivation service is intentionally started before authentication. The source comments indicate that server responses such as token-endpoint `410` or `403` can trigger backoff, stopping, or restart behavior. This makes deactivation part of the startup safety boundary rather than a late-stage feature.

## Operational Invariants

Maintainers changing this module should preserve these invariants:

- Directory health checks occur before services depend on application paths.
- Machine identity is available before HTTP clients are created.
- Authentication completes before token-dependent log-key and NATS operations.
- NATS connectivity is established before listeners that consume server messages are started.
- Result recovery occurs before the result outbox flusher and execution listeners accept new scheduled work.
- Restart gating observes active tool operations, running scripts, pending client updates, package upgrades, and agent restart state.
- Optional package and operating-system update managers remain feature-gated.
- Platform-specific services remain behind their compile-time target conditions.
- The client remains alive after startup rather than returning immediately from `start`.

## Public API Summary

| Item | Kind | Purpose |
| --- | --- | --- |
| `ServerConfig` | Struct | Server URL, check interval, and optional update URL. |
| `ClientConfig` | Struct | Client ID, log level, and update channel. |
| `MetricsConfig` | Struct | Metrics enablement and collection interval. |
| `SecurityConfig` | Struct | TLS verification and certificate path. |
| `ClientConfiguration` | Struct | Aggregate serializable client configuration with defaults. |
| `Client` | Struct | Runtime composition root for the OpenFrame client. |
| `Client::new` | Function | Constructs and validates the runtime dependency graph. |
| `Client::start` | Async method | Starts the client in dependency order and maintains the process loop. |
| `run` | Re-export | Re-exports the CLI entrypoint from the client library. |

## Maintenance Guidance

Changes to a configuration struct can affect serialization compatibility and persisted configuration consumers. Changes to `Client` fields generally require corresponding construction in `Client::new` and lifecycle handling in `Client::start`. New listeners should be placed after their transport and authentication prerequisites, and new result-producing work should account for the result-store recovery and outbox ordering.

When diagnosing startup failures, inspect the log boundary between construction and startup: construction errors indicate local dependency assembly problems, while startup errors usually identify registration, authentication, transport, recovery, listener, or platform activation stages. For exact field types, imports, conditional compilation, and initialization details, consult the linked OpenFrame OSS Library source.
