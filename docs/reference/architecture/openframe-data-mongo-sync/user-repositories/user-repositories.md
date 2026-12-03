# User Repositories

## Overview

The User Repositories module provides MongoDB persistence operations for users and invitations in OpenFrame. It is implemented by the `openframe-data-mongo-sync` artifact from the OpenFrame OSS Library and is consumed at runtime by services that need tenant-aware user management, invitation administration, search, counting, and cursor-based pagination.

The module contains five core components:

- `CustomUserRepository`: the user query contract.
- `CustomUserRepositoryImpl`: MongoDB query construction and execution for user reads.
- `CustomInvitationRepository`: the invitation query contract.
- `CustomInvitationRepositoryImpl`: MongoDB query construction and execution for open invitations.
- `UserSortKey`: the continuation key used by one user search flow.

The dependency is pinned to version `7.0.11` in this service's ecosystem. The source implementation is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync).

## Responsibilities

The User Repositories module is responsible for:

1. Querying users with status, role, identifier, name, and email filters.
2. Searching users with bounded result sizes and deterministic ordering.
3. Returning user pages using a caller-provided cursor and supporting forward and backward traversal.
4. Counting users and open invitations using the same filter semantics as their list operations.
5. Querying pending invitations by expiration state, role, and email search.
6. Handling records with missing creation timestamps without losing pagination continuity.
7. Preserving tenant isolation by allowing the tenant-aware MongoDB template to contribute its tenant criteria.

It does not define user or invitation domain documents, authentication policy, API endpoints, or tenant selection. Those concerns belong to the surrounding data, security, and service layers.

## Architecture Overview

The module follows a small repository adapter pattern. Interfaces expose operations to application services, while implementations translate filters and continuation keys into Spring Data MongoDB queries.

```mermaid
flowchart LR
    Services["Application Services"] --> Contracts["Repository Contracts"]
    Contracts --> UserRepo["Custom User Repository"]
    Contracts --> InvitationRepo["Custom Invitation Repository"]
    UserRepo --> UserImpl["Custom User Repository Implementation"]
    InvitationRepo --> InvitationImpl["Custom Invitation Repository Implementation"]
    UserImpl --> Template["Tenant-Aware Mongo Template"]
    InvitationImpl --> Template
    Template --> Mongo["MongoDB User and Invitation Documents"]
    SortKey["User Sort Key"] --> UserImpl
```

The implementations use `MongoTemplate`, `Query`, `Criteria`, and `Sort`. The tenant-aware data layer can add its own tenant constraint alongside the module's filter criteria, so repository callers do not need to duplicate tenant predicates.

## Component Reference

### Custom User Repository

`CustomUserRepository` defines four user-read operations:

- `findUsersBySearch(UserQueryFilter filter, int limit)` returns a bounded search result using status, email, and name criteria.
- `findUsersPage(UserListFilter filter, String cursor, boolean backward, int limit)` returns a page ordered by email and identifier, with optional reverse traversal.
- `countUsers(UserListFilter filter)` counts users matching list filters.
- `findUserPageAfter(UserQueryFilter filter, UserSortKey after, int limit)` returns the next portion of a result set ordered by creation time and identifier.

The interface keeps query concerns available to higher layers without exposing MongoDB query objects.

Source: [CustomUserRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/CustomUserRepository.java)

### Custom User Repository Implementation

`CustomUserRepositoryImpl` builds and executes user queries through `MongoTemplate`.

#### Bounded Search

`findUsersBySearch` uses a reusable query builder and applies a maximum result size. Its optional filters are:

- Exact user status.
- Case-insensitive email matching.
- Case-insensitive first-name or last-name matching.

Search values are passed through `Pattern.quote`, which treats the supplied value as a literal search string rather than as an arbitrary regular expression.

#### Filtered User Lists

`findUsersPage` supports:

- A set of user statuses.
- A set of roles.
- An exclusion set of user identifiers.
- Tokenized free-text search across first name, last name, and email.

Every non-empty search token becomes a required predicate group. Within a group, the token may match first name, last name, or email. Email matching excludes users whose status is `SELF_DELETED`, preventing a synthetic self-deleted email from appearing as a normal search match.

#### Cursor Pagination

The list operation orders rows by `(email, id)`. A parsed `UserPageCursor` is converted into a lexicographic continuation predicate:

- Forward traversal selects emails greater than the cursor email.
- Backward traversal selects emails less than the cursor email.
- Rows with the same email are disambiguated by identifier.
- Backward results are fetched in reverse order so the caller can reverse them for display.

This makes pagination stable when multiple users share the same email value.

#### Creation-Time Continuation

`findUserPageAfter` uses the shared order `(createdAt desc, id desc)`, represented by `UserSortKey`. Because `createdAt` is not unique, the identifier breaks ties. Records without a creation timestamp are treated as the final group.

When the continuation key is dated, the query includes:

- Older dated records.
- Records with the same creation time and a lower identifier.
- Undated records.

When the continuation key is undated, the query stays within the undated group and advances by identifier. This prevents missing or repeatedly returning records when legacy documents lack `createdAt`.

#### Tenant-Aware Query Composition

The implementation's `toQuery` method creates either an empty query or one keyless `$and` containing the module's criteria. This shape allows the tenant-aware MongoDB infrastructure to add its own keyed `tenantId` criterion without conflicting with the repository's filter composition.

Source: [CustomUserRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/CustomUserRepositoryImpl.java)

### Custom Invitation Repository

`CustomInvitationRepository` defines operations for open invitation administration:

- `findOpenInvitationsPage(InvitationListFilter filter, Instant now, String cursor, boolean backward, int limit)` returns a page of pending invitations.
- `countOpenInvitations(InvitationListFilter filter, Instant now)` counts invitations using the same current-time and filter semantics.

The `now` argument is explicit, which makes expiration behavior consistent across list and count operations and allows callers or tests to control the time boundary.

Source: [CustomInvitationRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/CustomInvitationRepository.java)

### Custom Invitation Repository Implementation

`CustomInvitationRepositoryImpl` uses `MongoTemplate` to query `Invitation` documents.

#### Open Invitation Criteria

All invitation list and count queries require `status = PENDING`. Optional criteria include:

- `expired = true`: `expiresAt` is earlier than the supplied current time.
- `expired = false`: `expiresAt` is greater than or equal to the supplied current time.
- A non-empty role collection: the invitation roles contain one of the requested roles.
- A non-blank search value: the email contains the trimmed search text using a case-insensitive literal regular expression.

The implementation centralizes these predicates in `listCriteria`, ensuring that counts and pages describe the same population.

#### Invitation Ordering and Cursors

Invitations are ordered by `(createdAt desc, _id desc)`. The MongoDB identifier breaks ties between invitations created at the same instant. Forward pages use descending order; backward pages use ascending fetch order and are intended to be reversed by the caller for presentation.

The continuation predicate handles three cases:

1. A dated cursor advances to older or newer dates depending on direction, while retaining same-date rows with a matching identifier range.
2. A dated forward cursor includes undated records after all dated records.
3. An undated cursor remains within the undated group when moving forward and can include all dated rows when moving backward.

The explicit handling of missing `createdAt` values keeps pagination deterministic for older invitation documents.

Source: [CustomInvitationRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/CustomInvitationRepositoryImpl.java)

### User Sort Key

`UserSortKey` is a Java record containing:

- `createdAt`: the primary descending sort value.
- `id`: the tie-breaker and continuation value.

The record documents the ordering contract used by `findUserPageAfter`: creation time is not unique, and records without creation time sort last.

Source: [UserSortKey.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/UserSortKey.java)

## Query Flows

### User Search Flow

```mermaid
flowchart TD
    Start["User Search Request"] --> Filter["Build User Query Filter"]
    Filter --> Criteria["Add Status, Name, and Email Criteria"]
    Criteria --> Exclude["Apply Self-Deleted Email Rule"]
    Exclude --> Sort["Sort by Created Time and Identifier"]
    Sort --> Limit["Apply Result Limit"]
    Limit --> Execute["Execute MongoDB Query"]
    Execute --> Results["Return User Results"]
```

### User List Pagination Flow

```mermaid
flowchart TD
    Request["User Page Request"] --> Parse["Parse User Cursor"]
    Parse --> Filters["Apply Status, Role, Exclusion, and Search Filters"]
    Filters --> Position["Add Email and Identifier Position Predicate"]
    Position --> Direction["Select Forward or Backward Sort Direction"]
    Direction --> Query["Execute Limited MongoDB Query"]
    Query --> Reverse["Reverse Backward Results for Display"]
    Reverse --> Response["Return Page and Next Cursor"]
```

### Invitation Page Flow

```mermaid
flowchart TD
    InvitationRequest["Invitation Page Request"] --> Open["Require Pending Status"]
    Open --> Expiry["Apply Expiration Filter at Supplied Time"]
    Expiry --> Roles["Apply Role Filter"]
    Roles --> Email["Apply Case-Insensitive Email Search"]
    Email --> Cursor["Apply Created Time and Identifier Cursor"]
    Cursor --> InvitationQuery["Execute Limited MongoDB Query"]
    InvitationQuery --> InvitationResponse["Return Invitation Page"]
```

## Data And Consistency Rules

### Deterministic Ordering

All paginated queries include a unique or effectively unique tie-breaker:

- User list pages use `email` followed by `id`.
- User search continuation uses `createdAt` followed by `id`.
- Invitation pages use `createdAt` followed by MongoDB `_id`.

Without the second key, records sharing the primary sort value could move between pages or be duplicated.

### Missing Creation Timestamps

Both user and invitation implementations explicitly account for documents with a missing `createdAt`. Dated rows are traversed first in descending order, while undated rows form a final group. Cursor predicates name that group directly rather than relying on MongoDB range behavior for missing fields.

### Time-Bound Invitation State

Invitation expiration is evaluated against the `Instant now` supplied by the caller. The repository does not derive the current time internally, so list and count calls can share the same boundary and produce compatible totals.

### Tenant Isolation

The repository builds business predicates without embedding a tenant identifier. The surrounding tenant-aware MongoDB configuration is expected to add tenant scoping. This separation keeps repository methods reusable while preserving isolation at the data-access boundary.

## Operational Considerations

- Always pass a positive, bounded `limit` from the calling service.
- Reuse the cursor produced for the same filter and sort mode; changing filters invalidates the cursor's position semantics.
- Use the same `now` value for an invitation page and its corresponding count when a consistent result set is required.
- Preserve the documented backward-page reversal behavior in callers.
- Monitor debug query logging carefully in production because query objects may contain user-supplied search values.
- Ensure MongoDB indexes support the principal filter and sort fields used by the surrounding deployment, especially status, email, roles, `createdAt`, and identifiers.

## Dependency And Scope

The User Repositories module is part of `com.openframe.oss:openframe-data-mongo-sync` from the OpenFrame OSS Library, consumed at version `7.0.11`. It supplies persistence primitives to the OpenFrame service layer; it does not publish HTTP routes or define a standalone process.

Related user event projections, aggregate specifications, and ticket-oriented user views belong to the separate user publishing repositories area and are not part of this module's five core components.
