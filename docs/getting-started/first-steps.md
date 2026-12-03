
# First Steps

This page picks up right after you have installed OpenFrame OSS Tenant, either by cloning the repository and running Maven locally or by deploying the Helm charts under `manifests/` onto a Kubernetes cluster. If you have not finished installation yet, start with [Introduction](./introduction.md), [Prerequisites](./prerequisites.md), or [Quick Start](./quick-start.md).

OpenFrame OSS Tenant is a multi-module service repository: it builds nine Spring Boot/Maven services (`openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`, `openframe-test`) plus a Rust agent binary (`openframe_client`), and it ships the Helm/Argo CD manifests that deploy them together with their datastores.

> **Note:** This repository does not publish default credentials. Wherever you would normally see a sample password or API key, this guide says "Refer to your environment configuration" instead.

## The First 5 Things To Do After Installation

### 1. Confirm Which Services Actually Started

The platform is nine separate deployable artifacts, not one monolith. After your Maven build or Helm deployment completes, verify each service came up rather than assuming a single health check covers everything:

| Service | Maven Artifact | Container Image (ghcr.io/flamingo-stack/openframe-oss-tenant/...) |
|---|---|---|
| API | `com.openframe:openframe-api` | `openframe-api` |
| Authorization Server | `com.openframe:openframe-authorization-server` | `openframe-authorization-server` |
| Client | `com.openframe:openframe-client` | `openframe-client` |
| Config Server | `com.openframe:openframe-config` | `openframe-config` |
| External API | `com.openframe:openframe-external-api` | `openframe-external-api` |
| Gateway | `com.openframe:openframe-gateway` | `openframe-gateway` |
| Management | `com.openframe:openframe-management` | `openframe-management` |
| Stream | `com.openframe:openframe-stream` | `openframe-stream` |

The quickest internal check is the API service's health endpoint, which is intentionally dependency-free so it works even before the domain services are wired up:

```text
GET /health
```

returns a plain-text `OK` with HTTP 200 (see `HealthController` in the API service core, surfaced through the gateway's `/api/**` route).

### 2. Point Every Service at the Config Server

Every Spring Boot application in this repository imports its configuration optionally from the Config Server at startup, for example in `openframe/services/openframe-api/src/main/resources/application.yml`:

```yaml
spring:
  application:
    name: openframe-api
  config:
    import: "optional:configserver:${SPRING_CONFIG_URL:http://openframe-config.microservices.svc.cluster.local:8888}"
```

The same pattern appears in `openframe-authorization-server` and `openframe-client`. Because the import is `optional`, a missing Config Server does not block startup, but services will run with only their local `application.yml` defaults until it is reachable. Confirm `SPRING_CONFIG_URL` (or the in-cluster DNS name `openframe-config.microservices.svc.cluster.local:8888`) resolves and is answering before relying on shared configuration from `configs/base/application.yml`.

### 3. Verify the Datasources the Shared Config Expects

`configs/base/application.yml` centralizes the connection settings every service inherits: MongoDB, the Redis cluster, Cassandra, and Pinot. Confirm each is reachable in your environment:

- **MongoDB** — `spring.mongodb.uri`, pointed by default at `mongodb-0.mongodb.datasources.svc.cluster.local:27017`.
- **Redis Cluster** — three nodes under `spring.data.redis.cluster.nodes` (`redis-cluster-0/1/2.redis-cluster-headless.datasources.svc.cluster.local:6379`).
- **Cassandra** — `spring.data.cassandra.contact-points: cassandra.datasources.svc.cluster.local`, keyspace `openframe_events`.
- **Pinot** — controller and broker URLs (`pinot-controller.datasources.svc.cluster.local:9000`, `pinot-broker.datasources.svc.cluster.local:8099`).

Service-specific configuration files add Kafka and NATS endpoints on top of these. For example, `configs/base/openframe-api.yml` points `openframe-api` at `kafka.datasources.svc.cluster.local` and `nats.datasources.svc.cluster.local`; the same two datasources are configured for `openframe-client`, `openframe-external-api`, `openframe-management`, and `openframe-stream` in their respective `configs/base/openframe-*.yml` files.

If you deployed through the Argo CD manifests, these datasources are the `manifests/datasources/*` applications (`cassandra`, `kafka`, `mongodb`, `mongodb-meshcentral`, `mysql-fleetmdm`, `nats`, `pinot`, `redis-cluster`, `zookeeper`), installed with wave `0` after the `namespace-datasources` wave `-1` app, per `manifests/apps/values.yaml`.

### 4. Check Gateway Routing

`openframe-gateway` is the single HTTP ingress for the platform. Its routes are defined in `configs/base/openframe-gateway.yml`:

| Route ID | Path | Destination |
|---|---|---|
| `sas` | `/sas/**` | `openframe-authorization-server` |
| `swagger-api-docs` | `/api-docs/**` | `openframe-external-api` |
| `openframe-api` | `/api/**` | `openframe-api` |
| `openframe-client` | `/clients/**` | `openframe-client` |
| `openframe-ui-spa` | `/**` | `openframe-frontend` |

Confirm you can reach the gateway and that each of these prefixes responds from the right backend before moving on to feature testing. This is also the quickest way to notice a misconfigured service: a `/api/**` request that times out usually means `openframe-api` itself, not the gateway, failed to start.

### 5. Review the Tenant-Isolation and Delivery Defaults

`configs/base/application.yml` enables tenant isolation for every service:

```yaml
openframe:
  tenant-isolation:
    enabled: true
  redis:
    tenant-id: default
```

This flag is required: OpenFrame OSS Library 7.0.11 registers services that constructor-require tenant-aware repositories, and those only exist when tenant isolation is on. Leaving it off causes every Java service to crash-loop at startup. Do not disable this setting unless you fully understand the consequence documented in `configs/base/application.yml`.

The same file also configures the **machine delivery engine** (how the platform tracks delivery of commands/config to agents), which starts with its sweep job disabled:

```yaml
openframe:
  delivery:
    dispatch-topic: delivery-dispatch
    sweep:
      enabled: false
```

and feature toggles for client and tool-agent updates, both on by default:

```yaml
openframe:
  client:
    update:
      feature:
        enabled: true
  tool-agent:
    update:
      feature:
        enabled: true
```

Review these defaults against your operational needs before your first real rollout.

## Common Initial Configuration

### Encryption and Token Settings

`configs/base/application.yml` also defines shared security settings used across services:

```yaml
security:
  oauth2:
    token:
      access:
        expiration-seconds: 3600
      refresh:
        expiration-seconds: 604800
        max-refresh-count: 10080
  encryption:
    password: ${ENCRYPTION_PASSWORD:...}
    salt: ${ENCRYPTION_SALT:...}
```

Override `ENCRYPTION_PASSWORD` and `ENCRYPTION_SALT` through your deployment's environment-variable mechanism rather than relying on the checked-in defaults in a production environment. Refer to your environment configuration for the values that apply to your deployment.

### Gateway OAuth Client (Identity Provider Bootstrap)

The gateway authenticates to the authorization server as an OAuth client. That client is created (or reconciled) automatically by the `openframe-idp-configuration` scheduler running inside `openframe-management`, but only when explicitly enabled:

```yaml
openframe:
  management:
    idp:
      init:
        enabled: true
```

When enabled, it reads `openframe.gateway.oauth.client-id`, `openframe.gateway.oauth.client-secret`, and `openframe.gateway.oauth.redirect-uri`, plus the token-expiration properties above, and creates a confidential OAuth client using `client_secret_basic` authentication with PKCE required. If you rotate the gateway's client secret later, update the configuration and restart both `openframe-management` and every `openframe-gateway` instance together — an uncoordinated rotation causes authentication failures until both sides agree on the same secret.

### Logging

Every service points its Logback configuration at the Config Server:

```yaml
logging:
  config: ${SPRING_CONFIG_URL:http://openframe-config.platform.svc.cluster.local:8888}/logging/shared-logback-spring-logfmt.xml
```

The Config Server serves only lowercase alphanumeric `.xml` filenames from its `logging/` classpath directory (see the Config Core module), so a typo in a custom logging filename simply results in a 404 rather than exposing other classpath resources.

### Feature Flags Worth Reviewing on Day One

- `openframe.client.update.feature.enabled` and `openframe.tool-agent.update.feature.enabled` — control whether clients/tool agents can be force-updated from the platform.
- `openframe.delivery.sweep.enabled` — controls whether the delivery engine's periodic sweep job runs; it ships disabled.
- `openframe.management.idp.init.enabled` — controls whether the gateway's OAuth client is auto-provisioned.

Each is off or set to a conservative default out of the box; turn them on deliberately once you understand their operational impact.

## Exploring Key Features

### 1. The API Service and Its GraphQL/REST Surface

`openframe-api` (entry point `ApiApplication`, scanning `com.openframe.api`, `com.openframe.data`, `com.openframe.core`, `com.openframe.notification`, `com.openframe.kafka`) is the main internal application boundary. It exposes:

- REST controllers for agent keys, API keys, devices, organizations, users, invitations, SSO configuration, release version, and force-agent operations.
- A GraphQL layer (via Netflix DGS) for RMM capabilities — ad-hoc command dispatch, OS update management, script automation, and software/vulnerability management — documented under [OpenFrame API Applications](../reference/architecture/openframe-api-applications/openframe-api-applications.md) and [API Datafetchers RMM](../reference/architecture/openframe-api-service-core/api-datafetchers-rmm/api-datafetchers-rmm.md).

Start by calling `GET /me` through the gateway (`/api/me`) once you have a valid session or token — it returns your principal ID, roles, tenant ID, and super-user status, or a `401` if unauthenticated. This is a fast way to confirm authentication is wired correctly end-to-end.

### 2. Authorization and Login Flows

`openframe-authorization-server` hosts OAuth2/OIDC flows: form login, OIDC login, password reset, invitation registration, native Apple sign-in, and session-backed onboarding. Its entry point is `OpenFrameAuthorizationServerApplication`, documented in [Openframe Authorization Server Applications](../reference/architecture/openframe-authorization-server-applications/openframe-authorization-server-applications.md). Traffic reaches it through the gateway's `/sas/**` route.

### 3. The External API for Programmatic/API-Key Access

`openframe-external-api` exposes a separate, API-key-authenticated REST surface at `/api/v1/**` (routed through the gateway at `/api-docs/**` for its OpenAPI docs) covering customers, devices, tickets, knowledge base, logs, and integrated tools (including a scoped Fleet MDM proxy at `/tools/fleetmdm-server/...`). See [Openframe External Api Service Core](../reference/architecture/openframe-external-api-service-core/openframe-external-api-service-core.md) for the full contract, including cursor pagination and the `X-API-Key` header format.

### 4. Agent/Client Management

`openframe-client` (service) and the Rust `openframe_client` binary (crate, built from `clients/openframe-client/src/main.rs` over the `openframe-agent-lib` dependency pinned to tag `v0.0.5`) together implement device/agent lifecycle: registration, heartbeats, package and OS updates, tool installation, and NATS/Kafka messaging. Explore device-facing operations through the API service's `ForceAgentController` endpoints (tool-agent install/update/reinstall, client update/uninstall, feature-flag delivery) once you have at least one agent connected.

### 5. Management, Stream, and Analytics

- `openframe-management` runs scheduled/administrative jobs: feature-flag and client-configuration initialization, NATS stream setup (see `NoAdditionalStreamConfigurationProvider`, which confirms this OSS distribution needs no JetStream streams beyond the baseline ones), Fleet MDM integration, and package-catalog synchronization.
- `openframe-stream` consumes Kafka events (including Debezium CDC), enriches them with tenant and device context, and writes both operational state (MongoDB) and analytics projections (Pinot).

Explore these by watching Kafka topics via the `kafka-ui` tool deployed under `manifests/platform/dev-tools` once your cluster is up, and by querying Pinot through its controller/broker endpoints for device and operational analytics.

### 6. The CLI (External Repository)

Day-to-day operational tasks (bootstrapping environments, running common workflows) are handled by the separate **OpenFrame CLI**, maintained at [flamingo-stack/openframe-cli](https://github.com/flamingo-stack/openframe-cli). Installation and usage instructions live in that repository's own [installation guide](https://github.com/flamingo-stack/openframe-cli#installation) and [docs](https://github.com/flamingo-stack/openframe-cli/tree/main/docs); this tenant repository does not vendor or redistribute it.

## Deployment Topology at a Glance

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
    ClientSvc --> Kafka
    ClientSvc --> Nats
    Stream["Stream Service"] --> Kafka
    Stream --> Mongo
    Stream --> Pinot

    Agent["Rust OpenFrame Client"] --> Gateway
    Agent --> Nats
```

For the full dependency graph, including every upstream OpenFrame OSS Library artifact this repository pins at version `7.0.11`, see [Ecosystem](../reference/architecture/ecosystem.md). No other repository is currently recorded as consuming artifacts published from this one — it sits at the end of the dependency chain, consuming the library rather than being consumed.

## Where to Get Help

This project does not use GitHub Issues or GitHub Discussions. Community support, questions, and project discussion happen in the **OpenMSP Slack community**:

- Join: https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA
- Community site: https://www.openmsp.ai/

For architectural context while you explore, the generated reference documentation is the best starting point:

- [OpenFrame OSS Tenant Architecture Overview](../reference/architecture/README.md) — end-to-end architecture, deployment chain, gateway routes, and shared library modules.
- [Ecosystem](../reference/architecture/ecosystem.md) — published artifacts, pinned upstream versions, and delivery chain.

If you need to go deeper on a specific subsystem while exploring features, the per-module reference pages are organized by service: for example [Openframe Api Service Core](../reference/architecture/openframe-api-service-core/openframe-api-service-core.md), [Openframe Gateway Service Core](../reference/architecture/openframe-gateway-service-core/openframe-gateway-service-core.md), and [Openframe Client Core](../reference/architecture/openframe-client-core/openframe-client-core.md).

## Continuing From Here

Once the five startup checks above pass and your initial configuration is in place, the next logical steps are development-environment specific:

- [Development Overview](../development/README.md) for how the codebase is organized day-to-day.
- [Environment Setup](../development/setup/environment.md) and [Local Development](../development/setup/local-development.md) to build and run services from source.
- [Security](../development/security/README.md) to review authentication, tenant isolation, and secret-handling practices before going further.
- [Testing](../development/testing/README.md) to validate your changes.
- [Contributing Guidelines](../development/contributing/guidelines.md) if you plan to submit changes upstream.
- [Architecture Overview (Development)](../development/architecture/README.md) for a developer-facing view of how the services fit together, complementing the generated [Reference Architecture](../reference/architecture/README.md).
