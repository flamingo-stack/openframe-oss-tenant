
# Development Environment Setup

This guide walks through setting up a local development environment for **OpenFrame OSS Tenant** (`flamingo-stack/openframe-oss-tenant`). The repository is a multi-service platform combining Spring Boot Java services, a Rust client agent, Kubernetes/Helm manifests, and release automation. Most domain behavior is supplied by the pinned `openframe-oss-lib` modules at version `7.0.11`; this repository assembles those modules into deployable services.

> For an architectural overview before you start coding, read [OpenFrame OSS Tenant Architecture](../../reference/architecture/README.md) and the [ecosystem reference](../../reference/architecture/ecosystem.md). For the first run-through of the stack, see [Quick Start](../../getting-started/quick-start.md) and [Prerequisites](../../getting-started/prerequisites.md).

## Repository Composition

| Area | Technology | Build Tool |
| --- | --- | --- |
| `openframe/services/*` | Java 25, Spring Boot 4.1.1 | Maven (root `pom.xml`) |
| `clients/openframe-client` | Rust (edition 2021) | Cargo |
| `manifests/*` | Helm charts, Argo CD applications | Helm / kubectl |
| `configs/base/*` | Shared and per-service Spring configuration (YAML) | n/a |

The Java services are modules of the root `pom.xml`: `openframe-config`, `openframe-api`, `openframe-client`, `openframe-stream`, `openframe-management`, `openframe-gateway`, `openframe-external-api`, `openframe-authorization-server`, and `openframe-test`. Each module has its own `pom.xml` under `openframe/services/<name>/pom.xml` and inherits from the parent at `../../../pom.xml`.

The Rust agent lives at `clients/openframe-client`, with its manifest at `clients/openframe-client/Cargo.toml`. Its `main.rs` is a thin entry point that calls into the `openframe-agent-lib` crate pulled from the `openframe-oss-lib` repository at tag `v0.0.5`.

## Required Development Tools

Install the following before opening the project:

| Tool | Why You Need It | Notes |
| --- | --- | --- |
| **JDK 25** | Compiles and runs all Java services | The parent `pom.xml` sets `java.version` to `25`; Spring Boot parent is `4.1.1` |
| **Apache Maven** | Builds and runs the Java modules | The repository builds from the root `pom.xml`; Maven resolves `com.openframe.oss:*` artifacts at version `7.0.11` from the OpenFrame OSS Library |
| **Rust toolchain (`cargo`, `rustc`)** | Builds the `openframe-client` agent | Edition 2021, per `clients/openframe-client/Cargo.toml` |
| **Lombok-aware IDE/compiler support** | Required for annotation processing | JDK 23+ no longer auto-discovers annotation processors; Lombok (`1.18.48`) and `spring-boot-configuration-processor` must be explicitly listed, which the parent POM already does under `maven-compiler-plugin` |
| **Node.js / npm** | Runs the OpenFrame frontend dev server referenced from VS Code tasks | Used by the `start-vue` and frontend-related `.vscode` launch configurations (`openframe-frontend`, `openframe-ui`) |
| **kubectl** and **Helm** | Work with the manifests under `manifests/` (datasources, platform, tenant charts) | Needed for any local or remote Kubernetes-based run |
| **Git** | Source control | Standard |
| **lldb** (or a debugger VS Code can drive through the `lldb` launch type) | Debugging the Rust client binary | Referenced by `.vscode/launch.json` configurations such as "OpenFrame Client Debug" |

> The [OpenFrame CLI](https://github.com/flamingo-stack/openframe-cli) is a separate, externally maintained tool. If your workflow uses it, install and configure it from its own repository — see [openframe-cli installation](https://github.com/flamingo-stack/openframe-cli#installation) and [its docs](https://github.com/flamingo-stack/openframe-cli/tree/main/docs). It is not part of this repository.

### Verifying Your Toolchain

```bash
java -version
mvn -version
cargo --version
kubectl version --client
helm version
```

## Cloning The Repository

```bash
git clone https://github.com/flamingo-stack/openframe-oss-tenant.git
cd openframe-oss-tenant
```

## Building The Java Services

All Java services share the root `pom.xml`, which declares the Spring Cloud BOM (`2025.1.3`), pins security-sensitive dependency versions (Jackson, Tomcat, BouncyCastle, Kafka's `lz4-java` fork, and others), and manages every `com.openframe.oss:*` artifact at `7.0.11`.

Build everything from the repository root:

```bash
mvn clean install
```

Build and run a single service, for example the API service:

```bash
cd openframe/services/openframe-api
mvn spring-boot:run
```

Each service's `pom.xml` depends on a corresponding `*-service-core` or `*-core` artifact from the OpenFrame OSS Library (for example `openframe-api` depends on `com.openframe.oss:openframe-api-service-core` and `com.openframe.oss:openframe-data-redis`; `openframe-client` depends on `com.openframe.oss:openframe-client-core`). These are resolved from Maven, not built locally — see [OpenFrame API Applications](../../reference/architecture/openframe-api-applications/openframe-api-applications.md) and the per-module architecture pages under `docs/reference/architecture/` for what each one provides.

Every service's `application.yml` (for example `openframe/services/openframe-api/src/main/resources/application.yml`) imports configuration from a Spring Cloud Config Server at:

```yaml
spring:
  config:
    import: "optional:configserver:${SPRING_CONFIG_URL:http://openframe-config.microservices.svc.cluster.local:8888}"
```

The `optional:` prefix means a service still starts if the config server is unreachable, falling back to local defaults and the shared config under `configs/base/`.

## Building The Rust Client

```bash
cd clients/openframe-client
cargo build
```

The crate depends on `openframe-agent-lib`, fetched directly from the `flamingo-stack/openframe-oss-lib` Git repository at tag `v0.0.5` (see `clients/openframe-client/Cargo.toml`). A release build requires the `OPENFRAME_VERSION` build-time variable, consumed by the library's build script:

```bash
OPENFRAME_VERSION=0.0.0-dev cargo build --release
```

Run the unit tests:

```bash
cargo test
```

Run Clippy for linting:

```bash
cargo clippy
```

## IDE Recommendations And Setup

This repository ships a `.vscode` folder with launch configurations, tasks, and editor settings, which strongly implies **Visual Studio Code** as the primary supported editor. The configuration simultaneously supports Java, Rust, and Node.js debugging in one workspace.

### Visual Studio Code

Open the repository root in VS Code. The committed configuration at `.vscode/settings.json` sets:

- `files.eol: "\n"` and 2-space indentation defaults.
- `rust-analyzer.checkOnSave.command: "clippy"` — on-save checks run Clippy instead of plain `cargo check`.
- `rust-analyzer.cargo.allFeatures: true` and `rust-analyzer.cargo.features: "all"` — rust-analyzer builds with all Cargo features enabled.
- Format-on-save for Rust files with 4-space indentation, using `rust-lang.rust-analyzer` as the default formatter.
- Java settings: `java.debug.settings.hotCodeReplace: "auto"`, `java.configuration.updateBuildConfiguration: "automatic"`, `java.autobuild.enabled: true`, and `java.compile.nullAnalysis.mode: "automatic"`.
- A YAML schema mapping for `**/*.yml` files to the Argo Workflows JSON schema, useful when editing manifests under `manifests/`.

### Recommended Extensions

Based on the languages and tooling this workspace exercises, install:

| Extension | Purpose |
| --- | --- |
| Extension Pack for Java (includes Language Support for Java by Red Hat, Debugger for Java, Maven for Java) | Backs the `java.*` settings and the `java` launch configurations in `.vscode/launch.json` |
| rust-analyzer | Backs every `rust-analyzer.*` setting; provides inline hints, Clippy-on-save, and code lenses |
| CodeLLDB | Provides the `lldb` debug adapter type used by every Rust launch configuration in `.vscode/launch.json` |
| YAML (Red Hat) | Consumes the `yaml.schemas` mapping in `.vscode/settings.json` for Argo/Helm/CI YAML |
| An npm/JavaScript/TypeScript extension bundle | Supports the Node-based frontend launch configurations in `.vscode/launch.json` |

### Debug Configurations

`.vscode/launch.json` defines ready-to-use debug targets:

- **OpenFrame Client Debug / Debug (Service Mode) / Release** — launch the compiled Rust binary at `${workspaceFolder}/client/target/debug/openframe` (or `release/openframe`), running `run-as-service` or `run`, with environment variables `RUST_LOG`, `RUST_BACKTRACE`, `OPENFRAME_DEV_MODE`, and `OPENFRAME_LOG_DIR` pre-set.
- **OpenFrame Client Tests** — runs the compiled test binary `${workspaceFolder}/client/target/debug/openframe-test` after the `rust-test` task.
- **Management / API / Client / Config Server / Stream / Gateway Application** — Java launch configurations that set `mainClass` (e.g. `com.openframe.management.ManagementApplication`, `com.openframe.api.ApiApplication`) and `SPRING_PROFILES_ACTIVE=k8s`, each scoped to its service's working directory under `openframe/services/<service>`.
- **OpenFrame Frontend with Local K8s Cluster / Dev / Stage / Prod Configuration** — Node launch configurations that run `npm run dev` in `${workspaceFolder}/openframe/services/openframe-frontend`, each setting a different combination of `NEXT_PUBLIC_*` variables.

> Note: the launch configurations reference a `client/` directory (e.g. `${workspaceFolder}/client/target/debug/openframe`) distinct from this repository's `clients/openframe-client` source path. Confirm your local working-copy layout matches the configuration before debugging, and adjust `cwd`/`program` paths if they differ.

### Tasks

`.vscode/tasks.json` defines the supporting build/test tasks used by the debug configurations above:

- `rust-build` / `rust-build-release` — `cargo build` / `cargo build --release` in the `client` working directory (the default build task).
- `rust-test` — `cargo test` (the default test task).
- `rust-watch` — `cargo watch -x run`, with a background problem matcher that parses `rustc` warnings and errors.
- `rust-check` — `cargo check`.
- `rust-clippy` — `cargo clippy`.
- `start-vue` — runs `npm run dev` for `openframe/services/openframe-ui` with a block of `VITE_*` environment variables (API, gateway, client credentials, Grafana URL).
- `deploy-client` — runs `./deploy.sh` from `${workspaceFolder}/client/scripts`.
- `kill-port-4000` / `frontend-with-port-cleanup` — cross-platform port cleanup chained before starting the frontend dev server, so a stale process on port 4000 does not block the next run.

Use the VS Code command palette ("Tasks: Run Task" / "Run and Debug") to invoke these rather than retyping the underlying commands.

## Environment Variables For Development

Development environment variables fall into three groups: Rust client runtime variables, frontend/Next.js variables used by the debug launch configurations, and shared Spring configuration properties resolved from `configs/base/application.yml` and service-specific YAML files.

### Rust Client Variables

Set by the `.vscode/launch.json` debug configurations for the OpenFrame client:

| Variable | Example Value | Purpose |
| --- | --- | --- |
| `RUST_LOG` | `debug` (debug configs), `info` (release config) | Controls Rust log verbosity |
| `RUST_BACKTRACE` | `1` | Enables backtraces on panic |
| `OPENFRAME_DEV_MODE` | `true` | Flags the client as running in local development |
| `OPENFRAME_LOG_DIR` | `${workspaceFolder}/client/logs` | Directory the client writes logs to |

### Frontend (Next.js) Variables

Set by the frontend debug launch configurations for `openframe/services/openframe-frontend`:

| Variable | Purpose |
| --- | --- |
| `NODE_ENV` | Standard Node environment flag (`development` in the local K8s configuration) |
| `PORT` | Port the dev server listens on (`4000`) |
| `NEXT_PUBLIC_API_URL` | Base API URL the frontend calls |
| `NEXT_PUBLIC_GRAPHQL_ENDPOINT` | GraphQL endpoint URL |
| `NEXT_PUBLIC_WS_ENDPOINT` | WebSocket endpoint URL |
| `NEXT_PUBLIC_APP_TYPE` | Application type flag (`openframe`) |
| `NEXT_PUBLIC_CLIENT_ID` / `NEXT_PUBLIC_CLIENT_SECRET` | OAuth client credentials used by the frontend against the gateway |
| `NEXT_PUBLIC_ENABLE_DEV_TICKET_OBSERVER` | Enables a development-only ticket observer feature |
| `NEXT_PUBLIC_AUTH_CHECK_INTERVAL` | Milliseconds between auth checks |
| `NEXT_PUBLIC_APP_MODE` | Deployment mode flag (`saas-tenant`) |
| `NEXT_PUBLIC_TENANT_HOST_URL` / `NEXT_PUBLIC_SHARED_HOST_URL` | Tenant-specific and shared host URLs, varying per dev/stage/prod launch configuration |
| `NEXT_PUBLIC_FEATURE_ORG_IMAGES` | Feature flag for organization images |

The Vite-based `openframe-ui` task (`start-vue` in `.vscode/tasks.json`) uses a parallel but distinct set: `PORT`, `VITE_API_URL`, `VITE_GATEWAY_URL`, `VITE_CLIENT_ID`, `VITE_CLIENT_SECRET`, and `VITE_GRAFANA_URL`.

### Shared Spring Configuration Properties

`configs/base/application.yml` is the common configuration imported across Java services. Key properties resolved as environment-overridable Spring placeholders include:

| Property | Default / Example | Purpose |
| --- | --- | --- |
| `REDIS_CLUSTER_NODES` | `redis-cluster-0.redis-cluster-headless.datasources.svc.cluster.local:6379,...` | Redis cluster node list |
| `ENCRYPTION_PASSWORD` / `ENCRYPTION_SALT` | Set in `configs/base/application.yml` | Used for `security.encryption` settings — override per environment rather than relying on the committed default |
| `SPRING_CONFIG_URL` | `http://openframe-config.platform.svc.cluster.local:8888` (and `http://openframe-config.microservices.svc.cluster.local:8888` in per-service `application.yml` files) | Points services at the Config Server for logging and shared configuration |
| `RELEASE_VERSION` | Used in `management.endpoints.web.base-path: /management/${RELEASE_VERSION:v1}` | Versions the management/actuator base path |
| `OPENFRAME_CLUSTER_ID` | `cluster-id` | Distinguishes tenant clusters sharing infrastructure |

Per-service configuration files under `configs/base/` (`openframe-api.yml`, `openframe-client.yml`, `openframe-external-api.yml`, `openframe-management.yml`, `openframe-stream.yml`, `openframe-gateway.yml`) add service-specific Kafka and NATS bootstrap properties such as `spring.oss-tenant.kafka.bootstrap-servers` and `nats.spring.server`.

> Do not commit real secrets for `ENCRYPTION_PASSWORD`, `ENCRYPTION_SALT`, OAuth client secrets, or datastore credentials. Refer to your environment configuration (local `.env` files, Kubernetes secrets, or your team's secret manager) for real values — none are reproduced here beyond what is already present in the repository's own base configuration.

### Test Profile Variables

The API service's test resources (`openframe/services/openframe-api/src/test/resources/application-test.yml`) disable several auto-configurations and infrastructure dependencies for fast, isolated tests:

```yaml
spring:
  cloud:
    config:
      enabled: false
  data:
    redis:
      enabled: false
    cassandra:
      enabled: false
  kafka:
    enabled: false
pinot:
  enabled: false
jwt:
  secret: test-secret-key
  expiration: 3600000
```

This profile is activated automatically by the test harness (see `openframe/services/openframe-api/src/test/java/com/openframe/api/config/TestConfig.java`, which mocks `MongoTemplate`, `UserRepository`, `RedisTemplate`, `KafkaTemplate`, `CassandraTemplate`, and the Pinot `Connection` bean). You generally do not need to set these variables yourself when running `mvn test`.

## Running Supporting Infrastructure

The services expect MongoDB, Redis Cluster, Cassandra, Kafka, NATS, and Pinot to be reachable, as declared in `configs/base/application.yml` and the per-service config files. These are provisioned through the Helm charts under `manifests/datasources/` (`cassandra`, `debezium-connect`, `kafka`, `mongodb`, `mongodb-meshcentral`, `mysql-fleetmdm`, `nats`, `pinot`, `redis-cluster`, `zookeeper`) and the Argo CD application definitions in `manifests/apps/values.yaml`.

The `manifests/platform/dev-tools` chart specifically targets local development: it packages `kafka-ui` (for inspecting Kafka topics) and `telepresence-oss` (for intercepting cluster traffic from your local machine). Use `kafbat/kafka-ui` through this chart rather than running a separate Kafka UI tool.

For the full infrastructure bring-up sequence and deployment-oriented workflow, see [Local Development](./local-development.md).

## IDE-Independent Verification

Whichever editor you use, confirm your setup with these checks before writing code:

```bash
# Java: compile every module
mvn -q -DskipTests clean install

# Rust: compile and lint the client
cd clients/openframe-client
cargo check
cargo clippy
cd ../..

# Helm: lint manifests you plan to touch
helm lint manifests/datasources/kafka
```

## Next Topics

Once your tooling is in place, continue with environment bring-up and the day-to-day workflow in [Local Development](./local-development.md), review the system design in [Architecture](../architecture/README.md), check [Security](../security/README.md) practices before touching authentication or secrets code, and read [Testing](../testing/README.md) and [Contributing Guidelines](../contributing/guidelines.md) before opening a pull request. For questions or help, the project coordinates through the OpenMSP Slack community rather than GitHub Issues or Discussions.

[![Getting Started with OpenFrame - Organization Setup Basics](https://img.youtube.com/vi/-_56_qYvMWk/maxresdefault.jpg)](https://www.youtube.com/watch?v=-_56_qYvMWk)
