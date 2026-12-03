# Device Management Tests

## Purpose

The Device Management Tests module is an end-to-end validation suite for device-facing GraphQL capabilities in OpenFrame. It runs from the `openframe-test` service and exercises device discovery, device metadata, Fleet and Mesh integrations, device logs, device tags, lifecycle cleanup, and destructive device removal flows.

The tests are implemented in the OpenFrame OSS Library's `openframe-test-service-core` artifact and consumed by this repository at version `7.0.11`. The current module contains four JUnit 5 test classes:

- [Device Logs Tests](device-management-tests/device_logs_tests/device_logs_tests.md)
- [Devices Tests](device-management-tests/devices_tests/devices_tests.md)
- [Stale Device Cleanup Tests](device-management-tests/stale_device_cleanup_tests/stale_device_cleanup_tests.md)
- [Tags Tests](device-management-tests/tags_tests/tags_tests.md)

Source files are maintained in the upstream library:

- [DeviceLogsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/DeviceLogsTest.java)
- [DevicesTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/DevicesTest.java)
- [StaleDeviceCleanupTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/StaleDeviceCleanupTest.java)
- [TagsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TagsTest.java)

## Scope and Execution Model

The suite is API-oriented rather than a unit test of the tenant service. It calls shared `DeviceApi` and `TagApi` helpers, receives DTOs such as `Machine`, `DeviceLogConnection`, and `TagDefinition`, and verifies behavior with AssertJ assertions. JUnit tags distinguish SaaS, feature, read-only, archive, stale-device, and device-log scenarios.

Several cases are data-aware:

- Tests select an existing enrolled device when possible instead of inventing a device record.
- The Windows log case looks for the seeded hostname `vm115982` and is skipped when that device is unavailable.
- Log filtering and pagination reuse the time window pinned by the first ordered log case.
- Cleanup is scoped to the current pipeline hostname and retires only non-online duplicate rows.
- Destructive deletion is marked `archive` and checks pipeline organization scope before invoking uninstall.

## Architecture Overview

```mermaid
flowchart LR
    Runner["openframe-test runner"] --> Suite["Device Management Tests"]
    Suite --> DeviceApi["DeviceApi"]
    Suite --> DeviceLogApi["DeviceLogApi"]
    Suite --> TagApi["TagApi"]
    DeviceApi --> GraphQL["OpenFrame GraphQL API"]
    DeviceLogApi --> GraphQL
    TagApi --> GraphQL
    GraphQL --> DeviceData["Device and tag data"]
    DeviceApi --> Fleet["Fleet integration"]
    DeviceApi --> Mesh["MeshCentral integration"]
    Suite --> Assertions["JUnit and AssertJ assertions"]
```

The test layer is deliberately thin: API helper classes perform requests and DTO mapping, while the four test classes define behavioral contracts and test data boundaries. The tenant environment supplies the enrolled agents and backing data needed for integration assertions.

## Test Class Responsibilities

### Device Logs Tests

[Device Logs Tests](device-management-tests/device_logs_tests/device_logs_tests.md) validates the read-only device log connection. It checks default time windows, newest-first ordering, inclusive ranges, level filtering, literal case-insensitive text matching, cursor pagination, and validation errors for invalid ranges, devices, terms, and cursors.

### Devices Tests

[Devices Tests](device-management-tests/devices_tests/devices_tests.md) covers device filters and lookup, hostname and operating-system search, tag filtering, Fleet and Mesh metadata, nickname mutation, and the dashboard-style force-uninstall lifecycle.

### Stale Device Cleanup Tests

[Stale Device Cleanup Tests](device-management-tests/stale_device_cleanup_tests/stale_device_cleanup_tests.md) prevents repeated pipeline enrollment from leaving ambiguous duplicate hostnames. It uses a status transition to `DELETED`, not a hard delete, and only retires non-online rows for the current target hostname.

### Tags Tests

[Tags Tests](device-management-tests/tags_tests/tags_tests.md) validates the tenant-wide device-tag definition lifecycle: create, edit, list by entity type, key and value suggestions, delete, and best-effort cleanup.

## Cross-Test State and Ordering

`DeviceLogsTest` uses `@TestMethodOrder(OrderAnnotation.class)`. Its first case establishes a time window and stores the resulting page in static fields. The subsequent filter and pagination cases assume that the page exists and is non-empty. This creates an intentional dependency within that class:

```mermaid
flowchart TD
    Start["Start device log suite"] --> Default["Read tenant-wide default page"]
    Default --> Pin["Pin a bounded time window"]
    Pin --> Filter["Apply level and text filters"]
    Filter --> Paging["Read consecutive cursor pages"]
    Paging --> Invalid["Check rejected arguments"]
    Invalid --> Device["Read seeded Windows device logs"]
```

`TagsTest` similarly orders creation and editing before suggestions, then deletion. Its `@AfterAll` hook attempts to remove the tag if an earlier case leaves it behind.

`DevicesTest` does not require a fixed order for ordinary reads. The nickname case uses a `try`/`finally` block to restore the original value. The dashboard deletion case is isolated by the `archive` tag because it causes an agent uninstall and eventually removes the device from listed results.

## Behavioral Contracts

### Device Reads and Filtering

The suite expects device filters to expose non-empty status, operating-system, and organization options with labels, values, and counts. A selected device must expose identity, lifecycle timestamps, status, operating system, organization, tool connections, and installed agent metadata. Search and filters must preserve the requested hostname, OS, or tag semantics rather than merely returning a non-empty result.

### Integrated Inventory

A device with a Fleet agent must resolve hardware, users, software, and optional vulnerability information. A device with a MeshCentral agent must resolve node identity and connection metadata. These checks ensure the device record and its external-tool references remain usable together.

### Log Query Semantics

Tenant-wide logs default to a 24-hour window, while a query naming devices defaults to seven days. Explicit ranges are inclusive and cannot exceed 30 days. Results are newest first by ingestion timestamp. `machineIds` is omitted for a tenant-wide query, must contain at least one device when present, and is limited to 50 devices. Text terms are literal, case-insensitive, and bounded in count and length.

### Lifecycle Safety

The force-uninstall flow expects an immediate `PENDING_DELETION` or `DELETED` state, followed by eventual `DELETED` status and removal from listed devices. Stale cleanup uses a narrower rule: only prior rows for the current hostname that are not `ONLINE` are transitioned to `DELETED`; all remaining rows must be online.

## Failure and Skip Behavior

Assumptions are used where the environment may legitimately lack seeded data. For example, the single-device log case skips if `vm115982` is not enrolled, and pagination skips when the pinned window contains too few lines. These skips are different from API contract failures: malformed ranges, unknown devices, excessive terms, and invalid cursors are expected to return explicit GraphQL error codes and are asserted as failures if they do not.

The tests also use unique run identifiers for temporary names and tag keys. This avoids collisions between concurrent or repeated pipeline runs. Destructive operations remain explicitly tagged so CI selection can exclude them from a read-only validation pass.

## Dependencies and Runtime Context

The module is assembled from the `com.openframe.oss:openframe-test-service-core` library at version `7.0.11`. The tenant repository publishes the `com.openframe:openframe-test` Maven artifact at version `1.0.0-SNAPSHOT`, and its `openframe-test` service runs these library-provided tests.

The suite relies on the following runtime concepts:

- GraphQL device, log, and tag operations exposed through shared API helpers.
- Seeded enrolled agents, including Fleet MDM and MeshCentral connections where integration tests require them.
- Pipeline context for organization scoping and a configured target hostname for stale cleanup.
- A tenant data store whose device and tag state survives long enough for ordered assertions.

For deployment and environment configuration, refer to the platform's service configuration rather than assuming a route or endpoint that is not defined by these test classes.

## Maintenance Guidance

When changing a device contract, update the focused test class whose behavior is affected and preserve the safety boundaries around destructive operations. In particular:

1. Keep log-window assertions tolerant of runner/API clock skew while retaining explicit maximum-range checks.
2. Preserve cursor assertions and non-overlap checks when changing log pagination.
3. Keep nickname and tag mutations reversible or cleaned up after the test.
4. Do not broaden stale cleanup beyond the current hostname and non-online statuses without an explicit safety review.
5. Keep dashboard deletion separate from ordinary read tests and retain the organization-scope guard.
