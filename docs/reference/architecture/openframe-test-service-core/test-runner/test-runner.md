# Test Runner

## Overview

The Test Runner module provides the reusable JUnit Platform orchestration layer for OpenFrame integration and end-to-end tests. It is supplied by the `com.openframe.oss:openframe-test-service-core` artifact from OpenFrame OSS Library and runs in this repository's `openframe/services/openframe-test` service.

The module separates test execution concerns from test definitions. Callers configure the package to scan and optional JUnit `TestExecutionListener` instances through `TestRunnerConfig`, use `TestRunner` to discover or execute a plan, and use the `Test` value object to expose a compact listing of discovered test cases.

The implementation is intentionally conservative by default: execution is sequential, while callers can opt into concurrency between test classes when the selected suite is isolated.

## Responsibilities

- Configure the JUnit Platform launcher with a test package and execution listeners.
- Discover test classes from classpath resources, with package selection as a fallback.
- Include and exclude tests by JUnit tags.
- Build and execute `TestPlan` instances through the JUnit Platform launcher.
- Optionally run multiple test classes concurrently while preserving sequential execution within each class.
- Project JUnit test identifiers into display names and tag sets through the `Test` model.
- Emit diagnostic logging for discovery, fallback behavior, class-loading failures, and parallel execution.

## Architecture Overview

The module contains three closely related components. `TestRunnerConfig` supplies runtime configuration, `TestRunner` owns the JUnit launcher and orchestration flow, and `Test` is the result model used when listing discovered tests.

```mermaid
flowchart LR
    Config["TestRunnerConfig"] --> Runner["TestRunner"]
    Runner --> Discovery["Classpath Discovery"]
    Runner --> Filters["Include and Exclude Tag Filters"]
    Runner --> Plan["JUnit TestPlan"]
    Plan --> Execution["JUnit Launcher Execution"]
    Plan --> Listing["Test Listing"]
    Listing --> Model["Test"]
    Execution --> Listeners["Configured TestExecutionListener Instances"]
```

### Component Responsibilities

| Component | Responsibility | Key Behavior |
| --- | --- | --- |
| `TestRunnerConfig` | Holds runner configuration | Stores the package to scan and listener instances, with a fluent builder. |
| `TestRunner` | Coordinates discovery and execution | Creates the JUnit launcher, registers listeners, builds requests, discovers classes, applies tag filters, and executes plans. |
| `Test` | Represents a listed test | Carries a test display name and a set of JUnit tag names. |

## Configuration

`TestRunnerConfig` is a mutable Lombok data object with a no-argument constructor, an all-argument constructor, accessors, and a builder. The builder accepts:

- `testPackage`: the Java package used for classpath scanning and the fallback JUnit package selector.
- `testListeners`: zero or more JUnit Platform `TestExecutionListener` instances registered when `TestRunner` is constructed.

A minimal setup is conceptually equivalent to the following Java code:

```java
TestRunnerConfig config = TestRunnerConfig.builder()
        .testPackage("com.openframe.test.tests")
        .testListeners(listener)
        .build();

TestRunner runner = new TestRunner(config);
```

The configuration source is [TestRunnerConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/runner/TestRunnerConfig.java).

## Discovery And Execution Lifecycle

The runner supports two related workflows:

1. Build a request from tags and the configured package, then discover and execute it.
2. Accept a caller-provided `LauncherDiscoveryRequest` or `TestPlan` when the caller needs direct JUnit Platform control.

```mermaid
sequenceDiagram
    participant Caller
    participant Runner as "TestRunner"
    participant Classpath
    participant JUnit as "JUnit Platform Launcher"
    participant Listener as "TestExecutionListener"

    Caller->>Runner: Construct with TestRunnerConfig
    Runner->>JUnit: Create launcher
    Runner->>JUnit: Register configured listeners
    Caller->>Runner: discover(includeTags, excludeTags, parallelism)
    Runner->>Classpath: Scan configured package
    Classpath-->>Runner: Class selectors or no selectors
    Runner->>JUnit: Build LauncherDiscoveryRequest
    Runner->>JUnit: Discover TestPlan
    JUnit-->>Runner: Return TestPlan
    Caller->>Runner: run(TestPlan)
    Runner->>JUnit: Execute plan
    JUnit->>Listener: Publish execution events
```

### Request Construction

The default `run(String... tags)` and `discover(String... tags)` methods treat their arguments as included tags. They use an empty excluded-tag set and sequential execution.

The overload accepting separate include and exclude arrays additionally accepts a `parallelism` value. Request construction performs these steps:

1. Scan the configured package for top-level class files.
2. Add include-tag and exclude-tag filters when the corresponding arrays are non-empty.
3. Apply parallel execution configuration when `parallelism` is greater than `SEQUENTIAL`.
4. Use discovered class selectors when scanning finds classes.
5. Fall back to JUnit's `selectPackage` selector when classpath scanning finds none.
6. Build the request for discovery or execution.

The implementation is in [TestRunner.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/runner/TestRunner.java).

## Classpath Scanning

Classpath scanning converts the configured package name from dot notation to a resource path and asks the context class loader for matching resources. For JAR-backed resources, the runner:

- Opens the `JarURLConnection`.
- Iterates over JAR entries beneath the configured package path.
- Selects `.class` entries that do not contain `$`, excluding nested and synthetic classes.
- Converts entry names to Java class names.
- Loads each class and creates a JUnit `ClassSelector`.

Classes that cannot be loaded because of `ClassNotFoundException` or `NoClassDefFoundError` are logged and skipped. Resource-level or scan-level failures are also logged rather than stopping request construction. Non-JAR resource connections are logged for diagnostics, and the runner ultimately falls back to package selection if no selectors were collected.

This strategy makes discovery explicit for packaged test classes while retaining JUnit's package-based discovery path for environments where the classpath is not exposed as a JAR.

## Tag Filtering

Tag filtering is delegated to JUnit Platform:

- Include tags are applied with `includeTags`.
- Exclude tags are applied with `excludeTags`.
- Both filters can be present in the same request.
- Exclusion is logged with the complete list of excluded tag names.

The runner does not interpret tag names itself. This keeps selection semantics aligned with the JUnit Platform engine and with tags declared by the test suite.

## Parallel Execution

`SEQUENTIAL` is the public constant with value `1` and is the default for every existing caller. A caller opts into parallelism by passing a value greater than `1` to the overload that accepts include tags, exclude tags, and parallelism.

When enabled, the runner configures JUnit Jupiter with:

- Parallel execution enabled.
- `same_thread` as the default execution mode for methods.
- Concurrent execution for test classes.
- A fixed thread pool sized by the requested parallelism.

The resulting behavior is concurrent execution between classes and sequential execution within an individual class. This preserves ordering for test methods that share class-level fixtures while allowing isolated classes, particularly I/O-bound suites, to overlap.

Parallel execution should only be enabled when classes are isolated from one another. A suite that shares fixtures, mutable external state, or a browser session should retain sequential execution. The parallel settings are stored in the discovery request, so a plan discovered with parallelism continues to honor those settings when later passed to `run(TestPlan)`.

## Execution APIs

`TestRunner` exposes three execution entry points:

| Method | Use |
| --- | --- |
| `run(String... tags)` | Build a default request using included tags and execute it. |
| `run(LauncherDiscoveryRequest request)` | Discover the supplied request and execute the resulting plan. |
| `run(TestPlan testPlan)` | Execute an already discovered plan. |

The corresponding discovery methods are:

| Method | Use |
| --- | --- |
| `discover(String... tags)` | Discover using included tags and sequential execution. |
| `discover(String[] includeTags, String[] excludeTags)` | Discover with both filter types and sequential execution. |
| `discover(String[] includeTags, String[] excludeTags, int parallelism)` | Discover with filters and optional class-level parallelism. |
| `discover(LauncherDiscoveryRequest request)` | Delegate discovery to the JUnit launcher. |

This API layering lets a service use a one-call run for ordinary suites or retain a `TestPlan` for inspection, listing, delayed execution, or custom orchestration.

## Listing Discovered Tests

`list(TestPlan)` returns one `Test` object for every descendant `TestIdentifier` for which `isTest()` is true. Each result contains:

- The JUnit display name.
- A set of tag names extracted from the identifier's `TestTag` values.

Container nodes and other non-test identifiers are excluded. The method starts from the first root in the plan and traverses its descendants, so it is intended for the standard single-root JUnit plan produced by this runner.

```mermaid
flowchart TD
    Plan["TestPlan"] --> Root["First Plan Root"]
    Root --> Descendants["Descendant TestIdentifiers"]
    Descendants --> Decision{"Is a Test?"}
    Decision -->|"No"| Ignore["Ignore Container"]
    Decision -->|"Yes"| Project["Project Display Name and Tags"]
    Project --> Result["Test"]
```

## Failure Handling And Observability

The runner uses the configured SLF4J logger to make discovery decisions visible. Important messages include:

- The resource URL and protocol being scanned.
- Each discovered test class.
- The number of class selectors found.
- The package-selection fallback.
- Classes that cannot be loaded.
- Resource or classpath scan failures.
- Excluded tags.
- Parallelism activation.

Discovery failures during individual resource or class inspection are handled as warnings, allowing other resources to be inspected. JUnit execution failures remain under the control of the launcher and registered listeners; `TestRunner` does not catch or transform test execution outcomes.

## Integration With OpenFrame Tests

The module is part of the OpenFrame OSS test-service support library and is consumed by the OpenFrame test service in this repository. The runner is adjacent to the test DTOs, page objects, authentication flows, helpers, and test suites represented in the broader `openframe-test-service-core` module tree. Those suites provide the test classes and tags; this module provides the discovery and execution mechanism.

The implementation belongs to OpenFrame OSS Library rather than this repository. Use the source links below when reviewing or changing behavior:

- [Test.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/runner/Test.java)
- [TestRunner.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/runner/TestRunner.java)
- [TestRunnerConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/runner/TestRunnerConfig.java)

## Design Considerations

### Sequential Defaults

Sequential execution preserves historical behavior and avoids introducing races into tests that share resources. It is the safe default for existing callers.

### Explicit Parallel Opt-In

Parallelism is configured per discovery request rather than globally. This makes concurrency a deliberate property of a test phase and keeps the execution policy visible at the call site.

### Class-Level Concurrency

The runner parallelizes classes, not methods within a class. This is a practical compromise for suites whose methods depend on class-scoped setup or ordered side effects while still reducing idle time from network and model calls.

### Discovery Fallback

Classpath scanning provides concrete selectors when JAR resources are available. Package selection preserves compatibility with exploded classpaths and other runtime layouts where JAR entries cannot be enumerated.

### Listener Registration

Listeners are registered once during runner construction. They receive the complete lifecycle emitted by the JUnit launcher for plans executed by that runner, which supports reporting and integration-specific observation without embedding reporting logic in the runner.

## Maintenance Guidance

When changing this module, preserve the following contracts unless all callers are updated:

- Keep sequential execution as the default.
- Keep `parallelism <= 1` equivalent to sequential execution.
- Apply both JUnit parallel configuration parameters when enabling class-level concurrency.
- Retain the package-selection fallback when classpath scanning yields no selectors.
- Avoid selecting nested classes unless the test model explicitly requires them.
- Preserve listener registration before any discovery or execution occurs.
- Keep `Test` as a stable projection of display name and tag names for callers that present test inventories.
