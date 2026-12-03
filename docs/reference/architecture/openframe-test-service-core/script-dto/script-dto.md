# Script Dto

The Script Dto module defines the Java data-transfer objects used by the OpenFrame test service to model script execution, script scheduling, schedule assignment, execution history, and script authors. The classes are supplied by the `com.openframe.oss:openframe-test-service-core` library and are consumed by this repository's `openframe/services/openframe-test` service.

The module is deliberately transport-oriented. Its classes use Jackson annotations to preserve the API's snake_case field names, Lombok to provide builders and accessors, and `@JsonIgnoreProperties(ignoreUnknown = true)` to tolerate additional response fields returned by the remote system.

## Module Scope

Script Dto contains six DTO types:

- `CreateScriptScheduleRequest` describes a schedule creation or update payload, including nested actions.
- `RunScriptRequest` describes an immediate script execution request.
- `ScheduleAssignDeviceResponse` reports the result of assigning a schedule to devices.
- `ScheduleExecutionHistory` represents a paginated execution-history response with nested per-agent results.
- `ScriptAuthor` represents the reduced author projection attached to a script, including an optional image projection.
- `ScriptSchedule` represents the summary projection of an existing schedule.

The source definitions are maintained in the upstream OpenFrame OSS Library:

- [CreateScriptScheduleRequest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/CreateScriptScheduleRequest.java)
- [RunScriptRequest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/RunScriptRequest.java)
- [ScheduleAssignDeviceResponse](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/ScheduleAssignDeviceResponse.java)
- [ScheduleExecutionHistory](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/ScheduleExecutionHistory.java)
- [ScriptAuthor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/ScriptAuthor.java)
- [ScriptSchedule](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/ScriptSchedule.java)

## Architecture Overview

```mermaid
flowchart LR
    RequestClients["Test service clients"] --> RequestDtos["Request DTOs"]
    RequestDtos --> ScriptApi["Script and schedule API"]
    ScriptApi --> ResponseDtos["Response DTOs"]
    ResponseDtos --> Assertions["Service assertions and test flows"]
    ScriptApi --> ExecutionData["Execution and assignment data"]
    ExecutionData --> HistoryDto["Schedule execution history"]
    ResponseDtos --> ScriptProjection["Script and schedule projections"]
    ScriptProjection --> AuthorDto["Script author projection"]
```

The DTOs do not execute scripts, schedule work, assign devices, or persist results. They define the serialized boundary between test-service operations and the script-related API. Operational behavior belongs to the service and API layers that construct or consume these objects.

## DTO Responsibilities

### Request Models

`CreateScriptScheduleRequest` models schedule configuration. Its top-level fields identify the schedule, task type, run time, supported platforms, enabled state, and daily interval. The nested `Action` model identifies the action type, script identifier, display name, timeout, script arguments, and environment variables.

`RunScriptRequest` models an immediate execution request. It carries targeting information such as mode, target, client, site, and agent identifiers, along with script selection, command and shell settings, timeout, arguments, environment variables, output collection, note persistence, offline-agent behavior, and execution identity options.

### Response Models

`ScheduleAssignDeviceResponse` is an operation summary. The three counters distinguish the number of agents considered from task results created and deleted during assignment.

`ScheduleExecutionHistory` is a paginated envelope. `total`, `limit`, and `offset` describe pagination, while `results` contains nested `Result` objects. Each result associates an execution with an agent and records return code, output streams, timestamps, status, and synchronization state.

`ScriptAuthor` is a reduced user projection for the script creator. Its nested `Image` projection carries an image URL and hash without exposing a complete user model.

`ScriptSchedule` is a compact schedule projection containing identity, timing, enablement, supported platforms, and aggregate action and agent counts.

## Detailed Sub-Modules

The module is documented in three focused sub-modules:

- [Request Models](request-models.md) covers schedule-creation and immediate-execution inputs.
- [Schedule Responses](schedule-responses.md) covers assignment summaries, schedule projections, and paginated execution history.
- [Author Projection](author-projection.md) covers the reduced script-author and image projection.

## Serialization Contract

The DTOs use Java property names internally while mapping API-facing names explicitly where the wire contract uses snake_case. Important mappings include:

| Java property | Serialized property | DTOs |
|---|---|---|
| `taskType` | `task_type` | `CreateScriptScheduleRequest`, `ScriptSchedule` |
| `runTimeDate` | `run_time_date` | `CreateScriptScheduleRequest`, `ScriptSchedule` |
| `taskSupportedPlatforms` | `task_supported_platforms` | `CreateScriptScheduleRequest`, `ScriptSchedule` |
| `scriptArgs` | `script_args` | `CreateScriptScheduleRequest.Action` |
| `envVars` | `env_vars` | `CreateScriptScheduleRequest.Action`, `RunScriptRequest` |
| `customShell` | `custom_shell` | `RunScriptRequest` |
| `customField` | `custom_field` | `RunScriptRequest` |
| `collectorAllOutput` | `collector_all_output` | `RunScriptRequest` |
| `saveToAgentNote` | `save_to_agent_note` | `RunScriptRequest` |
| `runAsUser` | `run_as_user` | `RunScriptRequest` |
| `agentsCount` | `agents_count` | `ScheduleAssignDeviceResponse`, `ScriptSchedule` |
| `taskResultsCreated` | `task_results_created` | `ScheduleAssignDeviceResponse` |
| `taskResultsDeleted` | `task_results_deleted` | `ScheduleAssignDeviceResponse` |
| `agentId` | `agent_id` | `ScheduleExecutionHistory.Result` |
| `agentHostname` | `agent_hostname` | `ScheduleExecutionHistory.Result` |
| `agentPlatform` | `agent_platform` | `ScheduleExecutionHistory.Result` |
| `executionTime` | `execution_time` | `ScheduleExecutionHistory.Result` |
| `lastRun` | `last_run` | `ScheduleExecutionHistory.Result` |
| `syncStatus` | `sync_status` | `ScheduleExecutionHistory.Result` |

Unknown JSON properties are ignored on all six top-level DTOs and their nested DTOs. This makes the test-service boundary resilient to additive fields, but it also means callers should not assume that an unrecognized server field is surfaced by these types.

## Request And Response Flow

```mermaid
sequenceDiagram
    participant Test as "Test service flow"
    participant Request as "Script Dto request"
    participant API as "Script API"
    participant Response as "Script Dto response"

    Test->>Request: Build schedule or run request
    Request->>API: Serialize snake_case JSON
    API-->>Response: Return schedule, assignment, or history data
    Response-->>Test: Deserialize typed DTO
    Test->>Test: Assert domain results
```

## Design Characteristics

- **Builder-friendly construction:** Lombok `@Builder` supports readable fixture creation and selective field population.
- **Test-fixture compatibility:** No-argument and all-argument constructors support serializers, frameworks, and direct fixture setup.
- **Mutable transport objects:** Lombok `@Data` supplies getters, setters, equality, hash-code, and string conversion for test assertions.
- **Nested shape fidelity:** `Action`, `Result`, and `Image` keep closely related payload structures together instead of introducing unrelated shared models.
- **Forward-compatible parsing:** Jackson ignores unknown properties at every DTO level.
- **Nullable fields:** The classes do not declare validation annotations, so absent or null values remain possible and validation is expected to occur in the API or test flow.

## Usage Guidance

Use `CreateScriptScheduleRequest` when a test must submit schedule metadata and one or more script actions. Use `RunScriptRequest` for one-off execution requests where targeting and runtime options are supplied directly. Use `ScriptSchedule` and `ScheduleExecutionHistory` when reading schedule state and execution outcomes. Use `ScheduleAssignDeviceResponse` to verify assignment side effects through counters rather than inferring them from request state. Use `ScriptAuthor` when a script response exposes the reduced author projection.

Keep wire names in API payloads aligned with the `@JsonProperty` mappings. In particular, do not replace `env_vars`, `task_type`, or `run_time_date` with their Java camelCase equivalents when inspecting serialized requests or writing raw JSON fixtures.

## Relationship To The Test Service

The module belongs to the upstream `openframe-test-service-core` artifact at version `7.0.11`, which this repository consumes through the OpenFrame OSS Library. In this repository, the DTOs support the `openframe/services/openframe-test` service; they are not published as a standalone artifact by this module.

For implementation details, use the upstream source links in [Module Scope](#module-scope). This document describes the DTO contract and its role in the service without duplicating the implementation source.
