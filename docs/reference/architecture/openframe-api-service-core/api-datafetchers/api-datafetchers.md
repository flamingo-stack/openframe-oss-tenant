# Api Datafetchers

## Overview

The Api Datafetchers module is the GraphQL boundary for tenant-facing API operations in OpenFrame. It is implemented by the `openframe-api-service-core` artifact from the OpenFrame OSS Library and runs in this repository's `openframe-api` service.

The module contains seventeen Spring for GraphQL DGS components. They expose queries, mutations, and field resolvers for devices, organizations, users, invitations, notifications, assignments, knowledge-base content, logs, time tracking, package search, tags, integrated tools, node lookup, and user presence.

The datafetchers deliberately remain thin orchestration components. They validate GraphQL input, decode Relay global IDs, translate GraphQL DTOs into service-layer criteria, invoke domain services, map results into GraphQL connection or payload types, and use DataLoader for related objects. Business rules and persistence are delegated to services from the same library and to shared OpenFrame data, security, audit, and GraphQL infrastructure.

## Module Location And Ownership

| Item | Value |
| --- | --- |
| Package | `com.openframe.api.datafetcher` |
| Primary artifact | `com.openframe.oss:openframe-api-service-core` |
| Pinned upstream version | `7.0.11` |
| Runtime service | `openframe-api` |
| GraphQL framework | Netflix DGS with Spring Boot |
| Source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) |
| Source revision shown by component headers | `7a569d782b661df3a80986fb78063b66ec1c244b` |

The source files are supplied by the OpenFrame OSS Library rather than being defined in this tenant repository. For implementation details, use the source links in the component inventory below.

## Architecture Overview

The module sits between the GraphQL schema and the application services. Queries and mutations enter through DGS annotations, are normalized at the boundary, and then flow into service, data, and infrastructure layers.

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Api["OpenFrame API"]
    Api --> Fetchers["Api Datafetchers"]
    Fetchers --> Validation["Validation and ID Decoding"]
    Fetchers --> Services["Domain Services"]
    Fetchers --> Loaders["DataLoaders"]
    Fetchers --> Audit["Audit Services"]
    Services --> Data["MongoDB, Redis, Pinot, and External APIs"]
    Loaders --> Data
    Audit --> Data
```

### Boundary Responsibilities

1. **Expose GraphQL operations.** `@DgsQuery`, `@DgsMutation`, and `@DgsData` methods register root fields and nested field resolvers.
2. **Validate input.** `@Valid`, `@NotBlank`, `@NotNull`, and `@Size` enforce basic contract rules before service calls.
3. **Normalize identifiers.** Relay IDs are decoded to raw domain IDs before services are called and encoded again when responses expose IDs.
4. **Build query criteria.** GraphQL filters, sorting, cursor arguments, and date ranges are mapped to service-layer objects.
5. **Shape results.** Service results are converted to GraphQL connections, edges, payloads, and view types.
6. **Resolve relationships efficiently.** DataLoader-backed field resolvers batch related organizations, users, machines, tickets, tags, attachments, tools, and installed agents.
7. **Protect and record sensitive operations.** Spring method security, current-principal checks, and audit runners protect notification, wipe, credentials, log, and time-entry operations.

## Component Inventory

All components below are in the OpenFrame OSS Library's `openframe-api-service-core` source tree.

| Component | Responsibility | Source |
| --- | --- | --- |
| `AssignmentDataFetcher` | Assignment counts, assignment lists, assign and unassign mutations, ticket status fields, and assignment target resolution | [AssignmentDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/AssignmentDataFetcher.java) |
| `DeviceDataFetcher` | Device filtering, device connections, device lookup, nickname updates, and machine-related fields | [DeviceDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/DeviceDataFetcher.java) |
| `DeviceLogDataFetcher` | Conditional device log search backed by Loki | [DeviceLogDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/DeviceLogDataFetcher.java) |
| `DeviceWipeDataFetcher` | Authenticated Windows device wipe mutation | [DeviceWipeDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/DeviceWipeDataFetcher.java) |
| `InvitationDataFetcher` | Invitation listing, filters, invite, revoke, and resend operations | [InvitationDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/InvitationDataFetcher.java) |
| `KnowledgeBaseDataFetcher` | Knowledge-base trees, articles, folders, tags, publishing, archival, and attachments | [KnowledgeBaseDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/KnowledgeBaseDataFetcher.java) |
| `LogDataFetcher` | Audit log filters, paginated events, and audited event-detail lookup | [LogDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/LogDataFetcher.java) |
| `NodeDataFetcher` | Relay node and batch-node lookup, including optimized user loading | [NodeDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/NodeDataFetcher.java) |
| `NotificationDataFetcher` | Notification listing, unread counts, read-state mutations, and deletion | [NotificationDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/NotificationDataFetcher.java) |
| `NotificationSettingsDataFetcher` | Read and update notification preferences with audit changes | [NotificationSettingsDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/NotificationSettingsDataFetcher.java) |
| `OrganizationDataFetcher` | Organization connections, direct lookup, and canonical last-activity field | [OrganizationDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/OrganizationDataFetcher.java) |
| `PackageSearchDataFetcher` | Package-manager search and package detail lookup | [PackageSearchDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/PackageSearchDataFetcher.java) |
| `PresenceDataFetcher` | Records the authenticated human user's presence | [PresenceDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/PresenceDataFetcher.java) |
| `TagDataFetcher` | Device and script tag listing, suggestions, and tag mutations | [TagDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/TagDataFetcher.java) |
| `TimeEntryDataFetcher` | Timers, time-entry queries and mutations, relationships, and audit events | [TimeEntryDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/TimeEntryDataFetcher.java) |
| `ToolsDataFetcher` | Integrated-tool filtering and audited credential field resolution | [ToolsDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/ToolsDataFetcher.java) |
| `UserDataFetcher` | User listing, filters, profile changes, account deletion, and ownership transfer | [UserDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/UserDataFetcher.java) |

## Functional Areas

### Devices And Device Operations

`DeviceDataFetcher` is the largest device-facing boundary. It provides:

- `deviceFilters`, using the GraphQL selection set to request only the selected filter facets. If the selection set is unavailable, all facets are requested for backward-compatible behavior.
- `devices`, a counted Relay-style connection with filters, search, sorting, and forward or backward cursor pagination.
- `deviceById`, which decodes a global `MACHINE` ID.
- `device`, which accepts a raw machine ID for compatibility.
- `updateDeviceNickname`, which delegates nickname changes to `DeviceService`.
- Machine fields for tags, tag assignments, tool connections, enrollment, installed agents, organization, connectivity, client age, package managers, software-management support, unsupported tools, directory sources, directory links, directory user IDs, and unread notification count.

Nested machine fields use DataLoader where the relationship is backed by another lookup. Organization results are filtered to active organizations, and notification counts are keyed by the current recipient and device entity.

`DeviceLogDataFetcher` is enabled only when `openframe.loki.enabled` is `true`. It accepts a deprecated single `machineId` argument and a plural `machineIds` argument. A missing single ID with no list preserves the tenant-wide query behavior; a blank single ID is rejected. `DeviceWipeDataFetcher` requires a human principal and passes the authenticated user ID to `DeviceWipeService` so the operation records who requested the wipe.

### Assignments And Related Targets

`AssignmentDataFetcher` supports assignments for tickets, knowledge-base items, and insights. It decodes assignable item IDs using an allowlist of node types, then decodes target IDs according to the target type. Queries expose assignment counts and paginated assigned items. Mutations assign, remove one assignment, or remove all assignments of a target type.

The component also resolves ticket status fields and assignment targets. Ticket status definitions are loaded asynchronously, while assignment targets select the appropriate DataLoader for organizations, machines, tickets, or knowledge-base items. This keeps nested assignment responses batched and avoids direct repository access in the resolver.

### Organizations And Users

`OrganizationDataFetcher` maps organization filters and sort input into service criteria, returns counted cursor connections, and supports both Relay global IDs and raw organization IDs. The `lastActivityAt` field consistently uses `updatedAt`, falling back to `createdAt`, matching the documented filtering and sorting semantics.

`UserDataFetcher` limits search input to 200 characters, decodes excluded user global IDs before querying, and exposes user filters. Update, delete, and ownership-transfer mutations decode `USER` IDs. Deleting the current user's own account follows a distinct service path, while deleting another user uses the administrative path. Ownership transfer records the authenticated human user as the requester.

### Invitations And Presence

`InvitationDataFetcher` provides counted invitation connections, invitation filters, bulk invitation creation, revocation, and resend. Search is limited to 200 characters. Revocation and resend decode `INVITATION` IDs and return encoded IDs or invitation edges in their payloads.

`PresenceDataFetcher` converts the authenticated principal into a human user ID and marks that user present through `UserPresenceService`.

### Knowledge Base And Attachments

`KnowledgeBaseDataFetcher` covers the complete knowledge-base workflow:

- Query articles and folders with filters, search, and cursor pagination.
- Retrieve one item by global ID.
- Load tags globally, within a folder subtree, or for assigned articles.
- Build folder and article picker trees.
- Search archived articles by decoded tag IDs.
- Create and rename folders.
- Create, update, publish, unpublish, move, archive, and unarchive articles.
- Delete folders with an explicit child-handling strategy.
- Add and remove tags using decoded knowledge-base and tag IDs.
- Generate attachment download URLs.
- Create and delete temporary attachment uploads.
- Link temporary attachments to articles.
- Create and delete permanent article attachments.

The component obtains the current user from the authenticated JWT for authoring and attachment operations. Mutations that can return user-facing validation failures use a small success/error wrapper: expected `IllegalArgumentException` and `IllegalStateException` values become payload errors instead of escaping as unstructured failures. Parent, tag, attachment, and author fields use DataLoader.

### Notifications And Settings

`NotificationDataFetcher` is restricted to `ADMIN` and `AGENT` authorities. It resolves the current recipient, translates GraphQL filters into a service filter, and requests the filtered count only when the GraphQL selection includes `filteredCount`. It exposes unread state and category counts, plus mutations to mark one entity, one notification, or all notifications as read and to delete one or all read notifications.

Notification IDs are validated for non-blank input and decoded as `NOTIFICATION` Relay IDs. `NotificationSettingsDataFetcher` reads and updates settings for the authenticated human user. Updates are wrapped in `AuditedMethodRunner`; the audit captures enabled-state changes and the set of muted notification groups.

### Logs And Auditability

`LogDataFetcher` is conditional on `openframe.tool-events.store`. It exposes log filters, cursor-paginated log events, and detail lookup. The list operation records an audit event only for the configured initial, non-device-specific view, while detail lookup creates an `AuditCall` with tool, event, and ingest-day context and enriches the audit with organization and device IDs when available.

A missing detail record is converted to a GraphQL `null` result after logging at debug level. This is intentional: a stale or deleted event should not fail an entire GraphQL response.

### Time Tracking

`TimeEntryDataFetcher` supports the current timer, individual entry lookup, personal and employee-wide entry connections, employee statistics, and timer lifecycle mutations: start, pause, resume, stop, and cancel. It also creates, updates, unlinks, and deletes time entries.

Input IDs for users, tickets, organizations, and time entries are decoded at the GraphQL boundary. A typed empty Relay ID is treated as a clear sentinel for optional ticket and organization links. Time-entry mutations use audit calls for create, update, ticket unlink, and delete operations. Nested user, ticket, and organization fields are DataLoader-backed, while the computed state is derived from `endedAt` and `pausedAt`.

### Packages, Tags, And Tools

`PackageSearchDataFetcher` delegates package search and package details to `PackageSearchService`, preserving package-manager and package-type distinctions while using counted cursor connections for search results.

`TagDataFetcher` serves tenant-wide device tags, tag-key and tag-value autocomplete, entity-type filtering, and script tags. Tag mutations validate required values, convert the entity type to `TagEntityType`, decode tag IDs, and delegate persistence to tag services.

`ToolsDataFetcher` lists integrated tools with filter, search, and sort criteria. Its credentials field is deliberately selection-aware: it determines which credential parts were requested, returns the selected data, and emits an audit event only when sensitive credential fields were actually sent.

## Relay IDs And Pagination

The module uses Relay global IDs at the GraphQL boundary. Raw domain IDs should not be passed to operations that require a typed global ID. Common node types include `MACHINE`, `ORGANIZATION`, `USER`, `INVITATION`, `KNOWLEDGE_BASE_ITEM`, `TAG`, `NOTIFICATION`, `TIME_ENTRY`, and assignment-specific item and target types.

The usual query flow is:

```mermaid
sequenceDiagram
    participant Client as "GraphQL Client"
    participant Fetcher as "Datafetcher"
    participant Mapper as "GraphQL Mapper"
    participant Service as "Domain Service"
    participant Store as "Data Store"
    Client->>Fetcher: Query with filter and cursor arguments
    Fetcher->>Fetcher: Validate input and decode Relay IDs
    Fetcher->>Mapper: Convert GraphQL input to service criteria
    Mapper-->>Fetcher: Filter, sort, and pagination criteria
    Fetcher->>Service: Execute query
    Service->>Store: Read matching records
    Store-->>Service: Records and page information
    Service-->>Fetcher: Query result
    Fetcher->>Mapper: Build edges, cursors, and counts
    Mapper-->>Fetcher: GraphQL connection
    Fetcher-->>Client: Typed GraphQL response
```

Counted connections generally contain edges, page information, and `filteredCount`. Cursor criteria are built from `first`, `after`, `last`, and `before`. Mappers centralize conversion so the datafetchers do not duplicate cursor or edge formatting.

## DataLoader And Selection-Set Optimization

Nested resolvers use DataLoader for relationships that would otherwise cause one query per parent row. Examples include machine tags, tools, installed agents, organizations, assignment targets, ticket statuses, knowledge-base parents and attachments, users, tickets, and time-entry organizations.

Two components also inspect the GraphQL selection set to avoid unnecessary work:

- `DeviceDataFetcher` requests only selected device filter facets. Each facet can require a separate Pinot round trip.
- `NotificationDataFetcher` asks the notification service to compute `filteredCount` only when that field is selected.

These optimizations preserve response semantics while reducing database and analytics-store work for narrow queries.

## Security And Audit Controls

Security is applied at several layers:

- `@PreAuthorize` restricts notification queries and mutations to `ADMIN` or `AGENT` authorities.
- `@AuthenticationPrincipal` supplies the authenticated principal to device wipe, presence, notification settings, node lookup, and user mutations.
- `CurrentPrincipalSupport.requireHumanUserId` prevents agent or non-human principals from performing human-user operations.
- Relay ID decoding enforces node-type correctness before service calls.
- Audit annotations and `AuditedMethodRunner` capture log views, credential disclosure, notification settings changes, and time-entry changes.
- Sensitive tool credentials are emitted only for selected fields and are audited only when at least one credential part is sent.

Datafetchers do not replace service-layer authorization. They establish the GraphQL boundary checks and pass the authenticated identity or audit context into services that enforce domain-level rules.

## Error And Compatibility Behavior

The module intentionally distinguishes invalid input, missing resources, and expected business failures:

- Bean validation rejects blank, oversized, or structurally invalid GraphQL arguments.
- Relay decoding rejects IDs of the wrong node type.
- Lookup methods commonly return `null` for missing records so one absent object does not fail a larger response.
- Node batch lookup preserves list positions and returns `null` for an unresolvable individual node.
- Knowledge-base upload and delete mutations convert expected argument or state failures into payload errors.
- Device log queries preserve the legacy single-device argument while supporting plural device IDs.
- Time-entry clear sentinels preserve client compatibility when a relationship is intentionally removed.

## Runtime Dependencies

The datafetchers depend on these categories of components from the OpenFrame OSS Library and its pinned artifacts:

| Dependency category | Examples used by this module |
| --- | --- |
| GraphQL contracts | DGS annotations, GraphQL data-fetching environments, connection and edge DTOs |
| Domain services | Device, assignment, organization, user, invitation, knowledge-base, notification, log, time-entry, package, tag, and tool services |
| Data access | Mongo-backed domain documents, Pinot-backed device facets and log queries, Redis-backed notification read state, and external package or attachment providers |
| Identity and security | Relay ID codec, authenticated principals, Spring method security, JWT context |
| Performance infrastructure | DataLoader registrations and selection-set inspection |
| Auditing | `AuditCall`, `Audited`, `AuditedMethodRunner`, and audit target helpers |
| Mapping | GraphQL mappers for devices, logs, knowledge base, notifications, organizations, tools, users, assignments, and time entries |

The tenant repository consumes the `openframe-api-service-core` library at version `7.0.11`, along with the related OpenFrame OSS Library artifacts recorded for the service. The datafetcher source links above are the authoritative implementation references for this module.

## Request Flow Summary

```mermaid
flowchart TD
    Start["GraphQL Operation"] --> Boundary["DGS Datafetcher Boundary"]
    Boundary --> Valid["Validate Arguments"]
    Valid --> Decode["Decode Typed Relay IDs"]
    Decode --> Criteria["Build Service Criteria"]
    Criteria --> Auth["Apply Principal and Authority Checks"]
    Auth --> Execute["Invoke Domain Service"]
    Execute --> Related["Resolve Related Fields with DataLoader"]
    Execute --> AuditCheck{{"Audited Operation?"}}
    AuditCheck -->|"Yes"| Audit["Record Audit Context"]
    AuditCheck -->|"No"| Shape["Map GraphQL Result"]
    Audit --> Shape
    Related --> Shape
    Shape --> End["GraphQL Response"]
```

## Maintenance Guidance

When changing this module:

1. Preserve the distinction between Relay IDs and raw service IDs.
2. Use the existing GraphQL mapper and connection types instead of formatting edges locally unless the component already owns a special format.
3. Keep nested relationship lookups DataLoader-backed to avoid N+1 queries.
4. Update audit behavior when adding or exposing sensitive fields.
5. Keep selection-set optimizations aligned with the fields that trigger expensive service calls.
6. Preserve compatibility paths explicitly documented in the source, especially device log arguments and time-entry clear sentinels.
7. Keep service, authorization, and persistence logic outside the datafetcher layer.
