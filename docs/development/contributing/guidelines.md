at # Contributing Guidelines

OpenFrame OSS Tenant (`flamingo-stack/openframe-oss-tenant`) is the deployable tenant service for [OpenFrame](https://openframe.ai), part of the [Flamingo](https://flamingo.run) platform. It assembles Spring Boot services, the pinned OpenFrame OSS Library (`com.openframe.oss`, version `7.0.11`), the Rust `openframe-client` agent, and the Kubernetes/Helm manifests that deploy them. This guide explains how to propose a change: code style, branching, commit messages, the pull request process, and what a reviewer checks before approving.

> **No GitHub Issues or Discussions.** This project does not use GitHub Issues or GitHub Discussions for coordination. Planning, questions, and support happen on the [OpenMSP Slack community](https://www.openmsp.ai/) ([join here](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA)). Open a pull request directly for code changes; use Slack to discuss direction first for anything non-trivial.

For environment setup before you start contributing, see [Environment Setup](../setup/environment.md) and [Local Development](../setup/local-development.md). For how the modules fit together, see [Architecture Overview](../architecture/README.md) and the generated [Ecosystem Reference](../../reference/architecture/ecosystem.md).

## Repository Shape

This repository is a Maven multi-module project (root `pom.xml`, parented on `spring-boot-starter-parent` 4.1.1, Java 25) plus a Rust client crate. The modules under `openframe/services/` are declared in the root `pom.xml`:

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

Each service module is deliberately thin: it depends on a `*-service-core` or `*-core` artifact published by the external [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) repository (pinned at `${openframe.libs.version}` = `7.0.11` in the root `pom.xml`), and supplies only application wiring, Spring Cloud Config bootstrapping, and tenant-specific configuration. Before adding new domain logic here, check whether it belongs in `openframe-oss-lib` instead — most business logic (controllers, GraphQL data fetchers, device/ticket domain code) lives there, not in this repository.

The Rust agent lives at `clients/openframe-client` (`Cargo.toml` names the crate `openframe-client`, binary `openframe-client`) and depends on `openframe-agent-lib`, pulled via a Git tag dependency (`tag = "v0.0.5"`) from `openframe-oss-lib`.

Kubernetes/Argo CD manifests live under `manifests/` (`manifests/apps`, `manifests/datasources`, `manifests/platform`, `manifests/tenant`); shared Spring Cloud Config sits under `configs/base/`.

## Code Style and Conventions

### Java Services

- **Java 25**, Spring Boot 4.1.1, managed through the root `pom.xml`'s `<dependencyManagement>`. Do not introduce a dependency version inline in a service `pom.xml` when the root POM already manages it — add or bump the version property in the root `pom.xml` instead, so every module stays aligned.
- Lombok (`org.projectlombok:lombok`, pinned via `<lombok.version>`) is available repository-wide; the Maven Compiler Plugin is already configured with the Lombok and `spring-boot-configuration-processor` annotation processors (see the `pluginManagement` block in `pom.xml`) — do not remove or duplicate that configuration in a service `pom.xml`.
- Each service module's own `pom.xml` (for example `openframe/services/openframe-api/pom.xml`, `openframe/services/openframe-client/pom.xml`) should stay minimal: a `<parent>` pointing at `com.openframe:openframe-parent`, and only the `*-service-core`/`*-core` dependency plus any module-specific starter (`spring-cloud-starter-config`, `spring-boot-starter-web`, etc.). Follow this pattern for any new service module.
- Package naming follows `com.openframe.<service>` (e.g. `com.openframe.api`, `com.openframe.client`, `com.openframe.gateway`, `com.openframe.authz`, `com.openframe.stream`, `com.openframe.management`). Application entry points are named `<Service>Application` (see `ApiApplication`, `ClientApplication`, `GatewayApplication`, `ManagementApplication`, `ConfigServerApplication`, `OpenFrameAuthorizationServerApplication`, `ExternalApiApplication`, `StreamApplication`).
- Logging goes through SLF4J/Logback (`slf4j-api`, `logback-classic`, `logback-core`, `logstash-logback-encoder`), already on the classpath for every module via the root POM — do not add an alternative logging framework.
- Dependency versions that override the Spring Boot BOM (for example `jackson-bom.version`, `tomcat.version`, `bcprov-lts8on.version`) exist specifically to clear HIGH/CRITICAL CVEs flagged by security scanning. Do not downgrade these properties without understanding why they were pinned — check the inline comments in the root `pom.xml` properties block first.

### Rust Client

- The `clients/openframe-client` crate is a thin binary (`src/main.rs`) over the external `openframe-agent-lib` crate. Prefer adding behavior in `openframe-agent-lib` (in the `openframe-oss-lib` repository) unless the change is specific to this tenant's packaging.
- Format with `cargo fmt` and lint with `cargo clippy` before committing — the VS Code workspace (`.vscode/settings.json`) already configures `rust-analyzer.checkOnSave.command` to `clippy` and format-on-save for `.rs` files. Keep your local setup consistent with that.
- The CI release pipeline (`.github/workflows/release.yml`, job `build_clients`) builds `openframe-client` for macOS (`aarch64-apple-darwin`, `x86_64-apple-darwin`, combined into a universal binary) and Windows (`x86_64-pc-windows-msvc`), then signs both. Do not introduce platform-specific code that breaks either target.

### Kubernetes / Helm Manifests

- Manifests follow the Argo CD "app of apps" pattern under `manifests/apps`, `manifests/datasources`, `manifests/platform`, and `manifests/tenant`, each with its own `Chart.yaml` and `values.yaml`. When changing an image tag or chart dependency version, edit the `values.yaml`/`Chart.yaml` of the specific component — do not hardcode image references elsewhere.
- `CODEOWNERS` (`.github/CODEOWNERS`) requires review from `@flamingo-stack/devops-engineers` for any change under `/manifests/`, from `@flamingo-stack/backend-engineers` for `/openframe/` and `/configs/`, and additionally from `@flamingo-stack/tech-leads` and `@flamingo-stack/tech-heads-of` for `/configs/base/` specifically (shared Spring Cloud Config). Expect these teams to be requested automatically on your pull request.
- `/clients/openframe-client/` changes route to `@flamingo-stack/client-engineers`.

### CI Workflow Conventions

- Docker image builds in `.github/workflows/release.yml` must use `nick-fields/retry@v4` with `max_attempts: 3`, `retry_wait_seconds: 5`, and `timeout_minutes: 30`, with the build invoked via the step's `command:` key rather than `run:`. This is an enforced repository rule (`OPENFRAM-007-4`) — if you touch `build_images` or add a new image-building job, follow the same retry wrapper the existing `docker_build` step uses.
- The `changes` workflow (`.github/workflows/changes.yaml`) derives path filters per component from a single `IMAGES`/`CLIENTS`/`ADDONS` definition. If you add a new service module or client target, register it there so change detection and the release matrix pick it up — do not hand-maintain a second list of components elsewhere.

## Branch Naming and PR Process

### Branches

- Work happens on a topic branch cut from `main`; open a pull request against `main`.
- `.github/workflows/cleanup.yml` automatically deletes unprotected branches with no commits for 60 days (`MAX_AGE_DAYS: "60"`), running on a daily schedule. Keep topic branches short-lived — merge or close your pull request rather than letting a branch go stale.
- Avoid branch name prefixes that collide with automation-owned namespaces: `ai-fix/`, `setup/`, and `code-documentation/` are reserved for the organization's automated pipelines (see the exclusions in `.github/workflows/code-documentation.yml`'s `code-graph` job condition) and are treated differently by CI.
- A descriptive, hyphenated branch name that states the change (service and intent) makes the automatic `CODEOWNERS` review routing and the CI change-detection matrix easier to reason about, since both key off which paths your branch touches.

### Opening a Pull Request

1. **Keep the change scoped.** Because the `changes` workflow builds a matrix from path filters (service directories, `./pom.xml`, `./clients/openframe-client/**`, `./manifests/app-of-apps/**`), a pull request that touches many unrelated services triggers a correspondingly large build matrix. Prefer one logical change per pull request.
2. **Let CODEOWNERS routing work.** Reviewers are requested automatically based on the paths you changed (`.github/CODEOWNERS`): backend engineers for `/openframe/` and `/configs/`, tech leads and heads-of in addition for `/configs/base/`, devops engineers for `/manifests/`, client engineers for `/clients/openframe-client/`.
3. **Expect automated review.** This repository runs the Flamingo Code Review workflow (`.github/workflows/flamingo-code-review.yml`). It does **not** run automatically on every commit — it reviews on request. Ask for a pass by adding the `flamingo-review` label, or by commenting `@flamingo-review` (or `@flamingo-review full` to re-review the whole cumulative diff) on your open pull request. A checkbox in the bot's own summary comment can also be used to request a review. A label you add is consumed (removed) once the request is picked up, so you can add it again later to ask for another pass.
4. **Merge queue compatibility.** If your repository's branch protection requires the review check and the pull request enters a merge queue, the review workflow also runs on `merge_group` events.
5. **Do not open a GitHub Issue or Discussion.** Raise design questions or proposals on the OpenMSP Slack community first; the pull request itself is the artifact that gets reviewed and merged.
6. **CI builds only what changed.** The `changes` job (`.github/workflows/changes.yaml`) computes a `changes` map keyed by component; only services/clients whose paths changed are rebuilt by `release.yml`'s `build_images` and `build_clients` jobs on a push to `main`. A `workflow_dispatch` run builds everything regardless.

## Commit Message Format

This repository does not enforce a commit-lint tool in CI, but the following conventions keep history searchable and keep the per-component change detection described above meaningful:

- Write commits in the imperative mood ("Fix gateway WebSocket timeout", not "Fixed" or "Fixes").
- Scope the first line to the module or manifest you changed, e.g. `openframe-gateway: handle missing tenant header` or `manifests/datasources/kafka: bump chart to ~32.4.3`. This mirrors how the repository itself is organized (one Maven module or one manifest directory per concern) and makes `git log <path>` useful.
- Keep the subject line short (under ~72 characters) and add a body when the change needs explanation — particularly for:
  - Any change to a pinned dependency version in the root `pom.xml` (explain the CVE or compatibility reason, following the existing inline comments as a model).
  - Any change to `configs/base/` shared Spring Cloud Config, since it affects every service at once.
  - Any bump to `openframe.libs.version`, since it repins every `com.openframe.oss:*` artifact this repository consumes from `openframe-oss-lib`.
- Reference the relevant Slack discussion instead of a GitHub issue number, since issues are not used here.
- Squash fixup/"wip" commits before requesting review so the merged history reads as one coherent change per pull request.

## Review Checklist

Use this checklist before requesting a review, and expect reviewers to check the same points:

### General

- [ ] The change is scoped to one logical concern and touches the minimum set of modules/manifests needed.
- [ ] No business logic that belongs in `openframe-oss-lib` (controllers, GraphQL data fetchers, domain services) was added directly to a thin service module here instead.
- [ ] Any new or changed dependency version is added to the root `pom.xml`'s `<dependencyManagement>` or `<properties>`, not hardcoded in a service `pom.xml`.
- [ ] `openframe.libs.version` and any other shared property were not bumped incidentally as a side effect of an unrelated change.

### Java Services

- [ ] New service modules follow the existing thin-module pattern: a `<parent>` on `com.openframe:openframe-parent`, plus the appropriate `*-service-core`/`*-core` dependency and only the Spring starters actually required.
- [ ] Logging uses SLF4J/Logback, not `System.out` or an alternative framework.
- [ ] No duplicate annotation-processor or Lombok configuration was added outside the root POM's `pluginManagement`.
- [ ] Tests exist for new behavior; see [Testing](../testing/README.md) for the repository's test conventions.

### Rust Client

- [ ] `cargo fmt` and `cargo clippy` were run and pass cleanly.
- [ ] The change builds for both the macOS and Windows targets the release workflow compiles (`aarch64-apple-darwin`, `x86_64-apple-darwin`, `x86_64-pc-windows-msvc`), or an explanation is given if a target is intentionally unaffected.
- [ ] Any new dependency on `openframe-agent-lib` functionality is actually published at the pinned tag (`v0.0.5` in `clients/openframe-client/Cargo.toml`), not assumed from a newer unreleased version.

### Manifests / Configuration

- [ ] Image tags and chart versions are changed only in the relevant `values.yaml`/`Chart.yaml`, not duplicated elsewhere.
- [ ] Shared config changes under `configs/base/` are reviewed with the understanding that they affect every service (gateway routes, datasource hosts, Kafka/NATS bootstrap servers) simultaneously.
- [ ] CODEOWNERS-required reviewers (tech leads/heads-of for `configs/base/`, devops engineers for `manifests/`) have been requested or have approved.

### CI / Workflows

- [ ] Any new Docker build step wraps `docker buildx build` in `nick-fields/retry@v4` with `max_attempts: 3`, matching the existing convention enforced by rule `OPENFRAM-007-4`.
- [ ] Any new service module or client target is registered in `.github/workflows/changes.yaml`'s `IMAGES`/`CLIENTS` definitions so change detection, the release matrix, and image publishing pick it up automatically.
- [ ] Branch name does not collide with the reserved automation prefixes (`ai-fix/`, `setup/`, `code-documentation/`).

### Security

- [ ] No credentials, tokens, or secrets are introduced in source, manifests, or workflow files — see [Security](../security/README.md) for the repository's security practices.
- [ ] Dependency version overrides that exist to clear CVEs (Jackson, Tomcat, BouncyCastle, Thrift, etc., in the root `pom.xml` properties) are preserved unless the change explicitly addresses them with justification.

Once checks pass and the requested reviewers approve, the pull request can be merged into `main`. A push to `main` under `openframe/**`, `clients/**`, `manifests/**`, `integrated-tools/**`, or `pom.xml` triggers `.github/workflows/release.yml`, which rebuilds only the changed images/clients, publishes the `app-of-apps` Helm chart, and cuts a GitHub release — reflect that scope when deciding what belongs in a single pull request.

For getting your local environment running before you start, continue with [Environment Setup](../setup/environment.md); for day-to-day inner-loop workflows, see [Local Development](../setup/local-development.md).
