# Test Runner Core

## Overview

The Test Runner Core module provides the reusable JUnit Platform orchestration layer for OpenFrame's integration and end-to-end test service. It turns a configured test package into a discoverable `TestPlan`, applies include and exclude tag filters, optionally enables concurrency between test classes, executes plans through a JUnit `Launcher`, and exposes a compact listing model for test inventory and selection.

The module is implemented in the upstream `com.openframe.oss:openframe-test-service-core` artifact and is consumed by the repository's OpenFrame test service. The source files are maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b).

## Responsibilities

Test Runner Core has three closely related responsibilities:

- **Configuration**: `TestRunnerConfig` carries the package to scan and the JUnit execution listeners to register.
- **Discovery and execution**: `TestRunner` builds JUnit discovery requests, discovers test classes, creates plans, and executes those plans.
- **Test projection**: `Test` converts JUnit test identifiers into a small display-oriented model containing a display name and tags.

It deliberately does not define application-specific test cases, page objects, DTOs, authentication flows, or reporting listeners. Those concerns remain in neighboring parts of the test service and are supplied to this module through configuration and the JUnit Platform APIs.

## Architecture Overview

```mermaid
flowchart LR
    Config["TestRunnerConfig"] --> Runner["TestRunner"]
    Package["Configured test package"] --> Scan["Classpath scanner"]
    Scan --> Request["LauncherDiscoveryRequest"]
    Runner --> Request
    Request --> Launcher["JUnit Platform Launcher"]
    Launcher --> Plan["TestPlan"]
    Plan --> Execute["Test execution"]
    Plan --> List["Test list projection"]
    List --> Model["Test"]
    Runner --> Listeners["Configured test listeners"]
    Listeners --> Launcher
```

At construction time, `TestRunner` creates a JUnit `Launcher` and registers every listener in the configured listener array. A caller can then use the runner in either a convenience-oriented mode, where tags are supplied directly, or a lower-level mode, where it supplies a complete `LauncherDiscoveryRequest` or `TestPlan`.

## Component Reference

### Test Runner Configuration

`TestRunnerConfig` is the dependency-injection boundary for the runner. It contains:

- `testPackage`: the Java package used as the fallback discovery scope and as the classpath-scanning root.
- `testListeners`: JUnit `TestExecutionListener` instances that receive execution lifecycle events.

The class provides Lombok-generated accessors and constructors plus a hand-written fluent builder. The builder supports both a single configuration path and varargs listener registration:

```java
TestRunnerConfig config = TestRunnerConfig.builder()
        .testPackage("com.openframe.test.tests")
        .testListeners(listenerOne, listenerTwo)
        .build();
```

The configuration is intentionally passive. It does not discover classes or validate the package before `TestRunner` is constructed. Listener registration therefore occurs once, in the runner constructor, before any discovery or execution operation.

Source: [TestRunnerConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/runner/TestRunnerConfig.java)

### Test Runner

`TestRunner` is the orchestration component. Its public API has three layers:

1. **Convenience execution**: `run(String... tags)` builds a request from included tags, discovers a plan, and executes it.
2. **Explicit JUnit execution**: callers can pass a `LauncherDiscoveryRequest` or an already discovered `TestPlan`.
3. **Inspection**: callers can discover a plan without executing it and convert its test descendants into `List<Test>` with `list(TestPlan)`.

The runner defines `SEQUENTIAL = 1` as the default execution level. Existing callers therefore retain one-at-a-time behavior unless they explicitly request a larger class-level parallelism value.

Source: [TestRunner.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/runner/TestRunner.java)

### Test Projection

`Test` is a transport-friendly representation of a JUnit test identifier. It contains:

- `displayName`: the JUnit display name exposed to callers.
- `tags`: the set of JUnit tag names attached to the test.

`TestRunner.list(TestPlan)` traverses descendants of the plan's first root, keeps only identifiers for which `isTest()` is true, and maps each identifier into this model. Container nodes and non-test structural nodes are excluded.

Source: [Test.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/runner/Test.java)

## Discovery Pipeline

The normal discovery path is intentionally layered so callers can choose the right level of control.

```mermaid
flowchart TD
    Start["Caller selects tags or a request"] --> Build["Build discovery request"]
    Build --> Scan["Scan configured package on classpath"]
    Scan --> Found{{"Test classes found?"}}
    Found -->|"yes"| Classes["Select discovered top-level classes"]
    Found -->|"no"| Package["Select configured package"]
    Classes --> Filters["Apply include and exclude tag filters"]
    Package --> Filters
    Filters --> Discover["JUnit launcher discovers TestPlan"]
    Discover --> Inspect["Inspect plan or execute plan"]
```

### Classpath Scanning

`discoverTestClasses()` converts the configured package name to a resource path and asks the context class loader for matching resources. For JAR-backed resources, it walks entries below that path and selects `.class` files that do not contain `$`. This excludes nested and synthetic class files from the class selector list.

Each candidate is loaded through the context class loader and converted to a JUnit `ClassSelector`. A class that cannot be loaded because of `ClassNotFoundException` or `NoClassDefFoundError` is logged and skipped. Resource-level and URL-level failures are also logged rather than propagated, allowing discovery to continue with other resources.

If no class selectors are produced, the runner falls back to JUnit's `selectPackage(testPackage)`. This fallback is important for environments where the package is not exposed as a readable JAR directory, such as some exploded classpaths or custom class-loader arrangements.

The scanner currently logs non-JAR connection types but does not create selectors directly from those URLs. In those environments, package selection is the effective fallback.

### Tag Filtering

The request builder applies JUnit tag filters only when the corresponding arrays are non-null and non-empty:

- Included tags use JUnit's `includeTags` filter.
- Excluded tags use JUnit's `excludeTags` filter.
- Both filters can be present, so a test must satisfy the include filter and avoid the excluded tags.

The single-array convenience overload treats its arguments as included tags and supplies an empty exclusion array. The two-array overload exposes both filter directions and retains sequential execution by default.

## Execution Semantics

### Sequential Default

All existing convenience paths use `SEQUENTIAL`, represented by a parallelism value of `1`. For this value, or any lower value, the runner adds no parallel-execution configuration to the request. JUnit's normal execution configuration is therefore preserved.

### Opt-In Class-Level Parallelism

Callers can use `discover(includeTags, excludeTags, parallelism)` to opt into concurrent execution between test classes. When `parallelism` is greater than one, the runner adds these JUnit Jupiter settings to the discovery request:

- parallel execution enabled
- default execution mode set to `same_thread`
- class execution mode set to `concurrent`
- fixed parallelism set to the requested value

This combination keeps methods within one test class on the same thread and allows separate classes to run concurrently. That distinction protects class-local ordering and thread-local setup while improving throughput for isolated, I/O-bound suites.

The execution settings are part of the request's resulting plan. Consequently, a caller may discover a plan first and later execute it with `run(TestPlan)` without losing the requested class-level concurrency.

Parallelism must be enabled selectively. It is suitable for suites whose cases do not share mutable fixtures, browser state, or other process-wide resources. It is not a safe global default for tests whose methods depend on one another or share a single UI session.

## Public Operation Flow

```mermaid
sequenceDiagram
    participant Caller
    participant Runner as "TestRunner"
    participant Launcher
    participant Plan as "TestPlan"
    participant Listener as "TestExecutionListener"

    Caller->>Runner: Construct with TestRunnerConfig
    Runner->>Launcher: Create launcher
    Runner->>Launcher: Register configured listeners
    Caller->>Runner: discover tags or request
    Runner->>Launcher: Discover request
    Launcher-->>Runner: Return TestPlan
    Caller->>Runner: run plan
    Runner->>Launcher: Execute TestPlan
    Launcher-->>Listener: Emit execution events
    Caller->>Runner: list plan
    Runner-->>Caller: Return List<Test>
```

## Usage Patterns

### Execute Included Tags

Use the convenience method when the caller only needs to run tests selected by tags and does not need to inspect the plan first.

```java
runner.run("smoke", "regression");
```

### Discover, Inspect, Then Execute

Use separate discovery and execution when a service needs to present the available tests, validate selection, or record a plan before execution.

```java
TestPlan plan = runner.discover(
        new String[] {"ai"},
        new String[] {"slow"},
        4);

List<Test> tests = runner.list(plan);
runner.run(plan);
```

The example requests up to four concurrent test classes while keeping methods within each class on the same thread. The caller remains responsible for ensuring that the selected suite is isolated enough for this mode.

### Execute a Custom Request

Callers that need JUnit selectors or configuration beyond the convenience overloads can construct a `LauncherDiscoveryRequest` themselves and pass it to `discover` or `run`. This preserves the runner's registered listeners while allowing the caller to own request construction.

## Extension and Integration Points

### JUnit Platform

The module delegates discovery and execution to the JUnit Platform Launcher. It uses class selectors, package selectors, tag filters, test identifiers, test plans, and Jupiter configuration parameters rather than implementing a separate test engine.

### Execution Listeners

Listeners are supplied through `TestRunnerConfig` and registered during runner construction. This makes reporting, lifecycle observation, result persistence, and external notifications replaceable without changing discovery logic.

### Test Packages

The configured package is both the scanner root and the package-selection fallback. A package should therefore encompass the intended test classes while avoiding unrelated classes that could be selected by package discovery.

### Class Loader

Discovery uses the current thread context class loader. Deployments that use custom class loaders should ensure that the configured package resources and candidate test classes are visible through that loader.

## Operational Considerations

- **Listener initialization**: configure all listeners before constructing `TestRunner`; registration happens in the constructor.
- **Empty or invalid package**: classpath scanning may find nothing, after which JUnit receives the configured package selector. The caller should provide a valid package to avoid an empty or unexpectedly broad plan.
- **Load failures**: individual class-load failures are logged and skipped, so an apparently successful discovery can contain fewer classes than the package physically contains.
- **Resource protocols**: JAR resources receive explicit scanning. Other URL connection types are logged and rely on package-selection fallback.
- **Test plan roots**: `list(TestPlan)` uses the first root returned by the plan. This matches the module's current assumption that the relevant test tree is rooted there.
- **Parallel safety**: class-level concurrency is opt-in and should be limited to isolated suites. Shared fixtures, one-browser tests, and order-dependent methods should remain sequential.
- **Observability**: discovery counts, scanned URLs, excluded tags, parallelism, and class-load failures are logged through SLF4J.

## Design Summary

Test Runner Core is a small adapter around the JUnit Platform with a practical discovery enhancement. Its default path is conservative and compatible with historical callers: configured listeners are registered once, tests are discovered from a configured package, tag filters are optional, and execution is sequential. More advanced callers can retain control over the full JUnit request or opt into class-level parallelism for suitable suites. The `Test` projection keeps plan inspection simple without exposing the full JUnit identifier graph.
