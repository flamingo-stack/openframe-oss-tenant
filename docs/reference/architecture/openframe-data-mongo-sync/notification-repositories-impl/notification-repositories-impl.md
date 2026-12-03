# Notification Repositories Impl

## Purpose

The Notification Repositories Impl module provides tenant-aware MongoDB implementations for notification persistence operations. It is supplied by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and consumed by this repository at version `7.0.11`.

The module implements three repository responsibilities:

- Persist notification read-state rows in unordered bulk operations.
- Query notifications for a recipient with filtering, cursor pagination, sorting, and read-status enrichment.
- Save per-user notification settings with an atomic upsert and duplicate-key race recovery.

All three implementations extend the shared `TenantAwareRepositorySupport` base and use `TenantAwareMongoTemplate`. They are conditionally enabled only when tenant isolation is enabled.

## Source And Ownership

The implementation source is maintained in the OpenFrame OSS Library rather than this repository:

- [Custom Notification Read-State Repository Implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/notification/impl/CustomNotificationReadStateRepositoryImpl.java)
- [Custom Notification Repository Implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/notification/impl/CustomNotificationRepositoryImpl.java)
- [Custom Notification Settings Repository Implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/notification/impl/CustomNotificationSettingsRepositoryImpl.java)

The implementation depends on repository contracts and notification documents supplied by the same artifact. The module tree also identifies `CategoryCount` as the notification repository's aggregation result model, but that record is not directly used by the three implementation classes documented here.

## Architecture Overview

The module is a persistence adapter between notification-facing services and MongoDB. The tenant-aware template supplies both database operations and the current tenant scope. Repository implementations add notification-specific query and write semantics on top of that shared boundary.

```mermaid
flowchart LR
    Service["Notification Service"] --> Contracts["Notification Repository Contracts"]
    Contracts --> ReadState["Custom Notification Read-State Repository"]
    Contracts --> Notifications["Custom Notification Repository"]
    Contracts --> Settings["Custom Notification Settings Repository"]
    ReadState --> Support["Tenant-Aware Repository Support"]
    Notifications --> Support
    Settings --> Support
    Support --> Template["Tenant-Aware Mongo Template"]
    Template --> Mongo["MongoDB Tenant Collections"]
    Notifications --> State["Notification Read-State Documents"]
    Notifications --> Document["Notification Documents"]
    ReadState --> State
    Settings --> SettingsDoc["Notification Settings Documents"]
```

## Tenant Isolation And Activation

Each implementation is annotated with a Spring conditional property:

- Property: `openframe.tenant-isolation.enabled`
- Required value: `true`

When the property does not resolve to `true`, these custom implementations are not registered. This prevents tenant-specific repository behavior from being activated in an incompatible deployment mode.

The implementations inherit two important capabilities from `TenantAwareRepositorySupport`:

- `tenantCriteria()` obtains the current tenant restriction from `TenantAwareMongoTemplate`.
- `tenantId()` exposes the current pod tenant identifier for composite-key or explicit-filter use.

The notification query implementation explicitly starts recipient criteria with `tenantCriteria()`. The settings implementation relies on the tenant-aware template's scoped operation when it performs its upsert. This distinction is important because update-based writes do not receive entity-write callbacks in the same way as regular entity persistence; the settings implementation therefore depends on the scoped filter to carry the tenant constraint.

## Component Responsibilities

### Custom Notification Read-State Repository Implementation

`CustomNotificationReadStateRepositoryImpl` implements unordered insertion of `NotificationReadState` rows.

Behavior:

1. Returns immediately when the input list is `null` or empty.
2. Uses MongoDB unordered bulk mode so independent rows can be inserted without stopping at the first failure.
3. Executes the insert against the `NotificationReadState` document type.
4. Suppresses the bulk exception only when every reported error has MongoDB error code `11000`, the duplicate-key code.
5. Rethrows the original exception when the bulk operation contains any non-duplicate-key failure.

This makes repeated delivery or replay of an already-recorded read state idempotent while retaining visibility of validation, connectivity, serialization, and other database failures. Duplicate-key details are logged at debug level with the number of swallowed errors.

### Custom Notification Repository Implementation

`CustomNotificationRepositoryImpl` reads notification data through read-state rows and then joins the selected identifiers to notification documents in application code.

Its public operations are:

- `findPageForRecipient(...)`: returns a page of notifications enriched with each recipient's `ReadStatus`.
- `countForRecipient(...)`: counts matching read-state rows for the recipient and filter.

The implementation keeps read-state filtering and notification retrieval separate. This lets recipient-specific state determine eligibility and ordering while the notification collection supplies the full notification payload.

### Custom Notification Settings Repository Implementation

`CustomNotificationSettingsRepositoryImpl` saves a user's notification preferences:

- Whether notifications are enabled.
- Which notification groups are muted.
- Creation and update timestamps.

It uses an upsert keyed by `userId` within the current tenant scope. If two writers race to insert the same tenant/user record and one loses on the unique index, the implementation catches `DuplicateKeyException` and follows with `updateFirst`. The second operation settles the requested values on the row that now exists.

A `null` muted-group set means that the caller did not send a muted-group value. In that case, the update deliberately leaves the stored muted groups unchanged. A non-null set replaces the stored value.

## Notification Query Flow

The recipient query is a two-phase read. The first phase selects read-state rows and the second phase loads notification documents by identifier.

```mermaid
sequenceDiagram
    participant Caller as "Notification Caller"
    participant Repo as "Custom Notification Repository"
    participant Mongo as "Tenant-Aware Mongo Template"
    participant State as "Notification Read-State Collection"
    participant Docs as "Notification Collection"

    Caller->>Repo: findPageForRecipient with filters and cursor
    Repo->>Repo: Build tenant and recipient criteria
    Repo->>Repo: Apply status, category, type, severity, search, and entity filters
    Repo->>Mongo: Query read states with projection and limit
    Mongo->>State: Find matching state rows
    State-->>Mongo: Ordered notification IDs and statuses
    Mongo-->>Repo: Read-state rows
    Repo->>Repo: Validate IDs and preserve ordered mapping
    Repo->>Mongo: Find notification documents by ObjectId set
    Mongo->>Docs: Load matching notifications
    Docs-->>Mongo: Notification documents
    Mongo-->>Repo: Notification documents
    Repo->>Repo: Reconstruct read-state order and enrich status
    Repo-->>Caller: Notification page
```

### Recipient And Tenant Criteria

Every recipient query begins with:

- The current tenant criteria.
- The supplied recipient identifier.
- The supplied recipient type.

Additional filters are appended only when present:

- `read`: `READ` and `ARCHIVED` when true, `UNREAD` when false, or every non-`DELETED` state when omitted.
- `categories`: an inclusion match against notification categories.
- `types`: an inclusion match against notification type strings.
- `severities`: an inclusion match against notification severities.
- `search`: a case-insensitive, quoted regular expression against the notification title.
- `entityType` and `entityId`: an exact pair match. The entity filter is ignored unless both values are supplied, preventing a type-only query from returning every row for that entity type.

The default status behavior excludes deleted read-state rows. This means an omitted read filter does not mean “all statuses.”

### Cursor Pagination And Direction

The implementation sorts read-state rows by `notificationId` and limits the result to the requested page size. The effective sort direction is calculated as follows:

- A null requested direction defaults to descending.
- A forward request uses the requested direction.
- A backward request reverses the requested direction.

When a cursor is supplied, it must be a valid MongoDB `ObjectId` string. Invalid cursors cause `InvalidCursorException`. For descending traversal, the query selects identifiers less than the cursor; for ascending traversal, it selects identifiers greater than the cursor.

The cursor is applied to the notification identifier stored in the read-state row. This gives the page query a stable, index-friendly boundary aligned with its sort key.

### Preserving Result Order

MongoDB's second query uses an `in` condition over notification object identifiers and does not rely on the database to return the same order as the first query. The implementation therefore:

1. Converts valid string identifiers to `ObjectId` values.
2. Loads matching `Notification` documents.
3. Indexes fetched documents by their string identifier.
4. Iterates over the original ordered identifier-to-status map.
5. Creates `NotificationWithStatus` values in the original page order.

Malformed notification identifiers are skipped during conversion. Missing notification documents are also skipped during reconstruction. This avoids returning a status-only row when the corresponding notification document cannot be loaded.

## Notification Settings Write Flow

```mermaid
flowchart TD
    Start["Save user notification settings"] --> Scope["Build tenant-scoped user query"]
    Scope --> Update["Set enabled and updatedAt"]
    Update --> Muted{"Muted groups supplied?"}
    Muted -->|"Yes"| SetMuted["Set mutedGroups"]
    Muted -->|"No"| Preserve["Preserve stored mutedGroups"]
    SetMuted --> Upsert["Atomic upsert"]
    Preserve --> Upsert
    Upsert --> Success["Write succeeds"]
    Upsert --> Duplicate{"Duplicate-key race?"}
    Duplicate -->|"Yes"| Retry["Run updateFirst"]
    Duplicate -->|"No"| Failure["Propagate database failure"]
    Retry --> Success
```

The upsert sets `createdAt` only on insertion and always refreshes `updatedAt`. The operation updates `enabled` on every call. Muted groups are updated only when the argument is non-null, preserving compatibility with legacy callers that send a master enabled flag without preference details.

## Data And MongoDB Semantics

### Read-State Persistence

Read-state bulk insertion is intentionally unordered. The method treats duplicate keys as an expected replay condition, but only when all bulk errors are duplicates. Mixed failures are not hidden.

### Read-State Querying

The query projects only `notificationId` and `status` in its first phase. This reduces the amount of read-state data transferred before the notification documents are loaded. The second phase returns full notification documents and combines them with the projected status.

### Settings Uniqueness

The settings implementation assumes a unique index for the tenant/user identity represented by the scoped query and `userId`. The duplicate-key recovery path is specifically designed for concurrent first writes and is not a general retry mechanism for arbitrary write failures.

### Aggregation Result Model

The neighboring notification repository area defines `CategoryCount`, a record containing a `NotificationCategory` and a count. It is suitable for category-count aggregation results, but it is not referenced by the three implementation classes in this module. Consumers should not infer that category aggregation is performed by `CustomNotificationRepositoryImpl` solely from the presence of that model.

## Error Handling And Operational Behavior

| Operation | Expected condition | Behavior |
|---|---|---|
| Bulk read-state insert | Null or empty rows | Return without database access |
| Bulk read-state insert | All errors are duplicate-key errors | Swallow exception and log at debug level |
| Bulk read-state insert | Any non-duplicate-key error | Rethrow `BulkOperationException` |
| Recipient page query | Blank cursor | Start from the beginning of the selected direction |
| Recipient page query | Invalid cursor | Throw `InvalidCursorException` |
| Recipient page query | No matching read states | Return an empty page |
| Recipient page query | Invalid or missing notification document | Omit that notification from the reconstructed page |
| Settings save | Duplicate-key insert race | Execute `updateFirst` to settle the row |
| Settings save | Other database failure | Propagate the failure |

The implementations log settings writes and duplicate-key bulk suppression at debug level. They do not log notification contents, which limits accidental exposure of user-visible notification data in normal diagnostic logs.

## Configuration And Integration Notes

To activate these implementations, the host application must enable tenant isolation with the exact property value `true`. The host also needs the tenant-aware Mongo configuration supplied by the OpenFrame OSS Library, including a resolvable current tenant and the relevant notification document mappings.

The repository implementations are library code assembled into OpenFrame services. The service layer is responsible for deciding when to create notifications, when to record read state, how to interpret settings, and how to expose the resulting data through APIs or other interfaces. This module is responsible for persistence mechanics, tenant scoping, filtering, pagination, ordering, and write conflict handling.

## Extension And Maintenance Guidance

When changing this module, preserve the following invariants:

- Do not bypass `tenantCriteria()` for recipient reads.
- Keep tenant scoping in the settings upsert query; update-based writes cannot be assumed to receive entity-stamping callbacks.
- Preserve the distinction between a null muted-group argument and an explicitly supplied empty set.
- Do not swallow bulk exceptions unless every error is a duplicate-key error.
- Keep cursor comparison direction aligned with the effective sort direction.
- Preserve the ordered reconstruction after the second notification query.
- Keep malformed cursor input distinguishable from an empty result.
- Treat missing notification documents as absent results rather than fabricating notification payloads.

Useful verification scenarios include repeated read-state insertion, mixed bulk failures, forward and backward pagination, null and explicit-empty muted groups, concurrent first-time settings writes, tenant cross-contamination checks, and notification rows whose referenced documents have been removed.

## Dependency Summary

The module is part of the `openframe-data-mongo-sync` library artifact from the OpenFrame OSS Library, pinned by this repository to version `7.0.11`. Its immediate architectural dependencies are:

- `TenantAwareMongoTemplate` for tenant-scoped MongoDB access.
- `TenantAwareRepositorySupport` for shared tenant criteria and repository utilities.
- Notification document types such as `Notification`, `NotificationReadState`, and `NotificationSettings`.
- Notification repository contracts and DTO-like result types such as `NotificationPage` and `NotificationWithStatus`.
- Spring Data MongoDB query, update, bulk-operation, sorting, and exception APIs.
- OpenFrame's `InvalidCursorException` for invalid pagination boundaries.

The implementation does not publish a standalone application endpoint. It contributes persistence behavior to the services that include the OpenFrame OSS Library artifact.
