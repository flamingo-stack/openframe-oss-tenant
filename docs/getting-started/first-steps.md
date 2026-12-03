
# First Steps

This page walks through what to do right after you have an OpenFrame OSS Tenant deployment running: the handful of checks worth doing immediately, the configuration you should review, a tour of the services you now have, and where to ask for help if something does not match what you expected. It assumes you have already completed installation as described in [Introduction](./introduction.md), [Prerequisites](./prerequisites.md), and [Quick Start](./quick-start.md).

[![Getting Started with OpenFrame - Organization Setup Basics](https://img.youtube.com/vi/-_56_qYvMWk/maxresdefault.jpg)](https://www.youtube.com/watch?v=-_56_qYvMWk)

## What You Now Have Running

OpenFrame OSS Tenant is a multi-service platform assembled from Spring Boot applications, shared OpenFrame OSS Library modules, and Kubernetes/Helm manifests. A successful install brings up the following tenant services, each backed by a published Maven artifact and a container image under `ghcr.io/flamingo-stack/openframe-oss-tenant`:

| Service | Role |
| --- | --- |
| `openframe-gateway` | North-south entry point; routes `/api/**`, `/clients/**`, `/sas/**`, `/api-docs/**`, and `/**` (frontend) |
| `openframe-api` | Main tenant API (REST and GraphQL) |
| `openframe-authorization-server` | OAuth2 / OpenID Connect authorization server |
| `openframe-external-api` | Authenticated external REST API for programmatic/API-key access |
| `openframe-client` | Client and agent service runtime |
| `openframe-management` | Initialization, scheduled maintenance, feature flags, IdP reconciliation |
| `openframe-stream` | Kafka event processing and enrichment (device, software, RMM result events) |
| `openframe-config` | Spring Cloud Config Server, serving shared and per-service configuration |

Alongside these, the tenant deployment brings up datasource and platform charts: MongoDB, Redis Cluster, Kafka, NATS, Cassandra, Pinot, Zookeeper, ingress-nginx, Fleet MDM, and MeshCentral. The full inventory and how traffic moves between them is diagrammed in [Ecosystem](../reference/architecture/ecosystem.md) and [Architecture Overview](../reference/architecture/README.md).

```mermaid
flowchart TD
    Users["Users and API Clients"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Auth["Authorization Server"]
    Gateway --> Api["OpenFrame API"]
    Gateway --> External["External API"]
    Gateway --> Client["OpenFrame Client"]
    Gateway --> Frontend["OpenFrame Frontend"]
    Config["Config Server"] --> Gateway
    Config --> Api
    Config --> Auth
    Api --> Mongo["MongoDB"]
    Api --> Redis["Redis Cluster"]
    Api --> Kafka["Kafka"]
    Stream["Stream Service"] --> Kafka
    Stream --> Mongo
```

## The First 5 Things To Do

### 1. Confirm Every Service Reached A Healthy State

Each Spring Boot service exposes actuator endpoints under a version-prefixed management base path. The shared configuration in `configs/base/application.yml` sets:

```yaml
management:
  base-path: /management
  endpoints:
    web:
      base-path: /management/${RELEASE_VERSION:v1}
      exposure:
        include: health,info,metrics,prometheus
```

Check the health endpoint of each service (`openframe-api`, `openframe-gateway`, `openframe-authorization-server`, `openframe-external-api`, `openframe-client`, `openframe-management`, `openframe-stream`, `openframe-config`) through your cluster's internal routing or port-forwarding tooling. A service that never reports healthy almost always means one of its datasources (MongoDB, Redis, Kafka, NATS) is not reachable yet — check that first.

### 2. Verify The Config Server Is Serving Configuration

`openframe-config` is a Spring Cloud Config Server built from `openframe-config-core`. Every other service imports configuration from it at startup:

```yaml
spring:
  config:
    import: "optional:configserver:${SPRING_CONFIG_URL:http://openframe-config.microservices.svc.cluster.local:8888}"
```

Because the `import` is `optional:`, a service will still start if the config server is briefly unreachable, but it will run with incomplete configuration. Confirm `openframe-config` started first (wave 0 in the platform Argo CD application group) and that dependent services picked up their expected values. The config server also serves shared Logback XML resources at `/logging/{filename}` for centralized logging configuration — this is a useful smoke test: a successful fetch confirms the server and its Git-backed cache are both functioning.

### 3. Check The Gateway Routes

`openframe-gateway` is the single ingress point. Its routes, defined in `configs/base/openframe-gateway.yml`, are:

| Route ID | Path | Destination |
| --- | --- | --- |
| `sas` | `/sas/**` | `openframe-authorization-server` |
| `swagger-api-docs` | `/api-docs/**` | `openframe-external-api` |
| `openframe-api` | `/api/**` | `openframe-api` |
| `openframe-client` | `/clients/**` | `openframe-client` |
| `openframe-ui-spa` | `/**` | `openframe-frontend` |

Confirm the ingress-nginx platform application is up and that a request through the gateway to `/api-docs/**` or `/api/**` reaches the right backing service. If the frontend is not loading, this is the first place to check: it is the catch-all route behind the gateway.

### 4. Confirm The OAuth Client Was Provisioned

On first boot, `openframe-management` runs an identity-provider reconciliation step (`IdpConfigurationScheduler`, delivered via the `openframe-idp-configuration` library) that creates the gateway's registered OAuth client in MongoDB if it does not already exist, using `openframe.gateway.oauth.client-id`, `openframe.gateway.oauth.client-secret`, and `openframe.gateway.oauth.redirect-uri`. This runs once, five seconds after startup, coordinated by a ShedLock so only one management replica performs it.

If login or OAuth token exchange fails right after install, check the `openframe-management` logs for this initialization step before assuming the authorization server itself is misconfigured — a mismatched or not-yet-reconciled client secret between the gateway and the stored hash is a common first-boot cause.

### 5. Review Tenant Isolation And Security Defaults

The shared configuration enables tenant isolation by default:

```yaml
openframe:
  tenant-isolation:
    enabled: true
  redis:
    tenant-id: default
```

This flag must stay enabled for a single-tenant OSS deployment: OpenFrame OSS Library 7.0.11 registers services that require tenant-aware repositories, and disabling the flag leaves those beans unsatisfiable, crash-looping every Java service at startup. Also review (and replace for any non-trial environment) the encryption password and salt:

```yaml
security:
  encryption:
    password: ${ENCRYPTION_PASSWORD:kdCJxik7VWRlG5L8jKHBeJQK5unssi7u1uHOd01b75ilr8n}
    salt: ${ENCRYPTION_SALT:74f62c51327175b05abe1ad78030565c}
```

These values protect encrypted fields at rest. Do not keep the shipped defaults in any deployment beyond a local evaluation.

## Common Initial Configuration

### Shared Datasource Endpoints

Most tenant services inherit the same datasource configuration from `configs/base/application.yml` rather than declaring it per service:

- MongoDB: `spring.mongodb.uri` (and the legacy `spring.data.mongodb.uri` key, kept for Spring Boot 3 services during the migration to Spring Boot 4).
- Redis Cluster: three nodes under `spring.data.redis.cluster.nodes`.
- Cassandra: `spring.data.cassandra.contact-points`, keyspace `openframe_events`.
- Pinot: `pinot.controller.url` and `pinot.broker.url`.

Per-service configuration files (`configs/base/openframe-api.yml`, `configs/base/openframe-client.yml`, `configs/base/openframe-external-api.yml`, `configs/base/openframe-management.yml`, `configs/base/openframe-stream.yml`) layer Kafka (`spring.oss-tenant.kafka.bootstrap-servers`) and NATS (`nats.spring.server`) endpoints on top of the shared file. If you need to point a service at infrastructure outside the bundled datasource charts, these are the files to override.

### Delivery Engine Defaults

The shared configuration also configures the machine-delivery engine used for dispatching work to agents:

```yaml
openframe:
  delivery:
    dispatch-topic: delivery-dispatch
    sweep:
      enabled: false
      interval: 30000
    defaults:
      ack-threshold-seconds: 30
      max-attempts: 3
      offline-behavior: RETRY_ON_RECONNECT
      ttl-seconds: 604800
```

Review `defaults.max-attempts`, `defaults.ttl-seconds`, and `defaults.offline-behavior` if your environment has agents that are frequently offline — these values govern how long a dispatched command waits for an agent before giving up.

### Feature Flags

Two feature toggles are on by default and affect what client-facing functionality is active:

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

### Logging

All services point at the config server for a shared Logback configuration:

```yaml
logging:
  config: ${SPRING_CONFIG_URL:http://openframe-config.platform.svc.cluster.local:8888}/logging/shared-logback-spring-logfmt.xml
```

If you need service-specific log levels beyond what is already set (most packages default to `INFO`), adjust the `logging.level` block in `configs/base/application.yml` or the relevant per-service file.

## Exploring Key Features

### API And GraphQL Surface

`openframe-api` is the main tenant API, assembled from the `openframe-api-service-core` and `openframe-api-lib` library modules. It exposes both REST controllers (credentials, users, devices, organizations, invitations, SSO, knowledge-base resources, client configuration, health) and a GraphQL surface with data fetchers for devices, tickets, RMM operations (command execution, OS update management, software management, vulnerability data), and Relay-style node resolution. See [Openframe Api Service Core](../reference/architecture/openframe-api-service-core/openframe-api-service-core.md) and [Openframe Api Lib](../reference/architecture/openframe-api-lib/openframe-api-lib.md) for the full component map.

### External, API-Key-Authenticated API

`openframe-external-api` exposes a separate REST surface at `/api/v1/**` for programmatic integrations: customers, devices, tickets, knowledge base, logs, and an integrated-tool proxy (currently Fleet MDM, allow-listed and tenant-scoped). This is the service to reach for if you are building automation against OpenFrame rather than using the dashboard. Details are in [Openframe External Api Service Core](../reference/architecture/openframe-external-api-service-core/openframe-external-api-service-core.md).

### RMM: Commands, Scripts, And Software

Through the API's RMM data fetchers you can dispatch shell commands and scripts to managed machines, and install, update, or adopt software packages (Homebrew, Chocolatey, WinGet) across a device fleet. Execution results flow back through Kafka and are reconciled into execution-history and device-software projections by `openframe-stream`. Explore [Api Datafetchers RMM](../reference/architecture/openframe-api-service-core/api-datafetchers-rmm/api-datafetchers-rmm.md) and the stream-side handling in [Event Handlers And Destinations](../reference/architecture/openframe-stream-service-core/event_handlers_and_destinations.md).

### Agent Enrollment And Client Lifecycle

`openframe-client` runs the server-side agent enrollment, authentication, configuration delivery, and lifecycle services (registration, heartbeats, OS/package update reporting, remote-access commands) that the OpenFrame agent binary — built from `openframe_client` (Cargo) over `openframe-agent-lib` — talks to. Start with [Openframe Client Core Java](../reference/architecture/openframe-client-core-java/openframe-client-core-java.md) for the server side, and [Openframe Client Core](../reference/architecture/openframe-client-core/openframe-client-core.md) for the Rust agent foundation.

### Event Streaming

`openframe-stream` consumes Debezium change-data-capture events from Kafka and performs three kinds of work: converting general tool events into analytical events (Kafka + Loki), completing tracked command/script execution history from RMM results, and reconciling Fleet host software changes into the device-software projection. It also runs a Kafka Streams topology that joins Fleet activity and host-activity events within a five-second window to enrich policy and fleet events. See [Configuration And Kafka Streams](../reference/architecture/openframe-stream-service-core/configuration_and_kafka_streams.md) and [Event Handlers And Destinations](../reference/architecture/openframe-stream-service-core/event_handlers_and_destinations.md).

### Authorization And Identity

`openframe-authorization-server` is the tenant-aware OAuth 2.0 / OpenID Connect server behind `/sas/**`. It handles login, registration, invitation, password recovery, and session flows. The OAuth client used by the gateway is provisioned and kept in sync by the `openframe-idp-configuration` module running inside `openframe-management` — see [Openframe Idp Configuration](../reference/architecture/openframe-idp-configuration/openframe-idp-configuration.md) for the full reconciliation lifecycle, and [Openframe Authorization Server App](../reference/architecture/openframe-authorization-server-app/openframe-authorization-server-app.md) for the service entry point.

### CLI Tooling

Day-to-day operational tasks against an OpenFrame deployment are handled by the separate **OpenFrame CLI** tool, maintained at [flamingo-stack/openframe-cli](https://github.com/flamingo-stack/openframe-cli). Installation and usage instructions live in that repository's own [installation guide](https://github.com/flamingo-stack/openframe-cli#installation) and [documentation](https://github.com/flamingo-stack/openframe-cli/tree/main/docs); it is not part of this repository and is not bundled with the tenant services above.

## A Note On The Repository's Architecture

Almost all of the domain behavior you will interact with — controllers, data fetchers, security, persistence, messaging — is implemented in the pinned OpenFrame OSS Library at version `7.0.11`, not in this repository's own source. This repository's Java application classes (for example `ApiApplication`, `ExternalApiApplication`, `ConfigServerApplication`) are deliberately thin: they start Spring Boot and declare which library packages to scan. What this repository *does* own directly is application composition, tenant configuration under `configs/base/`, the Kubernetes/Helm manifests under `manifests/`, and release automation. Keep this in mind when exploring: a question about *how* a feature behaves is usually answered by the architecture docs under `docs/reference/architecture/`, while a question about *where it runs or how it's wired* is answered by this repository's configuration and manifests. The full picture, including the delivery chain to container images and Argo CD applications, is in [Architecture Overview](../reference/architecture/README.md) and [Ecosystem](../reference/architecture/ecosystem.md).

## Where To Go Next

- For local development workflows, environment setup, and running services outside a full cluster, see [Development](../development/README.md), [Environment Setup](../development/setup/environment.md), and [Local Development](../development/setup/local-development.md).
- To understand the platform's security posture (tenant isolation, encryption, OAuth) in more depth, see [Security](../development/security/README.md).
- To run or write tests against these services, see [Testing](../development/testing/README.md).
- To contribute changes, read [Contributing Guidelines](../development/contributing/guidelines.md) first.
- For the full architectural reference across every module, start at [Architecture Overview](../reference/architecture/README.md).

## Where To Get Help

OpenFrame does not use GitHub Issues or GitHub Discussions for support or feature requests. All community support, questions, and discussion happen on the **OpenMSP Slack community**: join at [openmsp.ai](https://www.openmsp.ai/) or directly via the [Slack invite link](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA).

If you believe you've found a reproducible bug in this repository's code, you can still open a pull request against [flamingo-stack/openframe-oss-tenant](https://github.com/flamingo-stack/openframe-oss-tenant/pulls) with a fix, but general questions, "how do I..." requests, and setup troubleshooting should go to the Slack community first — it is the fastest path to an answer and keeps the project's shared knowledge in one place.

For a broader look at what OpenFrame does and the wider Flamingo platform it is part of, the following product walkthrough is also available:

[![OpenFrame Product Walkthrough (Beta Access)](https://img.youtube.com/vi/awc-yAnkhIo/maxresdefault.jpg)](https://www.youtube.com/watch?v=awc-yAnkhIo)
