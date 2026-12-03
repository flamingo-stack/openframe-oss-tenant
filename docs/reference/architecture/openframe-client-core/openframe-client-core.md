# Openframe Client Core

## Purpose

Openframe Client Core is the Rust client foundation used by the OpenFrame client application. It provides the composition, lifecycle, communication, persistence, platform integration, diagnostics, and operational services required for a managed endpoint client.

The module is located at:

`openframe-oss-lib/clients/openframe-client/src`

The implementation is supplied through the `openframe_agent_lib` artifact from OpenFrame OSS Library. OpenFrame OSS Tenant consumes this client functionality as part of its OpenFrame client deployment.

Openframe Client Core is responsible for:

- Starting and configuring the client process.
- Registering and authenticating an agent.
- Managing persisted client and tool configuration.
- Connecting to NATS and publishing or consuming client messages.
- Executing remote scripts and commands.
- Installing, updating, restarting, and uninstalling tools.
- Reporting logs, metrics, host information, heartbeats, and operating-system state.
- Providing platform-specific behavior for Windows, macOS, and Unix-like systems.
- Recovering interrupted operations and coordinating client updates.

The module contains 873 documented components organized around the client runtime, models, services, listeners, platform adapters, utilities, and execution subsystems.

## Architecture Overview

```mermaid
flowchart LR
    Entry["CLI Entrypoint"] --> Client["Core Client Structs"]
    Client --> Config["Configuration Services"]
    Client --> Auth["Registration and Authentication"]
    Client --> Messaging["NATS Messaging"]
    Client --> Operations["Tool and Command Operations"]
    Client --> Reporting["Logging and Reporting"]
    Client --> Platform["Platform Services"]
    Client --> Recovery["Update and Recovery"]

    Auth --> Gateway["OpenFrame Gateway"]
    Messaging --> Gateway
    Reporting --> Gateway
    Operations --> Platform
    Recovery --> Platform
```

## Core Runtime Areas

### Client Composition and Startup

These components assemble the long-lived client runtime and control startup sequencing:

- **Core Client Structs** — defines client configuration, service composition, and staged startup.
- **CLI Entrypoint** — parses commands, creates the Tokio runtime, and dispatches client operations.
- **Service Core** — manages the operating-system service boundary.
- **Service Adapter** — provides a cross-platform abstraction over Windows Service Control Manager, macOS `launchd`, and Linux `systemd`.
- **Initial Authentication Processor** — authenticates clients that do not yet have a usable access token.
- **Registration Processor** — coordinates agent registration and recovery of persisted registration state.

### Configuration, Identity, and Authentication

These components establish client identity and maintain authentication state:

- **Initial Configuration Service** — persists installation-time server, tenant, logging, tag, and remote-access configuration.
- **Agent Configuration Service** — stores registration credentials and access tokens.
- **Agent Registration Service** — performs first-time registration and reinstall recovery.
- **Registration Client** — provides the registration and deregistration HTTP boundary.
- **Agent Auth Service** — obtains, persists, and shares OAuth access and refresh tokens.
- **Auth Client** — performs client-credentials and refresh-token exchanges.
- **Machine ID Service** — maintains a stable local client identity.
- **Machine Info Persistence** — preserves registration information across reinstall operations.
- **Shared Token Service** — stores the encrypted token used by connected tools.
- **Token Refresh Run Manager** — refreshes access tokens before expiration.

### Messaging and Command Processing

These components connect the client to the OpenFrame control plane:

- **Nats Connection Manager** — establishes and replaces the client’s NATS connection and exposes connection lifecycle notifications.
- **Nats Message Publisher** — serializes and publishes messages through core NATS or JetStream.
- **Listener Command Core** — defines command-handler contracts, delivery recovery, and subscription lifecycle.
- **Listener Command Handlers** — dispatches feature-flag, tool, package, update, and uninstall commands.
- **Listener Execution** — receives execution messages, acknowledges them, invokes the execution service, and publishes results.
- **Listener Remote Access** — reacts to remote-access events and ensures the chat tool is available.
- **Delivery Results Service** — publishes command and operation outcomes.
- **Result Store Core** — durably journals work and stores outbound results.
- **Result Store Ledger** — tracks delivery state and restart recovery.
- **Result Outbox Run Manager** — retries durable results until successful publication.

```mermaid
sequenceDiagram
    participant Backend as OpenFrame Gateway
    participant Nats as NATS Connection Manager
    participant Listener as Command Listener
    participant Service as Client Service
    participant Results as Delivery Results Service

    Backend->>Nats: Publish command
    Nats->>Listener: Deliver machine-scoped message
    Listener->>Service: Dispatch accepted command
    Service-->>Listener: Return operation outcome
    Listener->>Results: Record delivery result
    Results->>Nats: Publish result
    Nats-->>Backend: Deliver result
```

### Tool and Package Operations

These components manage software installed on the endpoint:

- **Tool Installation Service** — installs standard tools, service tools, and GUI applications.
- **Tool Agent Update Service** — updates tool agents and their assets.
- **Tool Uninstall Service** — removes installed tools and related state.
- **Tool Run Manager** — supervises tool processes and restarts eligible tools.
- **Tool Restart Service** — performs guarded tool restarts.
- **Tool Kill Service** — stops tool processes and service-managed tools.
- **Tool Ops** — prevents conflicting operations for the same tool.
- **Installed Tools Service** — persists installed-tool records.
- **Tool Connection Service** — persists tool-agent connection state.
- **Tool Connection Processing Manager** — resolves tool identities and publishes connection information.
- **Package Manager Core** — identifies supported package managers and their capabilities.
- **Package Manager Package Update** — coordinates durable package-update orders.
- **Package Manager Adopt** — adopts existing package installations where supported.
- **Platform Tool Updater Core** — coordinates safe tool updates and installation-mode migrations.

### Execution and Remote Access

These components execute scripts and support local chat or remote-access workflows:

- **Execution Service** — converts execution requests into platform-specific process operations.
- **Executor Core** — defines shared privilege, script, and execution-result contracts.
- **Executor Unix** — executes scripts through temporary Unix shell files.
- **Executor Windows** — executes PowerShell and Command Prompt scripts.
- **Remote Access Client** — updates the device remote-access mode through an authenticated HTTP request.
- **Remote Access Mode Service** — applies pending installation-time remote-access configuration.
- **Chat Channel Service** — provides a validated local handoff channel for the installed chat application.
- **Platform Chat Channel macOS** — implements Unix-socket communication and peer validation.
- **Platform Chat Channel Windows** — implements secured named-pipe communication and caller validation.

### Logging, Metrics, and Reporting

These components provide observability and device reporting:

- **Logging Core** — initializes tracing, file logging, JSON logging, metrics, and optional log shipping.
- **Logging Parser** — converts client and tool log lines into structured entries.
- **Logging Source** — reads local log files and tracks durable offsets.
- **Logging Rotation** — compresses and truncates completed log files.
- **Logging Shipping** — batches log messages for HTTP delivery.
- **Logging NATS Streaming** — publishes log batches through NATS JetStream.
- **Logging Metrics** — records metrics from tracing events.
- **Machine Heartbeat Publisher** and **Machine Heartbeat Run Manager** — publish periodic machine liveness messages.
- **Machine Timezone Publisher** and **Machine Timezone Run Manager** — report timezone changes.
- **Hostname Report Publisher** — reports the current hostname.
- **OS Info Report Publisher** — publishes operating-system version information.
- **OS Updates Report Run Manager** — schedules operating-system update inventory reports.
- **OS Updates Report Publisher** — publishes acknowledged operating-system update reports.
- **Package Manager Report Publisher** — reports local package-manager availability.

### Platform and Lifecycle Services

Platform components isolate operating-system differences from higher-level client workflows:

- **Platform Directories** — resolves application, log, secured, tool, and update paths.
- **Platform Permissions** — handles privilege checks and filesystem permissions.
- **Platform System Service** — controls the installed client service.
- **Platform Binary Writer** — writes and replaces executable files safely.
- **Platform Binary Version** — reads the version reported by a client binary.
- **Platform Process Snapshot** — inspects running processes.
- **Platform File Lock** — diagnoses Windows file locks.
- **Platform App Bundle** — reads macOS application-bundle metadata.
- **Platform Dmg Extractor** — extracts macOS DMG assets.
- **Platform App Close** — closes and reopens applications during updates.
- **Platform Updater Launcher** — hands updates to detached, platform-specific updater processes.
- **Platform Update Scripts** — supplies macOS and Windows update transactions.
- **Platform Uninstall** — coordinates platform-aware client removal.
- **Platform Windows Cleanup** — removes a running Windows client after process exit.
- **Platform User Session macOS** — launches GUI applications in the active user session.

### Diagnostics and Recovery

These components help validate and repair client state:

- **Doctor Core** — orchestrates preinstallation, authentication, and health checks.
- **Doctor Checks** — probes permissions, directories, disk capacity, DNS, TLS, WebSocket connectivity, proxy configuration, and runtime prerequisites.
- **Doctor Healing** — deduplicates and executes supported remediation actions.
- **Doctor Healing WebView2** — installs and verifies Microsoft WebView2 on Windows.
- **Deactivation Service** — responds to sustained gateway deactivation signals and coordinates suspension or self-uninstallation.
- **Last Known Good Service** — preserves a verified client binary and boot state.
- **Update State Service** — persists client update progress.
- **Update Handler Service** — reconciles update state after restart and handles rollback.
- **Update Cleanup Service** — removes obsolete update artifacts.
- **Utils Failure Log Backoff** — reduces repeated failure logging without changing retry behavior.
- **Utils In Progress** and **Utils Latch** — provide lightweight synchronization primitives.
- **Utils Timed Permit Pool** — bounds blocking operations and their timeouts.

## Data and Control Flow

```mermaid
flowchart TD
    Install["Installation Inputs"] --> Initial["Initial Configuration Service"]
    Initial --> Registration["Agent Registration Service"]
    Registration --> Auth["Agent Auth Service"]
    Auth --> Nats["NATS Connection Manager"]

    Nats --> Commands["Command and Execution Listeners"]
    Commands --> Tools["Tool and Package Services"]
    Commands --> Scripts["Execution Service"]

    Tools --> Platform["Platform Adapters"]
    Scripts --> Platform
    Platform --> Host["Managed Endpoint"]

    Host --> Reports["Logs, Heartbeats, and Device Reports"]
    Reports --> Nats
    Nats --> Backend["OpenFrame Control Plane"]
```

## Core Components Documentation

The supplied component documentation provides detailed references for the primary Openframe Client Core areas:

- [Core Client Structs](#core-runtime-areas)
- [CLI Entrypoint](#core-runtime-areas)
- [NATS Connection Manager](#messaging-and-command-processing)
- [NATS Message Publisher](#messaging-and-command-processing)
- [Agent Auth Service](#configuration-identity-and-authentication)
- [Agent Registration Service](#configuration-identity-and-authentication)
- [Execution Service](#execution-and-remote-access)
- [Tool Run Manager](#tool-and-package-operations)
- [Tool Installation Service](#tool-and-package-operations)
- [Platform Tool Updater Core](#tool-and-package-operations)
- [Doctor Core](#diagnostics-and-recovery)
- [Logging Core](#logging-metrics-and-reporting)
- [Result Store Core](#messaging-and-command-processing)
- [Service Core](#core-runtime-areas)

The verified upstream implementation is maintained in OpenFrame OSS Library, including the client source tree at `clients/openframe-client/src`. Component documentation links supplied for this module reference the corresponding OpenFrame OSS Library source files and revisions.

## Runtime Boundary

Openframe Client Core is primarily an endpoint runtime library rather than a standalone tenant API. OpenFrame OSS Tenant packages and deploys the client application together with the surrounding OpenFrame services. The core communicates with the platform through authenticated HTTP APIs and machine-scoped NATS messaging while using local files, operating-system services, and platform APIs to manage endpoint state.