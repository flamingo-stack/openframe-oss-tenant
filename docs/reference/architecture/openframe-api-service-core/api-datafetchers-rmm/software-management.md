# Software Management

Software Management is the GraphQL-facing RMM module for discovering installed software, assessing software exposure, organizing software operations, and dispatching installation or update work to managed devices. In this tenant deployment, the implementation is supplied by the `openframe-api-service-core` artifact from OpenFrame OSS Library and runs in the OpenFrame API service.

The module is enabled only when the `openframe.rmm.software.enabled` property is `true`. Its five data fetchers expose inventory, actions, bundles, installation and adoption operations, and schedules. They translate Relay-encoded GraphQL identifiers into internal identifiers, apply pagination and filtering, delegate domain work to software services, and attach audit records to operational mutations.

## Module Scope

The Software Management module covers these capabilities:

- Software inventory queries across the tenant and for individual devices.
- Vulnerability-oriented software queries and software filter discovery.
- Software action history and per-device execution output.
- Software bundle creation, device assignment, submission, and deletion.
- Immediate software installation, update, and adoption operations.
- Software auto-update policy lookup and toggling.
- Scheduled software installation or update workflows, including device criteria, archiving, and lifecycle management.
- Device selection constrained by enabled package managers and, where available, the software read model.

The module does not implement device persistence, package-manager execution, authentication, or GraphQL pagination itself. Those responsibilities are delegated to services and shared infrastructure supplied by the same library ecosystem.

## Runtime Architecture

The deployed OpenFrame API assembles the Software Management module from the upstream `com.openframe.oss:openframe-api-service-core` artifact, pinned by this repository at version `7.0.11`. The source components documented here are from OpenFrame OSS Library at commit `7a569d782b661df3a80986fb78063b66ec1c244b`.

```mermaid
flowchart LR
    Client["GraphQL Client"] --> API["OpenFrame API"]
    API --> Fetchers["Software Data Fetchers"]
    Fetchers --> Inventory["Software Inventory Services"]
    Fetchers --> Actions["Software Action Services"]
    Fetchers --> Bundles["Software Bundle Services"]
    Fetchers --> Install["Install And Update Services"]
    Fetchers --> Schedules["Software Schedule Services"]
    Inventory --> Data["RMM Software Data And Read Models"]
    Actions --> Data
    Bundles --> Devices["Device Services"]
    Schedules --> Devices
    Install --> Execution["Execution And Package Management"]
    Fetchers --> Security["JWT Authentication And Relay IDs"]
    Fetchers --> Audit["Audit Logging"]
```

### Component Responsibilities

| Component | Responsibility | Main collaborators |
| --- | --- | --- |
| `SoftwareDataFetcher` | Inventory, device relationships, vulnerability views, and auto-update operations | `SoftwareInventoryService`, `SoftwareAutoUpdateService`, `SoftwareBundleService`, `RelayIdCodec` |
| `SoftwareActionDataFetcher` | Action history, action-device execution details, and protected output fields | `SoftwareActionService`, `SoftwareActionDetailService` |
| `SoftwareBundleDataFetcher` | Bundle lifecycle and assigned or available device selection | `SoftwareBundleService`, `SoftwareInventoryService`, `DeviceService`, `GraphQLDeviceMapper`, `PackageManagerAvailability` |
| `SoftwareInstallUpdatedDataFetcher` | Immediate installation, update, and adoption dispatch | `SoftwareInstallUpdateManagementService`, `RelayIdCodec` |
| `SoftwareScheduleDataFetcher` | Scheduled software operation lifecycle and schedule device management | `SoftwareScheduleService`, `DeviceService`, `GraphQLDeviceMapper`, `PackageManagerAvailability` |

All five fetchers are Spring GraphQL DGS components. The first four relevant groups and the schedule fetcher are conditional on the software feature property, so disabling the property removes the Software Management GraphQL surface from the application context.

## Request And Data Flow

A typical request follows a consistent boundary pattern: the client submits Relay identifiers and GraphQL inputs, a fetcher validates and normalizes them, a domain service performs the operation, and the fetcher maps the result back to GraphQL DTOs or connections.

```mermaid
sequenceDiagram
    participant Client as GraphQL Client
    participant Fetcher as Software Fetcher
    participant Relay as Relay ID Codec
    participant Service as Domain Service
    participant Store as RMM Data Services
    Client->>Fetcher: Query or mutation with filters and IDs
    Fetcher->>Relay: Decode global identifiers when required
    Fetcher->>Service: Pass normalized input and current user
    Service->>Store: Read inventory or persist operation state
    Store-->>Service: Domain result
    Service-->>Fetcher: Response or dispatch result
    Fetcher-->>Client: GraphQL response
```

For list queries, the fetchers resolve cursor arguments into an internal page and page size, call the relevant service, and convert the `PageResult` into a counted Relay-style connection. Bundle and schedule device fields use the device mapper to convert connection arguments and device filters into device-service criteria.

## Inventory And Vulnerability Queries

`SoftwareDataFetcher` exposes the inventory read side of the module.

| GraphQL field | Behavior |
| --- | --- |
| `software` | Finds one software record by its identifier and returns `null` when it is absent. |
| `softwares` | Lists software with search, sorting, cursor pagination, filters, and an extracted vulnerable-only condition. |
| `deviceSoftware` | Lists software installed on one machine using the same connection conventions. |
| `softwareDevices` | Lists devices associated with a software record. |
| `softwareVulnerabilities` | Lists vulnerability records for software, including optional field and direction sorting. |
| `softwareFilters` | Returns filter values for the tenant-level software list. |
| `deviceSoftwareFilters` | Returns filter values for software installed on a specific machine. |
| `softwareDeviceFilters` | Returns filter values for devices associated with a software record. |
| `softwareAutoUpdatePolicy` | Reads the auto-update policy for a software record. |

The `Software.os` field is resolved from the software record's fleet source through `FleetSoftwareOs`. This keeps operating-system derivation centralized rather than duplicating it in the GraphQL response model.

The inventory queries use `PageCursors` to normalize `first` and `after` or `last` and `before`. This gives list consumers a common connection shape containing edges and a total count while allowing the underlying service to use page-based access.

## Software Actions And Execution Output

`SoftwareActionDataFetcher` provides the action-history view of software operations.

- `softwareAction` retrieves one action by identifier.
- `softwareActions` lists actions with filters, search, sorting, and cursor pagination.
- `softwareActionFilters` returns filter values for the action list.
- `softwareActionExecutions` decodes a composite `SoftwareActionId` and returns device-level execution details for its execution, bundle, and schedule dimensions.
- `softwareActionExecutionFilters` returns filter values for those device-level execution details.

The `SoftwareActionDevice.stdout` and `SoftwareActionDevice.stderr` fields are resolved lazily. Both fields use the same resolver, selecting the requested output by field name. The resolver is audited as a `SCRIPT_OUTPUT_VIEW` against an `EXECUTION` target, and output is recorded only when the returned text has content. Audit details include execution and machine identifiers.

This output-level audit boundary is important: merely listing action metadata does not expose command output, while reading standard output or standard error creates an auditable access event.

## Software Bundles

A software bundle is a reusable operation definition associated with a set of machines. `SoftwareBundleDataFetcher` manages its lifecycle and the device-selection experience.

### Bundle Lifecycle

| GraphQL mutation | Behavior |
| --- | --- |
| `createSoftwareBundle` | Creates a bundle stub for the authenticated user. |
| `addDevicesToSoftwareBundle` | Decodes machine IDs and adds the devices to a bundle. |
| `removeDevicesFromSoftwareBundle` | Decodes machine IDs and removes the devices from a bundle. |
| `addAllDevicesToSoftwareBundle` | Selects all matching devices, optionally narrowed to devices containing a software record, then assigns them. |
| `removeAllDevicesFromSoftwareBundle` | Selects all matching devices and removes them from the bundle. |
| `submitSoftwareBundle` | Decodes the bundle ID and submits the bundle input to the software bundle service. |
| `deleteSoftwareBundle` | Deletes a bundle for the authenticated user. |

The bundle ID is decoded as a `SOFTWARE_BUNDLE` Relay node ID. Machine IDs are decoded as `MACHINE` node IDs. The fetcher obtains the authenticated user ID from the JWT for operations that create, modify, submit, or delete a bundle.

### Bundle Device Fields

The `SoftwareBundle` object supplies these computed fields:

- `deviceCount` counts the machine IDs stored on the bundle, returning zero for a missing list.
- `assignedDevices` queries the stored machine IDs through `DeviceService`, with device filters, search, sorting, and cursor pagination.
- `availableDevices` queries devices that are not already assigned and supports optional narrowing to machines containing selected software.
- `assignedDeviceFilters` returns filter values for assigned devices.
- `availableDeviceFilters` returns filter values for available devices.

Device selection is constrained by the package managers reported by `PackageManagerAvailability`. The fetcher deliberately does not apply an operating-system restriction at selection time because the packages selected at submission determine the applicable platforms. When the software read model is enabled and a `softwareId` is supplied, selection is narrowed to machine IDs found in that read model; otherwise, the software identifier is ignored for this purpose.

## Immediate Installation, Update, And Adoption

`SoftwareInstallUpdatedDataFetcher` provides direct operations that dispatch package work to devices.

| GraphQL mutation | Behavior | Audit action |
| --- | --- | --- |
| `installSoftware` | Validates software-management input and dispatches installation using `PACKAGE_INSTALLATION` as the execution source. | `SOFTWARE_INSTALL` |
| `updateSoftware` | Validates software-management input and dispatches updates using `PACKAGE_UPDATE` as the execution source. | `SOFTWARE_UPDATE` |
| `adoptSoftware` | Decodes machine IDs, asks the management service to adopt software, and re-encodes the returned machine IDs. | No fetcher-level audit annotation shown |

Installation and update audit records include machine IDs, package names or software IDs, and execution IDs when the dispatch result is non-empty. The current authenticated user is passed to the management service for all three operations.

Adoption preserves the API boundary: input machine IDs are Relay-global IDs, internal processing uses raw machine IDs, and the response returns Relay-global machine IDs.

## Software Schedules

`SoftwareScheduleDataFetcher` manages recurring or delayed software operations. Schedule identifiers are decoded as `SOFTWARE_SCHEDULE` Relay IDs, and machine identifiers are decoded as `MACHINE` Relay IDs.

### Schedule Lifecycle Operations

| GraphQL field | Behavior | Audit action where defined |
| --- | --- | --- |
| `softwareSchedule` | Retrieves one schedule by ID. | — |
| `softwareSchedules` | Lists schedules. | — |
| `createSoftwareSchedule` | Creates a schedule from packages, action, timing, update settings, auto-update settings, and machine IDs. | `SOFTWARE_SCHEDULE_CREATE` |
| `updateSoftwareSchedule` | Decodes the schedule and machine IDs and updates schedule configuration. | `SOFTWARE_SCHEDULE_UPDATE` |
| `deleteSoftwareSchedule` | Deletes a schedule. | `SOFTWARE_SCHEDULE_DELETE` |
| `archiveSoftwareSchedule` | Archives a schedule. | `SOFTWARE_SCHEDULE_ARCHIVE` |
| `unarchiveSoftwareSchedule` | Restores an archived schedule. | `SOFTWARE_SCHEDULE_UNARCHIVE` |
| `setSoftwareScheduleDevices` | Replaces the schedule's device set. | — |
| `addDevicesToSoftwareSchedule` | Adds devices to the schedule. | — |
| `removeDevicesFromSoftwareSchedule` | Removes devices from the schedule. | — |
| `setSoftwareScheduleDeviceCriteria` | Stores organization, device-type, and operating-system criteria. | `SOFTWARE_SCHEDULE_CRITERIA_SET` |

Schedule mutations use the authenticated principal supplied by Spring Security. Creation and update audit details capture schedule identity, packages, timing, repeat configuration, update settings, and auto-update state when applicable.

### Schedule Device Fields

The `SoftwareSchedule` object exposes:

- `assignedDevices`, which queries devices explicitly assigned to the schedule.
- `availableDevices`, which excludes assigned devices and applies enabled package-manager constraints.
- `assignedDeviceFilters` and `availableDeviceFilters`, which expose filter values for the corresponding device sets.
- `deviceCount`, which asks the schedule service for the current count.
- `author`, which loads the creator through the `userDataLoader` and returns `null` when no creator is recorded.

Like bundles, schedules do not impose a platform restriction during device selection. Package definitions carry the package-manager and platform implications, so the schedule can select from all otherwise eligible devices.

## Security And Identifier Boundaries

The module uses several consistent safeguards:

1. **Feature gating:** Every software fetcher is conditional on `openframe.rmm.software.enabled=true`.
2. **Authentication context:** User-sensitive operations derive the current user from `AuthPrincipal` and the authenticated JWT, or receive the authenticated principal directly.
3. **Relay node typing:** Bundle, schedule, and machine IDs are decoded with an expected Relay node type. This prevents an identifier for one resource kind from being silently used as another kind.
4. **Input validation:** Mutation inputs are annotated with `@Valid`; required schedule identifiers use `@NotBlank`.
5. **Audited sensitive operations:** Installation, update, schedule lifecycle changes, schedule criteria changes, and execution-output reads have explicit audit metadata.
6. **Output access control trail:** Standard output and standard error are not copied into a general-purpose field resolver; they are returned through an audited field resolver.

## State And Processing Model

The read and write paths are separated conceptually. Inventory, vulnerability, action, and schedule queries read service-managed views. Mutations create or change bundles and schedules, or dispatch work to the client execution layer. Action execution details then provide the operational outcome for inspection.

```mermaid
flowchart TD
    Start["User Starts Software Operation"] --> Choice{{"Immediate Or Scheduled?"}}
    Choice -->|"Immediate"| Dispatch["Dispatch Install Or Update"]
    Choice -->|"Scheduled"| Bundle["Create Bundle Or Schedule"]
    Bundle --> Select["Select Eligible Devices"]
    Select --> Submit["Submit Operation"]
    Submit --> Dispatch
    Dispatch --> Execute["Client Executes Package Work"]
    Execute --> Action["Software Action And Device Result"]
    Action --> Inventory["Inventory And Vulnerability Read Models"]
    Action --> Audit["Audit Record"]
    Inventory --> Review["Review Software State"]
```

The fetchers themselves do not execute packages. They hand normalized requests to the service layer, which connects the API operation to the client and package-management subsystems represented elsewhere in the OpenFrame client and service architecture.

## Integration Points

The module depends on the following shared concerns:

- **GraphQL DGS:** `@DgsQuery`, `@DgsMutation`, and `@DgsData` expose root fields and computed object fields.
- **Relay pagination:** `PageCursors`, counted generic connections, cursor arguments, and `RelayIdCodec` provide stable GraphQL-facing identifiers and connections.
- **Device management:** `DeviceService` supplies device queries, filtering, assignment, and availability calculations.
- **Package management:** `PackageManagerAvailability` limits selection to devices compatible with enabled package managers.
- **Authentication:** Spring Security and `AuthPrincipal` supply the current user identity.
- **Audit:** `@Audited` records operational changes and protected execution-output reads.
- **RMM software services:** Inventory, action, bundle, installation/update, and schedule services contain the domain behavior behind the fetchers.

The tenant consumes these capabilities from OpenFrame OSS Library through `com.openframe.oss:openframe-api-service-core:7.0.11`. The source implementation is available in the upstream repository:

- [SoftwareDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/SoftwareDataFetcher.java)
- [SoftwareActionDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/SoftwareActionDataFetcher.java)
- [SoftwareBundleDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/SoftwareBundleDataFetcher.java)
- [SoftwareInstallUpdatedDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/SoftwareInstallUpdatedDataFetcher.java)
- [SoftwareScheduleDataFetcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/SoftwareScheduleDataFetcher.java)

## Operational Considerations

- Enable the software feature property before expecting the GraphQL fields to be registered.
- Preserve Relay node types when constructing client requests. Bundle IDs, schedule IDs, and machine IDs are not interchangeable.
- Treat package-manager availability as part of device eligibility. A device can satisfy general device filters while remaining unavailable for a package operation if no enabled manager supports it.
- Use action execution queries to investigate the result of dispatched operations, and expect output reads to be auditable.
- Keep the software read model available when software-specific device narrowing is required. If it is unavailable, bundle-level software narrowing intentionally falls back to general device selection.
- Use the schedule and bundle device fields rather than duplicating device-selection logic in clients; those fields apply assignment exclusion, filtering, pagination, and package-manager constraints consistently.

## Summary

Software Management is the API orchestration layer for the OpenFrame RMM software lifecycle. It combines inventory visibility, vulnerability and execution review, reusable bundles, immediate dispatch, adoption, auto-update controls, and scheduled operations. The implementation keeps GraphQL concerns at the edge while delegating persistence, package compatibility, device selection, execution, and auditing to shared OpenFrame services. This design gives clients a consistent Relay and connection model while preserving authenticated, auditable transitions from a software request to device execution and inventory feedback.
