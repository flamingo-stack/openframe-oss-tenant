# Api And Stats Tests

## Purpose

The Api And Stats Tests module is a focused part of the `openframe-test-service-core` test suite. It validates API-key lifecycle behavior and contains a disabled, multi-tenant statistics collector for counting device operating-system versions.

The module is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-test-service-core` at version `7.0.11`. In this repository, the artifact is run by the `openframe/services/openframe-test` service. The source files are maintained in the library repository:

- [ApiKeysTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ApiKeysTest.java)
- [StatsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/StatsTest.java)

## Module Composition

The module contains two test classes:

| Component | Role | Execution state |
| --- | --- | --- |
| `ApiKeysTest` | Ordered end-to-end coverage for creating, reading, editing, disabling, re-enabling, regenerating, and deleting an API key | Enabled, tagged `oss` and `api-keys` |
| `StatsTest` | Concurrent collection of operating-system statistics across domains listed in a tenant resource | Disabled with `@Disabled` |

Both classes extend `BaseTest`, which supplies the shared test context. `ApiKeysTest` uses the API-key client and DTOs from the test service core. `StatsTest` uses device API helpers, a device filter, request base-URL configuration, and Jackson JSON parsing.

## Architecture Overview

The module has two distinct paths: a deterministic lifecycle test for one user-owned API key, and an opt-in batch collector that queries many tenant domains.

```mermaid
flowchart LR
    Runner["JUnit Test Runner"] --> ApiKeys["ApiKeysTest"]
    Runner --> Stats["StatsTest"]
    ApiKeys --> ApiClient["ApiKeyApi"]
    ApiClient --> ApiEndpoints["API Key Endpoints"]
    ApiEndpoints --> TenantApi["OpenFrame API"]
    Stats --> TenantFile["openframe.all.tenants.json"]
    Stats --> UrlHelper["setBaseUrl"]
    UrlHelper --> DeviceApi["DeviceApi"]
    DeviceApi --> TenantApis["Tenant Device APIs"]
    Stats --> StatsFile["stats.txt"]
```

## Api Keys Test

### Responsibility

`ApiKeysTest` verifies the complete lifecycle of one API key belonging to the authenticated administrator. It deliberately creates the key used by the test and carries its identifier through the ordered cases, avoiding assumptions about pre-existing keys.

The class is annotated with `@TestMethodOrder(MethodOrderer.OrderAnnotation.class)`. The test sequence is therefore part of the contract: later cases depend on state established by earlier cases.

### Test State

The class stores the following state statically so that ordered test methods can share it:

- `RUN_ID` makes names unique for each test run.
- `NAME` and `DESCRIPTION` identify the initially created key.
- `NEW_NAME`, `NEW_DESCRIPTION`, and `EXPIRES_AT` define the edited state.
- `created` retains the original creation response, including the first full secret.
- `keyId` tracks the current key identifier.
- `replacedKeyId` tracks the identifier invalidated by regeneration.

The expiry timestamp is calculated once at class initialization, 30 days from the current time, and truncated to seconds to match API timestamp precision.

### Lifecycle Sequence

```mermaid
sequenceDiagram
    participant JUnit as "JUnit Runner"
    participant Test as "ApiKeysTest"
    participant API as "ApiKeyApi"
    participant Service as "OpenFrame API"

    JUnit->>Test: Create API key
    Test->>API: createApiKey(request)
    API->>Service: POST API key
    Service-->>API: Key metadata and one-time full secret
    API-->>Test: CreateApiKeyResponse
    Test->>API: List and get key
    API->>Service: Read API key state
    Service-->>Test: Current key metadata
    Test->>API: Update name, description, and expiry
    API->>Service: Update API key
    Service-->>Test: Updated metadata
    Test->>API: Disable and re-enable key
    API->>Service: Update enabled flag
    Service-->>Test: Updated enabled state
    Test->>API: Regenerate key
    API->>Service: Replace identifier and secret
    Service-->>Test: New key and one-time secret
    Test->>API: Delete current key
    API->>Service: Delete API key
    Service-->>Test: Deleted
```

### Ordered Cases

| Order | Test display name | Main behavior verified |
| ---: | --- | --- |
| 1 | Create an API key | A new key has an `ak_` identifier, persisted name and description, enabled status, zero request count, and a one-time full key beginning with `<keyId>.sk_`. |
| 2 | List API keys | The created key is visible in the current user's key list with its name and enabled status. |
| 3 | Get an API key | A direct lookup returns the expected identifier, name, description, and enabled status. |
| 4 | Edit an API key | Name, description, and expiry change while the identifier and enabled state remain unchanged. The update timestamp advances. |
| 5 | Disable an API key | The key becomes disabled but remains discoverable in list and direct-read operations, and unrelated fields are preserved. |
| 6 | Re-enable a disabled API key | The key returns to enabled status in both the update response and list response. |
| 7 | Regenerate an API key | Regeneration produces a different `ak_` identifier and secret while preserving name, description, and expiry. The old identifier disappears from the list. |
| 8 | A regenerated key's old id no longer resolves | Direct lookup and regeneration of the replaced identifier both return HTTP 404. This case is conditionally skipped if regeneration did not complete. |
| 9 | Delete an API key | The current key is removed from direct lookup and from the list. |

### Assertions And Isolation

The test validates both response payloads and follow-up reads. In particular, it checks that partial updates do not erase omitted fields, that disabled keys remain listed, and that regeneration is a replacement rather than an additional key.

The test is isolated by using a run-specific name and by operating only on the key it created. The `@AfterAll` cleanup method performs a raw delete if a failure occurs before the explicit deletion case. Raw cleanup is used because it must not throw and obscure the original failure.

The `requireKey()` helper uses JUnit assumptions to skip dependent cases when creation failed. The `find()` helper locates the test key in a returned list. The `secretOf()` helper extracts the `sk_` portion after the dot so regeneration can prove that the secret changed without exposing or comparing unrelated key material.

## Stats Test

### Responsibility

`StatsTest` is a disabled utility-style test for collecting operating-system-version counts across all tenant domains in `openframe.all.tenants.json`. It is not part of the normal test run because the class is annotated with `@Disabled`.

When explicitly enabled, the test reads each tenant's `domain`, changes the request base URL to `https://<domain>/`, retrieves matching devices, queries each device's fleet operating-system version, aggregates normalized versions, prints sorted totals, and writes the same tab-separated data to `stats.txt`.

### Collection Flow

```mermaid
flowchart TD
    Start["Start collectStats"] --> ReadTenants["Read tenant domains from JSON"]
    ReadTenants --> CreateWorkers["Create fixed pool of 15 workers"]
    CreateWorkers --> DomainWork["Process one domain per task"]
    DomainWork --> SetUrl["Set tenant base URL"]
    SetUrl --> FindDevices["Get devices using statDevicesFilter"]
    FindDevices --> DeviceLoop["Query each fleet OS version"]
    DeviceLoop --> Normalize["Normalize OS version"]
    Normalize --> Merge["Merge count in concurrent map"]
    Merge --> Wait["Wait for all futures"]
    Wait --> Sort["Sort counts descending"]
    Sort --> Print["Print tab-separated totals"]
    Print --> Write["Write stats.txt"]
```

### Tenant Input

`getDomains()` creates a Jackson `JsonMapper`, opens `/openframe.all.tenants.json` from the classpath, parses an array of string maps, and returns the value associated with each `domain` field. The method expects the resource to be packaged with the test runtime and propagates parsing or I/O failures to the caller.

### Concurrent Collection

`collectStats()` uses a fixed thread pool with 15 workers. Each submitted task:

1. Logs its domain.
2. Sets the request base URL to the tenant's HTTPS root.
3. Retrieves fleet identifiers using `getAllDevices(statDevicesFilter(), 100)`.
4. Waits 50 milliseconds between device requests.
5. Calls `getFleetOsVersion(fleetId)`.
6. Ignores null or blank versions.
7. Merges normalized versions into a `ConcurrentHashMap`.

The method retains each `Future` and calls `get()` on all of them before sorting results. The executor is managed with try-with-resources so it is closed after collection.

### Version Normalization

`normalizeOsVersion()` removes the trailing numeric build segment from Windows version strings. For example, a Windows value ending in a four-part numeric suffix is reduced to its non-version label. Non-Windows values are returned unchanged. This groups Windows devices by the broader product label while preserving the source value for other operating systems.

### Output

The final map entries are sorted by descending count. Each entry is printed as:

```text
<count>\t<normalized operating-system version>
```

`saveStats()` writes the same representation to `stats.txt` in the process working directory. Existing content is replaced by `Files.writeString`.

Because `StatsTest` changes a shared request base URL from multiple worker tasks, it should remain an explicitly controlled diagnostic utility unless the request helper provides thread-local URL state. Re-enabling it also requires tenant credentials, reachable tenant domains, the classpath JSON resource, and permission to write the output file.

## Dependencies And Boundaries

| Dependency | Used by | Purpose |
| --- | --- | --- |
| `BaseTest` | Both classes | Common test base and runtime setup. |
| `ApiKeyApi` | `ApiKeysTest` | Creates, lists, reads, updates, regenerates, and deletes API keys. |
| API-key request and response DTOs | `ApiKeysTest` | Carries create, update, metadata, and one-time-secret data. |
| `RunId` | `ApiKeysTest` | Produces unique test data names. |
| JUnit Jupiter | Both classes | Test lifecycle, ordering, tags, display names, assumptions, and disabling. |
| AssertJ | `ApiKeysTest` | Fluent response and state assertions. |
| Jackson `JsonMapper` | `StatsTest` | Parses the tenant-domain resource. |
| `DeviceApi` | `StatsTest` | Retrieves device identifiers and operating-system versions. |
| `statDevicesFilter` | `StatsTest` | Selects the devices included in the statistics run. |
| `setBaseUrl` | `StatsTest` | Switches requests to the current tenant domain. |

The module does not define production endpoints or persistence. It exercises APIs exposed by the surrounding OpenFrame services and uses test-service-core client and DTO abstractions to keep endpoint details out of the test methods.

## Execution Guidance

Run the enabled API-key coverage through the repository's normal `openframe-test` test-service workflow and select the `oss` or `api-keys` tags when supported by that workflow. The exact command and environment are owned by the service build configuration and are not defined by the two source files documented here.

Do not treat `StatsTest` as ordinary regression coverage. It is disabled by design and is intended for an operator-controlled collection run after verifying tenant input, authentication, URL isolation, rate limits, and output permissions.

## Failure And Cleanup Behavior

The API-key suite uses ordered assumptions to prevent cascaded failures from producing misleading assertions. If creation fails, dependent cases are skipped. If regeneration does not happen, the old-identifier negative case is skipped. If a case fails before deletion, `cleanup()` attempts to delete the current key through the raw API method.

The statistics collector propagates failures from tenant-file parsing, worker completion, and output writing. Exceptions encountered while querying an individual device are intentionally swallowed, allowing collection to continue, but this also means per-device errors are not represented in the output counts.

## Source And Ownership

The implementation belongs to the OpenFrame OSS Library repository and is consumed here as the pinned `openframe-test-service-core` dependency. Refer to the source files for the authoritative implementation and annotations:

- [ApiKeysTest source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ApiKeysTest.java)
- [StatsTest source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/StatsTest.java)
