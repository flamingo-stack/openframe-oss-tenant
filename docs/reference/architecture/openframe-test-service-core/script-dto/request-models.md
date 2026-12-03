# Request Models

The Request Models module defines the Java data-transfer objects used by the OpenFrame test service for script scheduling and script execution requests. It is implemented in the `com.openframe.oss:openframe-test-service-core` library and assembled into this repository's `openframe/services/openframe-test` service.

The module contains two Jackson-compatible request models:

- `CreateScriptScheduleRequest`, which describes a recurring or scheduled script task and its actions.
- `RunScriptRequest`, which describes an immediate or targeted script execution request.

Both models are mutable Lombok data classes with builder support, no-argument constructors for deserialization, and all-argument constructors for programmatic creation. Unknown JSON properties are ignored so that clients can send forward-compatible fields without causing deserialization failures.

## Module Scope

Request Models is a contract layer rather than an execution layer. It does not schedule work, select devices, invoke scripts, persist schedules, or publish execution results. Its responsibility is to provide a stable in-memory representation of incoming request payloads.

```mermaid
flowchart LR
    Caller["Test Service Caller"] -->|"JSON request"| Jackson["Jackson Deserialization"]
    Jackson --> Schedule["CreateScriptScheduleRequest"]
    Jackson --> Run["RunScriptRequest"]
    Schedule --> Service["Script Scheduling or Test-Service Logic"]
    Run --> Service
    Service --> Execution["Script Execution Workflow"]
```

The source classes are supplied by the OpenFrame OSS Library at version `7.0.11`, through the `com.openframe.oss:openframe-test-service-core` dependency recorded for this repository. The source files are:

- [`CreateScriptScheduleRequest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/CreateScriptScheduleRequest.java)
- [`RunScriptRequest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/script/RunScriptRequest.java)

## Architecture Overview

The module sits between the JSON boundary and the service logic that interprets script requests. Jackson maps external snake_case names to Java camelCase properties where explicit `@JsonProperty` annotations are present. Lombok supplies the ordinary DTO behavior used by callers and test fixtures.

```mermaid
flowchart TD
    Payload["Incoming Script JSON"] --> Mapping["Jackson Property Mapping"]
    Mapping --> ScheduleModel["CreateScriptScheduleRequest"]
    Mapping --> RunModel["RunScriptRequest"]
    ScheduleModel --> ScheduleFields["Schedule Metadata and Actions"]
    RunModel --> RunFields["Target, Command, Runtime, and Agent Options"]
    ScheduleFields --> Consumer["OpenFrame Test-Service Consumer"]
    RunFields --> Consumer
```

### External Dependencies

The classes import the following libraries:

- Jackson annotations, including `JsonIgnoreProperties` and `JsonProperty`, define deserialization behavior and wire names.
- Lombok annotations, including `Data`, `Builder`, `NoArgsConstructor`, and `AllArgsConstructor`, generate boilerplate methods and constructors at build time.
- Java collections provide `List<String>` and `List<Action>` fields.

The models do not declare validation annotations, custom deserializers, conversion methods, or service dependencies. Required-field enforcement, semantic validation, authorization, and execution policy therefore belong to the consuming service layers.

## Component Relationships

`CreateScriptScheduleRequest` owns a nested `Action` value object. `RunScriptRequest` is a flat request model with collections for agents, arguments, and environment variables.

```mermaid
classDiagram
    class CreateScriptScheduleRequest {
        +String name
        +String taskType
        +String runTimeDate
        +List~String~ taskSupportedPlatforms
        +Boolean enabled
        +List~Action~ actions
        +Integer dailyInterval
    }
    class Action {
        +String type
        +Integer script
        +String name
        +Integer timeout
        +List~String~ scriptArgs
        +List~String~ envVars
    }
    class RunScriptRequest {
        +String mode
        +String target
        +String monType
        +String osType
        +String cmd
        +String shell
        +String customShell
        +String customField
        +Boolean collectorAllOutput
        +Boolean saveToAgentNote
        +String patchMode
        +Boolean offlineAgents
        +String client
        +String site
        +List~String~ agents
        +Integer script
        +Integer timeout
        +List~String~ args
        +List~String~ envVars
        +Boolean runAsUser
    }
    CreateScriptScheduleRequest "1" *-- "0..*" Action : contains
```

## Create Script Schedule Request

`CreateScriptScheduleRequest` represents the definition of a scheduled script task. Its fields combine schedule metadata with one or more executable actions.

### Fields

| Java Property | JSON Property | Type | Purpose |
| --- | --- | --- | --- |
| `name` | `name` | `String` | Schedule or task name. |
| `taskType` | `task_type` | `String` | Type of scheduled task. |
| `runTimeDate` | `run_time_date` | `String` | Date or time value at which the schedule is intended to run. |
| `taskSupportedPlatforms` | `task_supported_platforms` | `List<String>` | Platforms supported by the task. |
| `enabled` | `enabled` | `Boolean` | Whether the schedule is enabled. |
| `actions` | `actions` | `List<Action>` | Actions performed when the schedule runs. |
| `dailyInterval` | `daily_interval` | `Integer` | Interval used for daily scheduling. |

The class does not encode date parsing or interval validation. `runTimeDate` remains a string, and `dailyInterval` remains an integer; the consumer determines acceptable formats and ranges.

### Nested Action Model

Each `Action` describes one operation in the schedule:

| Java Property | JSON Property | Type | Purpose |
| --- | --- | --- | --- |
| `type` | `type` | `String` | Action kind. |
| `script` | `script` | `Integer` | Script identifier. |
| `name` | `name` | `String` | Action or script name. |
| `timeout` | `timeout` | `Integer` | Execution timeout value. |
| `scriptArgs` | `script_args` | `List<String>` | Arguments passed to the script. |
| `envVars` | `env_vars` | `List<String>` | Environment-variable entries supplied to the action. |

The nested class has the same Lombok and Jackson unknown-property behavior as its enclosing request model.

### Example Payload

The following example shows the wire names expected by Jackson. It is illustrative; the model itself does not define which values are mandatory or which strings are valid enumerations.

```json
{
  "name": "Daily Maintenance",
  "task_type": "script",
  "run_time_date": "2026-03-01T02:00:00Z",
  "task_supported_platforms": ["windows", "macos", "linux"],
  "enabled": true,
  "daily_interval": 1,
  "actions": [
    {
      "type": "script",
      "script": 42,
      "name": "Cleanup",
      "timeout": 300,
      "script_args": ["--quiet"],
      "env_vars": ["MODE=maintenance"]
    }
  ]
}
```

## Run Script Request

`RunScriptRequest` represents a direct script execution request. It supports multiple targeting modes, command and shell configuration, output handling, agent selection, and execution options.

### Fields

| Java Property | JSON Property | Type | Purpose |
| --- | --- | --- | --- |
| `mode` | `mode` | `String` | Execution or targeting mode. |
| `target` | `target` | `String` | Target category or target selector. |
| `monType` | `monType` | `String` | Monitoring or management type supplied by the caller. |
| `osType` | `osType` | `String` | Operating-system selector. |
| `cmd` | `cmd` | `String` | Command or command text to execute. |
| `shell` | `shell` | `String` | Shell selection. |
| `customShell` | `custom_shell` | `String` | Caller-provided shell name or command. |
| `customField` | `custom_field` | `String` | Additional caller-defined targeting or execution field. |
| `collectorAllOutput` | `collector_all_output` | `Boolean` | Whether all command output should be collected. |
| `saveToAgentNote` | `save_to_agent_note` | `Boolean` | Whether output or execution information should be saved to an agent note. |
| `patchMode` | `patchMode` | `String` | Patch or execution mode value. |
| `offlineAgents` | `offlineAgents` | `Boolean` | Whether offline agents may be included. |
| `client` | `client` | `String` | Client selector. |
| `site` | `site` | `String` | Site selector. |
| `agents` | `agents` | `List<String>` | Explicit agent identifiers. |
| `script` | `script` | `Integer` | Script identifier. |
| `timeout` | `timeout` | `Integer` | Execution timeout value. |
| `args` | `args` | `List<String>` | Script arguments. |
| `envVars` | `env_vars` | `List<String>` | Environment-variable entries. |
| `runAsUser` | `run_as_user` | `Boolean` | Whether execution should run in the user context. |

Only `customShell`, `customField`, `collectorAllOutput`, `saveToAgentNote`, `envVars`, and `runAsUser` have explicit snake_case mappings in the source. The remaining properties use their Java property names as their default Jackson names unless another naming strategy is configured by the consuming application.

### Example Payload

```json
{
  "mode": "agent",
  "target": "selected",
  "monType": "endpoint",
  "osType": "linux",
  "cmd": "uname -a",
  "shell": "bash",
  "custom_shell": null,
  "custom_field": null,
  "collector_all_output": true,
  "save_to_agent_note": false,
  "patchMode": "default",
  "offlineAgents": false,
  "client": "client-123",
  "site": "site-456",
  "agents": ["agent-789"],
  "script": 42,
  "timeout": 120,
  "args": ["--verbose"],
  "env_vars": ["REGION=us-east"],
  "run_as_user": false
}
```

## Serialization And Construction Behavior

Both request models expose the same construction patterns:

- `@NoArgsConstructor` provides a no-argument constructor suitable for Jackson object creation.
- `@AllArgsConstructor` provides a constructor containing all declared fields.
- `@Builder` supports fluent construction in Java tests and service code.
- `@Data` generates getters, setters, `equals`, `hashCode`, and `toString`.
- `@JsonIgnoreProperties(ignoreUnknown = true)` permits additional JSON properties to be ignored during deserialization.
- `@JsonProperty` explicitly binds selected Java properties to snake_case wire names.

```mermaid
sequenceDiagram
    participant Caller as Caller
    participant Mapper as Jackson Mapper
    participant Model as Request Model
    participant Consumer as Test-Service Consumer
    Caller->>Mapper: Submit JSON payload
    Mapper->>Model: Construct with no-argument constructor
    Mapper->>Model: Set mapped properties
    Mapper-->>Consumer: Return populated request object
    Consumer->>Model: Read getters and nested values
    Consumer-->>Caller: Return service result
```

The DTOs are not immutable: setters remain available through `@Data`. Consumers should treat deserialized instances as input contracts and avoid mutating them after validation unless that behavior is intentional.

## Data Flow And Responsibilities

The request models participate in two related but distinct flows.

```mermaid
flowchart TD
    SchedulePayload["Schedule Request Payload"] --> ScheduleDto["CreateScriptScheduleRequest"]
    ScheduleDto --> ValidateSchedule["Consumer Validation"]
    ValidateSchedule --> StoreSchedule["Schedule Registration or Persistence"]
    StoreSchedule --> Trigger["Scheduled Trigger"]
    Trigger --> Action["Nested Action Values"]
    Action --> Execute["Script Execution"]
    RunPayload["Run Request Payload"] --> RunDto["RunScriptRequest"]
    RunDto --> ValidateRun["Consumer Validation"]
    ValidateRun --> Select["Target and Agent Selection"]
    Select --> Execute
```

The division of responsibility is important:

- The models carry data and wire-format mappings.
- The consuming service validates fields and applies authorization.
- Scheduling logic interprets timing and enabled-state values.
- Targeting logic interprets client, site, agent, platform, and offline-agent fields.
- Execution logic interprets command, shell, script, timeout, argument, environment, and output options.

## Compatibility Considerations

When changing these models or their payloads, preserve the following compatibility properties:

1. Keep existing JSON property names stable, especially the explicitly mapped snake_case names.
2. Additive fields are generally tolerant for deserialization because unknown properties are ignored by older model versions, but older consumers will not act on new fields.
3. Do not assume that a nullable `Boolean`, `Integer`, or `String` has a default value. The model does not assign defaults.
4. Treat `List` fields as potentially absent or null unless the consumer normalizes them.
5. Validate identifiers, time formats, timeout ranges, platform names, and execution permissions outside the DTOs.
6. Coordinate changes to the library artifact and the `openframe-test` service so producer and consumer expectations remain aligned.

## Testing Guidance

Tests for this module should focus on contract behavior rather than execution behavior:

- Deserialize representative schedule payloads and verify nested `Action` values.
- Verify each explicitly mapped snake_case property.
- Verify that unknown properties do not fail deserialization.
- Verify builder and all-argument construction for fixture setup.
- Verify null handling for optional scalar and collection fields.
- Serialize populated models when the service requires outbound JSON and confirm the configured naming behavior.

The models do not themselves provide validation or execution guarantees. A successful deserialization test proves only that the payload can be represented by the DTO; it does not prove that the request is safe, authorized, schedulable, or executable.

## Summary

Request Models provides the script-related input contracts used by the OpenFrame test service. `CreateScriptScheduleRequest` models scheduled work and nested actions, while `RunScriptRequest` models direct execution with targeting and runtime controls. Jackson annotations define the external contract, Lombok supplies construction and data methods, and downstream service layers remain responsible for validation, authorization, scheduling, targeting, persistence, and execution.
