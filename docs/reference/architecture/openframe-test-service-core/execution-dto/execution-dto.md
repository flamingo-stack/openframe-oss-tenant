# Execution Dto

## Overview

The Execution Dto module defines the execution-related data-transfer objects used by the OpenFrame test service. It models schedule-run records and the GraphQL connection edges that carry schedule-run and script-execution results.

The module is supplied by the `com.openframe.oss:openframe-test-service-core` artifact in the OpenFrame OSS Library. In this repository, the artifact is consumed by the `openframe-test` service. The source classes are maintained in the upstream library rather than in this repository.

The module contains three DTOs:

- `ScheduleRun` represents one firing of a schedule against its assigned devices.
- `ScheduleRunEdge` wraps a `ScheduleRun` node and its GraphQL cursor.
- `ScriptExecutionEdge` wraps a `ScriptExecution` node and its GraphQL cursor. The `ScriptExecution` class is referenced by this module but is not one of the supplied core components.

## Architecture Overview

Execution Dto is a small transport-model layer. It does not execute scripts, dispatch schedules, access persistence, or apply business rules. Instead, it provides Java objects that Jackson can deserialize from and serialize to API responses while preserving the cursor structure used by GraphQL connections.

```mermaid
flowchart LR
    ApiPayload["GraphQL execution payload"] --> Jackson["Jackson mapping"]
    Jackson --> ScheduleRun["ScheduleRun DTO"]
    Jackson --> ScheduleEdge["ScheduleRunEdge DTO"]
    Jackson --> ScriptEdge["ScriptExecutionEdge DTO"]
    ScheduleEdge --> ScheduleNode["ScheduleRun node"]
    ScriptEdge --> ScriptNode["ScriptExecution node"]
    ScheduleEdge --> CursorA["Schedule-run cursor"]
    ScriptEdge --> CursorB["Script-execution cursor"]
    ScheduleRun --> TestService["OpenFrame test service"]
    ScriptEdge --> TestService
```

### Artifact Boundary

The DTOs belong to the upstream OpenFrame OSS Library at version `7.0.11` as part of the `openframe-test-service-core` dependency. The repository's service assembles and uses that library at runtime; the DTO source files are therefore documented here with links to their upstream definitions.

## Component Responsibilities

### ScheduleRun

`ScheduleRun` is the record for one schedule firing. Its class-level documentation describes the event as one fire of a schedule to its assigned devices. It carries identifiers, execution status, device-count progress, and dispatch lifecycle timestamps.

The class is annotated with Lombok `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`. These annotations provide the usual mutable DTO accessors, builder construction, and both no-argument and all-argument constructors. `@JsonIgnoreProperties(ignoreUnknown = true)` makes deserialization tolerant of additional response fields that are not represented by this DTO.

| Field | Type | Role |
| --- | --- | --- |
| `id` | `String` | Identifier of the schedule-run record. |
| `executionId` | `String` | Identifier of the associated execution. |
| `scheduleId` | `String` | Identifier of the schedule that fired. |
| `status` | `String` | Server-provided lifecycle or outcome status. |
| `totalMachineCount` | `Integer` | Number of machines targeted by the run. |
| `respondedMachineCount` | `Integer` | Number of machines that have responded. |
| `dispatchedAt` | `String` | Dispatch timestamp as supplied by the API. |
| `finishedAt` | `String` | Completion timestamp as supplied by the API. |

The timestamp fields remain strings in this transport model. Parsing or presentation-specific conversion is outside the responsibilities shown by the supplied component.

### ScheduleRunEdge

`ScheduleRunEdge` models one edge in a GraphQL connection of schedule runs. It contains:

- `node`, a `ScheduleRun` object.
- `cursor`, a string used for connection pagination.

Like `ScheduleRun`, it supports Lombok-generated data accessors, builder construction, and both default and all-argument construction. Unknown JSON properties are ignored during deserialization.

### ScriptExecutionEdge

`ScriptExecutionEdge` models one edge in a GraphQL connection of script executions. It contains:

- `node`, a `ScriptExecution` object.
- `cursor`, a string used for connection pagination.

`ScriptExecution` is an external type reference from the same execution DTO package, but its definition was not included in the supplied core components. This document therefore describes only the edge contract and does not infer fields or lifecycle behavior for the referenced node.

## Data Relationships

The DTO relationships are intentionally shallow: each edge owns one node reference and one cursor. `ScheduleRun` owns identifiers and progress fields but does not contain a collection of devices or execution results.

```mermaid
classDiagram
    class ScheduleRun {
        String id
        String executionId
        String scheduleId
        String status
        Integer totalMachineCount
        Integer respondedMachineCount
        String dispatchedAt
        String finishedAt
    }
    class ScheduleRunEdge {
        ScheduleRun node
        String cursor
    }
    class ScriptExecutionEdge {
        ScriptExecution node
        String cursor
    }
    class ScriptExecution
    ScheduleRunEdge --> ScheduleRun : contains node
    ScriptExecutionEdge --> ScriptExecution : contains node
```

## Execution And Pagination Flow

A typical consumer receives a GraphQL connection payload, maps each edge to the corresponding Java DTO, and then reads the node and cursor independently. The cursor can be retained for a subsequent page request, while the node exposes execution state to the test logic.

```mermaid
sequenceDiagram
    participant Api as "GraphQL API"
    participant Mapper as "Jackson mapper"
    participant Edge as "Execution edge DTO"
    participant Test as "OpenFrame test service"

    Api->>Mapper: Return execution connection payload
    Mapper->>Edge: Deserialize node and cursor
    Edge->>Test: Expose execution node and pagination cursor
    Test->>Api: Request next page with retained cursor
```

## Serialization Characteristics

The supplied classes share the same serialization-oriented conventions:

- Jackson is responsible for JSON mapping.
- Unknown response properties are ignored through `@JsonIgnoreProperties(ignoreUnknown = true)`.
- Lombok supplies DTO-oriented construction and accessors.
- The edge classes use a `node` plus `cursor` shape consistent with GraphQL connection responses.
- Nullable values are possible at the Java type level because the fields are object references such as `String` and `Integer`; the supplied classes do not declare validation annotations or default values.

A representative schedule-run payload has the following shape. The exact values and status vocabulary are supplied by the API and are not constrained by these DTO declarations.

```json
{
  "id": "run-123",
  "executionId": "execution-456",
  "scheduleId": "schedule-789",
  "status": "COMPLETED",
  "totalMachineCount": 10,
  "respondedMachineCount": 10,
  "dispatchedAt": "2025-01-01T12:00:00Z",
  "finishedAt": "2025-01-01T12:05:00Z"
}
```

A connection edge adds the node and cursor envelope:

```json
{
  "node": {
    "id": "run-123",
    "executionId": "execution-456",
    "scheduleId": "schedule-789",
    "status": "COMPLETED",
    "totalMachineCount": 10,
    "respondedMachineCount": 10,
    "dispatchedAt": "2025-01-01T12:00:00Z",
    "finishedAt": "2025-01-01T12:05:00Z"
  },
  "cursor": "cursor-value"
}
```

## Usage Guidance

Consumers should treat these classes as boundary models:

1. Deserialize the API response into the appropriate edge or node DTO.
2. Use `node` for execution data and `cursor` for pagination state.
3. Interpret `status` according to the API contract rather than assuming a fixed enum, because it is represented as a string.
4. Use the machine-count fields to report dispatch progress when present.
5. Preserve timestamp strings unless a consumer-specific layer needs normalized date-time values.
6. Avoid adding business logic to the DTOs; orchestration and execution behavior belong to the service layers that consume them.

## Source Definitions

The source definitions are maintained in the OpenFrame OSS Library:

- [`ScheduleRun`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/execution/ScheduleRun.java)
- [`ScheduleRunEdge`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/execution/ScheduleRunEdge.java)
- [`ScriptExecutionEdge`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/execution/ScriptExecutionEdge.java)

## Summary

Execution Dto provides the transport contracts required to represent scheduled runs and paginated script-execution results. `ScheduleRun` captures the identity, status, progress, and timing of a schedule firing, while the two edge DTOs preserve GraphQL connection semantics through a typed node and cursor pair. The module is deliberately free of execution logic, leaving dispatch, persistence, validation, and test assertions to the surrounding service components.
