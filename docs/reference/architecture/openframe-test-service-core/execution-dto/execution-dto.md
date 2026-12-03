# Execution Dto

## Overview

The Execution Dto module defines the test-service data-transfer objects used to represent script execution activity and scheduled execution runs. It belongs to the `openframe-test-service-core` artifact in the OpenFrame OSS Library and is consumed by this repository through the `openframe-test` service.

The module contains three supplied DTOs:

- `ScheduleRun` represents one firing of a schedule against assigned devices.
- `ScheduleRunEdge` wraps a `ScheduleRun` in a cursor-based collection edge.
- `ScriptExecutionEdge` wraps a `ScriptExecution` in the same connection-oriented shape.

`ScriptExecution` is the node type referenced by `ScriptExecutionEdge`. It describes the script, schedule, target machine, execution status, timing, process result, and captured output.

## Module Position

Execution Dto is a small contract layer inside the test-service DTO model. It does not execute scripts, schedule work, persist results, or make network requests. It provides Java objects that can be populated from and serialized to execution-related GraphQL response shapes.

The implementation is supplied by the OpenFrame OSS Library at version `7.0.11` through `com.openframe.oss:openframe-test-service-core`. The verified source files are:

- [ScheduleRun source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/execution/ScheduleRun.java)
- [ScheduleRunEdge source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/execution/ScheduleRunEdge.java)
- [ScriptExecutionEdge source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/execution/ScriptExecutionEdge.java)

## Architecture Overview

Node objects carry execution data, while edge objects add cursor metadata for connection pagination.

```mermaid
flowchart TD
    Response["GraphQL response"] --> ScheduleEdge["ScheduleRunEdge"]
    Response --> ScriptEdge["ScriptExecutionEdge"]
    ScheduleEdge --> ScheduleNode["ScheduleRun"]
    ScriptEdge --> ScriptNode["ScriptExecution"]
    ScheduleEdge --> ScheduleCursor["Cursor metadata"]
    ScriptEdge --> ScriptCursor["Cursor metadata"]
    ScheduleNode --> ScheduleData["Schedule identity, status, timing, and machine counts"]
    ScriptNode --> ScriptData["Script identity, machine, status, timing, output, and result"]
```

The connection envelope is separate from the node payload. Consumers can process execution data while retaining the cursor needed to traverse a larger result set.

## Component Responsibilities

### Schedule Run

`ScheduleRun` models one scheduled dispatch. Its fields are:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `String` | Schedule-run identifier. |
| `executionId` | `String` | Identifier connecting the run to an execution. |
| `scheduleId` | `String` | Originating schedule identifier. |
| `status` | `String` | Current scheduled-run status. |
| `totalMachineCount` | `Integer` | Number of targeted machines. |
| `respondedMachineCount` | `Integer` | Number of machines that have responded. |
| `dispatchedAt` | `String` | Dispatch timestamp. |
| `finishedAt` | `String` | Completion timestamp. |

The total and responded counts allow a consumer to distinguish intended fan-out from observed responses. Timestamps are strings because the DTO preserves the service representation without adding local date parsing or timezone policy.

### Schedule Run Edge

`ScheduleRunEdge` is a connection edge for scheduled runs. It contains a `ScheduleRun` `node` and a `String` `cursor`. It does not duplicate schedule-run fields, keeping pagination metadata separate from the business payload.

### Script Execution Edge

`ScriptExecutionEdge` is the corresponding connection edge for script executions. It contains a `ScriptExecution` `node` and a `String` `cursor`.

The referenced `ScriptExecution` node exposes the following data:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `String` | Script-execution identifier. |
| `executionId` | `String` | Execution correlation identifier. |
| `scriptId` | `String` | Script identifier. |
| `scriptName` | `String` | Script display name. |
| `scheduleId` | `String` | Associated schedule identifier, when applicable. |
| `source` | `String` | Origin of the execution. |
| `status` | `String` | Current execution status. |
| `dispatchedAt` | `String` | Dispatch timestamp. |
| `statusChangedAt` | `String` | Latest status-transition timestamp. |
| `machine` | `Machine` | Target machine object. |
| `privilegeLevel` | `String` | Privilege level used for execution. |
| `finishedAt` | `String` | Completion timestamp. |
| `exitCode` | `Integer` | Process exit code, when available. |
| `timedOut` | `Boolean` | Whether execution timed out. |
| `stdout` | `String` | Captured standard output. |
| `stderr` | `String` | Captured standard error. |
| `error` | `String` | Execution error information. |

`ScriptExecution` is a dependency read to document the edge's node type; it is not one of the three supplied core component files for this module.

## Serialization And Construction Model

All three supplied DTO classes use the same conventions:

- `@Data` provides accessors, mutators, equality, hash-code, and string representation.
- `@Builder` supports fluent construction in tests and fixtures.
- `@NoArgsConstructor` supports Jackson-style deserialization and framework instantiation.
- `@AllArgsConstructor` supports complete construction when required.
- `@JsonIgnoreProperties(ignoreUnknown = true)` makes deserialization tolerant of response fields added by the service.

The DTOs use mutable fields and nullable wrapper types such as `Integer` and `Boolean`. Consumers should not assume that counts, timestamps, timeout flags, nodes, or nested machine data are always present.

## Data Flow

A typical response-mapping flow is represented below.

```mermaid
sequenceDiagram
    participant Service as "Test service"
    participant Mapper as "Jackson mapper"
    participant Edge as "Execution edge DTO"
    participant Test as "Test consumer"
    Service-->>Mapper: "Execution connection response"
    Mapper->>Edge: "Create edge and node objects"
    Edge-->>Test: "Expose node and cursor"
    Test->>Test: "Inspect status, timing, counts, or output"
    Test->>Test: "Use cursor for connection traversal"
```

The DTO layer does not define the service query or pagination algorithm. It supplies the object shape after the response has been mapped into Java objects.

## Relationship Between The DTOs

1. A schedule identifies a planned operation through `scheduleId`.
2. A `ScheduleRun` captures one dispatch and aggregate response progress across machines.
3. A `ScriptExecution` captures execution-level details, including the script, target machine, process result, and captured streams.
4. `ScheduleRunEdge` and `ScriptExecutionEdge` add cursor positions around their respective nodes.
5. `executionId` can correlate schedule-level and execution-level records when the service supplies matching values.

The DTOs do not enforce this correlation. They preserve service-provided identifiers for higher-level assertions and reporting.

## Nullability And Compatibility Considerations

The classes deliberately use nullable fields and ignore unknown JSON properties:

- A missing `finishedAt` can represent an active run or an omitted service value.
- A missing `exitCode` is valid when no process result exists or the service omits it.
- A missing `machine` node must be handled before machine details are read.
- A missing `node` or `cursor` should be tolerated when processing partial connection data.
- New server-side fields do not automatically break deserialization, but existing field names and compatible JSON types remain part of the practical contract.

## Testing Guidance

Tests using this module should focus on contract behavior:

- Verify schedule-run identifiers and machine counts.
- Verify dispatch and completion timestamps.
- Verify script status, timeout state, exit code, and error data.
- Verify that standard output and standard error remain distinct.
- Verify that each cursor remains associated with its node.
- Exercise partial responses with absent optional values.
- Include unknown response fields when validating forward-compatible deserialization.

Changes to these DTOs should be reviewed against the pinned OpenFrame OSS Library version and the GraphQL contracts consumed by the test service.

## Summary

Execution Dto is a focused transport model for scheduled runs and script executions. `ScheduleRun` represents aggregate progress for one scheduled dispatch, while the two edge DTOs adapt schedule-run and script-execution nodes to cursor-based connection results. Lombok supplies construction and data methods, and Jackson configuration provides tolerant deserialization. Execution behavior remains outside this module.

## Source Components

- `ScheduleRun` — `com.openframe.test.data.dto.execution.ScheduleRun`
- `ScheduleRunEdge` — `com.openframe.test.data.dto.execution.ScheduleRunEdge`
- `ScriptExecutionEdge` — `com.openframe.test.data.dto.execution.ScriptExecutionEdge`
- Referenced dependency: `com.openframe.test.data.dto.execution.ScriptExecution`

No child documentation files are generated because this module consists of three closely related DTO classes and has no independently deployable or behaviorally separate sub-module.