# Software Dispatch

Software Dispatch is the software-management execution path in the OpenFrame client RMM layer. It converts software bundles and software schedules into device-level package operations, while enforcing package-manager availability, operating-system compatibility, device-local timing, duplicate-fire protection, and delivery reliability.

The module is implemented by the OpenFrame OSS Library's `openframe-client-core` artifact and runs inside this repository's `openframe/services/openframe-client` service. Its three documented components are:

- [`SoftwareBundleOnlineDispatcher`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/SoftwareBundleOnlineDispatcher.java), which dispatches an immediately requested software bundle.
- [`SoftwareDeviceLocalScheduleService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/SoftwareDeviceLocalScheduleService.java), which determines when device-local schedules become due.
- [`SoftwareScheduleFireDispatcher`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/SoftwareScheduleFireDispatcher.java), which translates a due schedule into package-manager operations for compatible devices.

## Responsibilities

Software Dispatch coordinates the following responsibilities:

1. **Validate dispatchability** by requiring software packages, an available package manager, a supported device platform, and a seeded software script.
2. **Select an execution strategy** by sending ordinary package actions as scripts over NATS or routing eligible updates through the package-update order path.
3. **Resolve package-manager behavior** through `PackageManagerRegistry` and `PackageManagerHandler`, including canonical script names and command arguments.
4. **Schedule in device time** by resolving target devices, reading their reported time zones, calculating occurrences, and applying a bounded catch-up window.
5. **Prevent duplicate execution** with persisted local-time dispatch sentinels and deterministic software execution identifiers.
6. **Track delivery** by persisting queued execution rows, publishing `ScriptMessage` instances, and storing retry data for software-channel delivery.

## Position In the Client Architecture

Software Dispatch sits below the RMM service layer and above shared data, package-management, execution, and messaging services. It does not itself implement package-manager commands or device transport. Instead, it composes those capabilities through injected interfaces from the OpenFrame OSS Library.

```mermaid
flowchart LR
    Trigger["Bundle Or Schedule Trigger"] --> Eligibility["Dispatch Eligibility"]
    Eligibility --> Timing["Device-Local Timing"]
    Timing --> Fire["Schedule Fire Dispatcher"]
    Eligibility --> Online["Online Bundle Dispatcher"]
    Online --> Selection["Package Update Or Script Selection"]
    Fire --> Selection
    Selection --> PackageManager["Package Manager Registry"]
    Selection --> Scripts["Tenant Software Scripts"]
    Selection --> Execution["Queued Execution Records"]
    Selection --> Nats["Software NATS Publisher"]
    Nats --> Retry["Delivery Retry Store"]
    Selection --> Orders["Package Update Dispatch"]
    PackageManager --> Device["Managed Device"]
    Nats --> Device
    Orders --> Device
```

### Runtime Scope

All three Spring components are conditional on `openframe.rmm.software.enabled=true`. When the property is not enabled, these components are not registered and the software dispatch path is inactive.

The components are supplied by `com.openframe.oss:openframe-client-core` version `7.0.11`, as consumed by OpenFrame OSS Tenant. The source implementation belongs to the OpenFrame OSS Library rather than this repository; the links above point to the exact library revision represented by the supplied components.

## Component Responsibilities

### Online Bundle Dispatch

`SoftwareBundleOnlineDispatcher.dispatch(SoftwareBundle, Machine)` handles a bundle for one machine. It performs an early return when the bundle has no packages or when the machine has no usable package manager. It then checks whether the bundle action is eligible for the package-update order path and processes each package independently.

For each package, it:

1. Resolves a `PackageManagerHandler` from the package manager registry.
2. Derives the action-specific `SoftwareScriptCode` and canonical script name.
3. Loads the tenant's `Script` of type `SOFTWARE`.
4. Verifies package-manager support on the target machine.
5. Verifies that the machine operating system is included in the script's supported platforms.
6. Builds a `RunningExecutionRows` record containing bundle, package, tenant, machine, privilege, timeout, and provenance data.
7. Routes eligible operations to package-update services, or queues and publishes a script operation.

A missing script, unsupported package manager, or incompatible operating system causes that package to be skipped without aborting other packages in the bundle.

### Device-Local Schedule Evaluation

`SoftwareDeviceLocalScheduleService.runDueDeviceLocalSchedules(Instant)` finds active software schedules that use a date-time trigger and `DEVICE_LOCAL` time reference. Each schedule is evaluated independently so an exception in one schedule does not stop evaluation of the remaining schedules.

The evaluator:

- Requires a non-null schedule start time.
- Resolves target machine identifiers with `SoftwareScheduleTargetResolver`.
- Loads existing `ScheduleLocalMachineTimeDispatch` sentinels.
- Loads primary machine records for the target tenant.
- Restricts processing to managed devices.
- Separates online and offline behavior.
- Uses the machine-reported time zone to calculate the current due occurrence.
- Applies `openframe.rmm.schedule.device-local.catchup-seconds` as the fire window.
- Records `FIRED` or `MISSED` status before firing an online occurrence.

The persisted sentinel is also the concurrency guard. If two workers attempt to record the same schedule and machine occurrence, a duplicate-key failure causes the losing worker to skip dispatch.

### Schedule Fire Dispatch

`SoftwareScheduleFireDispatcher.dispatch(SoftwareSchedule, List<String>, Instant)` receives a schedule that is already due and a set of target machine identifiers. It resolves operating-system types in bulk, computes which machines are eligible for package-update orders, and processes every schedule package.

For each package, it:

- Resolves the package-manager handler and action-specific script.
- Filters machines by script-supported platform.
- Filters the remaining machines by package-manager support.
- Creates a scheduled `RunningExecutionRows` record.
- Sends eligible machines through the package-update order path.
- Queues ordinary script targets and publishes one software message per target.
- Stores each published message for retry.

The dispatcher can split one package across two paths: some devices can use an administrative package-update order while other compatible devices receive a direct software script.

## Dispatch Decision Model

The online and scheduled paths share the same broad decision model, but differ in their source metadata and target cardinality.

```mermaid
flowchart TD
    Start["Software Operation"] --> Packages{"Packages Present?"}
    Packages -->|"No"| Stop["Stop Without Dispatch"]
    Packages -->|"Yes"| Manager{"Package Manager Usable?"}
    Manager -->|"No"| SkipManager["Skip Operation"]
    Manager -->|"Yes"| Script["Resolve Tenant Software Script"]
    Script --> Found{"Script Found?"}
    Found -->|"No"| SkipScript["Skip Package"]
    Found -->|"Yes"| Platform["Check Device Platform And Package Manager"]
    Platform --> Compatible{"Compatible Target?"}
    Compatible -->|"No"| SkipPlatform["Skip Package Or Target"]
    Compatible -->|"Yes"| Order{"Eligible For Update Order?"}
    Order -->|"Yes"| Admin["Enable Policy And Dispatch Admin Update"]
    Order -->|"No"| Queue["Save Queued Execution"]
    Queue --> Publish["Publish Software Message"]
    Publish --> Retry["Store Delivery Retry"]
```

## Data And Execution Flow

### Immediate Bundle Flow

An immediate bundle is associated with one machine. Its execution identifier is derived from the bundle identifier, package manager, and package name. The identifier is reused for the queued record, NATS message, and retry entry, giving downstream delivery and result processing a stable correlation key.

```mermaid
sequenceDiagram
    participant Caller as Bundle Caller
    participant Dispatcher as Online Dispatcher
    participant Registry as Package Manager Registry
    participant Scripts as Script Repository
    participant Execution as Execution Repository
    participant Nats as Software NATS Publisher
    participant Retry as Delivery Retry Store
    participant Device as Managed Device
    Caller->>Dispatcher: dispatch(bundle, machine)
    Dispatcher->>Registry: resolve handler
    Registry-->>Dispatcher: package handler
    Dispatcher->>Scripts: find tenant software script
    Scripts-->>Dispatcher: script or empty
    Dispatcher->>Execution: save queued execution
    Dispatcher->>Nats: publish software message
    Nats-->>Device: ScriptMessage
    Dispatcher->>Retry: store message for retry
```

### Scheduled Flow

A scheduled fire uses `ExecutionSource.SCHEDULED` and associates the execution with the schedule. The target list is filtered before the execution row is saved, so ordinary script execution records contain only devices that will receive the direct script.

```mermaid
sequenceDiagram
    participant Scheduler as Schedule Evaluator
    participant Fire as Schedule Fire Dispatcher
    participant Platform as Machine Platform Resolver
    participant Orders as Package Update Services
    participant Execution as Execution Repository
    participant Nats as Software NATS Publisher
    participant Devices as Target Devices
    Scheduler->>Fire: dispatch(schedule, machineIds, now)
    Fire->>Platform: resolve OS types and compatible targets
    Platform-->>Fire: compatible package targets
    Fire->>Orders: dispatch eligible administrative updates
    Fire->>Execution: save queued script targets
    Fire->>Nats: publish one message per script target
    Nats-->>Devices: software script messages
```

## Device-Local Scheduling Semantics

### Target Resolution

Target machine identifiers come from `SoftwareScheduleTargetResolver`. The service loads machine records from the schedule tenant and obtains existing per-schedule, per-machine dispatch sentinels. For criteria-based selection, the current target set is re-resolved to avoid dispatching to a machine that no longer matches the criteria.

### Online Devices

For an online device, the evaluator:

1. Requires a reported time zone.
2. Parses the stored zone identifier.
3. Calculates the current occurrence from the schedule start time, repeat interval, device zone, and current instant.
4. Ignores an occurrence already represented by the sentinel.
5. Marks the occurrence `MISSED` if the fire time is beyond the catch-up window.
6. Otherwise records `FIRED` before invoking `SoftwareScheduleFireDispatcher`.

Recording before dispatch provides at-most-once scheduling behavior for a particular occurrence under concurrent evaluation. The subsequent delivery layer remains responsible for message retry.

### Offline Devices

Offline devices use skip semantics. The evaluator does not fire a missed operation when the device is unavailable. Once the occurrence is definitely beyond the permitted fire window, it records `MISSED`.

For a recurring schedule without a known device time zone, evaluation waits until the device reports one. For a one-time schedule without a known time zone, the service uses the UTC start time as the occurrence and calculates the latest possible fire time conservatively.

### Fire Window And Statuses

The `catchupSeconds` value is injected from `openframe.rmm.schedule.device-local.catchup-seconds`. The status transitions are:

| Situation | Recorded status | Dispatch behavior |
|---|---|---|
| Online occurrence is due within the window | `FIRED` | Invoke schedule fire dispatch |
| Online occurrence is past the window | `MISSED` | Do not dispatch |
| Offline occurrence is past the window | `MISSED` | Do not dispatch |
| Occurrence is already in the sentinel | Existing status | Do not dispatch again |
| Concurrent sentinel insert loses a race | Not changed by this worker | Do not dispatch |

## Package-Update Orders And Direct Scripts

Software Dispatch supports two execution mechanisms.

### Package-Update Order Path

When `PackageUpdateEligibilityService` identifies an operation as eligible, the dispatcher enables the requested auto-update policy through `PackageAutoUpdatePolicyService` and calls `PackageUpdateDispatchService.dispatchAdminUpdate`. This path is used for the eligible machine subset and does not publish a direct `ScriptMessage` for those machines.

### Direct Script Path

For machines that are not eligible for the order path, the dispatcher:

1. Builds package-manager-specific arguments with `PackageManagerHandler.buildArgs`.
2. Saves a queued `RunningExecutionRows` record.
3. Builds a `ScriptMessage` with the script body, shell, privilege, arguments, timeout, script identifier, machine identifier, and execution identifier.
4. Publishes the message through `SoftwareNatsPublisher.publishSoftware`.
5. Stores the message in `ScriptDeliveryRetryStore` under the `SOFTWARE` delivery channel.

The scheduled dispatcher performs this split per package, allowing order targets and script targets to coexist in one schedule fire.

## Key Data Contracts

### `RunningExecutionRows`

This record is the execution ledger entry created before direct script delivery. The populated fields include:

- Tenant and execution identifiers.
- Script identifier, privilege level, and timeout.
- Initiator and execution source.
- Package manager and package name.
- Software action.
- Bundle or schedule identifier, depending on the entry point.
- Machine identifiers for scheduled batches, or one machine for an online bundle.

### `ScriptMessage`

This is the device-facing software command. It contains the execution and script identifiers, target machine, script body, shell, privilege level, package arguments, and timeout.

### `ScheduleLocalMachineTimeDispatch`

This per-machine sentinel stores the last occurrence, the time it was recorded, and whether it was fired or missed. Its uniqueness behavior protects the same device-local occurrence from concurrent duplicate dispatch.

## Compatibility And Failure Handling

The module intentionally skips unsupported work rather than treating every mismatch as a system failure:

- Empty bundles and schedules produce no delivery.
- A machine without a usable package manager is skipped.
- A missing tenant software script skips only the affected package.
- Unsupported package managers are excluded from a device's targets.
- Unsupported operating systems are excluded from a device's targets.
- Missing or invalid time zones defer or miss device-local execution according to one-time and recurring semantics.
- A schedule evaluation exception is logged and isolated to that schedule.
- A duplicate sentinel write is treated as a concurrent evaluation race and suppresses the losing dispatch.

This design distinguishes configuration or eligibility problems from delivery failures. Direct delivery failures are represented through the retry store, while eligibility failures are logged and omitted from the dispatch set.

## Observability

The components use structured log fields that identify the tenant, schedule or bundle, machine, package, package manager, action, execution identifier, and relevant reason for skipping. Important operational messages include:

- No packages or no target devices.
- No usable package manager.
- Missing tenant software script.
- Unsupported package manager or operating system.
- Missing or invalid device time zone.
- Missed device-local fire window.
- Concurrent sentinel write.
- Successful bundle or schedule dispatch.

These fields provide the primary diagnostic trail for determining whether a software operation was never eligible, was marked missed, was routed to an administrative update, or was published for direct execution.

## Configuration And Operational Considerations

The supplied components expose two relevant configuration gates:

- `openframe.rmm.software.enabled=true` activates the Spring components.
- `openframe.rmm.schedule.device-local.catchup-seconds` controls how long an online or offline device-local occurrence remains dispatchable after its calculated fire time.

Operationally, tenant software scripts must be seeded with the canonical names generated by the selected package-manager handler. The script must also declare compatible platforms, a shell, privilege level, and timeout. Device records must report package-manager capability, operating system, and preferably a time zone for device-local scheduling.

## Testing And Maintenance Guidance

When changing this module, preserve the following invariants:

1. Do not publish a direct message before its queued execution record is saved.
2. Keep the execution identifier stable for the same bundle or schedule package operation.
3. Keep package-manager argument construction in `PackageManagerHandler`; do not duplicate it in dispatchers.
4. Apply platform and package-manager filtering before creating scheduled target records.
5. Record a device-local occurrence before firing it, and retain duplicate-key handling for concurrent evaluators.
6. Keep package-update order routing separate from direct script publishing.
7. Preserve the software feature-property condition on all three components.
8. Treat missing eligibility data as a reason to skip or defer safely rather than dispatching blindly.

## Summary

Software Dispatch is the boundary between RMM software intent and device execution. It combines bundle dispatch, device-local schedule evaluation, package-manager selection, platform filtering, package-update orders, direct NATS delivery, execution persistence, and retry tracking. Its most important safety properties are eligibility filtering, deterministic correlation, persisted occurrence sentinels, and separation of administrative update orders from direct package scripts.
