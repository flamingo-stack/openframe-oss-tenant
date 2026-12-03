# Contributing to OpenFrame OSS Tenant

Thank you for your interest in contributing to **OpenFrame OSS Tenant** (`flamingo-stack/openframe-oss-tenant`) — the deployable tenant service repository for [OpenFrame](https://openframe.ai) ([flamingo.run/openframe](https://www.flamingo.run/openframe)), built by [Flamingo](https://flamingo.run). This repository assembles Spring Boot application entry points (`openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`, `openframe-test`), the Kubernetes/Argo CD manifests that deploy them (`manifests/`), shared runtime configuration (`configs/base/`), and the Rust `openframe-client` agent under `clients/openframe-client`.

This guide covers setting up a development environment, the development workflow, code style and conventions, running and writing tests, reporting security issues, and where to find more documentation.

## Community And Communication

This project does **not** use GitHub Issues or GitHub Discussions for feature requests, bug reports, or general discussion. Coordination and support happen on the [OpenMSP Slack community](https://www.openmsp.ai/) ([join here](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA)).

GitHub pull requests remain the mechanism for proposing and reviewing code changes. Open a pull request directly for code changes; use Slack to discuss direction first for anything non-trivial, and reference the relevant Slack discussion in your pull request description instead of a GitHub issue number.

## How This Repository Fits The Ecosystem

Per the organization's repository graph (coverage: partial — one repository is not indexed, so an empty consumer list is not proof nothing depends on this repository), OpenFrame OSS Tenant publishes nine Maven artifacts under `com.openframe` (all `1.0.0-SNAPSHOT`) plus the `openframe_client` Cargo crate (`0.1.0`). It pins `com.openframe.oss:*` Maven artifacts and the `openframe_agent_lib` Cargo crate (tag `v0.0.5`) from the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) at version `7.0.11`. No repository is currently recorded as consuming artifacts published from here.

A practical consequence: most domain logic (controllers, GraphQL data fetchers, authorization flows, client registration, gateway routing, stream processing) lives upstream in OpenFrame OSS Library, not in this repository. **Before writing new logic here, check whether it belongs in `openframe-oss-lib` instead.** Each service module (for example `openframe/services/openframe-api/pom.xml`) is deliberately thin: a `<parent>` pointing at `com.openframe:openframe-parent`, plus one `*-service-core`/`*-core` dependency and only the Spring starters actually needed.

The Rust agent at `clients/openframe-client` is the same shape: `Cargo.toml` pins `openframe-agent-lib` to tag `v0.0.5` of the `openframe-oss-lib` Git repository, and `clients/openframe-client/src/main.rs` is a thin wrapper that delegates to it.

If you are touching the CLI surface exposed by the separately maintained [openframe-cli](https://github.com/flamingo-stack/openframe-cli) tool, work in that repository directly — see its [installation guide](https://github.com/flamingo-stack/openframe-cli#installation) and [documentation](https://github.com/flamingo-stack/openframe-cli/tree/main/docs). It is not part of this codebase.

## Setting Up A Development Environment

Do not try to piece a setup together from scratch here — follow the dedicated guides, which are kept current with the repository's actual structure:

1. [Introduction](./docs/getting-started/introduction.md) and [Prerequisites](./docs/getting-started/prerequisites.md) — orientation and tools you need before you start.
2. [Quick Start](./docs/getting-started/quick-start.md) and [First Steps](./docs/getting-started/first-steps.md) — get something running quickly.
3. [Environment Setup](./docs/development/setup/environment.md) — JDK (Java 25), Maven, the Rust toolchain, IDE configuration (VS Code launch configs and tasks), and required environment variables.
4. [Local Development](./docs/development/setup/local-development.md) — building and running services and the Rust agent locally, Spring Cloud Config, gateway routing, and debug configurations.
5. [Architecture Overview](./docs/development/architecture/README.md) — how the gateway, authorization server, API, client, management, and stream services fit together before you start changing code.

In short: the backend is a Maven multi-module project rooted at `pom.xml` (Spring Boot `4.1.1`, Java `25`, Spring Cloud `2025.1.3`), and the Rust agent lives at `clients/openframe-client/`, with its release build requiring the `OPENFRAME_VERSION` environment variable, consumed by `openframe-agent-lib`'s build script. The full toolchain list, verification commands, and IDE configuration live in [Environment Setup](./docs/development/setup/environment.md) — they are not duplicated here.

## Development Workflow

### Branches

- Work happens on a topic branch cut from `main`; open a pull request against `main`. Do not push directly to `main`.
- Avoid branch name prefixes reserved for automation: `ai-fix/`, `setup/`, and `code-documentation/` are treated differently by CI and are reserved for the organization's automated pipelines.
- A scheduled cleanup workflow automatically deletes unprotected branches with no commits for 60 days. Keep topic branches short-lived — merge or close your pull request rather than letting a branch go stale.
- A descriptive, hyphenated branch name that states the service and the intent of the change makes the automatic CODEOWNERS review routing and the CI change-detection matrix easier to reason about, since both key off which paths your branch touches.

### Commits

This repository does not enforce a commit-lint tool in CI, but keep commits reviewable and keep the per-component change detection meaningful:

- Write commits in the imperative mood ("Fix gateway WebSocket timeout", not "Fixed" or "Fixes").
- Scope the first line to the module or manifest you changed, e.g. `openframe-gateway: handle missing tenant header` or `manifests/datasources/kafka: bump chart to ~32.4.3`.
- Keep the subject line short (under ~72 characters) and add a body when the change needs explanation — particularly for a pinned dependency version change in the root `pom.xml` (explain the CVE or compatibility reason), a `configs/base/` change (it affects every service at once), or a bump to `openframe.libs.version` (it repins every `com.openframe.oss:*` artifact this repository consumes).
- Reference the relevant Slack discussion instead of a GitHub issue number, since issues are not used here.
- Squash fixup/"wip" commits before requesting review so the merged history reads as one coherent change per pull request.

### Opening A Pull Request

1. **Keep the change scoped.** CI builds a matrix from path filters (service directories, `./pom.xml`, `./clients/openframe-client/**`, `./manifests/app-of-apps/**`); a pull request touching many unrelated services triggers a correspondingly large build matrix. Prefer one logical change per pull request.
2. **Let CODEOWNERS routing work.** `.github/CODEOWNERS` requests reviewers automatically based on the paths you changed: `@flamingo-stack/backend-engineers` for `/openframe/` and `/configs/`, additionally `@flamingo-stack/tech-leads` and `@flamingo-stack/tech-heads-of` for `/configs/base/` specifically (the shared Spring Cloud Config every service reads), `@flamingo-stack/devops-engineers` for `/manifests/`, and `@flamingo-stack/client-engineers` for `/clients/openframe-client/`.
3. **Request automated review explicitly.** This repository runs the Flamingo Code Review workflow. It does not review automatically on every commit — ask for a pass by adding the `flamingo-review` label, by commenting `@flamingo-review` (or `@flamingo-review full` to re-review the whole cumulative diff), or via the checkbox in the bot's own summary comment. A label is consumed once the request is picked up, so you can add it again later for another pass.
4. **Merge queue compatibility.** If branch protection requires the review check and your pull request enters a merge queue, the review workflow also runs on `merge_group` events.
5. **Do not open a GitHub Issue or Discussion.** Raise design questions on the OpenMSP Slack community first; the pull request itself is the artifact that gets reviewed and merged.
6. **CI builds only what changed.** The `changes` workflow computes a per-component map; only services/clients whose paths changed are rebuilt by the release workflow's image and client build jobs on a push to `main`. A manual `workflow_dispatch` run builds everything regardless.

Once checks pass and the requested reviewers approve, the pull request can be merged into `main`. A push to `main` under `openframe/**`, `clients/**`, `manifests/**`, `integrated-tools/**`, or `pom.xml` triggers the release workflow, which rebuilds only the changed images/clients and publishes the `app-of-apps` Helm chart — keep that scope in mind when deciding what belongs in a single pull request.

## Code Style And Conventions

Code style in this repository is enforced by the automated reviewer against a published rules catalog, scoped to the languages and paths a pull request touches. The highlights below are the ones most relevant to day-to-day contributions.

### Java Services (`openframe/services/**`)

- **Constructor injection only.** Spring-managed beans use `private final` fields with `@RequiredArgsConstructor` and `@Slf4j` for logging; field injection via `@Autowired` and hand-rolled `Logger` fields are not used.
- **No method call as an argument.** Never call a method inside another call's argument list — extract to a named local first (CI-enforced via PMD's `NoMethodCallAsArgument`, priority 1).
- **`Optional` is a pipeline, not a value you unwrap.** Use `map`/`filter`/`ifPresent`/`orElseThrow`; never call `.get()`, and never use `Optional` as a parameter or field type.
- **No magic numbers or strings** — name constants instead, the way the test fixtures in `openframe-api` name `TEST_CLIENT_ID`, `TEST_ACCESS_TOKEN`, etc.
- **No inline defaults on `@Value` properties** — every property must be explicit per environment; prefer `@ConfigurationProperties` for grouped configuration.
- **No `null` returned or passed** — return a real object or throw; use `Optional` only for genuinely absent values.
- **Exceptions are unchecked**, with domain errors as dedicated types handled in one centralized `@RestControllerAdvice`; catch only what you can actually handle.
- **Logging goes through SLF4J** (`slf4j-api`, `logback-classic`) with parameterized messages (`log.info("Processing device {}", deviceId)`), never string concatenation, `System.out`, or `printStackTrace`. Never log secrets or PII.
- **Lambdas fit on one line**; extract multi-line bodies to named methods or method references.
- **Dependency versions on `com.openframe.oss:*` and `com.openframe.saas:*` artifacts are managed exclusively in the root `pom.xml`'s `<dependencyManagement>`**, referenced by the `${openframe.libs.version}` property. Never hardcode a version, and never add one inline in a service `pom.xml`.
- **Local shared-library development** (when you need to test an unreleased change to `openframe-oss-lib`) uses the `999-SNAPSHOT` handshake: build and install the library locally as `999-SNAPSHOT`, point `<openframe.libs.version>` at `999-SNAPSHOT` for your local testing, and do not commit that version bump or publish a snapshot release as part of the pull request.
- Package naming follows `com.openframe.<service>` (e.g. `com.openframe.api`, `com.openframe.gateway`, `com.openframe.authz`); application entry points are named `<Service>Application`.

Each service module's own `pom.xml` should stay minimal: a `<parent>` pointing at `com.openframe:openframe-parent`, and only the `*-service-core`/`*-core` dependency plus any module-specific starter. Follow this pattern for any new service module, and register it in the CI change-detection definitions if you add one.

### Rust Client (`clients/openframe-client`)

- Format with `cargo fmt` and lint with `cargo clippy` before committing; the repository's CI enforces `RUSTFLAGS: "-D warnings"` and runs clippy with `--deny clippy::all`. Do not suppress a warning with `#[allow(...)]` without a comment explaining why.
- Every fallible call in client initialization code that returns `anyhow::Result` must attach context via `.context("...")` before propagating with `?` — bare `?` is not acceptable on initialization paths.
- Rust source files follow the repository's standard license header convention.
- Writes to shared JSON state files that other processes may read concurrently must use an atomic tmp-then-rename pattern, not a bare write to the final path.
- Prefer adding behavior in `openframe-agent-lib` (in `openframe-oss-lib`) unless the change is specific to this tenant's packaging — `main.rs` is intentionally a thin wrapper.
- The release pipeline builds `openframe-client` for macOS (`aarch64-apple-darwin`, `x86_64-apple-darwin`, combined into a universal binary) and Windows (`x86_64-pc-windows-msvc`). Do not introduce platform-specific code that breaks either target.

### Kubernetes / Helm Manifests

- Manifests follow the Argo CD "app of apps" pattern under `manifests/apps`, `manifests/datasources`, `manifests/platform`, and `manifests/tenant`, each with its own `Chart.yaml` and `values.yaml`. Change an image tag or chart dependency version only in the relevant `values.yaml`/`Chart.yaml` — never hardcode an image reference elsewhere.
- Every Deployment, Job, StatefulSet, and init container must declare both a pod-level `podSecurityContext` and a container-level `securityContext`, with `runAsNonRoot: true`, explicit non-zero `runAsUser`/`runAsGroup`/`fsGroup`, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`, `privileged: false`, `readOnlyRootFilesystem: true`, and `seccompProfile.type: RuntimeDefault`. Copy the block from an existing, already-hardened entry rather than writing one from scratch.
- `.github/CODEOWNERS` requires review from `@flamingo-stack/devops-engineers` for any change under `/manifests/`.

### CI Workflow Conventions

- Docker image build steps must wrap `docker buildx build` in `nick-fields/retry@v4` with `max_attempts: 3`, `retry_wait_seconds: 5`, and `timeout_minutes: 30`, invoked via the step's `command:` key rather than `run:` — this is an enforced repository rule. Follow the same retry wrapper if you touch an image-building job or add a new one.
- The `changes` workflow derives path filters per component from a single definition. If you add a new service module or client target, register it there so change detection and the release matrix pick it up — do not hand-maintain a second list of components elsewhere.

## Running And Writing Tests

Full testing conventions, including the `openframe-test` integration runner and Helm chart tests, are documented in [Testing](./docs/development/testing/README.md); the summary below covers what a contributor needs to know before opening a pull request.

### Java Unit Tests

The parent `pom.xml` is a Maven multi-module project; run the full reactor's tests from the repository root:

```bash
mvn test
```

To run tests for a single service module (for example `openframe-api`, where the shared `TestConfig`/`TestUtils`/`TestConstants` fixtures live):

```bash
mvn test -pl openframe/services/openframe-api
```

New unit tests inherit the parent `pom.xml`'s test dependencies automatically (`spring-boot-starter-test`, `spring-security-test`, `mockito-core`, `mockito-junit-jupiter`), so there is no per-module setup required to start writing JUnit/Mockito tests. Follow the established `openframe-api` pattern for new test infrastructure:

- A `TestConstants` class for literal values used across a module's tests.
- A `TestUtils` class for fixture builders and serialization helpers.
- A `TestConfig` (`@TestConfiguration`) that replaces infrastructure beans (`MongoTemplate`, `RedisTemplate`, `KafkaTemplate`, `CassandraTemplate`, the Pinot `Connection`, `UserRepository`) with `@Bean @Primary` Mockito mocks, while leaving `PasswordEncoder` as a real `BCryptPasswordEncoder`.
- Narrowly scoped utility classes (like an `AuthenticationManager` stub that always throws, for exercising one failure path) for a single concern.

New or changed test code is subject to the same active review rules as production code (constructor extraction, `Optional` as a pipeline, named constants, no Javadoc blocks, single-responsibility fixture classes, and more) — check the rules that apply to the files you are touching before adding substantial new test infrastructure.

### Rust Client Tests

```bash
cd clients/openframe-client
cargo test
cargo clippy
```

`main.rs` delegates to `openframe-agent-lib`, so most agent behavior is tested upstream in `openframe-oss-lib`; this crate's own test surface is thin.

### The `openframe-test` Integration Service

`openframe-test` is a deployable service, not a local unit-test module: it runs an end-to-end JUnit suite (registration, then OSS, then reset phases) against a live tenant and reports results via Allure and Slack. The domain test content it discovers and runs comes from the upstream `com.openframe.oss:openframe-test-service-core` artifact. Changes in this repository to `openframe-test` are mostly about wiring — which tagged phases run, how results are reported — rather than the test logic itself. See [Testing](./docs/development/testing/README.md) for the full phase sequence and exit-code contract.

### Helm Chart Tests

`manifests/app-of-apps/tests/` contains helm-unittest-style YAML suites validating the rendered Argo CD manifests. Add a new `it:` case following the existing `asserts:`/`set:` structure, scoped to the template(s) you are validating, when you change `templates/argocd-apps.yaml` or `templates/projects.yaml`.

### Where New Test Logic Belongs

- **Service-local unit tests** (mocking a single bean, verifying a controller or filter in isolation) belong in that service's own `src/test/java` tree.
- **Cross-service, end-to-end, or tenant-level behavioral tests** belong upstream in `openframe-test-service-core` in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), not in this repository's service modules. This repository only wires up which tagged suites `openframe-test` discovers and runs.
- **Helm/manifest behavior** gets a new test case under `manifests/app-of-apps/tests/`.

## Reporting Security Issues

Do not report a security vulnerability through a GitHub issue, pull request, or Slack message. Follow the process in [SECURITY.md](./SECURITY.md): email `security@flamingo.run` with the affected product/repository, what the issue is, and reproduction steps. For how authentication, authorization, tenant isolation, and secret handling work in this repository day to day, see [Security](./docs/development/security/README.md).

## Where To Find More Documentation

- [docs/README.md](./docs/README.md) — the documentation hub for this repository.
- [Architecture Overview](./docs/development/architecture/README.md) — service boundaries, gateway routing, and data/messaging infrastructure.
- [Environment Setup](./docs/development/setup/environment.md) and [Local Development](./docs/development/setup/local-development.md) — full toolchain, IDE configuration, and day-to-day workflow.
- [Testing](./docs/development/testing/README.md) and [Security](./docs/development/security/README.md) — deeper coverage of the topics summarized above.
- [LICENSE.md](./LICENSE.md) — the Flamingo AI Unified License governing this repository's source code.
