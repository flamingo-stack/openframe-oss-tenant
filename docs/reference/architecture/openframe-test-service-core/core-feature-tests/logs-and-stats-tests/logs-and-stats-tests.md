# Logs And Stats Tests

## Overview

The Logs And Stats Tests module is a focused part of the OpenFrame test service. It contains two JUnit-based test classes from the `com.openframe.oss:openframe-test-service-core` library:

- `LogsTest`, an enabled SaaS feature suite that validates log discovery, details, search, filtering, sorting, and timestamp-range behavior.
- `StatsTest`, a disabled operational utility that collects operating-system version statistics across all configured tenant domains.

The module runs inside the repository's `openframe-test` service. Its source implementations are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests).

## Scope and Responsibilities

The module verifies two related observability capabilities:

1. **Log retrieval and analysis**: confirms that the logs API exposes usable filter metadata and returns structurally valid log events and details.
2. **Fleet statistics collection**: provides a manually enabled batch utility for counting normalized operating-system versions across tenant fleets.

`LogsTest` is a conventional feature-test suite. `StatsTest` is not a normal assertion suite: JUnit marks it with `@Disabled`, and its active test writes a tab-separated report to `stats.txt`.

## Architecture Overview

```mermaid
flowchart LR
    Runner["JUnit Test Runner"] --> Logs["LogsTest"]
    Runner --> Stats["StatsTest"]
    Logs --> LogsApi["LogsApi"]
    LogsApi --> LogsEndpoint["Logs Service API"]
    LogsEndpoint --> LogData["Log Events and Details"]
    Stats --> TenantFile["openframe.all.tenants.json"]
    Stats --> TenantWorkers["15-Thread Tenant Workers"]
    TenantWorkers --> DeviceApi["DeviceApi"]
    DeviceApi --> FleetData["Tenant Fleet Data"]
    TenantWorkers --> StatsMap["Concurrent OS Statistics"]
    StatsMap --> StatsFile["stats.txt"]
```

## Component Summary

| Component | Source | Role | Execution state |
|---|---|---|---|
| `LogsTest` | [`LogsTest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/LogsTest.java) | Validates log filters, event lists, details, search, severity filters, timestamp sorting, and timestamp ranges. | Enabled; tagged `saas`, with feature/read test tags. |
| `StatsTest` | [`StatsTest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/StatsTest.java) | Collects tenant-wide operating-system version counts. | Disabled; intended as an operational collection utility. |

## Logs Test Suite

### Test Setup

`LogsTest` extends `BaseTest` and uses `LogsApi` for all service interactions. The suite is annotated with `@Tag("saas")` and each test is categorized with `@Tag("feature")` and `@Tag("read")`. These tags allow the test runner to select the suite as part of SaaS read-feature validation.

The suite consumes the following data types:

- `LogFilters`, returned by the filter metadata endpoint.
- `LogEvent`, returned by list and search operations.
- `LogDetails`, returned for an individual event.
- `LogGenerator`, used to construct severity, timestamp-sort, and timestamp-range request parameters.

### Filter Metadata

`testGetLogFilters` calls `LogsApi.getLogFilters()` and requires a non-null response. It also requires non-empty tool type, event type, and severity collections. This verifies that clients can discover the supported dimensions before constructing filtered requests.

### Log Listing

`testListLogs` calls `LogsApi.getLogs()` and requires at least one event. Every returned event must provide:

- A non-null tool event identifier.
- Non-empty event and tool types.
- A non-empty timestamp and ingest day.
- A non-empty summary.

These assertions validate both collection availability and the minimum fields needed for display, search, and subsequent detail retrieval.

### Log Details

`testGetLogDetails` first obtains a list, selects the first event, and passes it to `LogsApi.getLogDetails`. The returned `LogDetails` object must be non-null, and its tool event ID, event type, and tool type must match the source `LogEvent`. This checks that the detail lookup addresses the same event rather than merely returning any valid log.

### Search

`testSearchLogs` derives a search term from the first log summary through `LogGenerator.searchTerm`. It then calls `LogsApi.searchLogs(searchWord)` and requires a non-empty result whose first summary contains the generated term. The test therefore uses data already present in the environment and avoids relying on a hard-coded summary.

### Severity Filtering

`testFilterLogs` obtains available severities, chooses the first one, and creates a request with `LogGenerator.severityFilter`. The response must contain events, and every event must have the selected severity. This checks both filter acceptance and response-side filtering correctness.

### Timestamp Ordering

`testSortLogsByTimestampAscending` requests timestamps using `timestampSort("ASC")`. The response must be non-empty and AssertJ's `isSorted()` assertion must pass, proving that the service returns timestamps from oldest to newest.

### Inclusive Timestamp Ranges

`testFilterLogsByTimestampRange` first retrieves timestamps in ascending order, uses the first and last values as the lower and upper bounds, and sends those values through `timestampRangeFilter`. Every returned timestamp must be between the bounds, inclusively. The test consequently verifies range interpretation without assuming fixed dates.

## Logs Request Flow

```mermaid
sequenceDiagram
    participant Test as "LogsTest"
    participant Api as "LogsApi"
    participant Service as "Logs Service"
    participant Assert as "AssertJ Assertions"

    Test->>Api: Request filter metadata
    Api->>Service: Get supported log filters
    Service-->>Api: LogFilters
    Api-->>Test: LogFilters
    Test->>Assert: Verify filter collections are non-empty
    Test->>Api: List logs or search logs
    Api->>Service: Query log events
    Service-->>Api: LogEvent list
    Api-->>Test: LogEvent list
    Test->>Assert: Verify required event fields
    Test->>Api: Get details for selected event
    Api->>Service: Resolve event details
    Service-->>Api: LogDetails
    Api-->>Test: LogDetails
    Test->>Assert: Compare detail identity fields
```

## Stats Collection Utility

### Activation and Purpose

`StatsTest` extends `BaseTest` but is annotated with `@Disabled`. Consequently, normal JUnit execution skips the class. When deliberately enabled, `collectStats` builds a cross-tenant report of operating-system versions for devices selected by `statDevicesFilter()`.

Unlike `LogsTest`, this class does not assert expected service behavior. It gathers operational data, prints sorted results, and persists them to a local file.

### Tenant Discovery

`getDomains` loads `/openframe.all.tenants.json` from the test classpath with Jackson's `JsonMapper`. It parses the resource as a list of string maps and returns each map's `domain` value. The resource is therefore a required runtime input when the utility is enabled.

### Concurrent Collection

`collectStats` creates a fixed thread pool with 15 workers. Each tenant domain is submitted as a separate task. A task:

1. Prints the domain being processed.
2. Changes the API base URL to `https://{domain}/` using `setBaseUrl`.
3. Retrieves fleet IDs with `getAllDevices(statDevicesFilter(), 100)`.
4. Waits 50 milliseconds between fleet-version requests.
5. Calls `getFleetOsVersion(fleetId)` for every returned fleet ID.
6. Normalizes and merges non-blank versions into a shared `ConcurrentHashMap`.

Each task catches exceptions around individual fleet processing and continues. The outer method waits for every submitted `Future` before sorting the collected counts.

### Version Normalization

`normalizeOsVersion` removes the trailing numeric version from Windows strings when the string begins with `Windows`. For example, a Windows value ending in a pattern such as `10.0.19045` is grouped under its Windows family label. Non-Windows values are returned unchanged.

The resulting map is sorted by count in descending order. Each entry is printed as a tab-separated count and operating-system label and then passed to `saveStats`, which writes the same format to `stats.txt` in the current working directory.

## Statistics Collection Flow

```mermaid
flowchart TD
    Start["Enable StatsTest"] --> Load["Load tenant domains"]
    Load --> Pool["Create 15-worker pool"]
    Pool --> Domain["Process one tenant domain"]
    Domain --> Base["Set tenant API base URL"]
    Base --> Devices["List fleet IDs with page size 100"]
    Devices --> Version["Read fleet OS version"]
    Version --> Normalize["Normalize Windows version labels"]
    Normalize --> Merge["Merge count in concurrent map"]
    Merge --> More{{"More fleet IDs?"}}
    More -->|"Yes"| Version
    More -->|"No"| Wait["Wait for all tenant tasks"]
    Wait --> Sort["Sort counts descending"]
    Sort --> Write["Print and write stats.txt"]
```

## Data and Environment Assumptions

### Logs Test Assumptions

- The logs service is reachable through the configured `LogsApi` request context.
- At least one log event exists for list, detail, search, severity, and timestamp tests.
- Returned logs contain the fields required by the assertions.
- At least one severity is exposed by the filter metadata endpoint.
- The same test environment supports timestamp sorting and inclusive range filtering.

### Stats Utility Assumptions

- `openframe.all.tenants.json` is available on the test runtime classpath.
- Each tenant record contains a `domain` field.
- The configured domains are reachable over HTTPS.
- Device and fleet APIs accept the selected statistics filter and page size.
- The process has permission to create or overwrite `stats.txt`.

## Execution and Maintenance Notes

- Run `LogsTest` through the repository's normal OpenFrame test-service JUnit configuration and select the `saas`, `feature`, or `read` tags as appropriate.
- Do not treat `StatsTest` as part of the default regression gate while it remains disabled.
- Enable `StatsTest` only when a tenant-wide snapshot is intentionally required, because it changes the base URL across concurrent tasks and performs potentially large API reads.
- Preserve the dynamic test-data strategy in `LogsTest`: it derives search terms and timestamp bounds from returned data rather than hard-coding environment-specific values.
- Review the generated `stats.txt` output as an operational artifact, not as a version-controlled test expectation.

## Dependency and Ownership Context

The module is consumed at runtime through the repository's `openframe-test` service and is supplied by the pinned OpenFrame OSS Library test artifact, `com.openframe.oss:openframe-test-service-core:7.0.11`. The two documented classes are library source components, while the repository provides the service packaging and execution environment.

The module does not define public application endpoints. It exercises endpoints exposed by the test-service API layer through `LogsApi` and, for the statistics utility, device operations exposed through `DeviceApi`.

## Source References

- [LogsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/LogsTest.java)
- [StatsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/StatsTest.java)
- [OpenFrame OSS Library test-service source directory](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests)
