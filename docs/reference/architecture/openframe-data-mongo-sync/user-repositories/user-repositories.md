# User Repositories

## Overview

The User Repositories module provides MongoDB persistence operations for users and invitations. It is part of the `com.openframe.oss:openframe-data-mongo-sync` library consumed by OpenFrame OSS Tenant at version `7.0.11`.

The module is implemented with Spring Data MongoDB's `MongoTemplate`. It adds application-specific filtering, counting, sorting, and cursor-based pagination on top of the user and invitation document types. The repository methods are designed to run within the surrounding tenant-aware data configuration; user list queries deliberately produce an unkeyed `$and` so tenant criteria can be added by the tenant-aware template layer.

The implementation is supplied by the OpenFrame OSS Library:

- [CustomInvitationRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/CustomInvitationRepository.java)
- [CustomInvitationRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/CustomInvitationRepositoryImpl.java)
- [CustomUserRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/CustomUserRepository.java)
- [CustomUserRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/CustomUserRepositoryImpl.java)
- [UserSortKey.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/UserSortKey.java)

## Architecture Overview

The module has two repository contracts and two MongoDB implementations. `UserSortKey` supplies the stable continuation key for one user-search path. The implementations translate domain filters into MongoDB criteria and return document objects rather than transport DTOs.

```mermaid
flowchart LR
    Caller["Application Service"] --> UserContract["Custom User Repository"]
    Caller --> InvitationContract["Custom Invitation Repository"]
    UserContract --> UserImpl["Custom User Repository Implementation"]
    InvitationContract --> InvitationImpl["Custom Invitation Repository Implementation"]
    UserImpl --> MongoTemplate["Mongo Template"]
    InvitationImpl --> MongoTemplate
    UserImpl --> UserDocument["User Document"]
    InvitationImpl --> InvitationDocument["Invitation Document"]
    UserImpl --> UserSortKey["User Sort Key"]
    MongoTemplate --> MongoDB["MongoDB"]
```

## Responsibilities

### User Persistence

`CustomUserRepository` defines four read operations:

- `findUsersBySearch` performs a bounded search using a `UserQueryFilter`.
- `findUsersPage` returns a page ordered by `(email, id)` and supports forward or backward cursor navigation.
- `countUsers` counts users matching a `UserListFilter`.
- `findUserPageAfter` performs a bounded search ordered by `(createdAt descending, id descending)` after a `UserSortKey`.

`CustomUserRepositoryImpl` owns the MongoDB query construction. It supports status, role, excluded-ID, email, first-name, and last-name filtering, depending on the operation. Search terms are escaped with `Pattern.quote` and matched case-insensitively, so user-provided text is treated as literal search text rather than a raw regular expression.

### Invitation Persistence

`CustomInvitationRepository` defines operations for pending invitation administration:

- `findOpenInvitationsPage` returns a bounded page of invitations with cursor navigation.
- `countOpenInvitations` counts invitations matching the same filter and time basis.

`CustomInvitationRepositoryImpl` restricts results to `PENDING` invitations, then optionally filters by expiry state, role, and email. Expiry is evaluated against the `Instant now` supplied by the caller, which keeps the query's time reference explicit and makes the list and count operations consistent when they use the same instant.

### Stable Ordering

The repository implementations use a unique secondary key to make pagination deterministic:

- User list pagination sorts by `email` and `_id`.
- Invitation pagination sorts by `createdAt` and `_id`.
- Search-after user queries sort by `createdAt` and `id`, with the ID breaking ties.

Missing invitation or user creation timestamps receive explicit handling. For descending searches, undated rows are treated as the final group. Once a cursor is inside that group, only the remaining IDs in the group are selected.

## User Query Behavior

### Filtered User Search

`findUsersBySearch` builds a `Query` from `UserQueryFilter` and applies a maximum result limit. The filter can constrain:

- A single user status.
- Email text.
- First-name or last-name text.

The email and name values are matched with case-insensitive regular expressions whose input is escaped. The query is ordered by creation time descending and then ID descending.

### User List Pagination

`findUsersPage` builds criteria from `UserListFilter` and supports:

- A set of allowed statuses.
- A set of allowed roles.
- A set of IDs to exclude.
- A whitespace-tokenized search across first name, last name, and email.

Every search token must match at least one of the name fields or a non-`SELF_DELETED` user's email. This prevents the synthetic email associated with a self-deleted user from making that user appear in email searches.

The cursor position is interpreted using the `(email, id)` ordering. Forward reads use ascending order after the cursor, while backward reads use descending order before the cursor. The caller is responsible for reversing a backward result set when it needs display order.

The query helper returns an empty `Query` when no list criteria exist. This is intentional: the surrounding tenant-aware data layer can add its own tenant criterion without having to unwrap or replace a keyed query.

### Search After a User Sort Key

`findUserPageAfter` uses `UserSortKey(createdAt, id)` as a continuation point and applies the same descending `(createdAt, id)` order as the initial search. For dated rows, it selects older timestamps, IDs after the same timestamp, or undated rows. For an undated cursor, it selects only later IDs within the undated group according to the repository's descending traversal rule.

## Invitation Query Behavior

### Open Invitation Criteria

The invitation implementation always starts with `status = PENDING`. Optional criteria are added as follows:

- `expired = true` selects `expiresAt` values before `now`.
- `expired = false` selects `expiresAt` values at or after `now`.
- A non-empty role collection selects invitations whose roles contain one of the requested roles.
- A non-blank search value performs a case-insensitive literal match against `email`.

The same criteria builder is used by both page retrieval and counting, avoiding differences between the displayed result set and its total.

### Invitation Cursor Pagination

Invitation pages are ordered by `(createdAt descending, _id descending)` by default. A cursor identifies a position in that ordering. Forward pagination selects older rows and uses descending sort order. Backward pagination selects rows before the cursor, fetches them in ascending order, and leaves result reversal to the caller.

The cursor logic handles three cases:

1. A row with a dated `createdAt` value, where timestamp and ID determine the range.
2. Multiple rows sharing the same timestamp, where `_id` breaks the tie.
3. Rows without `createdAt`, which form a final group for descending traversal.

## Component Relationships

```mermaid
flowchart TD
    UserFilter["User Query Filter"] --> UserQuery["User Query Builder"]
    UserList["User List Filter"] --> UserListQuery["User List Criteria"]
    InvitationFilter["Invitation List Filter"] --> InvitationQuery["Invitation Criteria"]
    UserSort["User Sort Key"] --> SearchAfter["Search After Criteria"]
    UserQuery --> UserMongo["User Mongo Query"]
    UserListQuery --> UserMongo
    SearchAfter --> UserMongo
    InvitationQuery --> InvitationMongo["Invitation Mongo Query"]
    UserMongo --> UserTemplate["Mongo Template Find or Count"]
    InvitationMongo --> InvitationTemplate["Mongo Template Find or Count"]
    UserTemplate --> UserCollection["User Collection"]
    InvitationTemplate --> InvitationCollection["Invitation Collection"]
```

## Pagination Flow

```mermaid
sequenceDiagram
    participant Caller as "Calling Service"
    participant Repository as "Repository Implementation"
    participant Mongo as "Mongo Template"
    participant Store as "MongoDB"

    Caller->>Repository: Request page with filter, cursor, and limit
    Repository->>Repository: Build filter criteria
    Repository->>Repository: Add cursor range and stable sort
    Repository->>Mongo: Execute bounded query
    Mongo->>Store: Read matching documents
    Store-->>Mongo: Return ordered documents
    Mongo-->>Repository: Return page
    Repository-->>Caller: Return documents
```

## Data Integrity and Operational Notes

- Query values are bounded by caller-provided limits; the repository does not define a default page size in the shown contracts.
- User search input and invitation email search input are escaped before being used in MongoDB regular expressions.
- User list queries do not add a tenant ID themselves. Tenant isolation is expected from the tenant-aware data configuration that surrounds the repository.
- Invitation expiration is not computed from server time inside the repository; callers provide `now`.
- Debug logging records the generated MongoDB query. Production logging configuration should be considered when filters may contain sensitive user or invitation data.
- The repository contracts reference filter and cursor types that are outside the provided component set. Their parsing and validation rules should be treated as part of the surrounding data access contract.

## Dependency and Delivery Context

OpenFrame OSS Tenant consumes this module through the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync`, pinned to `7.0.11`. The repository itself publishes the tenant service's Maven artifacts and container images, but this module is a library-provided data-access capability rather than a tenant-local implementation.

For deployment, database, and service wiring details, refer to the platform configuration that integrates the OpenFrame OSS Library. No additional local routes or endpoints are defined by the repository classes documented here.
