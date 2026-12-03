# Audit

The Audit module defines the GraphQL-facing input types used to filter and sort log records in the OpenFrame API service. It is implemented by the OpenFrame OSS Library and consumed at runtime by the `openframe-api` service in this repository.

The module is intentionally small and declarative: it carries client-supplied query criteria and does not fetch data, apply filtering, perform authorization, or persist audit records itself.

## Purpose And Scope

Audit provides three DTOs in the `com.openframe.api.dto.audit` package:

- `LogFilterInput` groups optional date, timestamp, categorical, organization, and device criteria.
- `LogSortField` defines the supported log sort field, currently `TIMESTAMP`.
- `LogSortInput` combines a sort field with a shared `SortDirection` value.

These types form the input boundary for log queries. The API and data-access layers interpret the values after GraphQL request binding; those layers are outside the supplied Audit components.

## Module Location And Ownership

| Item | Value |
| --- | --- |
| Package | `com.openframe.api.dto.audit` |
| Upstream artifact | `com.openframe.oss:openframe-api-service-core` |
| Pinned dependency version | `7.0.11` |
| Runtime service | `openframe-api` |
| Source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) |
| Source revision in the supplied files | `7a569d782b661df3a80986fb78063b66ec1c244b` |

The source files are maintained in the library repository rather than in the tenant repository. The runtime service assembles the library artifact into the API application.

## Architecture Overview

Audit sits at the API input boundary. A GraphQL client supplies filter and sort arguments, GraphQL binding materializes the DTOs, and downstream API components use the resulting criteria to construct the log query. The supplied DTOs do not define the resolver, mapper, repository, or response model.

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Binding["GraphQL Request Binding"]
    Binding --> Filter["LogFilterInput"]
    Binding --> Sort["LogSortInput"]
    Sort --> Field["LogSortField"]
    Sort --> Direction["SortDirection"]
    Filter --> Query["Log Query Processing"]
    Sort --> Query
    Query --> Results["Log Results"]
```

## Components

### Log Filter Input

`LogFilterInput` is a Lombok-backed mutable input DTO with builder support, a no-argument constructor, and an all-argument constructor. Its fields are:

| Field | Type | Role |
| --- | --- | --- |
| `startDate` | `LocalDate` | Calendar-date lower bound for a log query. |
| `endDate` | `LocalDate` | Calendar-date upper bound for a log query. |
| `timestampFrom` | `Instant` | Instant-based lower bound for a log query. |
| `timestampTo` | `Instant` | Instant-based upper bound for a log query. |
| `eventTypes` | `List<String>` | Restricts results to selected event types. |
| `toolTypes` | `List<String>` | Restricts results to selected tool types. |
| `severities` | `List<String>` | Restricts results to selected severity values. |
| `organizationIds` | `List<String>` | Restricts results to selected organizations. |
| `deviceId` | `String` | Restricts results to one device. |

The class does not declare validation annotations, default values, normalization, or filtering logic. Consequently, interpretation of omitted values, date inclusivity, conflicting date and timestamp ranges, and empty lists belongs to the downstream API and query layers.

### Log Sort Field

`LogSortField` is an enum with one supported value:

- `TIMESTAMP` — identifies the log timestamp as the sortable field.

Adding another value changes the public GraphQL input vocabulary and must be coordinated with the query implementation that consumes it.

### Log Sort Input

`LogSortInput` contains:

- `field`, typed as `LogSortField`.
- `direction`, typed as the shared `SortDirection` enum from `com.openframe.api.dto.shared`.

Like `LogFilterInput`, it uses Lombok to provide data accessors, builder support, and both no-argument and all-argument construction. It does not select a default field or direction.

## Component Relationships

```mermaid
classDiagram
    class LogFilterInput {
        +LocalDate startDate
        +LocalDate endDate
        +Instant timestampFrom
        +Instant timestampTo
        +List~String~ eventTypes
        +List~String~ toolTypes
        +List~String~ severities
        +List~String~ organizationIds
        +String deviceId
    }
    class LogSortInput {
        +LogSortField field
        +SortDirection direction
    }
    class LogSortField {
        <<enumeration>>
        TIMESTAMP
    }
    class SortDirection {
        <<shared enumeration>>
    }
    LogSortInput --> LogSortField : selects
    LogSortInput --> SortDirection : uses
```

`LogFilterInput` and `LogSortInput` are independent input objects. They can be supplied together by a log query, but neither DTO contains the other. `LogSortInput` depends on the audit-specific `LogSortField` and on the shared sorting abstraction.

## Query Data Flow

The following flow describes the responsibility boundary represented by the supplied types. It does not imply a specific resolver or repository method name.

```mermaid
sequenceDiagram
    participant Client as GraphQL Client
    participant API as OpenFrame API
    participant DTO as Audit Input DTOs
    participant Query as Log Query Layer
    participant Store as Log Data Store
    Client->>API: Submit log query with filter and sort arguments
    API->>DTO: Bind arguments to LogFilterInput and LogSortInput
    DTO-->>API: Provide typed criteria
    API->>Query: Pass filter and sort criteria
    Query->>Store: Execute log lookup
    Store-->>Query: Return matching records
    Query-->>API: Return query results
    API-->>Client: Return GraphQL response
```

## Filtering Model

The filter DTO supports two kinds of temporal criteria:

1. Calendar dates through `startDate` and `endDate`.
2. Absolute instants through `timestampFrom` and `timestampTo`.

It also supports multi-value selection for event type, tool type, severity, and organization identifiers, plus a single-device restriction. These fields provide a transport shape; the supplied code does not specify whether multiple values are combined with OR semantics, whether categories are case-sensitive, or how date-only values are converted to instants.

A consumer should therefore treat the DTO as an input contract and consult the API/query implementation for operational semantics rather than inferring them from the field names alone.

## Sorting Model

Sorting is represented separately from filtering:

```mermaid
flowchart TD
    Request["Log Query Request"] --> FilterInput["Optional LogFilterInput"]
    Request --> SortInput["Optional LogSortInput"]
    SortInput --> SortField["LogSortField.TIMESTAMP"]
    SortInput --> SortDirection["Shared SortDirection"]
    FilterInput --> Criteria["Combined Query Criteria"]
    SortField --> Criteria
    SortDirection --> Criteria
    Criteria --> Execution["Log Query Execution"]
```

The current enum means timestamp is the only explicitly supported sort field in this module. Direction is delegated to the shared `SortDirection` type, so this module does not duplicate ascending or descending definitions.

## Construction And Binding Characteristics

Both input classes expose the following generated construction patterns through Lombok:

- A no-argument constructor for framework binding.
- An all-argument constructor for direct construction.
- A builder for programmatic assembly.
- Getters and setters through `@Data`.
- Value-based utility methods generated by `@Data`, including `equals`, `hashCode`, and `toString`.

`LogFilterInput` additionally uses `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`; `LogSortInput` uses the same Lombok construction pattern. The enum requires no construction and exposes only its declared constant.

## Integration Boundaries

Audit participates in the following boundaries:

| Boundary | Audit Responsibility | Responsibility Outside Audit |
| --- | --- | --- |
| GraphQL input binding | Supplies Java input shapes and enum vocabulary. | Binding, schema generation, and request error handling. |
| Query construction | Carries filtering and sorting criteria. | Translating criteria into database predicates and ordering. |
| Data access | None. | Reading log records from the persistence layer. |
| Security and tenancy | Carries organization and device criteria as values. | Authentication, authorization, tenant enforcement, and policy checks. |
| Response generation | None. | Mapping stored log records to GraphQL responses. |

The `organizationIds` and `deviceId` fields should not be treated as an authorization mechanism. They express query criteria; access control must be enforced by the API and service layers.

## Operational Considerations

### Date And Time Handling

`LocalDate` has no time zone, while `Instant` represents an absolute point in time. A consumer that accepts both forms must define the conversion and precedence rules at the query layer. The DTO itself intentionally preserves the distinction.

### Null And Empty Values

All fields are nullable by construction. The supplied classes do not distinguish between an omitted value and an explicitly empty collection. Query processing should establish the intended behavior before exposing these inputs as a stable client contract.

### Extending Sort Fields

To add a sortable field, the enum must be expanded and the downstream query implementation must recognize the new value. GraphQL schema consumers may also need updates because enum values are part of the externally visible input contract.

## Testing And Verification Surface

The supplied component code contains DTO definitions only. Verification should therefore cover the integration points that consume them, including:

- GraphQL binding for each filter field and sort input.
- Serialization and schema exposure of `TIMESTAMP`.
- Date-only and instant-based range behavior.
- Multi-value filter behavior.
- Ascending and descending handling through `SortDirection`.
- Empty, null, and conflicting criteria.
- Organization and device scoping enforced independently of client-provided filters.

The source graph identifies tests for `LogSortField` in the OpenFrame OSS Library, including `LogDataFetcherTest` and `GraphQLLogMapperTest`. Those tests belong to the upstream library and are not duplicated here.

## Source References

- [`LogFilterInput.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogFilterInput.java)
- [`LogSortField.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogSortField.java)
- [`LogSortInput.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogSortInput.java)

## Summary

Audit is the typed query-input boundary for log filtering and timestamp sorting. `LogFilterInput` carries optional temporal, categorical, organization, and device criteria; `LogSortInput` carries a sort field and shared direction; and `LogSortField` currently limits sorting to `TIMESTAMP`. The module contains no persistence or business logic, so correctness depends on the API and query layers consistently interpreting these values and enforcing authorization independently.
