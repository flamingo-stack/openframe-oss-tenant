
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shdrojejslhgnojzkzak.supabase.co/storage/v1/object/public/public/doc-orchestrator/logos/1771371901777-lc3cse-logo-openframe-full-dark-bg.png">
    <source media="(prefers-color-scheme: light)" srcset="https://shdrojejslhgnojzkzak.supabase.co/storage/v1/object/public/public/doc-orchestrator/logos/1771372526604-k3y1w-logo-openframe-full-light-bg.png">
    <img alt="OpenFrame" src="https://shdrojejslhgnojzkzak.supabase.co/storage/v1/object/public/public/doc-orchestrator/logos/1771372526604-k3y1w-logo-openframe-full-light-bg.png" width="400">
  </picture>
</div>

<p align="center">
  <a href="LICENSE.md"><img alt="License" src="https://img.shields.io/badge/LICENSE-FLAMINGO%20AI%20Unified%20v1.0-%23FFC109?style=for-the-badge&labelColor=white"></a>
</p>

# OpenFrame OSS Tenant

OpenFrame OSS Tenant is the deployable service and platform repository at the heart of [OpenFrame](https://openframe.ai) ([www.flamingo.run/openframe](https://www.flamingo.run/openframe)), the unified MSP platform built by [Flamingo](https://flamingo.run). It assembles the OpenFrame application entry points — API, authorization server, client, configuration server, external API, gateway, management, and stream services — on top of shared Java and Rust capabilities, packages them into container images, and deploys the resulting platform through Helm charts and Argo CD manifests.

Flamingo's broader mission is to replace expensive proprietary MSP software with open-source alternatives enhanced by AI (Mingo for technicians, Fae for clients). OpenFrame is the integration layer that brings multiple MSP tools together behind a single, AI-driven interface so IT support operations can be automated across the stack. This repository is where that platform is actually built, configured, and shipped — it does not reimplement OpenFrame's core domain logic, which lives in the separately maintained [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) and is consumed here as pinned Maven (`7.0.11`) and Cargo (`v0.0.5`) dependencies.

## Features

- **Nine Spring Boot services** — `openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`, and `openframe-test`, each a thin bootstrap over shared OpenFrame OSS Library capabilities.
- **Rust OpenFrame Client agent** — the `openframe_client` Cargo artifact, an endpoint-side runtime that registers devices, reports state, and executes RMM commands over NATS.
- **Single ingress gateway** — `openframe-gateway` routes authorization (`/sas/**`), API (`/api/**`), API docs (`/api-docs/**`), client (`/clients/**`), and frontend (`/**`) traffic through one edge service, defined in `configs/base/openframe-gateway.yml`.
- **Tenant-aware authorization** — `openframe-authorization-server` provides OAuth2/OIDC login, invitation-based registration, password reset, and native Sign in with Apple, all tenant-scoped.
- **RMM and device management** — API and client services expose device, software, script, and operating-system update workflows backed by Fleet MDM and osquery-derived models.
- **Event-driven data pipeline** — Kafka and Debezium Connect carry CDC and domain events into `openframe-stream`, which normalizes and projects them into MongoDB and Pinot for analytics.
- **GitOps deployment** — the `manifests/apps`, `manifests/platform`, `manifests/datasources`, and `manifests/tenant` trees define an Argo CD app-of-apps deployment with explicit sync waves.
- **Shared datastore wiring** — MongoDB, Redis Cluster, Cassandra, Kafka, NATS, and Pinot are configured centrally in `configs/base/application.yml` and per-service overlays.

## Technology Stack

| Layer | Technology |
| --- | --- |
| Backend services | Java 25, Spring Boot 4.1.1, Spring Cloud 2025.1.3, Maven multi-module build (`pom.xml`) |
| Endpoint agent | Rust (Cargo), `openframe_client` crate, built on `openframe-agent-lib` |
| Messaging | Kafka, NATS, Debezium Connect |
| Persistence | MongoDB, Redis Cluster, Cassandra, Apache Pinot |
| Deployment | Helm charts, Argo CD app-of-apps, GitHub Actions release workflow |
| Shared domain logic | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) (`com.openframe.oss:*` at `7.0.11`, `openframe_agent_lib` at `v0.0.5`) |

## Architecture Overview

Every external request — human or agent — enters through `openframe-gateway`, which routes to the authorization server, API, external API, client service, and frontend. The Java services share MongoDB, Redis, Cassandra, Pinot, Kafka, and NATS; the stream service consumes Kafka events and writes operational and analytics projections. The Rust client agent talks to the gateway and NATS directly. All services depend on the OpenFrame OSS Library at a pinned version; no other repository currently consumes artifacts published from this one.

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

    Management["Management Service"] --> Mongo
    ClientSvc --> Kafka
    ClientSvc --> Nats
    External --> Mongo
    Stream["Stream Service"] --> Kafka
    Stream --> Mongo
    Stream --> Pinot

    Agent["Rust OpenFrame Client"] --> Gateway
    Agent --> Nats

    Library["OpenFrame OSS Library 7.0.11"] --> Api
    Library --> Auth
    Library --> Gateway
    Library --> Management
    Library --> ClientSvc
    Library --> Stream
```

The repository publishes nine Maven artifacts at `1.0.0-SNAPSHOT` (`com.openframe:openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`, `openframe-test`) and the `openframe_client` Cargo crate at `0.1.0`. Every Java service pins `com.openframe.oss:*` libraries at `7.0.11` from the OpenFrame OSS Library; the Rust client pins `openframe_agent_lib` at `v0.0.5`. See the [Ecosystem Reference](./docs/reference/architecture/ecosystem.md) for the full dependency and delivery graph.

## Quick Start

This is a Kubernetes/Helm-first project — there is no local `docker-compose` setup. The supported path to a running system is building the Maven services and Rust client, then deploying the Helm manifests into a cluster you control.

### 1. Clone the Repository

```bash
git clone https://github.com/flamingo-stack/openframe-oss-tenant.git
cd openframe-oss-tenant
```

### 2. Build the Java Services

```bash
mvn clean package -U --batch-mode --no-transfer-progress
```

To build a single service (for example `openframe-api`), matching the per-service `Dockerfile` pattern:

```bash
mvn clean package -U -pl openframe/services/openframe-api -am \
    --batch-mode --no-transfer-progress -Dmaven.test.skip=true
```

Each service `Dockerfile` (for example `openframe/services/openframe-api/Dockerfile`) runs the same `mvn clean package` inside an `eclipse-temurin:25-jdk-alpine-3.23` build stage using a `GITHUB_TOKEN` build secret, then copies the resulting jar into a slim `eclipse-temurin:25-jre-alpine-3.23` runtime image.

### 3. Build the Rust OpenFrame Client

```bash
cd clients/openframe-client
make build OPENFRAME_VERSION=0.0.0-dev
```

The build requires `` `$OPENFRAME_VERSION` `` to be set — the `openframe-agent-lib` build script panics without it. Other useful targets: `make fmt`, `make clippy`, `make lint`, and `make test`.

### 4. Deploy via Helm and Argo CD

Full platform startup is a Kubernetes concern defined under `manifests/`:

- `manifests/apps` — Argo CD application definitions (platform, datasources, tenant waves).
- `manifests/platform` — ingress, dev tools, and the `openframe-config` platform app.
- `manifests/datasources` — MongoDB, MongoDB (MeshCentral), MySQL (FleetMDM), Redis Cluster, Cassandra, Kafka, Zookeeper, NATS, Pinot, Debezium Connect.
- `manifests/tenant` — the tenant-facing chart wiring together the gateway, API, authorization server, client, external API, management, stream, Fleet, MeshCentral, and the OpenFrame frontend.

Before deploying, confirm your toolchain (Java 25, Maven, Rust/Cargo, `kubectl`, Helm 3.x, a GitHub token for builds, and registry access to `ghcr.io/flamingo-stack/*`) — see the full [Prerequisites](./docs/getting-started/prerequisites.md) guide.

Once services and datastores are up, a request to `/api/**` on the gateway is proxied to `openframe-api.tenant.svc.cluster.local` — this round trip is the fastest way to confirm the platform is wired correctly. Walk through the full checklist in [First Steps](./docs/getting-started/first-steps.md).

> **Note:** OpenFrame CLI tooling for day-to-day operational tasks is maintained separately at [flamingo-stack/openframe-cli](https://github.com/flamingo-stack/openframe-cli), with installation instructions at [openframe-cli#installation](https://github.com/flamingo-stack/openframe-cli#installation). It is not part of this repository.

## Repository Layout

| Area | Responsibility |
| --- | --- |
| `openframe/services/*` | The nine Spring Boot service modules and their `pom.xml` files |
| `clients/openframe-client` | The Rust agent binary and its `Cargo.toml` |
| `configs/base` | Shared and per-service runtime configuration |
| `manifests/apps` | Argo CD application definitions |
| `manifests/platform` | Platform services — ingress, OpenFrame config, dev tools |
| `manifests/datasources` | MongoDB, Redis, Kafka, NATS, Cassandra, Pinot, Debezium, and Zookeeper deployments |
| `manifests/tenant` | Tenant-facing Helm chart bundling Fleet, MeshCentral, and the OpenFrame services |
| `.github/workflows` | Build, image, and chart release automation |

## Documentation

📚 See the [Documentation](./docs/README.md) for comprehensive guides, including:

- [Introduction](./docs/getting-started/introduction.md), [Prerequisites](./docs/getting-started/prerequisites.md), [Quick Start](./docs/getting-started/quick-start.md), and [First Steps](./docs/getting-started/first-steps.md) for getting an instance running.
- [Development Overview](./docs/development/README.md), [Architecture (Development)](./docs/development/architecture/README.md), [Environment Setup](./docs/development/setup/environment.md), and [Local Development](./docs/development/setup/local-development.md) for day-to-day work.
- [Testing](./docs/development/testing/README.md), [Security](./docs/development/security/README.md), and [Contributing Guidelines](./docs/development/contributing/guidelines.md) for contributing changes.
- The generated [Reference Architecture index](./docs/reference/architecture/README.md) and [Ecosystem Reference](./docs/reference/architecture/ecosystem.md), covering every service application and every OpenFrame OSS Library module this repository consumes.

This project does not use GitHub Issues or Discussions. Community support and project discussion happen in the [OpenMSP Slack community](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA) or at [openmsp.ai](https://www.openmsp.ai/).

---
<div align="center">
  Built with 💛 by the <a href="https://www.flamingo.run/about"><b>flamingo</b></a> team
</div>
