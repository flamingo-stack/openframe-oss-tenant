# Api Datafetchers

## Overview

The Api Datafetchers module is the GraphQL boundary for the OpenFrame API service. It is implemented in the pinned `com.openframe.oss:openframe-api-service-core` library and runs in this repository's `openframe/services/openframe-api` service. The library version consumed by OpenFrame OSS Tenant is `7.0.11`.

The module contains DGS components that translate GraphQL queries, mutations, and field selections into service calls. It validates inputs, converts Relay global IDs to domain IDs, applies cursor pagination and sorting, delegates authorization-sensitive work to the service layer, and maps domain results back into GraphQL connection and payload types.

The implementation source is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher).

## Architectural Role

Api Datafetchers sits between the GraphQL schema and application services. It does not own persistence. Instead, it coordinates mappers, services, Relay ID codecs, DataLoaders, security principals, and audit facilities supplied by neighboring OpenFrame modules.

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Gateway["GraphQL DGS Runtime"]
    Gateway --> Fetchers["Api Datafetchers"]
    Fetchers --> Validation["Validation and Relay ID Conversion"]
    Fetchers --> Mappers["GraphQL Mappers"]
    Fetchers --> Services["Domain Services"]
    Fetchers --> Loaders["DataLoaders"]
    Services --> Data["Repositories and Data Services"]
    Loaders --> Data
    Fetchers --> Audit["Authorization and Audit"]
```

### Request Lifecycle

Most collection queries follow the same sequence:

1. DGS binds GraphQL arguments to a fetcher method.
2. Jakarta Validation and explicit guards reject malformed input.
3. Relay global IDs are decoded to typed raw identifiers where required.
4. Filter, sort, and connection arguments are converted into service-layer criteria.
5. A domain service performs the query or mutation.
6. A mapper creates GraphQL DTOs, edges, page information, or mutation payloads.
7. Nested fields are resolved through DataLoaders when batching is beneficial.

```mermaid
sequenceDiagram
    participant Client as "GraphQL Client"
    participant DGS as "DGS Runtime"
    participant Fetcher as "Api Datafetcher"
    participant Service as "Domain Service"
    participant Loader as "DataLoader"

    Client->>DGS: Query or mutation
    DGS->>Fetcher: Bind arguments and invoke method
    Fetcher->>Fetcher: Validate and decode identifiers
    Fetcher->>Service: Execute domain operation
    Service-->>Fetcher: Domain result
    Fetcher->>Loader: Resolve selected nested fields
    Loader-->>Fetcher: Batched related objects
    Fetcher-->>DGS: GraphQL result
    DGS-->>Client: Response
```

## Component Inventory

| Fetcher | GraphQL responsibility | Primary collaborators |
| --- | --- | --- |
| `AssignmentDataFetcher` | Assignment counts, assignment listing, assignment mutations, and assignment target resolution | `AssignmentService`, assignment mapper, Relay codec, organization, machine, ticket, and knowledge-base DataLoaders |
| `DeviceDataFetcher` | Device search, filters, lookup, nickname updates, and device field resolution | `DeviceService`, `DeviceFilterService`, `TagService`, vulnerability and package-manager services, DataLoaders |
| `DeviceLogDataFetcher` | Loki-backed device log search | `DeviceLogService`, device-log mapper |
| `DeviceWipeDataFetcher` | Windows device wipe mutation | `DeviceWipeService`, authenticated human principal |
| `InvitationDataFetcher` | Invitation search, filters, invitation creation, revocation, and resend | `InvitationService`, user mapper, Relay codec |
| `KnowledgeBaseDataFetcher` | Knowledge-base trees, article and folder lifecycle, tags, and attachments | Knowledge-base services, mapper, Relay codec, attachment and user DataLoaders |
| `LogDataFetcher` | Audit-log filters, paginated event search, and event details | `LogService`, `LogDetailsService`, audit mapper, audited method runner |
| `NodeDataFetcher` | Relay node and batch-node lookup | `RelayNodeFinder`, `UserService`, Relay codec |
| `NotificationDataFetcher` | Notification listing, unread counts, read state, and deletion | `NotificationService`, read-state service, recipient resolver, Relay codec |
| `NotificationSettingsDataFetcher` | Current-user notification settings and audited updates | `NotificationSettingsService`, audited method runner |
| `OrganizationDataFetcher` | Organization search and lookup, plus last-activity field resolution | organization services, organization mapper, Relay codec |
| `PackageSearchDataFetcher` | Package-manager search and package details | `PackageSearchService` |
| `PresenceDataFetcher` | Current-user presence recording | `UserPresenceService`, authenticated human principal |
| `TagDataFetcher` | Device and script tag discovery, suggestions, and tag mutations | `TagService`, `ScriptTagService`, Relay codec |
| `TimeEntryDataFetcher` | Timers, time-entry search, statistics, CRUD, and related fields | `TimeEntryService`, Relay codec, audit runner, user, ticket, and organization DataLoaders |
| `ToolsDataFetcher` | Integrated-tool search, filters, and credential field resolution | `ToolService`, tool mapper, audited method runner |
| `UserDataFetcher` | User search, filters, profile updates, deletion, and ownership transfer | `UserService`, user mapper, Relay codec, authenticated human principal |

## Query and Mutation Surface

The following names are the Java method-level GraphQL operations exposed by this module. Exact GraphQL argument nullability and return wrappers are defined by the service schema; the table summarizes behavior visible in the fetcher implementations.

### Assignments and Devices

- `assignedItemCounts` returns assignment counts by target type for a ticket, knowledge-base item, or insight.
- `assignedItems` lists assignments with search, sort, and forward or backward cursor pagination.
- `assignItem`, `unassignItem`, and `unassignAllByType` manage typed assignments.
- `deviceFilters` calculates only the requested filter facets when the GraphQL selection set is available.
- `devices` returns a counted, cursor-paginated device connection.
- `deviceById` resolves a Relay machine ID, while `device` resolves a raw machine ID.
- `updateDeviceNickname` changes a machine nickname.
- Device fields resolve tags, tag assignments, tool connections, enrollment, installed agents, active organization, connectivity, client age, package-manager capabilities, unsupported tools, directory information, and unread notification count.
- `deviceLogs` searches logs for one or more machines and organizations when the Loki feature is enabled.
- `wipeWindowsDevice` invokes a confirmed Windows wipe on behalf of the authenticated human user.

### Invitations and Users

- `invitations` and `invitationFilters` provide bounded-search invitation administration.
- `inviteUsers` creates invitations and returns both successful invitation edges and user errors.
- `revokeInvitation` and `resendInvitation` decode invitation Relay IDs before changing invitation state.
- `users` and `userFilters` support role, status, exclusion, search, and cursor pagination.
- `updateUser`, `deleteUser`, and `transferOwnership` mutate user accounts. Deleting the current user uses the dedicated own-account path.

### Knowledge Base and Tags

- `knowledgeBaseItems`, `knowledgeBaseItem`, `knowledgeBaseFolderTree`, and `knowledgeBaseArticleTree` expose searchable and picker-oriented knowledge-base views.
- `knowledgeBaseTags` supports all tags, subtree tags, and tags of assigned articles.
- `archivedArticles` searches archived content by decoded tag IDs.
- Folder and article mutations cover creation, rename, update, publish, unpublish, move, archive, unarchive, and deletion.
- Tag mutations attach or detach tags from knowledge-base items.
- Attachment operations generate upload or download URLs, link temporary attachments, and delete temporary or permanent attachments.
- `tags`, `tagValueOptions`, `tagKeySuggestions`, `tagValueSuggestions`, `tagsByEntityType`, and `scriptsTags` provide tag discovery.
- `createTag`, `updateTag`, and `deleteTag` manage tags.

### Logs, Notifications, and Settings

- `logFilters`, `logs`, and `logDetails` expose audit or tool-event data when the configured log store is enabled.
- Audit-log reads are annotated and executed through the audit runner. Missing log details are returned as `null` after the not-found condition is handled.
- `notifications` lists notifications for the current recipient and requests filtered counts only when the selection set asks for them.
- `hasUnreadNotifications` and `unreadCountsByCategory` expose read-state summaries.
- Notification mutations mark one entity, one notification, or all notifications as read, and delete one or all read notifications.
- `notificationSettings` reads current-user settings; `updateNotificationSettings` persists settings and records changes.
- `recordPresence` marks the authenticated human user as present.

### Organizations, Packages, Time, Tools, and Nodes

- `organizations`, `organization`, and `organizationByOrganizationId` provide organization search and lookup.
- The `Organization.lastActivityAt` field uses `updatedAt`, falling back to `createdAt`.
- `searchPackages` and `packageDetails` delegate package-manager lookup to the package-search service.
- `node` resolves one Relay node with the schema and principal; `nodes` resolves a batch and optimizes user lookup before resolving other types.
- `currentTimer`, `timeEntry`, `myTimeEntries`, `employeeTimeEntries`, and `employeeTimeStats` expose time tracking.
- Timer mutations cover start, pause, resume, stop, and cancellation. Time-entry mutations cover create, update, ticket unlink, and delete.
- Time-entry fields calculate state and load user, ticket, and organization relations.
- `integratedTools` and `toolFilters` expose integrated-tool search. The `IntegratedTool.credentials` field audits which credential fields were actually selected before returning them.

## Cross-Cutting Design

### Relay IDs and Type Safety

The fetchers consistently use `RelayIdCodec` for public IDs. Decoding is type-specific, such as `MACHINE`, `USER`, `ORGANIZATION`, `TAG`, `TIME_ENTRY`, or `KNOWLEDGE_BASE_ITEM`. Assignment IDs additionally use `AssignmentNodeTypes` to distinguish assignable items from assignment targets. This keeps GraphQL identifiers opaque while preventing a valid ID for one node type from being accepted as another type.

Time-entry updates support a typed empty Relay ID as a clear sentinel for optional ticket and organization links. Assignment targets and notification IDs reject blank values before decoding.

### Cursor Pagination and Mapping

Connection fetchers accept `first` and `after` for forward pagination and `last` and `before` for backward pagination. They construct `ConnectionArgs`, convert them to `CursorPaginationCriteria`, and return generic counted connections or connections with edges. Mappers preserve page information and convert domain objects into GraphQL-facing edge types.

Search limits are explicitly bounded for invitations and users at 200 characters. Other input validation is provided through `@Valid`, `@NotBlank`, `@NotNull`, `@Size`, and `@Validated`.

### Selection-Set Optimization

Several fetchers inspect the requested GraphQL fields to avoid unnecessary work:

- `DeviceDataFetcher` calculates only requested device filter facets. A missing selection set falls back to all facets.
- `NotificationDataFetcher` asks the notification service to compute `filteredCount` only when that field is selected.
- `ToolsDataFetcher` audits and returns only selected credential fields.
- `NodeDataFetcher` batches user retrieval for `nodes` and preserves result order.

These optimizations are important because facets, counts, credential reads, and user lookups can each trigger additional backend work.

### DataLoader-Based Relationships

Nested fields use DataLoaders to reduce repeated queries across a GraphQL result:

- Machines load tags, tag assignments, tool connections, installed agents, organizations, and unread notification counts.
- Assignments load organization, machine, ticket, or knowledge-base targets based on target type.
- Knowledge-base items load parents, tags, attachments, and authors.
- Time entries load users, tickets, and organizations.
- Tickets load status definitions through a dedicated loader.

A DataLoader result is generally returned as `CompletableFuture`, allowing DGS to batch requests during field resolution.

### Security and Auditing

Authentication-sensitive operations obtain the current principal through Spring Security. Human-user-only operations call `CurrentPrincipalSupport.requireHumanUserId`, preventing agent or non-human identities from performing actions such as presence recording, device wipe, and notification-settings updates.

Notification queries and mutations require `ADMIN` or `AGENT` authority. Audit-related behavior includes:

- Audit annotations on log listing and time-entry ticket unlinking.
- Explicit `AuditCall` objects for log detail reads, notification settings, time-entry mutations, and tool credential reads.
- Selection-aware credential auditing that records the fields actually exposed.
- Before-and-after notification settings comparison.
- Conditional audit persistence for destructive or sensitive operations.

## Conditional Availability

Two fetchers are intentionally conditional:

- `DeviceLogDataFetcher` is active only when `openframe.loki.enabled` is `true`.
- `LogDataFetcher` is active when `openframe.tool-events.store` is configured as enabled.

This allows the GraphQL schema integration to remain aligned with deployed data capabilities rather than attempting unavailable log queries.

## Dependency Relationships

```mermaid
flowchart TD
    Root["Api Datafetchers"] --> Domain["Domain Services"]
    Root --> GraphQL["DGS and GraphQL DTOs"]
    Root --> Identity["Relay ID Codec"]
    Root --> Batch["DataLoaders"]
    Root --> Security["Spring Security Principals"]
    Root --> Auditing["Audit Runner"]
    Domain --> Mongo["Mongo Data Services"]
    Domain --> External["External APIs and Package Managers"]
    Batch --> Mongo
    GraphQL --> Connections["Cursor Connections"]
```

At runtime, these dependencies are supplied by the OpenFrame OSS Library artifacts consumed by this repository, including the API service core, API library, core data services, Mongo services, security modules, and notification and audit support. The tenant repository packages the service and deploys it as the `openframe-api` image; the fetcher source itself remains in the upstream library linked above.

## Operational Considerations

- Use Relay global IDs at the GraphQL boundary and decode them only inside the fetcher or mapper boundary.
- Preserve cursor arguments when adding collection operations so clients can use the same connection conventions across resources.
- Prefer DataLoaders for nested relations that can appear on multiple list elements.
- Keep sensitive fields selection-aware and audit their exposure.
- Preserve conditional properties for optional Loki and tool-event integrations.
- Keep service calls responsible for domain rules, authorization decisions that require domain context, persistence, and external integration behavior.
- Treat `null` results deliberately: missing nodes, missing optional relations, and not-found log details are distinct from transport failures.

## Source Components

The module's 17 core components are implemented by the following upstream files:

- [AssignmentDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/AssignmentDataFetcher.java)
- [DeviceDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/DeviceDataFetcher.java)
- [DeviceLogDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/DeviceLogDataFetcher.java)
- [DeviceWipeDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/DeviceWipeDataFetcher.java)
- [InvitationDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/InvitationDataFetcher.java)
- [KnowledgeBaseDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/KnowledgeBaseDataFetcher.java)
- [LogDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/LogDataFetcher.java)
- [NodeDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/NodeDataFetcher.java)
- [NotificationDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/NotificationDataFetcher.java)
- [NotificationSettingsDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/NotificationSettingsDataFetcher.java)
- [OrganizationDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/OrganizationDataFetcher.java)
- [PackageSearchDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/PackageSearchDataFetcher.java)
- [PresenceDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/PresenceDataFetcher.java)
- [TagDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/TagDataFetcher.java)
- [TimeEntryDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/TimeEntryDataFetcher.java)
- [ToolsDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/ToolsDataFetcher.java)
- [UserDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/UserDataFetcher.java)
