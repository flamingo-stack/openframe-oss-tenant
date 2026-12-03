
# Introduction

## What Is OpenFrame OSS Tenant?

**OpenFrame OSS Tenant** is the deployable tenant service that powers [OpenFrame](https://openframe.ai), the unified, AI-driven MSP platform built by [Flamingo](https://flamingo.run). This repository (`flamingo-stack/openframe-oss-tenant`) assembles Spring Boot application entry points, shared OpenFrame OSS Library modules, tenant configuration, Kubernetes and Helm manifests, data infrastructure, and release automation into a complete, runnable OpenFrame tenant.

Rather than implementing domain logic from scratch, this repository is primarily a **composition and deployment layer**: it starts the OpenFrame services, wires them to shared infrastructure (MongoDB, Redis, Kafka, NATS, Cassandra, Pinot, Zookeeper), and packages everything for Argo CD-driven Kubernetes deployment. Most of the actual API, authorization, client, and stream behavior comes from the pinned [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) at version `7.0.11`.

OpenFrame integrates multiple MSP tools — including Fleet MDM and MeshCentral — into a single interface, automating IT support operations across the stack. It is part of Flamingo's broader mission to replace expensive proprietary MSP software with open-source alternatives enhanced by AI (Mingo for technicians, Fae for clients).

[![OpenFrame Product Walkthrough (Beta Access)](https://img.youtube.com/vi/awc-yAnkhIo/maxresdefault.jpg)](https://www.youtube.com/watch?v=awc-yAnkhIo)

## Key Features and Benefits

| Area | What This Repository Delivers |
| --- | --- |
| **Tenant API** | `openframe-api` — the main tenant-facing REST and GraphQL API service |
| **Authorization** | `openframe-authorization-server` — a tenant-aware OAuth 2.0 / OpenID Connect server |
| **Client/agent runtime** | `openframe-client` (Java service) and the `openframe-client` Rust binary (Cargo crate `openframe_client`) that runs on managed endpoints |
| **External API** | `openframe-external-api` — authenticated, API-key-based programmatic access |
| **Gateway** | `openframe-gateway` — the single HTTP/WebSocket ingress point that routes to every backend service |
| **Management** | `openframe-management` — operational tasks, scheduled maintenance, and initialization |
| **Stream processing** | `openframe-stream` — Kafka-based event normalization and enrichment |
| **Configuration** | `openframe-config` — a Spring Cloud Config Server for centralized service configuration |
| **Infrastructure manifests** | Helm charts and Argo CD application definitions for MongoDB, Redis Cluster, Kafka, NATS, Cassandra, Pinot, Zookeeper, ingress-nginx, and more |
| **Tenant integrations** | Fleet MDM and MeshCentral, deployed and wired into the same tenant namespace |

Because the heavy domain logic lives in the shared OpenFrame OSS Library, this repository stays focused on **composition, tenant configuration, and deployment packaging** — making it straightforward to understand how a complete OpenFrame tenant is assembled and shipped as container images and Helm charts.

## Target Audience

This repository is most relevant to:

- **Platform engineers and SREs** who deploy and operate an OpenFrame tenant on Kubernetes using the manifests under `manifests/`.
- **Backend developers** extending OpenFrame's Java services (`openframe/services/*`) or integrating with the shared OpenFrame OSS Library modules.
- **Contributors building or maintaining the Rust client** found under `clients/openframe-client`, which is a thin binary over the shared `openframe-agent-lib`.
- **MSP technicians and administrators** evaluating OpenFrame as a replacement for proprietary RMM/PSA tooling, who want to understand what ships in a self-hosted tenant.

## Quick Overview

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

Each Java service under `openframe/services/` is a deliberately thin Spring Boot bootstrap class: for example, `ApiApplication` (`openframe/services/openframe-api/src/main/java/com/openframe/api/ApiApplication.java`) just logs a startup message and calls `SpringApplication.run`, while the actual controllers, GraphQL data fetchers, and domain services come from the pinned `com.openframe.oss:openframe-api-service-core` and `com.openframe.oss:openframe-api-lib` artifacts. The same pattern holds for `OpenFrameAuthorizationServerApplication`, `ClientApplication`, `ConfigServerApplication`, `ExternalApiApplication`, `GatewayApplication`, `ManagementApplication`, and `StreamApplication`.

### Ecosystem Position

Per the organization's dependency graph, OpenFrame OSS Tenant pulls in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) as its primary upstream dependency (Maven artifacts pinned at `7.0.11`, plus the `openframe_agent_lib` Cargo crate at `v0.0.5`). No other repository is currently recorded as consuming artifacts published by this one, though graph coverage is partial — an empty consumer list here does not prove nothing else depends on it.

```mermaid
flowchart LR
  Lib["OpenFrame OSS Library"]
  Tenant["OpenFrame OSS Tenant"]
  Tenant -->|"maven 7.0.11"| Lib
```

Release automation builds container images for each service (published to `ghcr.io/flamingo-stack/openframe-oss-tenant/*`) and packages the `manifests/app-of-apps` Helm chart, which Argo CD uses to roll out platform, datasource, and tenant applications in waves.

## Where to Go Next

To get OpenFrame OSS Tenant running and start contributing, continue with the other getting-started guides:

- [Prerequisites](./prerequisites.md) — what you need installed before working with this repository.
- [Quick Start](./quick-start.md) — the fastest path to a running environment.
- [First Steps](./first-steps.md) — what to do once your environment is up.

For a deeper dive into how the repository is structured and how its modules relate to one another, see the [Architecture Overview](../reference/architecture/README.md) and the generated [Ecosystem](../reference/architecture/ecosystem.md) reference. Development workflow details, including environment setup and local development, are covered under [Development](../development/README.md).

The CLI used to interact with OpenFrame deployments, `openframe-cli`, is maintained in a separate repository at [flamingo-stack/openframe-cli](https://github.com/flamingo-stack/openframe-cli); refer to its own installation and documentation there rather than expecting it inside this repository.

This project does not use GitHub Issues or GitHub Discussions for support or feature requests. Community coordination happens on the [OpenMSP Slack community](https://www.openmsp.ai/).

## License

This repository is licensed under **The Flamingo AI Unified License v1.1** (see `LICENSE.md`), copyright Flamingo AI, Inc. The license governs the source code Flamingo AI publishes, including OpenFrame and every repository in the flamingo-stack organization; it does not govern the hosted OpenFrame service, OpenMSP, or the Flamingo website, which are covered separately by the Flamingo AI Terms of Service.

Some components incorporated into OpenFrame remain under their original upstream licenses, as noted in the license's appendix — for example Fleet (MIT, with documentation under CC BY-SA 4.0), Osquery (dual-licensed Apache-2.0 OR GPL-2.0-only), and the MeshCentral Agent (Apache-2.0). The Rust client crate under `clients/openframe-client` additionally declares an MIT license in its own `Cargo.toml`. Review `LICENSE.md` directly for the complete terms before redistributing or modifying this code.
