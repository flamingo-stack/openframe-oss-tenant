# Command And Execution

The Command And Execution module exposes the GraphQL operations that power remote monitoring and management (RMM) command dispatch, script authoring, script scheduling, execution history, and schedule-run history. It is implemented by the OpenFrame OSS Library's `openframe-api-service-core` artifact and runs inside this repository's `openframe-api` service.

The module is an API boundary rather than an execution engine. Its data fetchers validate and translate GraphQL input, decode Relay global identifiers, obtain the authenticated user where an operation requires it, delegate domain work to services, and map domain results into GraphQL connection and response types.

## Module Location And Ownership

The five core components are supplied by the OpenFrame OSS Library at version `7.0.11` through `com.openframe.oss:openframe-api-service-core`:

- `CommandDataFetcher`
- `ScriptDataFetcher`
- `ScriptExecutionDataFetcher`
- `ScriptScheduleDataFetcher`
- `ScheduleRunDataFetcher`

The source files are maintained in the library repository:

- [CommandDataFetcher source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/CommandDataFetcher.java)
- [ScriptDataFetcher source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/ScriptDataFetcher.java)
- [ScriptExecutionDataFetcher source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/ScriptExecutionDataFetcher.java)
- [ScriptScheduleDataFetcher source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/ScriptScheduleDataFetcher.java)
- [ScheduleRunDataFetcher source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/ScheduleRunDataFetcher.java)

## Architecture Overview

Each fetcher is a Netflix DGS component. Top-level queries and mutations are thin adapters around service-layer interfaces. Nested fields are resolved either directly or through request-scoped DataLoaders to avoid repeated lookups.

```mermaid
flowchart LR
    Client["GraphQL client"] --> Gateway["OpenFrame API GraphQL endpoint"]
    Gateway --> Fetchers["RMM data fetchers"]
    Fetchers --> Relay["Relay ID codec"]
    Fetchers --> Auth["Spring Security authentication"]
    Fetchers --> Services["RMM domain services"]
    Fetchers --> Mappers["GraphQL response mappers"]
    Services --> Data["RMM domain data and persistence"]
    Fetchers --> Loaders["Request-scoped DataLoaders"]
    Loaders --> Related["Users, scripts, machines, tags"]
    Mappers --> Gateway
    Gateway --> Client
```

### Component Responsibilities

| Component | Primary responsibility | Main delegated services |
| --- | --- | --- |
| `CommandDataFetcher` | Ad-hoc command execution, batch execution, and cancellation | `CommandDispatchService` |
| `ScriptDataFetcher` | Script CRUD, filtering, dispatch, and related fields | `ScriptService`, `ScriptDispatchService`, `ScriptFilterService` |
| `ScriptExecutionDataFetcher` | Execution lookup, history, filtering, and output fields | `ScriptExecutionService`, `ScriptExecutionFilterService` |
| `ScriptScheduleDataFetcher` | Schedule CRUD, device assignment, criteria targeting, and run-now dispatch | `ScheduleScriptService`, `ScheduleScriptDeviceService`, `ScriptDispatchService`, `DeviceService` |
| `ScheduleRunDataFetcher` | Per-schedule run lookup, history, and facets | `ScheduleRunService`, `ScheduleRunFilterService` |

## Request And Identity Flow

The API uses Relay-style global IDs at the GraphQL boundary. Fetchers decode IDs into raw domain identifiers before invoking services. Facet values returned from services are converted back into global IDs before they are returned to clients.

```mermaid
sequenceDiagram
    participant Client as GraphQL client
    participant Fetcher as RMM data fetcher
    participant Codec as Relay ID codec
    participant Service as Domain service
    participant Mapper as GraphQL mapper

    Client->>Fetcher: Query or mutation with global IDs
    Fetcher->>Codec: Decode IDs by expected node type
    Codec-->>Fetcher: Raw domain IDs
    Fetcher->>Service: Validate and delegate operation
    Service-->>Fetcher: Domain response or query result
    Fetcher->>Mapper: Convert pagination result when needed
    Mapper-->>Fetcher: GraphQL connection
    Fetcher-->>Client: Response with global IDs and fields
```

Authentication is read from the Spring Security context for operations that need the acting user. The fetchers derive the user ID from the JWT through `AuthPrincipal`, or receive an `AuthPrincipal` directly with `@AuthenticationPrincipal`. The acting user is passed to dispatch, creation, device-assignment, and criteria-setting services where the operation records ownership or audit context.

## Command Dispatch

`CommandDataFetcher` provides three mutations:

- `runCommand` dispatches one ad-hoc command and passes the authenticated user ID to `CommandDispatchService`.
- `batchRunCommand` dispatches a command across the targets represented by `BatchRunCommandInput` and passes the authenticated user ID.
- `cancelExecution` requests cancellation using `CancelExecutionInput`.

All inputs are marked for Jakarta Bean Validation through `@Valid`. The fetcher returns `DispatchResponse`, leaving command queuing, target selection, execution state, and cancellation behavior to `CommandDispatchService`.

```mermaid
flowchart TD
    Request["Run command mutation"] --> Validate["Validate command input"]
    Validate --> Identity["Read authenticated user ID"]
    Identity --> Dispatch["CommandDispatchService"]
    Dispatch --> Response["DispatchResponse"]
    Response --> Client["GraphQL client"]
    Cancel["Cancel execution mutation"] --> CancelService["CommandDispatchService.cancelExecution"]
    CancelService --> Response
```

## Script Management And Dispatch

`ScriptDataFetcher` combines script lifecycle operations with manual script execution.

### Queries

- `script` decodes a `SCRIPT` global ID and loads one script.
- `scripts` accepts filter, search, sort, and cursor arguments, decodes tag and author filter IDs, delegates to `ScriptService.list`, and returns a counted Relay connection.
- `scriptFilters` obtains facet values from `ScriptFilterService`. Author facet values are raw user IDs internally and are re-encoded as `USER` global IDs for the client.

Pagination is represented by `ConnectionArgs`, converted to `CursorPaginationCriteria`, and mapped back through `GraphQLScriptMapper`.

### Mutations

- `createScript` decodes tag IDs, obtains the current user, and creates a script with `ScriptCreationSource.MANUAL`.
- `updateScript` decodes the script ID and tag IDs before updating.
- `deleteScript` deletes a script after decoding its ID.
- `archiveScript` and `unarchiveScript` change archive state and emit the corresponding audit action.
- `runScript` decodes the script ID, obtains the current user, and dispatches with `ExecutionSource.MANUAL`.
- `batchRunScript` performs the same translation for batch execution.

### Nested Script Fields

- `envVars` masks script environment variables before exposure.
- `scriptBody` exposes the script body and records an audited output-view event for non-mutation reads when a value exists.
- `tags` uses `scriptTagDataLoader`.
- `author` uses `userDataLoader` and returns `null` when the script has no creator.

Secret environment values are not exposed by this boundary. The masking behavior is applied before the value reaches the GraphQL response.

## Script Schedules

`ScriptScheduleDataFetcher` manages reusable schedules and their device targets.

### Schedule Queries And Mutations

The fetcher supports:

- Fetching one schedule with `scriptSchedule`.
- Listing schedules with cursor pagination, search, sorting, and filters through `scriptSchedules`.
- Loading schedule facet values with `scriptScheduleFilters`.
- Creating, updating, deleting, archiving, and unarchiving schedules.
- Running a schedule immediately with `runScheduleJobNow`.

Schedule and script IDs are decoded according to their node types. Schedule creation and update also decode the script IDs embedded in custom-parameter entries. Author facets are translated between raw IDs and `USER` global IDs.

### Device Targeting

The schedule boundary supports both explicit assignment and criteria-based assignment:

- `setScriptScheduleDevices` replaces the complete device assignment.
- `addDevicesToSchedule` adds selected devices idempotently.
- `removeDevicesFromSchedule` removes selected devices.
- `addAllDevicesToSchedule` finds all matching available devices using platform, filter, and search criteria, then adds them.
- `removeAllDevicesFromSchedule` finds matching assigned devices and removes them; an empty filter can clear all assignments.
- `setScheduleDeviceCriteria` stores organization, device-type, and operating-system criteria. The service can resolve matching devices as they register later.

The fetcher decodes machine IDs as `MACHINE` nodes and supplies the authenticated user ID to assignment services. Setting criteria is audited with the selected criteria values.

### Nested Schedule Fields

The nested schedule resolvers expose:

- `scripts`, resolved in the stored order through a bulk `getScriptsByIds` call.
- `scriptCustomParams`, with script IDs re-encoded and secret environment values masked.
- `assignedDevices` and `availableDevices`, both supporting filter, search, sort, and cursor pagination.
- `assignedDeviceFilters` and `availableDeviceFilters`, scoped to the schedule's assigned devices or supported platforms.
- `deviceCount`, loaded through `scriptScheduleDeviceCountDataLoader`.
- `author`, loaded through `userDataLoader`.

The assigned-device connection is resolved synchronously at this boundary while related machine fields can still use their own request-level loaders. This avoids chaining loaders for the same field resolution path.

## Execution History

`ScriptExecutionDataFetcher` provides a shared execution-history implementation for scripts, schedules, and software actions. `ExecutionOwnerScope` identifies which owner context is being queried.

### Queries

- `scriptExecution` loads one execution by `SCRIPT_EXECUTION` ID.
- `scriptExecutions` lists executions owned by one script.
- `scheduleExecutions` lists executions owned by one schedule.
- `softwareExecutions` lists executions for a package manager, package name, and optional software action.
- `scriptExecutionFilters`, `scheduleExecutionFilters`, and `softwareExecutionFilters` return facets for the matching owner scope.

All list operations accept filtering, search, sort, and cursor pagination. Initiator filter IDs are decoded from `USER` global IDs before service delegation. Initiator facet values are encoded again for the response.

### Nested Execution Fields

- `initiator` is resolved with `userDataLoader`.
- `scriptName` loads the current script through `scriptDataLoader` rather than relying on a copied name in the execution record.
- `machine` loads the target machine through `machineDataLoader`.
- `stdout` and `stderr` are selected by the requested field name and audited when non-empty. The audit details include execution and machine identifiers.

```mermaid
flowchart TD
    Scope["Execution owner scope"] --> List["ScriptExecutionService.list"]
    List --> Page["Execution connection"]
    Page --> Initiator["userDataLoader"]
    Page --> Script["scriptDataLoader"]
    Page --> Machine["machineDataLoader"]
    Page --> Output["Audited stdout or stderr"]
```

## Schedule Run History

`ScheduleRunDataFetcher` serves the run-history view for a saved schedule.

- `scheduleRun` decodes a `SCHEDULE_RUN` ID and loads one run.
- `scheduleRuns` requires a `SCRIPT_SCHEDULE` ID, decodes it, and lists runs for that schedule.
- `scheduleRunFilters` returns run facets for the selected schedule and re-encodes initiator facet values as `USER` IDs.
- `initiator` resolves the run initiator through `userDataLoader`.

The schedule ID is required for list and filter operations, ensuring that the service receives the schedule scope explicitly. Pagination is converted by `GraphQLScheduleRunMapper`.

## Data Flow Across The Module

```mermaid
flowchart LR
    User["Authenticated operator"] --> Command["Ad-hoc command"]
    User --> Script["Script definition"]
    User --> Schedule["Script schedule"]
    Command --> Dispatch["Dispatch services"]
    Script --> Dispatch
    Schedule --> Dispatch
    Schedule --> Devices["Device assignment services"]
    Dispatch --> Execution["Execution records"]
    Execution --> History["Execution history"]
    Schedule --> Runs["Schedule runs"]
    History --> Related["Users, scripts, machines"]
    Runs --> Related
```

The fetchers do not directly execute commands or scripts. They create the properly scoped service call that initiates or queries that work. Execution processing, persistence, tenant scoping, and delivery to managed devices belong to the delegated service and downstream RMM layers.

## Validation, Security, And Auditing

### Input Validation

The fetchers use `@Validated` at the component level and apply `@Valid` to structured inputs. Required identifiers use `@NotBlank`. This establishes an early boundary for malformed GraphQL requests before service calls begin.

### Tenant And User Context

Tenant scoping is documented in the delegated services and is not implemented by the fetcher classes themselves. The fetchers do, however, preserve the authenticated user context for operations that create, dispatch, assign, or modify RMM resources.

### Relay Identifier Safety

Each ID is decoded with an expected node type such as `SCRIPT`, `SCRIPT_SCHEDULE`, `SCRIPT_EXECUTION`, `SCHEDULE_RUN`, `USER`, `TAG`, or `MACHINE`. This prevents a global ID for one resource category from being silently treated as another category.

### Audited Operations

The module marks sensitive or consequential operations for audit, including:

- Script archive and unarchive.
- Script body and execution output viewing.
- Schedule archive and unarchive.
- Schedule device-criteria changes.

The audit annotations capture the relevant target or, for execution output, execution and machine details.

## Pagination And Related-Object Loading

Connection queries share a consistent pipeline:

1. Decode filter IDs.
2. Build `ConnectionArgs` from `first`, `after`, `last`, and `before`.
3. Convert arguments to `CursorPaginationCriteria` with the relevant mapper.
4. Delegate filtering, search, sorting, and pagination to a service.
5. Convert the result to a counted generic GraphQL connection.

Nested related objects use DataLoader where repeated lookups are likely. This applies especially to users, scripts, machines, tags, and schedule device counts. Facet values follow the same identity convention as primary resources: raw IDs are service-facing, global IDs are API-facing.

## Operational Considerations

When extending this module:

- Keep fetchers focused on GraphQL adaptation and leave business rules in services.
- Decode every incoming Relay ID with the correct node type before delegation.
- Re-encode raw IDs in facet options and nested response fields where the GraphQL contract expects global IDs.
- Preserve masking for secret script and schedule environment variables.
- Use the existing mapper and connection pipeline for new list operations.
- Use request-scoped DataLoaders for repeated related-object lookups.
- Add audit metadata when exposing command output, script content, or changing schedule targeting.
- Pass the authenticated user to service methods that need actor or audit information.

## Summary

The Command And Execution module is the GraphQL-facing RMM control plane for commands, scripts, schedules, executions, and schedule runs. Its five fetchers form a consistent adapter layer: validate inputs, translate Relay identities, preserve security context, delegate to domain services, resolve related fields efficiently, and return audited, masked, paginated GraphQL results. The runtime implementation is supplied by the OpenFrame OSS Library and consumed by this repository's OpenFrame API service.
