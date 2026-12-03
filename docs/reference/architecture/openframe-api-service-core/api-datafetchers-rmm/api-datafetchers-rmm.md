# Api Datafetchers Rmm

## Purpose

The Api Datafetchers Rmm module is the GraphQL resolver layer for OpenFrame's remote monitoring and management (RMM) capabilities. It is implemented in the `openframe-api-service-core` library and runs as part of this repository's `openframe/services/openframe-api` service.

The module translates GraphQL queries, mutations, and nested field selections into calls to RMM application services. It is intentionally thin: validation, tenant scoping, persistence, dispatch, filtering, and integration with device and software read models remain in the injected services. The resolvers add API-specific behavior such as Relay identifier conversion, cursor pagination, authorization-context extraction, DataLoader usage, conditional feature activation, and audit annotations.

The source implementation is supplied by [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/CommandDataFetcher.java) and is consumed through the pinned `com.openframe.oss:openframe-api-service-core` 7.0.11 dependency.

## Module Scope

The module exposes five closely related RMM areas:

- **Command Dispatch**: Run, batch-run, and cancel ad-hoc commands.
- **Operating-System Updates**: Inspect device OS state, pending updates, update history, update records, policies, and OS versions.
- **Script Automation**: Manage scripts, schedules, executions, assigned devices, and script output.
- **Software Management**: Browse inventory and vulnerabilities, create bundles and schedules, install or update packages, adopt software, and inspect execution results.
- **Nested Resource Resolution**: Resolve machines, users, tags, scripts, counts, names, and protected output fields without duplicating lookup logic in each top-level query.

## Architecture Overview

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Api["OpenFrame API Service"]
    Api --> Fetchers["Api Datafetchers Rmm"]
    Fetchers --> Mapper["GraphQL Mappers and Relay Codec"]
    Fetchers --> Services["RMM Application Services"]
    Services --> Data["MongoDB and RMM Read Models"]
    Fetchers --> Loaders["Request DataLoaders"]
    Loaders --> Shared["Machines, Users, Scripts, Tags"]
    Fetchers --> Audit["Audit Interceptors"]
    Services --> Dispatch["Command and Package Dispatch"]
```

All classes are registered as Netflix DGS components. Query and mutation methods are annotated with `@DgsQuery` and `@DgsMutation`; nested fields use `@DgsData`. The gateway routes API traffic to the API service, while the fetchers delegate domain work to RMM services and return GraphQL DTOs or Relay connections.

## Request Lifecycle

```mermaid
sequenceDiagram
    participant Client as "GraphQL Client"
    participant Resolver as "RMM Datafetcher"
    participant Codec as "Relay ID Codec"
    participant Service as "RMM Service"
    participant Loader as "Request DataLoader"

    Client->>Resolver: Query or mutation with global ids
    Resolver->>Codec: Decode ids and normalize arguments
    Resolver->>Service: Apply filter, sort, pagination, and user context
    Service-->>Resolver: Domain result or dispatch result
    Resolver->>Loader: Resolve requested nested fields in batches
    Loader-->>Resolver: Machines, users, scripts, or tags
    Resolver-->>Client: GraphQL response and Relay connection
```

## Common API Conventions

### Relay Identifiers

Script, schedule, software bundle, machine, user, tag, execution, and related identifiers commonly arrive as Relay global IDs. Resolvers decode them before calling application services and encode selected facet values or mutation results before returning them. This keeps GraphQL identifiers opaque while allowing services and repositories to operate on raw IDs.

The principal examples are `ScriptDataFetcher`, `ScriptScheduleDataFetcher`, `ScriptExecutionDataFetcher`, `SoftwareBundleDataFetcher`, `SoftwareScheduleDataFetcher`, and `SoftwareInstallUpdatedDataFetcher`.

### Cursor Connections

Most list operations accept forward or backward cursor arguments: `first`, `after`, `last`, and `before`. Mappers convert these arguments to `ConnectionArgs` or `CursorPaginationCriteria`; returned pages are converted to generic counted or uncounted Relay connections. Software and vulnerability resolvers use the shared `PageCursors` adapter, while script, schedule, and OS-update resolvers use their domain GraphQL mappers.

### Tenant And User Context

RMM services own tenant scoping. Mutations that need the initiating user obtain the ID from `AuthPrincipal`, either through `@AuthenticationPrincipal` or the Spring Security context and JWT. The resolver passes that ID to services for ownership, dispatch, and audit behavior.

### Conditional Features

OS-update fetchers are enabled only when `openframe.rmm.os-update.enabled` is `true`. Software and vulnerability fetchers are enabled when `openframe.rmm.software.enabled` is `true`. This prevents GraphQL handlers for disabled capabilities from being registered in the running API.

## Command Dispatch

### CommandDataFetcher

`CommandDataFetcher` exposes three mutations backed by `CommandDispatchService`:

- `runCommand`: Dispatch one validated `RunCommandInput` for the current user.
- `batchRunCommand`: Dispatch a validated `BatchRunCommandInput` for the current user.
- `cancelExecution`: Cancel an execution identified by `CancelExecutionInput`.

Each operation returns `DispatchResponse`. The resolver extracts the user ID from the authenticated JWT for run operations, while cancellation delegates the supplied input directly to the service.

## Operating-System Update Data

### DeviceOsDataFetcher

`DeviceOsDataFetcher` is enabled by `openframe.rmm.os-update.enabled`. It provides device-centric OS information:

- `deviceOsState(machineId)` returns the current `DeviceOsStateResponse`.
- `deviceOsPendingUpdates(machineId)` returns pending updates.
- `deviceOsUpdateHistory(machineId, first, after)` returns a cursor connection of update-history entries.

### OsUpdateDataFetcher

`OsUpdateDataFetcher` provides update-centric queries:

- `osUpdates` lists updates with typed filters, sorting, and cursor pagination.
- `osUpdateFilters` returns available update facets.
- `osUpdate(id)` retrieves one update.
- `osUpdateDevices` lists devices affected by an update.
- `osUpdateDeviceFilters` returns facets for devices of one update.

The `osUpdates` resolver places the calculated `OsUpdateDeviceScope` in the GraphQL local context. Nested count fields use that scope to resolve `pendingDeviceCount`, `installedDeviceCount`, and `failedDeviceCount` through `osUpdateDeviceCountsDataLoader`. This preserves the device scope used by the parent list and batches repeated count requests. `OsUpdateDevice.machine` uses `machineDataLoader`.

### OsUpdatePolicyDataFetcher

`OsUpdatePolicyDataFetcher` manages OS-update policies and their device assignments:

- Queries: `osUpdatePolicies`, `osUpdatePolicy`, `deviceOsUpdatePolicy`, `osUpdatePolicyAssignableDevices`, and `osUpdatePolicyDeviceCounts`.
- Mutations: `createOsUpdatePolicy`, `updateOsUpdatePolicy`, and `deleteOsUpdatePolicy`.

Assignable devices use device cursor pagination, optional search, and sorting. Policy mutations delegate all policy lifecycle rules to `OsUpdatePolicyService`.

### OsVersionDataFetcher

`OsVersionDataFetcher` exposes `osVersions` and `osVersionDevices`, optionally constrained by organization IDs. The nested `OsVersionDevice.machine` field is resolved through `machineDataLoader`, avoiding one direct machine lookup per result row.

## Script Automation

### ScriptDataFetcher

`ScriptDataFetcher` is the primary script CRUD and dispatch resolver. It provides:

- Queries: `script`, `scripts`, and `scriptFilters`.
- Mutations: `createScript`, `updateScript`, `deleteScript`, `archiveScript`, `unarchiveScript`, `runScript`, and `batchRunScript`.
- Nested fields: `Script.envVars`, `Script.scriptBody`, `Script.tags`, and `Script.author`.

Script and tag IDs are decoded before service calls. Author and tag facet values are re-encoded as User and Tag global IDs before being returned. Environment variables are masked for display, and script bodies are separately audited when viewed. Script and batch execution use the current user and `ExecutionSource.MANUAL`.

### ScriptScheduleDataFetcher

`ScriptScheduleDataFetcher` manages saved script schedules:

- Queries: `scriptSchedule`, `scriptSchedules`, and `scriptScheduleFilters`.
- Lifecycle mutations: create, update, delete, archive, and unarchive a schedule.
- Device mutations: replace, add, remove, add all, and remove all devices.
- Criteria mutation: `setScheduleDeviceCriteria` stores organization, device-type, and OS-type targeting rules.
- Dispatch mutation: `runScheduleJobNow` starts an ad-hoc run.

Nested fields include scripts, custom parameters, assigned devices, available devices, device facets, device count, and author. Script IDs, machine IDs, schedule IDs, and author facet values are converted between raw and global forms at the resolver boundary. Secret environment-variable values are masked. Device selection can be explicit or criteria-based, with device queries delegated to `DeviceService`.

### ScriptExecutionDataFetcher

`ScriptExecutionDataFetcher` serves execution history for three ownership models:

- `scriptExecutions` and `scriptExecutionFilters` for one script.
- `scheduleExecutions` and `scheduleExecutionFilters` for one script schedule.
- `softwareExecutions` and `softwareExecutionFilters` for a package-manager software action.

It also provides `scriptExecution` for a single execution. The resolver maps each owner to `ExecutionOwnerScope`, decodes initiator IDs, and delegates filtering and pagination to the execution services. Nested initiator, script name, and machine fields use shared DataLoaders. `stdout` and `stderr` are audited when non-empty output is read.

### ScheduleRunDataFetcher

`ScheduleRunDataFetcher` exposes schedule-run history through `scheduleRun`, `scheduleRuns`, and `scheduleRunFilters`. Schedule and run IDs are decoded using their expected Relay node types. Initiator facet values are re-encoded as User global IDs, and the `ScheduleRun.initiator` field is batched through `userDataLoader`.

## Software Management

### SoftwareDataFetcher

`SoftwareDataFetcher` exposes software inventory and vulnerability relationships:

- Inventory: `software`, `softwares`, `deviceSoftware`, `softwareDevices`, and associated filter queries.
- Vulnerability views: `softwareVulnerabilities`.
- Automatic updates: `softwareAutoUpdatePolicy`, `turnOnSoftwareAutoUpdate`, and `turnOffSoftwareAutoUpdate`.
- Nested name behavior: `Software.os` derives the OS from fleet source, while `Software.name` is normalized by `SoftwareNames` in `SoftwareNameDataFetcher`.

List methods translate GraphQL sorting and cursor arguments into the service's page model. The resolver passes vulnerability filters and sort direction to the software inventory service and uses the software bundle Relay node type when decoding auto-update bundle IDs.

### SoftwareNameDataFetcher

`SoftwareNameDataFetcher` resolves display names for both `Software.name` and `AffectedSoftware.name`. It delegates normalization to the shared `SoftwareNames.displayName`, using the software name and bundle identifier so package-specific identifiers can produce a useful display value.

### SoftwareBundleDataFetcher

`SoftwareBundleDataFetcher` supports package deployment preparation:

- Queries: `softwareBundle`.
- Mutations: create a bundle stub, add or remove selected devices, add or remove all matching devices, submit a bundle, and delete a bundle.
- Nested fields: device count, assigned devices, available devices, and both device-filter sets.

Machine IDs and bundle IDs are decoded at the API boundary. Available-device queries can optionally be narrowed to devices that have a selected software item when the software read model is enabled. The bundle resolver obtains enabled package managers from `PackageManagerAvailability` and delegates device selection to `DeviceService`.

### SoftwareInstallUpdatedDataFetcher

`SoftwareInstallUpdatedDataFetcher` exposes package actions:

- `installSoftware` starts package installation and records the `SOFTWARE_INSTALL` audit action.
- `updateSoftware` starts package update and records the `SOFTWARE_UPDATE` audit action.
- `adoptSoftware` adopts software on selected machines and returns machine IDs re-encoded as Machine global IDs.

The service receives the authenticated user and the appropriate execution source. Input machine IDs are decoded before installation, update, or adoption.

### SoftwareScheduleDataFetcher

`SoftwareScheduleDataFetcher` provides software scheduling:

- `softwareSchedule` retrieves one schedule.
- `softwareSchedules` lists schedules.
- Mutations create, update, delete, archive, unarchive, assign, add, remove, and criteria-select devices.
- Nested fields expose assigned and available devices, device filters, device count, and author.

Software schedule IDs and machine IDs are decoded before service calls. Enabled package managers constrain available-device filtering. Schedule lifecycle and criteria operations are annotated with audit actions, while device lists are resolved through `DeviceService` and `SoftwareScheduleService`.

### SoftwareActionDataFetcher

`SoftwareActionDataFetcher` provides package-action history:

- `softwareAction` retrieves one action.
- `softwareActions` lists actions with search, filters, sorting, and cursor pagination.
- `softwareActionFilters` returns action facets.
- `softwareActionExecutions` lists affected devices for an encoded action identity.
- `softwareActionExecutionFilters` returns device-level facets.

The composite `SoftwareActionId` is decoded into execution, bundle, and schedule identifiers before detail-service calls. Device stdout and stderr are exposed through one field resolver and audited when output is present.

### VulnerabilityDataFetcher

`VulnerabilityDataFetcher` exposes vulnerability inventory and device impact:

- Queries: `vulnerability`, `vulnerabilities`, `vulnerabilityFilters`, `deviceVulnerabilityFilters`, `deviceVulnerabilities`, and `vulnerabilityDevices`.

The resolver translates GraphQL sort fields to Fleet read-model order keys and supports exploited and minimum-severity filters. Device impact uses either the software read model or Fleet pagination, depending on configuration. When the read model is unavailable, device-filter results intentionally return empty facets rather than implying that no devices exist.

## DataLoader And Nested-Field Strategy

Nested fields are designed to batch related lookups within one GraphQL request:

| Field | Loader | Purpose |
| --- | --- | --- |
| `OsUpdateDevice.machine` | `machineDataLoader` | Resolve the affected machine. |
| `OsVersionDevice.machine` | `machineDataLoader` | Resolve the OS-version machine. |
| `Script.tags` | `scriptTagDataLoader` | Resolve all tags for a script. |
| `Script.author` | `userDataLoader` | Resolve the script author. |
| `ScriptExecution.initiator` | `userDataLoader` | Resolve the execution initiator. |
| `ScriptExecution.scriptName` | `scriptDataLoader` | Resolve the current script name. |
| `ScriptExecution.machine` | `machineDataLoader` | Resolve the execution machine. |
| `ScheduleRun.initiator` | `userDataLoader` | Resolve the schedule-run initiator. |
| `ScriptSchedule.deviceCount` | `scriptScheduleDeviceCountDataLoader` | Batch schedule device counts. |
| `SoftwareSchedule.author` | `userDataLoader` | Resolve the schedule author. |

This arrangement prevents repeated per-row database calls and lets the API preserve response shape without storing duplicated machine or user snapshots in every RMM document.

## Security And Auditing

Validation is applied with Jakarta Bean Validation on inputs and, where applicable, `@Validated` on the resolver class. Authentication is read from Spring Security and passed to services for operations that mutate state or dispatch work.

Sensitive or consequential operations are audited through `@Audited`, including script archive and unarchive, script output access, schedule archive and unarchive, schedule criteria changes, software installation and updates, software schedule lifecycle changes, and software execution output access. Script environment variables and scheduled-script environment variables mask secret values before they reach GraphQL clients.

## Dependency Boundaries

The module depends primarily on the following library areas:

- `openframe-api-service-core`: GraphQL DTOs, mappers, RMM services, and shared API infrastructure.
- `openframe-core`: Shared software-name normalization utilities.
- `openframe-data-mongo-sync`: Device, software, OS-update, script, schedule, and vulnerability persistence models and services.
- `openframe-security-core` and `openframe-security-oauth`: Authenticated principal and JWT integration.
- `openframe-oss-lib` Relay and audit utilities: Global ID encoding and audit interception.

The tenant service consumes these libraries at the versions recorded in the repository ecosystem metadata. The datafetchers themselves do not publish a separate API artifact; they are packaged into the API service image delivered by this repository.

## Operational Considerations

- Enable OS-update handlers only when the corresponding OS-update services and data are available.
- Enable software and vulnerability handlers only when the software capability is configured.
- Preserve Relay node types when adding a resolver; decoding a global ID with the wrong node type should fail rather than silently selecting another resource.
- Prefer existing DataLoaders for nested machine, user, script, tag, and count fields.
- Keep tenant enforcement in application services so every entry point applies the same boundary.
- Treat output fields and secret environment variables as sensitive data and retain their audit or masking behavior.
- Use cursor arguments consistently so dashboard pagination remains stable across RMM tabs.

## Source Components

The module consists of the following resolver components from the pinned OpenFrame OSS Library source:

- `CommandDataFetcher`
- `DeviceOsDataFetcher`
- `OsUpdateDataFetcher`
- `OsUpdatePolicyDataFetcher`
- `OsVersionDataFetcher`
- `ScheduleRunDataFetcher`
- `ScriptDataFetcher`
- `ScriptExecutionDataFetcher`
- `ScriptScheduleDataFetcher`
- `SoftwareActionDataFetcher`
- `SoftwareBundleDataFetcher`
- `SoftwareDataFetcher`
- `SoftwareInstallUpdatedDataFetcher`
- `SoftwareNameDataFetcher`
- `SoftwareScheduleDataFetcher`
- `VulnerabilityDataFetcher`

Each source file is owned by OpenFrame OSS Library and is linked from the module source reference above; this repository supplies the runtime service composition and delivery configuration rather than duplicating those library implementations.
