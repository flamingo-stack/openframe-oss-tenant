#  Architecture Overview

OpenFrame OSS Tenant is the deployable **service** repository of the OpenFrame platform. It assembles Spring Boot applications (Java 25, Spring Boot 4.1.1) and a Rust client binary around shared libraries published by [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), and it ships the Kubernetes/Helm manifests that deploy the whole stack through Argo CD.

This repository publishes nine Maven artifacts and one Cargo crate, consumes the OpenFrame OSS Library at a single pinned version (`7.0.11` for Java modules, `v0.0.5` for the Rust `openframe_agent_lib` crate), and has no recorded downstream consumers in the code graph (coverage is partial, so that silence only means "not yet observed," not "nothing depends on it").

For the generated dependency ledger behind this document, see [`../../reference/architecture/ecosystem.md`](../../reference/architecture/ecosystem.md). For the full per-module reference catalog, see [`../../reference/architecture/README.md`](../../reference/architecture/README.md).

## High-Level Architecture

The repository builds eight Spring Boot services plus a Rust endpoint agent. All services inherit from the root `pom.xml` (`com.openframe:openframe-parent`), which pins Spring Boot `4.1.1`, Spring Cloud `2025.1.3`, and Java `25`, and each service module layers one `openframe-oss-lib` `*-service-core` artifact over that parent.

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

The `openframe-config` service is a Spring Cloud Config server consumed by the other services at startup; it is omitted above for clarity but is deployed as `manifests/platform/openframe-config`.

### Deployment Topology

Release artifacts become container images, which the `app-of-apps` Helm chart deploys through Argo CD applications in waves: platform prerequisites first, then datasources, then the tenant application.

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

Services are built from `openframe/services/<name>/pom.xml`, each inheriting the root `pom.xml` and depending on the matching `openframe-oss-lib` `*-service-core` artifact (for example `openframe-api` depends on `openframe-api-service-core`, `openframe-gateway` is the reactive edge configured by `openframe-gateway-service-core`). The `.github/workflows/release.yml` workflow publishes each image to `ghcr.io/flamingo-stack/openframe-oss-tenant/<service>` and packages `manifests/app-of-apps` as an OCI Helm chart.

## Core Components

| Component | Source / Module | Role | Published As |
| --- | --- | --- | --- |
| OpenFrame API | `openframe/services/openframe-api` (`ApiApplication`) | REST and GraphQL domain API: devices, organizations, tickets, RMM, commands, logs | `com.openframe:openframe-api` |
| Authorization Server | `openframe/services/openframe-authorization-server` (`OpenFrameAuthorizationServerApplication`) | OAuth2/OIDC authorization server: form login, SSO, invitations, password reset, JWT issuance | `com.openframe:openframe-authorization-server` |
| OpenFrame Gateway | `openframe/services/openframe-gateway` (`GatewayApplication`) | Reactive edge: HTTP/WebSocket routing, OAuth2/JWT and API-key enforcement, NATS-over-WebSocket relay | `com.openframe:openframe-gateway` |
| OpenFrame Client (service) | `openframe/services/openframe-client` (`ClientApplication`) | Agent registration, device lifecycle, RMM dispatch, tool and OS-update workflows, NATS/Kafka messaging | `com.openframe:openframe-client` |
| OpenFrame Management | `openframe/services/openframe-management` | Administrative/background jobs: feature flags, Fleet MDM integration, catalog sync, NATS stream setup | `com.openframe:openframe-management` |
| OpenFrame Stream | `openframe/services/openframe-stream` (`StreamApplication`, `LogsEventListener`) | Kafka consumer: normalizes Debezium/tool events, enriches with tenant/device context, writes projections | `com.openframe:openframe-stream` |
| OpenFrame Config | `openframe/services/openframe-config` (`ConfigServerApplication`) | Spring Cloud Config server; Git-cache repair and logging-config delivery via `openframe-config-core` | `com.openframe:openframe-config` |
| External API | `openframe/services/openframe-external-api` (`ExternalApiApplication`) | API-key-based REST access for customers/integrations, separate external DTOs | `com.openframe:openframe-external-api` |
| OpenFrame Test | `openframe/services/openframe-test` (`TestApplication`, `SummaryLogger`) | Shared integration/E2E test infrastructure, backed by `openframe-test-service-core` | `com.openframe:openframe-test` |
| Rust OpenFrame Client (agent) | `clients/openframe-client/src/main.rs` | Thin endpoint-agent binary over `openframe-agent-lib`: registration, NATS commands, tool install/update, logging | `openframe_client` (cargo) |

Every Java service's business logic lives upstream in OpenFrame OSS Library modules such as `openframe-api-service-core`, `openframe-authorization-service-core`, `openframe-gateway-service-core`, `openframe-client-core`, `openframe-management-service-core`, and `openframe-stream-service-core` (all pinned at `7.0.11`). The tenant repository's application classes are intentionally thin: they declare `@SpringBootApplication`, set `@ComponentScan` boundaries, and delegate to `SpringApplication.run`. Detailed per-module references are catalogued under [`../../reference/architecture/README.md`](../../reference/architecture/README.md), including [`../../reference/architecture/openframe-api-service-core/openframe-api-service-core.md`](../../reference/architecture/openframe-api-service-core/openframe-api-service-core.md), [`../../reference/architecture/openframe-gateway-service-core/openframe-gateway-service-core.md`](../../reference/architecture/openframe-gateway-service-core/openframe-gateway-service-core.md), and [`../../reference/architecture/openframe-client-core/openframe-client-core.md`](../../reference/architecture/openframe-client-core/openframe-client-core.md).

### Gateway Routing

`configs/base/openframe-gateway.yml` defines the routes that make the gateway the single HTTP ingress point:

| Route | Destination |
| --- | --- |
| `/sas/**` | Authorization Server |
| `/api-docs/**` | External API documentation |
| `/api/**` | OpenFrame API |
| `/clients/**` | OpenFrame Client service |
| `/**` | OpenFrame frontend |

## Data Flow

A typical authenticated request enters through the gateway, is routed to a service, reads or writes tenant data in MongoDB, and may emit both a NATS message (for operational/agent commands) and a durable Kafka event (for downstream projection by the Stream service into Pinot).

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

Service-specific datasource wiring is declared per service in `configs/base/`: `openframe-api.yml`, `openframe-client.yml`, `openframe-external-api.yml`, `openframe-management.yml`, and `openframe-stream.yml` each point `spring.oss-tenant.kafka.bootstrap-servers` at `kafka.datasources.svc.cluster.local` and `nats.spring.server` at `nats.datasources.svc.cluster.local`. Shared datasource endpoints — MongoDB, the three-node Redis cluster, Cassandra, and the Pinot controller/broker — are declared once in `configs/base/application.yml`.

### Rust Agent Enrollment Flow

The Rust client (`clients/openframe-client`, Cargo package `openframe-client`, binary built from `src/main.rs`) depends on `openframe-agent-lib` pulled directly from the `flamingo-stack/openframe-oss-lib` git tag `v0.0.5` (see `clients/openframe-client/Cargo.toml`). It registers through the gateway, authenticates, and then communicates primarily over NATS and the OpenFrame Client service for commands, tool installs, and reporting — the architecture documented in [`../../reference/architecture/openframe-client-core/openframe-client-core.md`](../../reference/architecture/openframe-client-core/openframe-client-core.md) and [`../../reference/architecture/openframe-client-java-core/openframe-client-java-core.md`](../../reference/architecture/openframe-client-java-core/openframe-client-java-core.md).

## Key Design Decisions

### Thin Tenant Applications, Fat Shared Libraries

Every Java service's `main` class in this repository (`ApiApplication`, `OpenFrameAuthorizationServerApplication`, `GatewayApplication`, `ClientApplication`, `ManagementApplication`, `StreamApplication`, `ConfigServerApplication`, `ExternalApiApplication`) is a bootstrap shell: it declares `@SpringBootApplication`, an explicit `@ComponentScan` over a small set of package roots (`com.openframe.api`, `com.openframe.data`, `com.openframe.core`, `com.openframe.notification`, `com.openframe.kafka`, and so on), and calls `SpringApplication.run`. All controllers, GraphQL datafetchers, persistence repositories, and domain services are supplied by the pinned `7.0.11` OpenFrame OSS Library artifacts. This keeps the tenant repository focused on composition, deployment, and tenant-specific overrides (for example `ClientApplication` excludes `CassandraHealthIndicator` from its component scan, and `openframe-management`'s `NoAdditionalStreamConfigurationProvider` declares that this deployment needs no extra NATS streams), while shared business logic is versioned and released independently upstream.

### Single Pinned Library Version Across Services

All `com.openframe.oss:*` dependencies in the root `pom.xml` share one property, `openframe.libs.version` (`7.0.11`), and the Rust client pins `openframe-agent-lib` to tag `v0.0.5`. Every service therefore upgrades the shared library in lockstep rather than independently, which keeps API contracts, data models, and security behavior consistent across the API, gateway, authorization server, client, management, and stream services at any given release.

### Gateway as the Single Ingress and Policy Enforcement Point

Rather than each service handling its own authentication and routing, `configs/base/openframe-gateway.yml` centralizes routing (`/sas/**`, `/api-docs/**`, `/api/**`, `/clients/**`, `/**`) behind `openframe-gateway-service-core`, which supplies OAuth2/JWT enforcement, API-key protection, client-version controls, audit support, and NATS-over-WebSocket and MeshCentral WebSocket relaying (see [`../../reference/architecture/openframe-gateway-service-core/security-and-gateway-filters.md`](../../reference/architecture/openframe-gateway-service-core/security-and-gateway-filters.md) and [`../../reference/architecture/openframe-gateway-service-core/websocket-relay-and-tool-routing.md`](../../reference/architecture/openframe-gateway-service-core/websocket-relay-and-tool-routing.md)).

### Dual Messaging Paths: NATS for Operational Commands, Kafka for Durable Events

The architecture deliberately separates two message buses. NATS carries low-latency, machine-scoped operational traffic — agent commands, tool installation, remote access, and heartbeats — consumed directly by the Rust and Java client runtimes. Kafka carries durable domain events and CDC output (via Debezium Connect) that the Stream service consumes to enrich and project into MongoDB and Pinot for analytics and history. This split keeps agent-facing traffic responsive while keeping the event-sourcing/analytics pipeline durable and replayable.

### Tenant-Aware, Fail-Open Cross-Cutting Policies

Shared library modules consumed by every service apply the same tenant-aware and fail-open patterns rather than each service reimplementing them: `TenantIdProvider` and `X-Tenant-Domain` resolution (via `openframe-api-service-core`'s tenant-domain provider, documented at [`../../reference/architecture/openframe-api-service-core/tenant-domain-provider/tenant-domain-provider.md`](../../reference/architecture/openframe-api-service-core/tenant-domain-provider/tenant-domain-provider.md)), tenant-prefixed OAuth issuers and tenant-scoped JWT signing keys in the authorization server, and a fail-open disposable-email-domain check in `openframe-core`'s email policy (documented at [`../../reference/architecture/openframe-core/email_domain_policy.md`](../../reference/architecture/openframe-core/email_domain_policy.md)) that treats a third-party lookup outage as "not disposable" rather than blocking registration.

### Jackson 2 Compatibility During the Jackson 3 Migration

The platform runs on Jackson 3 (via the Spring Boot 4.1.1 BOM, with explicit `jackson-bom.version` and `jackson-2-bom.version` overrides in the root `pom.xml` for CVE fixes) but preserves Jackson 2 constructor-selection semantics through `openframe-core`'s `Jackson2CompatibilityAutoConfiguration` and `PreferNoArgsConstructorIntrospector`, documented in [`../../reference/architecture/openframe-core/jackson_compatibility.md`](../../reference/architecture/openframe-core/jackson_compatibility.md). This avoids silently skipping field initializers or builder defaults for partial or legacy JSON payloads across every service that deserializes API, event, or partner data.

### Deployment via Argo CD Wave Ordering

`manifests/apps/values.yaml` orders Argo CD applications in waves (`-1` for namespaces, `0` for platform and datasource services) so that `namespace-platform`, `ingress-nginx`, `dev-tools`, and `openframe-config` are ready before datasources (`cassandra`, `kafka`, `mongodb`, `mongodb-meshcentral`, `mysql-fleetmdm`, `nats`, `pinot`, `redis-cluster`, `zookeeper`), which in turn precede the tenant application chart. This ordering avoids services starting before their required infrastructure, particularly important for Kafka/Zookeeper and the Debezium CDC pipeline.

## Related Documentation

For environment setup and local development, see [`../setup/environment.md`](../setup/environment.md) and [`../setup/local-development.md`](../setup/local-development.md). For contribution guidelines, see [`../contributing/guidelines.md`](../contributing/guidelines.md). For security practices, see [`../security/README.md`](../security/README.md). For the complete generated module reference, start at [`../../reference/architecture/README.md`](../../reference/architecture/README.md).

The OpenFrame CLI tooling referenced by developer workflows is maintained in a separate repository: [flamingo-stack/openframe-cli](https://github.com/flamingo-stack/openframe-cli).

Community support and project discussion for OpenFrame OSS Tenant happen on the [OpenMSP Slack community](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA) rather than through GitHub Issues or Discussions.
