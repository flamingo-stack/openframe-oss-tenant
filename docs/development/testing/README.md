## Overview

OpenFrame OSS Tenant is the deployable, multi-service tenant platform for OpenFrame: a Maven multi-module Java project (Spring Boot 4.1.1, Java 25) plus a thin Rust client (`clients/openframe-client`), assembled with Helm/Argo CD manifests. The Java services under `openframe/services` consume shared behavior from the OpenFrame OSS Library (`com.openframe.oss:*`, pinned at `7.0.11`), while this repository owns its own tests, test utilities, and a dedicated `openframe-test` module for post-deployment smoke/registration testing.

This document covers how tests are organized across the repository, how to run them locally and in CI, how to write new tests consistent with the existing style and the enforced code review rules, and what coverage expectations apply.

> Most business logic (API controllers, data fetchers, services, listeners) lives in the upstream [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) and is documented under `../../reference/architecture/README.md`. This repository's own test surface is comparatively small: service wiring, configuration, and the standalone `openframe-test` runner.

## Test Structure And Organization

### Java Services (Maven modules)

The root `pom.xml` declares the module list under `openframe/services`:

- `openframe-config`
- `openframe-api`
- `openframe-client`
- `openframe-stream`
- `openframe-management`
- `openframe-gateway`
- `openframe-external-api`
- `openframe-authorization-server`
- `openframe-test`

Each module follows the standard Maven layout, with tests under `src/test/java`. Test infrastructure actually present in this repository lives in `openframe/services/openframe-api/src/test/java/com/openframe/api/`:

| File | Role |
|---|---|
| `TestConstants.java` | Shared constants for OAuth-style test fixtures (client id/secret, access/refresh tokens, auth code) |
| `TestUtils.java` | Static helpers to serialize objects to JSON, set private fields via reflection, and build fixture objects (`OAuthClient`, `OAuthToken`, `TokenResponse`, `AuthorizationResponse`) |
| `config/TestConfig.java` | A `@TestConfiguration` that replaces real infrastructure beans (`MongoTemplate`, `UserRepository`, `RedisTemplate`, `KafkaTemplate`, `CassandraTemplate`, Pinot `Connection`) with Mockito mocks, and provides a real `BCryptPasswordEncoder` |
| `util/TestAuthenticationManager.java` | An `AuthenticationManager` stub that always throws `BadCredentialsException`, for exercising failed-authentication paths |

This tells you the intended pattern for this repository's own service-level tests: **mock every external datastore and message broker**, keep a real password encoder where hashing behavior matters, and centralize fixture construction in one `TestUtils` class per module rather than scattering builder code across test classes.

The root `pom.xml` brings in the test dependencies every module inherits:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

That gives every service module JUnit 5 (via `spring-boot-starter-test`), Spring Security test support, and Mockito with the JUnit Jupiter extension, without each module's own `pom.xml` needing to redeclare them. See, for example, `openframe/services/openframe-api/pom.xml`, `openframe/services/openframe-client/pom.xml`, and `openframe/services/openframe-authorization-server/pom.xml`, which each add only their service-specific `*-service-core` dependency and inherit the test stack from the parent.

### The `openframe-test` Module: Standalone Post-Deployment Test Runner

`openframe/services/openframe-test` is not a unit-test module for another service — it is its **own application**, built to run JUnit Platform test suites against a deployed environment and report results to Slack. Its entry point is `com.openframe.test.TestApplication` (`openframe/services/openframe-test/src/main/java/com/openframe/test/TestApplication.java`):

- It discovers and runs tests from the package `com.openframe.test.tests` using the JUnit Platform `Launcher` API (`LauncherDiscoveryRequestBuilder`, `TestPlan`).
- It wires three listeners: `AllureJunitPlatform` (Allure reporting), `SummaryGeneratingListener` (JUnit summary), and a custom `SlackListener` that posts results through `SlackClient` using the `SLACK_OAUTH_TOKEN` environment variable.
- Execution is staged: with no CLI arguments it first runs tests tagged `registration`; if those pass, it runs tests tagged `oss`, then tests tagged `reset`. A failure in the registration stage short-circuits the rest.
- `com.openframe.test.SummaryLogger` (`openframe/services/openframe-test/src/main/java/com/openframe/test/SummaryLogger.java`) logs the found/succeeded/failed counts and any failure details, and can print a discovered test plan via `logTestList`.
- The process exits with status `0` only when every stage it ran passed (`System.exit(testsPassed ? 0 : 1)`), which is what lets CI treat this module as a gate.

This module is itself published as a Maven artifact, `com.openframe:openframe-test` (`1.0.0-SNAPSHOT`), and depends on `com.openframe.oss:openframe-test-service-core` from the OpenFrame OSS Library for the underlying `TestRunner`/`TestRunnerConfig`/`Test` types it drives.

```mermaid
flowchart TD
    Main["TestApplication.main"] --> Discover1["Discover tests tagged 'registration'"]
    Discover1 --> Run1["Run registration suite"]
    Run1 --> Gate{"Registration passed?"}
    Gate -->|"No"| Abort["Log failure, skip remaining stages"]
    Gate -->|"Yes"| Discover2["Discover tests tagged 'oss'"]
    Discover2 --> Run2["Run OSS suite"]
    Run2 --> Discover3["Discover tests tagged 'reset'"]
    Discover3 --> Run3["Run reset suite"]
    Run3 --> Slack["SlackListener posts summary"]
    Abort --> Slack
    Slack --> Exit["Exit 0 on full success, 1 otherwise"]
```

Because the `openframe-test` module and its Maven coordinates (`./pom.xml`, `./openframe/services/openframe-test/**`) are tracked as their own change-detection filter in `.github/workflows/changes.yaml` (the `addons` entry named `"openframe-test"`), a change to this module is treated distinctly from a change to the deployable services when CI decides what to rebuild.

### Helm Chart Tests (`helm unittest`)

Deployment manifests have their own test suite, independent of the Java/Rust code. `manifests/app-of-apps/tests/` holds [helm-unittest](https://github.com/helm-unittest/helm-unittest)-style YAML specs that assert on rendered Kubernetes/Argo CD manifests rather than application behavior:

| File | What it asserts |
|---|---|
| `argocd_apps_test.yaml` | The rendered Argo CD `Application` has the correct `apiVersion`, `kind`, finalizers, `spec.project`, source repo URL/branch/path (`https://github.com/flamingo-stack/openframe-oss-tenant.git`, `main`, `manifests/apps`), destination, sync policy, and retry settings; also covers overriding `repository.URL`/`branch`/`baseDir`/`appsDir` |
| `edge_cases_test.yaml` | Chart renders correctly with only minimal/default configuration and with custom repository overrides |
| `projects_test.yaml` | Exactly three Argo CD `AppProject` resources are generated (`platform`, `datasources`, `tenant`), each with correct metadata, finalizers, `sourceRepos`, destinations, and cluster-resource whitelist |
| `secrets_test.yaml` | Confirms the OSS chart intentionally does **not** render secret templates (secrets are managed separately for OSS deployments) |
| `validation_test.yaml` | End-to-end sanity checks on source, destination, sync policy, and retry/backoff configuration of the rendered `Application` |
| `values_propagation_test.yaml` | Custom `repository.*` values (URL, branch, baseDir, appsDir) correctly propagate into `spec.sources[0]` |

These specs target `templates/argocd-apps.yaml` and `templates/projects.yaml` inside the `manifests/app-of-apps` chart, and are the authoritative check that a manifest change does not silently break how the tenant's Argo CD applications and projects get generated.

### Rust Client

`clients/openframe-client` is a thin binary (`src/main.rs`) that calls into the external `openframe-agent-lib` crate (pulled from `flamingo-stack/openframe-oss-lib` at tag `v0.0.5`, declared in `clients/openframe-client/Cargo.toml`). Nearly all client behavior and its tests live in that upstream crate; this repository's own `main.rs` is an intentionally minimal entry point with no logic of its own to unit test.

## Running Tests

### Java Services

Run the full reactor's tests from the repository root (uses the parent `pom.xml`, which binds every module listed under `<modules>`):

```bash
mvn test
```

Run tests for a single service module, for example `openframe-api`:

```bash
mvn -pl openframe/services/openframe-api -am test
```

The `-am` flag also builds the modules `openframe-api` depends on (including the parent), which matters because test execution needs the full dependency tree — including `com.openframe.oss:openframe-api-service-core` and `com.openframe.oss:openframe-data-redis` at `7.0.11` as declared in `openframe/services/openframe-api/pom.xml` — resolvable beforehand.

Run a single test class:

```bash
mvn -pl openframe/services/openframe-api test -Dtest=TestUtils
```

> JDK 25 is required (`<java.version>25</java.version>` in the root `pom.xml`). Lombok annotation processing is explicitly wired through `maven-compiler-plugin`'s `annotationProcessorPaths` because recent JDKs no longer auto-discover annotation processors on the classpath — this applies to both main and test sources.

### Running The `openframe-test` Post-Deployment Suite

`openframe-test` is a packaged application, not something `mvn test` exercises as part of the service build. After building the module (`mvn -pl openframe/services/openframe-test -am package`), its `com.openframe.test.TestApplication` main class is run directly against a live, deployed OpenFrame environment. It expects `SLACK_OAUTH_TOKEN` in the environment so `SlackClient` can post results; without running arguments it executes the staged `registration` → `oss` → `reset` tag sequence described above. Because it asserts against real deployed infrastructure, it is not a substitute for the per-module unit tests above — it is the gate that confirms a deployed tenant is actually healthy.

### Helm Chart Tests

The chart specs under `manifests/app-of-apps/tests/` are written for `helm-unittest`. With the plugin installed, run them from the chart directory:

```bash
helm unittest manifests/app-of-apps
```

This renders `templates/argocd-apps.yaml` and `templates/projects.yaml` with each spec's `set:` overrides and asserts on the resulting YAML paths (for example `spec.sources[0].repoURL`, `spec.syncPolicy.retry.limit`). Use this whenever you change anything under `manifests/app-of-apps/templates` or its default values.

### CI Execution

`.github/workflows/changes.yaml` computes which parts of the monorepo changed on every push/dispatch and produces a `changes` map plus an `images_matrix` (one entry per service: `openframe-api`, `openframe-authorization-server`, `openframe-external-api`, `openframe-client`, `openframe-config`, `openframe-gateway`, `openframe-management`, `openframe-stream`) and a `clients_matrix` (the Rust client, built for macOS and Windows targets). `openframe-test` and the Helm chart (`helm`, filtered on `./manifests/app-of-apps/**`) are tracked as their own entries in that same change map, independent of the service images.

`.github/workflows/release.yml` consumes that output: it only rebuilds and republishes a service's container image, the Rust client binaries, or the `app-of-apps` Helm chart when the corresponding `changes` flag is true (or on a manual `workflow_dispatch`, which always runs everything). The automated review pipeline, `.github/workflows/flamingo-code-review.yml`, separately reviews pull requests for rule violations (see Coverage Requirements below) but does not itself execute `mvn test` or `helm unittest` — those remain the author's and any CI test job's responsibility before merge.

## Writing New Tests

### Java Unit And Slice Tests

Follow the pattern already established in `openframe-api`'s test package:

1. **Centralize fixtures.** Put shared constants in a `TestConstants`-style final class with a private constructor (see `TestConstants.java`), and put fixture builders and serialization helpers in a `TestUtils`-style final utility class (see `TestUtils.java`). Avoid duplicating fixture-construction code across test classes.
2. **Mock infrastructure, not domain logic.** When a Spring context needs to load without a real datastore or broker, add a `@TestConfiguration` (see `TestConfig.java`) that supplies Mockito mocks for `MongoTemplate`, `RedisTemplate`, `KafkaTemplate`, `CassandraTemplate`, repositories, and the Pinot `Connection`. Keep real implementations for pure logic beans such as `PasswordEncoder` when the test actually exercises hashing/encoding behavior.
3. **Model failure paths explicitly.** For authentication-failure scenarios, use a dedicated stub like `TestAuthenticationManager`, which always throws `BadCredentialsException`, rather than configuring a generic mock inline in every test.
4. **Reflection only as a last resort.** `TestUtils.setPrivateField` exists for the cases where a collaborator genuinely cannot be injected another way; prefer constructor or setter injection in the class under test first.

When you add a test, place it in the mirrored test package of the module under test (`src/test/java/<same package as src/main/java>`), and prefer JUnit 5 (`org.junit.jupiter.api`) and Mockito's JUnit Jupiter extension (`mockito-junit-jupiter`), both already on the classpath from the root `pom.xml`.

### Rules That Apply To Test Code Too

The active code review rules for this repository apply to `**/*.java`, which includes test sources — they are not limited to production code. The rules most relevant when writing tests:

- **OFJAVA-002 (error):** never call a method inside another call's argument list; extract to a named local first. In a test this means assembling a response object, say, into a variable before asserting on it or passing it to a helper — not nesting the construction inline.
- **OFJAVA-003 (error):** consume `Optional` as a pipeline (`map`/`filter`/`ifPresent`/`orElseThrow`); never call `.get()`, even in test assertions.
- **OFJAVA-013 (error):** methods must return a real object or throw — never return `null` from a test helper, and never pass `null` into a method under test as a shortcut; use an explicit fixture instead.
- **OFJAVA-014 (error):** exceptions are unchecked; no `throws` clauses on test method signatures.
- **OFJAVA-008 (error):** no Javadoc blocks; let method and variable names document intent, and only add a one-line comment for a genuinely non-obvious "why" (e.g., a specific bug a fixture works around).
- **OFJAVA-005 / OFJAVA-007 (warn):** name literal fixture values as constants (`TestConstants` already does this) and extract compound boolean conditions in assertions into named predicate methods.
- **OFJAVA-001 (warn):** prefer `CollectionUtils.isEmpty`/`StringUtils.hasText` over hand-rolled null/empty checks when validating fixture state.
- **IMPORT-001 (warn):** an import a change adds must resolve to a local class, a declared dependency, or a symbol another managed repository publishes — double-check new test imports against the module's `pom.xml` dependencies (including the inherited `com.openframe.oss:*` artifacts) before relying on them.

These are enforced by the organization's automated code reviewer on pull requests; writing test code that already follows them avoids review friction.

### Helm Chart Tests

When adding or changing a template under `manifests/app-of-apps/templates`, add or update the matching spec under `manifests/app-of-apps/tests/`. Follow the existing structure: group related assertions under a commented section header (as in `argocd_apps_test.yaml`'s `# APPLICATION METADATA TESTS` style), assert on concrete rendered paths (`spec.sources[0].repoURL`, `spec.syncPolicy.retry.limit`, etc.) rather than loose regex where an exact `equal` is possible, and add a `set:`-based case whenever a value is meant to be overridable (see the `repository.URL`/`branch`/`baseDir`/`appsDir` overrides repeated across `argocd_apps_test.yaml`, `edge_cases_test.yaml`, and `values_propagation_test.yaml`).

### Adding A New `openframe-test` Suite

New post-deployment checks belong in the `com.openframe.test.tests` package consumed by `TestApplication`, tagged with one of the stages the runner already recognizes (`registration`, `oss`, `reset`) so they are picked up by the existing discovery/execution sequence without changes to `TestApplication` itself. Keep in mind that a `registration`-tagged failure aborts the later `oss` and `reset` stages — only mark a test `registration` if a genuine failure there should block everything downstream.

## Coverage Requirements

This repository does not define a numeric line/branch coverage threshold (for example, no JaCoCo minimum is declared in the root `pom.xml` or any service `pom.xml` shown in this repository's build configuration). Treat coverage here as **behavioral**, enforced through three mechanisms instead of a percentage gate:

1. **The `openframe-test` exit code is a hard release gate.** `TestApplication` exits non-zero if any stage (`registration`, `oss`, `reset`) fails, and CI can treat that exit code as a pass/fail signal for a deployed environment — there is no partial credit for "most tests passed."
2. **Helm chart changes must keep `manifests/app-of-apps/tests/` green.** A chart change that is not reflected in an updated or added assertion under `manifests/app-of-apps/tests/` is incomplete, since those specs are the only check that Argo CD `Application` and `AppProject` manifests still render correctly.
3. **The automated code reviewer enforces design and correctness rules on every pull request**, including on test code, as listed above. Several are `error` severity (OFJAVA-002, OFJAVA-003, OFJAVA-013, OFJAVA-014, OFJAVA-008) and are treated as blocking; `warn` severity rules are judged but are not automatically blocking.

In practice, when you touch a service module, write or update unit/slice tests that exercise the new or changed behavior using the `TestConfig`/`TestUtils`/`TestConstants` pattern already established in `openframe-api`, and when you touch deployment manifests or the `openframe-test` module, update the corresponding Helm spec or `com.openframe.test.tests` suite so CI's existing gates actually exercise your change. Because this repository publishes service artifacts consumed only by its own deployment chain (no other repository is currently recorded as a downstream consumer), the primary safety net for a regression is this repository's own test suite plus the code review rules — there is no external consumer test suite to catch a broken public contract.

For how this repository's services fit together architecturally, see `../architecture/README.md` and `../../reference/architecture/README.md`. For environment setup before running tests locally, see `../setup/environment.md` and `../setup/local-development.md`. Contribution conventions, including how pull requests are reviewed, are covered in `../contributing/guidelines.md`.
