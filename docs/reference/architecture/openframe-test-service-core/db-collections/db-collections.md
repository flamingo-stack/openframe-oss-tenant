# Db Collections

## Overview

The Db Collections module provides small, synchronous MongoDB access helpers used by the OpenFrame test service. It centralizes collection names, BSON filter construction, and conversion of MongoDB documents into strongly typed test data objects.

The module contains two collection facades:

- `OrganizationsCollection` reads organization documents from the `organizations` collection.
- `TenantsCollection` reads tenant documents from the `tenants` collection.

Both classes obtain typed MongoDB collections through the shared `MongoDB.getCollection` helper. The helper and the DTO definitions are outside the supplied Db Collections component set, so this document describes their observable contract from the collection callers.

## Module Location And Ownership

The implementation is supplied by the OpenFrame OSS Library test-service artifact and is consumed by this repository's OpenFrame test service.

- Artifact: `com.openframe.oss:openframe-test-service-core`
- Upstream version recorded for this repository: `7.0.11`
- Package: `com.openframe.test.data.db.collections`
- Source repository: [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- Source revision in the supplied component headers: `7a569d782b661df3a80986fb78063b66ec1c244b`

The source files documented here are [OrganizationsCollection.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/db/collections/OrganizationsCollection.java) and [TenantsCollection.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/db/collections/TenantsCollection.java).

## Architecture Overview

Db Collections is a thin data-access layer. It does not manage connections, transactions, serialization configuration, or lifecycle state. Instead, each static method builds a MongoDB filter, requests a typed collection, and returns the first matching document or a derived list of identifiers.

```mermaid
flowchart LR
    Caller["OpenFrame Test Service"] --> Collections["Db Collections"]
    Collections --> MongoHelper["MongoDB.getCollection"]
    MongoHelper --> Mongo["MongoDB"]
    Collections --> OrganizationDto["Organization DTO"]
    Collections --> TenantDto["Tenant DTO"]
    Mongo --> Organizations["organizations collection"]
    Mongo --> Tenants["tenants collection"]
    Organizations --> OrganizationDto
    Tenants --> TenantDto
```

### Design Characteristics

- **Static facade methods:** Callers do not instantiate collection classes.
- **Typed collection access:** MongoDB documents are requested as `Organization` or `Tenant` objects.
- **First-match semantics:** Single-object queries call `first()`, so no-match behavior is represented by the MongoDB driver's nullable result.
- **Filter composition:** Organization lookup can combine multiple equality predicates with `Filters.and`.
- **Collection-name ownership:** The collection facades keep the physical MongoDB collection names close to the query methods.
- **Read-only scope:** The supplied classes expose no insert, update, delete, or transaction operations.

## Query Flow

```mermaid
sequenceDiagram
    participant Test as "Test or Fixture"
    participant Facade as "Collection Facade"
    participant Helper as "MongoDB Helper"
    participant Driver as "MongoDB Driver"
    participant Store as "MongoDB Collection"

    Test->>Facade: Invoke static finder
    Facade->>Helper: Request typed collection
    Helper->>Driver: Resolve collection handle
    Driver->>Store: Execute equality filter
    Store-->>Driver: First matching document
    Driver-->>Helper: Typed DTO result
    Helper-->>Facade: Organization or Tenant
    Facade-->>Test: Result or null
```

## Organizations Collection

`OrganizationsCollection` provides three static read operations over the MongoDB collection named `organizations`. Results are mapped to `com.openframe.test.data.dto.organization.Organization`.

### Find Organization By Identifier

`findOrganization(String id)` converts the supplied string into a BSON `ObjectId`, applies an equality filter against `_id`, and returns the first matching organization.

Behavior:

1. The input string is parsed as an `ObjectId`.
2. The query applies `Filters.eq("_id", new ObjectId(id))`.
3. The typed `organizations` collection is queried.
4. The first result is returned.

The identifier must be a valid MongoDB ObjectId string. Invalid input fails during ObjectId construction rather than becoming a no-match query. If the identifier is valid but no document matches, the driver's `first()` result is returned as `null`.

### Find Organization By Deletion And Default Flags

`findOrganization(boolean deleted, boolean isDefault)` applies two equality predicates:

- `deleted` must equal the supplied `deleted` argument.
- `isDefault` must equal the supplied `isDefault` argument.

The predicates are combined with `Filters.and`, and the first matching organization is returned. This method is useful for selecting an organization by lifecycle state and default-organization status without exposing filter construction to callers.

### Find Organization Identifiers By Deletion State

`findOrganizationIds(boolean deleted)` queries all organizations whose `deleted` field equals the supplied flag. Matching documents are collected into an in-memory list, and each document is mapped through `Organization::getId`.

The method returns a `List<String>` of organization identifiers rather than the complete DTOs. An empty query result produces an empty list. Because the method materializes all matches before mapping them, callers should use it with an expected result set appropriate for an in-memory test fixture operation.

## Tenants Collection

`TenantsCollection` provides two static read operations over the MongoDB collection named `tenants`. Results are mapped to `com.openframe.test.data.dto.tenant.Tenant`.

### Find Tenant By Domain

`findTenantByDomain(String domain)` is a named convenience method that delegates to `findTenant("domain", domain)`. It provides the domain-oriented API expected by callers while keeping the actual equality-query implementation in one method.

### Find Tenant By Arbitrary Field

`findTenant(String field, String value)` applies an equality filter for the supplied field and value, then returns the first matching tenant.

This method supports lookup fields beyond `domain`, but it also means the caller controls the field name. The method does not validate or whitelist field names in the supplied implementation. No-match behavior follows the MongoDB driver's `first()` contract and returns `null` when no tenant matches.

## Component Responsibilities

| Component | Responsibility | Data source | Result |
| --- | --- | --- | --- |
| `OrganizationsCollection` | Query organizations by ObjectId, flags, or deletion state | `organizations` | `Organization` or organization ID list |
| `TenantsCollection` | Query tenants by domain or an equality field/value pair | `tenants` | `Tenant` |
| `MongoDB.getCollection` | Provide a typed MongoDB collection handle | Shared MongoDB configuration | MongoDB collection wrapper |
| `Organization` | Represent an organization document and expose its identifier | Organization DTO package | Typed document |
| `Tenant` | Represent a tenant document | Tenant DTO package | Typed document |

## Data And Error Semantics

### Missing Documents

The single-document methods use MongoDB driver's `first()` operation. A missing organization or tenant therefore produces `null`; callers must handle that possibility when a fixture assumes the document exists.

`findOrganizationIds` differs by returning an empty list when no organizations match.

### Invalid Organization Identifiers

`findOrganization(String id)` constructs an `ObjectId` directly. A malformed identifier is rejected while constructing the filter. The method does not convert malformed input into a nullable result.

### Query Ordering

The supplied methods do not specify a sort order. If multiple documents satisfy a filter, `first()` returns the first document selected by the MongoDB driver and database query plan. Callers requiring a specific document should use a sufficiently selective predicate or add ordering in a separate data-access implementation.

### Read Consistency And Transactions

No transaction, session, retry, or explicit consistency option is configured in these classes. Those concerns, along with connection management, are delegated to the shared MongoDB helper and the surrounding test-service runtime.

## Usage Guidance

Use `OrganizationsCollection` when a test needs an organization fixture selected by identifier or by the `deleted` and `isDefault` flags. Use `findOrganizationIds` when a test needs only identifiers and does not need to deserialize or retain complete organization objects.

Use `TenantsCollection.findTenantByDomain` for the common domain lookup. Use `findTenant` for another exact equality lookup when the field name is known and appropriate for the test scenario.

Callers should treat returned DTOs as read results. The supplied collection facades do not provide persistence methods for modifying the database, so setup and cleanup must be supplied by other test infrastructure or database fixtures.

## Dependencies And Boundaries

The module depends on:

- The MongoDB Java driver's `Filters` API for equality and conjunction filters.
- BSON `ObjectId` for organization identifier queries.
- The shared `MongoDB.getCollection` helper for typed collection access.
- The `Organization` and `Tenant` DTO types for document mapping.
- Java collection and stream utilities for organization identifier projection.

The module does not define:

- MongoDB connection configuration or client lifecycle.
- DTO field mappings.
- Schema creation or migration.
- Writes, updates, deletes, or transactions.
- Query retries, pagination, sorting, or caching.

## Maintenance Considerations

When changing a collection name or DTO type, update the corresponding facade and verify every fixture that relies on that collection. When adding a finder, preserve the existing typed-collection pattern and document whether the method returns `null` or an empty collection for no matches.

For organization lookups, retain the distinction between MongoDB ObjectId queries and string-field queries. For tenant lookups, treat caller-provided field names carefully because the current generic method intentionally does not constrain them.

## Summary

Db Collections is a deliberately small read abstraction for OpenFrame test data. `OrganizationsCollection` supports ObjectId and flag-based organization queries plus identifier projection, while `TenantsCollection` supports domain and generic equality lookups. Both facades delegate database access and object mapping to shared infrastructure, keeping test-facing query code concise while preserving MongoDB's first-result and missing-result semantics.
