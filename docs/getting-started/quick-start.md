
# Quick Start

This guide gets a single OpenFrame OSS Tenant service building and running locally in about 5 minutes, using only the tools confirmed in this repository: Maven (Java 25 / Spring Boot 4.1 services) and Cargo (the Rust `openframe-client` binary). For the full picture of how these services fit together, see [`../reference/architecture/README.md`](../reference/architecture/README.md).

> **Note on scope.** OpenFrame OSS Tenant is a multi-service platform (nine Maven modules plus a Cargo client) backed by MongoDB, Redis, Kafka, NATS, Cassandra, and Pinot. This Quick Start builds the code and explains how the pieces are wired; it does not stand up the full Kubernetes/Helm deployment. For the complete local environment (datastores, Kafka, NATS, Kubernetes manifests), see [`../development/setup/environment.md`](../development/setup/environment.md) and [`../development/setup/local-development.md`](../development/setup/local-development.md).

## TL;DR: 5-Minute Setup

### Prerequisites

| Requirement | Why |
|---|---|
| Java 25 JDK | `pom.xml` sets `<java.version>25</java.version>` and builds on `spring-boot-starter-parent` 4.1.1 |
| Maven | The repository root is a multi-module Maven build (`pom.xml` with `packaging: pom`) |
| Rust toolchain + Cargo | `clients/openframe-client/Cargo.toml` builds the `openframe-client` binary |
| GitHub token (for library resolution) | The Maven and Dockerfile builds pull `com.openframe.oss:*` artifacts at version `7.0.11` from the private OpenFrame OSS Library; the Dockerfiles consume this as a `GITHUB_TOKEN` build secret via `.mvn/settings.xml` |

See [`./prerequisites.md`](./prerequisites.md) for exact version checks and environment setup, and [`../development/setup/environment.md`](../development/setup/environment.md) for the broader datastore and messaging stack this platform depends on.

### Clone the Repository

```bash
git clone https://github.com/flamingo-stack/openframe-oss-tenant.git
cd openframe-oss-tenant
```

### Build the Java Services

The root `pom.xml` declares nine service modules under `openframe/services/`:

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

Build everything from the repository root:

```bash
mvn clean package -Dmaven.test.skip=true
```

To build and run just one service — the API service, for example:

```bash
mvn clean package -pl openframe/services/openframe-api -am -Dmaven.test.skip=true
java -jar openframe/services/openframe-api/target/*.jar
```

Each service module's `pom.xml` is a thin wrapper that pulls in its matching `com.openframe.oss:*-service-core` artifact at version `7.0.11` from the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib). For example, `openframe/services/openframe-api/pom.xml` depends on `openframe-api-service-core` and `openframe-data-redis`; `openframe/services/openframe-gateway` depends on `openframe-gateway-service-core` by way of the root `dependencyManagement` block in `pom.xml`.

> Every service module ships its own Spring Boot `application.yml` under `src/main/resources`, which imports external configuration from a Spring Cloud Config Server at `${SPRING_CONFIG_URL:http://openframe-config.microservices.svc.cluster.local:8888}` (see `openframe/services/openframe-api/src/main/resources/application.yml`). Outside a cluster, this import is marked `optional:`, so the service still starts; shared defaults come from `configs/base/application.yml`.

### Build the Rust Client

The agent binary lives at `clients/openframe-client` and is a thin wrapper over the shared `openframe-agent-lib` crate pulled from the OpenFrame OSS Library at tag `v0.0.5` (see `clients/openframe-client/Cargo.toml`). Build it with the provided `Makefile`:

```bash
cd clients/openframe-client
OPENFRAME_VERSION=0.0.0-dev make build
```

`OPENFRAME_VERSION` is required: `openframe-agent-lib`'s build script panics if it is unset, as noted in `clients/openframe-client/Makefile`.

## Basic "Hello World" Example

The simplest way to see one OpenFrame service start is to run `openframe-config`, the Spring Cloud Config Server, since it has no external datastore dependency declared in its own `pom.xml` (it only depends on `openframe-config-core`):

```bash
mvn clean package -pl openframe/services/openframe-config -am -Dmaven.test.skip=true
java -jar openframe/services/openframe-config/target/*.jar
```

The entry point is `com.openframe.config.ConfigServerApplication` (`openframe/services/openframe-config/src/main/java/com/openframe/config/ConfigServerApplication.java`):

```java
@SpringBootApplication
@Slf4j
public class ConfigServerApplication {

    public static void main(String[] args) {
        SpringApplication.run(ConfigServerApplication.class, args);
    }
}
```

Compare this to the API service's entry point, `com.openframe.api.ApiApplication` (`openframe/services/openframe-api/src/main/java/com/openframe/api/ApiApplication.java`), which logs `Starting OpenFrame API` and scans five package roots (`com.openframe.api`, `com.openframe.data`, `com.openframe.core`, `com.openframe.notification`, `com.openframe.kafka`) so that it can assemble controllers, data access, and messaging from the shared OpenFrame OSS Library modules at startup. Every service in this repository follows the same pattern: a small `@SpringBootApplication` class that declares a component-scan boundary, with the real behavior supplied by the pinned `7.0.11` library artifacts. See [`../reference/architecture/openframe-api-applications/openframe-api-applications.md`](../reference/architecture/openframe-api-applications/openframe-api-applications.md) for how that assembly works in detail.

### Running the Rust Client "Hello World"

After building, run the compiled binary directly:

```bash
./target/release/openframe-client
```

Its entire `main` function, in `clients/openframe-client/src/main.rs`, is a one-line delegation to the shared library:

```rust
fn main() -> anyhow::Result<()> {
    openframe::run()
}
```

All agent logic (registration, authentication, execution, logging) lives in `openframe-agent-lib`; this repository only supplies the thin binary entry point and its `Cargo.toml`/`Makefile` wiring.

## Expected Output

### `openframe-config`

On a successful start, Spring Boot's standard banner and startup log appear, ending with the embedded server listening and the application context fully initialized. Because `openframe-config` has no explicit datastore dependency in its own `pom.xml`, this is the fastest service to confirm a working JDK 25 + Maven build.

### `openframe-api`

Look for the application-specific log line emitted before the Spring Boot banner:

```text
Starting OpenFrame API
```

followed by Spring Boot's component-scan and context-initialization output. If `openframe-api` cannot reach the datastores declared in `configs/base/application.yml` and `configs/base/openframe-api.yml` (MongoDB, Redis, Kafka, NATS), startup will fail or the service will report degraded health at `/management/v1/health` (see the shared `management.endpoints.web.base-path` setting in `configs/base/application.yml`). Spinning up those datastores is covered in [`../development/setup/environment.md`](../development/setup/environment.md).

### `openframe-client` (Rust)

A clean build produces `target/release/openframe-client`. Running it without a configured OpenFrame backend will attempt the agent's normal registration/connection flow and fail to reach a server — this is expected in an isolated Quick Start; see [`../reference/architecture/openframe-client-core/openframe-client-core.md`](../reference/architecture/openframe-client-core/openframe-client-core.md) for what the agent does at startup.

## How the Pieces Fit Together

```mermaid
flowchart LR
    Users["Users and API Clients"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Auth["Authorization Server"]
    Gateway --> Api["OpenFrame API"]
    Gateway --> External["External API"]
    Gateway --> Client["OpenFrame Client"]
    Config["Config Server"] --> Api
    Config --> Auth
    Config --> External
    Config --> Client
    Config --> Gateway
    Api --> Mongo["MongoDB"]
    Api --> Kafka["Kafka"]
    Stream["Stream Service"] --> Kafka
    Stream --> Mongo
```

Every arrow in this diagram is backed by concrete configuration in this repository: the gateway's routes (`/sas/**` to the authorization server, `/api/**` to the API service, `/clients/**` to the client service, `/api-docs/**` to the external API) are declared in `configs/base/openframe-gateway.yml`, and each service's Kafka/NATS bootstrap servers are declared per-service in `configs/base/openframe-api.yml`, `configs/base/openframe-client.yml`, `configs/base/openframe-external-api.yml`, and `configs/base/openframe-management.yml`. This repository has no recorded downstream consumers in the organization's code graph — it is the tenant deployment unit, not a library other repositories import.

Container images for each service are published by the release workflow as `ghcr.io/flamingo-stack/openframe-oss-tenant/<service-name>` (see `.github/workflows/release.yml`), and the `manifests/tenant` Helm chart assembles them alongside Fleet MDM and MeshCentral for full-stack deployment.

## Next Steps

- Read [`./prerequisites.md`](./prerequisites.md) for a complete list of required tools and exact versions before building every module.
- Follow [`./first-steps.md`](./first-steps.md) for a guided walkthrough beyond this Quick Start.
- Set up the full local environment, including MongoDB, Redis, Kafka, NATS, Cassandra, and Pinot, with [`../development/setup/environment.md`](../development/setup/environment.md) and [`../development/setup/local-development.md`](../development/setup/local-development.md).
- Study the system architecture in [`../development/architecture/README.md`](../development/architecture/README.md) and [`../reference/architecture/README.md`](../reference/architecture/README.md).
- Review how each service is assembled from the OpenFrame OSS Library in the per-module reference docs, starting with [`../reference/architecture/openframe-api-applications/openframe-api-applications.md`](../reference/architecture/openframe-api-applications/openframe-api-applications.md), [`../reference/architecture/openframe-gateway-app/openframe-gateway-app.md`](../reference/architecture/openframe-gateway-app/openframe-gateway-app.md), and [`../reference/architecture/openframe-client-core/openframe-client-core.md`](../reference/architecture/openframe-client-core/openframe-client-core.md).
- Check the project's security practices in [`../development/security/README.md`](../development/security/README.md) before deploying anything beyond local experimentation.
- Review [`../development/testing/README.md`](../development/testing/README.md) for how to run the test suites, including the dedicated `openframe-test` service module.
- Read [`../development/contributing/guidelines.md`](../development/contributing/guidelines.md) before submitting changes. Note that this project does not use GitHub Issues or GitHub Discussions; community support and coordination happen on the [OpenMSP Slack community](https://www.openmsp.ai/).
- If you need the separately maintained OpenFrame CLI tooling, see the [openframe-cli repository](https://github.com/flamingo-stack/openframe-cli) and its [installation instructions](https://github.com/flamingo-stack/openframe-cli#installation) — it is not part of this repository.

[![Getting Started with OpenFrame - Organization Setup Basics](https://img.youtube.com/vi/-_56_qYvMWk/maxresdefault.jpg)](https://www.youtube.com/watch?v=-_56_qYvMWk)
