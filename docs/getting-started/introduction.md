
# Introduction

## What Is OpenFrame OSS Tenant?

OpenFrame OSS Tenant is the deployable, multi-service tenant platform behind [OpenFrame](https://openframe.ai) ([flamingo.run/openframe](https://www.flamingo.run/openframe)), the unified AI-driven MSP (Managed Service Provider) operations platform built by [Flamingo](https://flamingo.run). It assembles Spring Boot services, a Rust-based device client, shared OpenFrame OSS Library modules, data stores, messaging systems, and Helm-based deployment manifests into an end-to-end platform that lets an MSP manage devices, tickets, remote monitoring and management (RMM) workflows, and tenant identity from a single stack.

[![OpenFrame: 5-Minute MSP Platform Walkthrough - Cut Vendor Costs & Automate Ops](https://img.youtube.com/vi/er-z6IUnAps/maxresdefault.jpg)](https://www.youtube.com/watch?v=er-z6IUnAps)

This repository is the **tenant runtime**: it does not reimplement most domain logic itself. Instead it pins and assembles reusable modules published by [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) (at version `7.0.11` for Java/Maven artifacts and `v0.0.5` for the Rust agent library), wraps them in runnable Spring Boot services and a Rust client binary, and ships the Kubernetes/Argo CD manifests needed to run the whole thing.

Flamingo's broader mission is to replace expensive proprietary MSP tooling with open-source alternatives enhanced by AI automation (Mingo AI for technicians, Fae for clients). OpenFrame is the platform that ties those integrations together, and OpenFrame OSS Tenant is the open-source tenant deployment of it.

## Key Features And Benefits

- **Unified MSP service surface.** A single tenant deployment exposes API, authorization, gateway, client, management, external API, configuration, and stream services, so devices, tickets, RMM operations, and tenant administration are handled by one coherent system rather than disconnected tools.
- **Reusable OpenFrame OSS Library foundation.** Core domain behavior (API services, authorization, client runtime, data access, security, streaming) is pinned from the shared library at version `7.0.11` (Java) and `v0.0.5` (Rust agent), keeping tenant deployments consistent with upstream library releases.
- **Cross-platform device client.** The `openframe-client` Rust binary (crate `openframe_client`, built from `clients/openframe-client/src/main.rs`) runs on managed endpoints across Windows, macOS, and Unix-like systems, handling registration, authentication, command execution, tool management, and OS updates.
- **GraphQL and REST APIs.** The `openframe-api` and `openframe-external-api` services expose internal GraphQL/REST operations and an external, API-key-protected REST surface for devices, tickets, RMM, and knowledge-base content.
- **Centralized configuration.** `openframe-config` is a Spring Cloud Config Server that serves Git-backed configuration and shared Logback logging resources to every other service.
- **Event-driven architecture.** Kafka, NATS, and Debezium-based change-data-capture move device, ticket, and RMM events through the stack, with `openframe-stream` normalizing and projecting events into Apache Pinot for analytics.
- **Kubernetes-native delivery.** Helm charts and Argo CD applications under `manifests/` deploy platform infrastructure (ingress, datasources), tenant services, and third-party components (Fleet MDM, MeshCentral) as a single `app-of-apps` release.
- **Integrated third-party MSP tools.** Fleet MDM and MeshCentral are wired in as tenant-level Helm dependencies, giving the platform device management and remote-access capability out of the box.

## Target Audience

This repository is intended for:

- **Platform engineers and SRE teams** deploying or operating an OpenFrame tenant on Kubernetes, who need to understand the services, datasources, and Argo CD delivery chain.
- **Backend developers** working on the Spring Boot services (`openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`) under `openframe/services`.
- **Rust developers** maintaining or extending the `openframe-client` agent that runs on managed devices.
- **MSP technicians and administrators** who consume the resulting platform through its API, gateway-routed frontend, and integrated tools, and who want to understand what the system is built from.
- **Contributors to the open-source OpenFrame ecosystem** who want to understand how this tenant repository relates to [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) and other Flamingo repositories such as [openframe-cli](https://github.com/flamingo-stack/openframe-cli).

## Quick Overview

The diagram below shows how a request or device event flows through the tenant platform, from the entry point at the gateway through to the shared data and messaging layer.

```mermaid
flowchart LR
    User["Browser, API Client, or Agent"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Auth["Authorization Server"]
    Gateway --> Api["OpenFrame API"]
    Gateway --> External["External API"]
    Gateway --> Client["OpenFrame Client Service"]
    Gateway --> Frontend["OpenFrame Frontend"]

    Config["OpenFrame Config"] --> Api
    Config --> Auth
    Config --> Client
    Config --> External
    Config --> Management
    Config --> Stream

    Management["OpenFrame Management"] --> Mongo["MongoDB"]
    Management --> Redis["Redis"]
    Management --> Nats["NATS"]
    Management --> Kafka["Kafka"]

    Api --> Mongo
    Api --> Redis
    Api --> Kafka
    Api --> Nats

    Client --> Kafka
    Client --> Nats
    External --> Mongo
    External --> Redis
    Stream["OpenFrame Stream"] --> Kafka
    Stream --> Mongo
    Stream --> Pinot["Pinot"]

    Agent["Managed Device Agent"] --> Client
    Client --> Fleet["Fleet MDM"]
    Client --> Mesh["MeshCentral"]
```

### Core Services

| Service | Role |
|---|---|
| `openframe-api` | Internal API and GraphQL operations for devices, agents, tenants, tickets, and RMM workflows |
| `openframe-authorization-server` | OAuth2, OIDC, tenant authentication, invitations, password flows, and signing keys |
| `openframe-client` | Client-facing runtime integration for agent communication and client operations |
| `openframe-config` | Centralized Spring Cloud configuration and shared logging-resource delivery |
| `openframe-external-api` | External REST API for customers, devices, tickets, knowledge-base content, and tools |
| `openframe-gateway` | Reactive HTTP/WebSocket gateway, routing, authentication, and API-key protection |
| `openframe-management` | Startup initialization, scheduled jobs, tool configuration, and JetStream management |
| `openframe-stream` | Kafka event ingestion, deserialization, enrichment, and projection into Pinot |

These services are built from `openframe/services/<service-name>` and are each a Maven module declared in the root `pom.xml`, which is parented on `spring-boot-starter-parent` version `4.1.1` and targets Java `25`.

### Upstream And Published Artifacts

This repository publishes Maven service artifacts at `1.0.0-SNAPSHOT` (`com.openframe:openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`, `openframe-test`) and the Rust artifact `openframe_client` at `0.1.0`. It pins more than twenty Maven and one Cargo artifact from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), all at version `7.0.11` (Maven) or `v0.0.5` (Cargo). According to the current ecosystem graph, no other repository is recorded as consuming this one.

### Deployment Layer

The `manifests/` directory composes the platform through Argo CD and Helm:

- `manifests/apps` composes platform, datasource, and tenant Argo CD applications.
- `manifests/platform` provisions namespaces, ingress, developer tools, and the `openframe-config` service.
- `manifests/datasources` provisions Kafka, MongoDB, Redis Cluster, Cassandra, NATS, Pinot, ZooKeeper, MySQL, and Debezium.
- `manifests/tenant` deploys the OpenFrame services alongside Fleet MDM and MeshCentral via their Helm charts.

Container images and the OCI `app-of-apps` chart are published by `.github/workflows/release.yml` to `ghcr.io/flamingo-stack/openframe-oss-tenant/*`.

## Related External Repositories

The OpenFrame CLI, used for bootstrapping and operating an OpenFrame deployment, is maintained separately at [flamingo-stack/openframe-cli](https://github.com/flamingo-stack/openframe-cli). Refer to that repository's own [installation](https://github.com/flamingo-stack/openframe-cli#installation) and [documentation](https://github.com/flamingo-stack/openframe-cli/tree/main/docs) for CLI-specific instructions; it is not part of this repository.

## Where To Go Next

- [Prerequisites](./prerequisites.md) — what you need before working with this repository.
- [Quick Start](./quick-start.md) — the fastest path to a running environment.
- [First Steps](./first-steps.md) — initial tasks after setup.
- [Development Environment Setup](../development/setup/environment.md) and [Local Development](../development/setup/local-development.md) — for contributors building the services or the client locally.
- [Architecture Overview](../development/architecture/README.md) and the [reference architecture documentation](../reference/architecture/README.md) — for a deep dive into the services, modules, and data flows summarized above.
- [Testing](../development/testing/README.md), [Security](../development/security/README.md), and [Contributing Guidelines](../development/contributing/guidelines.md) — for working within the project's conventions.

For community support and discussion, the project uses the OpenMSP Slack community rather than GitHub Issues or Discussions; see [openmsp.ai](https://www.openmsp.ai/) or [join the Slack workspace](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA).

## License

This repository is licensed under **The Flamingo AI Unified License v1.1** (see `LICENSE.md`), copyright Flamingo AI, Inc. The license governs the source code Flamingo AI publishes, including OpenFrame and the repositories of the flamingo-stack organization; it does not govern the hosted OpenFrame service, OpenMSP, or the Flamingo website, which are covered by Flamingo AI's Terms of Service.

Some upstream components integrated into the platform remain under their original licenses, as noted in the License's appendix: Fleet is MIT-licensed (with documentation under CC BY-SA 4.0), Osquery is dual-licensed Apache-2.0 OR GPL-2.0-only, and the MeshCentral Agent is Apache-2.0. The `openframe-client` Rust crate itself declares an MIT license in `clients/openframe-client/Cargo.toml`. Consult `LICENSE.md` for the full terms, including restrictions on offering the software as a competing commercial managed service.
