## Local Development

This guide covers cloning OpenFrame OSS Tenant, building its Java services and Rust client, running services locally, enabling hot reload where supported, and configuring debuggers in VS Code. For an overview of how these services fit together, see [the ecosystem reference](../../reference/architecture/README.md) and [the ecosystem diagram](../../reference/architecture/ecosystem.md). For prerequisites (JDK, Rust toolchain, etc.), see [Prerequisites](../../getting-started/prerequisites.md).

> **Scope note:** OpenFrame OSS Tenant is a polyglot monorepo: Java/Maven services under `openframe/services`, a Rust client under `clients/openframe-client`, and Kubernetes/Helm manifests under `manifests`. There is no Node.js frontend in this repository's manifests — the frontend image referenced by deployment manifests (`openframe-oss-frontend`) is built from a separate repository. This document only covers what is verifiably part of **this** repository.

### Repository Role

OpenFrame OSS Tenant is a **service** repository (bash, java, rust) that publishes the tenant's Maven service artifacts (`openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`, `openframe-test`) plus the `openframe_client` Rust crate. It consumes the OpenFrame OSS Library (`flamingo-stack/openframe-oss-lib`) at a pinned version for nearly every shared capability — persistence, security, gateway routing, client runtime, and more. No downstream repository consumer is currently recorded against this repository, though coverage is partial, so that is not proof nothing depends on it.

## Clone And Setup

### Clone The Repository

```bash
git clone https://github.com/flamingo-stack/openframe-oss-tenant.git
cd openframe-oss-tenant
```

### Repository Layout Relevant To Local Development

| Path | Contents |
|---|---|
| `pom.xml` | Root Maven reactor, Java `25`, Spring Boot `4.1.1`, Spring Cloud `2025.1.3` |
| `openframe/services/*` | Nine Spring Boot service modules (API, authorization server, client, config, external API, gateway, management, stream, test) |
| `clients/openframe-client` | Rust agent binary (`Cargo.toml`, `Makefile`, `src/main.rs`) |
| `configs/base/*.yml` | Shared and per-service runtime configuration (MongoDB, Redis, Cassandra, Pinot, Kafka, NATS endpoints) |
| `manifests/*` | Helm charts and Argo CD application definitions for datasources, platform, and tenant services |
| `.vscode/launch.json`, `.vscode/tasks.json`, `.vscode/settings.json` | Pre-built VS Code debug configurations and build/watch tasks |

### Java Toolchain Setup

The root `pom.xml` pins `<java.version>25</java.version>` and inherits from `spring-boot-starter-parent` `4.1.1`. Each service module (`openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, and the gateway/management/stream modules) is a child module declared under `<modules>` in the root POM, with its own `pom.xml` under `openframe/services/<service-name>/`.

Install dependencies and compile the whole reactor from the repository root:

```bash
mvn clean install -DskipTests
```

To build and iterate on a single service without rebuilding every module, use Maven's reactor-aware flags (as used by this repository's Dockerfiles, for example `openframe/services/openframe-api/Dockerfile`):

```bash
mvn clean package -pl openframe/services/openframe-api -am -DskipTests
```

Replace `openframe-api` with `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, or `openframe-stream` as needed. The `-am` flag also builds the modules each service depends on within the reactor.

> **Working against a local OpenFrame OSS Library checkout:** if you are changing shared library code in `openframe-oss-lib` and need the tenant services to pick it up without publishing a new snapshot, install the library locally as `999-SNAPSHOT` and point the tenant's `<openframe.libs.version>` property at that same coordinate, then compile the target service against it (for example `mvn -pl openframe/services/openframe-api -am compile -DskipTests`). Do not bump the `openframe.libs.version` property to a published snapshot or rewrite dependency coordinates as part of this workflow — the local-install handshake is the supported pattern enforced by this repository's active code rules.

### Rust Client Setup

The Rust OpenFrame client lives at `clients/openframe-client` and is a thin binary over the `openframe-agent-lib` crate, pulled from `openframe-oss-lib` at tag `v0.0.5` (see `clients/openframe-client/Cargo.toml`). Its `Makefile` wraps the common `cargo` workflows and requires `OPENFRAME_VERSION` to be set, because the build script of `openframe-agent-lib` panics without it:

```bash
cd clients/openframe-client
make build
```

`make build` runs:

```bash
OPENFRAME_VERSION=$(OPENFRAME_VERSION) cargo build --release --locked
```

with `OPENFRAME_VERSION` defaulting to `0.0.0-dev` when not supplied. Other Makefile targets available in `clients/openframe-client/Makefile`:

| Target | Effect |
|---|---|
| `make fmt` | `cargo fmt --all` |
| `make fmt-check` | `cargo fmt --all -- --check` |
| `make clippy` | `cargo clippy --all-targets -- -D warnings` (requires `OPENFRAME_VERSION`) |
| `make lint` | Runs `fmt-check` then `clippy` |
| `make build` | Release build, `--locked` |
| `make test` | Builds, then `cargo test --release --locked` |
| `make clean` | `cargo clean` |

Cross-compilation is supported through the optional `TARGET` variable, for example:

```bash
make build TARGET=x86_64-unknown-linux-musl
```

### Shared Configuration

Common runtime configuration lives in `configs/base/application.yml` and is shared across every Spring Boot service through Spring Cloud Config. It defines the MongoDB URI, Redis cluster nodes, Cassandra contact points, Pinot controller/broker URLs, management/actuator endpoint exposure, and OpenFrame feature flags (tenant isolation, delivery sweep settings, client/tool-agent update flags). Each service also has a focused override file, for example `configs/base/openframe-api.yml`, `configs/base/openframe-client.yml`, `configs/base/openframe-external-api.yml`, `configs/base/openframe-gateway.yml`, `configs/base/openframe-management.yml`, and `configs/base/openframe-stream.yml`, which add service-specific datasource or gateway-route settings.

Each service's own `src/main/resources/application.yml` (for example `openframe/services/openframe-api/src/main/resources/application.yml`) sets `spring.application.name` and imports the central config server:

```yaml
spring:
  config:
    import: "optional:configserver:${SPRING_CONFIG_URL:http://openframe-config.microservices.svc.cluster.local:8888}"
```

When running a service outside the cluster, override `SPRING_CONFIG_URL` to point at a reachable config server, or rely on the `optional:` prefix which lets the service start even when the config server is not reachable, falling back to local defaults.

For infrastructure setup (MongoDB, Redis, Kafka, NATS, Cassandra, Pinot) see [Environment Setup](./environment.md).

## Running Locally

### Running A Single Spring Boot Service

Each service module produces an executable Spring Boot jar through `spring-boot-maven-plugin`. From the service directory, or using `-pl` from the repository root:

```bash
mvn -pl openframe/services/openframe-api -am spring-boot:run
```

Or run the already-built jar directly, matching the entrypoint used in this repository's Dockerfiles (for example `openframe/services/openframe-api/Dockerfile` ends with `ENTRYPOINT ["java", "-jar", "app.jar"]`):

```bash
java -jar openframe/services/openframe-api/target/*.jar
```

The Java entry-point classes for each service are:

| Service | Main class | Source path |
|---|---|---|
| openframe-api | `com.openframe.api.ApiApplication` | `openframe/services/openframe-api/src/main/java/com/openframe/api/ApiApplication.java` |
| openframe-authorization-server | `com.openframe.authz.OpenFrameAuthorizationServerApplication` | `openframe/services/openframe-authorization-server/src/main/java/com/openframe/authz/OpenFrameAuthorizationServerApplication.java` |
| openframe-client | `com.openframe.client.ClientApplication` | `openframe/services/openframe-client/src/main/java/com/openframe/client/ClientApplication.java` |
| openframe-config | `com.openframe.config.ConfigServerApplication` | `openframe/services/openframe-config/src/main/java/com/openframe/config/ConfigServerApplication.java` |
| openframe-external-api | `com.openframe.external.ExternalApiApplication` | `openframe/services/openframe-external-api/src/main/java/com/openframe/external/ExternalApiApplication.java` |
| openframe-gateway | `com.openframe.gateway.GatewayApplication` | `openframe/services/openframe-gateway/src/main/java/com/openframe/gateway/GatewayApplication.java` |
| openframe-management | `com.openframe.management.ManagementApplication` | `openframe/services/openframe-management/src/main/java/com/openframe/management/ManagementApplication.java` |
| openframe-stream | `com.openframe.stream.StreamApplication` | `openframe/services/openframe-stream/src/main/java/com/openframe/stream/StreamApplication.java` |
| openframe-test | `com.openframe.test.TestApplication` | `openframe/services/openframe-test/src/main/java/com/openframe/test/TestApplication.java` |

Each entry point is deliberately thin: it calls `SpringApplication.run` and declares an explicit `@ComponentScan` across tenant and shared packages (for example `com.openframe.api`, `com.openframe.data`, `com.openframe.core`, `com.openframe.notification`, `com.openframe.kafka` for the API service). Business logic, controllers, and persistence come from the OpenFrame OSS Library artifacts pinned in `pom.xml`, so a service that fails to start is often missing configuration or a reachable datasource rather than a code defect in the entry-point class itself.

Set `SPRING_PROFILES_ACTIVE=k8s` (as the bundled `.vscode/launch.json` configurations do) when you want a service to pick up the Kubernetes-oriented profile instead of relying purely on defaults.

### Running The Rust Client Locally

Build and run the release binary directly:

```bash
cd clients/openframe-client
make build
./target/release/openframe-client
```

During development, `cargo build` (debug profile) from `clients/openframe-client` produces a binary at `target/debug/openframe-client`, matching the paths referenced by the VS Code debug configurations described below.

### Running Supporting Infrastructure

The services expect MongoDB, Redis (cluster mode), Cassandra, Kafka, NATS, and Pinot to be reachable, as defined in `configs/base/application.yml` and the per-service override files. In a full deployment these are provisioned by the Helm charts under `manifests/datasources` (`manifests/datasources/mongodb`, `manifests/datasources/redis-cluster`, `manifests/datasources/cassandra`, `manifests/datasources/kafka`, `manifests/datasources/nats`, `manifests/datasources/pinot`, `manifests/datasources/zookeeper`, `manifests/datasources/debezium-connect`) and `manifests/datasources/mongodb-meshcentral`. Initialization and readiness scripts for the MongoDB datasources are in `manifests/datasources/mongodb/scripts/mongo-init.sh`, `manifests/datasources/mongodb/scripts/readiness-command.sh`, and the MeshCentral-specific equivalents under `manifests/datasources/mongodb-meshcentral/scripts/`. See [Environment Setup](./environment.md) for how to stand these up for local work.

### Gateway Routing

The gateway (`com.openframe.gateway.GatewayApplication`, scanning `com.openframe.gateway`, `com.openframe.core`, `com.openframe.data`, and `com.openframe.security`) is the single HTTP/WebSocket entry point when running the full stack. Its routes, defined in `configs/base/openframe-gateway.yml`, are:

| Route id | Path | Destination |
|---|---|---|
| `sas` | `/sas/**` | `openframe-authorization-server` |
| `swagger-api-docs` | `/api-docs/**` | `openframe-external-api` |
| `openframe-api` | `/api/**` | `openframe-api` |
| `openframe-client` | `/clients/**` | `openframe-client` |
| `openframe-ui-spa` | `/**` | frontend (served from a separate repository's image) |

When developing a single backend service directly (bypassing the gateway), call it on its own local port instead of going through these gateway prefixes.

```mermaid
flowchart LR
    Dev["Developer Machine"] --> Gateway["OpenFrame Gateway (local)"]
    Gateway --> Auth["Authorization Server"]
    Gateway --> Api["OpenFrame API"]
    Gateway --> External["External API"]
    Gateway --> ClientSvc["OpenFrame Client Service"]
    Api --> Mongo["MongoDB"]
    Api --> Redis["Redis Cluster"]
    Api --> Kafka["Kafka"]
    ClientSvc --> Nats["NATS"]
```

## Hot Reload / Watch Mode

### Rust: `cargo watch`

The repository's `.vscode/tasks.json` defines a `rust-watch` background task that reruns the client on file changes:

```bash
cargo watch -x run
```

This task runs from the `client` working directory as configured in `.vscode/tasks.json` (`"cwd": "${workspaceFolder}/client"`) and is wired as a VS Code background task with a problem matcher that recognizes `rustc` warning/error output and Cargo's `Compiling` / `Finished` / `error:` phase markers. Invoke it from VS Code's task runner, or run the equivalent command directly from the client directory if `cargo-watch` is installed:

```bash
cargo watch -x run
```

> **Note:** `.vscode/tasks.json` also defines plain (non-watch) tasks — `rust-build` (`cargo build`), `rust-build-release` (`cargo build --release`), `rust-test` (`cargo test`), `rust-check` (`cargo check`), and `rust-clippy` (`cargo clippy`) — all scoped to the `client` directory. These are the tasks wired as `preLaunchTask` for the Rust debug configurations described below.

### Java: No Bundled Watch Task

No Spring Boot DevTools dependency, `spring-boot:run` watch flag, or Maven watch plugin is declared in `pom.xml` or any service `pom.xml` in this repository. The fastest edit/verify loop for a Java service is therefore the `-pl ... -am` targeted Maven build shown above, followed by restarting `spring-boot:run` or the packaged jar. If your IDE supports Spring Boot's build-and-restart behavior, that is an IDE-level feature rather than something configured in this repository's build files.

### Frontend Watch Task Reference

The `.vscode/tasks.json` file also defines `start-vue`, a background task that runs `npm run dev` against `openframe/services/openframe-ui` with Vite-specific environment variables (`VITE_API_URL`, `VITE_GATEWAY_URL`, `VITE_CLIENT_ID`, `VITE_CLIENT_SECRET`, `VITE_GRAFANA_URL`) and a `kill-port-4000` / `frontend-with-port-cleanup` task pair used before frontend debug sessions. These tasks reference a frontend working directory and `npm` scripts that are not present in this repository's verified file index — treat them as workspace tooling for a sibling frontend checkout rather than a build you can run from this repository alone.

## Debug Configuration

This repository ships ready-to-use VS Code debug configurations in `.vscode/launch.json`, backed by the build/watch tasks in `.vscode/tasks.json` and the editor defaults in `.vscode/settings.json`.

### Java Debug Configurations

Each Spring Boot service has a `java`-type launch configuration in `.vscode/launch.json`, all setting `SPRING_PROFILES_ACTIVE=k8s` and the matching `-Dspring.profiles.active=k8s` VM argument:

| Launch configuration name | Main class | `cwd` |
|---|---|---|
| Management Application | `com.openframe.management.ManagementApplication` | `${workspaceFolder}/openframe/services/openframe-management` |
| API Application | `com.openframe.api.ApiApplication` | `${workspaceFolder}/openframe/services/openframe-api` |
| Client Application | `com.openframe.client.ClientApplication` | `${workspaceFolder}/openframe/services/openframe-client` |
| Config Server Application | `com.openframe.config.ConfigServerApplication` | `${workspaceFolder}/openframe/services/openframe-config` |
| Stream Application | `com.openframe.stream.StreamApplication` | `${workspaceFolder}/openframe/services/openframe-stream` |
| Gateway Application | `com.openframe.gateway.GatewayApplication` | `${workspaceFolder}/openframe/services/openframe-gateway` |

To use one, open the repository in VS Code with the Java extensions installed, select the matching configuration in the Run and Debug panel, and start it — breakpoints set in the service's source tree (or in attached OpenFrame OSS Library sources) will be hit as requests flow through.

`.vscode/settings.json` additionally enables Java-specific developer-experience settings used alongside these launch configurations:

- `java.debug.settings.hotCodeReplace: "auto"` — automatically applies supported hot-swap changes while debugging.
- `java.configuration.updateBuildConfiguration: "automatic"` and `java.autobuild.enabled: true` — keep the Java build model current as `pom.xml` files change.
- `java.debug.settings.showLogicalStructure` and `showStaticVariables` — richer variable inspection while stepping through code.
- `java.compile.nullAnalysis.mode: "automatic"` — enables null-analysis diagnostics during editing.

### Rust Debug Configurations

Four `lldb`-type configurations in `.vscode/launch.json` target the Rust client, all with `cwd` set to `${workspaceFolder}/client` and `RUST_LOG` / `RUST_BACKTRACE` environment variables for verbose diagnostics:

| Launch configuration name | Program | `preLaunchTask` | Notes |
|---|---|---|---|
| OpenFrame Client Debug | `${workspaceFolder}/client/target/debug/openframe` | `rust-build` | Runs with `run-as-service`, `RUST_LOG=debug` |
| OpenFrame Client Debug (Service Mode) | `${workspaceFolder}/client/target/debug/openframe` | `rust-build` | Same as above, explicit service-mode naming |
| OpenFrame Client Release | `${workspaceFolder}/client/target/release/openframe` | `rust-build-release` | Runs with `run`, `RUST_LOG=info` |
| OpenFrame Client Tests | `${workspaceFolder}/client/target/debug/openframe-test` | `rust-test` | No args; runs the compiled test binary |

All four set `OPENFRAME_DEV_MODE=true` and `OPENFRAME_LOG_DIR=${workspaceFolder}/client/logs`, and declare `"sourceLanguages": ["rust"]` so the `lldb` debugger resolves Rust source correctly.

> **Path note:** these configurations reference `${workspaceFolder}/client`, matching the `cwd` used by the `rust-*` tasks in `.vscode/tasks.json`. Verify that this corresponds to your checkout's Rust client directory (the Rust source in this repository's verified file index is at `clients/openframe-client`) before relying on the `preLaunchTask` wiring; adjust the path in your local copy of `.vscode/launch.json` if your workspace root differs.

`.vscode/settings.json` configures `rust-analyzer` for this debugging workflow:

- `rust-analyzer.checkOnSave.command: "clippy"` — runs Clippy on save instead of a plain check.
- `rust-analyzer.cargo.features: "all"` and `rust-analyzer.cargo.allFeatures: true` — enables all Cargo features for analysis.
- `rust-analyzer.inlayHints.enable` and `rust-analyzer.lens.enable` — inline type hints and code lenses.
- `[rust]` formatter block sets `rust-lang.rust-analyzer` as the default formatter with `editor.formatOnSave: true` and 4-space tabs.

### Frontend Debug Configurations

`.vscode/launch.json` also defines four `node`-type launch configurations for a frontend dev server reached through `npm run dev` (`OpenFrame Frontend with Local K8s Cluster`, `...with Dev Configuration`, `...with Stage Configuration`, `...with Prod Configuration`), each setting a different combination of `NEXT_PUBLIC_*` environment variables (API URL, GraphQL endpoint, WebSocket endpoint, tenant/shared host URLs) and using the `frontend-with-port-cleanup` task described above. As with the `start-vue` task, these configurations point at a frontend working directory and npm scripts not present in this repository's own source tree — use them only if you have the corresponding frontend project checked out at the referenced path.

### Other Editor Defaults

`.vscode/settings.json` applies repository-wide formatting conventions worth knowing before you start editing: `files.eol: "\n"`, two-space indentation (`editor.tabSize: 2`, `editor.insertSpaces: true`), and YAML schema associations for Argo Workflows manifests and a custom `toc.schema.json` for `toc.yml` files.

## Troubleshooting Startup

Because every service entry point is a thin Spring Boot bootstrap (`SpringApplication.run` plus an explicit `@ComponentScan`), most local startup failures trace back to one of:

- A missing or unreachable datasource referenced in `configs/base/application.yml` (MongoDB, Redis cluster nodes, Cassandra contact points, Pinot controller/broker) or a service-specific override such as `configs/base/openframe-api.yml`.
- `SPRING_CONFIG_URL` pointing at a config server that is not running locally — the `optional:configserver:` prefix in each service's `application.yml` allows startup to continue, but downstream beans that need config-server-delivered properties may still fail.
- A `com.openframe.oss` library version mismatch between the root `pom.xml` `openframe.libs.version` property and what a module POM expects; this repository's active rules require every `com.openframe.oss` coordinate to resolve through that single property rather than a hardcoded version.
- For the Rust client, a missing `OPENFRAME_VERSION` environment variable, since `openframe-agent-lib`'s build script requires it; the `Makefile` defaults it to `0.0.0-dev` but a bare `cargo build` invoked outside `make` will not set it automatically.

For infrastructure provisioning details (datastore setup, port mappings, environment variables expected by each datasource), continue to [Environment Setup](./environment.md). For the broader service architecture this local setup maps onto, see the [Architecture Overview](../architecture/README.md) and the generated [ecosystem reference](../../reference/architecture/ecosystem.md).
