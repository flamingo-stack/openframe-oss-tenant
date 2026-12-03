## Quick Start

OpenFrame OSS Tenant is the deployable service and platform repository for the OpenFrame multi-service environment. It is a Kubernetes/Helm-first project: Spring Boot services (API, authorization server, client, config, external API, gateway, management, stream) are packaged as container images and deployed through Argo CD applications, alongside a Rust-based OpenFrame Client agent. There is no local `docker-compose` setup in this repository — the supported path to a running system is building the Maven services and deploying the Helm manifests (or building images and loading them into a cluster you control).

This page gets you from a clone to a buildable set of services and a mental model of what "Hello World" means for this platform. For background on the platform and its purpose, see [Introduction](./introduction.md); for required tools and versions, see [Prerequisites](./prerequisites.md).

> **Note:** This repository has no interactive setup CLI and no bundled `docker-compose.yml`. The verified setup entry points are the root `pom.xml` (Maven, multi-module build) and the Helm manifests under `manifests/`.

### What You Are Building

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

    Agent["Rust OpenFrame Client"] --> Gateway
    Agent --> Nats
```

Nine Maven artifacts are published from this repository (`com.openframe:openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`, `openframe-test`, all at `1.0.0-SNAPSHOT`), plus the Rust `openframe_client` crate (`0.1.0`) under `clients/openframe-client`. Every service pulls in the OpenFrame OSS Library (`com.openframe.oss:*`, pinned at `7.0.11`, maven) and the Rust client pulls in `openframe_agent_lib` at tag `v0.0.5` — both published from the separate [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) repository. No other repository is currently recorded as consuming artifacts from this one (`get_repo_ecosystem`, coverage: partial — an empty consumer list here does not prove nothing depends on it).

### TL;DR: 5-Minute Setup

These steps get the Java services compiling and the Rust client building locally. They do not stand up the full platform (databases, Kafka, NATS, gateway routing) — that requires the Helm/Argo CD deployment described further down.

#### 1. Clone the Repository

```bash
git clone https://github.com/flamingo-stack/openframe-oss-tenant.git
cd openframe-oss-tenant
```

#### 2. Build the Java Services with Maven

The root `pom.xml` declares a multi-module Maven project (`com.openframe:openframe-parent`) built on Spring Boot `4.1.1` and Java `25`, aggregating nine service modules under `openframe/services/`:

```text
openframe/services/openframe-config
openframe/services/openframe-api
openframe/services/openframe-client
openframe/services/openframe-stream
openframe/services/openframe-management
openframe/services/openframe-gateway
openframe/services/openframe-external-api
openframe/services/openframe-authorization-server
openframe/services/openframe-test
```

Each service's own `pom.xml` (for example `openframe/services/openframe-api/pom.xml`) pulls in one or more `com.openframe.oss:*` artifacts at version `7.0.11` from the OpenFrame OSS Library — `openframe-api-service-core` for the API service, `openframe-authorization-service-core` for the authorization server, `openframe-client-core` for the client service, `openframe-config-core` for the config server, and `openframe-external-api-service-core` for the external API. These are resolved from your configured Maven repository, so you need access to wherever the organization publishes `com.openframe.oss` artifacts before the build can resolve dependencies.

Build everything from the repository root:

```bash
mvn clean package -U --batch-mode --no-transfer-progress
```

To build a single service only (matching what the Dockerfiles do in CI), build with `-pl` and `-am` so its module dependencies are included, for example for the API service:

```bash
mvn clean package -U -pl openframe/services/openframe-api -am \
    --batch-mode --no-transfer-progress -Dmaven.test.skip=true
```

> Each service's `Dockerfile` (for example `openframe/services/openframe-api/Dockerfile`) runs this same `mvn clean package` pattern inside a `eclipse-temurin:25-jdk-alpine-3.23` build stage, reading Maven credentials from `.mvn/settings.xml` and a `GITHUB_TOKEN` build secret, then copies the resulting jar into a slim `eclipse-temurin:25-jre-alpine-3.23` runtime image.

#### 3. Build the Rust OpenFrame Client

The endpoint agent lives at `clients/openframe-client` and is a thin binary (`src/main.rs`) over the `openframe-agent-lib` crate, consumed directly from the OpenFrame OSS Library's Git repository:

```toml
openframe-agent-lib = { git = "https://github.com/flamingo-stack/openframe-oss-lib.git", tag = "v0.0.5" }
```

Its `Makefile` requires the `OPENFRAME_VERSION` environment variable at build time (the library's build script panics without it):

```bash
cd clients/openframe-client
make build OPENFRAME_VERSION=0.0.0-dev
```

Other useful targets in that `Makefile`: `make fmt`, `make clippy`, `make lint` (format-check plus clippy with warnings as errors), and `make test` (builds, then runs `cargo test --release --locked`).

#### 4. Review What Gets Deployed

Full platform startup is a Kubernetes/Helm concern, not a local script. The deployment chain is defined under `manifests/`:

- `manifests/apps` — Argo CD application definitions (platform, datasources, tenant waves).
- `manifests/platform` — ingress, dev tools, and the `openframe-config` platform app.
- `manifests/datasources` — MongoDB, MongoDB (MeshCentral), MySQL (FleetMDM), Redis Cluster, Cassandra, Kafka, Zookeeper, NATS, Pinot, Debezium Connect.
- `manifests/tenant` — the tenant-facing chart that wires together `openframe-gateway`, `openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-external-api`, `openframe-management`, `openframe-stream`, FleetMDM, MeshCentral, and the OpenFrame frontend image.

Before touching any of this, read [Prerequisites](./prerequisites.md) for the tools you need (Maven, a JDK compatible with Java `25`, Rust/Cargo, and a Kubernetes toolchain for the manifests), then [Local Development Environment Setup](../development/setup/local-development.md) and [Development Environment](../development/setup/environment.md) for day-to-day workflow details.

### Hello World: A Request Through the Gateway

Because this repository is a backend platform rather than a library with a single entry-point function, the most representative "Hello World" is tracing one HTTP request from the edge to a backing service and back — this is the same flow every OpenFrame UI action and CLI call ultimately uses.

The gateway's configured routes, from `configs/base/openframe-gateway.yml`, are:

| Route id | Path predicate | Destination |
|---|---|---|
| `sas` | `/sas/**` | `openframe-authorization-server.tenant.svc.cluster.local` |
| `swagger-api-docs` | `/api-docs/**` | `openframe-external-api.tenant.svc.cluster.local` |
| `openframe-api` | `/api/**` | `openframe-api.tenant.svc.cluster.local` |
| `openframe-client` | `/clients/**` | `openframe-client.tenant.svc.cluster.local` |
| `openframe-ui-spa` | `/**` | `openframe-frontend.tenant.svc.cluster.local` |

A request to `/api/**` against a running deployment is routed by `openframe-gateway` to the `openframe-api` service, which is the `ApiApplication` Spring Boot entry point (`openframe/services/openframe-api/src/main/java/com/openframe/api/ApiApplication.java`). That class does two things on startup: it logs `Starting OpenFrame API`, then calls `SpringApplication.run(ApiApplication.class, args)`. Its `@ComponentScan` pulls in `com.openframe.api`, `com.openframe.data`, `com.openframe.core`, `com.openframe.notification`, and `com.openframe.kafka` — which is how the API service gets its controllers, GraphQL data fetchers, MongoDB/Redis/Cassandra/Pinot access, shared validation, email notification, and Kafka integration without declaring any of that logic in the application module itself.

```mermaid
sequenceDiagram
    participant User as User or Agent
    participant Gateway as OpenFrame Gateway
    participant Service as OpenFrame API
    participant Mongo as MongoDB
    participant Kafka as Kafka
    participant Nats as NATS

    User->>Gateway: GET /api/...
    Gateway->>Service: Route request (Path=/api/**)
    Service->>Mongo: Read or write tenant data
    Service->>Nats: Publish operational command or event
    Service->>Kafka: Publish durable domain event
    Service-->>Gateway: Response
    Gateway-->>User: Result
```

The equivalent for every other service follows the same shape: a thin `*Application` class with `@SpringBootApplication`, an explicit `@ComponentScan` list, and `SpringApplication.run(...)` in `main`. For example:

- `OpenFrameAuthorizationServerApplication` (`openframe/services/openframe-authorization-server/src/main/java/com/openframe/authz/OpenFrameAuthorizationServerApplication.java`) additionally declares `@EnableDiscoveryClient` and scans `com.openframe.authz`, `com.openframe.core`, `com.openframe.data`, `com.openframe.notification`.
- `ClientApplication` (`openframe/services/openframe-client/src/main/java/com/openframe/client/ClientApplication.java`) scans `com.openframe.data`, `com.openframe.client`, `com.openframe.core`, `com.openframe.security`, `com.openframe.kafka.producer`, and explicitly excludes `CassandraHealthIndicator` from its scan.
- `GatewayApplication` (`openframe/services/openframe-gateway/src/main/java/com/openframe/gateway/GatewayApplication.java`) scans `com.openframe.gateway`, `com.openframe.core`, `com.openframe.data`, `com.openframe.security`.
- `ManagementApplication` (`openframe/services/openframe-management/src/main/java/com/openframe/management/ManagementApplication.java`) scans `com.openframe.management`, `com.openframe.data`, `com.openframe.core`, also excluding `CassandraHealthIndicator`. Alongside it, `NoAdditionalStreamConfigurationProvider` (`openframe/services/openframe-management/src/main/java/com/openframe/management/initializer/NoAdditionalStreamConfigurationProvider.java`) returns an empty `List.of()` for additional NATS JetStream streams — this OSS distribution has no AI chat feature, so it needs nothing beyond the standard streams.
- `StreamApplication` (`openframe/services/openframe-stream/src/main/java/com/openframe/stream/StreamApplication.java`) adds `@EnableKafka` and scans `com.openframe.stream`, `com.openframe.data`, `com.openframe.kafka.producer`. Its `LogsEventListener` (`openframe/services/openframe-stream/src/main/java/com/openframe/stream/listener/LogsEventListener.java`) consumes the `logs.events`-style topic configured under `openframe.oss-tenant.kafka.topics.inbound.logs-events.name`, resolves the concrete event type from the `message-type` Kafka header, and forwards both to `GenericJsonMessageProcessor`.
- `ExternalApiApplication` (`openframe/services/openframe-external-api/src/main/java/com/openframe/external/ExternalApiApplication.java`) scans `com.openframe.external`, `com.openframe.data`, `com.openframe.core`, `com.openframe.api`, `com.openframe.kafka`.
- `ConfigServerApplication` (`openframe/services/openframe-config/src/main/java/com/openframe/config/ConfigServerApplication.java`) is the smallest of all: just `@SpringBootApplication` plus `@Slf4j`, with no explicit `@ComponentScan` — configuration-server behavior comes entirely from the `openframe-config-core` dependency.

### Expected Output / Results

**Maven build.** A successful `mvn clean package` produces a `target/*.jar` under each service module (for example `openframe/services/openframe-api/target/*.jar`), which is exactly what each `Dockerfile` copies into its runtime stage as `app.jar`.

**Rust build.** A successful `make build` in `clients/openframe-client` produces the `openframe-client` binary under `target/release/` (per the crate's `[[bin]]` section in `Cargo.toml`), built against the tagged `openframe-agent-lib` dependency.

**Running service (API example).** When `openframe-api` starts successfully in a deployed environment, its log output includes the `Starting OpenFrame API` line from `ApiApplication`, followed by standard Spring Boot startup logging as the context initializes MongoDB, Redis, Cassandra, Pinot, Kafka, and NATS connections per `configs/base/application.yml` and `configs/base/openframe-api.yml`. Management/health endpoints are exposed under the shared `management.endpoints.web.base-path` of `/management/${RELEASE_VERSION:v1}` with `health`, `info`, `metrics`, and `prometheus` included, as configured in `configs/base/application.yml`.

**Routing.** Once the gateway and API service are both reachable inside the cluster, a request to `/api/**` on the gateway's exposed address is proxied to `openframe-api.tenant.svc.cluster.local` and returns that service's response — this is the "Hello World" round trip for the platform.

> If a Spring Boot service fails to start, the most common causes documented alongside these applications are: a component placed outside the explicit `@ComponentScan` package list, a missing or invalid value for a property the scanned libraries require, or an unreachable backing datastore (MongoDB, Redis, Cassandra, Kafka, NATS, or Pinot) referenced in `configs/base/application.yml` and the per-service config files.

### Where Configuration Lives

Shared, cross-service settings live in `configs/base/application.yml` — MongoDB URI, Redis cluster nodes, Cassandra contact points, Pinot controller/broker URLs, logging, OAuth2 token expirations, encryption settings, and the `openframe.tenant-isolation.enabled: true` flag (required so the shared libraries' tenant-aware repositories are registered; without it, services crash-loop on startup against library versions `>= 6.16`).

Service-specific overlays live alongside it:

```text
configs/base/openframe-api.yml
configs/base/openframe-client.yml
configs/base/openframe-external-api.yml
configs/base/openframe-gateway.yml
configs/base/openframe-management.yml
configs/base/openframe-stream.yml
```

Each service application also ships its own minimal `src/main/resources/application.yml` (for example `openframe/services/openframe-api/src/main/resources/application.yml`) that just sets `spring.application.name` and points `spring.config.import` at the config server (`optional:configserver:${SPRING_CONFIG_URL:...}`), deferring the real configuration to the `openframe-config` service and the shared `configs/base` files.

### Next Steps

- Read [Introduction](./introduction.md) for the platform's purpose and how OpenFrame OSS Tenant fits alongside Flamingo and OpenFrame as products.
- Work through [Prerequisites](./prerequisites.md) before attempting a full build or deployment.
- Follow [First Steps](./first-steps.md) once your toolchain is in place.
- For a deeper day-to-day workflow, see [Local Development Environment Setup](../development/setup/local-development.md) and [Development Environment](../development/setup/environment.md).
- For the full system architecture — service responsibilities, data flow, and shared-library dependencies — see [Architecture Reference](../reference/architecture/README.md) and [Ecosystem](../reference/architecture/ecosystem.md).
- For contribution workflow and review expectations, see [Contributing Guidelines](../development/contributing/guidelines.md), [Testing](../development/testing/README.md), and [Security](../development/security/README.md).
- To manage devices from a machine (enrolling, running the agent), use the external **OpenFrame CLI**, maintained separately at [flamingo-stack/openframe-cli](https://github.com/flamingo-stack/openframe-cli); see its [installation instructions](https://github.com/flamingo-stack/openframe-cli#installation) and [documentation](https://github.com/flamingo-stack/openframe-cli/tree/main/docs). It is not part of this repository.
- For questions or help, the project is supported through the [OpenMSP Slack community](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA) rather than GitHub Issues or Discussions.
