# Notification Repositories

The Notification Repositories module is the notification-focused portion of the synchronous MongoDB data-access layer. In the provided component set, it defines `CategoryCount`, a compact aggregation result that associates a notification category with the number of matching records.

The module is supplied by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact. This repository consumes that library at version `7.0.11`.

## Module Scope

The Notification Repositories module currently exposes one documented component:

| Component | Kind | Responsibility |
|---|---|---|
| `CategoryCount` | Java record | Carries a notification category and its aggregated count from MongoDB query results |

The module is a data-contract boundary rather than an application service. It does not contain request handling, authorization, notification delivery, or persistence orchestration in the provided source.

## Architecture Overview

`CategoryCount` sits between MongoDB aggregation output and repository consumers. MongoDB supplies an aggregation row, Spring Data MongoDB maps the `_id` field to `NotificationCategory`, and the record preserves the category and count as a typed result.

```mermaid
flowchart LR
    MongoDB["MongoDB aggregation"] -->|"_id and count"| Mapping["Spring Data MongoDB mapping"]
    Mapping --> CategoryCount["CategoryCount record"]
    CategoryCount --> Consumers["Repository consumers"]
```

### Dependency Relationships

The component has two direct dependencies visible in its source:

- `NotificationCategory` supplies the domain type for the category field.
- Spring Data MongoDB's `@Field` annotation declares the persisted field name used for mapping.

```mermaid
flowchart TD
    CategoryCount["CategoryCount"] --> NotificationCategory["NotificationCategory"]
    CategoryCount --> FieldAnnotation["Spring Data MongoDB @Field"]
    FieldAnnotation --> MongoMapping["MongoDB field mapping"]
```

The source file is maintained in the OpenFrame OSS Library:

- [`CategoryCount.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/notification/CategoryCount.java)

## CategoryCount

`CategoryCount` is a Java record in the `com.openframe.data.repository.notification` package:

```java
public record CategoryCount(
        @Field("_id") NotificationCategory category,
        long count) {
}
```

### Fields

| Field | Type | Mapping | Meaning |
|---|---|---|---|
| `category` | `NotificationCategory` | `@Field("_id")` | The notification category represented by the aggregation group key |
| `count` | `long` | Default record property mapping | The number of notification records in that category |

The `_id` mapping is significant because MongoDB aggregation stages commonly place the grouping key in `_id`. The annotation tells Spring Data MongoDB to read that key into the record's `category` component instead of requiring a field named `category` in the aggregation result.

### Record Semantics

As a Java record, `CategoryCount` provides:

- An immutable pair of values: `category` and `count`.
- A canonical constructor accepting the category and count.
- Accessors named `category()` and `count()`.
- Value-based `equals`, `hashCode`, and `toString` implementations.

The record does not validate the count or transform the category. Those concerns remain with the aggregation query and the domain model represented by `NotificationCategory`.

## Data Flow

The expected data flow is an aggregation grouped by notification category. The grouping key is returned by MongoDB as `_id`, while the aggregation count is mapped to `count`.

```mermaid
flowchart TD
    Notifications["Notification documents"] --> Group["Group by notification category"]
    Group --> AggregationRow["Aggregation row"]
    AggregationRow --> CategoryField["_id mapped to category"]
    AggregationRow --> CountField["count mapped to count"]
    CategoryField --> Result["CategoryCount"]
    CountField --> Result
```

A conceptual aggregation result has the following shape:

```json
{
  "_id": "CATEGORY_VALUE",
  "count": 12
}
```

The concrete serialized representation of `NotificationCategory` depends on that domain type and the configured MongoDB converters. The provided `CategoryCount` source establishes the `_id` mapping but does not define the category values or conversion rules.

## Repository Interaction

The component is designed to be returned by notification repository queries that calculate category totals. The provided module tree also identifies a separate notification repository implementation module containing custom repository implementations. Because those implementation sources were not included in the core component set, this document limits the confirmed contract to the aggregation result represented by `CategoryCount`.

```mermaid
sequenceDiagram
    participant Repository as Notification repository
    participant Mongo as MongoDB
    participant Mapper as Spring Data MongoDB
    participant Consumer as Application consumer
    Repository->>Mongo: Execute category-count aggregation
    Mongo-->>Mapper: Return rows with _id and count
    Mapper-->>Repository: Map rows to CategoryCount
    Repository-->>Consumer: Return typed category totals
```

## Processing Responsibilities

### Responsibilities of This Module

- Define the typed result shape for category-count aggregation data.
- Map MongoDB's `_id` aggregation field to a notification category.
- Preserve the aggregate count as a `long` value.
- Provide an immutable value object suitable for repository results and downstream processing.

### Responsibilities Outside This Module

- Constructing the MongoDB aggregation pipeline.
- Selecting notification records and applying filters.
- Defining notification categories.
- Handling tenant or user authorization.
- Delivering notifications through email, push, or other channels.
- Translating repository results into API or UI DTOs.

## Persistence And Mapping Considerations

The `@Field("_id")` annotation couples the result contract to the conventional MongoDB aggregation-group key. Any query that produces `CategoryCount` results must preserve that shape or provide an equivalent mapping configuration.

When changing the aggregation pipeline, maintain these compatibility requirements:

1. Keep the grouping key in `_id`, or update the mapping annotation and all consumers together.
2. Keep the count value numeric and compatible with Java's `long` type.
3. Ensure the grouping key can be converted to `NotificationCategory`.
4. Preserve the record's field order when using its canonical constructor directly: category first, count second.

## Failure And Edge Cases

The record itself contains no failure handling. Operational behavior is determined by the repository query and the MongoDB mapping layer.

Relevant cases include:

- An empty aggregation result produces no `CategoryCount` instances.
- A missing or incompatible `_id` value can prevent category mapping.
- A missing or nonnumeric count can prevent result conversion.
- A large aggregate remains representable within `long` unless the count exceeds the Java range.
- Unknown category values require compatible `NotificationCategory` conversion behavior.

## Testing Guidance

Tests for repository behavior should verify the mapping contract rather than the record's generated methods alone. Useful scenarios include:

- A row with a valid `_id` maps to the expected `NotificationCategory`.
- The aggregation count is preserved without truncation.
- Multiple category rows produce independent `CategoryCount` values.
- An empty result is handled as an empty collection by the repository layer.
- Invalid category or count values produce the expected mapping failure.

## Maintenance Notes

`CategoryCount` is a small but important boundary object: its `_id` annotation encodes the shape of MongoDB aggregation output. Changes to the notification aggregation pipeline, `NotificationCategory`, or MongoDB conversion configuration should be reviewed together with this record's mapping contract.

For implementation details beyond this result type, consult the notification repository implementation sources in the OpenFrame OSS Library and the repository-specific tests that exercise notification aggregation behavior.
