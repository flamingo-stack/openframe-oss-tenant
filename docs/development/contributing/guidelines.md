# Contributing Guidelines

OpenFrame OSS Tenant is the deployable service and platform repository for the OpenFrame multi-service environment: Spring Boot applications (API, authorization server, client, config server, external API, gateway, management, stream), the Rust OpenFrame Client (`openframe_client`), and the Kubernetes/Helm/Argo CD manifests that deploy them. This document describes how to propose, format, and review a change in this repository.

Community discussion and support happen on the [OpenMSP Slack community](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA) (https://www.openmsp.ai/) — this project does not use GitHub Issues or GitHub Discussions for planning or support requests.

For environment setup before you contribute, see `../setup/environment.md` and `../setup/local-development.md`. For how the services fit together, see `../architecture/README.md` and `../../reference/architecture/README.md`.

## Repository Scope And Ownership

This repository owns the `openframe/services/*` Spring Boot applications, the `clients/openframe-client` Rust binary, `configs/`, and the `manifests/` Helm/Argo CD tree. Most of the actual service behavior (controllers, GraphQL datafetchers, data access, security, gateway filters) lives in the separately maintained **OpenFrame OSS Library** (`flamingo-stack/openframe-oss-lib`), consumed here at Maven coordinate `com.openframe.oss:*` version `7.0.11` and Cargo crate `openframe-agent-lib` tag `v0.0.5`. If your change belongs in shared business logic rather than in a tenant application's wiring, it likely belongs in that upstream repository instead.

Code ownership is enforced through `.github/CODEOWNERS`:

| Path | Owners |
|---|---|
| `/openframe/` | `@flamingo-stack/backend-engineers` |
| `/clients/openframe-client/` | `@flamingo-stack/client-engineers` |
| `/configs/` | `@flamingo-stack/backend-engineers` |
| `/configs/base/` | `@flamingo-stack/tech-leads` and `@flamingo-stack/tech-heads-of` (last-match-wins — more specific than `/configs/`) |
| `/manifests/` | `@flamingo-stack/devops-engineers` |
| `/.github/CODEOWNERS` | `@flamingo-stack/devops-engineers` |

A pull request touching `configs/base/` (the shared Spring Cloud Config values consumed by every service) requires review from a tech lead or head of, in addition to any other applicable owners.

The `openframe-cli` tool referenced in developer tooling is maintained in a separate repository, [flamingo-stack/openframe-cli](https://github.com/flamingo-stack/openframe-cli); contributions to the CLI itself go through that repository, not this one.

## Code Style And Conventions

### Java Services

All Java modules build from the root `pom.xml`, a Maven multi-module project under the parent `com.openframe:openframe-parent`, inheriting from `spring-boot-starter-parent` `4.1.1`. Key facts that style decisions must respect:

- **Java version:** `25` (see `<java.version>` in `pom.xml`).
- **Lombok** (`org.projectlombok:lombok`) is used throughout; the Maven Compiler Plugin is configured with explicit `annotationProcessorPaths` for Lombok and `spring-boot-configuration-processor` (JDK 23+ no longer auto-discovers processors on the classpath), so a new module's `pom.xml` must not rely on classpath auto-discovery for annotation processing.
- Each service module (`openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`) is a thin Spring Boot application: its `pom.xml` depends on the matching `*-service-core` or `*-core` artifact from OpenFrame OSS Library plus `spring-cloud-starter-config` and `spring-boot-starter`. Business logic belongs in the upstream `*-service-core` library module, not inlined into the tenant application — see, for example, how `openframe-api/pom.xml` depends on `openframe-api-service-core` rather than implementing controllers locally.
- Dependency versions for anything not managed by the Spring Boot BOM (Jackson, Tomcat, Plexus Utils, BouncyCastle, Thrift, async-http-client, lz4-java) are pinned explicitly in `<dependencyManagement>` in `pom.xml` to stay ahead of known HIGH/CRITICAL CVEs. Do not loosen or remove these pins without checking the comment next to each one; they exist for a documented security reason.
- Application entry points follow the `*Application` naming convention (for example `ApiApplication`, `ClientApplication`, `GatewayApplication`, `ManagementApplication`, `StreamApplication`, `ConfigServerApplication`, `OpenFrameAuthorizationServerApplication`, `ExternalApiApplication`), each a single `@SpringBootApplication` class under its service's `src/main/java` tree.

### Rust Client

The Rust client (`clients/openframe-client`, crate `openframe-client`, binary `openframe-client`) is a thin wrapper over the `openframe-agent-lib` crate pulled from OpenFrame OSS Library at tag `v0.0.5`. Active review rules for this code enforce:

- Every `.rs` file begins with the standard Apache-2.0 license header (NATS Authors boilerplate) — do not add new source files without it.
- CI compiles with `RUSTFLAGS=-D warnings` and runs `clippy --deny clippy::all` across benches, tests, examples, and all features, so no new compiler or clippy warning may be introduced. Do not silence a warning with `#[allow(...)]` without a code comment explaining why the suppression is justified.
- Any `Regex` must be compiled once via a `static` wrapped in `once_cell::sync::Lazy` or `lazy_static!`, never constructed inline inside a function body.
- Fallible calls in service/client initialization paths that return `anyhow::Result` must use `.context("Failed to <verb> <component>")` before propagating with `?`; a bare `?` without context is not acceptable on initialization paths.
- Writes to JSON state files that other processes (for example PowerShell scripts or the booting agent) may read concurrently must use an atomic write pattern — write to a `.tmp` file, then `fs::rename` into place — never a bare `fs::write` to the final path.

Local Rust tasks are defined in `.vscode/tasks.json` (`rust-build`, `rust-build-release`, `rust-test`, `rust-check`, `rust-clippy`, `rust-watch`) and can be run directly with `cargo build`, `cargo test`, `cargo check`, and `cargo clippy` from the client directory, matching what CI enforces.

### Manifests And Configuration

Helm charts and Argo CD application definitions live under `manifests/` (`manifests/apps`, `manifests/platform`, `manifests/datasources`, `manifests/tenant`). Shared Spring Cloud Config values live in `configs/base/`, with per-service overrides such as `configs/base/openframe-api.yml`, `configs/base/openframe-client.yml`, `configs/base/openframe-gateway.yml`, `configs/base/openframe-management.yml`, and `configs/base/openframe-stream.yml`. Follow the existing structure in these files (datasource host patterns such as `*.datasources.svc.cluster.local`, gateway route blocks) rather than introducing a new convention for a single service.

### Shell Scripts

The few shell scripts in this repository (under `manifests/datasources/mongodb/scripts` and `manifests/datasources/mongodb-meshcentral/scripts`) are entrypoint and readiness-check scripts invoked by the datasource Helm charts. Keep new scripts in that same pattern — small, single-purpose, invoked from a chart's `values.yaml` — rather than adding general-purpose tooling scripts to the repository root.

> **Note:** Before writing new code, check `../../reference/architecture/README.md` for the module that already implements related behavior in OpenFrame OSS Library — much of the domain logic for API, authorization, gateway, client, and stream processing lives there, not in this repository.

## Branch Naming And PR Process

### Branches

This repository's automation reserves and recognizes the following branch prefixes; avoid creating a feature or fix branch with these prefixes unless you are intentionally using the corresponding automation:

| Prefix | Meaning |
|---|---|
| `ai-fix/` | Reserved for automated fix branches created by the code review pipeline. |
| `setup/` | Reserved for pipeline setup branches. |
| `code-documentation/` | Reserved for automated documentation pull requests (`DOCS_BRANCH_PREFIX`). |

For your own work, branch from `main` using a short, descriptive name that identifies the area and the change, for example a backend fix under `openframe/services/openframe-api` or a manifest change under `manifests/datasources`. Keep branch names scoped to one logical change so the corresponding pull request stays reviewable under a single CODEOWNERS path.

> **Stale branch cleanup:** a scheduled `Cleanup` workflow (`.github/workflows/cleanup.yml`) deletes unprotected branches with no commit in the last 60 days. Keep your branch active or expect it to be pruned automatically if you step away from it for an extended period.

### Opening A Pull Request

1. **Target `main`.** The release workflow (`.github/workflows/release.yml`) triggers on pushes to `main` that touch `manifests/**`, `openframe/**`, `integrated-tools/**`, `pom.xml`, or `clients/**`, so merges to `main` can trigger a build and publish of container images and the `app-of-apps` Helm chart.
2. **Keep the change scoped to one CODEOWNERS area where possible.** A pull request spanning `openframe/`, `clients/openframe-client/`, `configs/base/`, and `manifests/` simultaneously will need sign-off from every corresponding owning team.
3. **Let CI run.** Pushing to a pull request branch triggers the `changes` job (`.github/workflows/changes.yaml`) to detect which services, clients, or manifests changed, and the automated code review workflow (`.github/workflows/flamingo-code-review.yml`) evaluates the diff.
4. **Requesting a review pass explicitly.** The automated reviewer does not review every pushed commit by default. On a pull request you can:
   - Add the `flamingo-review` label to ask for one pass (the label is consumed automatically once the review starts).
   - Add the `flamingo-review-always` label to subscribe the pull request to a review on every subsequent push.
   - Post a new top-level comment starting with `@flamingo-review` (or `@flamingo-review full` to re-read the whole cumulative diff rather than only the delta since the last review).
5. **Do not open a GitHub Issue or Discussion for design questions.** Raise them in the OpenMSP Slack community before or alongside opening the pull request.
6. **Wait for required checks and CODEOWNERS approval before merging.** A pull request touching `configs/base/` specifically needs a tech lead or head of's review, per CODEOWNERS.

### What Triggers A Release

Merging to `main` with changes under `manifests/**`, `openframe/**`, `integrated-tools/**`, `pom.xml`, or `clients/**` runs `version` (auto patch bump unless a version was supplied via `workflow_dispatch`), `changes`, `build_images`, `build_clients`, and `build_helm`, then creates a GitHub Release with the built container images, Rust client archives, and the `app-of-apps` Helm chart. Understand that a merge to `main` under these paths is not just a code merge — it can cut a release. Avoid merging unfinished work into `main` under those paths.

## Commit Message Format

This repository does not enforce a commit-message linter in the material reviewed here, but write commits that are useful for the generated release notes and for reviewers tracing a change back to intent:

- Use a short, imperative summary line (for example, "Fix NATS reconnect backoff in agent session" rather than "fixed bug").
- Scope the summary to the module or service affected when it helps a reviewer, for example prefixing with the service name (`openframe-gateway: ...`) or the client (`client: ...`).
- Explain *why* in the body when the change is not self-evident from the diff — the codebase's own commit history favors explaining the operational or security reasoning behind a change (see the CVE-pin comments in `pom.xml` as an example of the level of "why" expected in review).
- Keep unrelated changes (a dependency bump, a manifest tweak, a code fix) in separate commits so a reviewer — or a future `git bisect` — can isolate them.
- Reference the OpenMSP Slack discussion thread or decision in the commit body when the change follows from one, since there is no GitHub Issue to link to.

## Review Checklist

Before requesting review, and again before approving someone else's pull request, check the following:

### General

- [ ] The change is scoped to one logical concern and touches the minimum CODEOWNERS areas needed.
- [ ] If the change belongs in shared business logic consumed via `com.openframe.oss:*` or `openframe-agent-lib`, it is proposed in OpenFrame OSS Library instead of duplicated here.
- [ ] No GitHub Issue/Discussion link is used as the source of truth for context — a Slack thread or inline explanation is used instead.
- [ ] GitHub URLs and references in docs or comments use `flamingo-stack/openframe-oss-tenant`, never a placeholder or upstream fork name.

### Java / Maven Changes

- [ ] New dependencies declare an explicit version, consistent with how `pom.xml` pins versions in `<dependencyManagement>`, and do not silently widen a version already pinned there for a CVE fix.
- [ ] A new service module follows the existing `*Application` entry-point pattern and depends on the matching `*-service-core`/`*-core` library artifact rather than reimplementing shared logic.
- [ ] Lombok and `spring-boot-configuration-processor` annotation processing still resolve correctly (no reliance on classpath auto-discovery).
- [ ] Changes to `configs/base/*.yml` are reviewed by a tech lead or head of, as CODEOWNERS requires.

### Rust Client Changes

- [ ] New `.rs` files carry the Apache-2.0 license header.
- [ ] The change compiles clean under `RUSTFLAGS=-D warnings` and passes `cargo clippy --deny clippy::all` across tests, benches, examples, and all features.
- [ ] Any new `Regex` is defined as a `static` via `once_cell::sync::Lazy` or `lazy_static!`, not constructed inline.
- [ ] Fallible initialization calls use `.context("Failed to <verb> <component>")` rather than a bare `?`.
- [ ] Writes to shared JSON state files use the atomic tmp-file-then-rename pattern, not a direct `fs::write` to the final path.

### Manifests / Configuration Changes

- [ ] Helm `values.yaml` and `Chart.yaml` changes under `manifests/datasources/*`, `manifests/platform/*`, or `manifests/tenant` follow the existing image/registry and chart-dependency conventions already used by sibling charts.
- [ ] Gateway route changes in `configs/base/openframe-gateway.yml` are checked against the actual downstream service (`openframe-api`, `openframe-client`, `openframe-external-api`, `openframe-authorization-server`, frontend) they are meant to route to.
- [ ] A change affecting what the release workflow publishes (new service, new image, new Helm chart) is reflected in `.github/workflows/changes.yaml`'s component definitions so CI picks it up correctly.

### Before Merge

- [ ] All required CI checks (change detection, build, automated code review) have completed.
- [ ] CODEOWNERS approval has been obtained for every path touched, including the stricter `configs/base/` requirement where applicable.
- [ ] You understand that merging to `main` under `manifests/**`, `openframe/**`, `integrated-tools/**`, `pom.xml`, or `clients/**` can trigger an automatic release build and publish.

For how to get the local environment running before making a change, continue with `../setup/environment.md` and `../setup/local-development.md`. For the repository's overall architecture and how services route to one another, see `../architecture/README.md`.
