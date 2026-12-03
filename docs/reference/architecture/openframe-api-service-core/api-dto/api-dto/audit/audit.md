# Audit

The Audit sub-module defines GraphQL input DTOs for filtering and sorting log records. It is provided by `com.openframe.oss:openframe-api-service-core:7.0.11` and consumed by the `openframe-api` service.

## Components

- `LogFilterInput` carries optional `LocalDate` bounds (`startDate`, `endDate`), `Instant` bounds (`timestampFrom`, `timestampTo`), event types, tool types, severities, organization IDs, and a device ID. It uses Lombok `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`.
- `LogSortField` currently exposes `TIMESTAMP` as the only log sort field.
- `LogSortInput` combines `LogSortField` with the shared `SortDirection` type.

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Inputs["Log Filter and Sort Inputs"]
    Inputs --> Query["Log Query Processing"]
    Query --> Results["Log Results"]
```

The DTOs carry criteria only. They do not enforce date-range semantics, query records, authorize organization access, or define response mapping. Empty values, precedence between date and instant ranges, and multi-value matching semantics belong to the consuming API and data layers.

## Source Files

- [LogFilterInput.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogFilterInput.java)
- [LogSortField.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogSortField.java)
- [LogSortInput.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogSortInput.java)
