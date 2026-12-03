# OpenFrame OSS Tenant

## Purpose

`openframe-oss-tenant` is the deployable OpenFrame tenant service repository. It assembles Spring Boot application entry points, shared OpenFrame OSS Library modules, tenant configuration, Kubernetes and Helm manifests, data services, and release automation into a multi-service platform.

The repository delivers:

- OpenFrame API and external API services.
- Authorization, gateway, client, management, configuration, and stream services.
- Shared MongoDB, Redis, Kafka, NATS, Cassandra, Pinot, and Zookeeper infrastructure.
- Fleet MDM and MeshCentral tenant integrations.
- Helm and Argo CD deployment manifests.
- Container images published to `ghcr.io/flamingo-stack/openframe-oss-tenant`.
- Maven artifacts at version `1.0.0-SNAPSHOT`.
- The Cargo artifact `openframe_client` at version `0.1.0`.

Most domain behavior is supplied by the pinned OpenFrame OSS Library dependencies at version `7.0.11`. This repository primarily provides application composition, tenant configuration, deployment packaging, and runtime integration.

## Repository Architecture

The repository combines executable services, shared configuration, infrastructure charts, and deployment automation.

```mermaid
flowchart TD
    Users["Users and API Clients"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Auth["Authorization Server"]
    Gateway --> Api["OpenFrame API"]
    Gateway --> External["External API"]
    Gateway --> Client["OpenFrame Client"]
    Gateway --> Frontend["OpenFrame Frontend"]

    Management["Management Service"] --> Mongo["MongoDB"]
    Management --> Redis["Redis Cluster"]
    Management --> Nats["NATS"]
    Management --> Pinot["Pinot"]

    Api --> Mongo
    Api --> Redis
    Api --> Kafka["Kafka"]
    Api --> Nats

    Client --> Kafka
    Client --> Nats
    External --> Kafka
    External --> Nats
    Stream["Stream Service"] --> Kafka
    Stream --> Mongo

    Config["Config Server"] --> Services["OpenFrame Services"]
    Services --> Shared["OpenFrame OSS Library Modules"]

    subgraph apps["OpenFrame Applications"]
        Auth
        Api
        External
        Client
        Gateway
        Management
        Config
        Stream
    end

    subgraph data["Tenant Data and Messaging Infrastructure"]
        Mongo
        Redis
        Kafka
        Nats
        Pinot
    end
```

## End-to-End Runtime Flow

OpenFrame traffic enters through the gateway. The gateway applies authentication, tenant-aware routing, API-key handling, WebSocket policies, and service-specific route forwarding. Backend services use shared persistence and messaging infrastructure, while the stream service processes Kafka events into operational projections.

```mermaid
sequenceDiagram
    participant User as User or Agent
    participant Gateway as OpenFrame Gateway
    participant Auth as Authorization Server
    participant Service as OpenFrame Service
    participant Mongo as MongoDB
    participant Kafka as Kafka
    participant Nats as NATS
    participant Stream as Stream Service
    participant Pinot as Pinot

    User->>Gateway: Request or WebSocket connection
    Gateway->>Auth: Validate or obtain tenant-scoped credentials
    Auth-->>Gateway: Access token or authorization result
    Gateway->>Service: Forward authenticated request
    Service->>Mongo: Read or write tenant data
    Service->>Kafka: Publish domain or device event
    Service->>Nats: Publish client or agent command
    Kafka->>Stream: Consume event
    Stream->>Stream: Normalize and enrich event
    Stream->>Mongo: Store history or projection
    Stream->>Pinot: Update analytical device data
    Service-->>Gateway: Response
    Gateway-->>User: API or WebSocket response
```

## Repository Structure

| Area | Purpose |
| --- | --- |
| `openframe/services/` | Executable Spring Boot applications for the tenant services |
| `configs/base/` | Shared and service-specific application configuration |
| `manifests/apps/` | Argo CD application definitions and application-of-applications configuration |
| `manifests/datasources/` | Helm deployments for MongoDB, Redis, Kafka, NATS, Cassandra, Pinot, Zookeeper, and related services |
| `manifests/platform/` | Platform services such as ingress, namespace management, configuration, and development tools |
| `manifests/tenant/` | Tenant Helm chart integrating OpenFrame services, Fleet MDM, MeshCentral, and the frontend |
| `.github/workflows/` | Build, release, image metadata, and Helm publication workflows |

## Application Modules

The local application modules are intentionally thin composition layers over shared library functionality.

| Application | Role | Published Artifact or Image |
| --- | --- | --- |
| `openframe-api` | Main tenant API service | `com.openframe:openframe-api:1.0.0-SNAPSHOT` |
| `openframe-authorization-server` | OAuth 2.0 and tenant-aware authorization service | `com.openframe:openframe-authorization-server:1.0.0-SNAPSHOT` |
| `openframe-client` | Client and agent service runtime | `com.openframe:openframe-client:1.0.0-SNAPSHOT` |
| `openframe-config` | Spring Cloud Config Server | `com.openframe:openframe-config:1.0.0-SNAPSHOT` |
| `openframe-external-api` | Authenticated external REST API | `com.openframe:openframe-external-api:1.0.0-SNAPSHOT` |
| `openframe-gateway` | North-south gateway and WebSocket routing boundary | `com.openframe:openframe-gateway:1.0.0-SNAPSHOT` |
| `openframe-management` | Management operations, initialization, and scheduled maintenance | `com.openframe:openframe-management:1.0.0-SNAPSHOT` |
| `openframe-stream` | Kafka event processing and projection updates | `com.openframe:openframe-stream:1.0.0-SNAPSHOT` |
| `openframe-test` | Shared integration and end-to-end test service | `com.openframe:openframe-test:1.0.0-SNAPSHOT` |

Application entry-point documentation includes:

- [`openframe-api` application](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-api/src/main/java/com/openframe/api/ApiApplication.java)
- [`openframe-authorization-server` application](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-authorization-server/src/main/java/com/openframe/authz/OpenFrameAuthorizationServerApplication.java)

## Core Modules Documentation

The following modules are consumed from the OpenFrame OSS Library and form the primary runtime building blocks for this repository.

### API and Service Modules

- **Openframe API Lib** — Shared API contracts, DTOs, validation, query services, RMM policies, and ticket-domain behavior.
  - Source area: `openframe-oss-lib/openframe-api-lib/src/main/java/com/openframe/api`
  - Artifact: `com.openframe.oss:openframe-api-lib:7.0.11`
- **Openframe API Service Core** — REST controllers, GraphQL fetchers, DataLoaders, API contracts, tenant resolution, and application services.
  - Source area: `openframe-oss-lib/openframe-api-service-core/src/main/java/com/openframe/api`
  - Artifact: `com.openframe.oss:openframe-api-service-core:7.0.11`
- **Openframe External API Service Core** — External REST controllers and integrations for devices, tickets, tools, logs, and knowledge-base operations.
  - Source area: `openframe-oss-lib/openframe-external-api-service-core/src/main/java/com/openframe/external`
  - Artifact: `com.openframe.oss:openframe-external-api-service-core:7.0.11`
- **Openframe Gateway Service Core** — Gateway routing, OAuth2 resource-server security, API keys, WebSockets, NATS policies, and observability.
  - Source area: `openframe-oss-lib/openframe-gateway-service-core/src/main/java/com/openframe/gateway`
  - Artifact: `com.openframe.oss:openframe-gateway-service-core:7.0.11`

### Security and Identity Modules

- **Openframe Authorization Service Core** — Tenant-aware OAuth 2.0, OpenID Connect, login, registration, invitation, recovery, and session flows.
  - Source area: `openframe-oss-lib/openframe-authorization-service-core/src/main/java/com/openframe/authz`
  - Artifact: `com.openframe.oss:openframe-authorization-service-core:7.0.11`
- **Openframe Security Core** — Shared JWT configuration, RSA key conversion, and access-denied observation.
  - Source area: `openframe-oss-lib/openframe-security-core/src/main/java/com/openframe`
  - Artifact: `com.openframe.oss:openframe-security-core:7.0.11`
- **Openframe Security OAuth** — OAuth BFF endpoints, token exchange, cookies, and redirect safety for the gateway.
  - Source area: `openframe-oss-lib/openframe-security-oauth/src/main/java/com/openframe/security/oauth`
  - Artifact: `com.openframe.oss:openframe-security-oauth:7.0.11`

### Client and Management Modules

- **Openframe Client Core Java** — Client enrollment, authentication, RMM workflows, messaging, scheduling, reporting, and lifecycle services.
  - Source area: `openframe-oss-lib/openframe-client-core/src/main/java/com/openframe/client`
  - Artifact: `com.openframe.oss:openframe-client-core:7.0.11`
- **Openframe Client Core Rust** — Cross-platform client-agent foundation covering configuration, authentication, execution, diagnostics, logging, updates, and platform operations.
  - Source area: `openframe-oss-lib/clients/openframe-client/src`
  - Related Cargo dependency: `openframe_agent_lib`
- **Openframe Management Service Core** — Management endpoints, initialization, feature flags, NATS streams, package catalogs, and scheduled maintenance.
  - Source area: `openframe-oss-lib/openframe-management-service-core/src/main/java/com/openframe/management`
  - Artifact: `com.openframe.oss:openframe-management-service-core:7.0.11`
- **Openframe IDP Configuration** — Reconciles the gateway OAuth client and its authorization-server registration.
  - Source area: `openframe-oss-lib/openframe-idp-configuration/src/main/java/com/openframe/management`
  - Artifact: `com.openframe.oss:openframe-idp-configuration:7.0.11`

### Data and Stream Modules

- **Openframe Data Mongo Common** — Shared MongoDB documents, value objects, tenant support, audit conversion, and package-catalog contracts.
  - Source area: `openframe-oss-lib/openframe-data-mongo-common/src/main/java/com/openframe/data`
  - Artifact: `com.openframe.oss:openframe-data-mongo-common:7.0.11`
- **Openframe Data Mongo Sync** — Synchronous repositories, tenant-aware persistence, projections, aggregations, retry handling, and domain services.
  - Source area: `openframe-oss-lib/openframe-data-mongo-sync/src/main/java/com/openframe/data`
  - Artifact: `com.openframe.oss:openframe-data-mongo-sync:7.0.11`
- **Openframe Data Mongo Reactive** — Reactive MongoDB repositories for OAuth client and onboarding data.
  - Source area: `openframe-oss-lib/openframe-data-mongo-reactive/src/main/java/com/openframe/data`
  - Artifact: `com.openframe.oss:openframe-data-mongo-reactive:7.0.11`
- **Openframe Data Redis** — Redis templates, cache configuration, repository support, and tenant-aware cache keys.
  - Source area: `openframe-oss-lib/openframe-data-redis/src/main/java/com/openframe/data`
  - Artifact: `com.openframe.oss:openframe-data-redis:7.0.11`
- **Openframe Data Device Aspect** — Publishes denormalized machine and tag changes to Kafka for analytical indexing.
  - Source area: `openframe-oss-lib/openframe-data-device-aspect/src/main/java/com/openframe/data`
  - Artifact: `com.openframe.oss:openframe-data-device-aspect:7.0.11`
- **Openframe Stream Service Core** — Kafka event normalization, enrichment, routing, RMM result handling, and software reconciliation.
  - Source area: `openframe-oss-lib/openframe-stream-service-core/src/main/java/com/openframe/stream`
  - Artifact: `com.openframe.oss:openframe-stream-service-core:7.0.11`

### Shared and Test Modules

- **Openframe Core** — Shared validation, Jackson compatibility, email policy, and utility abstractions.
- **Openframe Notification Mail** — SMTP and HubSpot-backed email delivery implementations.
- **Openframe Tool Agent NATS Installation** — Tool-agent command preparation and Fleet MDM registration-secret resolution.
- **SDK Fleet MDM** — Fleet MDM and osquery data-transfer models.
- **Openframe Test Service Core** — Test runners, API and UI models, integration helpers, Slack reporting, and domain test suites.

## Deployment and Delivery

Release automation publishes service images and the tenant Helm chart:

```mermaid
flowchart LR
    Commit["Release Commit"] --> Workflow["Release Workflow"]
    Workflow --> Images["Service Container Images"]
    Workflow --> Chart["App-of-Apps Helm Chart"]
    Images --> Registry["GitHub Container Registry"]
    Chart --> ChartRegistry["OCI Helm Registry"]
    ChartRegistry --> Argo["Argo CD"]
    Argo --> Platform["Platform Applications"]
    Argo --> Datasources["Datasource Applications"]
    Argo --> Tenant["Tenant Applications"]
```

The tenant deployment includes:

- `openframe-api`
- `openframe-authorization-server`
- `openframe-client`
- `openframe-external-api`
- `openframe-gateway`
- `openframe-management`
- `openframe-stream`
- `openframe-frontend`
- Fleet MDM
- MeshCentral

The repository does not use GitHub Issues or GitHub Discussions for project support. Community coordination is handled through the OpenMSP Slack community.