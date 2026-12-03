# Notification Repositories

## Overview

The Notification Repositories module is the tenant-aware MongoDB persistence layer for notification data. It is supplied by the `com.openframe.oss:openframe-data-mongo-sync` library and is consumed by the OpenFrame services that read notification feeds, persist notification read state, and manage per-user notification preferences.

The module contains four documented components:

- `CategoryCount`, a projection record for a notification category and its aggregate count.
- `CustomNotificationRepositoryImpl`, which filters, counts, pages, and reassembles recipient notifications with read status.
- `CustomNotificationReadStateRepositoryImpl`, which bulk-inserts recipient read-state rows while tolerating duplicate-key races.
- `CustomNotificationSettingsRepositoryImpl`, which atomically upserts user notification preferences.

All three repository implementations are enabled only when `openframe.tenant-isolation.enabled=true`. They extend the library's tenant-aware repository support and use a `TenantAwareMongoTemplate`, so notification queries and writes are scoped to the active tenant.

## Module Position

The module belongs to the MongoDB synchronous data layer of the OpenFrame OSS Library. Its implementation classes are not application controllers or message consumers; they provide persistence operations behind repository contracts in the notification repository package.

```mermaid
flowchart LR
    Service["OpenFrame Service"] --> Contract["Notification Repository Contract"]
    Contract --> Read["Notification Read Repository"]
    Contract --> State["Read State Repository"]
    Contract --> Settings["Settings Repository"]
    Read --> Mongo["TenantAwareMongoTemplate"]
    State --> Mongo
    Settings --> Mongo
    Mongo --> Database["Tenant-scoped MongoDB"]
    Projection["CategoryCount Projection"] -.-> Read
```

## Responsibilities

### Notification Retrieval

`CustomNotificationRepositoryImpl` retrieves a recipient's notification feed in two stages:

1. It queries `NotificationReadState` rows using recipient identity, recipient type, tenant scope, status, category, type, severity, entity, title search, and cursor criteria.
2. It converts the selected notification identifiers to MongoDB `ObjectId` values, loads the corresponding `Notification` documents, and reconstructs the result in the same order as the read-state query.

The returned rows are represented as `NotificationWithStatus` values, preserving both notification content and the recipient-specific `ReadStatus`.

### Read-State Ingestion

`CustomNotificationReadStateRepositoryImpl` accepts a list of `NotificationReadState` rows and inserts them using unordered MongoDB bulk operations. Empty or null input is a no-op. If MongoDB reports only duplicate-key errors with code `11000`, the implementation treats them as expected idempotency conflicts and logs them at debug level. Any other bulk failure is rethrown.

### Notification Preferences

`CustomNotificationSettingsRepositoryImpl` stores a user's enabled flag and optional muted notification groups. It uses an upsert keyed by the user identifier, sets `updatedAt` on every write, and sets `createdAt` only when a document is inserted. A null muted-group set means that the caller did not send that field, so an existing muted-group value is preserved.

If two writers race to insert the same settings document and the unique index produces a `DuplicateKeyException`, the implementation follows up with an update so the requested values are eventually applied.

### Category Aggregation

`CategoryCount` maps MongoDB's `_id` aggregation field to a `NotificationCategory` and carries the aggregate `count`. It is a small result projection intended for category-level notification statistics rather than document persistence.

## Notification Retrieval Flow

```mermaid
sequenceDiagram
    participant Caller as "Notification Service"
    participant Repo as "CustomNotificationRepositoryImpl"
    participant State as "NotificationReadState Collection"
    participant Notes as "Notification Collection"

    Caller->>Repo: Request recipient page and filters
    Repo->>State: Query tenant, recipient, filters, cursor, and sort
    State-->>Repo: Ordered notification IDs and read statuses
    Repo->>Notes: Load notifications by ObjectId
    Notes-->>Repo: Notification documents
    Repo->>Repo: Restore read-state order
    Repo-->>Caller: NotificationPage with NotificationWithStatus rows
```

## Query Semantics

### Recipient Scope

Every notification-feed query starts with tenant criteria and matches both `recipientId` and `recipientType`. This prevents a user or other recipient classification from receiving rows belonging to another recipient type or tenant.

### Read Status

The `read` filter has three behaviors:

| Filter value | Effective criteria |
| --- | --- |
| `null` | Excludes `DELETED` rows |
| `true` | Includes `READ` and `ARCHIVED` rows |
| `false` | Includes only `UNREAD` rows |

### Optional Filters

Empty category, type, and severity collections do not add criteria. A non-empty collection is translated into a MongoDB `in` condition. Title search is case-insensitive and uses a quoted regular expression, which treats user-provided search text as literal text rather than as a regular-expression expression.

Entity filtering is applied only when both an entity type and a non-blank entity identifier are supplied. Supplying only one half intentionally leaves the entity filter unapplied instead of broadening the query to every row for that type.

### Cursor Pagination

The repository sorts by `notificationId`. A missing sort direction defaults to descending. Forward pagination uses the requested direction; backward pagination reverses it. For descending pages, the cursor selects identifiers less than the cursor. For ascending pages, it selects identifiers greater than the cursor.

A non-blank cursor must be a valid MongoDB `ObjectId` string. Invalid cursors raise `InvalidCursorException` before the database query is executed.

The first query projects only `notificationId` and `status`, limiting the amount of read-state data transferred. The second query loads notification documents and uses a map plus the ordered identifier list to preserve the first query's ordering, because an `$in` query does not itself guarantee that order.

## Write Semantics

### Unordered Read-State Bulk Insert

The read-state repository uses unordered bulk insertion so independent rows can be processed without stopping at the first failure. Duplicate-key errors are expected when an event is replayed or when concurrent writers create the same state. They are swallowed only when every reported bulk error is a duplicate-key error. Mixed or unrelated errors remain visible to callers.

### Settings Upsert

The settings repository updates `enabled`, `updatedAt`, and, when supplied, `mutedGroups`. `createdAt` is protected with `setOnInsert`, making repeated updates preserve the original creation timestamp. The duplicate-key recovery path handles a lost insert race without retrying the entire operation.

## Tenant Isolation and Activation

Each implementation is annotated with `@ConditionalOnProperty` for `openframe.tenant-isolation.enabled=true`. When the property is disabled or absent, these custom implementations are not registered by Spring Boot. When enabled, the repositories inherit tenant criteria and MongoDB access behavior from `TenantAwareRepositorySupport` and `TenantAwareMongoTemplate`.

This activation condition is important operationally: enabling the application-level notification features without enabling the tenant-isolation property does not activate these custom implementations.

## Error and Edge-Case Behavior

- Null or empty read-state bulk input returns without issuing a MongoDB operation.
- Duplicate read-state inserts are idempotent when all bulk errors are duplicate-key errors.
- A non-duplicate bulk error is propagated.
- An invalid pagination cursor raises `InvalidCursorException`.
- Invalid notification identifier strings in read-state rows are skipped during the notification-document lookup.
- If a read-state row points to a notification that no longer exists, that row is omitted from the assembled result.
- A null `mutedGroups` argument preserves the stored muted-group set.
- A settings insert race is resolved with a follow-up update after `DuplicateKeyException`.

## Component Reference

| Component | Role | Persistence operation |
| --- | --- | --- |
| `CategoryCount` | Aggregation result projection | Represents category and count values |
| `CustomNotificationRepositoryImpl` | Recipient feed query implementation | Filtered count and cursor-based page retrieval |
| `CustomNotificationReadStateRepositoryImpl` | Read-state ingestion implementation | Unordered bulk insert with duplicate tolerance |
| `CustomNotificationSettingsRepositoryImpl` | Preference persistence implementation | Tenant-scoped user settings upsert |

## Source Files

The implementation is provided by the OpenFrame OSS Library. The following links are the verified source files for this module:

- [`CategoryCount`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/notification/CategoryCount.java)
- [`CustomNotificationReadStateRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/notification/impl/CustomNotificationReadStateRepositoryImpl.java)
- [`CustomNotificationRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/notification/impl/CustomNotificationRepositoryImpl.java)
- [`CustomNotificationSettingsRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/notification/impl/CustomNotificationSettingsRepositoryImpl.java)

## Operational Considerations

For reliable notification behavior, deployments should verify that tenant isolation is enabled, notification and read-state collections have the uniqueness constraints expected by the repository contracts, and pagination callers retain the last notification identifier as the next cursor. Consumers should also treat a page as an ordered result returned by the repository rather than relying on MongoDB's ordering for the document lookup stage.
