# Openframe Client Java Core

## Purpose

Openframe Client Java Core is the shared Java module that supplies the runtime capabilities of the OpenFrame Client service. It is implemented in the OpenFrame OSS Library and consumed by this repository's `openframe-client` application.

The module coordinates:

- Agent registration, authentication, and lifecycle management.
- Device configuration, feature flags, and client updates.
- RMM scheduling, execution, delivery, and recovery.
- NATS, NATS JetStream, and Kafka message processing.
- Package adoption, package updates, and operating-system update reporting.
- Tool installation, connection, restart, and removal workflows.
- Platform-specific execution, permissions, filesystem, process, and update operations.
- Logging, metrics, health checks, and diagnostic healing.

The module contains **94 documented component groups** and approximately **873 source components** under:

```text
openframe-oss-lib/openframe-client/src
```

The Java service consumes the OpenFrame OSS Library at version `7.0.11`.

## Architecture Overview

Openframe Client Java Core is organized as a layered client runtime. Transport adapters receive requests and events, application services coordinate workflows, domain models carry state, and platform modules perform operating-system-specific work.

```mermaid
flowchart LR
    App["OpenFrame Client Application"] --> Transport["Transport and Listener Components"]
    Transport --> Services["Client and RMM Services"]
    Services --> Models["Client, Device, Tool, and Update Models"]
    Services --> Data["Repositories and External Services"]
    Services --> Platform["Platform and Execution Components"]
    Services --> Messaging["NATS, JetStream, and Kafka Publishers"]
    Messaging --> Transport
```

The module is not deployed independently. The application entry point in `openframe/services/openframe-client/src/main/java/com/openframe/client` assembles the library components into the OpenFrame Client service.

## Runtime Data Flow

```mermaid
sequenceDiagram
    participant Agent as OpenFrame Client Agent
    participant Listener as Client Listener
    participant Service as Core Service
    participant Store as Persistence Layer
    participant Bus as Messaging Layer
    participant Platform as Platform Adapter

    Agent->>Listener: Registration, heartbeat, result, or status event
    Listener->>Service: Validated typed message
    Service->>Store: Read or update device state
    Service->>Platform: Execute local operation when required
    Platform-->>Service: Operation result
    Service->>Store: Persist outcome and lifecycle state
    Service->>Bus: Publish status, delivery, or event-log message
    Bus-->>Listener: Follow-up command or result event
```

## Repository Structure

| Area | Component Groups | Role |
| --- | ---: | --- |
| `cli-entrypoint`, `banner-printing` | 2 | Starts the client process and provides command-line presentation. |
| `core-client-structs`, `models-*` | 30+ | Defines client, agent, device, delivery, execution, package, tool, and update contracts. |
| `auth-client`, `agent-auth-service`, `shared-token-service`, `token-refresh-run-manager` | 4+ | Handles client credentials, access tokens, refresh tokens, and authentication state. |
| `registration-client`, `agent-registration-service`, `registration-processor` | 3+ | Registers agents, creates machine identity, and initializes client state. |
| `http-client-factory`, `tool-api-client`, `remote-access-client` | 3 | Provides outbound HTTP and tool-facing client integrations. |
| `listener-*` | 10+ | Consumes commands, execution results, remote-access events, delivery messages, and package status updates. |
| `service-core`, `service-adapter`, `*-service` | 50+ | Coordinates configuration, registration, execution, delivery, RMM, tool, update, and lifecycle workflows. |
| `executor-*` | 3 | Provides shared, Unix, and Windows command-execution behavior. |
| `doctor-*` | 4+ | Performs diagnostics, repairs, and WebView2 healing where applicable. |
| `logging-*`, `metrics-init`, `metrics` | 40+ | Collects, rotates, parses, publishes, and measures client runtime data. |
| `platform-*` | 30+ | Encapsulates operating-system, filesystem, process, permissions, service, updater, and user-session operations. |
| `utils-*`, `system-info` | 20+ | Provides reusable filesystem, retry, locking, timing, version, and system-information utilities. |

## Core Component Documentation

The following component groups represent the primary documentation areas for Openframe Client Java Core.

### Config

Provides Spring configuration for password encoding, Redis-backed ShedLock coordination, and conditional Kafka delivery listeners.

### Controller

Provides the HTTP boundary for agent registration, reinstallation, uninstallation, client-token issuance, and agent log-key retrieval.

### Feature Flags Datafetcher

Exposes client feature flags through a GraphQL query and converts internal configuration values into response objects.

### DTO

Defines request and event data contracts, including client creation requests and machine metrics messages.

### Core Listeners

Consumes machine, user, tool, and delivery events from NATS and delegates validated messages to application services.

### Delivery Listeners

Handles Kafka delivery-dispatch messages and NATS JetStream delivery results, preserving delivery identity and processing state.

### Package Adopt Listeners

Consumes package-adoption status events and reconciles them with persisted adoption requests and delivery outcomes.

### Package Update Listeners

Processes package-update status events, updates per-device and request-level state, and coordinates eligible automatic-update retries.

### RMM Listeners

Consumes command results, script results, software results, OS-update reports, package-manager reports, and device-online events.

### Metrics

Exposes Micrometer gauges for pending device-online dispatch records and the configured dispatch batch size.

### Publisher

Publishes client event logs to the configured Kafka topic through the tenant Kafka producer.

### Scheduler

Coordinates recurring dispatch, execution, reconciliation, retry, recovery, package-adoption, host-facts, and tool-support jobs.

### Device Lifecycle Service

Promotes eligible devices from `PENDING` to `MANAGED` after heartbeat and required-tool conditions are satisfied.

### Agent Registration Services

Initializes newly registered machines by creating identity, assigning tags, delivering configuration, and starting integrated-tool installation.

### Agent Registration Processors

Provides the post-registration extension point and a default processor for registration follow-up behavior.

### Agent Registration Transformers

Normalizes Fleet MDM and MeshCentral agent identifiers into canonical tool identifiers used by registration and connection workflows.

### Auth Services

Generates access and refresh tokens, guards token issuance for deleted or blocked machines, and records failed authentication attempts.

### RMM Services

Coordinates device eligibility, schedule evaluation, script and software delivery, package-manager setup, and execution reliability state.

### OS Update Services

Stores device OS state, reconciles pending updates, maintains update history, classifies updates, and publishes update events.

### OS Update Parsers

Converts device OS-update reports into normalized update, pending-update, state, and history documents while tolerating platform-specific differences.

### RMM Watchdog Services

Reconstructs and republishes incomplete RMM deliveries through channel-specific recovery strategies.

## Component Relationships

```mermaid
flowchart TD
    Registration["Agent Registration"] --> Auth["Authentication and Token Services"]
    Registration --> Configuration["Configuration and Feature Flags"]
    Auth --> Device["Device Lifecycle"]
    Configuration --> Device
    Device --> Rmm["RMM Services"]
    Rmm --> Delivery["Delivery Listeners and Publishers"]
    Delivery --> Execution["Execution and Tool Services"]
    Execution --> Platform["Platform Adapters and Executors"]
    Platform --> Results["Result and Status Messages"]
    Results --> Rmm
    Results --> Updates["OS and Package Update Services"]
    Updates --> Reporting["Metrics and Event Logging"]
```

## Operational Boundaries

Openframe Client Java Core relies on the surrounding OpenFrame runtime for persistence, tenant configuration, messaging infrastructure, and external service integrations. In this repository, those runtime dependencies are supplied through the OpenFrame Client application and deployment configuration.

The module uses:

- NATS for client commands, results, and operational events.
- NATS JetStream for durable report and status processing.
- Kafka for selected delivery and event-log flows.
- MongoDB and Redis through the tenant's shared data configuration.
- Platform-specific adapters for Linux, macOS, and Windows behavior.

The module therefore acts as the client-side orchestration layer between the OpenFrame control plane, messaging infrastructure, persistent state, and the managed endpoint.