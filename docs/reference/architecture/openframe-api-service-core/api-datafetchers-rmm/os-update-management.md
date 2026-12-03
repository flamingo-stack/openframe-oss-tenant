# Os Update Management

The Os Update Management module exposes the operating-system update domain through the OpenFrame GraphQL API. It lets callers inspect device operating-system state, discover pending updates, review update history, browse update records and their affected devices, manage update policies, and analyze operating-system versions across organizations.

The module is implemented in the `com.openframe.oss:openframe-api-service-core` library at version `7.0.11`. In this tenant, that library runs as part of the `openframe-api` service. The four data fetchers described here are supplied by the OpenFrame OSS Library:

- [DeviceOsDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/DeviceOsDataFetcher.java)
- [OsUpdateDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/OsUpdateDataFetcher.java)
- [OsUpdatePolicyDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/OsUpdatePolicyDataFetcher.java)
- [OsVersionDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/OsVersionDataFetcher.java)

## Scope And Responsibilities

Os Update Management is an API-facing module rather than an operating-system update engine. Its responsibilities are to:

1. Translate GraphQL arguments into service-layer filters, scopes, sorting, and cursor pagination.
2. Delegate reads and policy changes to dedicated operating-system update services.
3. Map service results into GraphQL response and connection types.
4. Resolve related machines through request-scoped data loaders.
5. Expose aggregate device counts without repeating the same count query for each requested field.
6. Enable or disable all four fetchers as one feature through `openframe.rmm.os-update`.

The fetchers do not contain update installation logic. Installation state and history are consumed through the service interfaces and response DTOs owned by the library.

## Architecture Overview

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Api["OpenFrame API"]
    Api --> Gate{"OS Update Feature Enabled?"}
    Gate -->|"true"| Fetchers["OS Update Data Fetchers"]
    Gate -->|"false"| Disabled["Fetchers Not Registered"]
    Fetchers --> DeviceService["Device OS Services"]
    Fetchers --> UpdateService["OS Update Services"]
    Fetchers --> PolicyService["OS Update Policy Service"]
    Fetchers --> VersionService["OS Version Service"]
    DeviceService --> Data["Repositories and Domain Data"]
    UpdateService --> Data
    PolicyService --> Data
    VersionService --> Data
```

All fetchers are DGS components and use Spring constructor injection. The `@ConditionalOnProperty` annotation on each class requires `openframe.rmm.os-update.enabled` to have the value `true`; otherwise, the GraphQL handlers are not registered by Spring.

## Component Responsibilities

### Device Os Data Fetcher

`DeviceOsDataFetcher` provides machine-centric operating-system information:

- `deviceOsState(machineId)` delegates to `DeviceOsStateService.findOsState`.
- `deviceOsPendingUpdates(machineId)` delegates to `DeviceOsPendingUpdateService.listPendingUpdates`.
- `deviceOsUpdateHistory(machineId, first, after)` delegates to `DeviceOsUpdateHistoryService.listUpdateHistory` and converts the result into a cursor connection.

The history query accepts forward pagination arguments and returns `GenericConnection<GenericEdge<DeviceOsUpdateHistoryEntryResponse>>`. Pagination conversion is centralized in `DeviceOsGraphQLMapper`.

### Os Update Data Fetcher

`OsUpdateDataFetcher` provides update-centric views and related device information:

- `osUpdates(filter, sort, first, after)` lists update records.
- `osUpdateFilters(filter)` returns filter values for the update list.
- `osUpdate(id)` retrieves one update or returns `null` when no record is found.
- `osUpdateDevices(osUpdateId, filter, sort, first, after)` lists devices associated with an update.
- `osUpdateDeviceFilters(osUpdateId, filter)` returns filters for the device list.
- `pendingDeviceCount` resolves the pending count for an `OsUpdate` result.
- `installedDeviceCount` resolves the installed count for an `OsUpdate` result.
- `failedDeviceCount` resolves the failed count for an `OsUpdate` result.
- The `machine` field on `OsUpdateDevice` resolves the corresponding `Machine` object.

The update list converts the incoming GraphQL filter twice: once to an `OsUpdateFilter` used to query updates, and once to an `OsUpdateDeviceScope` used to preserve the device scope for aggregate counts. That scope is attached as the DGS local context of the returned `DataFetcherResult`.

### Os Update Policy Data Fetcher

`OsUpdatePolicyDataFetcher` manages policy definitions and their device assignments:

- `osUpdatePolicies()` lists policies.
- `osUpdatePolicy(id)` retrieves a policy.
- `deviceOsUpdatePolicy(machineId)` finds the policy assigned to a machine.
- `osUpdatePolicyAssignableDevices(first, after, last, before, search, sort)` lists devices that can be assigned to a policy.
- `osUpdatePolicyDeviceCounts(organizationIds)` returns device counts for selected organizations.
- `createOsUpdatePolicy(input)` creates a policy.
- `updateOsUpdatePolicy(id, input)` updates a policy.
- `deleteOsUpdatePolicy(id)` deletes a policy and returns the deleted identifier.

Assignable-device queries support both forward and backward cursor arguments. The fetcher builds `ConnectionArgs`, converts them with `GraphQLDeviceMapper`, and delegates the resulting pagination criteria to `OsUpdatePolicyService`.

### Os Version Data Fetcher

`OsVersionDataFetcher` provides organization-scoped operating-system version reporting:

- `osVersions(filter, first, after)` lists OS versions. When a filter is supplied, its organization identifiers are passed to `OsVersionService`; when absent, the organization scope is `null`.
- `osVersionDevices(osVersion, organizationIds, first, after)` lists devices running a selected OS version.
- The `machine` field on `OsVersionDevice` resolves the corresponding `Machine` through the shared machine data loader.

## Query And Mutation Surface

The following table summarizes the handlers implemented by the module.

| Operation | Handler | Main Inputs | Result Shape |
|---|---|---|---|
| Query | `deviceOsState` | `machineId` | Device OS state |
| Query | `deviceOsPendingUpdates` | `machineId` | List of pending updates |
| Query | `deviceOsUpdateHistory` | `machineId`, `first`, `after` | Cursor connection |
| Query | `osUpdates` | Filter, sort, `first`, `after` | Cursor connection plus scoped count context |
| Query | `osUpdateFilters` | Update filter | Update filter values |
| Query | `osUpdate` | `id` | One update or `null` |
| Query | `osUpdateDevices` | Update ID, device filter, sort, pagination | Device cursor connection |
| Query | `osUpdateDeviceFilters` | Update ID, device filter | Device filter values |
| Query | `osUpdatePolicies` | None | List of policies |
| Query | `osUpdatePolicy` | Policy `id` | One policy |
| Query | `deviceOsUpdatePolicy` | `machineId` | Machine policy |
| Query | `osUpdatePolicyAssignableDevices` | Cursor arguments, search, sort | Counted machine connection |
| Query | `osUpdatePolicyDeviceCounts` | Organization IDs | Policy device counts |
| Query | `osVersions` | Organization filter, pagination | OS version connection |
| Query | `osVersionDevices` | OS version, organization IDs, pagination | Device cursor connection |
| Mutation | `createOsUpdatePolicy` | Policy input | Created policy |
| Mutation | `updateOsUpdatePolicy` | Policy `id`, policy input | Updated policy |
| Mutation | `deleteOsUpdatePolicy` | Policy `id` | Deleted policy ID |

The exact GraphQL field nullability and input definitions are provided by the library's GraphQL schema and DTO contracts. The fetchers establish operation names and service delegation shown above.

## Request Data Flow

```mermaid
sequenceDiagram
    participant Client as GraphQL Client
    participant Dgs as OS Update Fetcher
    participant Mapper as GraphQL Mapper
    participant Service as Domain Service
    participant Loader as Data Loader
    participant Store as Data Store

    Client->>Dgs: Submit OS update query
    Dgs->>Mapper: Convert filters and pagination
    Mapper-->>Dgs: Domain criteria
    Dgs->>Service: Execute domain operation
    Service->>Store: Read or write OS update data
    Store-->>Service: Domain result
    Service-->>Dgs: Query result
    Dgs->>Mapper: Convert to GraphQL response
    Dgs-->>Client: Return connection or response
    Client->>Dgs: Request related machine or count field
    Dgs->>Loader: Load by machine or count key
    Loader-->>Dgs: Batched related data
    Dgs-->>Client: Return resolved field
```

For a normal list operation, the fetcher performs four conceptual stages: argument conversion, service delegation, result conversion, and GraphQL response assembly. Related fields may be resolved later by DGS field handlers and data loaders.

## Filtering, Sorting, And Pagination

### Update Lists

`osUpdates` accepts `OsUpdateFilterInput`, `SortInput`, `first`, and `after`. The mapper produces:

- `OsUpdateFilter`, which controls the update query.
- `OsUpdateDeviceScope`, which records the organizations or device scope associated with the request.
- `CursorPaginationCriteria`, which controls the requested page.

The result is converted to a generic edge-based connection. `osUpdateDevices` follows the same pattern with an `OsUpdateDeviceFilter` and update identifier.

### Device OS History

`deviceOsUpdateHistory` uses forward cursor pagination. The fetcher does not manually interpret cursors; it delegates conversion to `DeviceOsGraphQLMapper` and returns the mapped connection.

### Policy Assignment Devices

Policy assignment supports `first` and `after` for forward traversal, `last` and `before` for backward traversal, plus search and sorting. These values are first grouped into `ConnectionArgs`, then translated to the service-layer pagination type.

### OS Version Reports

OS version and OS-version-device queries use forward cursor pagination. Organization identifiers can scope both the version list and the device list.

## Data Loader And Count Behavior

`OsUpdateDataFetcher` uses two named DGS data loaders:

- `osUpdateDeviceCountsDataLoader` loads pending, installed, and failed counts.
- `machineDataLoader` resolves a machine by its machine identifier.

The three count fields share a single `OsUpdateDeviceCounts` result. When a client requests more than one count for the same update, the loader key allows the request-scoped loader cache to reuse the loaded counts rather than issuing one count query per field.

The count key contains the update identifier and the `OsUpdateDeviceScope`. This is important because the same update can be displayed under a scoped device list. If no local context is present, the fetcher uses `OsUpdateDeviceScope.EVERY_DEVICE`.

```mermaid
flowchart TD
    Update["OsUpdate Result"] --> Pending["pendingDeviceCount"]
    Update --> Installed["installedDeviceCount"]
    Update --> Failed["failedDeviceCount"]
    Pending --> Key["Update ID and Device Scope"]
    Installed --> Key
    Failed --> Key
    Key --> Counts["OS Update Device Counts Loader"]
    Counts --> PendingValue["Pending Count"]
    Counts --> InstalledValue["Installed Count"]
    Counts --> FailedValue["Failed Count"]
```

Machine relationships for `OsUpdateDevice` and `OsVersionDevice` are also resolved asynchronously through `machineDataLoader`, which prevents each list item from requiring an independent machine lookup.

## Policy Lifecycle

```mermaid
stateDiagram-v2
    [*] --> NotConfigured
    NotConfigured --> Configured: Create policy
    Configured --> Configured: Update policy
    Configured --> NotConfigured: Delete policy
    Configured --> Assigned: Assign devices through policy input
    Assigned --> Configured: Device assignment changes
    Configured --> [*]
    NotConfigured --> [*]
```

The fetcher exposes the policy lifecycle but does not define policy evaluation or assignment persistence itself. Those concerns are delegated to `OsUpdatePolicyService` and its underlying data and domain components.

## Feature Activation And Runtime Integration

Every fetcher is guarded by the same property:

```yaml
openframe:
  rmm:
    os-update:
      enabled: true
```

When the property is not set to `true`, Spring does not register the fetchers. As a result, the Os Update Management GraphQL operations are unavailable from this service instance. The property should therefore be enabled consistently with the deployment's intended RMM feature set.

The tenant's runtime dependency is the OpenFrame OSS Library artifact `com.openframe.oss:openframe-api-service-core:7.0.11`. The library's data fetchers use DTOs, mappers, and services from that artifact and related OpenFrame library artifacts. The tenant's API service supplies the application runtime and configuration in which those components execute.

## Error And Empty-Result Semantics

The fetcher layer makes only limited result decisions:

- `osUpdate(id)` converts an empty `Optional` into a `null` GraphQL result.
- `deleteOsUpdatePolicy(id)` returns the identifier after delegating deletion.
- List operations return the service-produced connection or list, including an empty result when no records match.
- Service, repository, validation, and authorization failures are not caught by these fetchers; they remain subject to the API's normal exception and GraphQL error handling.

## Extension Guidance

Changes to this module should preserve the separation between GraphQL concerns and domain behavior:

1. Add or change GraphQL arguments in the corresponding fetcher and schema contract.
2. Use the existing mapper to translate GraphQL inputs rather than constructing repository filters directly in the fetcher.
3. Keep business rules in the appropriate OS update service.
4. Preserve cursor connection conversion through the existing mapper utilities.
5. Use request-scoped data loaders for repeated machine or aggregate lookups.
6. Keep the feature-property guard consistent across all OS update fetchers.
7. Update the library source implementation when changing behavior owned by `openframe-api-service-core`, because these fetchers run from the library artifact rather than being defined in the tenant repository.

## Source Components

The implementation sources for this module are:

- [DeviceOsDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/DeviceOsDataFetcher.java)
- [OsUpdateDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/OsUpdateDataFetcher.java)
- [OsUpdatePolicyDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/OsUpdatePolicyDataFetcher.java)
- [OsVersionDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/OsVersionDataFetcher.java)
