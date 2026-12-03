
# Introduction

## What Is OpenFrame OSS Tenant

**OpenFrame OSS Tenant** is the deployable service and platform repository at the heart of [OpenFrame](https://openframe.ai) ([www.flamingo.run/openframe](https://www.flamingo.run/openframe)), the unified MSP platform built by [Flamingo](https://flamingo.run). It assembles the OpenFrame application entry points — API, authorization server, client, configuration server, external API, gateway, management, and stream services — on top of shared Java and Rust capabilities, packages them into container images, and deploys the resulting platform through Helm charts and Argo CD manifests.

Flamingo's broader mission is to replace expensive proprietary MSP software with open-source alternatives enhanced by AI (Mingo for technicians, Fae for clients). OpenFrame is the integration layer that brings multiple MSP tools together behind a single, AI-driven interface so IT support operations can be automated across the stack. This repository is where that platform is actually built, configured, and shipped.

## Elevator Pitch

If you need to run OpenFrame yourself — self-hosted, in your own Kubernetes cluster, with your own data — this repository is where you start. It contains:

- Nine Spring Boot services (`openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`, `openframe-test`) that together form the OpenFrame tenant runtime.
- The Rust `openframe_client` agent binary, the thin endpoint-side runtime that reports device state and executes RMM operations.
- Helm charts and Argo CD application definitions under `manifests/` for both platform infrastructure and tenant-facing services.
- Shared configuration under `configs/` wiring every service to MongoDB, Redis, Cassandra, Kafka, NATS, and Pinot.

The repository does not reimplement OpenFrame's core domain logic. That logic lives in the separately maintained [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), which this repository consumes as pinned Maven and Cargo dependencies (version `7.0.11` for the Java libraries, `v0.0.5` for the Rust agent library). OpenFrame OSS Tenant is the composition and delivery layer: it starts the Spring Boot applications, scans the right packages, wires in tenant-specific policy, and deploys the whole stack.

## Key Features and Benefits

| Feature | What It Means for You |
| --- | --- |
| **Modular service architecture** | Nine independently deployable Spring Boot services, each a thin bootstrap over shared library capabilities, so you can reason about and scale each concern (API, auth, gateway, streaming) separately. |
| **Single ingress gateway** | `openframe-gateway` routes all external traffic — authorization (`/sas/**`), API (`/api/**`), external API docs (`/api-docs/**`), client (`/clients/**`), and frontend (`/**`) — through one edge service. |
| **Tenant-aware authorization** | `openframe-authorization-server` provides OAuth2/OIDC login, invitation-based registration, password reset, and native Sign in with Apple, all tenant-scoped. |
| **RMM and device management** | The API and client services expose device, software, script, and operating-system update workflows backed by Fleet MDM and osquery-derived models. |
| **Event-driven data pipeline** | Kafka and Debezium Connect carry CDC and domain events into `openframe-stream`, which normalizes and projects them into MongoDB and Pinot for analytics. |
| **GitOps deployment** | The `manifests/apps`, `manifests/platform`, `manifests/datasources`, and `manifests/tenant` trees define an Argo CD app-of-apps deployment with explicit sync waves. |
| **Open-source licensing** | Published under the Flamingo AI Unified License v1.1, which governs the source code you can inspect, modify, and self-host. |

## Target Audience

This repository is intended for:

- **Platform engineers and DevOps teams** deploying OpenFrame into their own Kubernetes clusters using the Helm charts and Argo CD manifests in `manifests/`.
- **Backend developers** extending or debugging the OpenFrame Java services (`openframe/services/*`), which consume shared behavior from the OpenFrame OSS Library.
- **MSP technical staff and OpenMSP community members** evaluating or operating a self-hosted OpenFrame tenant instead of a proprietary RMM/PSA stack.
- **Contributors to the OpenFrame OSS Library** who need to understand how their library changes are assembled and deployed by this tenant repository.

It is not the place to look for CLI tooling (see the separate `openframe-cli` repository) or for OpenFrame's shared domain logic (see the OpenFrame OSS Library).

## Quick Overview

The diagram below shows how a request flows from a client through the gateway into the OpenFrame services, and how those services depend on the externally maintained OpenFrame OSS Library.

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
    Api --> Kafka["Kafka"]
    Api --> Nats["NATS"]

    Management["Management Service"] --> Mongo
    ClientSvc --> Kafka
    ClientSvc --> Nats
    Stream["Stream Service"] --> Kafka
    Stream --> Mongo

    Agent["Rust OpenFrame Client Agent"] --> Gateway
    Agent --> Nats

    Library["OpenFrame OSS Library 7.0.11"] --> Api
    Library --> Auth
    Library --> Gateway
    Library --> Management
    Library --> ClientSvc
    Library --> Stream
```

At a glance:

- **Gateway-first ingress.** Every external request — human or agent — enters through `openframe-gateway`, defined by the entry point in `openframe/services/openframe-gateway/src/main/java/com/openframe/gateway/GatewayApplication.java`.
- **Library-backed services.** Each service application (for example `ApiApplication` in `openframe/services/openframe-api/src/main/java/com/openframe/api/ApiApplication.java`) is a thin Spring Boot bootstrap that scans its own package plus shared `com.openframe.data`, `com.openframe.core`, and related packages, pulling in behavior from the pinned OpenFrame OSS Library artifacts declared in the root `pom.xml`.
- **Rust agent.** The endpoint-side `openframe-client` binary (`clients/openframe-client/src/main.rs`) is a thin wrapper that calls into the `openframe_agent_lib` crate pinned in `clients/openframe-client/Cargo.toml`.
- **GitOps delivery.** The release workflow builds and publishes container images to `ghcr.io/flamingo-stack/openframe-oss-tenant/*` and packages the `app-of-apps` Helm chart, which Argo CD then uses to roll out platform, datasource, and tenant applications.

No other repository is currently recorded as consuming artifacts published by OpenFrame OSS Tenant; it sits at the top of the dependency graph, assembling the OpenFrame OSS Library into a deployable platform.

## Repository Layout at a Glance

| Area | Responsibility |
| --- | --- |
| `openframe/services/*` | The nine Spring Boot service modules and their `pom.xml` files. |
| `clients/openframe-client` | The Rust agent binary and its `Cargo.toml`. |
| `configs/base` | Shared and per-service runtime configuration (for example `configs/base/openframe-gateway.yml`, `configs/base/openframe-api.yml`). |
| `manifests/apps` | Argo CD application definitions (`manifests/apps/values.yaml`). |
| `manifests/platform` | Platform services: ingress, OpenFrame config, dev tools. |
| `manifests/datasources` | MongoDB, Redis, Kafka, NATS, Cassandra, Pinot, Zookeeper, Debezium deployments. |
| `manifests/tenant` | The tenant-facing Helm chart bundling Fleet, MeshCentral, and the OpenFrame services. |
| `.github/workflows` | Build, image, and chart release automation (`.github/workflows/release.yml`). |

## Where to Go Next

To get OpenFrame OSS Tenant running and keep contributing effectively, continue with the other getting-started guides:

- [Prerequisites](./prerequisites.md) — what you need installed and configured before working with this repository.
- [Quick Start](./quick-start.md) — the fastest path to a running instance.
- [First Steps](./first-steps.md) — what to try once the platform is up.
- [Development Environment Setup](../development/setup/environment.md) and [Local Development](../development/setup/local-development.md) — day-to-day development workflow.
- [Architecture Overview](../development/architecture/README.md) and the [Ecosystem Reference](../reference/architecture/ecosystem.md) — how the services, libraries, and infrastructure fit together.
- [Testing](../development/testing/README.md), [Security](../development/security/README.md), and [Contributing Guidelines](../development/contributing/guidelines.md) — for ongoing contributions.

For the full catalog of generated architecture references — covering every service application and every OpenFrame OSS Library module this repository consumes — see the [Reference Architecture index](../reference/architecture/README.md).

> **Community, not GitHub Issues.** This project does not use GitHub Issues or Discussions for support or discussion. Join the [OpenMSP Slack community](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA) or visit [openmsp.ai](https://www.openmsp.ai/) instead.

> **External CLI tooling.** OpenFrame command-line tooling lives in the separate [`openframe-cli`](https://github.com/flamingo-stack/openframe-cli) repository, with installation instructions at [openframe-cli#installation](https://github.com/flamingo-stack/openframe-cli#installation). It is not part of this repository.

## License

This repository is licensed under the **Flamingo AI Unified License v1.1** (Copyright © 2025 Flamingo AI, Inc.), as defined in `LICENSE.md`. The license governs the Flamingo AI contributions in this repository — it does not govern the hosted OpenFrame service, OpenMSP, or the Flamingo website, and it does not relicense the upstream components OpenFrame integrates (Fleet, Osquery, MeshCentral Agent), which remain under their own original licenses as listed in the license's Appendix.
