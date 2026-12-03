# OS Update Management

The OS Update Management area exposes GraphQL access to machine OS state, pending updates, update history, OS update records, policy management, and OS-version inventory. It is supplied by `com.openframe.oss:openframe-api-service-core` version `7.0.11` and runs in the tenant's `openframe-api` service.

## Feature Gate

`DeviceOsDataFetcher`, `OsUpdateDataFetcher`, `OsUpdatePolicyDataFetcher`, and `OsVersionDataFetcher` are registered only when `openframe.rmm.os-update.enabled` is `true`.

## Components And Operations

| Component | Main operations |
| --- | --- |
| `DeviceOsDataFetcher` | `deviceOsState`, `deviceOsPendingUpdates`, and paginated `deviceOsUpdateHistory`. |
| `OsUpdateDataFetcher` | `osUpdates`, `osUpdateFilters`, `osUpdate`, `osUpdateDevices`, and device filters. It also resolves pending, installed, and failed counts. |
| `OsUpdatePolicyDataFetcher` | Lists, creates, updates, and deletes policies; finds a machine's policy; queries assignable devices and organization counts. |
| `OsVersionDataFetcher` | Lists OS versions and devices running a selected version. |

All list methods map cursor arguments through GraphQL mappers and return generic connection types. Policy assignment supports forward and backward pagination, search, and sorting.

## Data Flow

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Fetchers["OS Update Fetchers"]
    Fetchers --> Mappers["GraphQL Mappers"]
    Mappers --> Services["OS Update Services"]
    Services --> Stores["OS Update and Device Stores"]
    Stores --> Services
    Services --> Fetchers
    Fetchers --> Client
```

`OsUpdateDataFetcher` carries the device scope derived from the parent filter in `DataFetcherResult.localContext`. The request-scoped `osUpdateDeviceCountsDataLoader` uses the update ID and scope to resolve pending, installed, and failed counts without repeating the same load. Device fields on update and version responses use `machineDataLoader`.

## Boundary Behavior

The fetchers translate GraphQL filters into `OsUpdateFilter`, `OsUpdateDeviceFilter`, policy inputs, and cursor criteria, then delegate business logic to the service layer. They do not install updates or define repository behavior. A missing update is returned as `null`, while other errors follow the application's GraphQL error handling.

Source files are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm).