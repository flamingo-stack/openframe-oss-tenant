# Audit Contracts

The Audit Contracts module defines the request-side value objects used to filter and sort audit log queries in the OpenFrame API service. It is a small contract layer in the `openframe-api-service-core` library and is consumed by the `openframe-api` service at runtime.

The module contains three Java types:

- `LogFilterInput`, a GraphQL-oriented filter object for narrowing log results.
- `LogSortField`, an enumeration of supported log sort fields.
- `LogSortInput`, a sort descriptor combining a field with a direction.

The implementations come from the OpenFrame OSS Library artifact `com.openframe.oss:openframe-api-service-core`, pinned by this repository at version `7.0.11`.

## Module Position

Audit Contracts belongs to the API DTO and contracts area of `openframe-api-service-core`. It describes the shape of client-supplied audit-log query options; it does not access persistence, execute queries, or define an endpoint by itself.

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Api["OpenFrame API Service"]
    Api --> Contracts["Audit Contracts"]
    Contracts --> Query["Audit Log Query Handling"]
    Query --> Store["Audit Log Persistence"]
    Library["OpenFrame OSS Library"] --> Contracts
```

The source types are supplied by the library rather than reimplemented in this repository:

- [`LogFilterInput.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogFilterInput.java)
- [`LogSortField.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogSortField.java)
- [`LogSortInput.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogSortInput.java)

## Contract Inventory

| Type | Kind | Responsibility |
| --- | --- | --- |
| `LogFilterInput` | Java class | Represents optional temporal, categorical, organizational, and device filters. |
| `LogSortField` | Java enum | Restricts sorting to the supported audit-log field set. |
| `LogSortInput` | Java class | Carries the selected sort field and sort direction. |

These types are deliberately independent of storage models. A resolver or service can translate them into repository criteria without exposing persistence-specific fields to the API boundary.

## Log Filter Input

`LogFilterInput` is a mutable DTO with Lombok-generated accessors, constructors, builder methods, `equals`, `hashCode`, and `toString`. It exposes the following fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `startDate` | `LocalDate` | Inclusive or exclusive date-bound semantics are determined by the query implementation; this DTO only carries the lower calendar-date boundary. |
| `endDate` | `LocalDate` | Carries the upper calendar-date boundary. |
| `timestampFrom` | `Instant` | Carries the lower point-in-time boundary. |
| `timestampTo` | `Instant` | Carries the upper point-in-time boundary. |
| `eventTypes` | `List<String>` | Restricts results to one or more event types. |
| `toolTypes` | `List<String>` | Restricts results to one or more tool types. |
| `severities` | `List<String>` | Restricts results to one or more severity values. |
| `organizationIds` | `List<String>` | Restricts results to one or more organizations. |
| `deviceId` | `String` | Restricts results to one device. |

### Temporal Filtering

The DTO supports two temporal representations:

- Calendar dates through `startDate` and `endDate`.
- Instants through `timestampFrom` and `timestampTo`.

The presence of both forms allows an API layer to support date-oriented user interfaces as well as precise time-window queries. The class does not document precedence when both forms are populated, nor does it enforce ordering or timezone conversion. Those decisions belong to the downstream query implementation.

```mermaid
flowchart TD
    Input["LogFilterInput"] --> DateRange["Calendar Date Range"]
    Input --> TimeRange["Instant Time Range"]
    Input --> Categories["Event, Tool, And Severity Lists"]
    Input --> Scope["Organization And Device Scope"]
    DateRange --> Criteria["Audit Query Criteria"]
    TimeRange --> Criteria
    Categories --> Criteria
    Scope --> Criteria
```

### Categorical And Scope Filtering

The list-valued fields support multi-value filtering without requiring a separate contract for each category. An implementation can interpret each list as a set of accepted values, but the DTO itself does not specify whether values are matched case-sensitively, whether duplicates are removed, or how an empty list differs from `null`.

`organizationIds` and `deviceId` provide scope constraints. The contract allows several organizations but only one device identifier, reflecting a query that may span organizations while narrowing to a specific machine when required.

## Log Sort Field

`LogSortField` currently contains one value:

| Value | Meaning |
| --- | --- |
| `TIMESTAMP` | Sort audit-log results by their timestamp. |

Because the enum is the source of the accepted field values, adding another sortable field is a contract change. Such a change should be coordinated with the GraphQL schema, query translation, persistence support, and client expectations.

## Log Sort Input

`LogSortInput` combines:

- `field`, of type `LogSortField`.
- `direction`, of type `SortDirection` from the shared API DTO package.

It uses the same Lombok-generated DTO conveniences as `LogFilterInput`: no-argument and all-argument constructors, a builder, accessors, equality methods, and a string representation.

```mermaid
classDiagram
    class LogSortInput {
        +LogSortField field
        +SortDirection direction
    }
    class LogSortField {
        <<enumeration>>
        TIMESTAMP
    }
    class SortDirection {
        <<shared contract>>
    }
    LogSortInput --> LogSortField : selects
    LogSortInput --> SortDirection : orders
```

The `SortDirection` type is imported from the shared DTO contract rather than defined in this module. This keeps direction semantics consistent with other API sorting contracts.

## Request Processing Flow

The contracts participate in request processing as data, not as an execution engine. A typical integration flow is:

```mermaid
sequenceDiagram
    participant Client as GraphQL Client
    participant Api as OpenFrame API Service
    participant Resolver as Audit Query Handler
    participant Repository as Audit Log Repository

    Client->>Api: Submit log filter and sort input
    Api->>Resolver: Bind request into contract objects
    Resolver->>Resolver: Translate filters and ordering into query criteria
    Resolver->>Repository: Execute audit log query
    Repository-->>Resolver: Return matching log records
    Resolver-->>Api: Return audit log result
    Api-->>Client: Return GraphQL response
```

The supplied classes do not establish the resolver, repository, response type, pagination behavior, or authorization policy. Those concerns are implemented elsewhere in the API service and data layers.

## Construction And Serialization

Lombok annotations provide the Java construction and data-access patterns used by the DTOs:

- `@NoArgsConstructor` supports framework-oriented instantiation.
- `@AllArgsConstructor` supports positional construction of all fields.
- `@Builder` supports readable programmatic construction.
- `@Data` generates accessors and standard value-object methods.

The fields are package-visible only through generated accessors because their declarations are private by default. No explicit validation annotations, default values, normalization, or custom serialization methods appear in the supplied source. Nullability and wire-format behavior therefore depend on the GraphQL binding and surrounding API configuration.

## Compatibility Considerations

The following behaviors are part of the observable contract surface:

1. Renaming a field changes the GraphQL input shape or its Java binding target.
2. Changing a field type can affect GraphQL scalar conversion and client payloads.
3. Adding or removing an enum value changes the accepted sorting vocabulary.
4. Changing `LogSortInput` fields affects every caller that constructs sort options.
5. Introducing validation or changing null and empty-list handling must be coordinated with query handlers and clients.

The current source defines only `TIMESTAMP` as a sort field. Consumers should not assume that event type, severity, device, or organization fields are sortable merely because they are available as filters.

## Operational Boundaries

Audit Contracts has no direct runtime configuration, persistence connection, scheduling behavior, or external network interaction. Its runtime role is limited to carrying validated or unvalidated request data between the API boundary and audit-log query handling.

For implementation work, inspect the API resolver and data-layer code that consumes these DTOs before changing field semantics. This module alone cannot establish date inclusivity, authorization filtering, pagination, sort stability, or the representation of audit-log results.

## Summary

Audit Contracts provides a compact, extensible API boundary for audit-log retrieval:

- `LogFilterInput` expresses time, category, organization, and device constraints.
- `LogSortField` defines the supported sort-field vocabulary, currently only `TIMESTAMP`.
- `LogSortInput` pairs a supported field with the shared `SortDirection` contract.

Together, the types keep GraphQL-facing query options separate from persistence details while giving the OpenFrame API service a stable structure for translating audit-log requests into repository queries.
