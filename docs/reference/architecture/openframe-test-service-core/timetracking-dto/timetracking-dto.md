# Timetracking Dto

The Timetracking Dto module defines the test-service representation of a cursor-paginated time-entry record. Its core component, `TimeEntryEdge`, wraps one `TimeEntry` node with the cursor associated with that node. This shape allows the OpenFrame test service to consume GraphQL-style connection responses while preserving pagination metadata at the edge level.

The implementation is supplied by the OpenFrame OSS Library's `openframe-test-service-core` artifact, version `7.0.11`, which this repository consumes at runtime through the OpenFrame test service.

## Purpose and Scope

Timetracking Dto is a small data-contract module rather than a business-logic module. It provides a strongly typed Java object for one element of a time-entry connection:

- `node` contains the time-entry payload.
- `cursor` identifies the edge's position in a paginated result.

The module does not perform persistence, filtering, pagination requests, validation, or time calculation. Those concerns belong to the surrounding test-service data and test components.

## Module Position

The module belongs to the `openframe-test-service-core` test-support library. In the supplied module tree, it sits beside other test DTO groups such as ticket, script, schedule, and remote-access DTOs. Its direct role is to model the edge used by time-tracking queries and assertions.

```mermaid
flowchart TD
    Library["OpenFrame OSS Library"] --> Artifact["openframe-test-service-core"]
    Artifact --> Timetracking["Timetracking Dto"]
    Timetracking --> Edge["TimeEntryEdge"]
    Edge --> Node["TimeEntry node"]
    Edge --> Cursor["Pagination cursor"]
```

## Core Component

### TimeEntryEdge

Source: [TimeEntryEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/timetracking/TimeEntryEdge.java)

`TimeEntryEdge` is a Java DTO in the `com.openframe.test.data.dto.timetracking` package. It has two properties:

| Property | Type | Meaning |
| --- | --- | --- |
| `node` | `TimeEntry` | The time-entry record represented by this edge. |
| `cursor` | `String` | The opaque pagination position returned for this edge. |

The class uses Lombok and Jackson annotations:

- `@Data` generates accessors and standard object methods.
- `@Builder` supports fluent construction in tests and fixtures.
- `@NoArgsConstructor` supports serializer and framework instantiation.
- `@AllArgsConstructor` supports complete construction with both fields.
- `@JsonIgnoreProperties(ignoreUnknown = true)` makes deserialization tolerant of additional response properties.

```java
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@JsonIgnoreProperties(ignoreUnknown = true)
public class TimeEntryEdge {
    private TimeEntry node;
    private String cursor;
}
```

## Data Model Relationship

`TimeEntryEdge` is one layer in the connection model used by the test service. A connection contains a list of edges, and each edge contains a node and cursor. The node itself carries the time-entry fields, while the cursor belongs to the result-set position rather than to the business record.

```mermaid
classDiagram
    class TimeEntryConnection {
        +List~TimeEntryEdge~ edges
        +PageInfo pageInfo
        +Integer filteredCount
        +nodes() List~TimeEntry~
        +ids() List~String~
    }
    class TimeEntryEdge {
        +TimeEntry node
        +String cursor
    }
    class TimeEntry {
        +String id
        +String userId
        +String ticketId
        +String organizationId
        +String startedAt
        +String endedAt
        +Long durationSeconds
        +Long breakSeconds
        +String state
        +String source
    }
    TimeEntryConnection "1" o-- "0..*" TimeEntryEdge
    TimeEntryEdge "1" --> "0..1" TimeEntry
```

The surrounding connection DTO can flatten edges into nodes and extract identifiers. This makes `TimeEntryEdge` useful both for pagination-aware assertions and for tests that only need the returned records.

## Serialization and Deserialization

The DTO is designed for Jackson-based response mapping. A response edge can contain the expected `node` and `cursor` properties plus additional fields. Unknown fields are ignored, which reduces coupling between test code and additive API changes.

```mermaid
sequenceDiagram
    participant Api as API response
    participant Jackson as Jackson mapper
    participant Edge as TimeEntryEdge
    participant Test as Test assertion
    Api->>Jackson: Read edge object
    Jackson->>Edge: Populate node and cursor
    Jackson-->>Edge: Ignore unknown properties
    Edge->>Test: Expose getters and cursor
```

The class does not declare custom serializers, deserializers, date parsing, or cursor validation. The timestamp and time-entry semantics remain inside the nested `TimeEntry` DTO and the API contract being tested.

## Construction Patterns

The generated constructors and builder support several test-fixture styles.

### Builder Construction

```java
TimeEntryEdge edge = TimeEntryEdge.builder()
    .node(timeEntry)
    .cursor("cursor-value")
    .build();
```

### Constructor Construction

```java
TimeEntryEdge edge = new TimeEntryEdge(timeEntry, "cursor-value");
```

### Deserialization Construction

Jackson can instantiate the no-argument form and populate the properties from a response payload.

```json
{
  "node": {
    "id": "time-entry-id"
  },
  "cursor": "cursor-value",
  "serverMetadata": "ignored by the DTO"
}
```

The JSON example illustrates the DTO's tolerant boundary. The exact response envelope and query are owned by the surrounding test-service API clients and are not defined by this module.

## Data Flow

The normal flow starts with a time-tracking query and ends with test code inspecting either the complete edge or its nested node.

```mermaid
flowchart LR
    Query["Time-tracking query"] --> Response["Connection response"]
    Response --> Mapping["Jackson mapping"]
    Mapping --> Edge["TimeEntryEdge"]
    Edge --> Cursor["Cursor for pagination"]
    Edge --> Entry["TimeEntry business data"]
    Entry --> Assertions["Test assertions"]
    Cursor --> NextPage["Next-page request"]
```

`TimeEntryEdge` itself is passive in this flow. It does not issue the next-page request; it only retains the cursor needed by the caller or test helper.

## Operational Invariants

The class is intentionally permissive, so most invariants are contractual rather than enforced in Java code:

1. An edge represents one position in a connection.
2. `node` is the time-entry payload associated with that position.
3. `cursor` is opaque and should be passed through rather than interpreted by the DTO.
4. Unknown serialized properties must not prevent the edge from being read.
5. Pagination metadata should be handled by the connection and query layers, not by `TimeEntryEdge`.

Because the fields are nullable by default, callers should account for missing nodes or cursors when testing incomplete, empty, or partially mocked responses.

## Failure and Boundary Behavior

The DTO has no explicit error handling. Its observable boundary behavior is determined by the mapping framework and generated methods:

- An absent `node` or `cursor` can result in a `null` property.
- An unknown JSON property is ignored because of `@JsonIgnoreProperties(ignoreUnknown = true)`.
- Malformed JSON or incompatible property types are reported by Jackson before a usable DTO is returned.
- A cursor's validity is not checked by this class.
- A missing or empty edge list is handled by the surrounding connection object, not by `TimeEntryEdge`.

## Testing Guidance

Tests using this module should focus on contract shape and pagination behavior:

- Verify that an edge's node is mapped to the expected time-entry record.
- Preserve and pass the cursor when requesting subsequent pages.
- Confirm that additive response fields do not break deserialization.
- Distinguish edge-level assertions, such as cursor checks, from node-level assertions, such as ticket or duration checks.
- Include null and empty-result cases where the API contract permits them.

The module does not provide its own test class or business operations. Higher-level time-tracking tests should exercise it through the test service's API response and connection DTOs.

## Dependencies and Ownership

| Dependency or relationship | Role |
| --- | --- |
| `openframe-test-service-core` | Provides the Java test DTO package containing `TimeEntryEdge`. |
| `TimeEntry` | Nested node type referenced by the edge. |
| Jackson annotations | Define tolerant JSON deserialization behavior. |
| Lombok | Generates boilerplate methods, constructors, and the builder. |
| Time-entry connection layer | Owns edge collections, page information, and flattening to nodes. |

The consuming tenant repository publishes and runs the OpenFrame test service, while the DTO implementation is maintained in the linked OpenFrame OSS Library source. The library dependency is pinned to version `7.0.11` in the repository ecosystem metadata.

## Summary

Timetracking Dto supplies the edge-level contract for paginated time-entry results. `TimeEntryEdge` combines a `TimeEntry` node with its opaque cursor, supports builder and serialization-based construction, and ignores unknown JSON properties for forward-compatible test responses. It is deliberately free of business logic, leaving pagination orchestration, filtering, time calculations, and assertions to surrounding modules.
