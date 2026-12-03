# Prerequisites

This page lists what you need installed, configured, and accessible before working with the OpenFrame OSS Tenant repository ([flamingo-stack/openframe-oss-tenant](https://github.com/flamingo-stack/openframe-oss-tenant)). OpenFrame OSS Tenant is a polyglot service repository (bash, Java, Rust) that assembles Spring Boot applications, a Rust client agent, Helm/Argo CD manifests, and release automation for the OpenFrame tenant platform. It builds on shared modules published by [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) (pinned at version `7.0.11` for Maven artifacts and `v0.0.5` for the Rust `openframe_agent_lib` crate). For the broader system picture, see [Introduction](./introduction.md).

> **Note on scope:** This repository has no recorded downstream consumers in the code graph (coverage is `partial`, so this is not proof nothing depends on it — just that the indexed graph records none). Treat it as the deployable tenant composition layer sitting on top of OpenFrame OSS Library.

## Required Software And Versions

The root [`pom.xml`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/pom.xml) pins the JVM toolchain and the Spring ecosystem; [`clients/openframe-client/Cargo.toml`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/clients/openframe-client/Cargo.toml) and its [`Makefile`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/clients/openframe-client/Makefile) pin the Rust toolchain for the client agent. Dockerfiles across the services (for example [`openframe/services/openframe-api/Dockerfile`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-api/Dockerfile)) confirm the JDK/JRE base image versions used for builds and runtime.

| Tool / Runtime | Required Version | Why | Source |
|---|---|---|---|
| Java (JDK) | 25 | Compiles and runs every Spring Boot service module | `pom.xml` (`<java.version>25</java.version>`) |
| Maven | Any version compatible with the `spring-boot-starter-parent` 4.1.1 parent POM | Builds the multi-module Java project (`mvn clean package`) | `pom.xml`, service Dockerfiles (`apk add --no-cache maven`) |
| Rust toolchain (`cargo`) | Edition 2021 | Builds the `openframe-client` Rust binary (thin wrapper over `openframe-agent-lib`) | `clients/openframe-client/Cargo.toml` |
| Docker (BuildKit-enabled) | Any recent version supporting `--mount=type=secret` | Builds service container images; Dockerfiles use BuildKit secret mounts for `GITHUB_TOKEN` | `openframe/services/*/Dockerfile` |
| kubectl / Helm | Compatible with Kubernetes manifests under `manifests/` | Deploys platform, datasource, and tenant Helm charts | `manifests/datasources/*/Chart.yaml`, `manifests/platform/*/Chart.yaml`, `manifests/tenant/Chart.yaml` |
| Argo CD | Compatible with the `argocd_app` definitions | Syncs `manifests/apps` application-of-applications into platform, datasources, and tenant waves | `manifests/apps/values.yaml` |
| `mongosh` | Compatible with MongoDB 7.0.40 / 8.0.29 | Used by the MongoDB and MeshCentral MongoDB init/readiness scripts | `manifests/datasources/mongodb/scripts/*.sh`, `manifests/datasources/mongodb-meshcentral/scripts/*.sh` |

Base runtime images referenced by the service Dockerfiles (for local parity, not something you install directly):

| Image | Version | Used By |
|---|---|---|
| `eclipse-temurin` (JDK, build stage) | `25-jdk-alpine-3.23` | All `openframe-*` Java service Dockerfiles |
| `eclipse-temurin` (JRE, runtime stage) | `25-jre-alpine-3.23` | All `openframe-*` Java service Dockerfiles |

Key datastore and messaging versions the platform expects at runtime (you do not install these locally unless running the full stack yourself; they are delivered via the Helm charts under `manifests/datasources/`):

| Datastore / Broker | Version | Chart Path |
|---|---|---|
| MongoDB (shared) | `7.0.40` | `manifests/datasources/mongodb/values.yaml` |
| MongoDB (MeshCentral) | `8.0.29` | `manifests/datasources/mongodb-meshcentral/values.yaml` |
| MySQL (Fleet MDM) | `8.0.46` | `manifests/datasources/mysql-fleetmdm/values.yaml` |
| Cassandra | `5.0.5-debian-12-r7` | `manifests/datasources/cassandra/values.yaml` |
| Kafka | `4.0.0-debian-12-r10` | `manifests/datasources/kafka/values.yaml` |
| NATS | `2.10-alpine` | `manifests/datasources/nats/values.yaml` |
| Redis Cluster | `7.4.2-debian-12-r2` | `manifests/datasources/redis-cluster/values.yaml` |
| Apache Pinot | `1.4.0` | `manifests/datasources/pinot/values.yaml` |
| Zookeeper | `3.9.3-debian-12-r22` | `manifests/datasources/zookeeper/values.yaml` |
| Debezium Connect | `3.3.2` | `manifests/datasources/debezium-connect/values.yaml` |

> These datastore versions are declarative facts from the Helm `values.yaml` files, not a local-install checklist — the data tier is expected to run inside the cluster via the charts in `manifests/datasources/`, not on your workstation.

## System Requirements

- **Architecture:** Dockerfiles use `--platform=$BUILDPLATFORM` multi-stage builds, so builds can run on both amd64 and arm64 hosts.
- **Disk space:** A full Maven multi-module build (nine service modules under `openframe/services/`) plus Docker image layers for each service requires sufficient local disk for Maven's `.m2` repository cache and Docker image storage.
- **Memory:** Running the full tenant stack (nine Java services, Kafka, Zookeeper, Cassandra, MongoDB ×2, MySQL, Redis Cluster, NATS, Pinot) is resource-intensive; a single-node Kubernetes cluster intended for this should be sized generously in CPU and RAM before attempting an `argocd_app` sync of `manifests/apps`.
- **Kubernetes cluster:** A working cluster is required for anything beyond compiling code — the repository's deployment model is Argo CD application-of-applications (`manifests/apps/values.yaml`) driving platform (wave 0), datasources (wave 0), and tenant applications on top of a namespace wave (wave -1).
- **Ingress:** The platform expects an `ingress-nginx` controller (`manifests/platform/ingress-nginx`) to be installed as part of the platform wave.

## Account / Access Requirements

- **GitHub access to `flamingo-stack/openframe-oss-tenant`:** needed to clone the repository and, if contributing, to open branches (the project does not use GitHub Issues or Discussions — see [Guidelines](../development/contributing/guidelines.md)).
- **GitHub Container Registry (GHCR) read access:** every service image and Helm chart in the delivery chain is published to `ghcr.io/flamingo-stack/...` (for example `ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-api`), and third-party images are mirrored through `ghcr.io/flamingo-stack/registry/...`. Pulling these during local or cluster deployment requires registry access.
- **`GITHUB_TOKEN` with package/read scope:** the Java Dockerfiles mount this token as a BuildKit secret (`--mount=type=secret,id=GITHUB_TOKEN`) and export it before invoking Maven, which reads `.mvn/settings.xml` to authenticate against GitHub-hosted Maven coordinates for the `com.openframe.oss` artifacts published by OpenFrame OSS Library.
- **OpenMSP Slack community access:** the project does not use GitHub Issues/Discussions for support or questions; join via [openmsp.ai](https://www.openmsp.ai/) or the [Slack invite link](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA).
- **OpenFrame CLI (external repository):** if your workflow uses the OpenFrame CLI tooling, it is maintained separately at [flamingo-stack/openframe-cli](https://github.com/flamingo-stack/openframe-cli); follow its own [installation instructions](https://github.com/flamingo-stack/openframe-cli#installation) rather than expecting it inside this repository.
- **Kubernetes cluster credentials:** a `kubeconfig` with permission to create namespaces, install Argo CD applications, and manage the `platform`, `datasources`, and `tenant` namespaces referenced throughout `manifests/`.

## Environment Variables

Configuration is layered: shared defaults live in [`configs/base/application.yml`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/configs/base/application.yml), service-specific overrides live in `configs/base/openframe-*.yml`, and datastore init scripts under `manifests/datasources/*/scripts/` read their own required variables.

### Shared Application Configuration (`configs/base/application.yml`)

| Variable | Purpose | Default (if any) |
|---|---|---|
| `REDIS_CLUSTER_NODES` | Redis Cluster node list for `spring.data.redis.cluster.nodes` | `redis-cluster-0.redis-cluster-headless.datasources.svc.cluster.local:6379,...` (3 nodes) |
| `SPRING_CONFIG_URL` | Base URL of the Config Server, used both for logging config fetch and `spring.config.import` in each service | `http://openframe-config.platform.svc.cluster.local:8888` (logging) / `http://openframe-config.microservices.svc.cluster.local:8888` (service `spring.config.import`) |
| `ENCRYPTION_PASSWORD` | Password used for `security.encryption.password` | has an in-repo fallback default — override it for any non-local environment |
| `ENCRYPTION_SALT` | Salt used for `security.encryption.salt` | has an in-repo fallback default — override it for any non-local environment |
| `OPENFRAME_CLUSTER_ID` | Logical cluster identifier (`openframe.cluster-id`), also used to suffix the Kafka Streams application ID | `cluster-id` |
| `RELEASE_VERSION` | Path segment for the Actuator management base path | `v1` |

> The shared config file embeds a default MongoDB connection string with inline credentials for local/dev use. Treat this as a non-production default: supply your own MongoDB URI and credentials through your deployment's secret management rather than relying on the value baked into `configs/base/application.yml`.

### MongoDB Init Scripts (`manifests/datasources/mongodb/scripts/`, `manifests/datasources/mongodb-meshcentral/scripts/`)

These are required (the scripts fail fast with `: "${VAR:?Required}"` if unset):

| Variable | Purpose |
|---|---|
| `MONGO_INITDB_ROOT_USERNAME` | Root administrator username for MongoDB initialization |
| `MONGO_INITDB_ROOT_PASSWORD` | Root administrator password for MongoDB initialization |
| `MONGO_INITDB_DATABASE` | Target database created during initialization |
| `MONGO_APP_USERNAME` | Application-level MongoDB user created during init (shared `mongodb` datasource only) |
| `MONGO_APP_PASSWORD` | Password for the application-level MongoDB user |

Optional, with defaults baked into the scripts:

| Variable | Default | Used By |
|---|---|---|
| `MONGODB_PORT` | `27017` | `meshcentral-mongodb-init.sh`, `meshcentral-readiness-command.sh` |
| `SERVICE_NAME` | `meshcentral-mongodb` | `meshcentral-mongodb-init.sh` (Kubernetes FQDN construction) |
| `NAMESPACE` | `datasources` | `meshcentral-mongodb-init.sh` (Kubernetes FQDN construction) |
| `MONGODB_HOST` | `127.0.0.1` | `meshcentral-readiness-command.sh` |

### Rust Client Build (`clients/openframe-client/Makefile`)

| Variable | Purpose | Default |
|---|---|---|
| `OPENFRAME_VERSION` | Consumed by `openframe-agent-lib`'s build script (`build.rs`); the build **panics if unset** when invoked outside the Makefile's defaults | `0.0.0-dev` (set by the Makefile) |
| `CARGO` | Override the `cargo` binary used by the Makefile targets | `cargo` |
| `TARGET` | Optional cross-compilation target triple | unset |

### Docker Build-Time Secrets

| Variable / Secret | Purpose | Where Used |
|---|---|---|
| `GITHUB_TOKEN` (BuildKit secret, id `GITHUB_TOKEN`) | Authenticates Maven against GitHub-hosted package coordinates during `mvn clean package` | Every `openframe/services/*/Dockerfile` |
| `GITHUB_ACTOR` (build arg) | Passed into the build stage for GitHub authentication context | Every `openframe/services/*/Dockerfile` |

## Verification Commands

Run these after installing prerequisites to confirm your toolchain is ready, before attempting a build.

```bash
# Java and Maven
java -version
mvn -version

# Rust toolchain
cargo --version
rustc --version

# Docker with BuildKit (required for the --mount=type=secret Dockerfiles)
docker --version
docker buildx version

# Kubernetes and Helm
kubectl version --client
helm version

# Argo CD CLI (if managing the app-of-apps directly)
argocd version --client

# mongosh (needed to exercise the MongoDB init/readiness scripts manually)
mongosh --version
```

Verify the Java multi-module project resolves and compiles (requires `GITHUB_TOKEN` to be exported so Maven can reach the `com.openframe.oss` coordinates per `.mvn/settings.xml`):

```bash
export GITHUB_TOKEN=<your-token>
mvn -U -pl openframe/services/openframe-api -am \
  --batch-mode --no-transfer-progress \
  -Dmaven.javadoc.skip=true -Dmaven.test.skip=true \
  clean package
```

Verify the Rust client builds (the `Makefile` sets `OPENFRAME_VERSION` for you):

```bash
cd clients/openframe-client
make build
```

Lint the Rust client before submitting changes (also defined in the `Makefile`):

```bash
cd clients/openframe-client
make lint
```

Verify a service Docker image builds locally (example: `openframe-api`), supplying the GitHub token as a BuildKit secret:

```bash
echo "$GITHUB_TOKEN" > /tmp/gh_token
DOCKER_BUILDKIT=1 docker build \
  --secret id=GITHUB_TOKEN,src=/tmp/gh_token \
  -f openframe/services/openframe-api/Dockerfile .
```

Verify cluster access and namespaces exist before an Argo CD sync:

```bash
kubectl cluster-info
kubectl get ns platform datasources tenant
```

## Important Build Policy To Know Before You Start

Two active repository rules affect how you should build against OpenFrame OSS Library while developing locally:

- **Local 999-SNAPSHOT handshake (`OFJAVA-036`):** when changing a shared library such as `openframe-oss-lib`, install it locally as `999-SNAPSHOT` (`mvn -pl <modules> -am clean install -DskipTests` in the library repo) and point this repository's `openframe.libs.version` property at `999-SNAPSHOT` for local compilation (`mvn -pl openframe/services/<svc> -am compile -DskipTests`). Do not publish a new snapshot release, rewrite the dependency coordinate, or commit a version bump for this local workflow.
- **Centralized library versions (`OPENFRAM-004-15`, `OPENFRAM-006-7`, `OPENFRAM-008-16`):** every `com.openframe.oss` artifact version must come from the root `pom.xml`'s `${openframe.libs.version}` property (currently `7.0.11`). Child module POMs under `openframe/services/` must not declare a `<version>` for these coordinates.

Keep these in mind once you move from "is my environment ready" into actual development; see [Setting Up Your Environment](../development/setup/environment.md) and [Local Development](../development/setup/local-development.md) for the full workflow built on top of these prerequisites.

[![Getting Started with OpenFrame - Organization Setup Basics](https://img.youtube.com/vi/-_56_qYvMWk/maxresdefault.jpg)](https://www.youtube.com/watch?v=-_56_qYvMWk)
