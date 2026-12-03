# Openframe Client Core Java

## Purpose

Openframe Client Core Java is the Java client-service module that provides the runtime foundation for OpenFrame client enrollment, authentication, messaging, remote monitoring and management, software delivery, device lifecycle operations, scheduling, logging, metrics, and platform integration.

The module is supplied by the `com.openframe.oss:openframe-client-core` Maven artifact at version `7.0.11`. In this repository, it is consumed by the `openframe-client` service.

The module contains 94 documented component groups and 873 indexed components under:

`openframe-oss-lib/openframe-client-core/src/main/java/com/openframe/client`

## Architecture Overview

Openframe Client Core Java is organized as a layered client runtime:

```mermaid
flowchart TD
    Entry["Client Service Entry Point"] --> Controller["Controllers and Datafetchers"]
    Controller --> Auth["Authentication and Registration"]
    Auth --> Services["Client and RMM Services"]
    Services --> Scheduling["Schedulers and Run Managers"]
    Services --> Listeners["NATS, JetStream, and Kafka Listeners"]
    Services --> Publishing["Publishers and Messaging"]
    Services --> Models["Domain Models and DTOs"]
    Services --> Platform["Platform and Execution Abstractions"]
    Services --> Persistence["Repositories and State Services"]
    Listeners --> Services
    Scheduling --> Services
    Services --> External["OpenFrame APIs and Agent Runtime"]
```

The module separates transport handling from client-domain processing. Controllers, listeners, and datafetchers accept external requests or events, while services coordinate registration, device state, execution, delivery, and reporting workflows. Platform abstractions isolate operating-system-specific behavior for Unix, Windows, and macOS environments.

## Runtime Data Flow

```mermaid
flowchart LR
    Agent["OpenFrame Agent"] --> Nats["NATS and JetStream"]
    Agent --> Kafka["Kafka Delivery Channels"]
    Nats --> Listeners["Client Event Listeners"]
    Kafka --> Delivery["Delivery Listeners"]
    Listeners --> Services["Client Services"]
    Delivery --> Services
    Services --> State["Device, Tool, Package, and Execution State"]
    Services --> Publisher["NATS and Kafka Publishers"]
    Publisher --> Agent
    Services --> Metrics["Metrics and Event Logs"]
```

## Core Component Areas

### Client Entry Points

- **Controller** — exposes client authentication, registration, reinstallation, uninstallation, and log-key endpoints.
- **Datafetcher** — exposes client feature flags through GraphQL.
- **DTO** — defines transport models such as `CreateClientRequest` and `MetricsMessage`.
- **Config** — assembles Spring Security, scheduling, ShedLock, and conditional Kafka listener infrastructure.

### Authentication and Registration

- **Auth Services** — issues access and refresh tokens, guards machine-token issuance, and records authentication failures.
- **Agent Registration Services** — sends feature flags and update configuration, installs integrated tools, creates machine identifiers, and assigns device tags.
- **Agent Registration Processors** — provides the post-registration processing extension point.
- **Agent Registration Transformers** — normalizes Fleet MDM and MeshCentral agent identifiers.
- **Device Lifecycle Service** — promotes eligible devices from pending to managed status after first connection requirements are satisfied.

### Messaging and Event Processing

- **Core Listeners** — processes connectivity, heartbeat, machine inventory, installed-agent, tool-connection, and tool-uninstall events.
- **Delivery Listeners** — receives Kafka delivery commands and NATS JetStream delivery results.
- **RMM Listeners** — processes execution results, acknowledgements, operating-system update reports, package-manager reports, and device-online events.
- **Package Adopt Listeners** — reconciles package-adoption status with package-update requests.
- **Package Update Listeners** — processes package-update status, retry, and delivery-failure events.
- **Publisher** — publishes command-result and event-log messages to the configured Kafka transport.

### RMM and Update Processing

- **RMM Services** — coordinates device eligibility, schedules, script execution, software dispatch, package-manager bootstrapping, reconnect handling, and delivery persistence.
- **RMM Watchdog Services** — republishes recoverable scheduled-script and software-delivery messages.
- **OS Update Services** — reconciles operating-system state, pending updates, installation history, and device-facing update projections.
- **OS Update Parsers** — normalizes platform-specific update reports and preserves tenant and device context.
- **Scheduler** — runs recurring dispatch, retry, cleanup, synchronization, and operating-system support tasks.
- **Metrics** — exposes Micrometer gauges for device-online dispatch processing.

## Repository Structure

The module is organized into the following major areas:

- **Entry and Configuration:** `config`, `controller`, `datafetcher`, `dto`
- **Authentication and Enrollment:** `auth-services`, `agent-registration-services`, `agent-registration-processors`, `agent-registration-transformers`
- **Messaging:** `core-listeners`, `delivery-listeners`, `rmm-listeners`, `publisher`
- **RMM and Software Management:** `rmm-services`, `rmm-watchdog-services`, `osupdate-services`, `osupdate-parsers`, `package-adopt-listeners`, `package-update-listeners`
- **Operations:** `scheduler`, `metrics`, device lifecycle processing
- **Client Runtime Foundation:** platform adapters, execution services, logging, configuration, models, utilities, and service components

The complete indexed structure also includes client models, platform integrations, doctor and healing workflows, tool installation and update services, logging and metrics pipelines, command listeners, executors, remote-access support, and shared utilities.

## Core Components Documentation

The repository structure provides component-level documentation for these Openframe Client Core Java areas:

- [Config](#config)
- [Controller](#controller)
- [Datafetcher](#datafetcher)
- [DTO](#dto)
- [Core Listeners](#core-listeners)
- [Delivery Listeners](#delivery-listeners)
- [Package Adopt Listeners](#package-adopt-listeners)
- [Package Update Listeners](#package-update-listeners)
- [RMM Listeners](#rmm-listeners)
- [Metrics](#metrics)
- [Publisher](#publisher)
- [Scheduler](#scheduler)
- [Device Lifecycle Service](#device-lifecycle-service)
- [Agent Registration Services](#agent-registration-services)
- [Agent Registration Processors](#agent-registration-processors)
- [Agent Registration Transformers](#agent-registration-transformers)
- [Auth Services](#auth-services)
- [RMM Services](#rmm-services)
- [OS Update Services](#os-update-services)
- [OS Update Parsers](#os-update-parsers)
- [RMM Watchdog Services](#rmm-watchdog-services)

These component documents describe the responsibilities, runtime context, architecture, and implementation boundaries of the corresponding areas. The module-level overview should be read together with those component documents when tracing a client workflow from an incoming event or request through service orchestration and outbound messaging.