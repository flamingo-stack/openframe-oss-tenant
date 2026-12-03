## Development Environment Setup

This guide walks through setting up a local workstation to build, run, and debug the OpenFrame OSS Tenant repository: the Spring Boot services under `openframe/services`, the Rust client under `clients/openframe-client`, and the Helm/Argo CD manifests under `manifests`. It covers required tools, recommended editor configuration, and the environment variables used across the services.

> For cluster bootstrap, Kind/Telepresence usage, and the full local development workflow (datasources, gateway routes, port-forwarding), see [Local Development](./local-development.md). This page focuses on preparing your machine and editor before you start that workflow.

### Repository Shape At A Glance

OpenFrame OSS Tenant is a multi-language service repository (bash, java, rust) that assembles Spring Boot applications, a Rust client agent, and Kubernetes/Helm deployment manifests into one platform. It pins its Java dependencies to `com.openframe.oss:*` artifacts at version `7.0.11` and its Rust agent dependency to `openframe_agent_lib` at tag `v0.0.5`, both published by the separate [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) repository. See [Ecosystem](../../reference/architecture/ecosystem.md) and the [Architecture Overview](../../reference/architecture/README.md) for how these pieces fit together.

```mermaid
flowchart LR
    Dev["Developer Workstation"] --> IDE["IDE / Editor"]
    IDE --> Java["Java 25 + Maven"]
    IDE --> Rust["Rust Toolchain"]
    IDE --> Node["Node.js (Frontend Service)"]
    Java --> Services["openframe/services/*"]
    Rust --> Client["clients/openframe-client"]
    Node --> Frontend["openframe-frontend"]
    Services --> Cluster["Local Kubernetes Cluster"]
    Client --> Cluster
```

## Required Development Tools

The table below lists the tools this repository's build files and editor configuration assume are installed. Versions reflect what the repository's manifests and `pom.xml` files pin; install the closest available version from your platform's package manager.

| Tool | Why It Is Needed | Evidence In Repository |
|---|---|---|
| **JDK 25** | Compiles and runs all nine Maven modules under `openframe/services` | `pom.xml` sets `<java.version>25</java.version> and inherits `spring-boot-starter-parent` version `4.1.1` |
| **Maven** (or the Maven Wrapper if present) | Builds the multi-module Java project rooted at `pom.xml` | Root `pom.xml` declares `<packaging>pom</packaging>` with nine `<module>` entries |
| **Rust toolchain (`rustup`, `cargo`)** | Builds the `openframe-client` binary | `clients/openframe-client/Cargo.toml` defines the `openframe-client` binary crate, edition 2021 |
| **`rust-analyzer`** | Powers Rust editing, Clippy checks, and inlay hints | Referenced in `.vscode/settings.json` (`rust-analyzer.*` settings) |
| **LLDB debugger** | Required by the VS Code Rust launch configurations | `.vscode/launch.json` uses `"type": "lldb"` for every Rust debug configuration |
| **`cargo-watch`** (optional) | Enables the `rust-watch` background build task | `.vscode/tasks.json` task `rust-watch` runs `cargo watch -x run` |
| **Node.js and npm** | Runs the OpenFrame frontend dev server referenced by VS Code tasks and launch configs | `.vscode/tasks.json` task `start-vue` runs `npm run dev`; `.vscode/launch.json` configurations run `npm run dev` for `openframe-frontend` |
| **Docker** (or an OCI-compatible runtime) | Needed to build and run the container images referenced throughout `manifests/` | Chart values across `manifests/datasources` and `manifests/tenant` pull `ghcr.io/flamingo-stack/*` images |
| **kubectl and a local Kubernetes cluster** | Required to apply the Argo CD applications and Helm charts under `manifests/apps`, `manifests/platform`, and `manifests/datasources` | `manifests/apps/values.yaml` defines the Argo CD `argocd_app` entries that install platform, datasource, and tenant workloads |
| **Helm** | Installs/upgrades the charts under `manifests/datasources`, `manifests/platform`, and `manifests/tenant` | Each chart directory has its own `Chart.yaml` with `chart_dependency` entries (for example `manifests/datasources/kafka/Chart.yaml`, `manifests/tenant/Chart.yaml`) |
| **OpenFrame CLI** | External bootstrap tool for OpenFrame-specific workflows | Maintained separately at [flamingo-stack/openframe-cli](https://github.com/flamingo-stack/openframe-cli); see its [installation guide](https://github.com/flamingo-stack/openframe-cli#installation) and [documentation](https://github.com/flamingo-stack/openframe-cli/tree/main/docs) |

> The OpenFrame CLI is maintained in its own repository, not inside `openframe-oss-tenant`. Install it from [flamingo-stack/openframe-cli](https://github.com/flamingo-stack/openframe-cli) rather than looking for it in a local subdirectory.

### Java Toolchain Details

The root `pom.xml` inherits from `org.springframework.boot:spring-boot-starter-parent` version `4.1.1` and targets Java 25 (`<java.version>25</java.version>`). It also manages Spring Cloud `2025.1.3`, Lombok `1.18.48`, and several security-hardened dependency overrides (Jackson, Tomcat, BouncyCastle, and others) directly in `<dependencyManagement>`. Because annotation processing changed in modern JDKs, the `maven-compiler-plugin` configuration explicitly lists Lombok and `spring-boot-configuration-processor` as annotation processor paths — if your IDE's annotation processing is misconfigured, Lombok-generated code (getters, builders, `@Slf4j` loggers) will not resolve.

The nine Maven modules are:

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

Each module's own `pom.xml` (for example `openframe/services/openframe-api/pom.xml`) declares a `<relativePath>../../../pom.xml</relativePath>` back to the root, so always open the repository root — not an individual service directory — as your Maven project root in the IDE.

### Rust Toolchain Details

The Rust client lives at `clients/openframe-client` and is a thin binary (`src/main.rs`) over the `openframe-agent-lib` crate, pulled from `flamingo-stack/openframe-oss-lib` at tag `v0.0.5` as a git dependency in `Cargo.toml`. A standard `rustup`-managed toolchain with `cargo` is sufficient; the crate uses the 2021 edition.

```bash
# Build the client binary
cd clients/openframe-client
cargo build

# Run the test suite
cargo test

# Lint with Clippy (same check rust-analyzer runs on save)
cargo clippy
```

> The `main.rs` entry point requires `OPENFRAME_VERSION` at build time, consumed by the library's build script — set it before invoking a release build, for example `OPENFRAME_VERSION=0.0.0-dev cargo build --release`.

## IDE Recommendations And Setup

The repository ships a `.vscode` directory with `launch.json`, `tasks.json`, and `settings.json`, which strongly suggests **Visual Studio Code** as the primary supported editor for day-to-day development, with full support for Java, Rust, and Node.js debugging in one workspace.

### Visual Studio Code

Open the repository root in VS Code so the `.vscode` folder is picked up automatically. The provided configuration gives you:

- **Debug configurations** (`.vscode/launch.json`) for:
  - `OpenFrame Client Debug` / `OpenFrame Client Debug (Service Mode)` — LLDB debug builds of the Rust client, launched via the `rust-build` task, with `RUST_LOG=debug`, `RUST_BACKTRACE=1`, `OPENFRAME_DEV_MODE=true`.
  - `OpenFrame Client Release` — LLDB release build via `rust-build-release`, with `RUST_LOG=info`.
  - `OpenFrame Client Tests` — runs the Rust test binary via the `rust-test` task.
  - `Management Application`, `API Application`, `Client Application`, `Config Server Application`, `Stream Application`, `Gateway Application` — Java launch configurations pointing at each service's `mainClass` (for example `com.openframe.api.ApiApplication`), each run with `SPRING_PROFILES_ACTIVE=k8s`.
  - `OpenFrame Frontend with Local K8s Cluster`, `OpenFrame Frontend with Dev Configuration`, `OpenFrame Frontend with Stage Configuration`, `OpenFrame Frontend with Prod Configuration` — Node launch configs under `openframe/services/openframe-frontend`, each running `npm run dev` with a different `NEXT_PUBLIC_*` environment profile.

- **Build and utility tasks** (`.vscode/tasks.json`):
  - `rust-build` / `rust-build-release` — `cargo build` / `cargo build --release` inside `client` (the default build task).
  - `rust-test` — `cargo test` (the default test task).
  - `rust-watch` — `cargo watch -x run` as a background task.
  - `rust-check` / `rust-clippy` — `cargo check` / `cargo clippy`.
  - `deploy-client` — runs `./deploy.sh` from `client/scripts`.
  - `start-vue` — runs `npm run dev` for the UI dev server with a block of `VITE_*` environment variables.
  - `kill-port-4000` / `frontend-with-port-cleanup` — frees port 4000 (cross-platform: `lsof`/`fuser`/`netstat` variants) before the frontend launch configs start, so a stuck previous session does not block the new one.

- **Workspace settings** (`.vscode/settings.json`):
  - `files.eol: "\n"`, 2-space indentation (`editor.tabSize: 2`, `editor.insertSpaces: true`).
  - YAML schema associations for Argo Workflows manifests and a `toc.yml` schema, useful when editing files under `manifests/`.
  - Java settings: automatic build configuration updates, hot code replace, logical structure and static variables shown in the debugger.
  - Rust settings: `rust-analyzer.checkOnSave.command` set to `clippy`, all Cargo features enabled (`rust-analyzer.cargo.allFeatures`), inlay hints and code lenses enabled, and `editor.formatOnSave: true` for `[rust]` files with 4-space indentation.

> Because `.vscode/launch.json` references `${workspaceFolder}/client/target/...` paths for the Rust binaries while the Cargo crate itself lives at `clients/openframe-client`, confirm your workspace root and build output paths align before relying on the shipped debug configurations as-is.

#### Recommended Extensions

Given the languages and configuration present, install the following VS Code extensions:

| Extension | Purpose |
|---|---|
| **rust-analyzer** | Rust language support — the workspace settings configure it directly (`rust-analyzer.*` keys) |
| **CodeLLDB** | Provides the `lldb` debug adapter type used by every Rust launch configuration |
| **Extension Pack for Java** (includes Language Support for Java, Debugger for Java, Maven for Java, Test Runner for Java) | Required for the `java.*` settings (`java.debug.settings.hotCodeReplace`, `java.configuration.updateBuildConfiguration`, `java.autobuild.enabled`, `java.compile.nullAnalysis.mode`) and for the Java launch configurations to resolve `mainClass` and `projectName` |
| **YAML** (Red Hat) | Consumes the `yaml.schemas` mappings configured in `settings.json` for Argo Workflows and `toc.yml` files |
| **ESLint / Node.js tooling** | Supports the Node-based `openframe-frontend` launch configurations and `start-vue` task |

### Alternative IDEs

If you prefer **IntelliJ IDEA** for the Java modules, open the repository root `pom.xml` as a Maven project; IntelliJ will discover the nine service modules automatically through their parent/relativePath relationships. Ensure the project SDK is set to Java 25 and that annotation processing is enabled (IntelliJ enables it by default, but verify Lombok support is installed since the module relies on Lombok-generated code such as `@Slf4j`).

For Rust-only work, any `rust-analyzer`-compatible editor (JetBrains RustRover, Neovim with the LSP client) works, but you will need to replicate the Cargo build/test/clippy commands from `.vscode/tasks.json` manually since those are VS Code-specific task definitions.

## Environment Variables For Development

Environment variables in this repository fall into three groups: Rust client runtime variables (set via VS Code launch configs), frontend/UI variables (set via VS Code launch configs and tasks), and Spring service configuration keys (set via `configs/base/*.yml`, consumed through Spring Cloud Config).

### Rust Client Variables

These are set directly in `.vscode/launch.json` for each debug/release configuration:

| Variable | Example Value | Purpose |
|---|---|---|
| `RUST_LOG` | `debug` (debug builds) / `info` (release) | Controls Rust log verbosity |
| `RUST_BACKTRACE` | `1` | Enables backtraces on panic (debug and test configs only) |
| `OPENFRAME_DEV_MODE` | `true` | Signals the client to run in development mode |
| `OPENFRAME_LOG_DIR` | `${workspaceFolder}/client/logs` | Directory where the client writes its logs |

### Spring Service Variables (`SPRING_PROFILES_ACTIVE`)

Every Java launch configuration in `.vscode/launch.json` sets:

```json
"env": { "SPRING_PROFILES_ACTIVE": "k8s" },
"vmArgs": "-Dspring.profiles.active=k8s"
```

This activates the `k8s` Spring profile for local debugging of `ApiApplication`, `ClientApplication`, `ConfigServerApplication`, `StreamApplication`, `GatewayApplication`, and `ManagementApplication`. Services pick up shared configuration from `configs/base/application.yml` and per-service overrides such as `configs/base/openframe-api.yml`, `configs/base/openframe-client.yml`, `configs/base/openframe-external-api.yml`, `configs/base/openframe-gateway.yml`, `configs/base/openframe-management.yml`, and `configs/base/openframe-stream.yml`.

Each service's own `src/main/resources/application.yml` (for example `openframe/services/openframe-api/src/main/resources/application.yml`) imports configuration from the Config Server:

```yaml
spring:
  config:
    import: "optional:configserver:${SPRING_CONFIG_URL:http://openframe-config.microservices.svc.cluster.local:8888}"
```

`SPRING_CONFIG_URL` is the environment variable to override when the Config Server is reachable at a different host/port than the in-cluster default — useful when port-forwarding or using Telepresence during local development.

### Shared Spring Configuration Keys

`configs/base/application.yml` defines properties shared by every Java service. These are not all individually exported as shell environment variables, but several read overrides from the environment (noted below) and all are relevant when running services locally against forwarded or local datasources:

| Property | Environment Override | Default | Purpose |
|---|---|---|---|
| `spring.mongodb.uri` | — | `mongodb://openframe:password123456789@mongodb-0.mongodb.datasources.svc.cluster.local:27017/openframe?authSource=admin&...` | Mongo connection string (Spring Boot 4 services) |
| `spring.data.redis.cluster.nodes` | `REDIS_CLUSTER_NODES` | `redis-cluster-0.redis-cluster-headless.datasources.svc.cluster.local:6379,...` | Redis Cluster node list |
| `spring.data.cassandra.contact-points` | — | `cassandra.datasources.svc.cluster.local` | Cassandra contact point |
| `SPRING_CONFIG_URL` | `SPRING_CONFIG_URL` | `http://openframe-config.platform.svc.cluster.local:8888` | Used to fetch the shared Logback XML configuration |
| `RELEASE_VERSION` | `RELEASE_VERSION` | `v1` | Appended to the Actuator management base path |
| `ENCRYPTION_PASSWORD` | `ENCRYPTION_PASSWORD` | A pre-set default value | Secret-encryption password — override this in any non-local environment |
| `ENCRYPTION_SALT` | `ENCRYPTION_SALT` | A pre-set default value | Secret-encryption salt — override this in any non-local environment |
| `OPENFRAME_CLUSTER_ID` | `OPENFRAME_CLUSTER_ID` | `cluster-id` | Identifies the cluster for presence/delivery features |

> `ENCRYPTION_PASSWORD` and `ENCRYPTION_SALT` ship with placeholder defaults in `configs/base/application.yml` for local convenience only. Refer to your environment configuration for the values used outside local development; never commit production secrets to these files.

Service-specific datasource routing (also read from `configs/base/*.yml`) includes Kafka and NATS endpoints, for example in `configs/base/openframe-api.yml`:

```yaml
spring:
  oss-tenant:
    kafka:
      bootstrap-servers: kafka.datasources.svc.cluster.local
nats:
  spring:
    server: nats.datasources.svc.cluster.local
```

The gateway's routing table lives in `configs/base/openframe-gateway.yml` and maps `/sas/**`, `/api-docs/**`, `/api/**`, `/clients/**`, and `/**` to the authorization server, external API, API, client service, and frontend respectively — useful to know when configuring local reverse-proxy or Telepresence intercepts.

### Frontend / UI Variables

The frontend launch configurations and the `start-vue` VS Code task set these variables (values shown are illustrative of the format used, not fixed defaults you should assume in every environment):

| Variable | Set By | Purpose |
|---|---|---|
| `NODE_ENV` | Launch config | `development` for local dev server runs |
| `PORT` | Launch config | Port for the Next.js dev server (`4000`) |
| `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_GRAPHQL_ENDPOINT`, `NEXT_PUBLIC_WS_ENDPOINT` | Launch config | REST, GraphQL, and WebSocket endpoints the frontend calls |
| `NEXT_PUBLIC_APP_TYPE`, `NEXT_PUBLIC_APP_MODE` | Launch config | Distinguishes `openframe` vs `saas-tenant` application modes across the four frontend launch profiles |
| `NEXT_PUBLIC_CLIENT_ID`, `NEXT_PUBLIC_CLIENT_SECRET` | Launch config | OAuth client credentials used by the frontend during local debugging |
| `NEXT_PUBLIC_ENABLE_DEV_TICKET_OBSERVER`, `NEXT_PUBLIC_AUTH_CHECK_INTERVAL` | Launch config (dev/stage/prod profiles) | Developer-only ticket observer toggle and auth polling interval |
| `NEXT_PUBLIC_TENANT_HOST_URL`, `NEXT_PUBLIC_SHARED_HOST_URL` | Launch config (dev/stage/prod profiles) | Tenant and shared host URLs that differ per environment profile |
| `NEXT_PUBLIC_FEATURE_ORG_IMAGES` | Launch config | Feature flag for organization image support |
| `VITE_API_URL`, `VITE_GATEWAY_URL`, `VITE_CLIENT_ID`, `VITE_CLIENT_SECRET`, `VITE_GRAFANA_URL` | `start-vue` task | Vite-based dev server configuration for `openframe-ui`, including the API, gateway, and Grafana endpoints |

> Treat every `*_SECRET` value shown in `.vscode/launch.json` and `.vscode/tasks.json` as a local-development placeholder. Refer to your environment configuration for real credentials in any shared or production environment.

## Editor Extensions And Plugins Summary

Collecting the extension recommendations into one checklist for a fresh VS Code setup:

1. **rust-analyzer** — language server, Clippy-on-save, inlay hints (configured in `.vscode/settings.json`).
2. **CodeLLDB** — satisfies the `"type": "lldb"` debugger referenced by every Rust configuration in `.vscode/launch.json`.
3. **Extension Pack for Java** — satisfies `java.debug.settings.*`, `java.configuration.updateBuildConfiguration`, `java.autobuild.enabled`, and `java.compile.nullAnalysis.mode` in `.vscode/settings.json`, and is required to resolve the `mainClass`/`projectName` fields in the Java launch configurations.
4. **YAML (Red Hat)** — applies the `yaml.schemas` mapping for Argo Workflows and `toc.yml`, useful across `manifests/` and any `toc.yml` table-of-contents files.
5. **A Node/TypeScript extension bundle** — supports debugging and running the `openframe-frontend` and `openframe-ui` dev servers referenced by the launch configurations and the `start-vue` task.

## Validating Your Setup

After installing the tools above, confirm each toolchain independently before attempting a full local cluster run (covered in [Local Development](./local-development.md)):

```bash
# Confirm JDK 25 is active
java -version

# Build the Java multi-module project from the repository root
mvn -q -pl openframe/services/openframe-config -am compile

# Confirm Rust toolchain and build the client
cd clients/openframe-client
cargo check
cd -
```

If the Maven compile fails with missing Lombok-generated methods, check that annotation processing is enabled in your IDE and that it recognizes the `maven-compiler-plugin` annotation processor paths declared in the root `pom.xml`. If `cargo check` fails to resolve `openframe-agent-lib`, confirm your network access to `https://github.com/flamingo-stack/openframe-oss-lib.git` (the Cargo git dependency pinned at tag `v0.0.5`).

## Where To Go Next

- For a first orientation to the platform and its goals, see [Introduction](../../getting-started/introduction.md).
- For the full list of accounts, access, and prerequisites before you start, see [Prerequisites](../../getting-started/prerequisites.md).
- For the fastest path to a running local environment, see [Quick Start](../../getting-started/quick-start.md).
- For your first guided walkthrough after setup, see [First Steps](../../getting-started/first-steps.md).
- For running services against a local Kubernetes cluster, datasources, and the gateway, see [Local Development](./local-development.md).
- For the system-wide architecture this environment supports, see the [Architecture Overview](../architecture/README.md).
- For security practices to follow while developing locally, see [Security](../security/README.md).
- For how to run the test suites referenced by the `rust-test` task and the Maven `spring-boot-starter-test` dependency, see [Testing](../testing/README.md).
- For pull request and contribution conventions, see [Contributing Guidelines](../contributing/guidelines.md).

Questions about setup that are not answered here are best raised in the [OpenMSP Slack community](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA) — this project does not use GitHub Issues or Discussions for support.
