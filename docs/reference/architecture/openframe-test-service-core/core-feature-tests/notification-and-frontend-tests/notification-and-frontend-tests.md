# Notification And Frontend Tests

## Overview

The Notification And Frontend Tests module is a focused end-to-end coverage group in the `openframe-test-service-core` artifact. It validates two complementary parts of the tenant experience:

- Notification inbox behavior exposed through the GraphQL API, including listing, unread counts, read state, deletion, entity-scoped updates, bulk cleanup, and notification preferences.
- Frontend support contracts used during application sessions, including feature-flag reads and dashboard activity event publication.

The module is executed by this repository's `openframe-test` service, while the test classes are supplied by the OpenFrame OSS Library at version `7.0.11`. The source classes are [NotificationsTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/NotificationsTest.java) and [FrontendSupportTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/FrontendSupportTest.java).

## Module Boundaries

The module contains two ordered JUnit 5 test classes:

| Component | Responsibility | Primary integration surface |
| --- | --- | --- |
| `NotificationsTest` | Verifies the notification inbox, unread aggregates, notification mutations, and persisted notification settings. | GraphQL notification and ticket APIs |
| `FrontendSupportTest` | Verifies frontend feature-flag query semantics and tenant event validation and acceptance. | Feature-flag and tenant-event APIs |

Both classes extend `BaseTest`, use AssertJ assertions, and carry the `saas` tag. `NotificationsTest` is also tagged `post-mingo` and `notifications`; `FrontendSupportTest` is tagged `frontend-support`. Feature, read, negative, destructive, and data-dependency tags are applied at individual test-method level.

## Architecture Overview

The module checks read and write contracts at the API boundary rather than testing implementation classes directly. The test runner invokes the service-hosted test suite, which uses API clients and DTOs from the test artifact to communicate with tenant services and their backing event infrastructure.

```mermaid
flowchart LR
    Runner["OpenFrame Test Runner"] --> NotificationSuite["NotificationsTest"]
    Runner --> FrontendSuite["FrontendSupportTest"]
    NotificationSuite --> NotificationApi["Notification API Client"]
    NotificationSuite --> TicketApi["Ticket API Client"]
    FrontendSuite --> FeatureFlagApi["Feature Flag API Client"]
    FrontendSuite --> TenantEventApi["Tenant Event API Client"]
    NotificationApi --> GraphQL["GraphQL Tenant API"]
    TicketApi --> GraphQL
    FeatureFlagApi --> GraphQL
    TenantEventApi --> EventEndpoint["Tenant Event Endpoint"]
    EventEndpoint --> Kafka["Kafka Event Delivery"]
```

The tests depend on tenant state. Notification tests inspect the signed-in user's inbox and settings, while frontend tests inspect the tenant's configured feature flags and submit a dashboard activity event. The API clients, DTOs, generators, and test base are supplied by `com.openframe.oss:openframe-test-service-core`.

## Notifications Test

### Purpose

`NotificationsTest` validates the caller's notification inbox over GraphQL. It intentionally tests both populated and empty-inbox behavior. The product does not create a notification for a user's own actions, so the test cannot reliably manufacture its own notification. The single test that requires an existing notification uses an assumption and self-skips when no suitable inbox item exists.

The class uses these schema-level invariants:

- Categories: `DASHBOARD`, `CUSTOMERS`, `DEVICES`, `SCRIPTS`, `MONITORING`, `SOFTWARE`, `LOGS`, `TICKETS`, `INSIGHTS`, `MINGO`, and `GENERIC`.
- Severities: `INFO`, `SUCCESS`, `WARNING`, and `DANGER`.
- Notification setting groups: `TICKET_ASSIGNED`, `TICKET_CREATED`, `TICKET_STATUS_CHANGED`, `CUSTOMER_REPLIED`, `ADMIN_REPLIED`, `MINGO_MESSAGES`, `APPROVAL_TICKET`, `APPROVAL_MINGO`, and `INSIGHTS`.
- Page size: 50 for collection assertions.

### Ordered Test Flow

The `@Order` annotations make the class a stateful scenario rather than a collection of independent tests.

```mermaid
flowchart TD
    Start["Start Notifications Test"] --> List["List notifications and unread counts"]
    List --> Item{{"Notification exists?"}}
    Item -->|"yes"| ItemOps["Mark one read and delete it"]
    Item -->|"no"| Skip["Skip item-dependent case"]
    ItemOps --> Ticket["Mark a ticket's notifications read"]
    Skip --> Ticket
    Ticket --> Bulk["Mark all read and delete read items"]
    Bulk --> ReadSettings["Read notification settings"]
    ReadSettings --> Flip["Flip TICKET_CREATED"]
    Flip --> Preserve["Update master switch only"]
    Preserve --> Restore["Restore original settings"]
    Restore --> End["End"]
```

### Inbox Listing and Counts

`testListAndCounts` verifies the shape and consistency of notification collections:

1. Lists a page of notifications and requires page metadata.
2. Checks that every notification has an identifier, title, severity, category, read state, and creation timestamp.
3. Reads unread counts by category and rejects negative counts.
4. Sums category counts and compares the result with `hasUnread`.
5. Confirms that the unread connection contains only unread items and has the expected bounded size.
6. Confirms that the read connection contains only read items.

This provides a cross-check between item-level filtering and aggregate unread state.

### Single-Item Lifecycle

`testMarkReadAndDelete` selects an unread notification first, falling back to any notification. If the inbox is empty, `assumeTrue` aborts the case without treating the absence of test data as a product failure.

For a selected notification, the test verifies that:

- Marking it read returns `true`.
- The item remains present and is read afterward.
- Its category unread count decreases only when it was originally unread.
- Repeating the read mutation is idempotent.
- Deleting it returns `true` and removes it from lookup and listing results.
- Repeating deletion returns `false`.

### Entity-Scoped and Bulk Operations

`testMarkReadForTicket` obtains one ticket using `TicketGenerator` and passes the ticket's raw identifier to `markReadForEntity`. The conversion through `RelayIds.raw` is significant because the AI-agent GraphQL identifier is globally encoded after the Relay migration, while notification records refer to the ticket's raw ID. When no ticket exists, the test uses a run-specific impossible identifier so the mutation can still be checked safely.

The test requires that marking cannot increase the total unread count and that the observed decrease does not exceed the mutation's reported number. A second invocation must report zero because the ticket's notifications are already read.

`testBulkReadAndDelete` then exercises destructive inbox operations:

- `markAllRead` reports at least the number of unread notifications observed before the mutation.
- All category counts become zero, `hasUnread` becomes false, and the unread page is empty.
- A second `markAllRead` is a no-op.
- `deleteAllRead` removes at least the previously observed read page.
- The read page and general inbox become empty.
- A second `deleteAllRead` is a no-op.

Because this case empties the test user's inbox, it is tagged `destructive` and is intended to run in the suite's controlled post-`mingo` phase.

### Notification Settings

The final four ordered cases verify settings persistence and restoration:

1. `testReadSettings` requires a non-null settings object, a resolved master switch, exactly one entry for every known setting group, a nonblank server-rendered label, and a non-null enabled state.
2. `testFlipOneGroup` inverts only `TICKET_CREATED`, submits all group values, and confirms that the master switch and labels remain unchanged.
3. `testEnabledAloneKeepsGroups` sends the master switch without `typeSettings` and verifies that stored per-group overrides remain intact.
4. `testRestoreSettings` writes the original master switch and all original group values back, then rereads them.

`@AfterAll` provides a recovery path. If the ordered restore case did not run, `attemptUpdateSettings` attempts to restore the original settings without masking the preceding failure. This protects shared tenant state when an earlier assumption or assertion interrupts the scenario.

## Frontend Support Test

### Purpose

`FrontendSupportTest` covers the two calls the frontend shell makes during a session: reading frontend feature flags and publishing a dashboard activity event. It also verifies validation behavior for malformed or unsupported tenant events.

The test uses `billings` as a known flag, creates a run-specific unknown flag name, and sends the UI's dashboard activity subtype `skip_onboarding_main_dashboard` with the singular repeat mode `SINGULAR`.

### Feature-Flag Contract

The first three ordered cases establish query semantics:

- A null names argument returns every known flag exactly once, with nonblank names and non-null enabled values. The known `billings` flag must be present.
- An empty names list has the same meaning as no filter and returns the same name-to-value map.
- An explicit list preserves request order. The known flag returns its configured value, while an unknown flag is returned with `false` and does not become part of the tenant's known-flag set.

The later cases use `assumeTrue` to require that the initial unfiltered read completed, preserving a clear failure dependency when the setup case cannot establish `allFlags`.

### Tenant Event Contract

The event cases validate both negative and positive paths:

| Scenario | Request characteristics | Expected result |
| --- | --- | --- |
| Unsupported event | `DEVICE_REGISTERED` event type | HTTP 400 |
| Blank subtype | `DASHBOARD_ACTIVITY` with whitespace-only subtype | HTTP 400 |
| Missing repeat mode | Valid event type and subtype, no repeat mode | HTTP 400 |
| Dashboard activity | `DASHBOARD_ACTIVITY`, UI subtype, `SINGULAR` | HTTP 202 with an empty body |

The accepted event is handed to Kafka asynchronously, so the test checks the HTTP acknowledgement rather than waiting for downstream processing. The singular repeat mode mirrors the frontend request and allows repeated runs to collapse to one event per user.

## Data, Ordering, and Environment Considerations

### Stateful Ordering

Both classes use `MethodOrderer.OrderAnnotation`. This is required because later tests consume state established by earlier cases:

- Notification settings are read before they are changed and restored.
- Frontend flag values are captured before filtered queries are compared.
- Notification bulk operations intentionally change the inbox and must run after read and item-level checks.

Running individual methods outside their ordered class context can cause assumptions to skip or can remove the state needed by later cases.

### Tenant State

`NotificationsTest` is tagged `post-mingo` because the normal pipeline expects Mingo activity to create notifications before the inbox mutation cases run. A feature-branch pipeline without that phase may encounter an empty shared inbox; the notification-dependent case is designed to self-skip, while empty-inbox read and bulk semantics remain meaningful.

The settings tests mutate shared user preferences temporarily. The explicit restore case and `@AfterAll` fallback reduce state leakage, but the suite should still run with the intended tenant isolation and test-user configuration.

### Run-Specific Data

`RunId` is used to avoid collisions when constructing unknown feature-flag names and impossible ticket identifiers. This prevents a test run from accidentally matching an object created by another run.

## Failure Interpretation

- A missing notification is an expected data condition for the item-dependent case, not evidence that listing or bulk operations are broken.
- A failure in the first notification case can invalidate later settings assumptions because the ordered scenario did not establish its baseline.
- A failure in `testReadAllFlags` makes later feature-flag cases skip rather than compare against an incomplete baseline.
- A 400 response for invalid tenant events is expected and confirms server-side validation.
- A 202 response with no body for dashboard activity confirms asynchronous acceptance, not completion of Kafka processing.
- A mismatch between unread counts and filtered pages indicates an API consistency problem across aggregate and item-level notification views.

## Component Traceability

| Core component | Source artifact | Verified source |
| --- | --- | --- |
| `NotificationsTest::NotificationsTest` | `com.openframe.oss:openframe-test-service-core:7.0.11` | [NotificationsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/NotificationsTest.java) |
| `FrontendSupportTest::FrontendSupportTest` | `com.openframe.oss:openframe-test-service-core:7.0.11` | [FrontendSupportTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/FrontendSupportTest.java) |

## Summary

The Notification And Frontend Tests module protects the tenant-facing contracts that are easiest for regressions to break across API, persistence, and event-delivery changes. Notifications are validated as a coherent state machine from listing through mutation and preference restoration. Frontend support is validated as a compatibility contract for feature-flag selection and dashboard activity publishing, including the server's negative validation responses. Together, the two classes provide focused coverage of inbox behavior and the frontend shell's session-level dependencies.
