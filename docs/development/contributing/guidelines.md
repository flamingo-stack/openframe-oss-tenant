
# Contributing Guidelines

OpenFrame OSS Tenant (`flamingo-stack/openframe-oss-tenant`) is the deployable, multi-service tenant platform for OpenFrame: Spring Boot services under `openframe/services`, the Rust client in `clients/openframe-client`, and the Helm/ArgoCD deployment manifests under `manifests/`. It consumes shared domain, security, data, client, and gateway behavior from the separately maintained [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), pinned at version `7.0.11` (maven) and `v0.0.5` (the `openframe_agent_lib` crate). This guide explains how to propose, format, and submit a change here.

Before opening a pull request, read `../README.md` for the development documentation index, `../setup/environment.md` and `../setup/local-development.md` for getting a working copy running, and `../architecture/README.md` for how the services fit together.

> **No GitHub Issues or Discussions.** This project does not use GitHub Issues or GitHub Discussions for planning or support. Day-to-day coordination happens in the OpenMSP Slack community (https://www.openmsp.ai/, invite: https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA). Open a pull request directly; use Slack to discuss design before investing in a large change.

## Table Of Contents

- [Before You Start](#before-you-start)
- [Code Style and Conventions](#code-style-and-conventions)
- [Branch Naming](#branch-naming)
- [Commit Message Format](#commit-message-format)
- [Pull Request Process](#pull-request-process)
- [Automated Code Review](#automated-code-review)
- [Review Checklist](#review-checklist)
- [Ownership (CODEOWNERS)](#ownership-codeowners)

## Before You Start

This repository is a multi-module Maven project (`pom.xml` at the root, `packaging: pom`) plus a standalone Rust crate. Confirm which part of the tree your change touches, since each has its own toolchain and conventions:

| Area | Toolchain | Entry Points |
|---|---|---|
| Spring Boot services | Java 25, Maven, Spring Boot `4.1.1`, Spring Cloud `2025.1.3` | `openframe/services/openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`, `openframe-test` |
| Rust client | Cargo, edition `2021` | `clients/openframe-client` (`Cargo.toml`, `src/main.rs`) |
| Deployment manifests | Helm, ArgoCD | `manifests/apps`, `manifests/platform`, `manifests/datasources`, `manifests/tenant` |
| Shared configuration | Spring Cloud Config, YAML | `configs/base/*.yml` |
| CI workflows | GitHub Actions | `.github/workflows/*.yml` |

A large share of the actual business logic (API controllers, GraphQL datafetchers, client registration, stream enrichment, security, gateway routing) lives in the upstream `openframe-oss-lib` repository and is pulled in as a pinned Maven/Cargo dependency. If your change is to that shared behavior rather than to this repository's services, configs, or manifests, it belongs in the `openframe-oss-lib` repository instead — check `pom.xml` and `clients/openframe-client/Cargo.toml` for the exact dependency coordinates before assuming code lives here.

If your change touches the OpenFrame CLI tooling, that also lives outside this repository: see the external [`openframe-cli`](https://github.com/flamingo-stack/openframe-cli) project, its [installation guide](https://github.com/flamingo-stack/openframe-cli#installation), and its [documentation](https://github.com/flamingo-stack/openframe-cli/tree/main/docs).

## Code Style and Conventions

### Java / Spring Boot Services

- Every service module is a child `pom.xml` with `<parent><artifactId>openframe-parent</artifactId></parent>` pointing at the root `pom.xml`. Keep new modules consistent with the existing module layout (see `openframe/services/openframe-api/pom.xml`, `openframe/services/openframe-client/pom.xml`, etc.) — declare dependencies on the relevant `com.openframe.oss:*` artifact at `${openframe.libs.version}` rather than duplicating shared code locally.
- Annotation processing requires Lombok to be listed explicitly as a `maven-compiler-plugin` annotation processor path (JDK 23+ no longer auto-discovers processors on the classpath); follow the pattern already configured in the root `pom.xml`'s `pluginManagement`.
- Spring configuration properties introduced by this codebase **must** be namespaced under `openframe.oss-tenant.*` or `openframe.*` — both in YAML files under `configs/` and in `@ConditionalOnProperty` / `@Value` annotations. Top-level or ad-hoc property prefixes conflict with shared-library property resolution and will fail review.
- Kafka topic names **must** be declared under `openframe.oss-tenant.kafka.topics.inbound.<logical-name>.name` or `openframe.oss-tenant.kafka.topics.outbound.<logical-name>` in the service's base YAML config (see `configs/base/application.yml`, `configs/base/openframe-api.yml`). Hardcoded topic strings in `@KafkaListener` or `KafkaTemplate` calls are rejected in review — always reference the configured property placeholder.
- Security-sensitive dependency versions (e.g. `plexus-utils`, `bcprov-lts8on`, `libthrift`, `lz4-java`) are pinned in `dependencyManagement` specifically to stay past known HIGH/CRITICAL CVEs. Do not silently let a transitive dependency regress one of these pinned versions; if you must bump a BOM or parent, re-check these overrides still apply.
- Logging dependencies are centralized (`slf4j-api`, `logback-classic`, `logback-core`, `logstash-logback-encoder`); do not introduce an alternative logging framework in a service module.

### Rust Client

- The client (`clients/openframe-client`) is a thin binary (`src/main.rs`) over the `openframe-agent-lib` crate, pulled from `openframe-oss-lib` at a pinned git tag (currently `v0.0.5` in `clients/openframe-client/Cargo.toml`). Business logic for agent behavior belongs in that upstream library, not duplicated in this binary.
- Use the existing Cargo tasks for local iteration: `.vscode/tasks.json` defines `rust-build`, `rust-build-release`, `rust-test`, `rust-check`, and `rust-clippy`, all run with `cwd` set to the client directory. Run `cargo clippy` and `cargo test` before opening a pull request — `rust-analyzer.checkOnSave.command` is configured to `clippy` in `.vscode/settings.json`, so editor diagnostics should already surface most issues.
- Formatting is enforced via `rustfmt` (`editor.formatOnSave` is enabled for Rust files in `.vscode/settings.json`); do not hand-format around it.

### Deployment Manifests (Helm / ArgoCD)

- Each datasource, platform, or tenant component is its own Helm chart under `manifests/datasources/*`, `manifests/platform/*`, or `manifests/tenant`, each with its own `Chart.yaml` and `values.yaml`. Image and chart versions are pinned explicitly (for example `manifests/datasources/kafka/Chart.yaml` pins `~32.4.3`); do not float a version unless you also verify compatibility.
- ArgoCD application composition is centralized in `manifests/apps/values.yaml`, which assigns each application a sync wave (`-1` for namespaces, `0` for the rest) and project (`platform`, `datasources`, `default`). New components should follow this wave/project pattern rather than inventing a new ordering mechanism.
- Shared datasource connection details (MongoDB, Redis Cluster, Cassandra, Pinot) are defined once in `configs/base/application.yml`, not duplicated per service.

### CI Workflows

- Any `docker buildx build` step added to a workflow **must** be wrapped with `nick-fields/retry@v4` configured with `max_attempts: 3`, `retry_wait_seconds: 5`, and `timeout_minutes: 30`, with the build invoked via the `command:` key rather than `run:` — see the `Build and push image` step in `.github/workflows/release.yml` for the pattern to copy.
- Component and client matrices for CI (`images_matrix`, `clients_matrix`) are defined once in `.github/workflows/changes.yaml` and consumed by `.github/workflows/release.yml`. If you add a new service module or client target, register it there rather than hardcoding a parallel matrix elsewhere.

## Branch Naming

The repository's automated tooling reserves several branch-name prefixes for machine-created branches; avoid starting a manual feature branch with these, since they carry special handling in CI (for example, `.github/workflows/code-documentation.yml` excludes `ai-fix/`, `setup/`, and `code-documentation/` branches from triggering the code-graph job the same way a normal contributor branch does):

- `ai-fix/` — reserved for automated fix branches.
- `setup/` — reserved for hub setup branches.
- `code-documentation/` — reserved for the documentation pipeline's own branches (`DOCS_BRANCH_PREFIX` in `.github/workflows/code-documentation.yml`).

For your own work, use a short, descriptive branch name that signals the kind of change and the area it touches, for example:

```text
feature/openframe-api-device-filter
fix/gateway-route-timeout
chore/update-openframe-libs-version
```

Keep branch names lowercase with hyphens, and scope the name to the module or service you're changing (`openframe-api`, `openframe-gateway`, `openframe-client`, `manifests`, etc.) so reviewers and CI logs are easy to scan.

> Branches with no commits for 60 days are deleted automatically by the scheduled cleanup in `.github/workflows/cleanup.yml` (`stale-branches` job, `MAX_AGE_DAYS: "60"`). Keep active work pushed regularly, or expect to re-push after a long pause.

## Commit Message Format

Write commit messages as clear, imperative statements of what the commit does, scoped to the module or service affected when useful:

```text
openframe-gateway: fix WebSocket route timeout on reconnect
configs: namespace new feature flag under openframe.oss-tenant
manifests/datasources/kafka: bump chart dependency to ~32.5.0
```

Guidelines:

- Use the imperative mood ("fix", "add", "bump"), not past tense.
- Keep the first line short and specific; add a body if the change needs justification, especially for version pins, CVE-driven overrides, or anything touching `configs/base/`.
- Reference the relevant service or manifest directory in the subject line when a change is localized, so the CI change-detection in `.github/workflows/changes.yaml` and reviewers can map the commit to the affected component at a glance.
- Do not reference GitHub issue numbers — this repository does not use GitHub Issues. If context is needed, link to the relevant OpenMSP Slack discussion in the pull request description instead of the commit message.

## Pull Request Process

1. **Branch from the default branch (`main`)** and make your change in the appropriate module (see [Before You Start](#before-you-start)).
2. **Keep the change scoped.** The CI pipeline (`.github/workflows/changes.yaml`) only rebuilds images, clients, and the Helm chart for the paths your pull request actually touches, driven by `dorny/paths-filter`. A tightly scoped pull request builds faster and is easier to review.
3. **Open the pull request against `main`** on `flamingo-stack/openframe-oss-tenant`. Pull requests are listed at https://github.com/flamingo-stack/openframe-oss-tenant/pulls.
4. **Let CI run.** Pushing to `main` (or opening/updating a pull request) triggers:
   - `.github/workflows/code-documentation.yml`'s `code-graph` job, which re-indexes the code graph used by code review and documentation tooling.
   - `.github/workflows/flamingo-code-review.yml`, the automated review pipeline (see [Automated Code Review](#automated-code-review)).
   - On a push to `main` that touches `manifests/**`, `openframe/**`, `integrated-tools/**`, `pom.xml`, or `clients/**`, `.github/workflows/release.yml` builds and publishes affected service images, the Rust client binaries, and the `app-of-apps` Helm chart.
5. **Respond to review feedback** (see [Review Checklist](#review-checklist)) and to any CODEOWNERS-required approvals (see [Ownership](#ownership-codeowners)).
6. **Merge once approved and green.** There is no separate GitHub Discussions or Issues workflow tied to merging — coordinate any broader rollout communication via the OpenMSP Slack community.

### Requesting a Review On Demand

This repository's automated reviewer does not review automatically the moment a pull request is opened — a pull request rarely has everything a review needs at that point. Instead:

- An **invitation comment** is posted when the pull request enters review (opened, reopened, or marked ready for review). Check its box, or add the comment `@flamingo-review`, to request a pass.
- Use `@flamingo-review full` to force a full re-read of the cumulative diff instead of only the delta since the last reviewed commit.
- Adding the `flamingo-review` label also requests a pass; the label is consumed (removed) automatically once the request is picked up, so it can be re-added to ask again.
- Adding `flamingo-review-always` subscribes the pull request to review on every push, for higher-risk changes that warrant continuous scrutiny.

## Automated Code Review

`.github/workflows/flamingo-code-review.yml` enforces the organization's active rule catalog against new and changed code. A sample of the rules currently active and scoped to this repository's CI and configuration files:

| Rule ID | Applies To | Requirement |
|---|---|---|
| `OPENFRAM-002-4` | `configs/base/*.yml`, service Java sources | Kafka topic names must be declared under `openframe.oss-tenant.kafka.topics.{inbound\|outbound}.<logical-name>.name`; no hardcoded topic strings in `@KafkaListener`/`KafkaTemplate`. |
| `OPENFRAM-007-4` | `.github/workflows/*.yml` | `docker buildx build` steps must be wrapped with `nick-fields/retry@v4` (`max_attempts: 3`, `retry_wait_seconds: 5`, `timeout_minutes: 30`), invoked via `command:`. |
| `OPENFRAM-009-4` | `configs/**/*.yml`, service `src/main/resources/**/*.yml` | Custom configuration properties must be namespaced under `openframe.oss-tenant.*` or `openframe.*`. |

These are enforced mechanically; a pull request that violates one is likely to be flagged in review before a human even looks at it. Check `configs/base/application.yml` and `.github/workflows/release.yml` for working examples of each pattern before writing new config or CI code.

## Review Checklist

Before requesting review, verify:

- [ ] **Module placement** — the change lives in the right module (`openframe/services/<service>`, `clients/openframe-client`, `manifests/<area>`, `configs/base`) and does not duplicate logic that belongs in the upstream `openframe-oss-lib` library.
- [ ] **Dependency versions** — any new or bumped `com.openframe.oss:*` dependency uses `${openframe.libs.version}` (not a hardcoded version string), and any Rust dependency on `openframe-agent-lib` references a specific git tag, not a floating branch.
- [ ] **Configuration namespacing** — new Spring properties sit under `openframe.oss-tenant.*` or `openframe.*`; new Kafka topics are declared under `openframe.oss-tenant.kafka.topics.inbound.*`/`.outbound.*`, never hardcoded in listener annotations.
- [ ] **Security-pinned versions untouched or deliberately reviewed** — changes to `dependencyManagement` entries like `bcprov-lts8on`, `plexus-utils`, `libthrift`, or the `lz4-java` CVE override are called out explicitly in the pull request description.
- [ ] **CI workflow changes follow the retry pattern** for any new `docker buildx build` step, and any new buildable component is registered in `.github/workflows/changes.yaml`'s matrices rather than hand-rolled elsewhere.
- [ ] **Helm/ArgoCD changes** keep pinned chart/image versions explicit, and any new ArgoCD application is added to `manifests/apps/values.yaml` with an appropriate sync wave and project.
- [ ] **Rust changes** pass `cargo clippy` and `cargo test` locally, and formatting matches `rustfmt` defaults.
- [ ] **No invented links or issue references** — this repository does not use GitHub Issues or Discussions; do not reference them in commit messages, pull request descriptions, or comments.
- [ ] **CODEOWNERS respected** — the pull request touches only paths you're prepared to get sign-off on from the listed owning team (see below), and if it touches `/configs/base/`, a tech lead or head-of approval is expected in addition to the backend engineers' review.

## Ownership (CODEOWNERS)

`.github/CODEOWNERS` assigns review ownership by path (last match wins, so more specific paths below override broader ones above them):

| Path | Owning Team |
|---|---|
| `/openframe/` | `@flamingo-stack/backend-engineers` |
| `/clients/openframe-client/` | `@flamingo-stack/client-engineers` |
| `/configs/` | `@flamingo-stack/backend-engineers` |
| `/configs/base/` | `@flamingo-stack/tech-leads` and `@flamingo-stack/tech-heads-of` (overrides the broader `/configs/` rule) |
| `/manifests/` | `@flamingo-stack/devops-engineers` |
| `/.github/CODEOWNERS` | `@flamingo-stack/devops-engineers` |

A change under `/configs/base/` is reviewed by the more specific rule (tech leads and heads-of), not the general backend-engineers rule for `/configs/`. Plan for the right reviewers to be available before opening a pull request that touches shared, base-level configuration — it governs datasource connectivity and Kafka topic wiring for every service.

For environment setup and running the stack locally before you start making changes, see `../setup/environment.md` and `../setup/local-development.md`. For how the services and shared library modules fit together architecturally, see `../architecture/README.md` and `../../reference/architecture/README.md`.
