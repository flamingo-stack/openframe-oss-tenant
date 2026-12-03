## Overview

This section is the entry point for contributing to **OpenFrame OSS Tenant**, the deployable service and platform repository of the OpenFrame multi-service environment (part of the [Flamingo](https://flamingo.run) / [OpenFrame](https://openframe.ai) platform). The repository assembles nine Maven services (`openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`, `openframe-test`), a Rust-based `openframe-client` agent binary, and the Helm/Argo CD manifests that deploy them alongside MongoDB, Redis, Cassandra, Kafka, NATS, Pinot, Zookeeper, and Debezium.

Each Spring Boot service here is intentionally thin: it carries only an application entry point and tenant-specific wiring, while its actual behavior comes from shared Java modules published by [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) at version `7.0.11`. The Rust client binary is likewise thin, built on top of the `openframe_agent_lib` crate pinned at tag `v0.0.5` from that same upstream repository. Understanding this split — tenant wiring here versus shared logic upstream — is the single most useful mental model before touching any code in this repository.

The development documentation set under `docs/development/` walks through environment setup, local running, the service architecture, testing, security practices, and contribution guidelines. Use this page to find the right starting point.

> **Note:** This repository does not use GitHub Issues or GitHub Discussions. Project coordination happens on the [OpenMSP Slack community](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA).

## How This Repository Fits Together

```mermaid
flowchart LR
    Lib["OpenFrame OSS Library repository (7.0.11)"] --> Tenant["OpenFrame OSS Tenant (this repository)"]
    Tenant --> Services["Nine Spring Boot services under openframe/services"]
    Tenant --> RustClient["Rust client binary under clients/openframe-client"]
    Tenant --> Manifests["Helm and Argo CD manifests under manifests"]
    Services --> Images["Container images published to ghcr.io/flamingo-stack/openframe-oss-tenant"]
    Manifests --> AppOfApps["app-of-apps Helm chart"]
```

The repository publishes nine Maven artifacts (all `1.0.0-SNAPSHOT`) and one Cargo crate (`openframe_client` `0.1.0`), and it has no recorded downstream consumers in the organization's code graph as of this writing — it sits at the top of the deployment chain rather than being a library other repositories depend on. Its upstream dependency is the `openframe-oss-lib` repository, pinned consistently at `7.0.11` for every Maven module and `v0.0.5` for the Rust agent library.

## What the Development Docs Cover

| Document | What You Will Find There |
| --- | --- |
| [Environment Setup](./setup/environment.md) | Preparing your machine's toolchain (Java, Maven, Rust, Kubernetes tooling) before building this repository |
| [Local Development](./setup/local-development.md) | Running the services and manifests locally, iterating on a service |
| [Architecture](./architecture/README.md) | How the gateway, services, shared libraries, and data stores relate to each other |
| [Testing](./testing/README.md) | How tests are organized and run across the Maven modules |
| [Security](./security/README.md) | Security practices and considerations specific to this repository |
| [Contributing Guidelines](./contributing/guidelines.md) | Code conventions, branching, and the expectations for a change in this repository |

If you are completely new to the project, start with [Introduction](../getting-started/introduction.md), [Prerequisites](../getting-started/prerequisites.md), [Quick Start](../getting-started/quick-start.md), and [First Steps](../getting-started/first-steps.md) before diving into these development docs — they set up the toolchain and a running system that the pages above assume you already have.

## Quick Navigation Guide

Use this table to jump straight to what you need:

| I Want To... | Go To |
| --- | --- |
| Install the Java/Maven/Rust toolchain for this repository | [Environment Setup](./setup/environment.md) |
| Run the services and backing data stores on my machine | [Local Development](./setup/local-development.md) |
| Understand how the gateway, services, and shared libraries fit together | [Architecture](./architecture/README.md) |
| Understand the deployed module internals (API, gateway, client, data layers) | [Reference Architecture](../reference/architecture/README.md) and the [Ecosystem Reference](../reference/architecture/ecosystem.md) |
| Run or write tests | [Testing](./testing/README.md) |
| Review security-relevant practices before submitting a change | [Security](./security/README.md) |
| Learn the contribution workflow and code conventions | [Contributing Guidelines](./contributing/guidelines.md) |
| Install or use the OpenFrame CLI | the external [openframe-cli](https://github.com/flamingo-stack/openframe-cli) repository |

## Repository Layout at a Glance

The Maven build is a multi-module reactor rooted at `pom.xml`, with each service declared as a module:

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

Each service module's `pom.xml` is deliberately small. For example, `openframe/services/openframe-api/pom.xml` pulls in `com.openframe.oss:openframe-api-service-core` and `com.openframe.oss:openframe-data-redis` from the upstream library, plus `spring-cloud-starter-config` and `spring-boot-starter`; the application logic itself lives in the upstream `openframe-api-service-core` artifact, not in this repository. The same pattern repeats for `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, and `openframe-stream` — each pairs with its own `*-service-core` (or `*-core`) counterpart from `openframe-oss-lib`.

The Rust agent lives outside the Maven reactor, under `clients/openframe-client`, with its own `Cargo.toml` declaring the binary `openframe-client` built from `src/main.rs` and depending on `openframe-agent-lib` fetched directly from the `openframe-oss-lib` Git repository at tag `v0.0.5`.

Supporting areas you will touch during development:

| Path | Purpose |
| --- | --- |
| `configs/base` | Shared and per-service `application.yml`-style configuration (`openframe-api.yml`, `openframe-client.yml`, `openframe-gateway.yml`, etc.) |
| `manifests/apps` | Argo CD application definitions driving deployment order (`platform` before `datasources` before `tenant`) |
| `manifests/platform` | Platform services: ingress-nginx, dev-tools, openframe-config |
| `manifests/datasources` | MongoDB, Redis cluster, Cassandra, Kafka, NATS, Pinot, Zookeeper, Debezium Connect |
| `manifests/tenant` | The tenant-facing Helm chart wiring together the service images |
| `.github/workflows` | CI build and the `release.yml` workflow that publishes images and the `app-of-apps` chart |

For a full breakdown of how these pieces interact at runtime — the gateway's routes, the event flow through Kafka and NATS, and each service's responsibilities — see [Architecture](./architecture/README.md), which is grounded in the same facts documented at [Reference Architecture](../reference/architecture/README.md).

## Toolchain Summary

These are the concrete versions pinned in `pom.xml` that any local toolchain needs to match:

| Component | Version |
| --- | --- |
| Java | 25 |
| Spring Boot (parent) | 4.1.1 |
| Spring Cloud | 2025.1.3 |
| Lombok | 1.18.48 |
| OpenFrame OSS Library (Maven) | 7.0.11 |
| `openframe_agent_lib` (Cargo) | v0.0.5 (git tag) |

Full installation steps for Java, Maven, and Rust are covered in [Environment Setup](./setup/environment.md).

## Before You Start Coding

1. Read [Environment Setup](./setup/environment.md) and confirm your JDK, Maven, and Rust toolchain match the versions above.
2. Read [Architecture](./architecture/README.md) to understand which service you are changing and which upstream `openframe-oss-lib` module actually implements its behavior — most logic lives there, not in this repository's service modules.
3. Check [Local Development](./setup/local-development.md) to bring up the service and its dependent data stores before making changes.
4. Review [Testing](./testing/README.md) for how to validate your change.
5. Review [Security](./security/README.md) if your change touches authentication, authorization, secrets, or any data-store configuration under `configs/base`.
6. Follow [Contributing Guidelines](./contributing/guidelines.md) for commit and submission conventions.

Because this repository has no other repository recorded as a consumer of its published artifacts, changes to the Maven coordinates or the Cargo crate version are primarily an internal concern of the release pipeline (`.github/workflows/release.yml`) and the Helm manifests under `manifests/tenant` and `manifests/platform/openframe-config` that reference the resulting container images.
