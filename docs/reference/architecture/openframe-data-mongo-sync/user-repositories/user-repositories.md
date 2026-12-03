# User Repositories

## Overview

The User Repositories module provides MongoDB-backed persistence operations for users and invitations in OpenFrame. It is part of the `com.openframe.oss:openframe-data-mongo-sync` library, consumed by OpenFrame OSS Tenant at version `7.0.11`.

The module contains two repository contracts, their `MongoTemplate` implementations, and a sort-key value object:

- `CustomUserRepository` and `CustomUserRepositoryImpl` support filtered user search, cursor-based user listing, counts, and ordered traversal after a sort key.
- `CustomInvitationRepository` and `CustomInvitationRepositoryImpl` support filtered listing and counting of open, pending invitations.
- `UserSortKey` carries the creation timestamp and identifier used to continue an ordered user search.

Source implementation: [OpenFrame OSS Library user repository package](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user)

## Module Boundary

User Repositories is a persistence adapter rather than an API or service layer. Its public methods accept domain-specific filters and pagination state, translate those values into Spring Data MongoDB criteria, and return domain documents such as `User` and `Invitation`.

```mermaid
flowchart LR
    Caller["Application service or API layer"] --> UserContract["CustomUserRepository"]
    Caller --> InvitationContract["CustomInvitationRepository"]
    UserContract --> UserImpl["CustomUserRepositoryImpl"]
    InvitationContract --> InvitationImpl["CustomInvitationRepositoryImpl"]
    UserImpl --> MongoTemplate["Spring Data MongoTemplate"]
    InvitationImpl --> MongoTemplate
    MongoTemplate --> Mongo["MongoDB"]
    UserImpl --> UserDocument["User documents"]
    InvitationImpl --> InvitationDocument["Invitation documents"]
```

## Architecture Overview

The module uses a contract-and-adapter design:

1. A caller supplies a user or invitation filter, an optional cursor, direction, and page size.
2. The repository implementation converts filter fields into MongoDB `Criteria` objects.
3. The implementation adds a deterministic ordering and cursor boundary when pagination is requested.
4. `MongoTemplate` executes the query against the tenant-aware MongoDB infrastructure.
5. The repository returns domain documents or a count.

The implementations log the generated query at debug level, which helps diagnose filtering and pagination without exposing a separate query-building API.

```mermaid
flowchart TD
    Request["Filtered repository request"] --> Filter["Build filter criteria"]
    Filter --> Cursor{"Cursor supplied?"}
    Cursor -->|"Yes"| Boundary["Add sort boundary criteria"]
    Cursor -->|"No"| Ordering["Apply deterministic ordering"]
    Boundary --> Ordering
    Ordering --> Limit["Apply page limit"]
    Limit --> Execute["Execute with MongoTemplate"]
    Execute --> Result["Return documents or count"]
```

## User Repository

### Contract

`CustomUserRepository` exposes four operations:

- `findUsersBySearch(UserQueryFilter filter, int limit)` performs a bounded search using status, email, and name conditions.
- `findUsersPage(UserListFilter filter, String cursor, boolean backward, int limit)` returns a cursor-paginated user list ordered by email and identifier.
- `countUsers(UserListFilter filter)` counts users matching list filters.
- `findUserPageAfter(UserQueryFilter filter, UserSortKey after, int limit)` traverses a search result after a `(createdAt, id)` position.

The contract deliberately separates general search traversal from the email-and-identifier ordering used by list pagination. This allows callers to choose the pagination model appropriate to their workflow.

### Search Queries

`findUsersBySearch` builds a query from `UserQueryFilter`:

- A non-null status becomes an equality condition on `status`.
- A non-blank email expression is matched against `email`.
- A non-blank name expression is matched against either `firstName` or `lastName`.
- Matching is case-insensitive, and search values are quoted before being used as regular expressions.
- Results are limited and sorted by descending `createdAt`, then descending `id`.

`findUserPageAfter` uses the same descending `(createdAt, id)` ordering and adds a boundary based on `UserSortKey`. The identifier breaks ties when multiple users share a creation timestamp. Users whose `createdAt` is absent are treated as a final group and are handled explicitly so they remain reachable during traversal.

```mermaid
flowchart LR
    SearchFilter["UserQueryFilter"] --> SearchCriteria["Status, email, and name criteria"]
    SearchCriteria --> SearchSort["createdAt descending, id descending"]
    SearchAfter["UserSortKey"] --> AfterCriteria["After-position criteria"]
    AfterCriteria --> SearchSort
    SearchSort --> SearchResults["Bounded User results"]
```

### List Pagination

`findUsersPage` uses `UserListFilter` and supports:

- filtering by one or more user statuses,
- filtering by one or more roles,
- excluding a set of user identifiers, and
- tokenized, case-insensitive search across first name, last name, and email.

The search behavior treats each whitespace-separated token as a required condition. For each token, the token may match first name or last name, or it may match email when the user is not in the `SELF_DELETED` status. This prevents the synthetic email of a self-deleted user from being used as a search match.

List pagination is ordered by `(email, id)`. Forward traversal uses values greater than the cursor position, while backward traversal uses values less than the cursor position and reverses the returned rows at the display boundary when necessary. The identifier provides a stable tie-breaker for users with the same email.

```mermaid
sequenceDiagram
    participant Caller as "Caller"
    participant Repo as "CustomUserRepositoryImpl"
    participant Mongo as "MongoTemplate"
    participant Store as "MongoDB"

    Caller->>Repo: findUsersPage(filter, cursor, direction, limit)
    Repo->>Repo: Build status, role, exclusion, and token criteria
    Repo->>Repo: Add email and id cursor boundary
    Repo->>Mongo: Execute sorted limited query
    Mongo->>Store: Read matching User documents
    Store-->>Mongo: User documents
    Mongo-->>Repo: Page of users
    Repo-->>Caller: Return page
```

### Counting

`countUsers` reuses the list-filter criteria without pagination or sorting. The resulting count represents the number of matching `User` documents visible to the repository query.

The implementation constructs an empty `Query` when no list criteria are present. Otherwise, it wraps the criteria in an `$and` expression. The source comment notes that the tenant-aware template can add its own keyed `tenantId` criteria alongside this query, so tenant scoping remains an infrastructure concern rather than being duplicated in every user predicate.

## Invitation Repository

### Contract

`CustomInvitationRepository` exposes two operations:

- `findOpenInvitationsPage(InvitationListFilter filter, Instant now, String cursor, boolean backward, int limit)` returns a page of open invitations.
- `countOpenInvitations(InvitationListFilter filter, Instant now)` counts invitations matching the same open-invitation rules.

### Open Invitation Criteria

The implementation starts every invitation query with `status = PENDING`. Optional filters then add:

- expiration state, evaluated against the caller-provided `now` instant,
- one or more roles, and
- a case-insensitive email search.

An invitation is considered expired when `expiresAt` is earlier than `now`; a non-expired invitation has an expiration time greater than or equal to `now`. The implementation quotes the search text before constructing the regular expression.

### Invitation Pagination

Invitation pages are ordered by `(createdAt, _id)`. Forward pages fetch descending values. Backward pages fetch ascending values so the nearest preceding records can be obtained efficiently; the caller is responsible for reversing those rows for display order.

The cursor boundary handles both dated and undated invitations. Missing `createdAt` values form a special group because MongoDB ordering treats them differently from ordinary timestamp ranges. The implementation therefore keeps undated records reachable in both traversal directions and uses `_id` to continue within that group.

```mermaid
flowchart TD
    InvitationFilter["InvitationListFilter"] --> Pending["status equals PENDING"]
    Pending --> Expiry["Optional expiry condition"]
    Expiry --> Roles["Optional roles condition"]
    Roles --> Email["Optional case-insensitive email search"]
    Email --> Cursor["Optional createdAt and _id boundary"]
    Cursor --> InvitationOrder["createdAt and _id ordering"]
    InvitationOrder --> InvitationPage["Limited Invitation page"]
```

## Pagination Invariants

The module relies on composite keys rather than a single timestamp or email field:

| Query | Primary sort field | Tie-breaker | Special handling |
|---|---|---|---|
| User search traversal | `createdAt` descending | `id` descending | Missing creation dates are traversed as a final group |
| User list pagination | `email` | `id` | Forward and backward cursor boundaries use both fields |
| Invitation pagination | `createdAt` descending or ascending for reverse fetch | `_id` | Missing creation dates are handled explicitly |

These tie-breakers prevent duplicate or skipped rows when multiple documents share the primary sort value. Page sizes are applied in the database query, so callers receive bounded result sets.

## Data Access Responsibilities

The module owns query construction for user and invitation persistence, but it does not own:

- HTTP or GraphQL endpoint definitions,
- authentication and authorization decisions,
- invitation lifecycle transitions,
- user event publication, or
- MongoDB connection configuration.

Those concerns are supplied by neighboring OpenFrame modules and the wider `openframe-data-mongo-sync` infrastructure. The repository implementations only encode the filtering, ordering, pagination, and counting behavior represented by their contracts.

## Operational Considerations

- **Tenant isolation:** The source implementation is designed to run with tenant-aware MongoDB infrastructure. Repository callers should use the configured tenant context rather than attempting to add ad hoc tenant predicates.
- **Cursor stability:** Cursors must preserve the fields required by the corresponding ordering. A cursor from email-and-id pagination is not interchangeable with a `(createdAt, id)` search position.
- **Time-dependent invitation results:** Expiration filtering depends on the `Instant now` supplied by the caller. Reusing a consistent instant across a page request and its count request avoids boundary discrepancies.
- **Regular-expression safety:** User-provided search text is quoted before it is passed to MongoDB regex criteria, preventing the text from being interpreted as an arbitrary regex pattern.
- **Debug logging:** Query details are logged at debug level. Production logging configuration should be reviewed before enabling verbose database query logging.

## Source Components

The implementation is supplied by the OpenFrame OSS Library at the pinned revision shown in the source headers:

- [CustomInvitationRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/CustomInvitationRepository.java)
- [CustomInvitationRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/CustomInvitationRepositoryImpl.java)
- [CustomUserRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/CustomUserRepository.java)
- [CustomUserRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/CustomUserRepositoryImpl.java)
- [UserSortKey.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/UserSortKey.java)

## Summary

User Repositories is the MongoDB query boundary for OpenFrame users and invitations. It combines reusable repository contracts with explicit MongoDB criteria construction, deterministic composite ordering, cursor-aware pagination, count operations, and careful handling of self-deleted users and missing creation timestamps. Because the implementation is consumed from the OpenFrame OSS Library, changes to these behaviors should be reviewed as library-level persistence changes and validated against all callers that depend on the cursor contracts.
