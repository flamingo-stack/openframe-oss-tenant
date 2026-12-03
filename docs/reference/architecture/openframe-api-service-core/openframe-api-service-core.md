# Openframe Api Service Core

## Purpose

Openframe Api Service Core is the shared Java service layer for the OpenFrame API. It provides the Spring configuration, REST controllers, GraphQL data-fetching layer, API contracts, domain validation, authentication-related services, package search services, and tenant-aware request handling used by the `openframe-api` application.

The module is published as:

- **Maven artifact:** `com.openframe.oss:openframe-api-service-core`
- **Version:** `7.0.11`
- **Source path:** `openframe-oss-lib/openframe-api-service-core/src/main/java/com/openframe/api`
- **Runtime application:** `openframe/services/openframe-api`
- **Component count:** 102

The module integrates with shared OpenFrame data, security, core, and repository libraries. It supplies application behavior while the tenant repository provides service assembly and deployment configuration.

## Architecture Overview

Openframe Api Service Core sits between external API clients, the gateway, and the shared domain and persistence services.

```mermaid
flowchart LR
    Client["API Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Api["OpenFrame API Application"]
    Api --> Core["Openframe Api Service Core"]
    Core --> Rest["REST Controllers"]
    Core --> Graphql["GraphQL Datafetchers"]
    Core --> Config["API Configuration"]
    Core --> Services["Application Services"]
    Services --> Data["Data and Repository Services"]
    Services --> Messaging["Messaging and Agent Operations"]
    Core --> Security["Security and Tenant Context"]
    Core --> Contracts["API DTOs and Contracts"]
```

The gateway routes API traffic to the service. Within the service, controllers and GraphQL datafetchers translate transport requests into application-service operations. Configuration, security, tenant resolution, validation, and contract modules provide shared policies around those operations.

## Request and Data Flow

```mermaid
sequenceDiagram
    participant Client as API Client
    participant Gateway as OpenFrame Gateway
    participant Api as OpenFrame API
    participant Adapter as REST or GraphQL Adapter
    participant Service as Application Service
    participant Data as Data Services

    Client->>Gateway: Send API request
    Gateway->>Api: Route request
    Api->>Adapter: Resolve controller or datafetcher
    Adapter->>Service: Validate and invoke operation
    Service->>Data: Read or update domain data
    Data-->>Service: Return domain result
    Service-->>Adapter: Return application result
    Adapter-->>Client: Return API response
```

## Repository Structure

```text
openframe-oss-lib/
└── openframe-api-service-core/
    └── src/main/java/com/openframe/api/
        ├── api-config/
        ├── api-controllers/
        ├── api-datafetchers/
        │   └── api-datafetchers-rmm/
        ├── api-dataloaders/
        ├── api-dto-and-contracts/
        ├── api-relay/
        ├── api-domain-validation/
        ├── agent-key-services/
        ├── package-search-services/
        ├── api-processors/
        └── tenant-domain-provider/
```

## Core Components Documentation

### Api Config

Provides the Spring and GraphQL configuration boundary. It contributes application beans, authentication argument resolution, OAuth client initialization, custom GraphQL scalars, outbound HTTP support, and gateway-backed security.

### Api Controllers

Defines the HTTP boundary for the API service. Controllers validate requests, bind authenticated principals, select HTTP responses, expose service endpoints, and delegate business operations to application services.

### Api Datafetchers

Provides the GraphQL presentation layer. Datafetchers expose queries, mutations, and field resolvers through Netflix DGS while delegating validation, mapping, auditing, and business behavior to supporting services.

### Api Datafetchers Rmm

Provides GraphQL operations for remote monitoring and management capabilities, including command dispatch, operating-system updates, script automation, software management, and vulnerability workflows.

### Api Dataloaders

Contains DGS batch loaders that resolve related GraphQL data efficiently. Loaders reduce N+1 queries for machines, users, tags, scripts, tickets, tools, knowledge-base records, and operating-system update data.

### Api DTO and Contracts

Defines typed request, response, filter, sorting, authentication, OAuth, OIDC, organization, audit, and force-update contracts used across REST and GraphQL boundaries.

### Api Relay

Integrates GraphQL Relay global identifiers with domain objects and API response types. It also resolves GraphQL interface implementations such as assignable targets.

### Api Domain Validation

Defines the replaceable domain-existence validation contract. Its default validator is permissive and can be replaced by a tenant-specific Spring implementation when domain uniqueness checks are required.

### Agent Key Services

Provides strategies for reading and rotating agent credentials, including registration keys and log keys. Key storage and rotation behavior are delegated to the corresponding domain services.

### Package Search Services

Provides a common package search contract for Homebrew, Chocolatey, and WinGet. Package-manager-specific clients hide differences between local catalogs and external package feeds.

### Api Processors

Provides default post-processing hooks for agent registration secrets, invitations, single sign-on configuration, and user lifecycle events. Implementations can be replaced with application-specific processors.

### Tenant Domain Provider

Reads the gateway-provided `X-Tenant-Domain` request header and exposes the current tenant domain to the API service. It does not perform tenant lookup, authentication, or authorization itself.

## Integration Points

Openframe Api Service Core depends on surrounding OpenFrame libraries for:

- Shared API and domain models
- MongoDB repositories and data services
- Security and OAuth behavior
- Gateway integration
- Messaging and agent operations
- Core validation and utility contracts

The tenant application assembles these capabilities into the `openframe-api` service. The module itself is not a standalone process and does not own deployment infrastructure or persistence.

## Related Repository Components

- **OpenFrame API application:** `openframe/services/openframe-api/src/main/java/com/openframe/api`
- **API library models:** `openframe-oss-lib/openframe-api-lib/src/main/java/com/openframe/api`
- **MongoDB data services:** `openframe-oss-lib/openframe-data-mongo-common` and `openframe-oss-lib/openframe-data-mongo-sync`
- **Security services:** `openframe-oss-lib/openframe-security-core` and `openframe-oss-lib/openframe-security-oauth`
- **Gateway service:** `openframe-oss-lib/openframe-gateway-service-core`