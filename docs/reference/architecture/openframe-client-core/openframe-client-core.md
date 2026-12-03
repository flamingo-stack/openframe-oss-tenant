# Openframe Client Core

## Purpose

Openframe Client Core is the Rust client subsystem used by OpenFrame OSS Tenant to install, authenticate, register, run, update, monitor, and uninstall OpenFrame agents on managed devices.

The module is supplied primarily through the `openframe_agent_lib` artifact from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib). The tenant consumes the client library at version `v0.0.5`. This repository provides the surrounding client runtime, configuration, packaging, and deployment context.

The module is located at:

`openframe-oss-lib/clients/openframe-client/src`

Openframe Client Core is not a standalone HTTP service. It is an embedded client runtime composed of command-line entry points, lifecycle services, platform adapters, message listeners, data models, logging, diagnostics, and utility components.

## Architecture Overview

```mermaid
flowchart TD
    Entry["CLI Entrypoint and Service Core"] --> Client["Core Client Structs"]
    Client --> Config["Configuration Services"]
    Client --> Auth["Authentication and Registration"]
    Client --> Messaging["NATS Connection and Messaging"]
    Client --> Listeners["Command and Message Listeners"]
    Client --> Runtime["Tool and Script Runtime"]
    Client --> Monitoring["Logging, Metrics, and Monitoring"]
    Client --> Platform["Platform Adapters"]

    Config --> Auth
    Auth --> Messaging
    Messaging --> Listeners
    Listeners --> Runtime
    Runtime --> Platform
    Monitoring --> Messaging
```

## Core Responsibilities

### Client Composition and Lifecycle

The client composition root creates and owns the services required by the running agent. It coordinates configuration loading, authentication, registration, NATS connectivity, listeners, reporting, updates, and shutdown.

- **Core Client Structs** — Defines `ClientConfiguration`, `Client`, and the client startup lifecycle.
- **CLI Entrypoint** — Parses administrative and service-manager commands, initializes the Tokio runtime, and dispatches command handlers.
- **Service Core** — Installs, starts, stops, and removes the client as an operating-system service.
- **Config Core** — Provides shared timeout, retry, service-stop, and update policy values.

References:

- [Core Client Structs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/lib.rs)
- [CLI Entrypoint](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/cli.rs)
- [Service Core](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/service.rs)

### Authentication and Registration

Authentication and registration establish the client's identity with the OpenFrame platform and maintain credentials for later API and NATS communication.

- **Auth Client** — Performs OAuth client-credentials and refresh-token exchanges.
- **Registration Client** — Registers, reinstalls, and deregisters machines through the platform API.
- **Services Agent Auth** — Coordinates authentication, token persistence, and token propagation.
- **Services Agent Registration** — Builds registration requests and stores returned machine credentials.
- **Services Agent Configuration** — Persists registration data, client credentials, and tokens.
- **Services Initial Configuration** — Stores installation-time server, tenant, certificate, and device settings.

References:

- [Auth Client](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/auth_client.rs)
- [Registration Client](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/registration_client.rs)
- [Agent Authentication Service](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_auth_service.rs)
- [Agent Registration Service](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_registration_service.rs)

### Messaging and Command Processing

The messaging layer connects the client to tenant services through NATS. It supplies authenticated connectivity, message publication, command subscriptions, delivery recovery, and result handling.

```mermaid
sequenceDiagram
    participant Server as OpenFrame Backend
    participant Nats as NATS Connection Manager
    participant Listener as Command Listener
    participant Handler as Command Handler
    participant Service as Client Service
    participant Publisher as Result Publisher

    Server->>Nats: Deliver machine command
    Nats->>Listener: Receive message
    Listener->>Handler: Dispatch typed command
    Handler->>Service: Execute client operation
    Service-->>Handler: Return outcome
    Handler->>Publisher: Create delivery result
    Publisher-->>Nats: Publish result
    Nats-->>Server: Deliver outcome
```

Core components include:

- **Services Nats Connection Manager** — Maintains the authenticated NATS WebSocket connection and reconnect lifecycle.
- **Services Nats Message Publisher** — Publishes serialized or raw messages through NATS and JetStream.
- **Listener Command Core** — Recovers deliveries, subscribes to command subjects, dispatches handlers, and normalizes outcomes.
- **Listener Command Handlers** — Connects command types to tool, package, feature-flag, update, and uninstall services.
- **Listener Execution** — Receives script requests, invokes the execution service, and publishes results.
- **Services Delivery Results** — Sends immediate or durable delivery outcomes.
- **Services Result Store Core** — Persists delivery state and outbound result data for restart-safe recovery.

References:

- [NATS Connection Manager](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/nats_connection_manager.rs)
- [NATS Message Publisher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/nats_message_publisher.rs)
- [Listener Command Core](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/mod.rs)
- [Listener Execution](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/execution_listener.rs)

### Tool and Script Operations

Openframe Client Core manages remote scripts and installed tool agents.

- **Executor Core** — Defines platform-neutral script request and result contracts.
- **Executor Unix** and **Executor Windows** — Execute scripts using platform-specific process behavior.
- **Services Execution** — Converts execution requests into executor calls and normalized results.
- **Services Tool Installation** — Downloads, installs, repairs, and records managed tools.
- **Services Tool Run Manager** — Supervises running tools and restarts them when required.
- **Services Tool Kill** — Stops tool processes and services safely.
- **Services Tool Restart** — Coordinates guarded tool restarts.
- **Services Tool Agent Update** — Applies tool-agent and asset updates.
- **Platform Tool Updater Core** — Coordinates update, migration, and rollback lifecycles.
- **Services Tool Uninstall** — Removes tool processes, files, service registrations, and local records.

References:

- [Executor Core](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/mod.rs)
- [Executor Unix](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/unix/mod.rs)
- [Executor Windows](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/windows/mod.rs)
- [Tool Installation Service](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_installation_service.rs)
- [Tool Run Manager](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_run_manager.rs)
- [Tool Updater Core](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/mod.rs)

### Diagnostics, Logging, and Monitoring

The diagnostic and observability components help determine whether a client can be installed, authenticated, or operated successfully.

- **Doctor Core** — Orchestrates pre-install, authentication, and health diagnostics.
- **Doctor Checks** — Tests permissions, storage, connectivity, proxy settings, and platform prerequisites.
- **Doctor Healing** — Selects and runs supported remediations.
- **Logging Core** — Configures process-wide tracing and log output.
- **Logging Log Parser** — Converts client, tool, and chat logs into structured entries.
- **Logging Log Source** — Reads supported log files and tracks offsets.
- **Logging Log Rotation** — Compresses completed logs and manages rotation state.
- **Logging NATS Streaming** — Ships structured logs through authenticated NATS.
- **Logging Metrics** — Captures in-process counters, gauges, and histogram values.
- **Monitoring Permissions** — Periodically checks and repairs client directory permissions.

### Platform Abstraction

Platform components isolate operating-system behavior from the rest of the client. The module includes directory management, service control, permissions, process inspection, binary replacement, user-session handling, chat channels, update launchers, and uninstall cleanup for supported platforms including Windows, macOS, and Unix-like systems.

Important platform components include:

- **Platform Directories**
- **Platform Permissions**
- **Platform System Service**
- **Platform Binary Writer**
- **Platform Binary Version**
- **Platform Process Snapshot**
- **Platform User Session**
- **Platform Chat Channel Macos**
- **Platform Chat Channel Windows**
- **Platform Updater Launcher Core**
- **Platform Updater Launcher Macos**
- **Platform Updater Launcher Windows**
- **Platform Uninstall**

## Data and Utility Models

The model layer defines the contracts exchanged between client services and the platform:

- Agent configuration, registration, and token response models.
- Execution requests, privileges, scripts, and results.
- Installed-tool, tool-connection, and installation models.
- Package references, package-update messages, and status models.
- Feature-flag messages and resolved state.
- Operating-system and Windows update inventory models.
- Client update state and update messages.
- Machine heartbeat, hostname, timezone, and OS information messages.
- Remote-access modes and tool-agent update messages.

Supporting utilities provide atomic filesystem writes, JSON quarantine, latches, in-progress tracking, timed permit pools, failure-log backoff, and semantic-version comparison.

## Runtime Flow

```mermaid
flowchart LR
    Install["Install or Start"] --> InitialConfig["Initial Configuration"]
    InitialConfig --> Register["Register Agent"]
    Register --> Authenticate["Authenticate Agent"]
    Authenticate --> Connect["Connect to NATS"]
    Connect --> Receive["Receive Commands and Events"]
    Receive --> Execute["Execute Scripts or Tool Operations"]
    Execute --> Report["Publish Results and Device Reports"]
    Report --> Monitor["Monitor Health and Lifecycle"]
    Monitor --> Update["Update or Uninstall"]
```

## Component Documentation References

The repository structure identifies the following Openframe Client Core documentation areas:

- `cli-entrypoint`
- `core-client-structs`
- `auth-client`
- `registration-client`
- `service-core`
- `listener-command-core`
- `listener-command-handlers`
- `services-agent-auth`
- `services-agent-configuration`
- `services-agent-registration`
- `services-nats-connection-manager`
- `services-nats-message-publisher`
- `services-execution`
- `services-tool-installation`
- `services-tool-run-manager`
- `platform-tool-updater-core`
- `doctor-core`
- `logging-core`
- `logging-nats-streaming`
- `models-agent`
- `models-execution`
- `models-installed-tool`
- `models-update-state`
- `utils-fs`
- `utils-version-comparator`

These component documents describe the detailed responsibilities and source ownership of the individual Openframe Client Core parts.