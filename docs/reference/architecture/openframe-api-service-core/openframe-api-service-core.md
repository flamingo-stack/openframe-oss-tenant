# Openframe Api Service Core

## Purpose

Openframe Api Service Core is the shared Spring service layer for the OpenFrame API. It is supplied by the `com.openframe.oss:openframe-api-service-core` Maven artifact at version `7.0.11` and runs in this repository's `openframe-api` service.

The module provides the API service's:

- Spring configuration and security integration.
- REST controllers and GraphQL data fetchers.
- GraphQL DataLoaders and Relay node resolution.
- Transport-oriented DTOs and validation contracts.
- Tenant-domain resolution from gateway request headers.
- Agent-key, package-search, and post-processing service abstractions.
- Integration points for application services, repositories, messaging, and external providers.

The module contains 102 components under:

```text
openframe-oss-lib/openframe-api-service-core/src/main/java/com/openframe/api
```

## Architecture Overview

Openframe Api Service Core acts as the transport and orchestration boundary between gateway traffic and the broader OpenFrame service and data layers.

```mermaid
flowchart LR
    Client["API or GraphQL Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Security["API Security and Tenant Context"]
    Security --> Rest["REST Controllers"]
    Security --> GraphQL["GraphQL Data Fetchers"]
    GraphQL --> Loaders["GraphQL DataLoaders and Relay"]
    Rest --> Services["Application Services"]
    GraphQL --> Services
    Services --> Repositories["Repositories and Data Services"]
    Services --> Messaging["Messaging and Agent Workflows"]
    Services --> External["External Providers"]
    Rest --> Dto["API DTOs"]
    GraphQL --> Dto
```

### Request Flow

```mermaid
sequenceDiagram
    participant Client as API Client
    participant Gateway as OpenFrame Gateway
    participant Api as Openframe Api Service Core
    participant Service as Application Service
    participant Data as Repository or Provider

    Client->>Gateway: Send authenticated request
    Gateway->>Api: Route request with tenant context
    Api->>Api: Resolve principal and validate input
    Api->>Service: Delegate operation
    Service->>Data: Read or update domain data
    Data-->>Service: Return domain result
    Service-->>Api: Return application result
    Api-->>Client: Serialize REST or GraphQL response
```

## Core Components

### Api Config

Provides Spring configuration for password hashing, outbound HTTP clients, authentication principal resolution, gateway-backed security, OAuth client initialization, and GraphQL scalar coercion.

### Api Controllers

Defines the HTTP boundary for tenant administration, agent credentials, device operations, content operations, and health-related endpoints. Controllers validate transport inputs, delegate to application services, and produce HTTP responses.

### Api Datafetchers

Implements the GraphQL query, mutation, and field-resolution layer. Data fetchers handle input validation, Relay identifier conversion, pagination, sorting, authorization context, and delegation to domain services.

### Api Datafetchers Rmm

Provides GraphQL resolvers for remote monitoring and management capabilities, including command execution, operating-system updates, scripts, software management, and nested device-related resources.

### Api Dataloaders

Provides request-scoped batching adapters for GraphQL field resolution. DataLoaders aggregate related-object lookups and preserve the order of requested keys to reduce repeated service and repository calls.

### Api Dto

Defines transport-oriented request, response, filter, sorting, OAuth, OpenID Connect, audit, invitation, and organization payloads used by REST and GraphQL interfaces.

### Api Relay

Connects GraphQL Relay global identifiers and node types to application services and repositories. It also resolves polymorphic GraphQL types such as assignable targets.

### Api Domain Validation

Defines the domain-existence validation contract and its default permissive implementation. Applications can replace the default behavior with tenant-specific validation logic.

### Api Agentkey Services

Provides provider-neutral strategies for reading and rotating agent registration keys and log keys while keeping key-specific lifecycle behavior behind a common contract.

### Api Packagesearch Services

Provides a common package-search abstraction across Homebrew, Chocolatey, and Windows Package Manager. Provider-specific clients return shared package-search models to the API layer.

### Api Processor Services

Provides default post-processing extension points for API lifecycle events. The implementations are safe defaults that can be replaced by application-specific Spring beans.

### Api Tenant Domain Provider

Reads the gateway-supplied `X-Tenant-Domain` request header and exposes the current tenant domain to API components through a request-aware provider contract.

## Repository Structure

```text
openframe-oss-lib/
└── openframe-api-service-core/
    └── src/main/java/com/openframe/api/
        ├── api-config/
        ├── api-controllers/
        │   ├── agent_credentials/
        │   ├── identity_and_tenant_administration/
        │   ├── device_and_agent_operations/
        │   └── content_and_operations/
        ├── api-datafetchers/
        ├── api-datafetchers-rmm/
        ├── api-dataloaders/
        │   └── batch-lookups/
        ├── api-dto/
        │   ├── audit/
        │   ├── force/
        │   ├── invitation/
        │   ├── oauth/
        │   ├── oidc/
        │   └── organization/
        ├── api-relay/
        ├── api-domain-validation/
        ├── api-agentkey-services/
        ├── api-packagesearch-services/
        │   └── package_manager_clients/
        ├── api-processor-services/
        └── api-tenant-domain-provider/
```

## Component Documentation References

The core component documentation is organized around the following module areas:

- [Api Config](#api-config)
- [Api Controllers](#api-controllers)
- [Api Datafetchers](#api-datafetchers)
- [Api Datafetchers Rmm](#api-datafetchers-rmm)
- [Api Dataloaders](#api-dataloaders)
- [Api Dto](#api-dto)
- [Api Relay](#api-relay)
- [Api Domain Validation](#api-domain-validation)
- [Api Agentkey Services](#api-agentkey-services)
- [Api Packagesearch Services](#api-packagesearch-services)
- [Api Processor Services](#api-processor-services)
- [Api Tenant Domain Provider](#api-tenant-domain-provider)

These component areas describe the responsibilities and boundaries of the module's 102 implementation components. Runtime behavior is completed by the tenant service configuration and the shared OpenFrame data, security, messaging, and gateway modules.