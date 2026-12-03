## Local Development

This guide covers cloning OpenFrame OSS Tenant, bringing up its services locally, enabling hot reload during development, and configuring debuggers for the Java services, the Rust client, and the frontend. It complements the [Development Overview](../README.md) and the [Environment Configuration](./environment.md) guide.

> **Scope note:** OpenFrame OSS Tenant is a multi-module Spring Boot and Rust monorepo (Java 25, Spring Boot 4.1.1, Maven) with Helm/Argo CD manifests for its datasources and platform services. There is no single `docker-compose.yml` or application-level CLI bootstrap in this repository; local workflows are driven through Maven, Cargo/`make`, and the VS Code tasks and launch configurations checked into `.vscode/`.

### Prerequisites

Before cloning, confirm you have the toolchain versions this repository's build actually requires. See [Prerequisites](../../getting-started/prerequisites.md) for the full list; the values below come directly from `pom.xml` and `clients/openframe-client/Cargo.toml`:

| Tool | Version / Notes | Source |
|---|---|---|
| Java (JDK) | 25 | `<java.version>25</java.version>` in `pom.xml` |
| Maven | Any version compatible with the `spring-boot-starter-parent` 4.1.1 parent POM | `pom.xml` |
| Rust toolchain (`cargo`) | Edition 2021 | `clients/openframe-client/Cargo.toml` |
| Node.js / npm | Required only for the frontend dev server (`openframe-frontend`) referenced from `.vscode/tasks.json` | `.vscode/tasks.json`, `.vscode/launch.json` |
| Kubernetes access (optional) | Needed if you point services at the cluster-hosted datasources described in `configs/base/application.yml` | `configs/base/application.yml` |

> The root `pom.xml` also pins Spring Cloud `2025.1.3`, Lombok `1.18.48`, and several security-patched dependency versions (Jackson, Tomcat, Bouncy Castle, etc.). You normally do not need to touch these directly, but they explain why a plain `mvn clean install` can take a while on first run.

### Clone and Setup

Clone the repository from its canonical location:

```bash
git clone https://github.com/flamingo-stack/openframe-oss-tenant.git
cd openframe-oss-tenant
```

#### Repository Layout

The modules relevant to local development are:

```text
openframe-oss-tenant/
├── pom.xml                         # Parent POM; declares all Java service modules
├── openframe/
│   └── services/                   # Runnable Spring Boot services (one Maven module each)
│       ├── openframe-config
│       ├── openframe-api
│       ├── openframe-client
│       ├── openframe-stream
│       ├── openframe-management
│       ├── openframe-gateway
│       ├── openframe-external-api
│       ├── openframe-authorization-server
│       └── openframe-test
├── clients/
│   └── openframe-client/           # Rust agent binary (Cargo.toml, Makefile, src/main.rs)
├── configs/base/                   # Shared and per-service application.yml configuration
├── manifests/                      # Helm charts and Argo CD manifests for datasources/platform
└── .vscode/                        # Shared launch, tasks, and editor settings
```

Each service module under `openframe/services/<name>` has its own `pom.xml` that inherits from the root `openframe-parent` POM and depends on a `com.openframe.oss:*` core artifact pinned to version `7.0.11` from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) (for example, `openframe-api` depends on `openframe-api-service-core`, `openframe-client` depends on `openframe-client-core`). The Java implementation of most business logic therefore lives upstream; this repository assembles and deploys it. See the [Architecture Overview](../architecture/README.md) and the [Reference Architecture Index](../../reference/architecture/README.md) for how the modules fit together.

#### Build the Java Services

From the repository root, build everything:

```bash
mvn clean install -DskipTests
```

Or build and compile a single service with its module dependencies:

```bash
mvn -pl openframe/services/openframe-api -am compile -DskipTests
```

> **Working against an unreleased `openframe-oss-lib` change:** if you are developing against a local, unreleased change in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), the sanctioned workflow is to build and install that library locally as `999-SNAPSHOT` and point this repository's `<openframe.libs.version>` property at the same coordinate, then compile the affected service module with `-am`. Do not publish a new snapshot release or hand-edit individual dependency version strings to work around this — the root `pom.xml` is the single place `${openframe.libs.version}` is defined, and every `com.openframe.oss:*` dependency in every module POM must reference that property rather than a hardcoded version.

#### Build the Rust Client

The Rust agent lives at `clients/openframe-client` and is driven by its own `Makefile`:

```bash
cd clients/openframe-client
make build        # cargo build --release --locked
make test         # builds, then cargo test --release --locked
make clean        # cargo clean
```

The `Makefile` consumes an `OPENFRAME_VERSION` variable (defaulting to `0.0.0-dev`) that is required by the `openframe-agent-lib` build script; override it with `make build OPENFRAME_VERSION=<version>` if you need a specific version baked in. Formatting and linting are available separately:

```bash
make fmt          # cargo fmt --all
make fmt-check    # cargo fmt --all -- --check
make clippy       # cargo clippy --all-targets -- -D warnings
make lint         # fmt-check + clippy
```

`Cargo.toml` pins the agent implementation to the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) tag `v0.0.5` via `openframe-agent-lib = { git = "...", tag = "v0.0.5" }`; the binary built from this repository (`openframe-client`) is a thin wrapper over that crate.

### Running Locally

#### Running a Java Service

Each service is a standalone Spring Boot application with its own entry-point class, for example `com.openframe.api.ApiApplication` for `openframe-api` or `com.openframe.client.ClientApplication` for `openframe-client`. Run one with Maven from the repository root:

```bash
mvn -pl openframe/services/openframe-api spring-boot:run
```

Every service's `src/main/resources/application.yml` imports centralized configuration from the config server:

```yaml
spring:
  config:
    import: "optional:configserver:${SPRING_CONFIG_URL:http://openframe-config.microservices.svc.cluster.local:8888}"
```

Because the default `SPRING_CONFIG_URL` points at a Kubernetes-internal hostname, running a service entirely outside the cluster normally requires either:

- Port-forwarding or otherwise exposing `openframe-config` from your cluster and exporting `SPRING_CONFIG_URL` to point at it, or
- Running against a cluster where `openframe-config`, `mongodb`, `redis-cluster`, `cassandra`, `kafka`, `nats`, and `pinot` are already reachable at the hostnames defined in `configs/base/application.yml` (for example, `mongodb-0.mongodb.datasources.svc.cluster.local`, `redis-cluster-0.redis-cluster-headless.datasources.svc.cluster.local`, `cassandra.datasources.svc.cluster.local`, `pinot-controller.datasources.svc.cluster.local`).

Because the `config` import is marked `optional:`, a service will still start without a reachable config server, but it will be missing any centrally managed properties. `openframe-test/src/test/resources`-style test profiles (see `openframe-api/src/test/resources/application-test.yml`) show the pattern for disabling Mongo, Redis, Cassandra, Kafka, and Pinot auto-configuration entirely when you only need the application context, not live datastores.

The datasources themselves are deployed as Helm charts under `manifests/datasources/` (Cassandra, Kafka, MongoDB, MongoDB for MeshCentral, MySQL for FleetMDM, NATS, Pinot, Redis Cluster, ZooKeeper) and composed into an Argo CD application tree by `manifests/apps/values.yaml`. `manifests/datasources/mongodb/scripts/mongo-init.sh` and `manifests/datasources/mongodb-meshcentral/scripts/meshcentral-mongodb-init.sh` show the expected initialization environment variables (`MONGO_INITDB_ROOT_USERNAME`, `MONGO_INITDB_ROOT_PASSWORD`, `MONGO_INITDB_DATABASE`, `MONGO_APP_USERNAME`, `MONGO_APP_PASSWORD`) if you are standing up MongoDB yourself rather than against a shared cluster.

#### Running via VS Code Tasks

The repository ships `.vscode/tasks.json` with ready-made tasks for the Rust client and the frontend:

| Task label | Command | Purpose |
|---|---|---|
| `rust-build` | `cargo build` (in `client/`) | Default build task for the Rust client |
| `rust-build-release` | `cargo build --release` (in `client/`) | Release build |
| `rust-test` | `cargo test` (in `client/`) | Default test task |
| `rust-check` | `cargo check` (in `client/`) | Fast type-check without codegen |
| `rust-clippy` | `cargo clippy` (in `client/`) | Lint |
| `deploy-client` | `./deploy.sh` (in `client/scripts`) | Deploys the client build |
| `start-vue` | `npm run dev` (in `openframe/services/openframe-ui`) | Starts the Vue dev server on port 5177 with `VITE_API_URL`, `VITE_GATEWAY_URL`, and related env vars preset |
| `kill-port-4000` | Frees port 4000 before a frontend run | Cross-platform (`lsof`/`fuser`/`netstat`) |
| `frontend-with-port-cleanup` | Runs `kill-port-4000` then logs readiness | Pre-launch task used by the frontend debug configurations |

> Note: `.vscode/tasks.json` references a `client/` directory and an `openframe-ui` service path for these specific tasks, which reflects the VS Code workspace layout checked into this repository. Confirm the exact relative path in your checkout (`clients/openframe-client` is the Rust crate documented above) before relying on a task label.

Run a task from the VS Code command palette (`Tasks: Run Task`) or bind it to a keyboard shortcut. The `rust-watch` task (`cargo watch -x run`) is also defined for continuous rebuild-and-run of the Rust client — see Hot Reload below.

### Hot Reload / Watch Mode

OpenFrame OSS Tenant combines three different reload stories depending on which part of the stack you are editing.

#### Rust Client: `cargo watch`

`.vscode/tasks.json` defines a `rust-watch` background task:

```bash
cargo watch -x run
```

This runs in the `client/` working directory, recompiles on file change, and re-runs the binary. The task's `problemMatcher` parses `rustc` warnings and errors with file, line, and column information so VS Code surfaces them inline. `cargo watch` is not vendored in this repository; install it with `cargo install cargo-watch` if it is not already on your `PATH`.

For a one-shot rebuild without the watch loop, use the `rust-build` task or `clients/openframe-client/Makefile`'s `make build` target directly.

#### Frontend: Next.js/Vite Dev Servers

The frontend debug configurations in `.vscode/launch.json` all run `npm run dev` under the hood (through the `runtimeExecutable`/`runtimeArgs` fields), which is the standard hot-module-reload dev server for the OpenFrame frontend. Four Node launch configurations are preconfigured:

- **OpenFrame Frontend with Local K8s Cluster** — points `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_GRAPHQL_ENDPOINT`, and `NEXT_PUBLIC_WS_ENDPOINT` at `https://localhost`, for use against a locally reachable gateway.
- **OpenFrame Frontend with Dev Configuration** — sets `NEXT_PUBLIC_APP_MODE=saas-tenant` with a `openframe.build` tenant/shared host pair.
- **OpenFrame Frontend with Stage Configuration** — same mode, pointed at `openframe.miami` hosts.
- **OpenFrame Frontend with Prod Configuration** — same mode, pointed at `openframe.ai` hosts.

Each of these configurations uses the shared `frontend-with-port-cleanup` pre-launch task (which first runs `kill-port-4000`) so repeated debug sessions do not collide on port 4000. The `start-vue` task is a separate, Vite-based dev server entry (`npm run dev` with `VITE_*` environment variables) for the `openframe-ui` service path referenced in `.vscode/tasks.json`.

#### Java Services: IDE Hot Code Replace

`.vscode/settings.json` enables Java hot code replace and automatic build:

```json
{
  "java.debug.settings.hotCodeReplace": "auto",
  "java.configuration.updateBuildConfiguration": "automatic",
  "java.autobuild.enabled": true
}
```

With these settings, the Java language server recompiles changed classes automatically and the debugger (see below) applies compatible changes to a running JVM without a full restart. This covers method-body edits; structural changes (new fields, changed signatures) still require a restart of the corresponding `mvn spring-boot:run` or debug session.

`.vscode/settings.json` also configures `rust-analyzer` for on-save formatting and Clippy-on-save:

```json
{
  "rust-analyzer.checkOnSave.command": "clippy",
  "[rust]": {
    "editor.defaultFormatter": "rust-lang.rust-analyzer",
    "editor.formatOnSave": true
  }
}
```

### Debug Configuration

All debug configurations for this repository are defined in `.vscode/launch.json`. Open the workspace in VS Code (or an editor that reads `.vscode/launch.json`) and pick a configuration from the Run and Debug panel.

#### Java Services (JVM Debugger)

Each Spring Boot service has a matching `java` launch configuration that sets `SPRING_PROFILES_ACTIVE=k8s` and the equivalent `-Dspring.profiles.active=k8s` VM argument:

| Launch configuration | Main class | `cwd` |
|---|---|---|
| Management Application | `com.openframe.management.ManagementApplication` | `openframe/services/openframe-management` |
| API Application | `com.openframe.api.ApiApplication` | `openframe/services/openframe-api` |
| Client Application | `com.openframe.client.ClientApplication` | `openframe/services/openframe-client` |
| Config Server Application | `com.openframe.config.ConfigServerApplication` | `openframe/services/openframe-config` |
| Stream Application | `com.openframe.stream.StreamApplication` | `openframe/services/openframe-stream` |
| Gateway Application | `com.openframe.gateway.GatewayApplication` | `openframe/services/openframe-gateway` |

These configurations assume a `k8s` Spring profile is resolvable from the config server or local classpath resources; adjust `SPRING_PROFILES_ACTIVE` if you are running against a different profile. Because `java.debug.settings.hotCodeReplace` is `"auto"` in `.vscode/settings.json`, you can edit method bodies while attached and have them take effect without restarting the session.

The Authorization Server and External API services do not currently have dedicated entries in `.vscode/launch.json`; you can run them the same way other Java services are run (`mvn -pl openframe/services/openframe-authorization-server spring-boot:run`, with their entry points `com.openframe.authz.OpenFrameAuthorizationServerApplication` and `com.openframe.external.ExternalApiApplication`), or create an analogous launch entry following the pattern above.

#### Rust Client (LLDB Debugger)

Four `lldb` launch configurations cover the Rust agent, all scoped to the `client/` working directory and all setting `RUST_LOG`, `OPENFRAME_DEV_MODE=true`, and `OPENFRAME_LOG_DIR`:

| Launch configuration | Pre-launch task | Program | Args |
|---|---|---|---|
| OpenFrame Client Debug | `rust-build` | `target/debug/openframe` | `run-as-service` |
| OpenFrame Client Debug (Service Mode) | `rust-build` | `target/debug/openframe` | `run-as-service` |
| OpenFrame Client Release | `rust-build-release` | `target/release/openframe` | `run` |
| OpenFrame Client Tests | `rust-test` | `target/debug/openframe-test` | (none) |

The debug configurations set `RUST_LOG=debug` and `RUST_BACKTRACE=1`; the release configuration uses `RUST_LOG=info`. Each configuration's pre-launch task ensures the binary is rebuilt before the debugger attaches, so you do not need to run `cargo build` manually first. This requires the LLDB VS Code extension (or another debug adapter providing the `lldb` type) to be installed.

#### Frontend (Node Debugger)

The four Node launch configurations described under Hot Reload also function as debug configurations: they run with `"console": "integratedTerminal"`, `"sourceMaps": true`, and `"smartStep": true`, and skip stepping into `<node_internals>` and `node_modules`. Pick the configuration matching the backend you want the frontend to talk to (local Kubernetes cluster, dev, stage, or prod tenant hosts) based on the `NEXT_PUBLIC_*` environment variables each one sets.

### Putting It Together

A typical end-to-end local loop looks like this:

```mermaid
flowchart LR
    Clone["git clone openframe-oss-tenant"] --> BuildJava["mvn clean install -DskipTests"]
    BuildJava --> RunConfig["Run openframe-config (Config Server Application)"]
    RunConfig --> RunService["Run a service, e.g. API Application"]
    RunService --> Edit["Edit code"]
    Edit --> HotReload["Hot code replace / cargo watch / npm run dev"]
    HotReload --> Verify["Verify via gateway or direct service call"]
    Verify --> Edit
```

Because `spring.config.import` makes the config-server dependency optional and most datasource hostnames in `configs/base/application.yml` resolve only inside the `datasources` Kubernetes namespace, the most reliable local setup is to run against a reachable cluster (or forwarded services) rather than attempting to fully air-gap a service. For the deployment-side view of how these services and datasources compose into Argo CD applications, see the [Architecture Overview](../architecture/README.md).

Keep the [OpenFrame CLI](https://github.com/flamingo-stack/openframe-cli) in mind if your workflow depends on CLI-based bootstrapping of a cluster or tenant — it is maintained as a separate repository; see its [installation guide](https://github.com/flamingo-stack/openframe-cli#installation) and [documentation](https://github.com/flamingo-stack/openframe-cli/tree/main/docs) rather than looking for it inside this repository.

For contribution standards once your local setup is working, see the [Contributing Guidelines](../contributing/guidelines.md). For the broader onboarding path, start from the [Introduction](../../getting-started/introduction.md), [Prerequisites](../../getting-started/prerequisites.md), [Quick Start](../../getting-started/quick-start.md), and [First Steps](../../getting-started/first-steps.md) guides.
