# Api Datafetchers Rmm

## Purpose

The Api Datafetchers Rmm module exposes the Remote Monitoring and Management (RMM) GraphQL surface for OpenFrame. It is implemented by DGS data fetchers in the OpenFrame OSS Library and runs inside this repository's `openframe/services/openframe-api` service. The fetchers translate GraphQL queries, mutations, and nested-field requests into calls to RMM application services.

The module covers four operational areas:

- Ad-hoc command dispatch and script execution.
- Operating-system update state, history, policies, and versions.
- Software inventory, package actions, bundles, and software schedules.
- Vulnerability inventory and display-name normalization.

The implementation is consumed from the pinned `com.openframe.oss:openframe-api-service-core` dependency at version `7.0.11`. The source files are maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm).

## Architecture Overview

The module is an API adapter layer rather than a persistence layer. Each fetcher is a Spring/DGS component that validates or decodes request values, delegates domain work to a service, and maps service results into GraphQL connection or response types.

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Gateway["OpenFrame API Service"]
    Gateway --> Fetchers["RMM DGS Data Fetchers"]
    Fetchers --> Relay["Relay ID Codec and Input Mapping"]
    Fetchers --> Services["RMM Application Services"]
    Services --> Repositories["RMM Repositories and Read Models"]
    Services --> Dispatch["Device and Agent Dispatch"]
    Fetchers --> Loaders["Request DataLoaders"]
    Loaders --> Shared["Machines, Users, Scripts, Tags"]
```

### Runtime Boundaries

- **GraphQL boundary:** `@DgsQuery`, `@DgsMutation`, and `@DgsData` methods define top-level operations and nested fields.
- **Identity boundary:** Relay global IDs are decoded before service calls and encoded again in response facets or returned machine identifiers. Authenticated user IDs come from the JWT principal.
- **Service boundary:** RMM services own tenant scoping, business rules, persistence, dispatch, and read-model selection.
- **Batching boundary:** DataLoader-backed field resolvers batch machine, user, script, tag, device-count, and schedule-count lookups per request.
- **Configuration boundary:** OS-update and software fetchers are conditionally registered using `openframe.rmm.os-update.enabled` and `openframe.rmm.software.enabled`.

## Request and Response Flow

```mermaid
sequenceDiagram
    participant Client
    participant DGS as "DGS Resolver"
    participant Codec as "Relay ID Codec"
    participant Service as "RMM Service"
    participant Store as "Repository or Read Model"

    Client->>DGS: GraphQL query or mutation
    DGS->>Codec: Decode global ids when required
    DGS->>Service: Validate, normalize, and delegate
    Service->>Store: Query or update tenant-scoped data
    Store-->>Service: Domain result
    Service-->>DGS: Response or page result
    DGS->>Codec: Encode ids in facet and list outputs
    DGS-->>Client: GraphQL response
```

## Common API Conventions

### Connections and Pagination

Most list operations accept Relay-style `first`, `after`, `last`, and `before` arguments. Fetchers convert these values into `CursorPaginationCriteria` or use the shared page-cursor adapter. Results are returned as generic or counted connections with edges, cursors, and totals where supported.

### Filtering and Facets

Filter input objects are passed to specialized services after any required ID conversion. Filter operations return facet structures used by dashboards to populate filter controls. Facet values representing users, tags, scripts, or other Relay nodes are re-encoded before being returned so clients can submit them consistently.

### Authentication and Auditing

Mutations that initiate work obtain the current user from `AuthPrincipal` and the Spring Security JWT context, or from DGS `@AuthenticationPrincipal` injection. Archive, schedule, output-view, install, update, and criteria changes are annotated with auditing metadata where the source code defines it. Script and execution output is therefore both field-resolved and audit-aware.

### Nested Data

Nested fields use `@DgsData`. DataLoader-backed fields prevent repeated lookups across a page, while direct fields perform lightweight projection or masking. Secret environment-variable values are masked before they are exposed through script and schedule responses.

## Sub-Module Documentation

The detailed fetcher groups are documented in the following verified files:

- [Command and Execution](command-and-execution.md) — commands, scripts, script schedules, executions, and schedule runs.
- [OS Update Management](os-update-management.md) — device OS state, updates, policies, update history, and OS versions.
- [Software Management](software-management.md) — software inventory, bundles, actions, installation and update dispatch, and software schedules.
- [Security and Vulnerability](security-and-vulnerability.md) — software display names and vulnerability inventory.

## Capability Map

| Capability | Representative operations | Main collaborators |
|---|---|---|
| Command dispatch | `runCommand`, `batchRunCommand`, `cancelExecution` | `CommandDispatchService` |
| Script lifecycle | `script`, `scripts`, `createScript`, `updateScript`, `archiveScript`, `unarchiveScript`, `deleteScript` | `ScriptService`, `ScriptFilterService` |
| Script execution | `runScript`, `batchRunScript`, `scriptExecutions`, `scheduleExecutions`, `softwareExecutions` | `ScriptDispatchService`, `ScriptExecutionService` |
| Script scheduling | `scriptSchedules`, schedule CRUD, device assignment, `runScheduleJobNow` | `ScheduleScriptService`, `ScheduleScriptDeviceService` |
| OS update inventory | `osUpdates`, `osUpdate`, `osUpdateDevices`, pending updates, history | OS update services and `OsUpdateGraphQLMapper` |
| OS update policy | Policy list, CRUD, assignable devices, device counts | `OsUpdatePolicyService` |
| Software inventory | `softwares`, `software`, device software, vulnerabilities | `SoftwareInventoryService` |
| Software operations | Bundles, install, update, adopt, auto-update | Bundle and installation/update services |
| Software scheduling | Software schedule CRUD, device assignment, criteria | `SoftwareScheduleService`, `DeviceService` |
| Vulnerability inventory | Vulnerability list, device views, filters | `VulnerabilityInventoryService` |

## OS Update Data Flow

```mermaid
flowchart TD
    UpdateQuery["OS Update Query"] --> UpdateFetcher["OsUpdateDataFetcher"]
    UpdateFetcher --> UpdateMapper["OsUpdateGraphQLMapper"]
    UpdateMapper --> UpdateService["OS Update Services"]
    UpdateService --> UpdatePage["Update Connection"]
    UpdateFetcher --> Counts["Device Counts DataLoader"]
    Counts --> CountScope["Update and Device Scope"]
    DeviceQuery["Device OS Query"] --> DeviceOsFetcher["DeviceOsDataFetcher"]
    DeviceOsFetcher --> DeviceOsServices["State, Pending, and History Services"]
    DeviceOsFetcher --> History["Cursor History Connection"]
```

OS-update fetchers are enabled only when `openframe.rmm.os-update.enabled` is `true`. `OsUpdateDataFetcher` preserves the device scope derived from organization filters as local GraphQL context, allowing pending, installed, and failed counts to use the same scope. Machine fields on update-device and OS-version-device results are loaded through the shared machine DataLoader.

## Software and Scheduling Flow

```mermaid
flowchart TD
    SoftwareQuery["Software or Schedule Request"] --> SoftwareFetcher["Software Fetcher"]
    SoftwareFetcher --> Inventory["Inventory and Schedule Services"]
    Inventory --> DeviceSelection["Device Selection and Filters"]
    DeviceSelection --> RelayIds["Relay ID Decode and Encode"]
    SoftwareFetcher --> DispatchServices["Installation, Update, or Script Dispatch"]
    DispatchServices --> AgentFleet["Managed Devices"]
    SoftwareFetcher --> NestedFields["Nested Device, User, and Output Fields"]
```

Software bundles and schedules use device-selection helpers to distinguish assigned devices from available devices. When enabled, the software read model narrows selection to machines containing a requested software item. Mutations decode machine and bundle global IDs before changing assignments. Script schedules additionally support criteria-based targeting so matching devices can be resolved dynamically.

## Relay IDs and Tenant Scoping

The GraphQL layer presents stable node identifiers rather than exposing raw persistence IDs. Fetchers decode IDs using `RelayIdCodec` with an explicit `NodeType`, including scripts, script schedules, executions, machines, users, tags, software bundles, and software schedules. Filter facet values are transformed in the reverse direction before reaching the client.

The fetchers do not implement tenant authorization themselves. Their service collaborators perform tenant-aware lookup and mutation handling, as indicated by the source documentation for script, execution, and schedule services. Authentication is still required at the mutation boundary for operations that record an initiator or audit event.

## Conditional Availability

The following feature switches control component registration:

| Feature area | Property | Affected fetchers |
|---|---|---|
| OS updates | `openframe.rmm.os-update.enabled=true` | `DeviceOsDataFetcher`, `OsUpdateDataFetcher`, `OsUpdatePolicyDataFetcher`, `OsVersionDataFetcher` |
| Software and vulnerabilities | `openframe.rmm.software.enabled=true` | Software inventory, bundle, schedule, action, installation, name, and vulnerability fetchers |

`CommandDataFetcher`, `ScriptDataFetcher`, `ScriptExecutionDataFetcher`, `ScriptScheduleDataFetcher`, and `ScheduleRunDataFetcher` are registered as DGS components without the feature conditions shown above.

## Dependency and Delivery Context

The service consumes the following OpenFrame OSS Library artifacts at version `7.0.11` for this API surface:

- `com.openframe.oss:openframe-api-service-core` — fetcher implementations and RMM service layer.
- `com.openframe.oss:openframe-api-lib` — shared API and GraphQL support types.
- `com.openframe.oss:openframe-core` — shared utilities such as software display-name normalization.
- `com.openframe.oss:openframe-data-mongo-sync` — RMM repositories and Mongo-backed domain services.
- `com.openframe.oss:openframe-security-core` and `com.openframe.oss:openframe-security-oauth` — authenticated principal and security integration.

The repository publishes the `com.openframe:openframe-api` service artifact at `1.0.0-SNAPSHOT`; this module is runtime code assembled into that service rather than an independently deployed process.

## Source References

All fetcher implementations documented here come from the pinned OpenFrame OSS Library source tree:

- [RMM fetcher package](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm)
- [OpenFrame API service core](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core)

For deployment and runtime configuration, refer to the platform configuration supplied with the service; this module does not define deployment routes or standalone endpoints.
