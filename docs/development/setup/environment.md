
# Development Environment Setup

This guide sets up a local workstation for developing the OpenFrame OSS Tenant repository ([flamingo-stack/openframe-oss-tenant](https://github.com/flamingo-stack/openframe-oss-tenant)): the Spring Boot services under `openframe/services`, the Rust client under `clients/openframe-client`, and the Helm/Argo CD manifests under `manifests/`. It covers the recommended IDE, required tools, development environment variables, and editor extensions used by this repository's own `.vscode` configuration.

> For prerequisites (accounts, cluster access, CLI installs) and the first run of the stack, see [Prerequisites](../../getting-started/prerequisites.md) and [Quick Start](../../getting-started/quick-start.md). This document focuses on configuring an editor and toolchain for day-to-day code changes; day-to-day workflows (running services, port-forwarding, hot reload) belong in [Local Development](./local-development.md).

## Repository Shape

OpenFrame OSS Tenant is a polyglot service repository (bash, java, rust). Before configuring an IDE, it helps to know what you will be opening:

```text
openframe-oss-tenant/
├── configs/base/                # Shared and per-service Spring configuration (application.yml, openframe-*.yml)
├── manifests/                   # Argo CD applications and Helm charts (apps, datasources, platform, tenant)
├── openframe/services/          # Maven multi-module Spring Boot services
│   ├── openframe-api
│   ├── openframe-authorization-server
│   ├── openframe-client
│   ├── openframe-config
│   ├── openframe-external-api
│   ├── openframe-gateway
│   ├── openframe-management
│   ├── openframe-stream
│   └── openframe-test
├── clients/openframe-client/    # Rust agent binary (Cargo.toml, src/main.rs)
├── pom.xml                      # Maven parent POM (Spring Boot 4.1.1, Java 25)
└── .vscode/                     # Shared launch, task, and settings configuration
```

The Java side is a single Maven reactor rooted at `pom.xml`, with each service as a module (see the `<modules>` list in `pom.xml`). The Rust side is the thin `openframe-client` binary in `clients/openframe-client`, whose actual logic lives in the external `openframe-agent-lib` crate pinned in `clients/openframe-client/Cargo.toml`.

## Required Development Tools

| Tool | Why it's needed | Where it's used |
|---|---|---|
| JDK 25 | Compiles and runs every Spring Boot service | `pom.xml` sets `<java.version>25</java.version>` |
| Apache Maven (or the Maven wrapper your IDE provides) | Builds the multi-module reactor | `pom.xml`, each service's `pom.xml` |
| Rust toolchain (`cargo`, `rustc`) | Builds the `openframe-client` binary | `clients/openframe-client/Cargo.toml` |
| `rust-analyzer` component / `clippy` | Linting and formatting the Rust client | `.vscode/settings.json` (`rust-analyzer.checkOnSave.command: clippy`) |
| `lldb` (via the CodeLLDB or equivalent debugger) | Debugging the Rust client binary | `.vscode/launch.json` uses `"type": "lldb"` configurations |
| Node.js and npm | Running the Vue-based `openframe-ui` dev server referenced by VS Code tasks | `.vscode/tasks.json` (`start-vue` task) |
| Git | Source control, and required by Spring Cloud Config's Git-backed configuration model | repository root |
| Docker / a container runtime | Building and running service images referenced by the delivery chain (`ghcr.io/flamingo-stack/openframe-oss-tenant/...`) | `.github/workflows/release.yml` |
| kubectl and a Kubernetes context | Deploying and inspecting the Argo CD applications under `manifests/` | `manifests/apps/values.yaml` |

> The [OpenFrame CLI](https://github.com/flamingo-stack/openframe-cli) is an external tool maintained in its own repository. If your workflow relies on it for bootstrapping a local cluster or tenant, install it from that repository's own [installation instructions](https://github.com/flamingo-stack/openframe-cli#installation) — it is not part of this repository.

Because this repository builds services with Spring Boot `4.1.1` and Spring Cloud `2025.1.3` (see the `<properties>` block in `pom.xml`), use a JDK that both Spring Boot 4.1 and your IDE's annotation-processing pipeline support. The parent POM also notes that JDK 23 and newer no longer auto-discovers annotation processors on the classpath, so Lombok and the Spring Boot configuration-processor are listed explicitly under `maven-compiler-plugin` in `pom.xml`. If you configure your IDE's own annotation-processing settings (rather than delegating fully to Maven), mirror that same explicit processor list or Lombok-generated code (getters, builders, `@Slf4j` loggers) will not resolve.

## IDE Recommendations and Setup

This repository ships a `.vscode/` directory with `settings.json`, `launch.json`, and `tasks.json`, which makes **Visual Studio Code** the best-supported editor for contributors working across both the Java and Rust codebases in one workspace. You are not required to use VS Code, but if you do, opening the repository root picks up this shared configuration automatically.

### Visual Studio Code

Open the repository root as a single workspace folder so the `.vscode` configuration applies:

```bash
git clone https://github.com/flamingo-stack/openframe-oss-tenant.git
cd openframe-oss-tenant
code .
```

`.vscode/settings.json` sets workspace-wide conventions and language-specific behavior:

```json
{
    "files.eol": "\n",
    "editor.tabSize": 2,
    "editor.insertSpaces": true,
    "java.debug.settings.hotCodeReplace": "auto",
    "java.configuration.updateBuildConfiguration": "automatic",
    "java.autobuild.enabled": true,
    "rust-analyzer.checkOnSave.command": "clippy",
    "rust-analyzer.cargo.allFeatures": true
}
```

Key behaviors this enables:

- **Line endings** are forced to `\n` (`files.eol`) — avoid introducing CRLF line endings on Windows.
- **Java** builds are kept in sync automatically (`java.configuration.updateBuildConfiguration: automatic`, `java.autobuild.enabled: true`), and hot code replace is attempted automatically during debugging.
- **Rust** files are checked with `clippy` on save, with all Cargo features enabled during analysis (`rust-analyzer.cargo.allFeatures`), and format-on-save is enabled specifically for Rust files with a 4-space tab size.
- **YAML schema validation** is configured for Argo Workflows-style manifests (`**/*.yml`) and a `toc.yml` schema, which is useful when editing files under `manifests/` and `configs/base/`.

### Debug Configurations (`launch.json`)

`.vscode/launch.json` defines ready-to-use debug targets for both the Rust client and the Java services, plus the frontend dev server. You do not need to hand-write `launch.json` entries; select one from VS Code's Run and Debug panel:

| Configuration | Target | Notes |
|---|---|---|
| `OpenFrame Client Debug` | `client/target/debug/openframe` built via the `rust-build` task | Runs `run-as-service`, sets `RUST_LOG=debug` and `OPENFRAME_DEV_MODE=true` |
| `OpenFrame Client Debug (Service Mode)` | same binary | Identical to the above debug configuration |
| `OpenFrame Client Release` | `client/target/release/openframe` built via `rust-build-release` | Runs `run`, sets `RUST_LOG=info` |
| `OpenFrame Client Tests` | `client/target/debug/openframe-test` built via `rust-test` | Runs the Rust test binary with `RUST_LOG=debug` |
| `Management Application` | `com.openframe.management.ManagementApplication` | Sets `SPRING_PROFILES_ACTIVE=k8s` |
| `API Application` | `com.openframe.api.ApiApplication` | Sets `SPRING_PROFILES_ACTIVE=k8s` |
| `Client Application` | `com.openframe.client.ClientApplication` | Sets `SPRING_PROFILES_ACTIVE=k8s` |
| `Config Server Application` | `com.openframe.config.ConfigServerApplication` | Sets `SPRING_PROFILES_ACTIVE=k8s` |
| `Stream Application` | `com.openframe.stream.StreamApplication` | Sets `SPRING_PROFILES_ACTIVE=k8s` |
| `Gateway Application` | `com.openframe.gateway.GatewayApplication` | Sets `SPRING_PROFILES_ACTIVE=k8s` |
| `OpenFrame Frontend with Local K8s Cluster` | `npm run dev` in `openframe/services/openframe-frontend` | Sets `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_GRAPHQL_ENDPOINT`, `NEXT_PUBLIC_WS_ENDPOINT` against `https://localhost` |
| `OpenFrame Frontend with Dev/Stage/Prod Configuration` | same frontend dev server | Point at `openframe.build`, `openframe.miami`, or `openframe.ai` hosts respectively |

> Each Java debug configuration sets `cwd` to its own module under `openframe/services/<service>` and `projectName` to the module's artifact ID (for example `openframe-management`), matching the module layout declared in `pom.xml`.

### Build and Test Tasks (`tasks.json`)

`.vscode/tasks.json` wires the Rust toolchain and the Vue dev server into VS Code's task runner, with the Rust build task set as the default build task:

| Task | Command | Working directory |
|---|---|---|
| `rust-build` (default build) | `cargo build` | `client` |
| `rust-build-release` | `cargo build --release` | `client` |
| `rust-test` (default test) | `cargo test` | `client` |
| `rust-watch` | `cargo watch -x run` | `client` (background task, Rust problem matcher) |
| `rust-check` | `cargo check` | `client` |
| `rust-clippy` | `cargo clippy` | `client` |
| `deploy-client` | `./deploy.sh` | `client/scripts` |
| `start-vue` | `npm run dev` | `openframe/services/openframe-ui`, with `PORT=5177` and a set of `VITE_*` variables |
| `kill-port-4000` | Frees port 4000 before starting the frontend (platform-specific commands for macOS/Linux/Windows) | repository root |
| `frontend-with-port-cleanup` | Runs `kill-port-4000` before starting the frontend | repository root |

`rust-watch` requires `cargo-watch` (installed separately via `cargo install cargo-watch`) if you want continuous rebuild-on-save for the Rust client.

### IntelliJ IDEA / Other Java IDEs

If you prefer a Java-focused IDE instead of VS Code, import `pom.xml` at the repository root as a Maven project; the IDE should discover all nine service modules declared under `<modules>`. Enable annotation processing for Lombok, matching the explicit processor list configured in `pom.xml`'s `maven-compiler-plugin` section, so that Lombok-generated accessors and the Spring Boot configuration-processor's metadata both work inside the IDE. Set the project SDK to JDK 25 to match `<java.version>`.

## Editor Extensions and Plugins

The following extensions correspond directly to settings present in `.vscode/settings.json` and `.vscode/launch.json`:

| Extension area | Purpose | Evidence in this repository |
|---|---|---|
| Java language support (Language Support for Java, Debugger for Java) | Powers `java.debug.*` and `java.configuration.*` settings, and the five `"type": "java"` launch configurations | `.vscode/settings.json`, `.vscode/launch.json` |
| rust-analyzer | Provides the `rust-analyzer.*` settings: clippy-on-save, inlay hints, procedural macro support, code lenses, and all-features Cargo analysis | `.vscode/settings.json` |
| CodeLLDB (or another `lldb`-type debug adapter) | Required by every Rust `"type": "lldb"` launch configuration (`OpenFrame Client Debug`, `OpenFrame Client Debug (Service Mode)`, `OpenFrame Client Release`, `OpenFrame Client Tests`) | `.vscode/launch.json` |
| Node.js debugger (`"type": "node"`) | Backs the four frontend launch configurations that run `npm run dev` via `runtimeExecutable` | `.vscode/launch.json` |
| YAML language support | Applies the two `yaml.schemas` entries for `**/*.yml` (Argo Workflows schema) and `toc.yml` | `.vscode/settings.json` |

Rust-specific editor behavior worth knowing before you start editing `clients/openframe-client`:

- `editor.formatOnSave` is enabled specifically for Rust files, using `rust-lang.rust-analyzer` as the default formatter.
- `rust-analyzer.checkOnSave.command` is set to `clippy`, so on-save diagnostics come from Clippy rather than the plain compiler check.
- `rust-analyzer.cargo.features: all` and `rust-analyzer.cargo.allFeatures: true` mean rust-analyzer resolves the crate with every Cargo feature active, which matters because `clients/openframe-client/Cargo.toml` pulls `openframe-agent-lib` from the external `openframe-oss-lib` Git repository at tag `v0.0.5`. A full `cargo build` the first time you open the project will take longer while that dependency is fetched and compiled.

## Environment Variables for Development

Environment variables in this repository fall into three layers: Spring configuration import URLs, service-to-service datasource hosts, and debug-time overrides used by `.vscode/launch.json`. The authoritative list of variables actually referenced by this repository's committed files is below; do not invent values beyond what is shown.

### Spring Config Import (every Java service)

Each service's `src/main/resources/application.yml` imports its configuration from the `openframe-config` service, defaulting to the in-cluster service address unless overridden:

```yaml
spring:
  application:
    name: openframe-api
  config:
    import: "optional:configserver:${SPRING_CONFIG_URL:http://openframe-config.microservices.svc.cluster.local:8888}"
```

This pattern appears identically (with the service's own `spring.application.name`) in `openframe/services/openframe-api/src/main/resources/application.yml`, `openframe/services/openframe-authorization-server/src/main/resources/application.yml`, and `openframe/services/openframe-client/src/main/resources/application.yml`. When running a service outside the cluster, set:

```bash
export SPRING_CONFIG_URL=http://localhost:8888
```

so the service fetches configuration from a locally forwarded or locally run `openframe-config` instance instead of the in-cluster DNS name.

### Shared Datasource and Security Variables (`configs/base/application.yml`)

The shared base configuration consumed by every service resolves several values from environment variables, each with an in-cluster default:

| Variable | Default (from `configs/base/application.yml`) | Purpose |
|---|---|---|
| `REDIS_CLUSTER_NODES` | `redis-cluster-0.redis-cluster-headless.datasources.svc.cluster.local:6379,redis-cluster-1...,redis-cluster-2...` | Redis Cluster node list for `spring.data.redis.cluster.nodes` |
| `ENCRYPTION_PASSWORD` | `kdCJxik7VWRlG5L8jKHBeJQK5unssi7u1uHOd01b75ilr8n` | Password used by `security.encryption.password` |
| `ENCRYPTION_SALT` | `74f62c51327175b05abe1ad78030565c` | Salt used by `security.encryption.salt` |
| `RELEASE_VERSION` | `v1` | Appended to the Actuator management base path (`management.endpoints.web.base-path`) |
| `SPRING_CONFIG_URL` | `http://openframe-config.platform.svc.cluster.local:8888` | Base URL used to fetch the shared Logback configuration (`logging.config`) |
| `OPENFRAME_CLUSTER_ID` | `cluster-id` | Tags events and locks with a cluster identifier (`openframe.cluster-id`) |

> The defaults baked into `ENCRYPTION_PASSWORD` and `ENCRYPTION_SALT` are shared, non-secret placeholders checked into `configs/base/application.yml` for local/dev convenience. Treat any production equivalents as values you must override through your own environment configuration, never by editing this file in place.

The MongoDB connection string is defined once as a YAML anchor (`&mongo-uri`) in the same file and reused by both the Spring Boot 3-style and Spring Boot 4-style Mongo configuration keys, pointed at `mongodb-0.mongodb.datasources.svc.cluster.local:27017`. Cassandra, Pinot controller/broker, and the Debezium connector URL are likewise hardcoded to their in-cluster service DNS names (`cassandra.datasources.svc.cluster.local`, `pinot-controller.datasources.svc.cluster.local`, `pinot-broker.datasources.svc.cluster.local`, `debezium-connect.datasources:8083`) rather than being environment-variable driven — if you need to reach these from outside the cluster, use port-forwarding or a tool like the `telepresence-oss` chart referenced under `manifests/platform/dev-tools` rather than editing these hostnames.

### Rust Client Debug Variables (`.vscode/launch.json`)

The Rust client's debug configurations set these variables directly in `env`:

```json
"env": {
    "RUST_LOG": "debug",
    "RUST_BACKTRACE": "1",
    "OPENFRAME_DEV_MODE": "true",
    "OPENFRAME_LOG_DIR": "${workspaceFolder}/client/logs"
}
```

- `RUST_LOG` controls log verbosity (`debug` for debug builds, `info` for the release configuration).
- `RUST_BACKTRACE=1` enables Rust backtraces on panic for debug and test runs.
- `OPENFRAME_DEV_MODE=true` signals development-mode behavior to the client binary.
- `OPENFRAME_LOG_DIR` points the client at a workspace-relative log directory instead of a system path.

The `openframe-client` binary requires `OPENFRAME_VERSION` at **build time** (not just runtime), consumed by the upstream `openframe-agent-lib` crate's build script, as documented directly in `clients/openframe-client/src/main.rs`:

```bash
OPENFRAME_VERSION=0.0.0-dev cargo build --release
```

Use a placeholder value such as `0.0.0-dev` for local builds; this is not a secret.

### Frontend Debug Variables (`.vscode/launch.json`)

The four frontend launch configurations set `NODE_ENV`, `PORT`, and a family of `NEXT_PUBLIC_*` variables depending on which backend you are pointing at:

```json
"env": {
    "NODE_ENV": "development",
    "PORT": "4000",
    "NEXT_PUBLIC_API_URL": "https://localhost/api",
    "NEXT_PUBLIC_GRAPHQL_ENDPOINT": "https://localhost/api/graphql",
    "NEXT_PUBLIC_WS_ENDPOINT": "wss://localhost/api/ws",
    "NEXT_PUBLIC_APP_TYPE": "openframe",
    "NEXT_PUBLIC_CLIENT_ID": "openframe_web_dashboard",
    "NEXT_PUBLIC_CLIENT_SECRET": "prod_secret"
}
```

The dev/stage/prod variants instead set `NEXT_PUBLIC_ENABLE_DEV_TICKET_OBSERVER`, `NEXT_PUBLIC_AUTH_CHECK_INTERVAL`, `NEXT_PUBLIC_APP_MODE=saas-tenant`, `NEXT_PUBLIC_TENANT_HOST_URL`, `NEXT_PUBLIC_SHARED_HOST_URL`, and `NEXT_PUBLIC_FEATURE_ORG_IMAGES`, pointed respectively at `michael.openframe.build` / `openframe.build`, `test.openframe.miami` / `openframe.miami`, and `test.openframe.ai` / `openframe.ai`. Pick the launch configuration matching the backend environment you intend to exercise.

### Vue UI Task Variables (`.vscode/tasks.json`)

The `start-vue` task (for `openframe/services/openframe-ui`) sets a separate set of `VITE_*` variables pointed at in-cluster-style service hostnames rather than `localhost`:

```json
"env": {
    "PORT": "5177",
    "VITE_API_URL": "http://openframe-api.microservices:8090",
    "VITE_GATEWAY_URL": "http://openframe-gateway.microservices:8100",
    "VITE_CLIENT_ID": "openframe_web_dashboard",
    "VITE_CLIENT_SECRET": "prod_secret",
    "VITE_GRAFANA_URL": "https://localhost:3000"
}
```

### Test Profile Variables (`openframe-api`)

The API service's test resource file disables several autoconfigurations and infrastructure integrations so unit and slice tests do not require live Mongo, Redis, Cassandra, Kafka, or Pinot connections:

```yaml
spring:
  autoconfigure:
    exclude:
      - org.springframework.boot.mongodb.autoconfigure.MongoAutoConfiguration
      - org.springframework.boot.data.mongodb.autoconfigure.DataMongoAutoConfiguration
      - org.springframework.boot.data.mongodb.autoconfigure.DataMongoRepositoriesAutoConfiguration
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

This file, `openframe/services/openframe-api/src/test/resources/application-test.yml`, is the reference for what a minimal, infrastructure-free test profile looks like if you add tests to other services in this reactor. `openframe/services/openframe-api/src/test/java/com/openframe/api/config/TestConfig.java` complements this by registering `@Primary` Mockito mocks for `MongoTemplate`, `UserRepository`, `RedisTemplate`, `KafkaTemplate`, `CassandraTemplate`, and the Pinot `Connection`, plus a real `BCryptPasswordEncoder` bean, so Spring context tests do not need any of that infrastructure running locally.

## Verifying Your Setup

After installing the tools above and opening the repository in VS Code:

1. Confirm JDK 25 is active: run `mvn -v` (or your IDE's equivalent) from the repository root and check the reported Java version.
2. Run the default Maven build for the reactor from the repository root to confirm every module in `pom.xml`'s `<modules>` list compiles.
3. Run the `rust-build` task (or `cargo build` inside `client`) to confirm the Rust toolchain can fetch and compile `openframe-agent-lib` from the external `openframe-oss-lib` Git dependency.
4. Launch one of the Java debug configurations (for example `API Application`) and confirm it starts with `SPRING_PROFILES_ACTIVE=k8s` without errors about a missing `SPRING_CONFIG_URL` target, adjusting that variable if you are not running against the in-cluster config server.
5. If you plan to work on the frontend or Vue UI, run the matching VS Code task (`frontend-with-port-cleanup` or `start-vue`) and confirm the dev server starts on the expected port (`4000` for the Next.js frontend, `5177` for the Vue UI).

Once your editor, toolchain, and environment variables are in place, continue to [Local Development](./local-development.md) for day-to-day run and debug workflows, or to [Architecture](../architecture/README.md) for how these services fit together.
