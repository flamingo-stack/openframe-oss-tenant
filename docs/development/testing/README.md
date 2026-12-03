## Testing

OpenFrame OSS Tenant is a multi-module Spring Boot and Rust platform. Most domain logic lives in the pinned [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) (`com.openframe.oss:*`, version `7.0.11`), so this repository's own test surface is split between three things: the thin per-service Java unit tests that live alongside each application module, the `openframe-test` integration runner that assembles library-provided suites into an executable JUnit run against a deployed tenant, and the Helm chart unit tests under `manifests/`. This document covers all three, plus the CI rules that apply to any Java test code you add here.

> For how the services fit together (gateway routing, datasources, Kafka/NATS messaging), see [Architecture Overview](../architecture/README.md). For environment variables and local services needed before running tests, see [Environment Setup](../setup/environment.md) and [Local Development](../setup/local-development.md).

### Test Structure and Organization

The repository's Maven build (`pom.xml`) is a parent POM with nine service modules under `openframe/services/`:

```text
openframe/services/
├── openframe-config/                 # Spring Cloud Config Server
├── openframe-api/                    # Tenant API service
├── openframe-client/                 # Client/agent service
├── openframe-stream/                 # Kafka event processing
├── openframe-management/             # Management/maintenance operations
├── openframe-gateway/                # North-south gateway
├── openframe-external-api/           # External REST API (API-key auth)
├── openframe-authorization-server/   # OAuth2/OIDC authorization server
└── openframe-test/                   # Integration-test runner service
```

Each service module follows the standard Maven layout (`src/main/java`, `src/test/java`). The **unit tests that live directly in this repository** are found in `openframe-api`:

- `openframe/services/openframe-api/src/test/java/com/openframe/api/TestConstants.java` — shared constants (test client ID/secret, test tokens, test authorization code) used across the module's test classes.
- `openframe/services/openframe-api/src/test/java/com/openframe/api/TestUtils.java` — static helpers: `asJsonString` (Jackson serialization for MockMvc-style assertions), `setPrivateField` (reflection-based field injection), and factory methods (`createTestClient`, `createTestToken`, `createTestTokenResponse`, `createTestAuthResponse`) that build `OAuthClient`, `OAuthToken`, and DTO fixtures.
- `openframe/services/openframe-api/src/test/java/com/openframe/api/config/TestConfig.java` — a `@TestConfiguration` that replaces infrastructure beans (`MongoTemplate`, `UserRepository`, `RedisTemplate`, `KafkaTemplate`, `CassandraTemplate`, Pinot `Connection`) with Mockito mocks via `@Primary`, plus a real `BCryptPasswordEncoder`.
- `openframe/services/openframe-api/src/test/java/com/openframe/api/util/TestAuthenticationManager.java` — an `AuthenticationManager` stub that always throws `BadCredentialsException`, for exercising authentication-failure paths without a real identity provider.

The parent `pom.xml` declares the test dependencies available to every module: `spring-boot-starter-test`, `spring-security-test`, `mockito-core`, and `mockito-junit-jupiter`. Any new service module automatically inherits these.

#### The `openframe-test` Integration Service

`openframe-test` is not a unit-test module — it is a **deployable service** whose job is to run an end-to-end JUnit suite against a live OpenFrame tenant. Its application entry point is `openframe/services/openframe-test/src/main/java/com/openframe/test/TestApplication.java`, and it reports results through `openframe/services/openframe-test/src/main/java/com/openframe/test/SummaryLogger.java`.

`TestApplication` discovers tests under the package `com.openframe.test.tests` and runs them in a strict sequence:

1. **Registration tests** — discovered by tag `"registration"` and run first. If any fail, the application logs an error and skips the remaining suites entirely (`testsPassed` gates the rest of the run).
2. **OSS tests** — discovered by including tag `"oss"`, covering the bulk of the tenant's functional surface.
3. **Reset tests** — discovered by including tag `"reset"`, run after the OSS suite to restore tenant state.

Each phase uses `TestRunner.discover(...)` to build a `TestPlan`, logs the planned tests via `SummaryLogger.logTestList`, executes them, and logs pass/fail counts via `SummaryLogger.logSummary`. `SummaryLogger` prints found/succeeded/failed counts and, for failures, the display name and exception message of each one.

Three listeners are attached to every run:

- `AllureJunitPlatform` — produces Allure reporting artifacts.
- `SummaryGeneratingListener` — the JUnit Platform listener whose summary `SummaryLogger` reads.
- `SlackListener` (wrapping `SlackClient`) — posts results to a Slack channel using the `SLACK_OAUTH_TOKEN` environment variable, and calls `sendResults("oss", "localhost", "")` after all phases complete.

The process exits with status `0` only if every phase that ran reported zero failures; otherwise it exits `1`, which is what CI uses to fail the job.

The actual test *content* run by `openframe-test` — the domain suites validating devices, policies, tickets, scripts, remote access, AI assistants (Mingo and Fae), the External API, and more — is supplied by the upstream `com.openframe.oss:openframe-test-service-core` artifact (pinned at `7.0.11`) rather than written in this repository. Its structure is documented in [Openframe Test Service Core](../../reference/architecture/openframe-test-service-core/openframe-test-service-core.md), with deeper coverage of specific suites in:

- [Core Tests](../../reference/architecture/openframe-test-service-core/openframe-test-service-core.md) — the 13 functional areas (policy, device, auth, onboarding, AI/knowledge-base, frontend, logs/notifications, assignments/dialogs, packages/software, remote access, scripts, tickets, API/stats).
- [External Api Tests](../../reference/architecture/openframe-test-service-core/openframe-test-service-core.md) — the `/external-api/**` and `/api/v1/**` contract suite, including authentication, pagination, and lifecycle tests for customers, devices, knowledge-base, logs, tickets, and tools.
- [Ai Tests Fae](../../reference/architecture/openframe-test-service-core/openframe-test-service-core.md) and [Ai Tests Mingo](../../reference/architecture/openframe-test-service-core/openframe-test-service-core.md) — end-to-end suites for the client-facing (Fae) and administrative (Mingo) AI assistants, verifying tool execution against real machine state over SSH rather than trusting assistant text alone.
- [Db Collections](../../reference/architecture/openframe-test-service-core/openframe-test-service-core.md), [Auth Flow](../../reference/architecture/openframe-test-service-core/openframe-test-service-core.md), and the various DTO modules (device, execution, assignment, AI) — the shared fixtures, OAuth login flows, and transport models these suites build on.

Because `openframe-test` is a thin composition layer, changes you make *in this repository* to that service are mostly about wiring (which phases run, how results are reported, how the application discovers and filters tests) rather than the test logic itself.

#### Helm Chart Tests

`manifests/app-of-apps/tests/` contains [helm-unittest](https://github.com/helm-unittest/helm-unittest)-style YAML test suites validating the rendered Argo CD manifests:

- `manifests/app-of-apps/tests/argocd_apps_test.yaml` — asserts the generated `Application` resource's `apiVersion`, `kind`, metadata, finalizers, source repository URL/branch/path, destination, sync policy, and that custom `repository.*` values override the rendered source block.
- `manifests/app-of-apps/tests/projects_test.yaml` — asserts that exactly three `AppProject` resources (`platform`, `datasources`, `tenant`) are generated with the correct metadata and permissions.
- `manifests/app-of-apps/tests/edge_cases_test.yaml` — covers missing-configuration defaults and custom repository overrides across both templates at once.

These tests render `templates/argocd-apps.yaml` and `templates/projects.yaml` from the `app-of-apps` chart and assert on the resulting Kubernetes objects.

### Running Tests

#### Java Service Tests (Maven)

The parent `pom.xml` sits at the repository root. Running the full reactor build executes every module's unit tests through the Spring Boot Maven plugin and the test dependencies declared in the parent POM:

```bash
mvn test
```

To run tests for a single service module (for example, `openframe-api`, where the `TestConfig`/`TestUtils`/`TestConstants` fixtures live):

```bash
mvn test -pl openframe/services/openframe-api
```

Because `openframe-api`, `openframe-client`, `openframe-authorization-server`, and the other services each declare a `<parent>` pointing at the root `pom.xml` (see each module's `pom.xml`, e.g. `openframe/services/openframe-api/pom.xml`), Maven resolves shared dependency versions — including the test scope — from the root. A module-scoped run still needs the reactor context, so running it from the repository root (not from inside the module directory) is the reliable form unless the parent has already been installed locally.

The annotation processor configuration in the root `pom.xml` registers Lombok and the Spring Boot configuration processor explicitly under `maven-compiler-plugin`, which matters for test code too: JDK 23+ (this repository targets Java 25) no longer auto-discovers annotation processors on the classpath, so Lombok-annotated test fixtures depend on that root-level `annotationProcessorPaths` configuration being inherited.

#### Rust Client Tests

The `openframe-client` Rust binary at `clients/openframe-client/` (Cargo package `openframe_client`, see `clients/openframe-client/Cargo.toml`) is a thin entry point over the `openframe-agent-lib` crate pulled from the OpenFrame OSS Library's `v0.0.5` tag. Its own source, `clients/openframe-client/src/main.rs`, is a single `main()` that delegates to `openframe::run()`; there is no test logic to run inside this crate itself; agent behavior is tested upstream. Building it locally requires the version environment variable consumed by the library's build script:

```bash
OPENFRAME_VERSION=0.0.0-dev cargo build --release
```

#### Running the `openframe-test` Integration Suite

`openframe-test` is a standalone JAR with a `main` method (`com.openframe.test.TestApplication`). It is built as part of the Maven reactor (module `openframe/services/openframe-test`) and is also published as a container image tagged by the `release` workflow. Running it executes against whatever tenant endpoint and credentials its environment is configured for — it is not a local unit test, but a live integration run. Set `SLACK_OAUTH_TOKEN` if you want Slack reporting; `SlackClient` is constructed with that environment variable and posts to a fixed channel ID in `TestApplication.main`.

Invoking the application with no arguments runs the **registration** phase first (tag `registration`), then, only if that passes, the **OSS** (tag `oss`) and **reset** (tag `reset`) phases in sequence. A non-zero process exit means at least one phase reported failures.

#### Helm Chart Tests

The chart test suites under `manifests/app-of-apps/tests/` are `helm unittest` specs. They declare the templates under test (`templates/argocd-apps.yaml`, `templates/projects.yaml`) and assert against the rendered manifest using `equal`, `contains`, `matchRegex`, `hasDocuments`, and `isKind` matchers, with `set:` blocks overriding chart values (for example, `repository.URL`, `repository.branch`) to test custom-configuration paths. Run them with the `helm-unittest` plugin against the `app-of-apps` chart directory.

#### CI Execution

`.github/workflows/changes.yaml` defines the change-detection matrix used by CI. It marks the `openframe-test` component as changed whenever `./pom.xml` or `./openframe/services/openframe-test/**` changes, which is the signal that gates whether the test-service image needs rebuilding in `.github/workflows/release.yml`. Release builds run on pushes to `main` touching `manifests/**`, `openframe/**`, `integrated-tools/**`, `pom.xml`, or `clients/**` (see the `on.push.paths` block in `.github/workflows/release.yml`), or via manual `workflow_dispatch`.

Code changes in this repository are additionally subject to the automated review pipeline described in `.github/workflows/flamingo-code-review.yml`, which evaluates pull requests against the rules catalog (see Writing New Tests below) rather than running the test suites itself.

### Writing New Tests

#### Conventions for New Java Test Code

New unit tests added under any module's `src/test/java` inherit the active code-review rules for this repository. The following apply directly to test code and to the helper classes test code depends on (confirmed against the files in `openframe-api`'s test tree):

- **`IMPORT-001`** — any import a change adds must resolve to a local file, a declared Maven dependency, or a symbol another managed repository publishes. Before adding a new helper import, check it resolves rather than assuming an upstream artifact exports it.
- **`OFJAVA-002`** (error severity) — never call a method inside another call's argument list; extract to a named local first. This applies to fixture-construction code such as `TestUtils.createTestToken()`'s builder chain.
- **`OFJAVA-003`** (error severity) — consume `Optional` as a pipeline (`map`/`filter`/`ifPresent`/`orElseThrow`); never call `.get()`, and never use `Optional` as a parameter or field type.
- **`OFJAVA-004`** — lambdas must fit on one line; extract multi-line lambda bodies to named methods or method references.
- **`OFJAVA-005`** — no magic numbers or strings inline; name constants the way `TestConstants` does for `TEST_CLIENT_ID`, `TEST_ACCESS_TOKEN`, etc.
- **`OFJAVA-006`** — keep test-support classes small and single-responsibility; if a fixture class is hard to mock or exercises unrelated concerns, split it (the way `TestConfig`, `TestUtils`, and `TestAuthenticationManager` are already separated by concern).
- **`OFJAVA-007`** — extract compound boolean conditions (`&&`, `||`, ternaries, stream chains) into named private predicate methods.
- **`OFJAVA-008`** (error severity) — no Javadoc blocks; code should be self-documenting through naming, with comments reserved for non-obvious "why".
- **`OFJAVA-009`** — refactor immediately when a new test forces copy-paste from an existing fixture; do not defer extraction.
- **`OFJAVA-010`** — order methods top-down: the public/high-level method first, private helpers below in call order.
- **`OFJAVA-011`** (error severity) — `@Value` properties must declare no inline default; every property must be explicit per environment, including test configuration profiles.
- **`OFJAVA-012`** — a switch statement repeated three or more times should become polymorphism (an interface with per-case implementations).
- **`OFJAVA-013`** (error severity) — methods return a real object or throw; never return or pass `null`. Use `Optional` for genuinely absent values instead.
- **`MONGO-001`** — for any recurring MongoDB queue/dispatcher polling code under test, avoid opening an unconditional transaction on the common no-work path; this applies if your tests touch job-claim or dispatcher logic under `src/main/java`.

Run `get_code_rules` for a file before adding substantial new test infrastructure; the full catalog is larger than what is summarized here (48 active rules across Java and TypeScript at last count), and files under `**/src/test/**` are exempt from `MONGO-001` but not from the `OFJAVA-*` series.

#### Where New Test Logic Belongs

- **Service-local unit tests** (mocking a single bean, verifying a controller or filter in isolation) belong in that service's own `src/test/java` tree, following the pattern in `openframe-api`: a `TestConstants` class for literals, a `TestUtils` class for fixture builders and serialization helpers, a `TestConfig` (`@TestConfiguration`) for replacing infrastructure beans with mocks, and narrowly scoped utility classes like `TestAuthenticationManager` for exercising one failure path.
- **Cross-service, end-to-end, or tenant-level behavioral tests** do not belong in this repository's service modules — they belong in the upstream `openframe-test-service-core` artifact in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib). This repository only wires up *which* tagged suites `TestApplication` discovers and runs, and in what order. If you need a new domain-level end-to-end test (a new device operation, a new ticket workflow, a new AI assistant capability), it is authored upstream and consumed here once the pinned `openframe.libs.version` (`7.0.11` in `pom.xml`) is bumped.
- **Helm/manifest behavior** — add a new `it:` case to the relevant file under `manifests/app-of-apps/tests/` following the existing `asserts:`/`set:` structure, scoped to the template(s) you are validating.

#### Mocking Infrastructure in Tests

`TestConfig` in `openframe-api` demonstrates the expected pattern for isolating a service from live infrastructure during tests: every datastore client (`MongoTemplate`, `RedisTemplate`, `KafkaTemplate`, `CassandraTemplate`, the Pinot `Connection`) and the `UserRepository` are replaced with `Mockito.mock(...)` beans marked `@Primary`, while `PasswordEncoder` is left as a real `BCryptPasswordEncoder` since hashing behavior itself is usually part of what a test wants to exercise. New service modules that need similar isolation should follow the same shape — a dedicated `@TestConfiguration` class, one `@Bean` per infrastructure dependency, `@Primary` to override the production bean.

### Coverage Requirements

The material available for this repository does not define a numeric coverage threshold (for example, a JaCoCo minimum-percentage gate) enforced in the root `pom.xml` or in `.github/workflows/release.yml`. What is enforced, and what should guide how much you test, is the following:

- **The `openframe-test` phase gate is itself a coverage mechanism at the integration level**: `TestApplication` refuses to run the OSS and reset phases if the registration phase fails, and the process exit code (`0` only when every phase that ran has zero failures) is what CI treats as a release gate for the tenant's functional surface.
- **The automated code-review pipeline** (`.github/workflows/flamingo-code-review.yml`) evaluates pull requests against the active rules catalog, including the Java rules enumerated above, as a quality gate distinct from a test-coverage percentage.
- **New Maven modules inherit the parent `pom.xml` test dependencies** (`spring-boot-starter-test`, `spring-security-test`, `mockito-core`, `mockito-junit-jupiter`) automatically, so there is no per-module setup needed to start writing JUnit/Mockito tests — the expectation is that meaningful new behavior in a service module (`openframe-api`, `openframe-client`, `openframe-stream`, `openframe-management`, `openframe-gateway`, `openframe-external-api`, `openframe-authorization-server`, `openframe-config`) ships with unit tests in that module's own `src/test/java` tree, following the `TestConfig`/`TestUtils`/`TestConstants` pattern already established in `openframe-api`.
- **Domain-level behavioral coverage** (devices, tickets, policies, AI assistants, External API contracts) is the responsibility of the upstream `openframe-test-service-core` artifact; this repository's obligation is to keep the pinned `openframe.libs.version` current and to make sure `TestApplication`'s phase wiring (`registration` → `oss` → `reset`) continues to discover and run whatever tagged suites that artifact ships.
- When in doubt about whether a change needs a corresponding test, treat the `OFJAVA-006` design test literally: if the new or changed class is hard to unit-test with mocks, that is itself a signal the class has too many responsibilities and should be split before, not instead of, adding a test.

This repository does not use GitHub Issues or GitHub Discussions for tracking test failures or flaky-test reports; coordinate through the OpenMSP Slack community instead.
