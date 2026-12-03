# Logs And Notifications Tests

## Purpose

The Logs And Notifications Tests module is a focused end-to-end test slice in the OpenFrame test service. It validates the caller-facing log and notification capabilities exposed through the GraphQL test APIs. The module is implemented by two upstream test classes:

- [LogsTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/LogsTest.java), supplied by `com.openframe.oss:openframe-test-service-core`.
- [NotificationsTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/NotificationsTest.java), supplied by `com.openframe.oss:openframe-test-service-core`.

In this repository, the tests run through the `openframe-test` service. The test service artifact is consumed from the OpenFrame OSS Library at version `7.0.11`, while the classes themselves exercise the deployed tenant APIs rather than local production implementations.

## Scope And Responsibilities

The module covers two related but distinct areas:

| Area | Main responsibility | Primary test class |
| --- | --- | --- |
| Logs | Verify log filter metadata, listing, detail lookup, text search, severity filtering, timestamp sorting, and timestamp-range filtering. | `LogsTest` |
| Notifications | Verify inbox listing, unread counts, read-state transitions, deletion, entity-scoped and bulk operations, settings persistence, and settings restoration. | `NotificationsTest` |

Both classes extend `BaseTest` and use AssertJ assertions. `LogsTest` uses feature and read tags for independently selectable read-only checks. `NotificationsTest` adds notification-specific and lifecycle tags, and uses ordered execution because later cases depend on state established by earlier cases.

## Architecture Overview

The module sits at the boundary between the test runner, the test-service API clients, and the deployed OpenFrame GraphQL API.

```mermaid
graph TD
    Runner["JUnit 5 Test Runner"] --> Logs["LogsTest"]
    Runner --> Notifications["NotificationsTest"]
    Logs --> LogsApi["LogsApi"]
    Notifications --> NotificationApi["NotificationApi"]
    Notifications --> TicketApi["TicketApi"]
    LogsApi --> GraphQL["OpenFrame GraphQL API"]
    NotificationApi --> GraphQL
    TicketApi --> GraphQL
    GraphQL --> LogDomain["Log Queries And Filters"]
    GraphQL --> NotificationDomain["Notification Inbox And Settings"]
    GraphQL --> TicketDomain["Ticket Lookup"]
```

The test classes do not directly construct HTTP requests. Instead, they call test-service API clients such as `LogsApi`, `NotificationApi`, and `TicketApi`. DTOs represent response contracts, while generators and helpers construct query parameters or normalize identifiers.

## Test Execution Flow

```mermaid
flowchart LR
    Start["Start Test Phase"] --> Setup["Base Test Setup"]
    Setup --> Select["Select Tests By JUnit Tags"]
    Select --> LogFlow["Run Logs Checks"]
    Select --> NotificationFlow["Run Notification Checks"]
    LogFlow --> LogAssertions["Assert Query Results And Ordering"]
    NotificationFlow --> OrderedCases["Run Ordered Inbox And Settings Cases"]
    OrderedCases --> Cleanup["Restore Notification Settings"]
    LogAssertions --> Finish["Report Results"]
    Cleanup --> Finish
```

The logs cases are independently readable because they obtain existing data and derive their filters from returned values. The notification cases are more stateful: the ordered sequence reads settings, flips one group, verifies partial updates, restores the original settings, and performs final cleanup if the normal restore case does not run.

## Logs Test Coverage

### Filter Metadata

`testGetLogFilters` calls `LogsApi.getLogFilters()` and verifies that the response is present and exposes at least one value for each supported filter dimension:

- Tool types
- Event types
- Severities

This establishes that the UI or caller has usable filter metadata before testing filtered log queries.

### Log Listing

`testListLogs` calls `LogsApi.getLogs()` and requires at least one result. Every returned `LogEvent` must include:

- A tool event identifier
- Event type
- Tool type
- Timestamp
- Ingest day
- Summary

The assertions validate the minimum shape needed for a log list to be displayed and subsequently queried.

### Log Details

`testGetLogDetails` obtains the first event from the log list and passes it to `LogsApi.getLogDetails`. The returned `LogDetails` object must exist and preserve the event's tool event identifier, event type, and tool type. This checks consistency between list-level and detail-level representations.

### Text Search

`testSearchLogs` derives a search term from the first log summary using `LogGenerator.searchTerm`. It then calls `LogsApi.searchLogs` and requires a result whose summary contains the selected term. Deriving the term from live data avoids depending on a hard-coded event message.

### Severity Filtering

`testFilterLogs` obtains a severity from the server-provided filter metadata, builds the request with `LogGenerator.severityFilter`, and verifies that every returned event has the requested severity. This validates both filter construction and server-side application of the filter.

### Timestamp Ordering And Ranges

Two tests validate temporal query behavior:

1. `testSortLogsByTimestampAscending` requests ascending timestamps through `LogGenerator.timestampSort("ASC")` and asserts that the result is sorted from oldest to newest.
2. `testFilterLogsByTimestampRange` first obtains the ordered boundary timestamps, sends those values through `LogGenerator.timestampRangeFilter`, and asserts that every returned timestamp lies inclusively between the first and last boundaries.

Together, these cases verify that timestamp values are usable for both ordering and inclusive range selection.

## Notifications Test Coverage

### Inbox Listing And Counts

`testListAndCounts` requests a paginated notification connection and validates its page information and node fields. Each notification must contain a nonblank identifier, title, and creation timestamp, plus a schema-supported severity, category, and non-null read flag.

The test then compares three views of read state:

- Category-level unread counts from `NotificationApi.unreadCounts()`.
- The aggregate result of `NotificationApi.hasUnread()`.
- The contents of the unread and read notification pages.

The sum of category counts determines whether the aggregate unread flag should be true, and each specialized page must contain only notifications with its corresponding read state.

The test encodes the currently expected notification categories and severities in the class. Categories include `DASHBOARD`, `CUSTOMERS`, `DEVICES`, `SCRIPTS`, `MONITORING`, `SOFTWARE`, `LOGS`, `TICKETS`, `INSIGHTS`, `MINGO`, and `GENERIC`. Supported severities are `INFO`, `SUCCESS`, `WARNING`, and `DANGER`.

### Single-Notification Lifecycle

`testMarkReadAndDelete` is tagged `needs-notification` because it requires at least one notification in the caller's inbox. It first prefers an unread notification and falls back to any notification. If the inbox is empty, JUnit assumptions skip the case rather than treating the absence as an API failure.

For a selected notification, the test verifies that:

1. Marking it read succeeds.
2. The notification remains present and has `read = true`.
3. Its category unread count decreases only when it was previously unread.
4. Repeating the mark-read operation is idempotent.
5. Deleting it succeeds and removes it from subsequent lookups and listings.
6. Deleting it again returns false.

### Entity-Scoped Read Updates

`testMarkReadForTicket` obtains a ticket through `TicketApi`, converts its GraphQL Relay identifier to the raw entity identifier with `RelayIds.raw`, and calls `NotificationApi.markReadForEntity` for entity type `TICKET`.

The test accepts either a real ticket or a run-scoped non-existent identifier. It verifies that the operation reports a nonnegative number, never increases the total unread count, and does not reduce the count by more than the reported number. Repeating the operation must report zero because no unread notifications for that entity remain.

### Bulk Read And Delete Operations

`testBulkReadAndDelete` is destructive and runs after the earlier ordered cases. It verifies the complete bulk lifecycle:

1. `markAllRead` reports at least the number of unread notifications observed before the mutation.
2. All category unread counts become zero.
3. `hasUnread` becomes false and the unread page is empty.
4. Repeating `markAllRead` is a no-op.
5. `deleteAllRead` removes the read notifications.
6. The read page and general inbox become empty.
7. Repeating `deleteAllRead` is a no-op.

Because this case empties the caller's inbox, it is tagged `destructive` and is intentionally placed at the end of the notification sequence.

### Notification Settings

The settings cases use the following ordered state machine:

```mermaid
stateDiagram-v2
    [*] --> ReadOriginal
    ReadOriginal --> FlipGroup
    FlipGroup --> VerifyOmittedGroups
    VerifyOmittedGroups --> RestoreOriginal
    RestoreOriginal --> [*]
    ReadOriginal --> CleanupRestore: later case skipped or fails
    FlipGroup --> CleanupRestore: later case skipped or fails
    VerifyOmittedGroups --> CleanupRestore: later case skipped or fails
    CleanupRestore --> [*]
```

`testReadSettings` reads the settings and stores the original response. It requires a non-null master switch and exactly one resolved entry for every expected setting group. Each group must also have a nonblank server-rendered label and a non-null enabled state.

The expected groups are `TICKET_ASSIGNED`, `TICKET_CREATED`, `TICKET_STATUS_CHANGED`, `CUSTOMER_REPLIED`, `ADMIN_REPLIED`, `MINGO_MESSAGES`, `APPROVAL_TICKET`, `APPROVAL_MINGO`, and `INSIGHTS`.

`testFlipOneGroup` changes only `TICKET_CREATED`. It sends all group values back as `NotificationTypeSettingInput` objects, then verifies that:

- The master switch is unchanged.
- Only the selected group changes.
- Labels remain unchanged.
- A fresh read reflects the stored values.

`testEnabledAloneKeepsGroups` updates only the master `enabled` value by passing no type settings. It verifies that previously stored group overrides are preserved.

`testRestoreSettings` writes the original master switch and all original group values back, then re-reads the settings to confirm persistence. The `@AfterAll` cleanup method calls `attemptUpdateSettings` when the normal restore case did not complete, reducing the risk of leaving a shared tenant with modified notification preferences.

## Ordering, Tags, And Environment Assumptions

### JUnit Tags

The module uses tags to control suite selection:

- `saas` identifies tenant-facing tests.
- `feature` identifies functional behavior checks.
- `read` identifies read-oriented cases.
- `notifications` identifies the notification suite.
- `post-mingo` places notification tests after the Mingo phase in pipelines that define that phase.
- `needs-notification` marks the only single-notification case that requires inbox data.
- `destructive` identifies the bulk case that empties the inbox.

### Ordered Notification Cases

`NotificationsTest` uses `@TestMethodOrder(MethodOrderer.OrderAnnotation.class)`. The order is significant because:

- Case 5 captures `originalSettings`.
- Case 6 depends on `originalSettings` and records `flippedGroups`.
- Case 7 verifies that omitted group inputs preserve the case 6 state.
- Case 8 restores the state captured in case 5.

Assumptions guard dependent cases when an earlier setup case did not complete. This turns missing prerequisite state into a skipped test with an explanatory message rather than a misleading assertion failure.

### Shared-Tenant Considerations

The notification suite operates on the caller's inbox and may run against a shared environment. The product does not notify a user about that user's own actions, so the test cannot reliably create its own notification. The suite therefore works with notifications already present, skips the single-item lifecycle test when none exist, and restores settings after mutation. The bulk case deliberately consumes existing read and unread notifications.

## Component Relationships

```mermaid
classDiagram
    class LogsTest {
        +testGetLogFilters()
        +testListLogs()
        +testGetLogDetails()
        +testSearchLogs()
        +testFilterLogs()
        +testSortLogsByTimestampAscending()
        +testFilterLogsByTimestampRange()
    }
    class NotificationsTest {
        +testListAndCounts()
        +testMarkReadAndDelete()
        +testMarkReadForTicket()
        +testBulkReadAndDelete()
        +testReadSettings()
        +testFlipOneGroup()
        +testEnabledAloneKeepsGroups()
        +testRestoreSettings()
    }
    class LogsApi
    class NotificationApi
    class TicketApi
    class LogEvent
    class LogDetails
    class LogFilters
    class Notification
    class NotificationSettings
    class Ticket
    LogsTest --> LogsApi
    LogsTest --> LogEvent
    LogsTest --> LogDetails
    LogsTest --> LogFilters
    NotificationsTest --> NotificationApi
    NotificationsTest --> TicketApi
    NotificationsTest --> Notification
    NotificationsTest --> NotificationSettings
    NotificationsTest --> Ticket
```

## Failure Interpretation

A failure in `LogsTest` generally indicates one of the following:

- The log query returned no data in the test tenant.
- A response omitted a required list or detail field.
- Search, severity, sorting, or range arguments were not applied as expected.
- List and detail representations disagree on identifying fields.

A failure in `NotificationsTest` should be interpreted with test order and environment state in mind:

- Listing or count failures indicate an inbox schema or read-state consistency problem.
- The single-item case may skip when the inbox is empty; an assumption skip is expected in that condition.
- Entity-scoped failures may indicate a mismatch between Relay identifiers and raw ticket identifiers.
- Bulk failures can indicate incomplete mutation behavior or stale data remaining in the inbox.
- Settings failures may indicate missing schema groups, unresolved defaults, non-persistent updates, or cleanup not being reached after an earlier failure.

## Source And Ownership Boundary

The test classes are maintained in the OpenFrame OSS Library, not in this repository. This repository runs the `openframe-test` service that consumes them. The source files and pinned library revision are linked above so that implementation details can be reviewed against the exact upstream code used to define this module.
