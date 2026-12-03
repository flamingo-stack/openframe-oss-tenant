# Device Logs Tests

## Purpose

The Device Logs Tests class validates the read-only device-agent log connection used by the device Logs view. It calls `DeviceLogApi`, models responses as `DeviceLogConnection` and `DeviceLogEntry`, and verifies both successful queries and GraphQL validation failures.

Source: [DeviceLogsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/DeviceLogsTest.java)

## Ordered Scenario

The class uses JUnit order annotations because later cases reuse the bounded window and page captured by the first case.

```mermaid
flowchart TD
    Tenant["Read tenant-wide defaults"] --> Pin["Pin non-empty time window"]
    Pin --> Levels["Filter by log levels"]
    Levels --> Text["Filter literal text"]
    Text --> Pages["Read cursor pages"]
    Pages --> Reject["Reject invalid arguments"]
    Reject --> Machine["Read seeded Windows device"]
```

## Assertions

- The default tenant query returns at most 100 entries in a 24-hour window, newest first.
- The pinned window has inclusive `from` and `to` bounds, valid log levels, messages, cursors, and matching page-info cursors.
- Level filters return only requested levels.
- `contains` and `excludes` are case-insensitive and literal, including the `.*` example.
- A second page queried with the first page's end cursor is older, non-overlapping, and marked as having a previous page.
- Ranges over 30 days, inverted ranges, empty device lists, more than 50 devices, unknown devices, excessive search terms, overlong terms, and malformed cursors return `VALIDATION_ERROR` or `DEVICE_NOT_FOUND` as appropriate.
- A named device defaults to a seven-day window and all returned entries belong to that device. The deprecated machine-id query remains covered for compatibility.

## Data and Skip Conditions

The Windows-specific case searches for the seeded hostname `vm115982` through `DeviceApi`. It is skipped when that device is not enrolled. Pagination is skipped when the pinned tenant window contains no more than two five-entry pages. These assumptions avoid turning absent fixture data into a false API failure.

## Key Limits

| Concern | Contract |
| --- | --- |
| Tenant default lookback | 24 hours |
| Device default lookback | 7 days |
| Explicit maximum range | 30 days |
| Default page size | 100 |
| Pagination probe size | 5 |
| Maximum named devices | 50 |
| Maximum search terms | 5 |
| Maximum term length | 256 characters |

## Related API Flow

```mermaid
sequenceDiagram
    participant Test as "Device Logs Test"
    participant Api as "DeviceLogApi"
    participant Service as "GraphQL API"

    Test->>Api: Query default or bounded logs
    Api->>Service: Submit deviceLogs request
    Service-->>Api: Connection with nodes and page info
    Api-->>Test: Map DTOs
    Test->>Test: Assert ordering, filters, and cursors
```

