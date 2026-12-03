# Db Collections

## Overview

The Db Collections module is a small Java data-access layer in the OpenFrame test-service core. It provides focused MongoDB lookup helpers for two tenant-scoped domain collections:

- `OrganizationsCollection` reads organization documents and exposes lookups by identifier and lifecycle/default flags.
- `TenantsCollection` reads tenant documents and exposes lookups by domain or another caller-selected field.

The implementation belongs to the OpenFrame OSS Library artifact `com.openframe.oss:openframe-test-service-core` and is executed by this repository's `openframe/services/openframe-test` service. The source files are maintained in the library repository rather than this repository.

## Purpose And Scope

Db Collections centralizes the MongoDB collection names, BSON filters, and DTO mappings used by test-service flows. Its methods return domain DTOs or identifiers instead of exposing MongoDB collection configuration to callers.

The module is intentionally narrow:

- It performs synchronous MongoDB reads.
- It returns the first matching document for single-record queries.
- It maps organization documents to identifiers for bulk organization selection.
- It does not create, update, or delete documents.
- It does not define connection settings; those are supplied by the shared `MongoDB.getCollection` infrastructure.

## Architecture Overview

```mermaid
flowchart LR
    TestFlow["OpenFrame Test Flow"] --> OrgCollection["OrganizationsCollection"]
    TestFlow --> TenantCollection["TenantsCollection"]
    OrgCollection --> MongoHelper["MongoDB.getCollection"]
    TenantCollection --> MongoHelper
    MongoHelper --> Organizations["organizations collection"]
    MongoHelper --> Tenants["tenants collection"]
    Organizations --> OrganizationDto["Organization DTO"]
    Tenants --> TenantDto["Tenant DTO"]
```

Both collection helpers use the same static MongoDB access boundary. The helper selects a named collection and DTO type, applies a MongoDB `Filters` predicate, and reads either the first match or all matching organizations.

## Component Responsibilities

### Organizations Collection

Source: [OrganizationsCollection.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/db/collections/OrganizationsCollection.java)

`OrganizationsCollection` targets the `organizations` MongoDB collection and maps documents to `Organization` DTOs.

| Operation | Query behavior | Result |
| --- | --- | --- |
| `findOrganization(String id)` | Matches `_id` after converting the supplied text to a BSON `ObjectId`. | The first matching `Organization`, or `null` when no document matches. |
| `findOrganization(boolean deleted, boolean isDefault)` | Requires both `deleted` and `isDefault` to equal the supplied flags. | The first matching `Organization`, or `null` when no document matches. |
| `findOrganizationIds(boolean deleted)` | Matches the `deleted` flag, reads all matching organizations, and maps each DTO through `Organization::getId`. | A list of organization identifiers, which may be empty. |

The identifier overload assumes that the input is a valid MongoDB ObjectId string. ObjectId parsing is performed before the query is sent and can therefore fail for malformed input.

### Tenants Collection

Source: [TenantsCollection.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/db/collections/TenantsCollection.java)

`TenantsCollection` targets the `tenants` MongoDB collection and maps documents to `Tenant` DTOs.

| Operation | Query behavior | Result |
| --- | --- | --- |
| `findTenantByDomain(String domain)` | Delegates to `findTenant("domain", domain)`. | The first tenant whose `domain` equals the supplied value, or `null`. |
| `findTenant(String field, String value)` | Builds an equality filter for the caller-provided field and value. | The first matching `Tenant`, or `null`. |

The generic field lookup supports test scenarios that need a tenant lookup key other than `domain`. The field name is passed directly to the MongoDB equality filter, so callers should provide a valid persisted document field.

## Query Flow

```mermaid
flowchart TD
    Start["Caller requests a database lookup"] --> Select["Select collection helper"]
    Select --> OrganizationDecision{"Organization lookup?"}
    OrganizationDecision -->|"Yes"| OrganizationFilter["Build organization filter"]
    OrganizationDecision -->|"No"| TenantFilter["Build tenant equality filter"]
    OrganizationFilter --> OrganizationRead["Read first match or all matches"]
    TenantFilter --> TenantRead["Read first tenant match"]
    OrganizationRead --> OrganizationResult["Return Organization or identifier list"]
    TenantRead --> TenantResult["Return Tenant or null"]
```

For single-record operations, the MongoDB driver `first()` behavior means that no match is represented by `null`. The bulk organization operation materializes matching documents into a list and then transforms that list into identifiers.

## Dependencies And Integration

The module relies on the following types and infrastructure:

- MongoDB Java driver filter builders, specifically `Filters.eq` and `Filters.and`.
- BSON `ObjectId` for organization `_id` queries.
- `Organization` and `Tenant` DTOs from the test-service data model.
- The shared static `MongoDB.getCollection` helper for typed collection access.

The module does not own MongoDB connection lifecycle, database selection, serialization configuration, indexes, or retry policy. Those concerns remain in the shared database infrastructure and the surrounding test-service runtime.

## Data And Error Semantics

- Single-record methods return the first matching document and do not signal absence with an exception.
- `findOrganizationIds` returns an empty list when the `deleted` filter matches no documents.
- `findOrganization(String id)` requires a valid ObjectId-formatted string; invalid input is not normalized by this module.
- Filter values are exact equality values. The module does not perform case-insensitive matching, partial matching, pagination, sorting, or explicit uniqueness checks.
- If multiple documents satisfy a single-record filter, the underlying MongoDB driver's natural first-document behavior determines which document is returned.

## Operational Considerations

Because these helpers are synchronous and static, callers should use them within the execution model expected by the test-service core. Database availability, credentials, timeouts, and collection indexes are external configuration and infrastructure concerns.

When adding a lookup, preserve the existing separation between collection selection and query construction. Prefer a narrowly named method for a common test scenario, and keep the DTO type passed to `getCollection` aligned with the collection's document shape.

## Source And Ownership

Db Collections is consumed from the OpenFrame OSS Library at version `7.0.11`, as recorded for the `openframe-test-service-core` dependency in the repository ecosystem metadata. The linked source files identify the library repository and commit used for the implementation documented here.
