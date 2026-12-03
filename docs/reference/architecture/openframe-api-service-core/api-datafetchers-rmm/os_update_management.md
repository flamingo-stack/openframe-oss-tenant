# Os Update Management

## Overview

The Os Update Management module exposes the operating-system inventory, update, history, and policy capabilities of OpenFrame's remote monitoring and management API. It is implemented by four GraphQL DGS data fetchers in the `openframe-api-service-core` library and runs in this repository's OpenFrame API service.

The module supports four related views of operating-system management:

- Device operating-system state, pending updates, and update history.
- OS update records and the devices affected by each update.
- OS update policies and policy assignment operations.
- OS versions and the devices currently running each version.

All four fetchers are conditionally registered only when `openframe.rmm.os-update.enabled` is set to `true`. The fetchers translate GraphQL arguments into service-layer filters and cursor criteria, delegate business operations to OS update services, and map service results into GraphQL connection or response types.

The implementation comes from the [OpenFrame OSS Library `DeviceOsDataFetcher`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/DeviceOsDataFetcher.java), [OpenFrame OSS Library `OsUpdateDataFetcher`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/OsUpdateDataFetcher.java), [OpenFrame OSS Library `OsUpdatePolicyDataFetcher`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/OsUpdatePolicyDataFetcher.java), and [OpenFrame OSS Library `OsVersionDataFetcher`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/OsVersionDataFetcher.java).

## Architectural Position

The module is an API boundary rather than an update executor. It does not itself install operating-system updates. Instead, it provides GraphQL access to the update state and policy data maintained by the underlying OS update services and repositories.

The service is assembled from the `com.openframe.oss:openframe-api-service-core` artifact at version `7.0.11`. The fetchers use shared API DTOs, mappers, cursor-pagination types, device documents, and request-scoped data loaders supplied by the OpenFrame API stack.

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Api["OpenFrame API Service"]
    Api --> Toggle{{"OS Update Feature Enabled?"}}
    Toggle -->|"true"| Fetchers["OS Update Data Fetchers"]
    Toggle -->|"false"| Disabled["OS Update GraphQL Components Not Registered"]
    Fetchers --> Services["OS Update Services"]
    Services --> Repositories["OS Update Repositories and Device Data"]
    Services --> Mappers["GraphQL Response Mappers"]
    Mappers --> Api
```

The gateway route for the API service is configured as `/api/**` in this repository's shared deployment configuration. The exact GraphQL endpoint path and schema names are owned by the API application and its GraphQL schema configuration.

## Component Responsibilities

### Device Os Data Fetcher

`DeviceOsDataFetcher` provides machine-centric operating-system information:

- `deviceOsState(machineId)` delegates to `DeviceOsStateService.findOsState`.
- `deviceOsPendingUpdates(machineId)` delegates to `DeviceOsPendingUpdateService.listPendingUpdates`.
- `deviceOsUpdateHistory(machineId, first, after)` delegates to `DeviceOsUpdateHistoryService.listUpdateHistory` and returns a cursor-based connection.

The fetcher uses `DeviceOsGraphQLMapper` to convert the `first` and `after` arguments into `CursorPaginationCriteria` and to convert the history result into `GenericConnection<GenericEdge<DeviceOsUpdateHistoryEntryResponse>>`.

This component is useful when a client already knows a machine and needs its current OS state, actionable pending updates, or historical update activity.

### Os Update Data Fetcher

`OsUpdateDataFetcher` provides update-centric queries:

- `osUpdates(filter, sort, first, after)` lists OS update records.
- `osUpdateFilters(filter)` returns filter values applicable to the update query.
- `osUpdate(id)` retrieves one update by identifier.
- `osUpdateDevices(osUpdateId, filter, sort, first, after)` lists devices associated with one update.
- `osUpdateDeviceFilters(osUpdateId, filter)` returns filters for that device list.

The fetcher maps GraphQL inputs into repository-facing `OsUpdateFilter` and `OsUpdateDeviceFilter` objects. It also derives an `OsUpdateDeviceScope` from the update filter. That scope is placed in the `DataFetcherResult` local context when listing updates, allowing nested device-count fields to calculate counts for the same scope as the parent list.

Three nested fields are backed by a request-scoped data loader named `osUpdateDeviceCountsDataLoader`:

- `pendingDeviceCount`
- `installedDeviceCount`
- `failedDeviceCount`

The three fields share one `OsUpdateDeviceCounts` load for a given update and scope. This avoids repeating the underlying count lookup when a client requests multiple counters in the same selection. If no local scope is present, the fetcher uses `OsUpdateDeviceScope.EVERY_DEVICE`.

The nested `machine` field on `OsUpdateDevice` uses the shared `machineDataLoader` and loads the machine by the device response's `machineId`. This keeps device-to-machine resolution batched and consistent with other API modules.

### Os Update Policy Data Fetcher

`OsUpdatePolicyDataFetcher` manages policy definitions and policy assignment support:

- `osUpdatePolicies()` lists all policies.
- `osUpdatePolicy(id)` retrieves one policy.
- `deviceOsUpdatePolicy(machineId)` finds the policy assigned to a machine.
- `osUpdatePolicyAssignableDevices(first, after, last, before, search, sort)` lists devices that can receive a policy.
- `osUpdatePolicyDeviceCounts(organizationIds)` returns device counts for selected organizations.
- `createOsUpdatePolicy(input)` creates a policy.
- `updateOsUpdatePolicy(id, input)` updates a policy.
- `deleteOsUpdatePolicy(id)` deletes a policy and returns its identifier.

The assignable-device query supports forward and backward connection arguments. `ConnectionArgs` captures those arguments, `GraphQLDeviceMapper` converts them into cursor criteria, and `OsUpdatePolicyService` performs the query with optional search and sorting.

### Os Version Data Fetcher

`OsVersionDataFetcher` provides OS-version inventory:

- `osVersions(filter, first, after)` lists versions, optionally restricted to organization identifiers.
- `osVersionDevices(osVersion, organizationIds, first, after)` lists devices running a selected version.

The nested `machine` field on `OsVersionDevice` also uses `machineDataLoader`, loading the full `Machine` document from the device's machine identifier. Both list operations return cursor-based generic connections.

## Query And Mutation Flow

The fetchers follow a consistent boundary pattern: receive GraphQL input, map it to service-layer types, call a domain service, and map the result back to GraphQL output.

```mermaid
sequenceDiagram
    participant Client as GraphQL Client
    participant Fetcher as OS Update Fetcher
    participant Mapper as GraphQL Mapper
    participant Service as OS Update Service
    participant Store as Data Store
    Client->>Fetcher: Submit query or mutation
    Fetcher->>Mapper: Convert filters and cursor arguments
    Mapper-->>Fetcher: Service filter and pagination types
    Fetcher->>Service: Invoke domain operation
    Service->>Store: Read or write OS update data
    Store-->>Service: Domain result
    Service-->>Fetcher: Response or query result
    Fetcher->>Mapper: Convert response to GraphQL DTO
    Mapper-->>Fetcher: Connection or response DTO
    Fetcher-->>Client: GraphQL result
```

For policy mutations, the same sequence applies, except the service operation writes policy data and the fetcher returns the created, updated, or deleted result.

## Data Flow By Use Case

### Inspect A Device

A client supplies a `machineId` to the device OS queries. The device fetcher calls the corresponding state, pending-update, or history service. History requests are paginated using `first` and `after`, which prevents a large device history from being returned in one response.

```mermaid
flowchart TD
    Start["Machine Identifier"] --> State["Device OS State Query"]
    Start --> Pending["Pending OS Updates Query"]
    Start --> History["OS Update History Query"]
    State --> StateService["DeviceOsStateService"]
    Pending --> PendingService["DeviceOsPendingUpdateService"]
    History --> HistoryMapper["DeviceOsGraphQLMapper"]
    HistoryMapper --> HistoryService["DeviceOsUpdateHistoryService"]
    StateService --> StateResponse["OS State Response"]
    PendingService --> PendingResponse["Pending Update Responses"]
    HistoryService --> HistoryResponse["Cursor Connection Response"]
```

### Inspect An Update And Its Devices

An update list can be filtered and sorted. The resulting device scope is preserved as local context. When nested count fields are selected, the count loader receives both the update identifier and the scope, so counts represent the same device population used by the parent query.

```mermaid
flowchart TD
    Filter["Update Filter and Scope"] --> UpdateQuery["osUpdates Query"]
    UpdateQuery --> UpdateService["OsUpdateService"]
    UpdateService --> UpdateConnection["OS Update Connection"]
    UpdateConnection --> CountField["Nested Device Count Field"]
    Filter --> Scope["OsUpdateDeviceScope"]
    Scope --> CountField
    CountField --> CountLoader["osUpdateDeviceCountsDataLoader"]
    CountLoader --> Counts["Pending, Installed, and Failed Counts"]
    UpdateId["OS Update Identifier"] --> DeviceQuery["osUpdateDevices Query"]
    DeviceQuery --> DeviceService["OsUpdateDeviceService"]
    DeviceService --> DeviceConnection["OS Update Device Connection"]
    DeviceConnection --> MachineLoader["machineDataLoader"]
    MachineLoader --> Machine["Machine Document"]
```

### Manage A Policy

Policy management has separate read and write paths. Reads can identify policies, find the policy for a machine, count affected devices, or discover assignable devices. Writes pass `OsUpdatePolicyInput` to the policy service for creation or update, while deletion passes the policy identifier.

```mermaid
flowchart LR
    PolicyClient["Policy Client"] --> PolicyFetcher["OsUpdatePolicyDataFetcher"]
    PolicyFetcher --> PolicyService["OsUpdatePolicyService"]
    PolicyService --> PolicyStore["Policy Repository"]
    PolicyService --> DeviceStore["Machine Repository"]
    PolicyStore --> PolicyResult["Policy Response"]
    DeviceStore --> DeviceResult["Assignable Devices and Counts"]
    PolicyResult --> PolicyFetcher
    DeviceResult --> PolicyFetcher
    PolicyFetcher --> PolicyClient
```

### Inventory OS Versions

OS version queries aggregate or filter version information and can then expand a selected version into its devices. The device expansion uses the same shared machine data loader as update-device queries.

## Pagination, Filtering, And Sorting

The module uses cursor pagination throughout its list-oriented APIs:

- `first` and `after` are used by device OS history, OS updates, OS update devices, OS versions, and OS-version devices.
- Policy assignable devices additionally accept `last` and `before` for backward pagination.
- `SortInput` is accepted by update lists, update-device lists, and assignable-device lists.
- Filter input objects are converted before service invocation rather than being passed directly to repositories.

The mapper layer is important because it isolates GraphQL-specific argument shapes from service and repository types. It also centralizes conversion to `CursorPaginationCriteria` and connection response structures.

## Feature Availability And Configuration

Every fetcher is annotated with the same conditional property:

```yaml
openframe:
  rmm:
    os-update:
      enabled: true
```

When the property is not enabled, the four fetcher components are not registered by Spring Boot. Consequently, their queries and mutations are unavailable from the running GraphQL API. The module does not provide a fallback implementation in the supplied components.

The feature flag controls API registration only. It does not, by itself, describe scheduling, update installation, device execution, or persistence configuration. Those behaviors belong to the OS update services and the client-side update components that report machine state and update results.

## Error And Null Behavior

The supplied fetchers preserve service-layer behavior rather than defining a separate error protocol:

- `osUpdate(id)` converts an empty `Optional` into a `null` GraphQL response.
- Other service calls return their service result directly, allowing the API framework and service layer to determine how failures are represented.
- Nested machine fields are asynchronous and depend on the shared machine data loader resolving the referenced machine identifier.
- Policy deletion returns the requested identifier after the service completes successfully.

Clients should treat nullable single-resource responses as a possible not-found result and should use connection metadata when traversing paginated lists.

## Performance Characteristics

Several implementation choices reduce redundant work:

1. Cursor pagination limits the amount of update, history, device, and version data returned per request.
2. `osUpdateDeviceCountsDataLoader` caches the counts for an update and device scope within a request, so requesting pending, installed, and failed counts does not require three independent loads.
3. `machineDataLoader` batches machine resolution for `OsUpdateDevice` and `OsVersionDevice` fields.
4. `DataFetcherResult.localContext` carries the update device scope without adding scope fields to the public response model.
5. Mapper-based conversion keeps API transport concerns out of the underlying service and repository contracts.

## Operational Boundaries

The module should be understood as the read and policy-management surface for OS update data:

- It exposes OS state and update history reported for machines.
- It exposes update records, device-level status counts, and affected-device lists.
- It exposes policy assignment and policy lifecycle operations.
- It exposes OS-version inventory and version-to-device relationships.
- It does not directly execute operating-system package installation.
- It does not define the persistence schema in the supplied components.
- It does not define authentication or authorization rules in the supplied components. Those are applied by the surrounding API and security layers.

## Source Components

The four core components are maintained in the OpenFrame OSS Library and consumed by this repository's API service:

| Component | Responsibility | Source |
| --- | --- | --- |
| `DeviceOsDataFetcher` | Device state, pending updates, and history | [Source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/DeviceOsDataFetcher.java) |
| `OsUpdateDataFetcher` | Update records, devices, filters, and status counts | [Source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/OsUpdateDataFetcher.java) |
| `OsUpdatePolicyDataFetcher` | Policy queries, assignment support, and mutations | [Source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/OsUpdatePolicyDataFetcher.java) |
| `OsVersionDataFetcher` | OS-version and version-device inventory | [Source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/OsVersionDataFetcher.java) |

## Summary

Os Update Management gives the OpenFrame GraphQL API a focused operating-system management surface. Its four conditional DGS fetchers separate device inspection, update inventory, policy lifecycle management, and OS-version reporting while sharing cursor pagination, mapper conversion, service delegation, and request-scoped data loading. The result is an API module that can present current OS posture and update progress efficiently without coupling GraphQL resolvers directly to storage or update-execution mechanics.
