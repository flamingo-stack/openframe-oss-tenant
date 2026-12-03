# Timetracking Dto

The Timetracking Dto module defines the test-service representation of a time-entry connection edge. Its single model, `TimeEntryEdge`, wraps a `TimeEntry` node with a cursor so test code can represent paginated or connection-style time-tracking results without coupling the test layer to a larger response object.

The implementation is supplied by the OpenFrame OSS Library through the `openframe-test-service-core` artifact. This documentation describes the component included in the module tree and the behavior visible from its source.

## Module Scope

| Property | Value |
| --- | --- |
| Display name | Timetracking Dto |
| Package | `com.openframe.test.data.dto.timetracking` |
| Component count | 1 |
| Component | `TimeEntryEdge` |
| Supplying artifact | `com.openframe.oss:openframe-test-service-core` |
| Source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) |
| Source file | [TimeEntryEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/timetracking/TimeEntryEdge.java) |

## Architectural Role

Timetracking Dto is a small boundary model in the test-service data-transfer layer. It does not perform persistence, validation, transport, pagination, or time calculations. Instead, it supplies the shape used to carry one time-tracking result entry and its cursor through test-facing response models or assertions.

The module depends on the `TimeEntry` type referenced by `TimeEntryEdge`. That type is not included in the supplied component set, so its fields and lifecycle are intentionally not specified here.

```mermaid
flowchart LR
    TestService["OpenFrame Test Service"] -->|"uses DTO shape"| TimeEntryEdge["TimeEntryEdge"]
    TimeEntryEdge -->|"contains"| TimeEntry["TimeEntry node"]
    TimeEntryEdge -->|"carries"| Cursor["Cursor string"]
    TestService -->|"receives or asserts"| Connection["Time-tracking connection"]
    Connection --> TimeEntryEdge
```

## Component Inventory

### TimeEntryEdge

`TimeEntryEdge` is a Java data-transfer object in the `com.openframe.test.data.dto.timetracking` package.

Its two properties are:

| Property | Type | Purpose |
| --- | --- | --- |
| `node` | `TimeEntry` | Holds the time-entry object represented by this edge. |
| `cursor` | `String` | Holds the edge cursor associated with the node. |

The class has no explicit business methods. Lombok annotations generate the standard data-object API and construction helpers described below.

## Object Model

The object model separates the record from its connection metadata. A consumer can inspect the time-entry payload through `node` and use `cursor` when traversing or comparing an ordered result set.

```mermaid
classDiagram
    class TimeEntryEdge {
        +TimeEntry node
        +String cursor
        +getNode() TimeEntry
        +setNode(TimeEntry node) void
        +getCursor() String
        +setCursor(String cursor) void
    }

    class TimeEntry {
        <<referenced type>>
    }

    TimeEntryEdge --> TimeEntry : node
```

The `TimeEntry` class is shown as a referenced type only. Its definition was not part of the supplied core component code.

## Construction And Access

The class is annotated with the following Lombok annotations:

- `@Data` generates accessors, mutators, `equals`, `hashCode`, and `toString`.
- `@Builder` provides a builder for creating instances by property name.
- `@NoArgsConstructor` provides a no-argument constructor.
- `@AllArgsConstructor` provides a constructor accepting `node` and `cursor`.

The resulting construction paths support both Jackson-style mutable binding and direct test setup.

```java
TimeEntryEdge edge = TimeEntryEdge.builder()
    .node(timeEntry)
    .cursor("next-cursor")
    .build();
```

The example illustrates the generated builder API. The concrete fields of `timeEntry` are defined by the referenced `TimeEntry` type and are outside this module's supplied source.

## Serialization Behavior

`TimeEntryEdge` is annotated with `@JsonIgnoreProperties(ignoreUnknown = true)`. During Jackson deserialization, JSON properties that do not map to fields on the class are ignored rather than causing an unknown-property failure.

The effective JSON shape is therefore centered on the two declared properties:

```json
{
  "node": {
    "...": "TimeEntry fields supplied by the referenced type"
  },
  "cursor": "next-cursor"
}
```

The contents of `node` depend on the `TimeEntry` definition. The module itself contributes only the `node` and `cursor` edge properties.

## Data Flow

A typical data path for this DTO is structural rather than computational: a response or test fixture supplies an edge, Jackson can bind it to the model, and test code reads the node and cursor.

```mermaid
flowchart TD
    Payload["Time-tracking JSON payload"] -->|"binds"| Jackson["Jackson deserialization"]
    Jackson -->|"creates"| Edge["TimeEntryEdge"]
    Edge -->|"exposes"| Node["TimeEntry node"]
    Edge -->|"exposes"| EdgeCursor["Cursor"]
    Node --> Assertions["Test assertions or response handling"]
    EdgeCursor --> Assertions
```

No transformation, filtering, retry logic, or persistence behavior is defined by `TimeEntryEdge` itself.

## Processing Flow

The following flow describes the responsibilities visible at this boundary. External response construction and test assertions are consumers of the DTO and are not implemented in the supplied class.

```mermaid
sequenceDiagram
    participant Producer as Time-tracking response producer
    participant Binder as Jackson binder
    participant Edge as TimeEntryEdge
    participant Test as Test consumer
    Producer->>Binder: Provide edge-shaped JSON
    Binder->>Edge: Bind node and cursor
    Edge-->>Test: Expose node and cursor
    Test->>Edge: Read or compare values
```

## Design Characteristics

### Thin Transport Model

The class contains only state. It does not encode domain rules, calculate durations, or manage a collection of edges. This keeps connection metadata separate from the underlying `TimeEntry` payload.

### Tolerant Deserialization

Unknown JSON properties are ignored. This is useful when the service response contains fields added by another layer or when fixtures include more data than the DTO requires.

### Test-Friendly Construction

The generated builder, no-argument constructor, and all-argument constructor support common fixture and binding patterns. Generated equality and string representations also make the object suitable for value-oriented assertions and diagnostics.

## Integration Boundaries

Timetracking Dto sits between the test-service response model and test code:

1. A time-tracking response supplies an edge-shaped payload.
2. Jackson or test setup creates a `TimeEntryEdge` instance.
3. The `node` property exposes the referenced `TimeEntry` payload.
4. The `cursor` property preserves connection traversal metadata.
5. Test code can assert either the payload, the cursor, or both.

The module does not define an endpoint, repository, database mapping, message topic, configuration property, or retry policy.

## Maintenance Guidance

When changing this model, preserve the distinction between payload and edge metadata. Changes to `node` should follow the contract of the referenced `TimeEntry` type. Changes to `cursor` should account for serialized fixtures and tests that compare connection positions.

If additional fields are introduced, decide explicitly whether they are required for test assertions and whether Jackson should continue accepting unknown response properties. Keep source-level changes limited to the DTO unless the surrounding response contract also changes.

## Source Reference

The implementation is maintained in the OpenFrame OSS Library:

- [TimeEntryEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/timetracking/TimeEntryEdge.java)
