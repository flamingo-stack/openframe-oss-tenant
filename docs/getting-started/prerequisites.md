## Overview

OpenFrame OSS Tenant is a polyglot service repository: Java/Spring Boot microservices (built with Maven, JDK 25), a Rust client agent (built with Cargo), and Kubernetes/Helm manifests deployed through Argo CD. Before you build, run, or deploy anything from this repository, your workstation needs the toolchain below.

This page lists what to install, how to verify each tool, the accounts you need, and the environment variables the services expect at runtime. It does not walk through cloning or starting the stack — that belongs in [Quick Start](./quick-start.md) and [First Steps](./first-steps.md).

> **Scope note:** This repository does not define automated bootstrap scripts, a CLI installer, or a `docker-compose` file of its own (`get_repo_ecosystem` and the verified repository facts confirm no `dockerComposeFiles` or `cliFiles` are present here). Local orchestration scripts referenced in the shell-script index (for example `manifests/datasources/mongodb/scripts/mongo-init.sh`) run **inside** the Kubernetes pods defined by the Helm charts, not on your workstation.

## Required Software and Versions

| Tool | Minimum / Pinned Version | Why It Is Needed | Source of Truth |
|---|---|---|---|
| Java (JDK) | 25 | Compiles and runs all `openframe-*` Spring Boot services | `<java.version>25</java.version>` in `pom.xml` |
| Maven | 3.9+ (wrapped by the `spring-boot-starter-parent` build) | Builds the multi-module Maven reactor (`pom.xml` lists 9 service modules) | `pom.xml` |
| Rust toolchain (`rustc`/`cargo`) | Edition 2021 | Builds the `openframe-client` Rust agent binary | `clients/openframe-client/Cargo.toml` |
| Docker | Recent stable release with BuildKit | Builds service images (`Dockerfile` for each service uses `--mount=type=secret`) and runs local containers | `openframe/services/*/Dockerfile` |
| kubectl | Matching your target cluster's minor version | Applies/inspects manifests under `manifests/` | `manifests/` directory structure |
| Helm | 3.x | Installs/upgrades the charts under `manifests/datasources`, `manifests/platform`, `manifests/tenant` | `Chart.yaml` files across `manifests/*` |
| Argo CD (cluster-side) | Compatible with `argocd_app` resources | Reconciles the `app-of-apps` chart and its managed applications | `manifests/apps/values.yaml` |
| Git | Any recent version | Clones the repository and the Maven settings reference GitHub-hosted artifacts | `.mvn/settings.xml` reference in Dockerfiles |
| GNU Bash | 4+ | Runs the datasource init/readiness scripts inside containers (reference only; not run on host) | `manifests/datasources/mongodb/scripts/*.sh` |

> `nodejs`/`npm` are **not** required for this repository: the verified repository facts show no `packageJsonPath` and empty `dependencies`/`devDependencies` objects — this is a backend/service repository, not a frontend one.

### Spring Boot and Build Metadata

These are not separately installed but pin the Java build and matter when diagnosing build failures:

| Property | Value | Defined In |
|---|---|---|
| `spring-boot.version` | 4.1.1 | `pom.xml` |
| `spring-cloud.version` | 2025.1.3 | `pom.xml` |
| `openframe.libs.version` | 7.0.11 | `pom.xml` (pins all `com.openframe.oss:*` artifacts from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)) |
| `lombok.version` | 1.18.48 | `pom.xml` (annotation processor; JDK 23+ requires it explicitly listed, per the `pom.xml` comment) |

## System Requirements

| Resource | Guidance | Rationale |
|---|---|---|
| CPU | 4+ cores recommended for a local build | Nine Maven modules compile in a single reactor build (`pom.xml` `<modules>`), plus a Rust crate |
| Memory | 8 GB minimum, 16 GB+ recommended | The deployed stack includes MongoDB, Redis Cluster (3 nodes), Cassandra, Kafka, Zookeeper, Pinot, NATS, and Debezium Connect simultaneously (see `manifests/datasources/*`) |
| Disk | 20 GB+ free | Maven/Cargo dependency caches, Docker image layers, and multiple datastore volumes |
| Operating System | Linux, macOS, or Windows with a container runtime | Dockerfiles use `eclipse-temurin:25-jdk-alpine-3.23` / `eclipse-temurin:25-jre-alpine-3.23` base images, which build on any Docker-capable host |
| Kubernetes cluster | A cluster you can target with `kubectl`/Helm/Argo CD | All deployable manifests (`manifests/apps`, `manifests/platform`, `manifests/datasources`, `manifests/tenant`) assume a Kubernetes target, not bare Docker |
| Network egress | Access to `ghcr.io` and GitHub | Base images and published artifacts are pulled from `ghcr.io/flamingo-stack/...` and `ghcr.io/flamingo-stack/registry/...` namespaces |

## Account and Access Requirements

| Requirement | Purpose |
|---|---|
| GitHub account with access to `flamingo-stack/openframe-oss-tenant` | Clone the repository and open pull requests |
| GitHub personal access token (`GITHUB_TOKEN`) | Every service `Dockerfile` mounts a `GITHUB_TOKEN` build secret (`--mount=type=secret,id=GITHUB_TOKEN`) to authenticate Maven against GitHub-hosted dependencies during `mvn clean package` |
| `GITHUB_ACTOR` build argument | Each `Dockerfile` declares `ARG GITHUB_ACTOR`, used alongside the token for GitHub Package authentication during the Maven build stage |
| Read access to `ghcr.io/flamingo-stack/*` and `ghcr.io/flamingo-stack/registry/*` | Pull base and datastore images referenced throughout `manifests/*/values.yaml` |
| Access to a Kubernetes cluster (kubeconfig) | Required to apply or let Argo CD reconcile anything under `manifests/` |
| OpenMSP Slack membership | This project does not use GitHub Issues or Discussions for support; join via the [OpenMSP Slack invite](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA) |

> Do not commit a `GITHUB_TOKEN` or `.mvn/settings.xml` secret into the repository. Refer to your environment configuration or your CI secret store for how these values are supplied.

## Environment Variables

The following variables are read directly by application and datasource configuration in this repository. Values shown are the configured defaults; override them for your own environment rather than editing the shared YAML in place.

| Variable | Default (if any) | Used By | Defined In |
|---|---|---|---|
| `SPRING_CONFIG_URL` | `http://openframe-config.microservices.svc.cluster.local:8888` (per-service) / `http://openframe-config.platform.svc.cluster.local:8888` (shared logging) | Points each service at the OpenFrame Config server | `openframe/services/*/src/main/resources/application.yml`, `configs/base/application.yml` |
| `REDIS_CLUSTER_NODES` | Three `redis-cluster-*.redis-cluster-headless.datasources.svc.cluster.local:6379` endpoints | Redis Cluster node discovery | `configs/base/application.yml` |
| `OPENFRAME_CLUSTER_ID` | `cluster-id` | Identifies the deployed cluster to shared services | `configs/base/application.yml` |
| `ENCRYPTION_PASSWORD` | A placeholder value in the shared config | Encrypts sensitive fields at rest | `configs/base/application.yml` |
| `ENCRYPTION_SALT` | A placeholder value in the shared config | Paired salt for `ENCRYPTION_PASSWORD` | `configs/base/application.yml` |
| `RELEASE_VERSION` | `v1` | Builds the management-endpoint base path (`/management/${RELEASE_VERSION}`) | `configs/base/application.yml` |
| `OPENFRAME_VERSION` | `0.0.0-dev` | Consumed by `openframe-agent-lib`'s build script; required (the build panics if unset) when building the Rust client | `clients/openframe-client/Makefile` |
| `TARGET` | unset | Optional Cargo cross-compilation target triple | `clients/openframe-client/Makefile` |
| `GITHUB_TOKEN` | none (must be supplied) | Maven/Docker build-time authentication secret | `openframe/services/*/Dockerfile` |
| `GITHUB_ACTOR` | none (must be supplied) | Docker build argument for GitHub authentication | `openframe/services/*/Dockerfile` |
| `MONGO_INITDB_ROOT_USERNAME` / `MONGO_INITDB_ROOT_PASSWORD` | required (scripts fail fast if unset) | Bootstraps the MongoDB replica set admin user | `manifests/datasources/mongodb/scripts/mongo-init.sh`, `manifests/datasources/mongodb-meshcentral/scripts/meshcentral-mongodb-init.sh` |
| `MONGO_INITDB_DATABASE` | `meshcentral` (MeshCentral instance) / required (primary instance) | Target database created during MongoDB initialization | `manifests/datasources/mongodb/scripts/mongo-init.sh`, `manifests/datasources/mongodb-meshcentral/scripts/meshcentral-mongodb-init.sh` |
| `MONGO_APP_USERNAME` / `MONGO_APP_PASSWORD` | required | Application-level MongoDB user created during init, and used by the readiness probe | `manifests/datasources/mongodb/scripts/mongo-init.sh`, `manifests/datasources/mongodb/scripts/readiness-command.sh` |
| `MONGODB_PORT` | `27017` | Port used by MongoDB readiness and init scripts | `manifests/datasources/mongodb-meshcentral/scripts/*.sh` |
| `KUBERNETES_SERVICE_HOST` | set automatically inside a pod | Detected by the MeshCentral MongoDB init script to compute the in-cluster FQDN | `manifests/datasources/mongodb-meshcentral/scripts/meshcentral-mongodb-init.sh` |
| `SERVICE_NAME` | `meshcentral-mongodb` | Used to build the MeshCentral MongoDB replica-set FQDN in Kubernetes | `manifests/datasources/mongodb-meshcentral/scripts/meshcentral-mongodb-init.sh` |
| `NAMESPACE` | `datasources` | Namespace segment of the in-cluster FQDN for MeshCentral MongoDB | `manifests/datasources/mongodb-meshcentral/scripts/meshcentral-mongodb-init.sh` |

> These variables are consumed by containers running inside Kubernetes (service pods and datasource init containers), not by your shell directly — except `GITHUB_TOKEN`, `GITHUB_ACTOR`, `OPENFRAME_VERSION`, and `TARGET`, which you supply when running a local Docker build or the Rust client `Makefile`. Check `` `$OPENFRAME_VERSION` `` and `` `$GITHUB_TOKEN` `` are set before invoking the Maven or Cargo builds described in [Quick Start](./quick-start.md).

## Verification Commands

Run the following checks before proceeding to [Quick Start](./quick-start.md). Each command should succeed and report a version that satisfies the table above.

```bash
# Java: confirm JDK 25 is active
java -version

# Maven: confirm the build tool is available
mvn -version

# Rust toolchain: confirm cargo is available
cargo --version
rustc --version

# Docker: confirm the daemon is reachable and BuildKit is usable
docker version
docker buildx version

# kubectl: confirm cluster connectivity
kubectl version --client
kubectl cluster-info

# Helm: confirm the chart tool is installed
helm version

# Git: confirm version control is available
git --version
```

To validate that your GitHub credentials are ready for a local Maven/Docker build of any service (for example `openframe-api`), confirm the two build-time variables are exported before invoking Docker:

```bash
echo "GITHUB_ACTOR is set: ${GITHUB_ACTOR:+yes}"
echo "GITHUB_TOKEN is set: ${GITHUB_TOKEN:+yes}"
```

To validate the Rust client toolchain and its required build variable:

```bash
cd clients/openframe-client
OPENFRAME_VERSION=0.0.0-dev cargo build --release --locked
```

A missing `` `$OPENFRAME_VERSION` `` causes the build script in `openframe-agent-lib` to panic, so confirm it is exported (the `Makefile` defaults it to `0.0.0-dev` when invoked through `make build`).

To confirm you can reach the container registry used by this repository's release workflow:

```bash
docker pull ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-config:latest
```

A successful pull confirms registry access; an authentication error means your GitHub credentials or registry login need to be configured first.

## Next Steps

Once every verification command above succeeds and you have confirmed access to a Kubernetes cluster and the `ghcr.io/flamingo-stack` registry namespace, continue to [Quick Start](./quick-start.md) to build and deploy the platform, then [First Steps](./first-steps.md) to validate the running stack. For a deeper look at how the services and datasources fit together, see the [Ecosystem Reference](../reference/architecture/ecosystem.md) and the [Architecture Overview](../reference/architecture/README.md).
