# Core Client Structs

## Overview

The Core Client Structs module defines the top-level Rust configuration and runtime composition for the OpenFrame client. It is implemented in `openframe-oss-lib` and consumed by this repository through the `openframe_agent_lib` artifact. The module provides:

- Serializable configuration records for the server, client identity, metrics, and transport security.
- The `Client` aggregate, which owns the services, listeners, publishers, managers, and recovery components required by a running client.
- `Client::new`, which validates local directories and constructs the dependency graph.
- `Client::start`, which performs ordered startup, authentication, connection establishment, listener activation, recovery, and long-running supervision.

The implementation source is maintained in [openframe-client `src/lib.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/lib.rs).

## Module Role

Core Client Structs is the composition root of the OpenFrame client rather than an isolated data model. Most client subsystems are created here and retained by `Client` so their lifetimes are tied to the process. The module also establishes the ordering constraints that make startup safe: configuration and local state are initialized before network clients, authentication precedes token-dependent services, NATS connectivity precedes message listeners, and result recovery precedes execution intake.

The module is supplied by the OpenFrame OSS Library dependency `openframe_agent_lib`, version `v0.0.5`, which this repository consumes at runtime through its client application.

## Architecture Overview

```mermaid
flowchart LR
    Config["ClientConfiguration"] --> Client["Client"]
    Client --> Local["Local State and Directories"]
    Client --> Network["HTTP and NATS Connectivity"]
    Client --> Auth["Registration and Authentication"]
    Client --> Runtime["Listeners and Run Managers"]
    Client --> Reporting["Reports, Logs, and Metrics"]
    Client --> Recovery["Update and Result Recovery"]
    Network --> Runtime
    Auth --> Runtime
    Local --> Recovery
```

The `Client` value coordinates the following broad groups:

| Group | Responsibility | Representative members |
| --- | --- | --- |
| Configuration and local state | Resolve directories, machine identity, initial settings, persisted credentials, and installed tools | `DirectoryManager`, `InitialConfigurationService`, `AgentConfigurationService`, `MachineIdService` |
| Network and security | Build HTTP clients, authenticate, connect to NATS, and manage deactivation or TLS behavior | `AuthClient`, `RegistrationClient`, `NatsConnectionManager`, `LocalTlsConfigProvider`, `DeactivationService` |
| Command and execution intake | Receive feature, package, tool, client, command, and script messages | `CommandListener`, `ExecutionListener`, `RemoteAccessMessageListener` |
| Tool and package operations | Install, update, uninstall, restart, run, and report on managed tools | `ToolRunManager`, `ToolInstallationService`, `PackageUpdateRunManager`, `PackageAdoptRunner` |
| Reporting and telemetry | Publish machine information, heartbeats, time zone, logs, and operational results | `MachineHeartbeatRunManager`, `HostnameReportPublisher`, `OsInfoReportPublisher`, `LogStreamingRunManager` |
| Reliability and recovery | Persist results, recover interrupted work, manage updates, and control restart behavior | `ResultStore`, `ResultOutboxRunManager`, `UpdateHandlerService`, `RestartGate`, `LastKnownGoodService` |

## Configuration Structs

All four configuration records derive `Debug`, `Clone`, `Serialize`, and `Deserialize`, allowing them to be copied, logged for diagnostics, and represented through Serde-compatible formats.

### ServerConfig

`ServerConfig` describes the server-side polling and update endpoints:

| Field | Type | Meaning |
| --- | --- | --- |
| `url` | `String` | Server URL value used by the configuration model. |
| `check_interval` | `u64` | Interval, in seconds, for server-side checking behavior. |
| `update_url` | `Option<String>` | Optional alternate update URL. |

### ClientConfig

`ClientConfig` contains client-specific identity and logging settings:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `String` | Client identifier. The default is a newly generated UUID. |
| `log_level` | `String` | Logging level applied during startup logging initialization. |
| `update_channel` | `String` | Update channel selected by the client configuration. |

### MetricsConfig

`MetricsConfig` controls metrics collection:

| Field | Type | Meaning |
| --- | --- | --- |
| `enabled` | `bool` | Whether metrics are enabled in the configuration. |
| `collection_interval` | `u64` | Metrics collection interval, in seconds. |

### SecurityConfig

`SecurityConfig` describes TLS verification behavior:

| Field | Type | Meaning |
| --- | --- | --- |
| `tls_verify` | `bool` | Whether TLS certificate verification is enabled. |
| `certificate_path` | `String` | Path to a certificate or certificate bundle. The default is empty. |

### ClientConfiguration

`ClientConfiguration` groups the four configuration domains:

```text
ClientConfiguration
├── server: ServerConfig
├── client: ClientConfig
├── metrics: MetricsConfig
└── security: SecurityConfig
```

Its `Default` implementation establishes these baseline values:

| Setting | Default |
| --- | --- |
| Server URL | `https://api.openframe.org` |
| Server check interval | `3600` seconds |
| Update URL | None |
| Client ID | Newly generated UUID |
| Log level | `info` |
| Update channel | `stable` |
| Metrics enabled | `true` |
| Metrics interval | `60` seconds |
| TLS verification | `true` |
| Certificate path | Empty string |

The runtime stores this configuration behind `Arc<RwLock<ClientConfiguration>>`. This permits shared asynchronous access while retaining the ability to update or inspect configuration without embedding a mutable global singleton.

## Client Aggregate

`Client` is the public runtime aggregate. Its fields are intentionally service-oriented: each field owns a subsystem or a coordination object that must remain alive while the client is running.

### Core Coordination Fields

- `config` stores the shared runtime configuration.
- `directory_manager` provides installation, secured, logging, and development-mode paths.
- `registration_processor` and `auth_processor` coordinate registration and initial authentication.
- `nats_connection_manager` owns the NATS connection lifecycle.
- `restart_gate` coordinates restart requests with active tools, scripts, package upgrades, and client update state.
- `result_store` and `result_outbox_run_manager` provide durable result handling and asynchronous publication.

### Listener Fields

The aggregate keeps command listeners for feature flags, tool installation, tool updates, tool removal, client updates, client removal, package adoption, and optional package updates. It also keeps execution listeners for command, script, bootstrap, software, and scheduled-script messages.

These listeners are started only after the client has authenticated, connected to NATS, and recovered the result store. This prevents new work from arriving before credentials and durable result state are ready.

### Operational Services

The aggregate retains services for:

- Token refresh and deactivation handling.
- Remote-access mode and remote-access message handling.
- Tool execution, tool connections, installation, restart, and self-healing.
- Machine heartbeat, hostname, operating-system, and time-zone reporting.
- Package adoption, package updates, package status reporting, and OS-update reporting.
- Client updates, last-known-good boot tracking, cleanup, and version publication.
- Log-key management and NATS-based log streaming.

Some fields are conditional on the target operating system. The chat-channel service is included only for macOS and Windows builds, matching the platform-specific chat behavior in the client.

## Construction Flow

`Client::new` is synchronous and returns `anyhow::Result<Self>`. It constructs the runtime graph in dependency order and fails early when required local initialization cannot be completed.

```mermaid
flowchart TD
    Start["Client::new"] --> Config["Create default configuration"]
    Config --> Mode["Resolve development mode"]
    Mode --> Dirs["Create DirectoryManager"]
    Dirs --> Health["Run directory health check"]
    Health --> LocalConfig["Initialize persisted configuration services"]
    LocalConfig --> Machine["Load or create machine ID"]
    Machine --> Http["Build HTTP and download clients"]
    Http --> Registration["Create registration and authentication clients"]
    Registration --> Nats["Create NATS connection manager"]
    Nats --> Tools["Create tool, package, and update services"]
    Tools --> Listeners["Create listeners and execution handlers"]
    Listeners --> ClientValue["Return Client"]
```

### Construction Responsibilities

1. **Configuration and mode selection**: A default `ClientConfiguration` is wrapped in `Arc<RwLock<_>>`. The `OPENFRAME_DEV_MODE` environment variable selects development directories through `DirectoryManager::for_development`; otherwise, standard directories are used.
2. **Health validation**: The directory manager performs an initial health check before services that depend on local storage are created.
3. **Persistent identity and settings**: Initial configuration, agent configuration, and machine identity services are initialized. The machine ID is loaded or created before HTTP clients are built.
4. **Transport setup**: Two HTTP clients are built with separate timeout constants for ordinary API work and downloads. Registration, authentication, remote-access, and tool API clients are then composed around them.
5. **Messaging setup**: A NATS connection manager and message publisher are created. Local TLS configuration and persisted credentials are supplied to the connection manager.
6. **Feature-dependent setup**: Feature flags determine whether package auto-update and OS-update reporting components are included.
7. **Durability and recovery setup**: A result store is opened under the secured directory. If the store cannot operate normally, `open_or_degrade` provides the configured degraded behavior rather than preventing object construction outright.
8. **Listener construction**: Command and execution listeners receive shared contexts, publishers, result storage, and restart coordination objects.

## Startup Flow

`Client::start` is asynchronous and normally does not return during ordinary operation. After startup succeeds, it enters a one-second sleep loop to keep the client process alive.

```mermaid
sequenceDiagram
    participant C as Client
    participant D as Deactivation Service
    participant L as Log Streaming
    participant R as Registration and Auth
    participant N as NATS Connection
    participant O as Result Outbox
    participant E as Execution Listeners

    C->>D: start supervisor
    C->>L: initialize and start log streaming
    C->>R: process registration
    C->>R: process authentication
    C->>N: connect and start watchdog
    C->>C: publish running and installed versions
    C->>O: recover interrupted results
    C->>O: start outbox flusher
    C->>E: start command and script listeners
    C->>C: start reports, tools, updates, and managers
    C->>C: remain alive under service supervision
```

### Startup Phases

#### 1. Early Supervisors And Boot State

The deactivation supervisor starts first so deactivation commands can be processed even if registration or authentication takes time. Platform service failure actions are restored, client version state is reconciled, a boot marker is written, and the last-known-good anchor is seeded if needed. A boot attempt is recorded for update diagnostics.

#### 2. Log Streaming And Identity Establishment

Log streaming is initialized before registration and authentication. Registration then establishes agent identity, followed by authentication. The log-key service starts only after authentication because it requires an agent token.

#### 3. Token, Remote Access, And NATS Connectivity

Token refresh and remote-access mode supervision start after authentication. The NATS connection is established with the configured WebSocket URL and local TLS provider. A connection watchdog is then started to monitor connectivity.

#### 4. Publication And Pending Work

The client publishes its running version and installed tool versions. Pending updates from an earlier run are handled after NATS is available so update status can be reported. Feature-flag, package, and command-management listeners are then activated.

#### 5. Reports And Restart Handoff

Heartbeat and time-zone managers start. Hostname and operating-system reports are published once per client startup. A restart task waits on `RestartGate`; when a restart is requested, it hands the operation to a detached service process and exits with the configured self-restart code.

#### 6. Durable Result Recovery Before Intake

The result store recovers interrupted scheduled scripts before the outbox flusher starts. Only after those steps do command, script, bootstrap, software, and scheduled-script execution listeners accept new batches. This ordering prevents new work from racing with recovery of previously accepted work.

#### 7. Remaining Runtime Managers

Package and OS-update reporting managers start, package adoption and optional package update runners begin, and the tool run manager starts. Mesh self-healing and tool-connection processing are then activated. Finally, logging, metrics, and another directory health check are initialized before the client enters its keep-alive loop.

## Data Flow Through The Runtime

```mermaid
flowchart TD
    Persisted["Persisted Configuration and Identity"] --> Build["Client::new"]
    Build --> Auth["Registration and Authentication"]
    Auth --> Token["Agent Token and Shared Token State"]
    Token --> Nats["NATS Connection"]
    Nats --> Commands["Command and Execution Listeners"]
    Commands --> Operations["Tool, Package, and Update Operations"]
    Operations --> Results["Result Store"]
    Results --> Outbox["Result Outbox"]
    Outbox --> Publish["NATS Result Publication"]
    Nats --> Reports["Heartbeat and Device Reports"]
    Reports --> Publish
    Local["Local Logs and Metrics"] --> Stream["Log Streaming"]
    Stream --> Publish
```

The flow has two important durability boundaries:

- Local configuration and credentials are read before network clients are assembled.
- Execution results are recorded and recovered through `ResultStore` before the corresponding listeners accept new work.

## Failure And Recovery Behavior

The module uses `anyhow::Result` and contextual errors for required construction and startup operations. The main patterns are:

- **Fail-fast construction**: Directory health checks, required configuration services, machine identity, HTTP clients, and required listeners can prevent `Client::new` from returning a value.
- **Logged startup degradation**: Several boot-time tasks, such as version reconciliation, boot-marker writes, last-known-good seeding, and pending-update handling, log errors and continue so a recoverable problem does not stop the client entirely.
- **Degraded result storage**: The result store is opened through `open_or_degrade`, allowing the client to retain an explicit degraded mode when durable storage is unavailable.
- **Restart coordination**: `RestartGate` delays service restart until active tools, scripts, package upgrades, and client update state are safe to interrupt.
- **Detached restart**: Restart is handed to the installed service through a detached process. If the handoff cannot be confirmed within the configured timeout, the client exits so the service manager can restart it.
- **Continuous health validation**: Directory health is checked during construction and again during startup.

## Public API Summary

| Item | Role |
| --- | --- |
| `ServerConfig` | Server endpoint and check/update timing configuration. |
| `ClientConfig` | Client identity, log level, and update channel configuration. |
| `MetricsConfig` | Metrics enablement and collection interval configuration. |
| `SecurityConfig` | TLS verification and certificate path configuration. |
| `ClientConfiguration` | Aggregate configuration with defaults for a new client. |
| `Client` | Runtime composition root for the OpenFrame client. |
| `Client::new` | Build and validate the complete client dependency graph. |
| `Client::start` | Run ordered asynchronous startup and keep the client alive. |

## Integration Boundaries

Core Client Structs integrates with the surrounding OpenFrame client through service interfaces rather than implementing each subsystem itself. The most significant boundaries are:

- **Configuration boundary**: `InitialConfigurationService` and `AgentConfigurationService` provide persisted server, organization, credential, and local-mode data.
- **HTTP boundary**: Registration, authentication, remote access, log-key, and tool API clients use the HTTP clients assembled during construction.
- **Messaging boundary**: `NatsConnectionManager` and `NatsMessagePublisher` connect listeners, publishers, reports, and result delivery to the OpenFrame backend.
- **Execution boundary**: Execution listeners translate incoming command and script messages into `ExecutionService` work and durable results.
- **Platform boundary**: Directory, service, detached-process, TLS, and chat-channel behavior is abstracted behind cross-platform services and conditional compilation.
- **Update boundary**: Update state, last-known-good tracking, cleanup, and restart gating coordinate safe replacement of the client binary.

## Maintenance Guidance

When changing this module:

1. Preserve the construction order for services that depend on directories, machine identity, credentials, or tokens.
2. Preserve the startup order that places authentication before NATS-dependent listeners and result recovery before execution intake.
3. Keep platform-specific fields and initialization behind the same target guards as their implementations.
4. Add new long-lived services to `Client` so their ownership and shutdown or restart behavior are explicit.
5. Use contextual errors for required initialization and logged continuation only where the client has a defined degraded or recovery path.
6. Update defaults carefully because `ClientConfiguration::default` establishes behavior for newly constructed clients.

## Source And Ownership

The implementation documented here belongs to the OpenFrame OSS Library, not to a local source file in the tenant repository. The tenant consumes that library as the `openframe_agent_lib` Cargo artifact. Refer to the linked source file for exact Rust signatures, conditional compilation details, and implementation changes.
