# Organization

The Organization module defines the typed sorting vocabulary used by the Organizations GraphQL query. Its current implementation is intentionally small: the `OrganizationSortField` enum exposes `LAST_ACTIVITY` as the canonical sortable field.

This module belongs to the OpenFrame API service DTO layer and is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-api-service-core` version `7.0.11`. In this tenant, that library code is assembled into the `openframe-api` service.

## Purpose

The Organization module provides a stable, compile-time-safe representation of organization sorting options. It keeps the GraphQL-facing contract explicit instead of accepting arbitrary field names, while leaving room for additional sortable fields in future releases.

The module does not contain organization persistence, query execution, authorization, or transport logic. Those responsibilities remain outside this DTO-level enum and are implemented by the consuming API and data layers.

## Module Location

The source definition is located in the upstream OpenFrame OSS Library:

- [OrganizationSortField.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/organization/OrganizationSortField.java)

The Java package is `com.openframe.api.dto.organization`.

## Architecture Overview

The Organization module sits at the boundary between the API contract and the services that interpret organization queries. The enum itself only describes a permitted sort field; downstream components are responsible for applying that choice to a query.

```mermaid
flowchart LR
    Client["GraphQL client"] --> Api["OpenFrame API service"]
    Api --> Dto["Organization DTO layer"]
    Dto --> SortField["OrganizationSortField"]
    SortField --> Query["Organization query handling"]
    Query --> Data["Organization data access"]
```

The diagram shows a conceptual flow based on the module's declared role. `OrganizationSortField` does not perform the query or access data directly.

## Core Component

### OrganizationSortField

`OrganizationSortField` is a Java enum in the `com.openframe.api.dto.organization` package.

| Value | Meaning |
| --- | --- |
| `LAST_ACTIVITY` | Sort organizations by the canonical last-activity timestamp. |

The source documentation describes this as the currently supported sortable field for the `organizations` query. The enum provides a typed and future-proof GraphQL surface: callers select a known value rather than passing an unconstrained string.

## Data Flow

A typical request path using this module has four conceptual stages:

1. A client requests organizations and supplies a supported sort option.
2. The API layer maps the request into its organization query model.
3. `OrganizationSortField.LAST_ACTIVITY` identifies the requested ordering dimension.
4. Organization query and persistence components apply the ordering to the returned data.

```mermaid
sequenceDiagram
    participant Client as GraphQL client
    participant Api as OpenFrame API
    participant Enum as OrganizationSortField
    participant Query as Organization query
    participant Store as Organization data store
    Client->>Api: Request organizations with sort field
    Api->>Enum: Resolve typed sort value
    Enum-->>Api: LAST_ACTIVITY
    Api->>Query: Build organization query
    Query->>Store: Apply last-activity ordering
    Store-->>Query: Ordered organizations
    Query-->>Api: Organization results
    Api-->>Client: GraphQL response
```

The enum does not validate timestamps, compare records, or issue database operations. It supplies the symbolic sort selection used by the surrounding request-processing pipeline.

## Component Relationships

The supplied module tree places the Organization DTO beside other API DTO groups, including audit, force-update, invitation, OAuth, and OpenID Connect types. At the broader service level, the API service also includes controllers, data fetchers, data loaders, configuration, validation, relay logic, and domain services.

The relationship is best understood as a contract dependency:

```mermaid
flowchart TD
    Contract["Organizations GraphQL contract"] --> SortInput["Organization sort input"]
    SortInput --> SortField["OrganizationSortField"]
    SortField --> Resolver["API resolver or data fetcher"]
    Resolver --> Domain["Organization domain handling"]
    Domain --> Repository["Organization repository"]
```

Only `OrganizationSortField` is included in the provided core components. The resolver, domain, and repository nodes represent surrounding layers identified by the module tree, not implementations contained in this module.

## Dependency and Packaging Context

The tenant consumes the OpenFrame OSS Library's API service core at version `7.0.11`. The relevant library artifact supplies the Organization DTO definition, and the tenant's `openframe-api` service runs the assembled API functionality.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] --> ApiService["openframe-api service"]
    ApiService --> Library["OpenFrame OSS Library"]
    Library --> Artifact["openframe-api-service-core 7.0.11"]
    Artifact --> Organization["OrganizationSortField"]
```

The enum is therefore versioned and released with the upstream library artifact rather than as an independently published tenant component.

## Supported Behavior

The current behavior is deliberately narrow:

- The supported organization sort field is `LAST_ACTIVITY`.
- The enum gives callers a finite set of legal values.
- The enum is suitable for use by typed API request and resolver code.
- The enum does not define ascending or descending direction. Direction, if supported by the wider query contract, is represented elsewhere.
- The enum does not define organization filters, pagination, projection, authorization, or persistence behavior.

No additional sort fields should be assumed unless they are added to the upstream enum and propagated through the consuming API contract.

## Extension Guidance

When adding another sortable organization field, update the enum in the upstream library and review every consumer that translates the enum into query behavior. In particular, confirm that:

1. The GraphQL schema or request DTO exposes the new value.
2. Resolver or data-fetcher logic maps the value to a known domain field.
3. The organization data-access implementation can apply the ordering safely.
4. API documentation and compatibility tests reflect the new contract.
5. Unsupported or unknown values remain rejected at the API boundary.

Avoid accepting raw client-provided database field names as a substitute for extending the enum. The typed enum is the contract boundary that limits sorting to explicitly supported fields.

## Operational Considerations

`OrganizationSortField` has no runtime configuration, external endpoint, scheduled process, or direct datasource connection. Operational behavior comes from the API and persistence layers that consume it. Changes to this enum can still affect API compatibility because clients may serialize enum names into requests.

When deploying a version that changes the enum, verify compatibility between the API service, schema metadata, and clients that issue organization queries.

## Testing Considerations

Tests for this module should focus on contract and mapping behavior:

- Confirm that `LAST_ACTIVITY` is accepted wherever organization sorting is supported.
- Confirm that the value maps to the canonical last-activity field.
- Confirm that unsupported values are rejected or handled according to the API contract.
- Confirm that sorting direction and pagination behavior remain independent of the enum unless explicitly coupled by the surrounding request model.

Because the provided component is a declaration-only enum, persistence integration and GraphQL request tests belong to the consuming API and data-access layers.

## Summary

The Organization module is a focused API DTO component. `OrganizationSortField` currently exposes one legal organization sort key, `LAST_ACTIVITY`, giving the Organizations query a typed and extensible sorting contract. Query execution, authorization, data retrieval, and persistence are intentionally delegated to the surrounding OpenFrame API service layers.
