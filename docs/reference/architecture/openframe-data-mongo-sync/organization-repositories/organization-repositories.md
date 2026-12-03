# Organization Repositories

## Purpose

The Organization Repositories module provides the custom, MongoDB-level data access layer for the `Organization` document — the tenant-scoped entity that represents a client company (an MSP's customer) inside OpenFrame. It supplements Spring Data's generated repository methods with hand-written MongoTemplate queries that are needed for:

- **Dynamic, multi-criteria filtering** (status, category, employee count, active contract, last-activity window, exclusion lists, free-text search).
- **Keyset (cursor-based) pagination** that scales to large organization collections without the performance penalty of offset/skip pagination.
- **Sort-field validation** so that only well-known, explicitly allow-listed fields can be used to order results.

This module ships as part of the `openframe-data-mongo-sync` library, published by the **OpenFrame OSS Library** repository (artifact `com.openframe.oss:openframe-data-mongo-sync`, version `7.0.11`). OpenFrame OSS Tenant consumes this artifact as an upstream dependency — the Organization Repositories code is not written in this repository, but its classes run inside this repository's services (most directly `openframe-api`, which embeds `openframe-api-service-core` and transitively the `openframe-api-lib` organization services that call into this repository layer).

Source repository: [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)

## Architecture Overview

The module exposes a single custom repository contract (`CustomOrganizationRepository`) and one implementation (`CustomOrganizationRepositoryImpl`), both living under `com.openframe.data.repository.organization` in the `openframe-data-mongo-sync` library. The implementation is backed directly by Spring Data's `MongoTemplate` rather than by Spring Data's method-name-derived queries, because the filtering and pagination logic here is too dynamic to express declaratively.

```mermaid
flowchart TD
    Caller["Organization query service<br/>e.g. OrganizationQueryService in openframe-api-lib"] -->|"buildOrganizationQuery(filter, search)"| CustomRepo["CustomOrganizationRepository"]
    CustomRepo -.->|"implemented by"| Impl["CustomOrganizationRepositoryImpl"]
    Impl -->|"MongoTemplate.find / count"| Mongo[("MongoDB<br/>organizations collection")]
    Impl -->|"encode / parse cursor"| Cursor["OrganizationKeysetCursor"]
    Impl -->|"reads / writes"| Doc["Organization document"]
    Impl -->|"validates input"| Filter["OrganizationQueryFilter"]
    Impl -->|"on bad cursor"| Exc["InvalidCursorException"]

    subgraph lib["openframe-data-mongo-sync (OpenFrame OSS Library)"]
        CustomRepo
        Impl
        Cursor
    end
```

## Core Components

### `CustomOrganizationRepository`

The interface defining the custom query surface that Spring Data's standard `MongoRepository` cannot express declaratively:

| Method | Responsibility |
|---|---|
| `buildOrganizationQuery(filter, search)` | Builds a MongoDB `Query` object from an `OrganizationQueryFilter` and an optional free-text search term, without executing it. |
| `findOrganizationsWithFilters(filter, search)` | Builds and immediately executes a filtered query, returning all matches (no pagination). |
| `findOrganizationsWithCursor(query, cursor, limit, sortField, sortDirection)` | Applies keyset pagination and sorting on top of an already-built query. |
| `countOrganizations(query)` | Counts all documents matching a base query, ignoring any cursor or limit — used to compute total result counts for paginated UIs. |
| `isSortableField(field)` | Validates that a client-supplied sort field is one of the allow-listed, indexed fields. |
| `getDefaultSortField()` | Returns the fallback sort field (`_id`) when the caller does not specify one. |

### `CustomOrganizationRepositoryImpl`

The `@Repository` implementation that performs the actual MongoDB access via `MongoTemplate`. Its responsibilities break down into three concerns:

#### 1. Dynamic query building (`buildOrganizationQuery`)

All active filter criteria are collected into a list and combined with a single `$and` (via `Criteria.andOperator`), which keeps the generated query valid even when multiple `$or` clauses are needed internally (for example, the active/inactive-contract checks). Supported filters, applied only when present in the `OrganizationQueryFilter`:

- **Status** — defaults to organizations whose `status` is `ACTIVE` or has no status set at all (for backward compatibility with documents created before the status field existed).
- **Category** — case-insensitive exact match.
- **Employee range** — `minEmployees` / `maxEmployees` bounds on `numberOfEmployees`.
- **Active contract** — when `hasActiveContract` is `true`, requires `contractStartDate <= now <= contractEndDate`; when `false`, matches organizations with missing or out-of-range contract dates.
- **Last-activity window** — `lastActivityFrom` / `lastActivityTo` bounds applied to `updatedAt` (which doubles as the "last activity" timestamp).
- **Exclusion list** — `excludeOrganizationIds`, a `$nin` filter on `organizationId`, used to omit organizations already shown or otherwise out of scope.
- **Free-text search** — a single `search` term is matched (case-insensitive, regex) against `name`, `organizationId`, and `category` simultaneously, combined with `$or`.

#### 2. Keyset (cursor) pagination (`findOrganizationsWithCursor`)

Rather than using MongoDB's `skip()` (which degrades on large collections), the repository implements keyset pagination:

1. The caller passes an opaque `cursor` string (previously produced by `OrganizationKeysetCursor.encode`).
2. `resolveCursor` parses it. For backward compatibility, a cursor that is a bare MongoDB `ObjectId` (issued before the compound cursor format existed) is resolved by looking up that organization's document and re-deriving its sort value, rather than being rejected.
3. `applyKeyset` adds a criteria that selects only documents "past" the cursor position in the requested direction: ascending sort uses `>`, descending uses `<`, with the document `_id` as a tie-breaker so that rows sharing the same sort value are never skipped or repeated.
4. A `$or`-keyed criteria is added explicitly (via `Criteria.where("$or").is(...)`) rather than `Criteria.orOperator`, because Spring Data's `Query` rejects a second keyless `Criteria` once an `$and` has already been added for the base filters. The same pattern is used by the sibling `CustomMachineRepositoryImpl` in the device-repositories module.
5. Final sort is applied: by `_id` alone when the sort field is `_id`, otherwise by the sort field plus `_id` as a secondary key (so sort order is always deterministic).

The actual cursor encoding/decoding lives in the companion class `OrganizationKeysetCursor` (in the same package). It encodes the sort value together with the document's `ObjectId`, separated by `_`:

- For `_id` sort, the cursor is simply the organization's MongoDB id.
- For `updatedAt` / `createdAt`, the sort value is encoded as epoch milliseconds.
- For `name` / `organizationId`, the sort value is Base64-encoded, so that a value containing the `_` separator itself (e.g. `Acme_Corp`) remains unambiguous to parse.

A malformed or unparseable cursor results in an `InvalidCursorException` (defined in the `openframe-core` library's exception package).

#### 3. Counting and sort validation

`countOrganizations` runs `MongoTemplate.count` against the same base query produced by `buildOrganizationQuery`, before any cursor or limit is applied — this is what allows API callers to report an accurate total alongside a page of results. `isSortableField` and `getDefaultSortField` guard the sort field accepted from external callers against a fixed allow-list (`_id`, `name`, `organizationId`, `createdAt`, `updatedAt`), preventing arbitrary or unindexed fields from being used to sort (which would force a full collection scan).

## Data and Filter Model

These supporting types are not part of this module but are essential to understanding its inputs and outputs. They live in the `openframe-data-mongo-common` library (also part of the OpenFrame OSS Library repository):

- **`Organization`** (`com.openframe.data.document.organization.Organization`) — the `@Document(collection = "organizations")` entity stored in MongoDB. Key fields read or filtered on by this module: `id`, `tenantId`, `name`, `organizationId`, `category`, `numberOfEmployees`, `contractStartDate`/`contractEndDate`, `createdAt`/`updatedAt`, and `status` (an `OrganizationStatus` enum of `ACTIVE`, `ARCHIVED`, `DELETED`).
- **`OrganizationQueryFilter`** (`com.openframe.data.document.organization.filter.OrganizationQueryFilter`) — the filter criteria DTO consumed by `buildOrganizationQuery` and `findOrganizationsWithFilters`. A plain Lombok `@Data`/`@Builder` holder for the filter fields described above.

## Request Flow Example

A typical paginated organization listing (e.g. an admin UI listing client organizations) flows through this module as follows:

```mermaid
sequenceDiagram
    participant Caller as "API / GraphQL layer"
    participant Repo as "CustomOrganizationRepositoryImpl"
    participant Cursor as "OrganizationKeysetCursor"
    participant Mongo as "MongoDB"

    Caller->>Repo: buildOrganizationQuery(filter, search)
    Repo-->>Caller: base Query (status, category, contract, search criteria)
    Caller->>Repo: findOrganizationsWithCursor(query, cursor, limit, sortField, direction)
    Repo->>Cursor: parse(cursor, sortField)
    Cursor-->>Repo: sortValue, id
    Repo->>Repo: applyKeyset(query, keyset, sortField, ascending)
    Repo->>Mongo: find(query with sort and limit)
    Mongo-->>Repo: page of Organization documents
    Repo-->>Caller: List of Organization
    Caller->>Repo: countOrganizations(baseQuery)
    Repo->>Mongo: count(baseQuery)
    Mongo-->>Repo: total matching count
    Repo-->>Caller: total count
```

## How this Module is Consumed

Within the broader OpenFrame platform, organization listing and search functionality in `openframe-api-lib` (classes such as `OrganizationQueryService` and `OrganizationCommandService`) build on top of this repository layer to serve GraphQL data fetchers and REST controllers (`OrganizationDataFetcher`, `OrganizationController`) that expose organizations to the frontend. Those higher-level services are part of other libraries consumed by this repository and are outside the scope of this module's documentation.

This module's classes are packaged inside the `openframe-data-mongo-sync` artifact and are wired into Spring context automatically wherever that artifact's auto-configuration is active (any OpenFrame OSS Tenant service that depends on `com.openframe.oss:openframe-data-mongo-sync`, most notably the `openframe-api` service).
