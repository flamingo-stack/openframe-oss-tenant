# Script Dto

## Overview

The Script Dto module defines the data-transfer objects used by the OpenFrame test service for script execution and script scheduling scenarios. The module is supplied by the `com.openframe.oss:openframe-test-service-core` artifact from OpenFrame OSS Library and is consumed by the tenant's `openframe-test` service.

The six DTOs cover four related concerns:

- **Command input**: Creating a scheduled script and requesting an immediate script run.
- **Schedule representation**: Returning the summary of a script schedule.
- **Assignment results**: Reporting the effects of assigning a schedule to devices.
- **Execution history**: Returning paginated execution results for a schedule.
- **Nested identity data**: Representing the author of a script and the author's image metadata.

These classes are transport models rather than domain services. They use Lombok for boilerplate accessors and construction, and Jackson annotations to preserve the wire-format names used by the external API.

## Module Location and Ownership

The module is implemented in OpenFrame OSS Library at `openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script`. In this repository, it is available through the pinned `com.openframe.oss:openframe-test-service-core` dependency at version `7.0.11`.

The source files are maintained in the upstream library:

- [CreateScriptScheduleRequest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/CreateScriptScheduleRequest.java)
- [RunScriptRequest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/RunScriptRequest.java)
- [ScheduleAssignDeviceResponse](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/ScheduleAssignDeviceResponse.java)
- [ScheduleExecutionHistory](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/ScheduleExecutionHistory.java)
- [ScriptAuthor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/ScriptAuthor.java)
- [ScriptSchedule](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/ScriptSchedule.java)

## Architecture Overview

The DTOs form a small boundary layer between test flows and the script-management API. Request DTOs encode commands, response DTOs decode API results, and nested types preserve structured data without embedding service behavior.

```mermaid
flowchart LR
    TestFlow["OpenFrame Test Flow"] --> RequestModels["Script Request DTOs"]
    RequestModels --> ScriptApi["Script Scheduling or Execution API"]
    ScriptApi --> ResponseModels["Script Response DTOs"]
    ResponseModels --> Assertions["Test Assertions and Reports"]
    ScriptSchedule["ScriptSchedule"] -.-> ResponseModels
    ScheduleHistory["ScheduleExecutionHistory"] -.-> ResponseModels
    ScriptAuthor["ScriptAuthor"] -.-> ResponseModels
```

The module does not define HTTP routes, persistence, scheduling algorithms, execution workers, or authorization rules. Those responsibilities belong to the service and API layers that use these models.

## Component Catalog

| Component | Direction | Purpose |
| --- | --- | --- |
| `CreateScriptScheduleRequest` | Request | Describes a new recurring or scheduled script task, including actions and execution timing. |
| `RunScriptRequest` | Request | Describes an immediate or targeted script execution request. |
| `ScheduleAssignDeviceResponse` | Response | Reports device assignment and task-result changes caused by a schedule assignment operation. |
| `ScheduleExecutionHistory` | Response | Represents a paginated collection of per-agent schedule execution results. |
| `ScriptAuthor` | Response fragment | Represents the user who created a script, with optional image metadata. |
| `ScriptSchedule` | Response | Provides the summary fields needed to display or verify a script schedule. |

## Request Models

### CreateScriptScheduleRequest

`CreateScriptScheduleRequest` represents the payload for creating a script schedule. Its fields combine schedule metadata with one or more executable actions.

| Field | Java type | Wire name | Meaning |
| --- | --- | --- | --- |
| `name` | `String` | `name` | Human-readable schedule name. |
| `taskType` | `String` | `task_type` | Kind of task being scheduled. |
| `runTimeDate` | `String` | `run_time_date` | Date or time value at which the schedule runs. The DTO does not impose a date format. |
| `taskSupportedPlatforms` | `List<String>` | `task_supported_platforms` | Platforms on which the task is supported. |
| `enabled` | `Boolean` | `enabled` | Whether the schedule is active. |
| `actions` | `List<Action>` | `actions` | Actions executed by the schedule. |
| `dailyInterval` | `Integer` | `daily_interval` | Daily recurrence interval. |

Each nested `Action` contains the executable details:

| Field | Java type | Wire name | Meaning |
| --- | --- | --- | --- |
| `type` | `String` | `type` | Action type. |
| `script` | `Integer` | `script` | Identifier of the script to execute. |
| `name` | `String` | `name` | Action name. |
| `timeout` | `Integer` | `timeout` | Execution timeout value. |
| `scriptArgs` | `List<String>` | `script_args` | Arguments passed to the script. |
| `envVars` | `List<String>` | `env_vars` | Environment-variable entries supplied to the action. |

The nested action type is intentionally part of the request model. This keeps action-specific fields grouped under each scheduled task and allows a schedule to contain multiple actions.

### RunScriptRequest

`RunScriptRequest` represents an immediate script execution command. It supports target selection, shell configuration, output behavior, agent selection, and execution options.

| Field | Java type | Wire name | Meaning |
| --- | --- | --- | --- |
| `mode` | `String` | `mode` | Execution mode. |
| `target` | `String` | `target` | Target-selection mode or target identifier. |
| `monType` | `String` | `monType` | Monitoring or task type associated with the run. |
| `osType` | `String` | `osType` | Target operating-system type. |
| `cmd` | `String` | `cmd` | Command or script command to execute. |
| `shell` | `String` | `shell` | Shell selection. |
| `customShell` | `String` | `custom_shell` | Custom shell executable or definition. |
| `customField` | `String` | `custom_field` | Additional custom execution field. |
| `collectorAllOutput` | `Boolean` | `collector_all_output` | Whether all command output should be collected. |
| `saveToAgentNote` | `Boolean` | `save_to_agent_note` | Whether the result should be saved to an agent note. |
| `patchMode` | `String` | `patchMode` | Patch or execution mode. |
| `offlineAgents` | `Boolean` | `offlineAgents` | Whether offline agents are included or handled. |
| `client` | `String` | `client` | Client selector. |
| `site` | `String` | `site` | Site selector. |
| `agents` | `List<String>` | `agents` | Agent identifiers that should run the script. |
| `script` | `Integer` | `script` | Script identifier. |
| `timeout` | `Integer` | `timeout` | Execution timeout value. |
| `args` | `List<String>` | `args` | Script arguments. |
| `envVars` | `List<String>` | `env_vars` | Environment-variable entries. |
| `runAsUser` | `Boolean` | `run_as_user` | Whether execution should run in a user context. |

Unlike the explicitly renamed fields, `patchMode` and `offlineAgents` retain their Java property names during Jackson serialization. Consumers should therefore preserve the exact casing expected by the upstream API for these fields.

## Response Models

### ScriptSchedule

`ScriptSchedule` is a compact schedule summary. It includes identity and scheduling metadata plus aggregate counts.

| Field | Java type | Wire name | Meaning |
| --- | --- | --- | --- |
| `id` | `Integer` | `id` | Schedule identifier. |
| `name` | `String` | `name` | Schedule name. |
| `taskType` | `String` | `task_type` | Scheduled task type. |
| `runTimeDate` | `String` | `run_time_date` | Scheduled date or time representation. |
| `enabled` | `Boolean` | `enabled` | Whether the schedule is enabled. |
| `taskSupportedPlatforms` | `List<String>` | `task_supported_platforms` | Supported execution platforms. |
| `actionsCount` | `Integer` | `actions_count` | Number of actions in the schedule. |
| `agentsCount` | `Integer` | `agents_count` | Number of assigned agents. |

### ScheduleAssignDeviceResponse

`ScheduleAssignDeviceResponse` reports the aggregate effect of assigning a schedule to devices:

- `agentsCount` maps to `agents_count` and reports the affected agent count.
- `taskResultsCreated` maps to `task_results_created` and reports newly created task results.
- `taskResultsDeleted` maps to `task_results_deleted` and reports removed task results.

The response contains counts only. It does not return the individual devices or task-result records.

### ScheduleExecutionHistory

`ScheduleExecutionHistory` is a paginated response with `total`, `limit`, `offset`, and a `results` list. Each nested `Result` represents one agent execution.

| Field | Java type | Wire name | Meaning |
| --- | --- | --- | --- |
| `id` | `Integer` | `id` | Execution result identifier. |
| `agentId` | `String` | `agent_id` | Agent identifier. |
| `agentHostname` | `String` | `agent_hostname` | Hostname reported by the agent. |
| `agentPlatform` | `String` | `agent_platform` | Agent platform. |
| `organization` | `String` | `organization` | Organization associated with the agent. |
| `retcode` | `Integer` | `retcode` | Process return code. |
| `stdout` | `String` | `stdout` | Standard output captured from execution. |
| `stderr` | `String` | `stderr` | Standard error captured from execution. |
| `executionTime` | `String` | `execution_time` | Execution duration or timestamp representation. |
| `lastRun` | `String` | `last_run` | Most recent run time. |
| `status` | `String` | `status` | Execution status. |
| `syncStatus` | `String` | `sync_status` | Synchronization status of the result. |

The DTO does not normalize status values, return codes, or timestamp formats. Tests and callers should compare them according to the API contract rather than assuming a local enum or time type.

### ScriptAuthor

`ScriptAuthor` is a reduced representation of the user who created a script. It contains `id`, `firstName`, `lastName`, `email`, and an optional nested `Image` object.

`Image` contains:

- `imageUrl`: the image location.
- `hash`: an image-content or cache hash.

The class documentation indicates that this reduction mirrors the fields selected by the scripts table, keeping script responses smaller than a complete user representation.

## Serialization and Construction Conventions

All six DTOs share the following conventions:

- `@Data` supplies getters, setters, `equals`, `hashCode`, and `toString`.
- `@Builder` supports fluent test-fixture construction.
- `@NoArgsConstructor` supports Jackson and reflective construction.
- `@AllArgsConstructor` supports direct full-object construction.
- `@JsonIgnoreProperties(ignoreUnknown = true)` makes deserialization tolerant of additional upstream fields.
- `@JsonProperty` explicitly maps Java camel-case fields to API names containing underscores where required.

The models are nullable by default. No Bean Validation annotations, custom serializers, enum constraints, or date parsing are defined in these files. Required-field checks and semantic validation therefore remain responsibilities of the receiving API or the tests that construct the requests.

## Data Flow

A typical schedule lifecycle uses the DTOs in the following order:

```mermaid
sequenceDiagram
    participant Test as Test Flow
    participant Api as Script API
    participant Agent as Agent Fleet

    Test->>Api: Submit CreateScriptScheduleRequest
    Api-->>Test: Return ScriptSchedule
    Test->>Api: Assign schedule to devices
    Api-->>Test: Return ScheduleAssignDeviceResponse
    Api->>Agent: Dispatch scheduled task
    Agent-->>Api: Report execution result
    Test->>Api: Request schedule execution history
    Api-->>Test: Return ScheduleExecutionHistory
```

An immediate run follows a shorter path:

```mermaid
flowchart TD
    Start["Build RunScriptRequest"] --> Submit["Submit script execution request"]
    Submit --> Select["Select agents, shell, and execution options"]
    Select --> Execute["Execute script on target agents"]
    Execute --> Results["Collect output and status"]
    Results --> Assert["Assert returned behavior in test flow"]
```

## Compatibility Considerations

When changing any DTO, preserve the following compatibility points:

1. Keep the JSON property names stable, especially names explicitly mapped with `@JsonProperty`.
2. Treat unknown response fields as forward-compatible because deserialization ignores them.
3. Preserve nullable fields unless the upstream API contract changes deliberately.
4. Avoid replacing string fields with enums or time types without confirming all API values and formats.
5. Keep nested action and execution-result field names aligned with the script API.
6. Update request builders and response assertions together when adding or renaming a field.

Because the source is supplied by the OpenFrame OSS Library artifact, changes should be coordinated with that library's release rather than implemented as a tenant-local duplicate.

## Summary

The Script Dto module provides the transport vocabulary for script scheduling tests: it can create schedules, request immediate execution, summarize schedules, report assignment effects, inspect execution history, and expose script-author metadata. Its deliberately lightweight design keeps serialization predictable while leaving validation, orchestration, persistence, and execution to the surrounding OpenFrame services.
