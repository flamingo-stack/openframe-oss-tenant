## Overview

OpenFrame OSS Tenant (`flamingo-stack/openframe-oss-tenant`) is a multi-module Maven project composed of several Spring Boot services, plus a thin Rust client binary. Most of the business logic is supplied by the pinned OpenFrame OSS Library artifacts (version `7.0.11`); this repository assembles those libraries into runnable services, configuration, and Kubernetes/Helm manifests.

This guide covers cloning the repository, building and running the services locally, enabling hot reload where it is supported, and the debug configurations already checked into the repository.

> For a conceptual overview of how the services relate to each other, see the [Architecture](../architecture/README.md) document. For environment variables and required infrastructure, see [Environment](./environment.md).

## Prerequisites

Before starting, make sure you have the toolchains the build actually needs:

- **Java 25** — the parent POM (`pom.xml`) sets `<java.version>25</java.version>` and builds on `org.springframework.boot:spring-boot-starter-parent:4.1.1`.
- **Maven** — the Java services build with `mvn`. CI uses Maven inside an `eclipse-temurin:25-jdk-alpine-3.23` image (see any service `Dockerfile`, e.g. `openframe/services/openframe-api/Dockerfile`).
- **Rust toolchain (`cargo`)** — required for the `clients/openframe-client` binary.
- **Lombok-aware IDE** — the project relies heavily on Lombok (`@Slf4j`, `@Data`, `@Builder`, `@RequiredArgsConstructor`). IntelliJ IDEA and VS Code with the Java extensions both work; the repository ships `.vscode/settings.json` with `java.debug.settings.hotCodeReplace: auto` and `java.autobuild.enabled: true`.
- **rust-analyzer** for Rust editing; `.vscode/settings.json` configures `rust-analyzer.checkOnSave.command` as `clippy` and enables format-on-save for Rust files.

Detailed prerequisite versions and account setup are tracked separately — see [Prerequisites](../../getting-started/prerequisites.md) and [Quick Start](../../getting-started/quick-start.md).

## Clone And Setup

Clone the repository:

```bash
git clone https://github.com/flamingo-stack/openframe-oss-tenant.git
cd openframe-oss-tenant
```

### Repository Layout Relevant To Local Development

| Path | What it is |
|---|---|
| `pom.xml` | Parent Maven POM; declares the nine service modules under `openframe/services/` |
| `openframe/services/openframe-api/` | OpenFrame API service (`com.openframe.api.ApiApplication`) |
| `openframe/services/openframe-authorization-server/` | OAuth2 authorization server (`com.openframe.authz.OpenFrameAuthorizationServerApplication`) |
| `openframe/services/openframe-client/` | Client/agent-facing service (`com.openframe.client.ClientApplication`) |
| `openframe/services/openframe-config/` | Spring Cloud Config Server (`com.openframe.config.ConfigServerApplication`) |
| `openframe/services/openframe-external-api/` | External REST API (`com.openframe.external.ExternalApiApplication`) |
| `openframe/services/openframe-gateway/` | Edge gateway (`com.openframe.gateway.GatewayApplication`) |
| `openframe/services/openframe-management/` | Management/maintenance service (`com.openframe.management.ManagementApplication`) |
| `openframe/services/openframe-stream/` | Kafka stream-processing service (`com.openframe.stream.StreamApplication`) |
| `openframe/services/openframe-test/` | Shared integration/E2E test service |
| `clients/openframe-client/` | Rust client binary (`src/main.rs`), built with `Cargo.toml` and `Makefile` |
| `configs/base/` | Shared `application.yml` and per-service YAML consumed through Spring Cloud Config |
| `manifests/` | Helm charts and Argo CD application definitions for datasources and platform services |
| `.vscode/` | Checked-in `launch.json`, `tasks.json`, and `settings.json` for VS Code debugging |

### Building The Java Services

The parent POM builds every Java module from the repository root:

```bash
mvn clean package -DskipTests
```

To build (and resolve dependencies for) a single service, use the `-pl`/`-am` pattern the project's own Dockerfiles use. For example, the `openframe-api` `Dockerfile` builds with:

```bash
mvn clean package \
  -U \
  -pl openframe/services/openframe-api \
  -am \
  -Dcompress \
  --batch-mode \
  --no-transfer-progress \
  -Dmaven.javadoc.skip=true \
  -Dmaven.test.skip=true
```

Substitute the module path (`-pl openframe/services/openframe-gateway`, `-pl openframe/services/openframe-management`, etc.) for the service you are working on. Each service's `Dockerfile` (for example `openframe/services/openframe-gateway/Dockerfile`) documents the exact build invocation used in CI, which is a reliable reference if a local build behaves differently from the container build.

> Dependency resolution for OpenFrame OSS Library artifacts (`com.openframe.oss:*` at version `7.0.11`) requires GitHub Packages access. The Dockerfiles read a `GITHUB_TOKEN` build secret and a Maven settings file at `.mvn/settings.xml`; replicate that same credential locally (for example by configuring your own `~/.m2/settings.xml` with a GitHub Packages token) if `mvn` fails to resolve `com.openframe.oss` dependencies.

### Building The Rust Client

The Rust client lives at `clients/openframe-client` and depends on `openframe-agent-lib`, fetched directly from the `flamingo-stack/openframe-oss-lib` Git repository (pinned to tag `v0.0.5` in `clients/openframe-client/Cargo.toml`).

The `clients/openframe-client/Makefile` wraps the required `OPENFRAME_VERSION` build-time environment variable (the library's `build.rs` panics without it):

```bash
cd clients/openframe-client
make build
```

Equivalent to:

```bash
cd clients/openframe-client
OPENFRAME_VERSION=0.0.0-dev cargo build --release --locked
```

Other Makefile targets:

```bash
make fmt        # cargo fmt --all
make fmt-check  # cargo fmt --all -- --check
make clippy     # cargo clippy --all-targets -- -D warnings
make lint       # fmt-check + clippy
make test       # build, then cargo test --release --locked
make clean      # cargo clean
```

`main.rs` is intentionally thin — it calls `openframe::run()` from the shared agent library, so almost all client behavior to debug or modify lives upstream in `openframe-oss-lib`, not in this repository.

## Running Locally

### Spring Cloud Config Dependency

Every Java service except `openframe-config` imports configuration from a Config Server at startup. For example, `openframe/services/openframe-api/src/main/resources/application.yml` sets:

```yaml
spring:
  application:
    name: openframe-api
  config:
    import: "optional:configserver:${SPRING_CONFIG_URL:http://openframe-config.microservices.svc.cluster.local:8888}"
```

Because the import is `optional:configserver:`, a service can still start if the config server is unreachable, but it will be missing the shared settings normally supplied from `configs/base/application.yml` (MongoDB URI, Redis cluster nodes, Cassandra contact points, Pinot URLs, logging configuration, and the `openframe.*` feature flags). For a fully working local run, either:

- point `SPRING_CONFIG_URL` at a running `openframe-config` instance, or
- supply the equivalent properties directly (for example via `-D` system properties or a local `application.yml` override) when running a service in isolation.

### Shared Datasources

`configs/base/application.yml` wires each service to tenant datasources by hostname, for example:

- MongoDB: `mongodb-0.mongodb.datasources.svc.cluster.local:27017`
- Redis cluster: `redis-cluster-0/1/2.redis-cluster-headless.datasources.svc.cluster.local:6379`
- Cassandra: `cassandra.datasources.svc.cluster.local:9042`
- Pinot controller/broker: `pinot-controller.datasources.svc.cluster.local:9000` / `pinot-broker.datasources.svc.cluster.local:8099`
- Kafka and NATS: `kafka.datasources.svc.cluster.local` and `nats.datasources.svc.cluster.local` (per-service, declared in `configs/base/openframe-api.yml`, `configs/base/openframe-client.yml`, `configs/base/openframe-external-api.yml`, and `configs/base/openframe-management.yml`)

These hostnames resolve inside the `datasources` Kubernetes namespace (see the Helm charts under `manifests/datasources/`). For local development outside a cluster, override the corresponding Spring properties (`spring.mongodb.uri`, `spring.data.redis.cluster.nodes`, `spring.data.cassandra.contact-points`, `pinot.controller.url`, `pinot.broker.url`, `spring.oss-tenant.kafka.bootstrap-servers`, `nats.spring.server`) to point at datasources you control, or reach the cluster via the `dev-tools` Telepresence chart described below.

### Running A Service From Maven

Each service module can be run directly once its parent dependencies are built:

```bash
mvn -pl openframe/services/openframe-api -am spring-boot:run
```

Replace the module path to run a different service (`openframe-gateway`, `openframe-client`, `openframe-management`, `openframe-stream`, `openframe-authorization-server`, `openframe-external-api`, `openframe-config`).

### Running A Service As A Built Jar

After `mvn clean package`, each module produces an executable jar under its `target/` directory (the same artifact the Dockerfiles copy into the runtime image):

```bash
java -jar openframe/services/openframe-management/target/*.jar
```

### Running The Rust Client

```bash
cd clients/openframe-client
cargo run --release
```

or use the release binary produced by `make build` at `clients/openframe-client/target/release/openframe-client`.

### Gateway Routing Between Services

When running the full set of services together, `configs/base/openframe-gateway.yml` defines the routes the gateway uses to forward traffic:

| Route ID | Path predicate | Target |
|---|---|---|
| `sas` | `/sas/**` | `openframe-authorization-server.tenant.svc.cluster.local` |
| `swagger-api-docs` | `/api-docs/**` | `openframe-external-api.tenant.svc.cluster.local` |
| `openframe-api` | `/api/**` | `openframe-api.tenant.svc.cluster.local` |
| `openframe-client` | `/clients/**` | `openframe-client.tenant.svc.cluster.local` |
| `openframe-ui-spa` | `/**` | `openframe-frontend.tenant.svc.cluster.local` |

Outside a cluster, these hostnames will not resolve; point the gateway's routing configuration at `localhost`-based ports, or run against a cluster reached through `dev-tools` Telepresence (below), when you need end-to-end routing locally.

### Kubernetes / Helm Path

The repository is deployed through Argo CD applications defined in `manifests/apps/values.yaml`, which wire up platform namespaces, `ingress-nginx`, `dev-tools`, `openframe-config`, and the `datasources` charts (Cassandra, Kafka, MongoDB, MongoDB-MeshCentral, MySQL-FleetMDM, NATS, Pinot, Redis Cluster, Zookeeper, Debezium Connect). For a local Kubernetes-backed workflow, apply the manifests under `manifests/` to your cluster and point the services at the resulting in-cluster service DNS names, matching the hostnames already used in `configs/base/*.yml`.

The `manifests/platform/dev-tools` chart bundles `kafka-ui` and a Telepresence OSS chart dependency — useful for inspecting Kafka topics and for bridging a local process into the cluster's network without redeploying every service locally.

## Hot Reload / Watch Mode

This repository does not ship a Spring DevTools dependency or a dedicated frontend dev server configuration (there is no `package.json` in this repository — the frontend is a separate `openframe-oss-frontend` image referenced only as a deployment artifact in `manifests/tenant/values.yaml`). Hot reload for the Java services therefore comes from IDE-level hot code replace, not a file-watcher build tool:

- `.vscode/settings.json` sets `"java.debug.settings.hotCodeReplace": "auto"`, so method bodies changed while a service runs under the VS Code Java debugger are swapped in automatically without a full restart.
- `"java.autobuild.enabled": true` and `"java.configuration.updateBuildConfiguration": "automatic"` keep the compiled classes in sync as you edit.
- IntelliJ IDEA's equivalent "Build, Execute: Update classes and resources" action achieves the same effect when running a service through its own `spring-boot:run` or debug configuration.

For the Rust client, `.vscode/tasks.json` defines a `rust-watch` background task:

```json
{
    "label": "rust-watch",
    "type": "shell",
    "command": "cargo watch -x run",
    "options": { "cwd": "${workspaceFolder}/client" }
}
```

> This task's `cwd` is `${workspaceFolder}/client`, while the Rust client in this repository lives at `clients/openframe-client`. Treat `rust-watch` as a template — point it at `clients/openframe-client` (or adjust your workspace layout to match) before relying on it, and install `cargo-watch` (`cargo install cargo-watch`) since it is not part of the default toolchain.

The other Rust-related tasks in `.vscode/tasks.json` (`rust-build`, `rust-build-release`, `rust-test`, `rust-check`, `rust-clippy`) run once rather than watching, and are the tasks actually wired into the Rust debug configurations below.

## Debug Configuration

The repository ships a checked-in `.vscode/launch.json` with ready-to-use debug configurations for both the Rust client and every Java service.

### Java Services

Each Java service has a `java`-type launch configuration pointing at its Spring Boot main class, for example:

```json
{
    "type": "java",
    "name": "API Application",
    "request": "launch",
    "mainClass": "com.openframe.api.ApiApplication",
    "projectName": "openframe-api",
    "cwd": "${workspaceFolder}/openframe/services/openframe-api",
    "env": { "SPRING_PROFILES_ACTIVE": "k8s" },
    "vmArgs": "-Dspring.profiles.active=k8s"
}
```

The full set of Java launch configurations in `.vscode/launch.json`:

| Configuration name | Main class |
|---|---|
| Management Application | `com.openframe.management.ManagementApplication` |
| API Application | `com.openframe.api.ApiApplication` |
| Client Application | `com.openframe.client.ClientApplication` |
| Config Server Application | `com.openframe.config.ConfigServerApplication` |
| Stream Application | `com.openframe.stream.StreamApplication` |
| Gateway Application | `com.openframe.gateway.GatewayApplication` |

All six run with `SPRING_PROFILES_ACTIVE=k8s`, matching the `k8s` profile convention the rest of the repository's manifests assume. If you are running fully outside a cluster, override or remove this environment variable and supply the equivalent datasource/config overrides described above. There is no pre-built launch entry for `openframe-authorization-server` or `openframe-external-api` in `.vscode/launch.json`; add one following the same `mainClass`/`cwd` pattern (`com.openframe.authz.OpenFrameAuthorizationServerApplication` under `openframe/services/openframe-authorization-server`, and `com.openframe.external.ExternalApiApplication` under `openframe/services/openframe-external-api`) if you need to debug those services.

Because `"java.debug.settings.hotCodeReplace": "auto"` is set in `.vscode/settings.json`, edits to method bodies while one of these sessions is attached are applied without restarting the debug session.

### Rust Client

Four `lldb`-type configurations debug the Rust client, each tied to a `preLaunchTask` from `.vscode/tasks.json`:

| Configuration name | Pre-launch task | Program |
|---|---|---|
| OpenFrame Client Debug | `rust-build` | `${workspaceFolder}/client/target/debug/openframe` (args: `run-as-service`) |
| OpenFrame Client Debug (Service Mode) | `rust-build` | `${workspaceFolder}/client/target/debug/openframe` (args: `run-as-service`) |
| OpenFrame Client Release | `rust-build-release` | `${workspaceFolder}/client/target/release/openframe` (args: `run`) |
| OpenFrame Client Tests | `rust-test` | `${workspaceFolder}/client/target/debug/openframe-test` |

Each configuration sets `RUST_LOG` (`debug` for debug builds, `info` for the release build), `RUST_BACKTRACE=1` where applicable, `OPENFRAME_DEV_MODE=true`, and `OPENFRAME_LOG_DIR` pointed at `${workspaceFolder}/client/logs`.

> As with `rust-watch`, these configurations use `${workspaceFolder}/client` as the Rust project root. In this repository the binary is built from `clients/openframe-client`, producing `openframe-client` (not `openframe`) as the binary name per `clients/openframe-client/Cargo.toml`'s `[[bin]] name = "openframe-client"`. Update the `program` and `cwd` fields to `${workspaceFolder}/clients/openframe-client/target/debug/openframe-client` (and the release equivalent) to match this repository's actual layout before using these launch entries as-is.

### Frontend Debug Configurations (Reference Only)

`.vscode/launch.json` also defines four `node`-type configurations ("OpenFrame Frontend with Local K8s Cluster", "...with Dev Configuration", "...with Stage Configuration", "...with Prod Configuration") that run `npm run dev` against `${workspaceFolder}/openframe/services/openframe-frontend`, each with `preLaunchTask: frontend-with-port-cleanup`. That task chains `kill-port-4000` (which frees port 4000 before the frontend dev server starts) with a confirmation step.

This repository does not contain an `openframe-frontend` module or a `package.json` — the frontend ships as a separate container image (`ghcr.io/flamingo-stack/openframe-oss-frontend/openframe-oss-frontend`, referenced from `manifests/tenant/values.yaml`). Treat these launch configurations as carried-over references for a workspace that also checks out the frontend repository alongside this one; they are not actionable against this repository's own source tree.

A similar `start-vue` task in `.vscode/tasks.json` (targeting `openframe/services/openframe-ui` with `npm run dev`, `PORT=5177`) falls into the same category — no such directory exists in this repository's indexed file set.

## IDE Settings Reference

`.vscode/settings.json` applies repository-wide:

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

Key points for local development:

- Line endings are forced to `\n` (`files.eol`) — keep this if you edit on Windows to avoid noisy diffs across the mixed bash/java/rust codebase.
- `rust-analyzer.checkOnSave.command: "clippy"` means rust-analyzer runs Clippy (not just `cargo check`) on save, matching the `make clippy` / `make lint` targets in `clients/openframe-client/Makefile`.
- `"[rust]": { "editor.formatOnSave": true }` formats Rust files on save using `rust-lang.rust-analyzer`, consistent with `make fmt`.
- `java.compile.nullAnalysis.mode: "automatic"` enables null-analysis diagnostics for Java sources as you edit.

## Troubleshooting Checklist

- **Maven cannot resolve `com.openframe.oss:*` artifacts** — these come from `flamingo-stack/openframe-oss-lib` via GitHub Packages; confirm your Maven settings supply a valid `GITHUB_TOKEN`-equivalent credential, matching how the Dockerfiles consume `/root/.m2/settings.xml` from `.mvn/settings.xml`.
- **A service starts but is missing shared configuration** — check whether it reached the Config Server at the URL in its `spring.config.import` (default `http://openframe-config.microservices.svc.cluster.local:8888`), since that import is `optional` and failures are silent.
- **MongoDB / Redis / Cassandra / Pinot / Kafka / NATS connection errors** — these hostnames in `configs/base/application.yml` and the per-service YAML files assume the `datasources` Kubernetes namespace; override the corresponding Spring/`pinot.*`/`nats.*` properties when running outside a cluster.
- **Rust build fails with a panic about `OPENFRAME_VERSION`** — `openframe-agent-lib`'s build script requires this variable; use `make build` (which sets a `0.0.0-dev` default) rather than calling `cargo build` directly.
- **VS Code Rust launch configurations fail to find the binary** — the checked-in paths assume a `client/` directory; adjust them to `clients/openframe-client` as described above.

## Related Documentation

For infrastructure and environment variable details referenced throughout this guide, see [Environment](./environment.md). For the full service-to-service architecture (including the gateway routing diagram and the OpenFrame OSS Library module breakdown), see [Architecture](../architecture/README.md) and the generated [Ecosystem](../../reference/architecture/ecosystem.md) reference. Contribution workflow expectations are covered in [Contributing Guidelines](../contributing/guidelines.md), and test execution is covered in [Testing](../testing/README.md).
