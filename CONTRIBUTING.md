# Contributing to OpenFrame OSS Tenant

Thank you for your interest in contributing to **OpenFrame OSS Tenant** (`flamingo-stack/openframe-oss-tenant`) — the deployable tenant service repository for [OpenFrame](https://openframe.ai) ([flamingo.run/openframe](https://www.flamingo.run/openframe)), built by [Flamingo](https://flamingo.run). This repository assembles Spring Boot application entry points (`openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`, `openframe-test`), the Kubernetes/Argo CD manifests that deploy them (`manifests/`), shared runtime configuration (`configs/base/`), and the Rust `openframe-client` agent under `clients/openframe-client`.

This guide covers setting up a development environment, the development workflow, code style and conventions, running and writing tests, reporting security issues, and where to find more documentation.

## Community and Communication

This project does **not** use GitHub Issues or GitHub Discussions for feature requests, bug reports, or general discussion. Coordination and support happen on the [OpenMSP Slack community](https://www.openmsp.ai/) ([join here](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA)).

GitHub pull requests remain the mechanism for proposing and reviewing code changes. Open a pull request directly for code changes; use Slack to discuss direction first for anything non-trivial, and reference the relevant Slack discussion in your pull request description instead of a GitHub issue number.

## How This Repository Fits the Ecosystem

Per the organization's repository graph (coverage: partial — one repository is not indexed, so an empty consumer list is not proof nothing depends on this repository), OpenFrame OSS Tenant publishes nine Maven artifacts under `com.openframe` (all `1.0.0-SNAPSHOT`) plus the `openframe_client` Cargo crate (`0.1.0`). It pins `com.openframe.oss:*` Maven artifacts and the `openframe_agent_lib` Cargo crate (tag `v0.0.5`) from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) at version `7.0.11`. No repository is currently recorded as consuming artifacts published from here.

A practical consequence: most domain logic (controllers, GraphQL data fetchers, authorization flows, client registration, gateway routing, stream processing) lives upstream in OpenFrame OSS Library, not in this repository. **Before writing new logic here, check whether it belongs in `openframe-oss-lib` instead.** Each service module (for example `openframe/services/openframe-api/pom.xml`) is deliberately thin: a `<parent>` pointing at `com.openframe:openframe-parent`, plus one `*-service-core`/`*-core` dependency and only the Spring starters actually needed.

The Rust agent at `clients/openframe-client` follows the same shape: `Cargo.toml` pins `openframe-agent-lib` to tag `v0.0.5` of the `openframe-oss-lib` Git repository, and `clients/openframe-client/src/main.rs` is a thin wrapper that delegates to it.

If you are touching the CLI surface exposed by the separately maintained [openframe-cli](https://github.com/flamingo-stack/openframe-cli) tool, work in that repository directly — see its [installation guide](https://github.com/flamingo-stack/openframe-cli#installation) and [documentation](https://github.com/flamingo-stack/openframe-cli/tree/main/docs). It is not part of this codebase.

## Setting Up a Development Environment

Do not try to piece a setup together from scratch here — follow the dedicated guides, which are kept current with the repository's actual structure:

1. [Introduction](./docs/getting-started/introduction.md) and [Prerequisites](./docs/getting-started/prerequisites.md) — orientation and tools you need before you start.
2. [Quick Start](./docs/getting-started/quick-start.md) and [First Steps](./docs/getting-started/first-steps.md) — get something running quickly.
3. [Environment Setup](./docs/development/setup/environment.md) — JDK (Java 25), Maven, the Rust toolchain, IDE configuration (VS Code launch configs and tasks), and required environment variables.
4. [Local Development](./docs/development/setup/local-development.md) — building and running services and the Rust agent locally, Spring Cloud Config, gateway routing, and debug configurations.
5. [Architecture Overview](./docs/development/architecture/README.md) — how the gateway, authorization server, API, client, management, and stream services fit together before you start changing code.

In short: the backend is a Maven multi-module project rooted at `pom.xml` (Spring Boot `4.1.1`, Java `25`, Spring Cloud `2025.1.3`), and the Rust agent lives at `clients/openframe-client/`, with its release build requiring the `OPENFRAME_VERSION` environment variable, consumed by `openframe-agent-lib`'s build script. The full toolchain list, verification commands, and IDE configuration live in [Environment Setup](./docs/development/setup/environment.md) — they are not duplicated here.

## Repository Ownership

Code ownership is enforced through `.github/CODEOWNERS`:

| Path | Owners |
|---|---|
| `/openframe/` | `@flamingo-stack/backend-engineers` |
| `/clients/openframe-client/` | `@flamingo-stack/client-engineers` |
| `/configs/` | `@flamingo-stack/backend-engineers` |
| `/configs/base/` | `@flamingo-stack/tech-leads` and `@flamingo-stack/tech-heads-of` (more specific than `/configs/`, last-match-wins) |
| `/manifests/` | `@flamingo-stack/devops-engineers` |
| `/.github/CODEOWNERS` | `@flamingo-stack/devops-engineers` |

A pull request touching `configs/base/` (the shared Spring Cloud Config values consumed by every service) always needs sign-off from a tech lead or head of, in addition to any other applicable owners.

## Development Workflow

### Branches

- Work happens on a topic branch cut from `main`; open a pull request against `main`. Do not push directly to `main`.
- Avoid branch name prefixes reserved for automation: `ai-fix/` (automated fix branches from the code review pipeline), `setup/` (pipeline setup branches), and `code-documentation/` (automated documentation pull requests) are reserved for the organization's automated pipelines.
- A scheduled `Cleanup` workflow (`.github/workflows/cleanup.yml`) automatically deletes unprotected branches with no commits in the last 60 days. Keep topic branches short-lived — merge or close your pull request rather than letting a branch go stale.
- Use a short, descriptive, hyphenated branch name that identifies the area and the change, for example a backend fix under `openframe/services/openframe-api` or a manifest change under `manifests/datasources`. Keep a branch scoped to one logical change so the corresponding pull request stays reviewable under a single CODEOWNERS path.

### Commits

This repository does not enforce a commit-lint tool in CI, but keep commits reviewable and keep the per-component change detection meaningful:

- Write commits in the imperative mood ("Fix gateway WebSocket timeout", not "Fixed" or "Fixes").
- Scope the first line to the module or manifest you changed, for example `openframe-gateway: handle missing tenant header` or `manifests/datasources/kafka: bump chart to ~32.4.3`.
- Explain *why* in the body when the change is not self-evident from the diff — the codebase's own commit history favors explaining the operational or security reasoning behind a change (see the CVE-pin comments in `pom.xml` as an example of the level of "why" expected in review). This matters particularly for a pinned dependency version change in the root `pom.xml`, a `configs/base/` change (it affects every service at once), or a bump to `openframe.libs.version` (it repins every `com.openframe.oss:*` artifact this repository consumes).
- Keep unrelated changes (a dependency bump, a manifest tweak, a code fix) in separate commits so a reviewer — or a future `git bisect` — can isolate them.
- Reference the relevant OpenMSP Slack discussion thread in the commit body when the change follows from one, since there is no GitHub Issue to link to.

### Opening a Pull Request

1. **Target `main`.** The release workflow (`.github/workflows/release.yml`) triggers on pushes to `main` that touch `manifests/**`, `openframe/**`, `integrated-tools/**`, `pom.xml`, or `clients/**`, so merges to `main` under those paths can trigger a build and publish of container images and the `app-of-apps` Helm chart. Avoid merging unfinished work into `main` under those paths.
2. **Keep the change scoped to one CODEOWNERS area where possible.** A pull request spanning `openframe/`, `clients/openframe-client/`, `configs/base/`, and `manifests/` simultaneously needs sign-off from every corresponding owning team.
3. **Let CI run.** Pushing to a pull request branch triggers the `changes` job (`.github/workflows/changes.yaml`) to detect which services, clients, or manifests changed, and the automated code review workflow (`.github/workflows/flamingo-code-review.yml`) evaluates the diff.
4. **Request a review pass explicitly.** The automated reviewer does not review every pushed commit by default. On a pull request you can:
   - Add the `flamingo-review` label to ask for one pass (the label is consumed automatically once the review starts).
   - Add the `flamingo-review-always` label to subscribe the pull request to a review on every subsequent push.
   - Post a new top-level comment starting with `@flamingo-review` (or `@flamingo-review full` to re-read the whole cumulative diff rather than only the delta since the last review).
5. **Do not open a GitHub Issue or Discussion for design questions.** Raise them in the OpenMSP Slack community before or alongside opening the pull request.
6. **Wait for required checks and CODEOWNERS approval before merging.** A pull request touching `configs/base/` specifically needs a tech lead or head of's review, per CODEOWNERS.

Merging to `main` with changes under `manifests/**`, `openframe/**`, `integrated-tools/**`, `pom.xml`, or `clients/**` runs version bumping, change detection, image builds, client builds, and Helm chart builds, then creates a GitHub Release with the built container images, Rust client archives, and the `app-of-apps` Helm chart. A merge to `main` under these paths is not just a code merge — it can cut a release.

## Code Style and Conventions

### Java Services (`openframe/services/**`)

All Java modules build from the root `pom.xml`, a Maven multi-module project under the parent `com.openframe:openframe-parent`, inheriting `spring-boot-starter-parent` `4.1.1` and targeting Java `25`. Key conventions to respect:

- **Lombok** (`org.projectlombok:lombok`) is used throughout; the Maven Compiler Plugin configures explicit `annotationProcessorPaths` for Lombok and `spring-boot-configuration-processor`, so a new module's `pom.xml` must not rely on classpath auto-discovery for annotation processing.
- Each service module (`openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`) is a thin Spring Boot application: its `pom.xml` depends on the matching `*-service-core` or `*-core` artifact from OpenFrame OSS Library plus `spring-cloud-starter-config` and `spring-boot-starter`. Business logic belongs in the upstream `*-service-core` library module, not inlined into the tenant application.
- Dependency versions for anything not managed by the Spring Boot BOM (Jackson, Tomcat, Plexus Utils, BouncyCastle, Thrift, async-http-client, lz4-java) are pinned explicitly in `<dependencyManagement>` in `pom.xml` to stay ahead of known HIGH/CRITICAL CVEs. Do not loosen or remove these pins without checking the comment next to each one.
- Application entry points follow the `*Application` naming convention (for example `ApiApplication`, `ClientApplication`, `GatewayApplication`, `ManagementApplication`, `StreamApplication`, `ConfigServerApplication`, `OpenFrameAuthorizationServerApplication`, `ExternalApiApplication`), each a single `@SpringBootApplication` class under its service's `src/main/java` tree.
- `com.openframe.oss:*` dependency versions are managed exclusively via the root `pom.xml`'s `${openframe.libs.version}` property. Never hardcode a version inline in a service `pom.xml`.
- When you need to test an unreleased change to `openframe-oss-lib` locally, install the library as `999-SNAPSHOT` and point `<openframe.libs.version>` at that coordinate for local testing only; do not commit that version bump as part of your pull request.

### Rust Client (`clients/openframe-client`)

The Rust client is a thin wrapper over the `openframe-agent-lib` crate pulled from OpenFrame OSS Library at tag `v0.0.5`. Active conventions for this code:

- Every `.rs` file begins with the repository's standard license header — do not add new source files without it.
- CI compiles with `RUSTFLAGS=-D warnings` and runs `clippy --deny clippy::all` across benches, tests, examples, and all features, so no new compiler or clippy warning may be introduced. Do not silence a warning with `#[allow(...)]` without a code comment explaining why the suppression is justified.
- Any `Regex` must be compiled once via a `static` wrapped in `once_cell::sync::Lazy` or `lazy_static!`, never constructed inline inside a function body.
- Fallible calls in service/client initialization paths that return `anyhow::Result` must use `.context("Failed to <verb> <component>")` before propagating with `?`; a bare `?` without context is not acceptable on initialization paths.
- Writes to JSON state files that other processes may read concurrently must use an atomic write pattern — write to a `.tmp` file, then rename into place — never a bare write to the final path.
- Prefer adding behavior in `openframe-agent-lib` (in `openframe-oss-lib`) unless the change is specific to this tenant's packaging — `main.rs` is intentionally a thin wrapper.

Local Rust tasks are defined in `.vscode/tasks.json` (`rust-build`, `rust-build-release`, `rust-test`, `rust-check`, `rust-clippy`, `rust-watch`) and can be run directly with `cargo build`, `cargo test`, `cargo check`, and `cargo clippy` from the client directory, matching what CI enforces. The `clients/openframe-client/Makefile` also wraps these as `make build`, `make fmt`, `make fmt-check`, `make clippy`, `make lint`, `make test`, and `make clean`.

### Manifests and Configuration

Helm charts and Argo CD application definitions live under `manifests/` (`manifests/apps`, `manifests/platform`, `manifests/datasources`, `manifests/tenant`). Shared Spring Cloud Config values live in `configs/base/`, with per-service overrides such as `configs/base/openframe-api.yml`, `configs/base/openframe-client.yml`, `configs/base/openframe-gateway.yml`, `configs/base/openframe-management.yml`, and `configs/base/openframe-stream.yml`. Follow the existing structure in these files (datasource host patterns such as `*.datasources.svc.cluster.local`, gateway route blocks) rather than introducing a new convention for a single service.

### Shell Scripts

The few shell scripts in this repository (under `manifests/datasources/mongodb/scripts` and `manifests/datasources/mongodb-meshcentral/scripts`) are entrypoint and readiness-check scripts invoked by the datasource Helm charts. Keep new scripts in that same pattern — small, single-purpose, invoked from a chart's `values.yaml` — rather than adding general-purpose tooling scripts to the repository root.

> Before writing new code, check whether the module you need already exists in OpenFrame OSS Library — much of the domain logic for API, authorization, gateway, client, and stream processing lives there, not in this repository. See [Architecture Overview](./docs/development/architecture/README.md) for the module map.

## Running and Writing Tests

Full testing conventions — unit tests under each service's `src/test/java`, the `TestConfig`/`TestConstants`/`TestUtils` pattern established in `openframe-api`, and how the `openframe-test` module drives end-to-end suites against a deployed environment — are documented in [Testing](./docs/development/testing/README.md). In short:

- Run the full reactor's unit tests from the repository root with `mvn test`, or scope to one module with `mvn -pl openframe/services/openframe-api -am test`.
- Every module already inherits `spring-boot-starter-test`, `spring-security-test` (test scope), and Mockito from the root `pom.xml`, so no additional per-module test dependency is needed.
- Follow the existing `openframe-api` pattern when adding a unit test: mirror the package under test in `src/test/java`, reuse or extend a `@TestConfiguration` like `TestConfig` (which mocks datastore clients and keeps `BCryptPasswordEncoder` real) instead of writing new mock wiring per test, and reuse `TestConstants` and `TestUtils` instead of inlining new literal fixtures.
- The Rust client has no local unit test suite beyond `cargo test` (`make test` in `clients/openframe-client`), since `main.rs` is a thin delegation to `openframe-agent-lib`, whose own tests live upstream.
- End-to-end suites live in OpenFrame OSS Library and are consumed here via `com.openframe.oss:openframe-test-service-core`; changes to a suite's behavior go to that upstream repository, while changes to the `openframe-test` runner itself (`TestApplication.java`, `SummaryLogger.java`) belong in this repository.
- The automated code review enforces Java conventions (including `OFJAVA-005` no magic literals, `OFJAVA-002` no method calls as arguments, `OFJAVA-003` `Optional` as a pipeline, `OFJAVA-013` never return or pass `null`) on test code with the same `**/*.java` scope as production code — see [Testing](./docs/development/testing/README.md) for the full rule list.

## Reporting Security Issues

Do not open a public GitHub issue, pull request, or community-channel post for a security problem. Report vulnerabilities privately following the process in [SECURITY.md](./SECURITY.md) — in short, email **security@flamingo.run** with the affected product or repository, what the issue is, and reproduction steps. SECURITY.md defines the full scope, acknowledgement and fix timelines, and safe-harbor terms for researchers.

## Where to Find More Documentation

- [docs/README.md](./docs/README.md) — the documentation entry point for this repository.
- [Development Overview](./docs/development/README.md) — the hub for all development documentation (environment, architecture, testing, security, contributing).
- [Architecture Overview](./docs/development/architecture/README.md) — how the gateway, services, shared libraries, and data stores fit together.
- [Security](./docs/development/security/README.md) — authentication, encryption, input validation, and vulnerability mitigation practices specific to this repository.
