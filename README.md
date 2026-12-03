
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

**OpenFrame OSS Tenant** is the deployable tenant service repository for [OpenFrame](https://openframe.ai), the unified, AI-driven MSP platform built by [Flamingo](https://flamingo.run). It assembles Spring Boot application entry points, shared [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) modules, tenant configuration, Kubernetes/Helm manifests, data infrastructure, and release automation into a complete, runnable OpenFrame tenant.

Rather than reimplementing domain logic, this repository is primarily a **composition and deployment layer**: it starts the OpenFrame services, wires them to shared infrastructure (MongoDB, Redis, Kafka, NATS, Cassandra, Pinot, Zookeeper), and packages everything for Argo CD-driven Kubernetes deployment. Most of the API, authorization, client, and stream behavior comes from the pinned OpenFrame OSS Library at version `7.0.11` (Maven) and `v0.0.5` (the `openframe_agent_lib` Cargo crate).

OpenFrame integrates multiple MSP tools — including Fleet MDM and MeshCentral — into a single AI-driven interface, automating IT support operations across the stack, as part of Flamingo's broader mission to replace expensive proprietary MSP software with open-source alternatives enhanced by AI (Mingo for technicians, Fae for clients).

[![OpenFrame v1.0.4: first GA release and native RMM agent](https://img.youtube.com/vi/u1vTrTNo0-4/maxresdefault.jpg)](https://www.youtube.com/watch?v=u1vTrTNo0-4)

## Features

- **Tenant API** — `openframe-api`, the main tenant-facing REST and GraphQL API service, built on `openframe-api-service-core` and `openframe-api-lib`.
- **Authorization** — `openframe-authorization-server`, a tenant-aware OAuth 2.0 / OpenID Connect server supporting password login, external SSO (Google, Microsoft, Apple), invitations, and password recovery.
- **Client and agent runtime** — `openframe-client` (Java service) plus the Rust `openframe-client` binary (Cargo crate `openframe_client`) that runs on managed endpoints, built over the shared `openframe_agent_lib`.
- **External API** — `openframe-external-api`, an authenticated, API-key-based programmatic interface for customers, devices, tickets, knowledge base, and integrated-tool proxying.
- **Gateway** — `openframe-gateway`, the single HTTP/WebSocket ingress point that routes to every backend service.
- **Management** — `openframe-management`, operational tasks, scheduled maintenance, feature flags, and identity-provider reconciliation.
- **Stream processing** — `openframe-stream`, Kafka-based event normalization, enrichment, and projection updates (device, software, RMM execution results).
- **Configuration** — `openframe-config`, a Spring Cloud Config Server with Git-cache repair and centralized logging-configuration delivery.
- **Infrastructure manifests** — Helm charts and Argo CD application definitions for MongoDB, Redis Cluster, Kafka, NATS, Cassandra, Pinot, Zookeeper, ingress-nginx, and development tooling.
- **Tenant integrations** — Fleet MDM and MeshCentral, deployed and wired into the same tenant namespace alongside the OpenFrame services.

Because the heavy domain logic lives in the shared OpenFrame OSS Library (pinned at `7.0.11`), this repository stays focused on composition, tenant configuration, and deployment packaging. Per the organization's dependency graph, this is the only upstream dependency recorded for this repository, and no other repository is currently recorded as consuming artifacts this one publishes (graph coverage is partial, so that is not proof nothing else depends on it).

```mermaid
flowchart LR
  Lib["OpenFrame OSS Library"]
  Tenant["OpenFrame OSS Tenant"]
  Tenant -->|"maven 7.0.11"| Lib
```

## Architecture

The gateway is the single entry point for all tenant traffic. It routes requests to the authorization server, API, external API, client service, and frontend, while backend services share MongoDB, Redis, Kafka, and NATS infrastructure. The stream service consumes Kafka events and keeps projections and analytics data (Pinot) up to date.

```mermaid
flowchart TD
    Users["Users and API Clients"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Auth["Authorization Server"]
    Gateway --> Api["OpenFrame API"]
    Gateway --> External["External API"]
    Gateway --> Client["OpenFrame Client"]
    Gateway --> Frontend["OpenFrame Frontend"]

    Management["Management Service"] --> Mongo["MongoDB"]
    Management --> Redis["Redis Cluster"]
    Management --> Nats["NATS"]
    Management --> Pinot["Pinot"]

    Api --> Mongo
    Api --> Redis
    Api --> Kafka["Kafka"]
    Api --> Nats

    Client --> Kafka
    Client --> Nats
    External --> Kafka
    External --> Nats
    Stream["Stream Service"] --> Kafka
    Stream --> Mongo

    Config["Config Server"] --> Services["OpenFrame Services"]
    Services --> Shared["OpenFrame OSS Library Modules"]

    subgraph apps["OpenFrame Applications"]
        Auth
        Api
        External
        Client
        Gateway
        Management
        Config
        Stream
    end

    subgraph data["Tenant Data and Messaging Infrastructure"]
        Mongo
        Redis
        Kafka
        Nats
        Pinot
    end
```

Each Java service under `openframe/services/` is a deliberately thin Spring Boot bootstrap class. For example, `ApiApplication` logs a startup message and calls `SpringApplication.run`, while the actual controllers, GraphQL data fetchers, and domain services come from the pinned `com.openframe.oss:openframe-api-service-core` and `com.openframe.oss:openframe-api-lib` artifacts. The same pattern holds for `OpenFrameAuthorizationServerApplication`, `ClientApplication`, `ConfigServerApplication`, and the other service entry points. Release automation builds container images for each service (published to `ghcr.io/flamingo-stack/openframe-oss-tenant/*`) and packages the `manifests/app-of-apps` Helm chart, which Argo CD uses to roll out platform, datasource, and tenant applications in waves.

## Technology Stack

| Layer | Technology |
| --- | --- |
| Backend services | Java 25, Spring Boot 4.1 (nine Maven modules under `openframe/services/`) |
| Client agent | Rust (Cargo crate `openframe_client`, over the shared `openframe_agent_lib`) |
| Shared domain logic | OpenFrame OSS Library (`com.openframe.oss:*`, pinned at `7.0.11`) |
| Persistence | MongoDB, Redis Cluster, Cassandra, Apache Pinot |
| Messaging | Kafka, NATS (with Debezium Connect for change-data capture) |
| Deployment | Helm charts, Argo CD application-of-applications, Kubernetes |
| CI/CD | GitHub Actions (`.github/workflows/release.yml`), GitHub Container Registry |
| Tenant integrations | Fleet MDM, MeshCentral |

## Quick Start

This gets a single service building and running locally. For the full picture of how the pieces fit together, see the [Architecture Overview](./docs/reference/architecture/README.md).

> **Scope note.** OpenFrame OSS Tenant is a multi-service platform (nine Maven modules plus a Cargo client) backed by MongoDB, Redis, Kafka, NATS, Cassandra, and Pinot. This Quick Start builds the code; it does not stand up the full Kubernetes/Helm deployment. For the complete local environment, see [Environment Setup](./docs/development/setup/environment.md) and [Local Development](./docs/development/setup/local-development.md).

### Prerequisites

- **Java 25 JDK** — the root `pom.xml` sets `<java.version>25</java.version>` and builds on `spring-boot-starter-parent` 4.1.1.
- **Maven** — the repository root is a multi-module Maven build.
- **Rust toolchain + Cargo** — `clients/openframe-client/Cargo.toml` builds the `openframe-client` binary.
- **`GITHUB_TOKEN`** with package-read scope — Maven resolves `com.openframe.oss:*` artifacts at version `7.0.11` from the private OpenFrame OSS Library via `.mvn/settings.xml`.

See [Prerequisites](./docs/getting-started/prerequisites.md) for exact version checks.

### Clone the Repository

```bash
git clone https://github.com/flamingo-stack/openframe-oss-tenant.git
cd openframe-oss-tenant
```

### Build the Java Services

The root `pom.xml` declares nine service modules under `openframe/services/`: `openframe-config`, `openframe-api`, `openframe-client`, `openframe-stream`, `openframe-management`, `openframe-gateway`, `openframe-external-api`, `openframe-authorization-server`, and `openframe-test`.

Build everything from the repository root:

```bash
export GITHUB_TOKEN=<your-token>
mvn clean package -Dmaven.test.skip=true
```

To build and run just one service, for example `openframe-config` (the Spring Cloud Config Server, which has no external datastore dependency of its own):

```bash
mvn clean package -pl openframe/services/openframe-config -am -Dmaven.test.skip=true
java -jar openframe/services/openframe-config/target/*.jar
```

### Build the Rust Client

```bash
cd clients/openframe-client
OPENFRAME_VERSION=0.0.0-dev make build
./target/release/openframe-client
```

`OPENFRAME_VERSION` is required: the shared `openframe-agent-lib` build script panics if it is unset outside the `Makefile`'s own defaults.

### What to Expect

- `openframe-config` starts fastest since it declares no external datastore dependency in its own `pom.xml`.
- `openframe-api` logs `Starting OpenFrame API` before the Spring Boot banner, then needs MongoDB, Redis, Kafka, and NATS reachable to report healthy — see [Environment Setup](./docs/development/setup/environment.md) for standing those up.
- The Rust client, run without a configured OpenFrame backend, will attempt its normal registration flow and fail to reach a server — this is expected when run in isolation.

Continue with [Quick Start](./docs/getting-started/quick-start.md) and [First Steps](./docs/getting-started/first-steps.md) for the complete walkthrough, including gateway routes, OAuth client provisioning, and tenant-isolation defaults.

## Documentation

📚 See the [Documentation](./docs/README.md) for comprehensive guides, including the [Architecture Reference](./docs/reference/architecture/README.md), [Getting Started](./docs/getting-started/introduction.md) tutorials, and [Development](./docs/development/README.md) workflow docs.

## Related Repositories

- [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) — the shared library this repository pins at version `7.0.11`, supplying most of the API, authorization, client, data, and stream domain logic.
- [OpenFrame CLI](https://github.com/flamingo-stack/openframe-cli) — the separately maintained CLI for operating OpenFrame deployments. See its own [installation guide](https://github.com/flamingo-stack/openframe-cli#installation) and [documentation](https://github.com/flamingo-stack/openframe-cli/tree/main/docs); it is not bundled with this repository.

## Community

This project does not use GitHub Issues or GitHub Discussions for support or feature requests. All community coordination happens on the [OpenMSP Slack community](https://www.openmsp.ai/) — join via the [Slack invite link](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA). Bug fixes can still be submitted as pull requests against [flamingo-stack/openframe-oss-tenant](https://github.com/flamingo-stack/openframe-oss-tenant/pulls).

## License

This repository is licensed under **The Flamingo AI Unified License v1.1** (see [LICENSE.md](LICENSE.md)), copyright Flamingo AI, Inc. Some incorporated components remain under their original upstream licenses, as noted in the license's appendix — for example Fleet (MIT), Osquery (Apache-2.0 OR GPL-2.0-only), and the MeshCentral Agent (Apache-2.0).

---
<div align="center">
  Built with 💛 by the <a href="https://www.flamingo.run/about"><b>flamingo</b></a> team
</div>
