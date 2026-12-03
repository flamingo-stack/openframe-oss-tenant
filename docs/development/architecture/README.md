## Architecture Overview

OpenFrame OSS Tenant is the deployable tenant service repository for the OpenFrame platform: an AI-driven MSP platform that unifies multiple IT support tools behind a single API and gateway surface. This repository assembles Spring Boot application entry points, Kubernetes/Helm manifests, tenant configuration, and release automation into a multi-service deployment. Almost all domain behavior — security, API contracts, data access, RMM logic, stream processing — is supplied by the pinned [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) dependencies at version `7.0.11`; this repository's own Java classes are thin composition roots that start Spring Boot, declare component-scan boundaries, and wire configuration.

> For a deeper component-by-component breakdown of every library module consumed here, see the [reference architecture index](../../reference/architecture/README.md) and the [ecosystem dependency report](../../reference/architecture/ecosystem.md).

[![Getting Started with OpenFrame - Organization Setup Basics](https://img.youtube.com/vi/-_56_qYvMWk/maxresdefault.jpg)](https://www.youtube.com/watch?v=-_56_qYvMWk)

### High-Level Architecture

The repository builds nine Maven-packaged Spring Boot services plus a Rust agent binary, deployed together with shared datasource and platform infrastructure through Argo CD.

```mermaid
flowchart TD
    Users["Users and API Clients"] --> Gateway["openframe-gateway"]
    Gateway --> Auth["openframe-authorization-server"]
    Gateway --> Api["openframe-api"]
    Gateway --> External["openframe-external-api"]
    Gateway --> Client["openframe-client"]
    Gateway --> Frontend["OpenFrame Frontend"]

    Management["openframe-management"] --> Mongo["MongoDB"]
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
    Stream["openframe-stream"] --> Kafka
    Stream --> Mongo

    Config["openframe-config"] --> Services["OpenFrame Services"]
    Services --> Shared["OpenFrame OSS Library Modules (7.0.11)"]

    subgraph apps["OpenFrame Applications (openframe/services/*)"]
        Auth
        Api
        External
        Client
        Gateway
        Management
        Config
        Stream
    end

    subgraph data["Tenant Data and Messaging Infrastructure (manifests/datasources)"]
        Mongo
        Redis
        Kafka
        Nats
        Pinot
    end
```

The ecosystem graph confirms this repository has one upstream dependency edge — the OpenFrame OSS Library at `7.0.11` — and currently no recorded downstream repository consumers (coverage is partial, so this is not proof that nothing consumes the published artifacts):

```mermaid
flowchart LR
  r_01d21e68fc3743ce874eef90["OpenFrame OSS Library"]
  r_9266475793a04351b2453dca["OpenFrame OSS Tenant"]
  r_9266475793a04351b2453dca -->|"maven 7.0.11"| r_01d21e68fc3743ce874eef90
  class r_01d21e68fc3743ce874eef90 roleLibrary
  class r_9266475793a04351b2453dca roleService
  classDef roleLibrary stroke-width:2px
  classDef roleService stroke-width:2px
```

Separately, the Rust agent binary at `clients/openframe-client` (Cargo package `openframe_client`, version `0.1.0`) pins `openframe-agent-lib` from the same upstream library at tag `v0.0.5`, giving the client its cross-platform execution, logging, update, and diagnostics foundation.

### Core Components

| Component | Source Path | Published Artifact / Image | Responsibility |
| --- | --- | --- | --- |
| OpenFrame API | `openframe/services/openframe-api` | `com.openframe:openframe-api:1.0.0-SNAPSHOT` → `ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-api` | Main tenant REST/GraphQL API; assembles `openframe-api-service-core` and `openframe-api-lib` |
| OpenFrame Authorization Server | `openframe/services/openframe-authorization-server` | `com.openframe:openframe-authorization-server:1.0.0-SNAPSHOT` → `.../openframe-authorization-server` | OAuth 2.0 / OIDC tenant-aware authorization server; assembles `openframe-authorization-service-core` |
| OpenFrame Client | `openframe/services/openframe-client` | `com.openframe:openframe-client:1.0.0-SNAPSHOT` → `.../openframe-client` | Agent enrollment, RMM command dispatch, messaging; assembles `openframe-client-core` |
| OpenFrame Config | `openframe/services/openframe-config` | `com.openframe:openframe-config:1.0.0-SNAPSHOT` → `.../openframe-config` | Spring Cloud Config Server with Git-cache repair and logging-resource serving; assembles `openframe-config-core` |
| OpenFrame External API | `openframe/services/openframe-external-api` | `com.openframe:openframe-external-api:1.0.0-SNAPSHOT` → `.../openframe-external-api` | Authenticated external REST API for programmatic/API-key access; assembles `openframe-external-api-service-core` |
| OpenFrame Gateway | `openframe/services/openframe-gateway` | `com.openframe:openframe-gateway:1.0.0-SNAPSHOT` → `.../openframe-gateway` | North-south routing, WebSocket boundary, OAuth2 resource-server security; assembles `openframe-gateway-service-core` |
| OpenFrame Management | `openframe/services/openframe-management` | `com.openframe:openframe-management:1.0.0-SNAPSHOT` → `.../openframe-management` | Initialization, feature flags, scheduled maintenance; assembles `openframe-management-service-core` |
| OpenFrame Stream | `openframe/services/openframe-stream` | `com.openframe:openframe-stream:1.0.0-SNAPSHOT` → `.../openframe-stream` | Kafka event normalization, enrichment, Pinot projection updates; assembles `openframe-stream-service-core` |
| OpenFrame Test | `openframe/services/openframe-test` | `com.openframe:openframe-test:1.0.0-SNAPSHOT` | Shared integration/end-to-end test runner service; assembles `openframe-test-service-core` |
| OpenFrame Client Agent (Rust) | `clients/openframe-client` | cargo `openframe_client:0.1.0` | Thin binary wrapping `openframe-agent-lib`; cross-platform device agent |

Each Java service follows the same pattern visible in its `pom.xml`: a small application module (for example `openframe/services/openframe-api/pom.xml`) depends on a corresponding `*-service-core` or `*-core` library artifact from the OpenFrame OSS Library at `${openframe.libs.version}` (`7.0.11`, declared in the root [`pom.xml`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/pom.xml)), plus `spring-cloud-starter-config` and `spring-boot-starter`. The application class itself — such as [`ApiApplication.java`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-api/src/main/java/com/openframe/api/ApiApplication.java) or [`OpenFrameAuthorizationServerApplication.java`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-authorization-server/src/main/java/com/openframe/authz/OpenFrameAuthorizationServerApplication.java) — only logs a startup message, declares `@SpringBootApplication`, and lists the `@ComponentScan` base packages that pull in the library's controllers, services, and repositories.

### Data and Messaging Infrastructure

| Infrastructure | Helm Path | Image | Purpose |
| --- | --- | --- | --- |
| MongoDB | `manifests/datasources/mongodb` | `ghcr.io/flamingo-stack/registry/mongo:7.0.40` | Primary tenant document store |
| MongoDB (MeshCentral) | `manifests/datasources/mongodb-meshcentral` | `ghcr.io/flamingo-stack/registry/mongo:8.0.29` | Dedicated store for MeshCentral integration |
| Redis Cluster | `manifests/datasources/redis-cluster` | `ghcr.io/flamingo-stack/registry/bitnamilegacy/redis-cluster:7.4.2-debian-12-r2` | Shared cache, session, and rate-limiting state |
| Kafka | `manifests/datasources/kafka` | `ghcr.io/flamingo-stack/registry/bitnamilegacy/kafka:4.0.0-debian-12-r10` | Domain and device event backbone consumed by `openframe-stream` |
| NATS | `manifests/datasources/nats` | `ghcr.io/flamingo-stack/registry/nats:2.10-alpine` | Agent/client command and result messaging |
| Cassandra | `manifests/datasources/cassandra` | `ghcr.io/flamingo-stack/registry/bitnamilegacy/cassandra:5.0.5-debian-12-r7` | Platform-level data service |
| Pinot | `manifests/datasources/pinot` | `ghcr.io/flamingo-stack/registry/apachepinot/pinot:1.4.0` | Analytical device/read-model queries |
| Zookeeper | `manifests/datasources/zookeeper` | `ghcr.io/flamingo-stack/registry/bitnamilegacy/zookeeper:3.9.3-debian-12-r22` | Coordination for Kafka |
| Debezium Connect | `manifests/datasources/debezium-connect` | `ghcr.io/flamingo-stack/registry/debezium/connect:3.3.2` | Change-data-capture pipeline feeding Kafka |
| MySQL (Fleet MDM) | `manifests/datasources/mysql-fleetmdm` | `ghcr.io/flamingo-stack/registry/mysql:8.0.46` | Fleet MDM backing store |

Shared datasource endpoints are configured once in [`configs/base/application.yml`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/configs/base/application.yml) (MongoDB URI, Redis cluster nodes, Cassandra contact points, Pinot controller/broker URLs) and per-service Kafka/NATS bootstrap servers in files such as [`configs/base/openframe-api.yml`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/configs/base/openframe-api.yml), `configs/base/openframe-client.yml`, `configs/base/openframe-external-api.yml`, `configs/base/openframe-management.yml`, and `configs/base/openframe-stream.yml`. The gateway's route table lives in [`configs/base/openframe-gateway.yml`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/configs/base/openframe-gateway.yml) and maps external paths to internal Kubernetes service names:

| Gateway Route | Path Pattern | Target Service |
| --- | --- | --- |
| `sas` | `/sas/**` | `openframe-authorization-server.tenant.svc.cluster.local` |
| `swagger-api-docs` | `/api-docs/**` | `openframe-external-api.tenant.svc.cluster.local` |
| `openframe-api` | `/api/**` | `openframe-api.tenant.svc.cluster.local` |
| `openframe-client` | `/clients/**` | `openframe-client.tenant.svc.cluster.local` |
| `openframe-ui-spa` | `/**` | `openframe-frontend.tenant.svc.cluster.local` |

### Tenant Chart Composition

The tenant Helm chart at `manifests/tenant` pulls in two external OCI charts — `oci://ghcr.io/flamingo-stack/fleetmdm/helm-charts/fleet` (`0.4.3`) and `oci://ghcr.io/flamingo-stack/meshcentral/helm-charts/meshcentral` (`0.0.26`) — alongside all eight OpenFrame service images and the separate `openframe-oss-frontend` image from `ghcr.io/flamingo-stack/openframe-oss-frontend/openframe-oss-frontend`.

### Data Flow

The following sequence traces a typical end-to-end request: a user or agent call enters through the gateway, is authenticated against the tenant-aware authorization server, is handled by the relevant backend service, and — where the request mutates device or domain state — is projected asynchronously into the analytical read model through the stream service.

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

A concrete instance of this flow is the device/tag synchronization performed by the `openframe-data-device-aspect` library: Spring AOP advice (`MachineTagEventAspect`) intercepts successful machine, tag, and tag-assignment persistence operations, and `MachineTagEventServiceImpl` rebuilds a denormalized `MachinePinotMessage` that is published, keyed by machine ID, to the Kafka topic named by `openframe.oss-tenant.kafka.topics.outbound.devices-topic`. Downstream, `openframe-stream` consumes that topic and updates Pinot so device queries never need to join live transactional collections. See [`openframe-data-device-aspect`](../../reference/architecture/openframe-data-device-aspect/openframe-data-device-aspect.md) for the full interception table.

### Tenant Security Flow

Authentication is tenant-scoped at every layer. The authorization server resolves the tenant from the request path or forwarded prefix before any Spring Security filter chain runs, selects per-tenant RSA signing keys, and embeds `tenant_id`, `userId`, and `roles` claims into issued JWTs. Downstream services (API, external API, client, management, stream) validate those same tokens as an OAuth2 resource server. Details are in [`openframe-authorization-service-core`](../../reference/architecture/openframe-authorization-service-core/openframe-authorization-service-core.md).

```mermaid
flowchart TD
    Request["Incoming Request"] --> Tenant["Resolve Tenant Context"]
    Tenant --> Unknown{Unknown Tenant?}
    Unknown -->|Yes| NotFound["HTTP 404"]
    Unknown -->|No| Chain{OAuth or Login Path?}
    Chain -->|OAuth/OIDC| AuthServer["Authorization Server Chain"]
    Chain -->|Login/SSO| LoginChain["Password or External OIDC Login"]
    AuthServer --> Token["Tenant-Keyed JWT Issued"]
    LoginChain --> Token
    Token --> Resource["Downstream Resource Server Validates JWT"]
```

### Release and Delivery Pipeline

The release workflow at [`.github/workflows/release.yml`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/.github/workflows/release.yml) builds and publishes one container image per service plus an app-of-apps Helm chart, which Argo CD then syncs into the cluster in waves (platform, datasources, tenant).

```mermaid
flowchart LR
    Commit["Release Commit"] --> Workflow["Release Workflow"]
    Workflow --> Images["Service Container Images"]
    Workflow --> Chart["App-of-Apps Helm Chart"]
    Images --> Registry["ghcr.io/flamingo-stack/openframe-oss-tenant/*"]
    Chart --> ChartRegistry["oci://ghcr.io/flamingo-stack/openframe-oss-tenant/app-of-apps"]
    ChartRegistry --> Argo["Argo CD"]
    Argo --> Platform["Platform Applications (wave 0)"]
    Argo --> Datasources["Datasource Applications (wave 0)"]
    Argo --> Tenant["Tenant Applications"]
```

Argo CD application definitions live in [`manifests/apps/values.yaml`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/manifests/apps/values.yaml), which enumerates platform apps (`namespace-platform`, `ingress-nginx`, `dev-tools`, `openframe-config`) and datasource apps (`cassandra`, `debezium-connect`, `kafka`, `mongodb`, `mongodb-meshcentral`, `mysql-fleetmdm`, `nats`, `pinot`, `redis-cluster`, `zookeeper`) in dependency waves.

### Key Design Decisions

**Thin application modules, fat shared libraries.** Every service in `openframe/services/*` is a minimal Spring Boot bootstrap class with an explicit `@ComponentScan`. Business logic — controllers, GraphQL data fetchers, security, persistence, RMM policy, ticket workflows — lives entirely in the pinned `com.openframe.oss:*` artifacts at version `7.0.11` from the OpenFrame OSS Library. This lets the same library behavior be versioned, tested, and released independently of this tenant repository's deployment packaging, at the cost of needing to cross-reference the library's source for almost any behavioral question. See [`openframe-api-applications`](../../reference/architecture/openframe-api-applications/openframe-api-applications.md) for a worked example of this pattern.

**Explicit, intentional component-scan boundaries.** Rather than relying on the default same-package scan, each application lists its base packages explicitly (for example `com.openframe.api`, `com.openframe.data`, `com.openframe.core`, `com.openframe.notification`, `com.openframe.kafka` for the API service). This makes the service's dependency surface visible in source and allows deliberate exclusions, such as the client service filtering out `CassandraHealthIndicator` even though `com.openframe.data` is scanned, because the client does not depend on Cassandra.

**Single shared library version across all services.** The root [`pom.xml`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/pom.xml) centralizes `openframe.libs.version` (`7.0.11`) once in `dependencyManagement`, so every service pulls a consistent, coordinated set of library versions rather than independently-drifting dependencies. The same discipline applies to security-relevant overrides (Jackson, Tomcat, BouncyCastle, Thrift) pinned past known CVEs in the properties block.

**Tenant-aware security from the request's first filter.** Tenant resolution happens before any Spring Security filter chain executes, using forwarded-prefix handling and a dedicated `UnknownTenantFilter`, so per-tenant signing keys and issuer URLs are correct even for direct (non-gateway) requests to the authorization server.

**Kafka and NATS as separate messaging planes.** Kafka carries domain/device analytical events destined for Pinot via the stream service, while NATS carries lower-latency client/agent command-and-result traffic. Both planes are configured per-service rather than through one generic messaging abstraction, keeping each transport's delivery semantics explicit.

**Fail-open external integrations.** Cross-cutting library behavior, such as the disposable-email-domain check in `openframe-core`, is deliberately fail-open: a timeout or error from an external service (default 1500ms budget) is treated as "not disposable" rather than blocking registration, favoring platform availability over strict enforcement.

**GitOps-only deployment path.** There is no Docker Compose or local orchestration file in this repository; the only verified setup assets are Kubernetes-oriented shell scripts under `manifests/datasources/mongodb` and `manifests/datasources/mongodb-meshcentral` (entrypoint, readiness, and init scripts), reflecting that this service is deployed exclusively through Helm charts and Argo CD rather than run standalone.

This repository does not use GitHub Issues or GitHub Discussions for support or coordination; community discussion happens in the [OpenMSP Slack community](https://www.openmsp.ai/). For prerequisites and local environment setup, see [Prerequisites](../../getting-started/prerequisites.md) and [Environment Setup](../setup/environment.md); for the CLI tooling used to interact with OpenFrame, refer to the external [openframe-cli](https://github.com/flamingo-stack/openframe-cli) repository rather than any local subdirectory.
