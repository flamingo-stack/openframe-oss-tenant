# Openframe Api Service Core

## Purpose

Openframe Api Service Core is the primary application-service module for the OpenFrame API. It is published as the Maven artifact `com.openframe.oss:openframe-api-service-core:1.0.0-SNAPSHOT` and consumed from the OpenFrame OSS Library at version `7.0.11`.

Within this repository, the module runs in the `openframe-api` service. It provides the API's Spring configuration, REST controllers, GraphQL data fetchers, request contracts, DataLoader integrations, Relay support, tenant-domain resolution, package search, agent-key operations, and lifecycle processors.

The module contains **102 components** under:

`openframe-oss-lib/openframe-api-service-core/src/main/java/com/openframe/api`

## Architecture Overview

Openframe Api Service Core acts as the application boundary between external API clients, shared OpenFrame services, and persistence or messaging infrastructure.

```mermaid
flowchart LR
    Client["REST or GraphQL Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> ApiApp["openframe-api Service"]
    ApiApp --> Config["API Configuration"]
    ApiApp --> Controllers["API Controllers"]
    ApiApp --> Fetchers["GraphQL Data Fetchers"]
    Controllers --> Contracts["API DTOs and Contracts"]
    Fetchers --> Contracts
    Fetchers --> Loaders["API DataLoaders"]
    Fetchers --> Relay["API Relay"]
    Controllers --> Services["Application Services"]
    Fetchers --> Services
    Services --> Data["Data and Repository Modules"]
    Services --> Messaging["Messaging and Integration Services"]
```

## Request and Data Flow

REST requests are handled by API controllers, while GraphQL requests are routed through DGS data fetchers. Both entry points use shared contracts and delegate domain behavior to application services.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant A as API Service
    participant E as API Entry Point
    participant S as Application Service
    participant D as Data or Messaging Layer

    C->>G: Send REST or GraphQL request
    G->>A: Forward authenticated request
    A->>E: Route to controller or data fetcher
    E->>S: Validate input and invoke service
    S->>D: Read data or publish operation
    D-->>S: Return result
    S-->>E: Return domain response
    E-->>C: Serialize API response
```

## Core Component Documentation

The module's component documentation is organized into the following areas:

| Component Documentation | Responsibility |
| --- | --- |
| **API Config** | Configures Spring beans, security integration, password hashing, HTTP clients, OAuth initialization, authentication argument resolution, and GraphQL scalar handling. |
| **API Controllers** | Defines the REST boundary for credentials, users, devices, organizations, invitations, SSO, knowledge-base resources, client configuration, and health checks. |
| **API Datafetchers** | Exposes the tenant-facing GraphQL queries, mutations, and field resolvers. |
| **API Datafetchers RMM** | Provides GraphQL operations for command execution, operating-system updates, software management, and vulnerability information. |
| **API Dataloaders** | Batches and caches request-scoped relationship and entity lookups for GraphQL field resolution. |
| **API DTO and Contracts** | Defines typed request, response, filtering, sorting, authentication, OAuth, and OpenID Connect contracts. |
| **API Relay** | Integrates GraphQL Relay node loading and resolves polymorphic assignment targets. |
| **API Domain Validation** | Supplies the domain-existence validation contract and its conditional default implementation. |
| **API Agentkey Services** | Provides strategy-based access to registration-agent and log-agent key operations. |
| **API Packagesearch Services** | Adapts Homebrew, Chocolatey, and WinGet package catalogs to a common package-search interface. |
| **API Processor Services** | Provides default lifecycle processors for agent-registration secrets, invitations, SSO configuration, and users. |
| **API Tenant Domain Provider** | Reads the gateway-provided tenant domain from the current request context. |

## Component Relationships

```mermaid
flowchart TD
    Config["API Config"] --> Controllers["API Controllers"]
    Config --> Fetchers["API Datafetchers"]
    Config --> Security["Security and Tenant Context"]

    Controllers --> Contracts["API DTO and Contracts"]
    Controllers --> AgentKeys["API Agentkey Services"]
    Controllers --> PackageSearch["API Packagesearch Services"]
    Controllers --> Processors["API Processor Services"]

    Fetchers --> Rmm["API Datafetchers RMM"]
    Fetchers --> Loaders["API Dataloaders"]
    Fetchers --> Relay["API Relay"]
    Fetchers --> Contracts

    Security --> DomainValidation["API Domain Validation"]
    Security --> TenantProvider["API Tenant Domain Provider"]

    Controllers --> Services["Shared Application Services"]
    Fetchers --> Services
    Rmm --> Services
    Loaders --> Services
```

## Runtime Ownership

The module is implemented in the OpenFrame OSS Library and consumed by this repository's `openframe-api` application. The tenant repository supplies the application entry point and deployment configuration, while Openframe Api Service Core supplies the API behavior and integration components.

The module works with other OpenFrame OSS Library artifacts, including shared API contracts, security, data, MongoDB, Redis, and service-core modules. Its deployed API traffic is routed through `openframe-gateway`.