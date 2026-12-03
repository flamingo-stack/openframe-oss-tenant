# Softwareaction Dto

The Softwareaction Dto module defines the test-service representation of a software-action execution result. It contains one GraphQL-style edge DTO, `SoftwareActionRunEdge`, which pairs a software-action execution node with a pagination cursor. The edge wraps `SoftwareActionRun`, a test data object describing the execution, its lifecycle timestamps, its initiating context, and its device-count progress.

The module is part of the `openframe-test-service-core` artifact in the OpenFrame OSS Library. In this repository, that library is consumed by the OpenFrame test service at version `7.0.11`.

## Module Scope

Softwareaction Dto is intentionally small:

- `SoftwareActionRunEdge` is the module's only core component.
- `SoftwareActionRun` is the payload referenced by the edge's `node` field.
- Lombok supplies common data-object methods and builders.
- Jackson is configured to tolerate additional response properties.

The source for `SoftwareActionRunEdge` is available in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/softwareaction/SoftwareActionRunEdge.java).

## Architectural Position

The DTO sits at the boundary between software-action test flows and the data returned by a paginated API. The edge is responsible for transport shape, while the nested run object carries the domain-facing execution fields.

```mermaid
flowchart LR
    TestFlow["Software-action test flow"] --> Edge["SoftwareActionRunEdge"]
    Edge --> Run["SoftwareActionRun"]
    Edge --> Cursor["Pagination cursor"]
    Run --> Execution["Execution details"]
    Run --> Progress["Machine response progress"]
```

### Ownership And Runtime Context

| Concern | Component | Responsibility |
|---|---|---|
| Edge envelope | `SoftwareActionRunEdge` | Holds one run node and its cursor. |
| Run payload | `SoftwareActionRun` | Describes the software action and its execution state. |
| Test integration | `openframe-test-service-core` | Uses DTOs to model test-service API data. |
| Library origin | OpenFrame OSS Library | Supplies the implementation consumed by this repository. |

## Data Model

### SoftwareActionRunEdge

`SoftwareActionRunEdge` is a mutable Java DTO with the following properties:

| Field | Type | Meaning |
|---|---|---|
| `node` | `SoftwareActionRun` | The software-action execution represented by this edge. |
| `cursor` | `String` | The cursor associated with this result position in a paginated collection. |

The class is annotated with `@JsonIgnoreProperties(ignoreUnknown = true)`, so deserialization can continue when the service returns fields that are not represented by the current DTO.

### SoftwareActionRun Payload

The nested `SoftwareActionRun` object exposes the execution data used by the edge:

| Field | Type | Meaning |
|---|---|---|
| `id` | `String` | Identifier of the software-action run. |
| `executionId` | `String` | Identifier for the related execution. |
| `software` | `String` | Software targeted by the action. |
| `action` | `String` | Action requested for the software. |
| `engine` | `String` | Execution engine associated with the action. |
| `status` | `String` | Current or final run status. |
| `totalMachineCount` | `Integer` | Number of machines included in the run. |
| `respondedMachineCount` | `Integer` | Number of machines that have responded. |
| `scheduledAt` | `String` | Time at which the run was scheduled. |
| `dispatchedAt` | `String` | Time at which the run was dispatched. |
| `finishedAt` | `String` | Time at which the run finished. |
| `initiatedBy` | `String` | Actor or process that initiated the run. |
| `bundleId` | `String` | Related software bundle identifier, when applicable. |
| `scheduleId` | `String` | Related schedule identifier, when applicable. |

The source component defines these fields as strings or boxed integers and does not declare validation, timestamp parsing, enum conversion, or computed properties. Consumers should therefore treat timestamp and status interpretation as responsibilities of the surrounding test or API layer.

## Class Structure

```mermaid
classDiagram
    class SoftwareActionRunEdge {
        +SoftwareActionRun node
        +String cursor
        +builder() SoftwareActionRunEdgeBuilder
    }
    class SoftwareActionRun {
        +String id
        +String executionId
        +String software
        +String action
        +String engine
        +String status
        +Integer totalMachineCount
        +Integer respondedMachineCount
        +String scheduledAt
        +String dispatchedAt
        +String finishedAt
        +String initiatedBy
        +String bundleId
        +String scheduleId
    }
    SoftwareActionRunEdge --> SoftwareActionRun : contains node
```

## Serialization And Construction

`SoftwareActionRunEdge` uses four Lombok annotations that define its construction and data behavior:

- `@Data` generates accessors, mutators, equality, hash-code, and string representation methods.
- `@Builder` provides a fluent builder for assembling an edge and its node.
- `@NoArgsConstructor` supports framework-oriented instantiation.
- `@AllArgsConstructor` supports direct construction with both fields.

Jackson can deserialize the object through the no-argument constructor and generated setters. Unknown JSON properties are ignored at the edge level, which provides forward compatibility for additive response fields.

A representative construction shape is:

```java
SoftwareActionRun run = SoftwareActionRun.builder()
    .id("run-id")
    .executionId("execution-id")
    .software("example-software")
    .action("install")
    .status("FINISHED")
    .totalMachineCount(10)
    .respondedMachineCount(10)
    .build();

SoftwareActionRunEdge edge = SoftwareActionRunEdge.builder()
    .node(run)
    .cursor("next-page-cursor")
    .build();
```

The values in this example are illustrative. The DTO itself does not prescribe identifier formats, allowed status values, cursor encoding, or timestamp formats.

## Data Flow

The expected data flow is an edge-oriented response being deserialized into a node and cursor, followed by test assertions or pagination handling in the consuming test service.

```mermaid
sequenceDiagram
    participant Api as API response
    participant Jackson as Jackson mapper
    participant Edge as SoftwareActionRunEdge
    participant Test as Test assertion or pagination logic
    Api->>Jackson: Provide edge JSON
    Jackson->>Edge: Create edge and nested run
    Edge-->>Test: Expose node and cursor
    Test->>Test: Inspect execution fields or request the next page
```

## Processing Lifecycle

The DTO does not execute software actions. It represents the observable result of an action run. Its fields support a lifecycle view from scheduling through completion:

```mermaid
flowchart TD
    Scheduled["scheduledAt is available"] --> Dispatched["dispatchedAt is available"]
    Dispatched --> Active["status reflects run progress"]
    Active --> Responses["respondedMachineCount increases"]
    Responses --> Finished["finishedAt is available"]
    Finished --> Assertions["Tests inspect the completed run"]
```

The lifecycle diagram describes how the available fields can be interpreted; the class does not enforce that timestamps are present in sequence or that the response count reaches the total count.

## Pagination Semantics

The `cursor` field belongs to the edge rather than the nested run. This matches a connection-style response model in which each result contains:

1. A `node` containing the business payload.
2. A cursor identifying the node's position in the result set.

```mermaid
flowchart LR
    Connection["Paginated software-action results"] --> EdgeOne["Edge 1: node plus cursor"]
    Connection --> EdgeTwo["Edge 2: node plus cursor"]
    EdgeOne --> RunOne["SoftwareActionRun"]
    EdgeTwo --> RunTwo["SoftwareActionRun"]
    EdgeTwo --> Next["Cursor used by pagination logic"]
```

`SoftwareActionRunEdge` does not contain page size, page information, or a next-page field. Those concerns must be modeled by the surrounding response type or handled by the caller.

## Integration Considerations

### Nullability

Both `node` and `cursor` are reference types and are not annotated as required. Consumers should handle a missing node or cursor rather than assuming either field is always populated.

The run's boxed `Integer` fields can also be absent. In particular, `totalMachineCount` and `respondedMachineCount` should be treated as nullable values when calculating progress.

### Status And Time Interpretation

`status`, `scheduledAt`, `dispatchedAt`, and `finishedAt` are plain strings. The DTO does not provide an enum or date-time type, so callers should use the API contract or test fixtures to determine valid values and formats.

### Unknown Fields

The edge's `@JsonIgnoreProperties(ignoreUnknown = true)` annotation allows additive fields in the serialized edge to be ignored. This prevents deserialization failures when the service evolves, but it also means that unsupported fields will not be available through this DTO.

### Equality And Debugging

Because `@Data` generates equality, hash-code, and string representation methods, the generated behavior includes the `node` and `cursor` fields. Nested run equality and string representation are provided by the corresponding Lombok-generated methods on `SoftwareActionRun`.

## Testing Guidance

Tests using this module can focus on the following contracts:

- An edge can be created with a run node and cursor.
- A serialized edge can be deserialized when known fields are present.
- Additional edge properties do not cause deserialization failure.
- Nested run fields preserve identifiers, action metadata, counts, and lifecycle values.
- Missing boxed counts or optional identifiers do not cause primitive-unboxing errors.
- Cursor values remain associated with the correct run node when processing multiple results.

The module contains no business logic, persistence logic, network client, or retry behavior. Behavioral tests for those concerns belong to the consuming service or API test flow.

## Dependency Summary

```mermaid
flowchart TD
    Tenant["OpenFrame OSS Tenant"] --> TestService["OpenFrame test service"]
    TestService --> Artifact["openframe-test-service-core"]
    Artifact --> EdgeDto["SoftwareActionRunEdge"]
    EdgeDto --> RunDto["SoftwareActionRun"]
    EdgeDto --> Jackson["Jackson annotations"]
    EdgeDto --> Lombok["Lombok data and builder generation"]
```

The implementation is supplied by the OpenFrame OSS Library and consumed at the repository's pinned library line. The ecosystem metadata records the OpenFrame OSS Library dependency at version `7.0.11`; the source link above identifies the exact revision used for the documented component.

## Summary

Softwareaction Dto provides a narrow, serialization-friendly edge model for software-action execution results. `SoftwareActionRunEdge` carries a `SoftwareActionRun` node and a pagination cursor, while the nested run captures execution identity, software and action metadata, machine response progress, lifecycle timestamps, and related bundle or schedule identifiers. Its Lombok and Jackson annotations keep the DTO easy to construct and tolerant of additive response fields, while leaving validation and interpretation to the consuming test-service flows.
