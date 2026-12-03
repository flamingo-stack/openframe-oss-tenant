# Api Datafetchers

## Overview

The Api Datafetchers module is the GraphQL boundary for the OpenFrame API service. It is implemented in the upstream `com.openframe.oss:openframe-api-service-core` artifact and is executed by this repository's `openframe-api` service. The module uses Netflix DGS annotations to expose queries, mutations, and type resolvers, while delegating business behavior to application services, mappers, Relay ID codecs, audit services, and DataLoaders.

The source files documented here are supplied by [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher). The tenant repository consumes that library at version `7.0.11`.

## Architectural Role

Api Datafetchers are intentionally thin orchestration components. A typical request follows this path:

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Api["OpenFrame API Service"]
    Api --> Fetcher["DGS Datafetcher"]
    Fetcher --> Codec["Relay ID Codec and Validation"]
    Fetcher --> Mapper["GraphQL Mapper"]
    Fetcher --> Service["Domain Service"]
    Service --> Data["Repositories and Data Services"]
    Fetcher --> Loader["DataLoader Batch Resolution"]
    Loader --> Data
    Service --> Audit["Audit Runner When Required"]
    Fetcher --> Response["GraphQL Response"]
```

The module does not own persistence. It converts GraphQL inputs into service-layer criteria, decodes public Relay IDs into internal identifiers, invokes domain services, and maps domain results into connection, payload, or view types.

## Component Inventory

| Component | GraphQL responsibility | Main collaborators |
| --- | --- | --- |
| `AssignmentDataFetcher` | Assignment queries and assignment mutations, ticket status fields, and polymorphic assignment targets | `AssignmentService`, `GraphQLAssignmentMapper`, assignment DataLoaders, `RelayIdCodec` |
| `DeviceDataFetcher` | Device listing, filtering, lookup, nickname updates, and Machine fields | `DeviceService`, `DeviceFilterService`, `TagService`, `ToolOsSupportService`, DataLoaders |
| `DeviceLogDataFetcher` | Device log search with cursor pagination | `DeviceLogService`, `GraphQLDeviceLogMapper`; enabled only when Loki is enabled |
| `DeviceWipeDataFetcher` | Windows device wipe mutation | `DeviceWipeService`, authenticated human principal |
| `InvitationDataFetcher` | Invitation listing, filter facets, invitation, revocation, and resend | `InvitationService`, `GraphQLUserMapper`, `RelayIdCodec` |
| `KnowledgeBaseDataFetcher` | Knowledge base search, trees, article and folder lifecycle, tags, and attachments | Knowledge base services, `GraphQLKnowledgeBaseMapper`, attachment services |
| `LogDataFetcher` | Audit-log filters, event search, and event details | `LogService`, `LogDetailsService`, `AuditedMethodRunner`; conditionally enabled |
| `NodeDataFetcher` | Relay node and node-list resolution | `RelayNodeFinder`, `UserService`, `RelayIdCodec` |
| `NotificationDataFetcher` | Notification listing, unread counts, read state, and deletion | `NotificationService`, `NotificationReadStateService`, recipient resolver |
| `NotificationSettingsDataFetcher` | Current-user notification settings and audited updates | `NotificationSettingsService`, `AuditedMethodRunner` |
| `OrganizationDataFetcher` | Organization listing, lookup, and canonical activity timestamp | `OrganizationQueryService`, `OrganizationService`, mapper |
| `PackageSearchDataFetcher` | Package-manager search and package details | `PackageSearchService` |
| `PresenceDataFetcher` | Current-user presence heartbeat | `UserPresenceService` |
| `TagDataFetcher` | Device and script tag discovery, autocomplete, and CRUD | `TagService`, `ScriptTagService`, `RelayIdCodec` |
| `TimeEntryDataFetcher` | Timers, time-entry search, statistics, CRUD, and related fields | `TimeEntryService`, audit runner, user, ticket, and organization DataLoaders |
| `ToolsDataFetcher` | Integrated-tool listing and filter metadata | `ToolService`, `GraphQLToolMapper`, credential audit runner |
| `UserDataFetcher` | User listing, filters, updates, deletion, and ownership transfer | `UserService`, `GraphQLUserMapper`, `RelayIdCodec` |

## Request and Response Conventions

### Relay Global IDs

Public GraphQL identifiers are decoded at the boundary and validated against an expected `NodeType`. This prevents an identifier for one resource from being accepted where another resource is expected. The pattern is used for devices, organizations, invitations, knowledge-base items, tags, time entries, users, notifications, assignments, and related filter values.

`NodeDataFetcher` is the central global-ID entry point. It resolves one node through `RelayNodeFinder`, while resolving a list first batches user IDs through `UserService`. A failure for one item in a multi-node request becomes `null` for that slot rather than failing the complete list.

### Cursor Connections

List fetchers consistently construct `ConnectionArgs` from `first`, `after`, `last`, and `before`, then convert them to `CursorPaginationCriteria`. Results are mapped to generic edges and page information. Counted connections additionally expose a filtered count when the underlying service supports it.

This convention is used by device, assignment, invitation, knowledge-base, log, organization, package, notification, time-entry, and user queries. Search length is capped at 200 characters for invitation and user searches.

### DataLoader-Based Fields

Nested fields use DGS DataLoaders and return `CompletableFuture` where resolution may be batched. Examples include Machine tags, tool connections, installed agents, organizations, assignment targets, knowledge-base parents, tags, attachments, authors, and time-entry relationships. This avoids one repository lookup per GraphQL row and preserves consistent authorization and lookup behavior.

### Validation and Authentication

Fetcher classes are Spring-validated. Required inputs use `@NotBlank`, `@NotNull`, or `@Valid`; bounded searches use `@Size`. Mutations that act for the current user obtain a human user ID from the authenticated principal. Notification operations require `ADMIN` or `AGENT` authority, and device wipe requires a human principal.

## Functional Areas

### Devices and Device Logs

`DeviceDataFetcher` exposes device filters, cursor-paginated device search, lookup by global ID or machine ID, and nickname updates. Device filtering is selection-aware: it inspects the GraphQL selection set and requests only the selected facets, reducing unnecessary Pinot calls. If no selection set is available, all facets are requested.

Machine fields are resolved from source data or batched loaders. These include tags, tag assignments, tool connections, enrollment, installed agents, active organization, connectivity, client-version status, package-manager capability, unsupported tools, directory metadata, and unread notification count. Fleet MDM vulnerability timestamps are returned only for Fleet MDM connections.

`DeviceLogDataFetcher` supports a deprecated single `machineId` argument as well as `machineIds`. A missing machine selector means tenant-wide logs; a blank single-device selector is rejected. The fetcher is active only when `openframe.loki.enabled` is `true`. `DeviceWipeDataFetcher` delegates confirmation and execution to `DeviceWipeService` after obtaining the requesting human user ID.

### Assignments

`AssignmentDataFetcher` provides assignment counts, filtered assignment connections, assignment, unassignment, and type-wide unassignment. It accepts only Relay IDs representing assignable item types and decodes target IDs according to their target type.

The `ItemAssignment.target` field is polymorphic. Organizations, devices, tickets, and knowledge-base articles are loaded through their corresponding DataLoaders. Ticket status fields expose both the lifecycle kind and an asynchronously loaded custom status definition.

### Knowledge Base and Attachments

`KnowledgeBaseDataFetcher` supports filtered item search, item lookup, folder and article trees, archived-article search, tag lookup, folder lifecycle, article lifecycle, item tagging, and attachment operations. Attachment workflows are split into temporary uploads and article attachments: create an upload URL, delete temporary or permanent attachments, link temporary attachments to an article, and generate download or upload URLs.

Knowledge-base nested fields use DataLoaders for parents, tags, attachments, and authors. Mutation failures from attachment operations are converted into payload error fields for expected `IllegalArgumentException` and `IllegalStateException` cases.

### Organizations, Users, Invitations, and Presence

`OrganizationDataFetcher` provides filtered organization connections and lookup by Relay ID or tenant organization ID. `lastActivityAt` is normalized to `updatedAt`, falling back to `createdAt`, so displayed activity matches filtering and sorting semantics.

`UserDataFetcher` provides bounded-search user connections and filter metadata. Exclusion IDs are decoded before service invocation. Updates, deletion, and ownership transfer decode user Relay IDs and distinguish self-deletion from administrative deletion.

`InvitationDataFetcher` supports invitation search and filters, multi-email invitations, revocation, and resend. Invitation mutations return payloads containing edges, encoded IDs, and user errors where applicable. `PresenceDataFetcher` records the current human user's presence through `UserPresenceService`.

### Notifications and Settings

`NotificationDataFetcher` resolves the current recipient and exposes filtered, sorted notification connections, unread status, category counts, entity-level read marking, individual read marking, bulk read marking, individual deletion, and deletion of all read notifications. It requests the filtered count only when selected, avoiding an unnecessary count operation.

`NotificationSettingsDataFetcher` reads and updates the current human user's settings. Updates are audited with before-and-after comparisons for the global enabled flag and muted notification groups.

### Audit Logs and Integrated Tools

`LogDataFetcher` is enabled when `openframe.tool-events.store` is configured. It maps filter and sort inputs, supports cursor pagination, and audits top-level log views and individual event views. A missing event detail is converted to a nullable GraphQL result after the audited lookup.

`ToolsDataFetcher` lists integrated tools and filter metadata. Credentials are resolved only when selected fields are requested. The returned credential field names are captured in an audit event, and the audit is stored only when sensitive credential data was actually sent.

### Packages, Tags, and Time Tracking

`PackageSearchDataFetcher` delegates package search and detail lookup to the package-search service, preserving the requested package manager and Brew package type.

`TagDataFetcher` supports tenant-wide tag listing, tag-key and tag-value autocomplete, entity-type filtering, script tags, and tag CRUD. Tag mutations decode Relay IDs and validate the requested entity type.

`TimeEntryDataFetcher` exposes the current timer, individual entries, personal and employee-wide connections, employee statistics, timer state transitions, entry CRUD, and ticket unlinking. It decodes user, organization, ticket, and time-entry IDs before service calls. A typed empty Relay ID is treated as a clear sentinel for optional ticket and organization links. Timer and entry mutations integrate with the audit framework. Related user, ticket, and organization fields are DataLoader-backed.

## Query and Mutation Flow

```mermaid
sequenceDiagram
    participant Client as "GraphQL Client"
    participant Dgs as "DGS Fetcher"
    participant Codec as "Relay ID Codec"
    participant Mapper as "GraphQL Mapper"
    participant Service as "Domain Service"
    participant Loader as "DataLoader"

    Client->>Dgs: Query or mutation with GraphQL inputs
    Dgs->>Codec: Validate and decode global IDs
    Dgs->>Mapper: Convert filters and pagination
    Dgs->>Service: Invoke domain operation
    Service-->>Dgs: Domain result
    Dgs->>Loader: Batch nested references when selected
    Loader-->>Dgs: Related domain objects
    Dgs->>Mapper: Convert result to GraphQL shape
    Dgs-->>Client: Connection, payload, object, or scalar
```

## Conditional and Selection-Aware Behavior

| Behavior | Condition | Effect |
| --- | --- | --- |
| Device logs | `openframe.loki.enabled=true` | Registers `DeviceLogDataFetcher` and permits log queries |
| Audit log fetcher | `openframe.tool-events.store` is configured | Registers `LogDataFetcher` |
| Device filter facets | GraphQL selection set | Fetches only selected facets; otherwise fetches all |
| Notification filtered count | `filteredCount` is selected | Performs the count operation; otherwise avoids it |
| Tool credentials audit | Credential fields are selected | Audits only the credential parts actually returned |
| Fleet vulnerability timestamp | Tool type is Fleet MDM | Returns the last completed vulnerability run timestamp |

## Error and Security Boundaries

1. GraphQL validation rejects missing, blank, malformed, or oversized inputs before service invocation.
2. Relay ID decoding rejects IDs with the wrong resource type.
3. Current-user mutations derive identity from the authenticated principal rather than trusting a client-supplied actor ID.
4. Notification queries and mutations require `ADMIN` or `AGENT` authority.
5. Sensitive tool credentials and high-value changes are passed through the audit framework.
6. Expected attachment mutation failures are represented as payload errors; unresolved node-list entries are nullable per entry.
7. Domain services remain responsible for authorization, persistence, and business invariants beyond boundary validation.

## Dependency and Deployment Context

The module runs inside the `openframe-api` application image published by this repository. It consumes the upstream OpenFrame OSS Library API service core at version `7.0.11`, along with the library's API DTOs, domain documents, Relay utilities, security types, DataLoaders, and service interfaces.

At runtime, the API service participates in the tenant deployment with MongoDB, Redis, Cassandra, Pinot, Kafka, and NATS configured by the surrounding OpenFrame platform. The fetchers themselves do not create those connections; they reach them through the injected service and repository layers.

## Source References

- [AssignmentDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/AssignmentDataFetcher.java)
- [DeviceDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/DeviceDataFetcher.java)
- [DeviceLogDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/DeviceLogDataFetcher.java)
- [DeviceWipeDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/DeviceWipeDataFetcher.java)
- [InvitationDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/InvitationDataFetcher.java)
- [KnowledgeBaseDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/KnowledgeBaseDataFetcher.java)
- [LogDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/LogDataFetcher.java)
- [NodeDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/NodeDataFetcher.java)
- [NotificationDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/NotificationDataFetcher.java)
- [NotificationSettingsDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/NotificationSettingsDataFetcher.java)
- [OrganizationDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/OrganizationDataFetcher.java)
- [PackageSearchDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/PackageSearchDataFetcher.java)
- [PresenceDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/PresenceDataFetcher.java)
- [TagDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/TagDataFetcher.java)
- [TimeEntryDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/TimeEntryDataFetcher.java)
- [ToolsDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/ToolsDataFetcher.java)
- [UserDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/UserDataFetcher.java)
