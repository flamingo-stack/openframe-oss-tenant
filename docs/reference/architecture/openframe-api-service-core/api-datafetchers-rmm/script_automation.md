# Script Automation

Script Automation is the RMM GraphQL surface for creating, managing, scheduling, dispatching, and reviewing scripts. It is implemented by four Netflix DGS data fetchers in the OpenFrame API service and runs from the `com.openframe.oss:openframe-api-service-core` library, pinned by OpenFrame OSS Tenant to version `7.0.11`.

The module exposes three related resource areas:

- **Scripts**: reusable script definitions, metadata, tags, environment variables, and manual dispatch.
- **Script Schedules**: saved schedules that associate scripts with devices or dynamic device criteria.
- **Script Executions and Schedule Runs**: execution history, output, initiators, machines, and schedule-run records.

The fetchers are API adapters rather than business-logic owners. They validate GraphQL input, translate Relay global IDs to raw domain IDs, construct cursor-pagination arguments, delegate to services, and map service results back to GraphQL connection types.

## Module Scope

The current module is the `script_automation` child of the API RMM data-fetcher area. Its four core components are supplied by the OpenFrame OSS Library:

| Component | Responsibility |
| --- | --- |
| `ScriptDataFetcher` | Script queries, filters, CRUD mutations, archiving, dispatch, and script fields. |
| `ScriptScheduleDataFetcher` | Schedule queries, filters, CRUD mutations, device assignment, criteria targeting, schedule dispatch, and schedule fields. |
| `ScriptExecutionDataFetcher` | Execution-history queries and filters for scripts, schedules, and software-driven executions. |
| `ScheduleRunDataFetcher` | Saved-schedule run queries, run filters, and initiator resolution. |

Source files:

- [`ScriptDataFetcher`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/ScriptDataFetcher.java)
- [`ScriptScheduleDataFetcher`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/ScriptScheduleDataFetcher.java)
- [`ScriptExecutionDataFetcher`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/ScriptExecutionDataFetcher.java)
- [`ScheduleRunDataFetcher`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/ScheduleRunDataFetcher.java)

## Architecture Overview

The fetchers form a thin boundary between GraphQL and the RMM domain services. The API application supplies the runtime host, while the library supplies the fetchers, DTOs, mappers, services, domain types, and security integrations.

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Gateway["OpenFrame API GraphQL Endpoint"]
    Gateway --> Fetchers["Script Automation Data Fetchers"]
    Fetchers --> Codec["Relay ID Codec"]
    Fetchers --> Mappers["GraphQL Mappers"]
    Fetchers --> Services["RMM Domain Services"]
    Services --> Tenant["Tenant Scope Provider"]
    Services --> Data["RMM Data and Device Services"]
    Fetchers --> Loaders["Request Data Loaders"]
    Loaders --> Related["Users, Tags, Scripts, and Machines"]
```

### Component Responsibilities

`ScriptDataFetcher` owns the script resource boundary. It delegates persistence and lifecycle behavior to `ScriptService`, dispatch behavior to `ScriptDispatchService`, and facet generation to `ScriptFilterService`.

`ScriptScheduleDataFetcher` owns schedule lifecycle and target management. In addition to `ScheduleScriptService`, it coordinates `ScheduleScriptDeviceService`, `DeviceService`, `ScriptService`, and `ScriptDispatchService` to manage static device assignments, dynamic criteria, available-device views, and immediate schedule runs.

`ScriptExecutionDataFetcher` uses one execution implementation for multiple ownership scopes. It converts a script, schedule, or software context into an `ExecutionOwnerScope`, then delegates listing and facet operations to `ScriptExecutionService` and `ScriptExecutionFilterService`.

`ScheduleRunDataFetcher` provides the saved-schedule run view. A schedule ID is required for list and filter operations, ensuring that runs are viewed in the context of a saved schedule.

## Resource Relationships

Scripts are reusable definitions. Schedules refer to scripts and target machines. Dispatch creates work for one or more machines, while execution history and schedule runs provide operational feedback.

```mermaid
flowchart TD
    Script["Script Definition"] --> Schedule["Script Schedule"]
    Schedule --> Targeting["Device Assignment or Criteria"]
    Script --> ManualDispatch["Manual Script Dispatch"]
    Schedule --> ScheduledDispatch["Scheduled or Immediate Dispatch"]
    ManualDispatch --> Execution["Script Execution"]
    ScheduledDispatch --> Execution
    Schedule --> ScheduleRun["Schedule Run"]
    Execution --> Output["Standard Output and Error"]
    Execution --> Machine["Machine and Initiator"]
```

## Script Operations

### Queries

`ScriptDataFetcher` exposes the following query behavior:

- `script(id)` decodes a `SCRIPT` Relay ID and retrieves one script.
- `scripts(filter, search, sort, first, after, last, before)` decodes tag and author filter IDs, constructs `ConnectionArgs`, converts them to cursor criteria, and delegates to `ScriptService.list`.
- `scriptFilters(filter)` returns filter facets from `ScriptFilterService`. Author facet values are converted from raw user IDs back to `USER` Relay IDs before the response is returned.

Script list responses use counted Relay-style connections. The mapper preserves the service result while translating it to `GenericEdge` entries and pagination metadata.

### Mutations

The script mutation boundary supports:

- `createScript(input)`: decodes tag IDs, obtains the authenticated user ID from the JWT, and creates a manually sourced script.
- `updateScript(input)`: decodes the script ID and tag IDs before updating.
- `deleteScript(id)`: decodes the script ID and delegates deletion.
- `archiveScript(id)` and `unarchiveScript(id)`: perform lifecycle transitions and emit audited actions.
- `runScript(input)`: decodes the script ID and dispatches a manually sourced run.
- `batchRunScript(input)`: decodes the script ID and dispatches a batch run.

The fetcher does not expose raw persistence identifiers to callers. Inputs use typed global IDs, while services receive raw IDs after decoding.

### Script Fields

The fetcher also resolves fields that require additional processing:

- `envVars` masks environment-variable values through `ScriptEnvVarMapper`.
- `scriptBody` returns the script body and records an audited output-view event for non-mutation reads.
- `tags` uses `scriptTagDataLoader` to batch tag lookup.
- `author` uses `userDataLoader` to batch author lookup.

## Schedule Operations

### Queries

`ScriptScheduleDataFetcher` supports:

- `scriptSchedule(id)` for one schedule.
- `scriptSchedules(filter, search, sort, first, after, last, before)` for counted, cursor-paginated schedule lists.
- `scriptScheduleFilters(filter)` for schedule facets.

Author IDs in schedule filters follow the same decode-before-service and encode-before-response pattern used by script filters.

### Schedule Lifecycle

Schedule mutations include:

- `createScriptSchedule(input)`: decodes referenced script IDs and custom-parameter script IDs, then creates the schedule for the authenticated principal.
- `updateScriptSchedule(input)`: decodes the schedule ID, referenced scripts, and custom-parameter script IDs before updating.
- `deleteScriptSchedule(id)`.
- `archiveScriptSchedule(id)` and `unarchiveScriptSchedule(id)`, both audited.
- `runScheduleJobNow(scheduleId)`, which dispatches an immediate run for the saved schedule.

### Device Targeting

The schedule boundary supports both explicit and criteria-based targeting:

- `setScriptScheduleDevices` replaces the complete device assignment.
- `addDevicesToSchedule` incrementally assigns selected machines and is idempotent.
- `removeDevicesFromSchedule` incrementally removes selected machines.
- `addAllDevicesToSchedule` resolves all matching available devices using the current device filter and search.
- `removeAllDevicesFromSchedule` resolves matching assigned devices and removes them; an empty filter can clear the assignment.
- `setScheduleDeviceCriteria` changes targeting to criteria mode and persists organization, device-type, and operating-system rules.

Criteria targeting is resolved live by the device service. Devices registered later can therefore be included when they match the saved rule.

Setting schedule criteria emits the audited `SCRIPT_SCHEDULE_CRITERIA_SET` action with the selected criteria in the audit details.

### Schedule Fields

The schedule field resolvers provide:

- `scripts`: loads referenced scripts in one service call and restores the schedule's stored order.
- `scriptCustomParams`: returns arguments and environment variables for each scheduled script, masking secret values and re-encoding script IDs.
- `assignedDevices`: returns a counted device connection scoped to assigned machine IDs.
- `availableDevices`: returns a counted connection for supported-platform devices that are not assigned.
- `assignedDeviceFilters` and `availableDeviceFilters`: return filter facets for the respective device sets.
- `deviceCount`: uses `scriptScheduleDeviceCountDataLoader`.
- `author`: uses `userDataLoader`.

The assigned-device resolver intentionally performs its device query synchronously at this boundary. Related machine fields can still use request-level data loaders after the assigned-device connection has been built.

## Execution And Schedule-Run Operations

### Script And Schedule Executions

`ScriptExecutionDataFetcher` provides a common execution-history implementation for three ownership modes:

1. `scriptExecutions(scriptId, ...)` creates an `ExecutionOwnerScope` for a script.
2. `scheduleExecutions(scheduleId, ...)` creates an `ExecutionOwnerScope` for a saved schedule.
3. `softwareExecutions(packageManager, packageName, action, ...)` creates an `ExecutionOwnerScope` for a software action.

Each mode supports counted connections, search, sorting, cursor pagination, and execution filters. Matching filter queries are available through `scriptExecutionFilters`, `scheduleExecutionFilters`, and `softwareExecutionFilters`.

Initiator filter IDs are decoded from `USER` global IDs before the service call. Initiator facet values are encoded again before returning to the client.

### Execution Fields

The execution field resolvers use request-level batching for related data:

- `initiator` loads the initiating user through `userDataLoader`.
- `scriptName` loads the current script through `scriptDataLoader`, rather than relying on a name snapshot stored on the execution.
- `machine` loads the target machine through `machineDataLoader`.
- `stdout` and `stderr` expose command output and are covered by audited output-view handling when meaningful output is returned.

The output audit records the execution, execution ID, and machine ID, which supports traceability for sensitive command results.

### Schedule Runs

`ScheduleRunDataFetcher` supports:

- `scheduleRun(id)`: decodes a `SCHEDULE_RUN` ID and retrieves one run.
- `scheduleRuns(scheduleId, filter, search, sort, ...)`: decodes a `SCRIPT_SCHEDULE` ID and lists runs for that saved schedule.
- `scheduleRunFilters(scheduleId, filter, search)`: returns run facets for the saved schedule.
- `initiator`: resolves the run initiator through `userDataLoader`.

A schedule ID is mandatory for both list and facet operations. This keeps the run view scoped to a saved schedule and delegates tenant-aware access decisions to `ScheduleRunService` and `ScheduleRunFilterService`.

## Request And Data Flow

The standard list request follows a consistent transformation pipeline.

```mermaid
sequenceDiagram
    participant Client as GraphQL Client
    participant Fetcher as Data Fetcher
    participant Codec as Relay ID Codec
    participant Mapper as GraphQL Mapper
    participant Service as RMM Service
    participant Loader as Data Loader

    Client->>Fetcher: Send query with global IDs and connection arguments
    Fetcher->>Codec: Decode typed global IDs
    Fetcher->>Mapper: Convert connection arguments
    Fetcher->>Service: List using raw IDs, filters, and cursor criteria
    Service-->>Fetcher: Return counted domain results
    Fetcher->>Mapper: Map results to GraphQL connection
    Fetcher->>Loader: Batch related user, tag, script, or machine lookups
    Loader-->>Client: Return resolved GraphQL fields
    Fetcher-->>Client: Return connection and facets
```

For mutations, the same ID boundary applies before the domain service is called. Authenticated user identity is obtained from the Spring Security context or the injected `AuthPrincipal`, depending on the operation.

## Relay ID Handling

The module uses `RelayIdCodec` to enforce typed global identifiers. The principal mappings are:

| Domain object | Relay node type |
| --- | --- |
| Script | `SCRIPT` |
| Script schedule | `SCRIPT_SCHEDULE` |
| Script execution | `SCRIPT_EXECUTION` |
| Schedule run | `SCHEDULE_RUN` |
| User | `USER` |
| Tag | `TAG` |
| Machine | `MACHINE` |

Inputs are decoded before they reach services. Facet values and nested response values are encoded before they reach GraphQL clients. This is particularly important for author, initiator, tag, machine, and nested scheduled-script references.

## Security, Auditing, And Data Protection

### Authentication

Manual script operations derive the current user from the authenticated JWT. Schedule device mutations receive an `AuthPrincipal` directly. The authenticated identity is passed to services for creation, dispatch, and device-assignment operations.

### Tenant Scoping

The fetchers do not implement tenant filtering themselves. Their service dependencies are documented as resolving tenant scope through the tenant provider. This keeps tenant isolation in the domain-service layer while allowing the GraphQL boundary to remain focused on transport conversion.

### Audited Operations

The module marks security-sensitive lifecycle and output operations for auditing:

- Script archive and unarchive.
- Script body output viewing.
- Script execution standard-output and standard-error viewing.
- Schedule archive and unarchive.
- Schedule criteria changes.

### Secret Masking

Script environment variables are masked when exposed through GraphQL. Secret values are replaced with `null`, while non-secret values remain available. The same masking behavior is applied to scheduled-script custom parameters.

## Pagination, Filtering, And Sorting

All major list operations use the shared connection pattern:

1. GraphQL receives `first`, `after`, `last`, and `before`.
2. The fetcher builds `ConnectionArgs`.
3. The resource-specific mapper converts arguments to `CursorPaginationCriteria`.
4. The service performs the filtered and sorted query.
5. The mapper returns a counted `GenericEdge` connection.

Filtering follows the same boundary rules:

- Decode global IDs in filter inputs before calling services.
- Preserve text search and sort inputs as service parameters.
- Ask filter services for raw facet values.
- Re-encode identity-based facet values for the client.

## Operational Process Flows

### Manual Script Run

```mermaid
flowchart TD
    Start["Client Requests Manual Run"] --> Decode["Decode Script Global ID"]
    Decode --> Identity["Read Authenticated User"]
    Identity --> Dispatch["Dispatch Script With Manual Source"]
    Dispatch --> Accepted["Return Dispatch Response"]
    Dispatch --> History["Execution History Becomes Queryable"]
```

### Scheduled Device Selection

```mermaid
flowchart TD
    Schedule["Load Script Schedule"] --> Mode{{"Selection Mode?"}}
    Mode -->|"Explicit Devices"| Explicit["Add, Remove, or Replace Machine IDs"]
    Mode -->|"Criteria"| Criteria["Persist Device Criteria"]
    Explicit --> Dispatch["Schedule Dispatch Uses Assigned Devices"]
    Criteria --> Live["Resolve Matching Devices at Run Time"]
    Live --> Dispatch
    Dispatch --> Runs["Create Schedule Run and Executions"]
```

## Failure And Consistency Considerations

- Invalid or incorrectly typed Relay IDs are rejected at the GraphQL boundary by the codec rather than being passed as raw identifiers.
- Validation annotations such as `@Valid` and `@NotBlank` protect required inputs before service execution.
- Missing related entities are handled defensively by field resolvers. For example, absent initiators return `null`, and a missing script for an execution produces a `null` script name.
- Secret environment values are never returned by the environment-variable field resolvers.
- Schedule device operations return the refreshed schedule after mutation, allowing clients to render the resulting assignment state immediately.
- Execution script names are resolved from the current script record, so renamed scripts are reflected without rewriting historical execution documents.

## Extension Guidance

When extending Script Automation:

1. Keep GraphQL-to-domain conversion in the relevant data fetcher.
2. Use the correct `NodeType` for every Relay ID decode and encode operation.
3. Delegate tenant-aware business rules to the domain service layer.
4. Use the existing mapper and counted-connection conventions for list fields.
5. Add auditing when exposing command content, changing lifecycle state, or modifying schedule targeting.
6. Mask newly exposed secret-bearing fields before returning them to GraphQL.
7. Prefer request-level data loaders for repeated user, tag, script, or machine relationships.

The module therefore acts as a stable GraphQL contract over the RMM script domain: it standardizes identity handling, pagination, authorization context, auditing, sensitive-data masking, and related-object resolution while leaving persistence and orchestration to the service layer.
