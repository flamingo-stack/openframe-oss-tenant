## Development

This section is the hub for everyone building, testing, securing, and contributing to **OpenFrame OSS Tenant** — the deployable tenant service repository of the OpenFrame platform. It assembles Spring Boot application entry points, shared OpenFrame OSS Library modules, tenant configuration, Kubernetes/Helm manifests, data services, and release automation.

If you are new to the repository, start with the [Introduction](../getting-started/introduction.md), the [Prerequisites](../getting-started/prerequisites.md), and the [Quick Start](../getting-started/quick-start.md) before working through the material here.

[![Getting Started with OpenFrame - Organization Setup Basics](https://img.youtube.com/vi/-_56_qYvMWk/maxresdefault.jpg)](https://www.youtube.com/watch?v=-_56_qYvMWk)

### Overview

OpenFrame OSS Tenant is a **service** repository (bash, java, rust) that composes the OpenFrame tenant stack rather than implementing most domain logic itself. Most behavior is supplied by the pinned `OpenFrame OSS Library` (`flamingo-stack/openframe-oss-lib`) dependencies at version `7.0.11`; this repository provides application composition, tenant configuration, deployment packaging, and runtime wiring.

The repository publishes nine Maven artifacts (`1.0.0-SNAPSHOT`) and one Cargo artifact (`openframe_client` `0.1.0`):

| Ecosystem | Artifact |
|---|---|
| maven | `com.openframe:openframe-api` |
| maven | `com.openframe:openframe-authorization-server` |
| maven | `com.openframe:openframe-client` |
| maven | `com.openframe:openframe-config` |
| maven | `com.openframe:openframe-external-api` |
| maven | `com.openframe:openframe-gateway` |
| maven | `com.openframe:openframe-management` |
| maven | `com.openframe:openframe-stream` |
| maven | `com.openframe:openframe-test` |
| cargo | `openframe_client` |

Per the repository graph, no other repository is currently recorded as consuming these artifacts directly (coverage is **partial**, so this is not proof that nothing depends on them — one repository is not indexed). Every service pins `com.openframe.oss:*` modules and `openframe_agent_lib` at fixed versions from `OpenFrame OSS Library`, so day-to-day feature work in this repository is mostly about application wiring, configuration (`configs/base/`), and deployment manifests (`manifests/`), while most library-level behavior lives upstream.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] -->|"maven 7.0.11"| Lib["OpenFrame OSS Library"]
```

### What This Section Covers

The Development section is organized so you can go from "nothing set up" to "shipping a reviewed change" in order:

1. **Environment setup** — tools, JDK, Rust toolchain, and the configuration each service expects.
2. **Local development** — running services, pointing them at datasources, and iterating.
3. **Architecture** — how the Spring Boot services, gateway routing, and data/messaging infrastructure fit together.
4. **Testing** — the `openframe-test` service and how integration/end-to-end coverage is organized.
5. **Security** — authentication, authorization, and secret-handling practices that apply across the stack.
6. **Contributing** — how changes are proposed, reviewed, and merged.

### Development Documentation

| Document | What It Covers |
|---|---|
| [Environment Setup](./setup/environment.md) | Toolchain, JDK/Java version, and configuration required before building any service. |
| [Local Development](./setup/local-development.md) | Running services locally, working against the Helm-deployed datasources, and iterating on a single module. |
| [Architecture](./architecture/README.md) | How the gateway, API, authorization, client, management, and stream services interact with MongoDB, Redis, Kafka, NATS, Cassandra, and Pinot. |
| [Testing](./testing/README.md) | The `openframe-test` service, test utilities, and how integration coverage is structured. |
| [Security](./security/README.md) | Authentication/authorization flows, OAuth2, JWT handling, and secret management conventions. |
| [Contributing Guidelines](./contributing/guidelines.md) | How to propose, review, and merge changes in this repository. |

### Quick Navigation

Use this table to jump straight to what you need:

| I want to... | Go to |
|---|---|
| Understand what OpenFrame is before touching code | [Introduction](../getting-started/introduction.md) |
| Check tool/version prerequisites | [Prerequisites](../getting-started/prerequisites.md) |
| Get a service running for the first time | [Quick Start](../getting-started/quick-start.md), then [First Steps](../getting-started/first-steps.md) |
| Configure my local environment | [Environment Setup](./setup/environment.md) |
| Run and iterate on a service locally | [Local Development](./setup/local-development.md) |
| Understand service boundaries and data flow | [Architecture](./architecture/README.md) and the [ecosystem reference](../reference/architecture/ecosystem.md) |
| Write or run tests | [Testing](./testing/README.md) |
| Review authentication/authorization behavior | [Security](./security/README.md) |
| Submit a change for review | [Contributing Guidelines](./contributing/guidelines.md) |
| Dig into a specific module's internals | [Reference Architecture](../reference/architecture/README.md) |

### Repository Layout At A Glance

| Area | Purpose |
|---|---|
| `openframe/services/` | The nine executable Spring Boot applications (`openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`, `openframe-test`). |
| `clients/openframe-client/` | The Rust agent binary (`openframe-client`, Cargo package), a thin wrapper over `openframe-agent-lib`. |
| `configs/base/` | Shared and per-service `application.yml` configuration (datasources, Kafka/NATS bootstrap, gateway routes). |
| `manifests/apps/` | Argo CD application-of-applications definitions. |
| `manifests/datasources/` | Helm deployments for MongoDB, Redis, Kafka, NATS, Cassandra, Pinot, Zookeeper, Debezium Connect. |
| `manifests/platform/` | Platform services: ingress-nginx, dev-tools, openframe-config, ngrok-operator, namespace setup. |
| `manifests/tenant/` | The tenant Helm chart integrating OpenFrame services with Fleet MDM and MeshCentral. |
| `.github/workflows/` | CI/CD: image builds, Helm chart publication (`release.yml`). |
| `pom.xml` | Root Maven parent POM (Java 25, Spring Boot `4.1.1`, Spring Cloud `2025.1.3`) declaring all nine service modules. |

Each Maven service module (for example `openframe/services/openframe-api/pom.xml`, `openframe/services/openframe-client/pom.xml`, `openframe/services/openframe-config/pom.xml`) is deliberately thin: it pulls in one `com.openframe.oss:*-service-core` dependency from the OpenFrame OSS Library plus common Spring Boot/Cloud starters, rather than hosting substantial business logic.

### Where To Go Next

- If something in this stack is unclear, cross-check the [Reference Architecture](../reference/architecture/README.md) and the [ecosystem reference](../reference/architecture/ecosystem.md), which document the full set of upstream library modules (API, security, client, data, stream) consumed from `OpenFrame OSS Library`.
- For the OpenFrame CLI tooling used alongside this repository, see the external `openframe-cli` repository's own documentation rather than looking for it here — it is maintained separately at `flamingo-stack/openframe-cli`.
- This project does not use GitHub Issues or GitHub Discussions. Questions and coordination happen in the OpenMSP Slack community.
