# Notification Impl Repositories

## Overview

The Notification Impl Repositories module is the tenant-aware MongoDB persistence layer for notification data. It is supplied by the OpenFrame OSS Library through the `com.openframe.oss:openframe-data-mongo-sync` artifact, pinned by OpenFrame OSS Tenant at version `7.0.11`.

The module contains three custom repository implementations:

- `CustomNotificationRepositoryImpl` reads recipient notifications with filtering, cursor pagination, and read-status enrichment.
- `CustomNotificationReadStateRepositoryImpl` performs unordered, duplicate-tolerant bulk insertion of notification read states.
- `CustomNotificationSettingsRepositoryImpl` atomically creates or updates per-user notification settings.

All three implementations are enabled only when tenant isolation is enabled. They extend the shared `TenantAwareRepositorySupport`, so every operation executes through the tenant-aware MongoDB template supplied by `TenantAwareMongoTemplate`.

## Module Boundaries

The implementations are library code assembled into the tenant service rather than source files owned by this repository. Their verified source files are:

- [`CustomNotificationRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/notification/impl/CustomNotificationRepositoryImpl.java)
- [`CustomNotificationReadStateRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/notification/impl/CustomNotificationReadStateRepositoryImpl.java)
- [`CustomNotificationSettingsRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/notification/impl/CustomNotificationSettingsRepositoryImpl.java)

The module depends conceptually on the notification repository contracts and document types from the same MongoDB synchronization artifact. Those contracts define the repository methods, while these implementations provide the tenant-isolated query and write behavior.

## Architecture Overview

```mermaid
flowchart TD
    Application["OpenFrame application services"] --> Contracts["Notification repository contracts"]
    Contracts --> Implementations["Notification Impl Repositories"]
    Implementations --> Support["TenantAwareRepositorySupport"]
    Support --> Template["TenantAwareMongoTemplate"]
    Template --> Mongo["Tenant-isolated MongoDB"]
    Implementations --> Documents["Notification documents and read-state models"]
    Documents --> Mongo
```

The application-facing repository contracts are separated from persistence details. The implementations build MongoDB `Criteria`, `Query`, `Update`, and bulk-operation objects, while the tenant-aware infrastructure supplies the scoped persistence context.

## Conditional Activation and Tenant Isolation

Each implementation is annotated with `@ConditionalOnProperty` for `openframe.tenant-isolation.enabled=true`. When the property is absent or false, Spring does not register these custom implementations.

This condition is significant because the classes assume tenant-scoped persistence. The notification query explicitly starts from `tenantCriteria()`, and settings writes rely on the tenant-aware template to apply the tenant scope to the update filter. The module therefore should not be enabled independently of the tenant-isolation infrastructure.

## Notification Retrieval

`CustomNotificationRepositoryImpl.findPageForRecipient` retrieves notifications in two phases:

1. Query `NotificationReadState` records for the recipient.
2. Fetch the corresponding `Notification` documents and combine each notification with its read status.

The first query is the ordering and filtering authority. It selects only `notificationId` and `status`, orders by notification identifier, applies the requested limit, and preserves the database order in a `LinkedHashMap`. The second query loads notification documents by their MongoDB `ObjectId` values. The result is rebuilt using the original map order, ensuring that the notification payloads retain the order established by the read-state query.

```mermaid
sequenceDiagram
    participant Caller as "Application caller"
    participant Repo as "CustomNotificationRepositoryImpl"
    participant Mongo as "TenantAwareMongoTemplate"
    participant States as "NotificationReadState collection"
    participant Notifications as "Notification collection"

    Caller->>Repo: Request recipient page
    Repo->>Mongo: Query scoped read states with filters and cursor
    Mongo->>States: Find identifiers and statuses
    States-->>Mongo: Ordered read-state rows
    Mongo-->>Repo: Ordered identifiers and statuses
    Repo->>Mongo: Query notifications by ObjectId values
    Mongo->>Notifications: Find notification documents
    Notifications-->>Mongo: Notification documents
    Mongo-->>Repo: Notification documents
    Repo-->>Caller: NotificationPage with preserved order
```

### Recipient Scoping

The base recipient criteria contains:

- The tenant criteria supplied by `TenantAwareRepositorySupport`.
- `recipientId`.
- `recipientType`.

Additional filters are optional:

- A nullable read filter.
- Notification categories.
- Notification types.
- Notification severities.
- A title search string.
- An entity type and entity identifier pair.

The entity filter is intentionally applied only when both the entity type and entity identifier are present. A partial entity filter is ignored rather than allowing an incomplete constraint to return unrelated rows.

### Read-Status Semantics

The read filter maps to the following MongoDB predicates:

| Read filter | Included statuses |
| --- | --- |
| `null` | Every status except `DELETED` |
| `true` | `READ` and `ARCHIVED` |
| `false` | `UNREAD` only |

The default behavior excludes deleted notifications. This makes the unfiltered recipient view suitable for normal user-facing notification lists without requiring callers to add a deletion predicate.

### Search Semantics

The optional search term is matched against the notification `title` field using a case-insensitive regular expression. The value is wrapped with `Pattern.quote`, so user-provided text is treated as a literal search string rather than executable regular-expression syntax.

### Cursor Pagination

The cursor is expected to be a valid MongoDB `ObjectId` string. Invalid nonblank cursors raise `InvalidCursorException` before the query is executed.

The effective sort direction is derived from the requested direction and the `backward` flag:

- A forward request uses the requested direction, defaulting to descending.
- A backward request reverses the requested or default direction.
- Descending pagination selects identifiers less than the cursor.
- Ascending pagination selects identifiers greater than the cursor.

This produces keyset pagination without offset scans. The cursor predicate and sort order use `notificationId`, while the subsequent document lookup preserves the resulting identifier order in memory.

### Count Queries

`countForRecipient` reuses the same recipient, tenant, status, category, type, severity, search, and entity criteria as page retrieval. It counts `NotificationReadState` documents rather than notification documents, which keeps the count aligned with recipient visibility and read-state eligibility.

## Bulk Read-State Insertion

`CustomNotificationReadStateRepositoryImpl.bulkInsertUnordered` writes a list of `NotificationReadState` documents with MongoDB unordered bulk insertion.

Its behavior is deliberately idempotent-friendly:

- Null and empty lists return immediately.
- Inserts are issued in `UNORDERED` mode, allowing MongoDB to process independent rows without preserving input order.
- A `BulkOperationException` is swallowed only when every reported error has MongoDB duplicate-key code `11000`.
- Any non-duplicate-key error is rethrown.
- Duplicate-key handling is logged at debug level with the number of suppressed errors.

```mermaid
flowchart TD
    Start["Bulk insert requested"] --> Empty{{"Rows empty or null?"}}
    Empty -->|"yes"| Return["Return without database work"]
    Empty -->|"no"| Insert["Execute unordered bulk insert"]
    Insert --> Success["Insert succeeds"]
    Insert --> Failure["BulkOperationException"]
    Failure --> Duplicate{{"All errors are duplicate-key errors?"}}
    Duplicate -->|"yes"| Ignore["Log at debug level and continue"]
    Duplicate -->|"no"| Throw["Rethrow exception"]
```

This strategy supports repeated delivery or concurrent creation attempts where an already-existing read-state row is an expected outcome. It does not hide validation, connectivity, or other write failures.

## Notification Settings Upsert

`CustomNotificationSettingsRepositoryImpl.saveSettings` stores settings by user identifier using an atomic MongoDB upsert. The tenant-aware query scopes the operation, while the unique tenant-and-user index provides the logical uniqueness boundary.

The update always sets:

- `enabled` to the supplied boolean.
- `updatedAt` to the current instant.
- `createdAt` only when MongoDB inserts a new document.

The muted-group field has special compatibility semantics:

- A non-null `mutedGroups` value replaces the stored set.
- A null value means the field was not sent, so the existing set is preserved.

If two writers race to insert the same tenant-and-user settings row, one may receive `DuplicateKeyException`. The implementation handles that expected race by retrying with `updateFirst`, allowing the existing row to settle to the requested values.

```mermaid
flowchart TD
    Save["Save settings for user"] --> Upsert["Tenant-scoped upsert"]
    Upsert --> Inserted["New row created or existing row updated"]
    Upsert --> Race["DuplicateKeyException from insert race"]
    Race --> Update["Update existing row"]
    Update --> Settled["Settings settled"]
    Inserted --> Settled
```

## Persistence Invariants

The implementations enforce several invariants at the repository boundary:

1. Notification reads and counts are tenant-scoped.
2. Deleted read-state rows are hidden by default.
3. Page results retain the order selected by the read-state query.
4. Invalid cursors fail explicitly rather than silently changing pagination behavior.
5. Bulk duplicate-key failures are tolerated only when every error is a duplicate-key error.
6. Settings updates preserve `mutedGroups` when the caller omits that value.
7. Settings writes use an upsert and recover from a concurrent insert race.
8. All custom implementations are inactive unless tenant isolation is enabled.

## Operational Considerations

### Indexing

Efficient operation depends on indexes that support tenant, recipient, status, notification identifier, and the settings uniqueness boundary. In particular, cursor pagination benefits from an index that supports the tenant and recipient predicates together with the ordered notification identifier. The settings upsert relies on a unique tenant-and-user constraint to make concurrent creation deterministic.

### Failure Visibility

Only expected idempotency conflicts are suppressed. Duplicate read-state keys are logged at debug level, while settings insert races are handled by a corrective update. Other MongoDB failures propagate to the caller and remain observable to the surrounding service.

### Configuration

The activation switch is:

```yaml
openframe:
  tenant-isolation:
    enabled: true
```

The exact runtime configuration composition is owned by the consuming OpenFrame services. This module requires the consuming application to provide a tenant-aware MongoDB template and the notification document mappings.

## Dependency and Delivery Context

OpenFrame OSS Tenant consumes `com.openframe.oss:openframe-data-mongo-sync:7.0.11` from OpenFrame OSS Library. The tenant repository publishes service artifacts, including the API, client, management, stream, gateway, and authorization-server images. This module is library functionality assembled into those services where notification persistence is required; it is not delivered as a separate container.

The repository graph currently records no downstream repository consumers for OpenFrame OSS Tenant. The graph has partial coverage, so that absence is not evidence that no external consumer exists.

## Component Reference

| Component | Responsibility | Persistence behavior |
| --- | --- | --- |
| `CustomNotificationRepositoryImpl` | Reads recipient notifications and counts eligible rows | Two-phase read from read states and notifications, with filters and keyset pagination |
| `CustomNotificationReadStateRepositoryImpl` | Inserts recipient read-state rows | Unordered bulk insert with duplicate-key-only suppression |
| `CustomNotificationSettingsRepositoryImpl` | Saves per-user notification preferences | Tenant-scoped upsert with insert-race recovery |

## Extension Guidance

Changes to these implementations should preserve the repository contracts and tenant scope. When adding a filter, apply it consistently to both page and count criteria. When changing pagination, keep cursor validation, sort direction, and the comparison operator aligned. When changing settings fields, preserve the distinction between an omitted muted-group value and an explicitly supplied empty set. When changing bulk-write error handling, continue to distinguish expected duplicate-key conflicts from all other MongoDB failures.
