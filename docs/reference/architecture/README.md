# OpenFrame OSS Tenant

## Purpose

OpenFrame OSS Tenant is the deployable service and platform repository for the OpenFrame multi-service environment. It assembles OpenFrame application entry points with shared Java and Rust capabilities, packages services into container images, and deploys the platform through Helm and Argo CD manifests.

The repository provides:

- Spring Boot applications for the API, authorization server, client, configuration server, external API, gateway, management, and stream services.
- The OpenFrame Client runtime, including the published Rust `openframe_client` artifact.
- Shared OpenFrame OSS Library integrations for API, authorization, gateway, management, data, security, messaging, testing, and client functionality.
- Kubernetes and Helm deployment definitions for application services and supporting infrastructure.
- Configuration for MongoDB, Redis, Cassandra, Pinot, Kafka, NATS, Zookeeper, Debezium, and related platform components.
- CI and release workflows that build Maven artifacts, container images, and the `app-of-apps` Helm chart.

The repository consumes OpenFrame OSS Library dependencies primarily at version `7.0.11`. Tenant application artifacts are published at version `1.0.0-SNAPSHOT`, while the Rust client artifact is published as `openframe_client` version `0.1.0`.

## Repository Structure

| Area | Responsibility |
| --- | --- |
| `openframe/services` | Executable Spring Boot service applications |
| `configs` | Shared and service-specific runtime configuration |
| `manifests/apps` | Argo CD application definitions |
| `manifests/platform` | Platform services such as ingress, configuration, and development tools |
| `manifests/datasources` | MongoDB, Redis, Kafka, NATS, Cassandra, Pinot, Debezium, and Zookeeper deployments |
| `manifests/tenant` | Tenant-facing application Helm chart and service images |
| `.github/workflows` | Build, release, image, and chart publication automation |
| `openframe-oss-lib` | Consumed library source layout represented by the generated module documentation and dependency graph |

## End-to-End Architecture

The repository combines deployable OpenFrame services, shared libraries, infrastructure data sources, and tenant-facing clients.

```mermaid
flowchart LR
    User["Browser, Agent, or API Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Auth["Authorization Server"]
    Gateway --> Api["OpenFrame API"]
    Gateway --> External["External API"]
    Gateway --> ClientSvc["OpenFrame Client Service"]
    Gateway --> Frontend["OpenFrame Frontend"]

    Api --> Mongo["MongoDB"]
    Api --> Redis["Redis Cluster"]
    Api --> Cassandra["Cassandra"]
    Api --> Pinot["Pinot"]
    Api --> Kafka["Kafka"]
    Api --> Nats["NATS"]

    Management["Management Service"] --> Mongo
    Management --> Redis
    Management --> Nats
    ClientSvc --> Kafka
    ClientSvc --> Nats
    External --> Mongo
    Stream["Stream Service"] --> Kafka
    Stream --> Mongo
    Stream --> Pinot

    Agent["Rust OpenFrame Client"] --> Gateway
    Agent --> Nats
    Agent --> ClientSvc

    Library["OpenFrame OSS Library 7.0.11"] --> Api
    Library --> Auth
    Library --> Gateway
    Library --> Management
    Library --> ClientSvc
    Library --> Stream
```

## Deployment Architecture

Helm charts under `manifests` define the deployment chain. Argo CD applications install platform prerequisites first, followed by data sources and tenant services.

```mermaid
flowchart TD
    Release["Release Workflow"] --> Images["Container Images"]
    Release --> Chart["App of Apps Helm Chart"]

    Chart --> Apps["Argo CD Applications"]
    Apps --> Platform["Platform Applications"]
    Apps --> DataSources["Datasource Applications"]
    Apps --> Tenant["Tenant Application"]

    Platform --> Namespace["Platform Namespace"]
    Platform --> Ingress["Ingress NGINX"]
    Platform --> DevTools["Development Tools"]
    Platform --> Config["OpenFrame Config"]

    DataSources --> Mongo["MongoDB"]
    DataSources --> Redis["Redis Cluster"]
    DataSources --> Kafka["Kafka"]
    DataSources --> Nats["NATS"]
    DataSources --> Cassandra["Cassandra"]
    DataSources --> Pinot["Pinot"]
    DataSources --> Debezium["Debezium Connect"]
    DataSources --> Zookeeper["Zookeeper"]

    Tenant --> Gateway["OpenFrame Gateway"]
    Tenant --> Api["OpenFrame API"]
    Tenant --> Auth["Authorization Server"]
    Tenant --> Client["OpenFrame Client"]
    Tenant --> External["External API"]
    Tenant --> Management["Management Service"]
    Tenant --> Stream["Stream Service"]
```

## Request and Event Flow

The gateway is the primary ingress boundary. It routes authorization, API, client, external API, and frontend traffic. Services use MongoDB and Redis for operational state, Kafka for durable event and projection pipelines, NATS for client and tool messaging, and Pinot for analytics-oriented projections.

```mermaid
sequenceDiagram
    participant User as User or Agent
    participant Gateway as OpenFrame Gateway
    participant Service as OpenFrame Service
    participant Mongo as MongoDB
    participant Kafka as Kafka
    participant Nats as NATS
    participant Stream as Stream Service
    participant Pinot as Pinot

    User->>Gateway: Authenticated request or client message
    Gateway->>Service: Route request
    Service->>Mongo: Read or write tenant data
    Service->>Nats: Publish operational command or event
    Service->>Kafka: Publish durable domain event
    Kafka->>Stream: Consume normalized event
    Stream->>Mongo: Store execution or operational history
    Stream->>Pinot: Update analytics projection
    Service-->>Gateway: Response
    Gateway-->>User: Result
```

## Gateway Routes

The configured gateway routes include:

| Route | Destination |
| --- | --- |
| `/sas/**` | Authorization server |
| `/api-docs/**` | External API documentation |
| `/api/**` | OpenFrame API |
| `/clients/**` | OpenFrame Client service |
| `/**` | OpenFrame frontend |

These routes are defined in `configs/base/openframe-gateway.yml`.

## Core Application Modules

### Openframe API

The API application is the main internal application boundary for OpenFrame domain operations. Its behavior is supplied by the API service-core and API library dependencies, while the tenant application provides Spring Boot startup and runtime configuration.

Key capabilities include:

- REST and GraphQL API access.
- Device, organization, ticket, software, vulnerability, command, and log workflows.
- Tenant-aware validation and authentication.
- MongoDB, Redis, Cassandra, Pinot, Kafka, and NATS integration.

Source entry point: [`ApiApplication`](https://github.com/flamingo-stack/openframe-oss-tenant/tree/main/openframe/services/openframe-api).

### Authorization Server

The authorization server provides tenant-aware authentication and token issuance. It hosts form login, OIDC login, password reset, invitation registration, native Apple sign-in, session-backed onboarding, and JWT issuance.

Source entry point: [`OpenFrameAuthorizationServerApplication.java`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-authorization-server/src/main/java/com/openframe/authz/OpenFrameAuthorizationServerApplication.java).

### Openframe Gateway

The gateway is the reactive edge service for HTTP and WebSocket traffic. Its shared gateway core supplies routing, OAuth2 and JWT enforcement, API-key protection, client-version controls, audit support, NATS-over-WebSocket handling, and MeshCentral WebSocket routing.

Source entry point: [`GatewayApplication.java`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-gateway/src/main/java/com/openframe/gateway/GatewayApplication.java).

### Openframe Client

The client service coordinates agent registration, device lifecycle, RMM operations, package and operating-system updates, tool management, NATS and Kafka messaging, metrics, and recovery workflows.

Source entry point: [`ClientApplication.java`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-client/src/main/java/com/openframe/client/ClientApplication.java).

### Openframe Management

The management service performs administrative and background operations, including:

- Feature flag, version, agent secret, and client configuration initialization.
- NATS stream setup.
- Fleet MDM integration.
- Package catalog synchronization.
- Operating-system update enrichment.
- Integrated tool and tool-agent management.
- Retried publication of client and tool-agent changes.

The tenant-specific `NoAdditionalStreamConfigurationProvider` declares that this deployment does not require additional optional NATS streams.

### Openframe Stream

The stream service consumes Kafka events, normalizes Debezium and tool payloads, enriches events with tenant and device context, and writes operational and analytical projections. It integrates with MongoDB, Pinot, Kafka, and downstream event handlers.

### Openframe Config

The configuration service hosts shared configuration through Spring Cloud Config. Its supporting configuration module also provides Git-cache recovery and controlled delivery of logging configuration to downstream services.

### Openframe External API

The external API provides API-key-based REST access for customers and integrations. It exposes operations for customers, devices, tickets, knowledge base data, logs, and integrated tools while keeping external DTOs separate from internal domain models.

## Shared Library Modules

OpenFrame OSS Tenant consumes the following core capabilities from OpenFrame OSS Library at version `7.0.11`:

| Module | Role |
| --- | --- |
| `openframe-api-lib` | Shared API contracts, DTOs, validation, domain services, and read-model behavior |
| `openframe-api-service-core` | REST controllers, GraphQL datafetchers, API configuration, tenant handling, and API processors |
| `openframe-authorization-service-core` | Authorization-server runtime, OIDC, login, onboarding, password reset, and JWT flows |
| `openframe-client-core` | Java client runtime, listeners, schedulers, RMM workflows, update handling, and messaging |
| `openframe-config-core` | Spring Cloud Config support, Git-cache repair, and logging configuration delivery |
| `openframe-core` | Shared validation, text utilities, email policies, Jackson compatibility, and service contracts |
| `openframe-data-device-aspect` | Device and tag projection synchronization toward Kafka and Pinot |
| `openframe-data-mongo-common` | MongoDB document models, embedded values, persisted states, and audit conversion |
| `openframe-data-mongo-reactive` | Reactive MongoDB repositories for OAuth and onboarding workflows |
| `openframe-data-mongo-sync` | Synchronous MongoDB configuration, repositories, publishing, retries, and domain data services |
| `openframe-data-redis` | Redis templates, repositories, cache configuration, and tenant-aware key construction |
| `openframe-external-api-service-core` | External REST controllers, DTOs, mappings, API-key workflows, and integrated-tool access |
| `openframe-gateway-service-core` | Reactive routing, security filters, WebSocket relays, API-key enforcement, and protocol policies |
| `openframe-management-service-core` | Management endpoints, scheduled jobs, initialization, catalog synchronization, and tool integrations |
| `openframe-notification-mail` | SMTP and HubSpot email delivery providers |
| `openframe-security-core` | RSA JWT encoder and decoder configuration plus access-denied observation |
| `openframe-security-oauth` | OAuth BFF flows, redirects, callbacks, token refresh, logout, and native handoffs |
| `openframe-stream-service-core` | Kafka intake, event normalization, enrichment, and projection handling |
| `openframe-test-service-core` | Integration, API, UI, AI, external API, and end-to-end test infrastructure |
| `openframe-tool-agent-nats-installation` | Fleet MDM registration-secret resolution for tool installation commands |
| `fleetmdm` | Typed Fleet MDM and osquery SDK models |

## Rust OpenFrame Client Core

The Rust client core is located at:

```text
openframe-oss-lib/clients/openframe-client/src
```

It provides the endpoint-side runtime used by the OpenFrame client application. The documented component areas include:

- CLI startup and configuration.
- Agent registration and authentication.
- HTTP and NATS communication.
- Remote access and command execution.
- Tool installation, update, restart, and removal.
- Logging, metrics, shipping, and rotation.
- Device, operating-system, package, and heartbeat models.
- Platform integrations for Unix-like systems, Windows, and macOS.
- Diagnostics, healing, update recovery, and service management.
- Filesystem, process, permission, and installer utilities.

The module contains 873 documented components and is published through the `openframe_agent_lib` Cargo dependency.

## Data and Messaging Infrastructure

The tenant manifests provision and connect the following infrastructure:

- **MongoDB:** Primary document and operational data store.
- **Redis Cluster:** Sessions, caching, and tenant-aware key namespaces.
- **Cassandra:** Cassandra-backed service data and supporting health integration.
- **Kafka:** Durable service events, CDC pipelines, logs, and analytics events.
- **NATS:** Client commands, tool operations, messaging, and service coordination.
- **Pinot:** Device and operational analytics projections.
- **Debezium Connect:** CDC event generation.
- **Zookeeper:** Supporting coordination for the Kafka deployment.

Shared configuration is stored in `configs/base`, with service-specific overrides in files such as:

```text
configs/base/openframe-api.yml
configs/base/openframe-client.yml
configs/base/openframe-external-api.yml
configs/base/openframe-gateway.yml
configs/base/openframe-management.yml
configs/base/openframe-stream.yml
```

## Release Outputs

The release workflow publishes:

- `openframe-api`
- `openframe-authorization-server`
- `openframe-client`
- `openframe-config`
- `openframe-external-api`
- `openframe-gateway`
- `openframe-management`
- `openframe-stream`

Images are published under the repository's GitHub Container Registry namespace:

```text
ghcr.io/flamingo-stack/openframe-oss-tenant/
```

The workflow also packages the Argo CD `app-of-apps` chart for deployment of the platform and tenant applications.

## Documentation References

The generated core-module documentation covers the following areas:

- OpenFrame API contracts and service behavior.
- Authorization and OAuth security flows.
- Gateway routing and WebSocket policies.
- Client Java and Rust runtime behavior.
- Configuration-server operation.
- MongoDB and Redis persistence.
- Management and stream processing.
- Notification email delivery.
- Testing infrastructure.
- Fleet MDM integration.
- Shared validation and security primitives.

For repository-owned application composition, begin with the service entry points under [`openframe/services`](https://github.com/flamingo-stack/openframe-oss-tenant/tree/main/openframe/services). For deployment behavior, consult [`manifests`](https://github.com/flamingo-stack/openframe-oss-tenant/tree/main/manifests) and [`configs`](https://github.com/flamingo-stack/openframe-oss-tenant/tree/main/configs).

Community support and project discussion are managed through the [OpenMSP Slack community](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA), rather than GitHub Issues or Discussions.