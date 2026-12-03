# Openframe Client Core

## Purpose

Openframe Client Core is the Rust client-agent foundation used by the OpenFrame client application. It is supplied through the `openframe_agent_lib` Cargo artifact at version `0.1.0` and integrates client configuration, authentication, registration, messaging, execution, logging, diagnostics, platform operations, tool management, updates, and lifecycle services.

The module is implemented in the OpenFrame OSS Library and consumed by this tenant repository rather than duplicated locally. Its primary source area is:

`openframe-oss-lib/clients/openframe-client/src`

Openframe Client Core acts as the client composition root. It connects platform adapters and persistence services to asynchronous listeners, command handlers, NATS messaging, authentication flows, tool management, and update orchestration.

## Architecture Overview

```mermaid
flowchart LR
    App["OpenFrame Client Application"] --> Cli["CLI Entrypoint"]
    Cli --> Runtime["Client Runtime"]
    Runtime --> Config["Configuration and Identity"]
    Runtime --> Auth["Authentication and Registration"]
    Runtime --> Messaging["NATS Messaging"]
    Runtime --> Listeners["Command and Event Listeners"]
    Runtime --> Services["Client Services"]
    Runtime --> Platform["Platform Adapters"]
    Runtime --> Logging["Logging and Metrics"]
    Services --> Tools["Tool Management"]
    Services --> Updates["Client and Tool Updates"]
    Services --> Execution["Script Execution"]
    Services --> Diagnostics["Doctor Diagnostics"]
    Messaging --> Backend["OpenFrame Backend"]
```

## Runtime Composition

```mermaid
flowchart TD
    Config["Initial and Agent Configuration"] --> Auth["Agent Auth Service"]
    Auth --> Token["Shared Token and Token Refresh Services"]
    Token --> Nats["NATS Connection Manager"]
    Nats --> Publisher["NATS Message Publisher"]
    Nats --> Listeners["Execution and Command Listeners"]
    Listeners --> Handlers["Command Handlers"]
    Handlers --> Tools["Tool Installation and Update Services"]
    Handlers --> Packages["Package Manager Services"]
    Listeners --> Execution["Execution Service"]
    Execution --> Executor["Unix or Windows Executor"]
    Services["Client Services"] --> Platform["Platform Services"]
    Platform --> Host["Operating System"]
```

## Core Components

The module is organized into the following functional areas:

- **CLI and Runtime:** `cli-entrypoint`, `core-client-structs`, `service-core`, and `service-adapter` define startup, command dispatch, service lifecycle, and runtime composition.
- **Configuration and Identity:** `config-core`, `model-initial-configuration`, `model-agent-configuration`, `initial-configuration-service`, `agent-configuration-service`, `machine-id-service`, and machine-information persistence manage local identity and credentials.
- **Authentication and Registration:** `auth-client`, `agent-auth-service`, `registration-client`, `agent-registration-service`, `registration-processor`, and `initial-authentication-processor` coordinate enrollment and token acquisition.
- **Messaging and Delivery:** `nats-connection-manager`, `nats-message-publisher`, `listener-command-core`, `listener-command-handlers`, `delivery-results-service`, `result-store-core`, and `result-outbox-run-manager` provide message transport, command processing, durable results, and recovery.
- **Execution:** `model-execution`, `execution-service`, `executor-core`, `executor-unix`, and `executor-windows` normalize and execute remote scripts.
- **Tool and Package Management:** tool installation, update, restart, uninstall, process control, package-manager discovery, package adoption, package updates, and connection-processing services manage client-side software.
- **Updates and Recovery:** client update services, update state, last-known-good handling, cleanup, platform binary writers, and updater launchers support safe self-update and rollback.
- **Diagnostics and Monitoring:** `doctor-core`, `doctor-checks`, `doctor-healing`, `monitoring-permissions`, and system-information components validate and repair client prerequisites.
- **Logging and Metrics:** `logging-core`, `logging-parser`, `logging-source`, `logging-rotation`, `logging-nats-streaming`, `logging-shipping`, and `logging-metrics` provide local collection, normalization, rotation, metrics, and remote delivery.
- **Platform Services:** directory, permission, service, process, user-session, filesystem, TLS, Windows, macOS, and operating-system update modules isolate host-specific behavior.

## Core Components Documentation

The detailed component documentation covers the following key areas:

- [Core Client Structs](#core-client-structs)
- [Authentication and Registration](#authentication-and-registration)
- [Messaging and Delivery](#messaging-and-delivery)
- [Execution](#execution)
- [Tool and Package Management](#tool-and-package-management)
- [Updates and Recovery](#updates-and-recovery)
- [Diagnostics and Monitoring](#diagnostics-and-monitoring)
- [Logging and Metrics](#logging-and-metrics)
- [Platform Services](#platform-services)

These component pages describe responsibilities, ownership, boundaries, collaborators, and runtime behavior for the corresponding Openframe Client Core subsystems.

## Ownership and Dependencies

Openframe Client Core is maintained in the OpenFrame OSS Library and consumed by the OpenFrame OSS Tenant client application. The tenant ecosystem records the related Rust artifact as `openframe_agent_lib` version `0.1.0`; the client’s OpenFrame OSS Library Maven dependencies are pinned to version `7.0.11`.