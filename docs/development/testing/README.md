# Testing

OpenFrame OSS Tenant is a multi-module Maven project (Spring Boot 4.1.1, Java 25) plus a thin Rust client binary. This document covers where tests live, how to run them, how to add new ones, and what level of coverage is expected before a change merges.

> For the broader module layout and how the services fit together, see [OpenFrame OSS Tenant Architecture](../../reference/architecture/README.md) and [Local Development Setup](../setup/local-development.md).

## Test Structure and Organization

### Two Kinds of Tests in This Repository

The repository combines two distinct testing approaches:

1. **Unit and slice tests inside each Spring Boot service**, under the standard Maven layout `src/test/java` in each module listed in the root `pom.xml` (`openframe/services/openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`). These are ordinary JUnit 5 tests exercising controllers, services, and configuration classes with Mockito mocks and Spring Boot test slices.
2. **End-to-end integration tests run by the dedicated `openframe-test` service**, which packages the shared `openframe-test-service-core` library from OpenFrame OSS Library (`com.openframe.oss:openframe-test-service-core`, pinned at `7.0.11`) and drives the deployed platform through its public API, GraphQL, and UI surfaces.

```mermaid
flowchart TD
    Root["pom.xml (openframe-parent)"] --> Api["openframe-api/src/test/java"]
    Root --> Auth["openframe-authorization-server"]
    Root --> Client["openframe-client"]
    Root --> Config["openframe-config"]
    Root --> External["openframe-external-api"]
    Root --> Gateway["openframe-gateway"]
    Root --> Management["openframe-management"]
    Root --> Stream["openframe-stream"]
    Root --> TestSvc["openframe-test"]
    TestSvc --> Core["openframe-test-service-core (7.0.11, OpenFrame OSS Library)"]
    Core --> Suites["Core Feature, AI, External API, and Admin/Org Test Suites"]
    Suites --> Deployed["Deployed OpenFrame Services and Datasources"]
```

### Where Unit Tests Live

Each Spring Boot service module follows the Maven convention `src/test/java` mirroring `src/main/java`'s package structure. The `openframe-api` module is the clearest example in this repository:

- `openframe/services/openframe-api/src/test/java/com/openframe/api/TestConstants.java` — shared constant fixtures (test client ID/secret, access/refresh tokens, auth code) reused across API tests.
- `openframe/services/openframe-api/src/test/java/com/openframe/api/TestUtils.java` — helper methods: JSON serialization via Jackson's `JsonMapper`, reflective private-field injection (`setPrivateField`), and factory methods producing `OAuthClient`, `OAuthToken`, `TokenResponse`, and `AuthorizationResponse` fixtures.
- `openframe/services/openframe-api/src/test/java/com/openframe/api/config/TestConfig.java` — a `@TestConfiguration` that replaces real infrastructure beans (`MongoTemplate`, `UserRepository`, `RedisTemplate`, `KafkaTemplate`, `CassandraTemplate`, Pinot `Connection`) with Mockito mocks via `@Primary`, while keeping a real `BCryptPasswordEncoder`.
- `openframe/services/openframe-api/src/test/java/com/openframe/api/util/TestAuthenticationManager.java` — a stub `AuthenticationManager` that always throws `BadCredentialsException`, used to test failure paths without a real authentication backend.

This pattern — a `TestConfig` that mocks every datastore client and a small set of shared constants/utilities — is the template to follow when adding unit tests to any other service module (`openframe-authorization-server`, `openframe-client`, `openframe-gateway`, `openframe-management`, `openframe-stream`, `openframe-external-api`, `openframe-config`).

### Where End-to-End Tests Live

The `openframe-test` module (`openframe/services/openframe-test`) is not a library of assertions written in this repository; it is a thin runner application that depends on `com.openframe.oss:openframe-test-service-core` (declared in the root `pom.xml` dependency management, version `${openframe.libs.version}` = `7.0.11`) and on `openframe-api`'s `pom.xml` convention of pulling in shared OSS artifacts. The actual test suites — organized under the upstream package `com.openframe.test.tests` — are maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) and consumed as a dependency, not duplicated in this repository.

What lives in this repository for the `openframe-test` module:

- `openframe/services/openframe-test/src/main/java/com/openframe/test/TestApplication.java` — the entry point. It builds a `TestRunnerConfig` pointed at the `com.openframe.test.tests` package, registers an Allure JUnit Platform listener, a `SummaryGeneratingListener`, and a `SlackListener`, then runs tests in two phases: first a `registration` tag-filtered pass, and — only if that passes — an `oss`-tagged pass followed by a `reset`-tagged pass.
- `openframe/services/openframe-test/src/main/java/com/openframe/test/SummaryLogger.java` — logs the JUnit `TestExecutionSummary` (found/succeeded/failed counts and failure details) and the discovered test plan.

The suites themselves cover (per the upstream library's documentation surfaced in this repository's reference architecture):

| Suite Area | What It Validates |
|---|---|
| Admin and Org Tests | Owner registration, registration rejection, organization lifecycle (create/list/retrieve/update/archive), and a pipeline-scoped administrator fixture. |
| AI Tests (Fae and Mingo) | Client-facing (Fae) and administrator (Mingo) AI assistant behavior: device actions, scope boundaries, safety/injection resistance, compaction, model switching, and stop-generation, each verified through an independent channel (SSH to the target machine or a product API), never through assistant prose alone. |
| Core Feature Tests | Devices, Fleet policies, users/auth, AI/knowledge base, software/tools, scripts/schedules, remote access, notifications, logs/stats, assignments/tickets/time tracking, API keys. |
| External API Tests | API-key authentication, resource lifecycles, pagination, filtering, and validation against the external API surface. |

Because these suites are integration tests against a **deployed** tenant environment (real MongoDB, Redis, Cassandra, Kafka, NATS, Pinot, Fleet MDM, MeshCentral), they are not run as part of a typical `mvn test` unit-test cycle; they are run by the `openframe-test` application connecting to a running stack.

### The Rust Client

`clients/openframe-client` is a thin Rust binary (`clients/openframe-client/src/main.rs`, `clients/openframe-client/Cargo.toml`) whose `main()` delegates entirely to the `openframe-agent-lib` crate (dependency `openframe-agent-lib`, pinned to tag `v0.0.5` from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)). All client-side agent logic and its tests live in that upstream crate, not in this repository. There is no `src/test` directory for the Rust client in this repository because the binary itself contains no logic to unit test beyond the delegation call.

## Running Tests

### Unit Tests (Maven, Per-Service)

Each Spring Boot service inherits from the root `pom.xml` parent (`com.openframe:openframe-parent`), which already declares `spring-boot-starter-test`, `spring-security-test` (test scope), `mockito-core`, and `mockito-junit-jupiter` (test scope) at the top level. This means every module listed under `<modules>` in `pom.xml` gets the JUnit 5 + AssertJ + Mockito + Spring Boot Test stack without any additional per-module test dependency declaration.

Run the full reactor's tests from the repository root:

```bash
mvn test
```

Run tests for a single service module (for example, `openframe-api`):

```bash
mvn -pl openframe/services/openframe-api -am test
```

The `-am` flag also builds any modules that `openframe-api` depends on within the reactor, which matters because service modules depend on shared OpenFrame OSS Library artifacts resolved at version `7.0.11` (declared per-module, e.g. in `openframe/services/openframe-api/pom.xml`, `openframe/services/openframe-client/pom.xml`, `openframe/services/openframe-authorization-server/pom.xml`, `openframe/services/openframe-external-api/pom.xml`, `openframe/services/openframe-config/pom.xml`).

Run a single test class:

```bash
mvn -pl openframe/services/openframe-api test -Dtest=TestUtils
```

> Note: `TestUtils`, `TestConstants`, `TestConfig`, and `TestAuthenticationManager` are support classes, not test classes themselves — they are consumed by actual `@Test`-annotated classes in the same module. When adding new unit tests, reference these existing helpers instead of re-implementing DTO fixtures or mock infrastructure.

### CI Execution

The repository's CI workflows (`.github/workflows/release.yml` and `.github/workflows/changes.yaml`) build container images and the Helm chart on pushes to `main` under `manifests/**`, `openframe/**`, `integrated-tools/**`, `pom.xml`, and `clients/**`. The change-detection workflow (`.github/workflows/changes.yaml`) tracks the `openframe-test` module specifically through its own filter (`"openframe-test": ["./pom.xml", "./openframe/services/openframe-test/**"]`), meaning a change to the root `pom.xml` or anything under `openframe/services/openframe-test` is recognized as touching the test harness. The `.github/workflows/flamingo-code-review.yml` workflow additionally runs an automated code review pass on pull requests and on-demand via comment commands, separate from the Maven test execution itself.

There is no dedicated "run tests" GitHub Actions job inlined in the material available for this document beyond the build/release pipeline; `mvn test` runs as part of the standard Maven build lifecycle invoked by `mvn ... package`/`install` steps in the service build process, and the dedicated `openframe-test` application is the mechanism for running the full end-to-end suite against a deployed environment, invoked as its own service (see `openframe/services/openframe-test/src/main/java/com/openframe/test/TestApplication.java`).

### Running the End-to-End Suite

`TestApplication.main()` is the entry point for the end-to-end suite and is packaged as the `openframe-test` Spring-less Java application (it does not extend `SpringApplication`; it is a plain `main` method using the JUnit Platform Launcher API directly). Its behavior, as implemented:

1. **No arguments**: discovers and runs only tests tagged `registration`. If any of those fail, it logs an error and skips the remaining phases entirely (`testsPassed` short-circuits).
2. **Registration passed (or arguments supplied)**: discovers and runs tests tagged `oss`, then regardless of that phase's outcome, discovers and runs tests tagged `reset`.
3. After every phase, `SummaryLogger.logSummary(...)` prints found/succeeded/failed counts and failure messages to the log.
4. A Slack report is sent via `SlackListener.sendResults("oss", "localhost", "")` at the end of the run, authenticated through the `SLACK_OAUTH_TOKEN` environment variable.
5. The process exits with status `0` only if every executed phase had zero failures; otherwise it exits `1`.

Because this application targets a live OpenFrame deployment (gateway, API, authorization server, datasources), it is intended to run against an environment that has already been stood up — see [Local Development Setup](../setup/local-development.md) for how to bring up the platform's dependencies before invoking this runner.

## Writing New Tests

### Adding a Unit Test to a Service Module

Follow the existing `openframe-api` pattern:

1. Place the test class under `src/test/java/com/openframe/<service>/...`, mirroring the package of the class under test.
2. If the test needs infrastructure beans (Mongo, Redis, Kafka, Cassandra, Pinot), import or extend a `@TestConfiguration` like `openframe/services/openframe-api/src/test/java/com/openframe/api/config/TestConfig.java`, which overrides each client bean with a Mockito mock and marks it `@Primary` so Spring's context wiring prefers the mock over the real auto-configured bean. Only `PasswordEncoder` is kept real (`BCryptPasswordEncoder`) because password hashing behavior is part of what many security-related tests need to exercise faithfully.
3. Reuse shared constants from `TestConstants` (client IDs, tokens, auth codes) instead of inlining new literal values — this keeps assertions consistent across test classes and avoids the magic-string problem the repository's own Java rules flag (see "Code Review Rules" below).
4. Reuse or extend `TestUtils` for JSON serialization (`asJsonString`) and fixture construction (`createTestClient`, `createTestToken`, `createTestTokenResponse`, `createTestAuthResponse`) rather than hand-rolling new DTO builders inline in each test method.
5. For authentication-failure scenarios, reuse `TestAuthenticationManager`, which deterministically throws `BadCredentialsException`, instead of configuring a new mock `AuthenticationManager` per test class.

A minimal example following the repository's existing conventions:

```java
package com.openframe.api.service;

import com.openframe.api.TestConstants;
import com.openframe.api.TestUtils;
import com.openframe.api.config.TestConfig;
import com.openframe.data.document.oauth.OAuthToken;
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.context.annotation.Import;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
@Import(TestConfig.class)
class TokenServiceTest {

    @Test
    void createsTokenWithExpectedClientId() {
        OAuthToken token = TestUtils.createTestToken();

        assertThat(token.getClientId()).isEqualTo(TestConstants.TEST_CLIENT_ID);
    }
}
```

### Adding or Modifying End-to-End Suites

The end-to-end test classes under `com.openframe.test.tests` are maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), not in this repository. To add or change a suite:

1. Make the change in the `openframe-oss-lib` repository, following its own contribution process.
2. Bump `openframe.libs.version` in this repository's root `pom.xml` once the library publishes a new version, so `openframe-test-service-core` (and every other `com.openframe.oss:*` artifact this repository pins) resolves to the new release.
3. Confirm `TestApplication`'s tag filters (`registration`, `oss`, `reset`) still match the tags used by the new or changed test classes — a suite tagged with something outside those three values will not be picked up by any of `TestApplication`'s three discovery phases unless the runner itself is also updated.

If the change is to the **runner** rather than to a suite — for example, adjusting what gets logged, which listeners are registered, or the phase ordering — that change does belong in this repository, in `openframe/services/openframe-test/src/main/java/com/openframe/test/TestApplication.java` and `SummaryLogger.java`.

### Java Code Review Rules That Apply to Tests

This repository's automated code review enforces a set of Java conventions (`OFJAVA-*` rule series) across `**/*.java`, including test sources. The ones most relevant when writing or reviewing tests:

- **OFJAVA-005 — No magic literals.** Hard-coded strings like a client ID or token value belong in a named constant (see how `TestConstants` centralizes `TEST_CLIENT_ID`, `TEST_ACCESS_TOKEN`, etc.) rather than being inlined per test.
- **OFJAVA-002 — No method calls as arguments.** Extract a fetched value to a named local before passing it into another call — this keeps stack traces and breakpoints meaningful inside test helpers too.
- **OFJAVA-003 — `Optional` must be used as a pipeline, never via `isPresent()`/`get()`,** and never as a parameter or field type.
- **OFJAVA-008 — No Javadoc blocks; comments only for non-obvious "why".** Name test methods and helpers so their intent is clear without a doc comment.
- **OFJAVA-013 — Never return or pass `null`.** A test helper that cannot produce a value should throw, or return `Optional`, rather than returning `null` for the caller to check.
- **OFJAVA-006 — Keep test-support classes single-responsibility.** If a shared helper like `TestConfig` or `TestUtils` starts to accumulate unrelated responsibilities, split it rather than growing it further.

Run `get_code_rules` (or consult the organization-wide catalog) before introducing new patterns to a test file, since these rules are enforced by the automated reviewer on every pull request through [Flamingo Code Review](../../development/README.md).

## Coverage Requirements

The material available for this repository does not define a numeric coverage threshold (no JaCoCo, Cobertura, or similar plugin/configuration is present in the root `pom.xml` or any service `pom.xml`). What is enforced instead:

- **End-to-end gating via phased execution.** `TestApplication` treats the `registration` phase as a hard gate: if registration tests fail, the `oss` and `reset` phases are skipped entirely and the run reports failure. This means a regression in the foundational registration/auth path blocks visibility into every other suite, rather than producing a misleading partial-pass signal.
- **Two-channel verification in AI and integration suites.** The upstream `openframe-test-service-core` suites (consumed via the `openframe-test` service) deliberately avoid trusting assistant output or HTTP success alone — mutating operations are re-verified through an independent channel (a product API read or an SSH check on the target machine) before a test is considered passing. When extending these suites (in the upstream library), preserve this pattern rather than asserting only on the immediate response.
- **Automated code review as a quality gate.** Pull requests are evaluated by [Flamingo Code Review](../../development/README.md) against the active `OFJAVA-*` rule catalog described above, plus `IMPORT-001` (every added import must resolve to a real dependency or local symbol) and `MONGO-001` (avoid unconditional transactions in polling loops with no eligible work). These are enforced on test code exactly as on production code since their `applies_to` glob is `**/*.java` with no test-path exemption for most rules (only `OFJAVA-002` through `OFJAVA-013` exempt the unrelated `**/ai/openframe/mobile/**` path, which does not apply to this repository's modules).
- **CODEOWNERS review requirements.** Changes under `/openframe/` — which includes every service's `src/test/java` tree — require approval from `@flamingo-stack/backend-engineers` per `.github/CODEOWNERS`. Changes under `/clients/openframe-client/` require `@flamingo-stack/client-engineers`.

In practice, "sufficient coverage" for this repository means:

1. New service logic in `openframe-api`, `openframe-client`, `openframe-authorization-server`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, or `openframe-stream` should have unit tests under that module's `src/test/java`, following the `TestConfig`/`TestConstants`/`TestUtils` pattern already established in `openframe-api`.
2. New product-facing behavior that spans the deployed stack (devices, tickets, AI assistants, Fleet MDM, remote access, and the rest of the suites described above) belongs in the upstream `openframe-test-service-core` library and should be tagged consistently with `TestApplication`'s existing phase tags (`registration`, `oss`, `reset`) so the pipeline runner picks it up.
3. Every change must pass the active code-review rule set before merge, since that is the enforced quality gate this repository currently defines in the absence of a line/branch coverage percentage target.

For contribution process and review expectations beyond testing, see [Contributing Guidelines](../contributing/guidelines.md). For environment and dependency setup needed before running either test tier, see [Environment Setup](../setup/environment.md) and [Local Development Setup](../setup/local-development.md).
