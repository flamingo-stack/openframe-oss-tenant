# Rmm Services

The Rmm Services module is the runtime coordination layer for remote monitoring and management operations in the OpenFrame client. It is supplied by the `com.openframe.oss:openframe-client-core` library from OpenFrame OSS Library version `7.0.11` and runs inside the repository's `openframe-client` service.

The module coordinates device eligibility, device-local scheduling, script and software dispatch, package-manager bootstrapping, reconnect handling, persistence of execution state, and delivery over the OpenFrame messaging layer. It does not itself represent the complete RMM API surface. Instead, it turns persisted schedules, software bundles, device state, and package-manager reports into durable execution records and messages for agents.

## Source Components

The implementation is provided by OpenFrame OSS Library. The source files are:

- [DeviceDispatchEligibility](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/DeviceDispatchEligibility.java)
- [DeviceLocalOccurrence](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/DeviceLocalOccurrence.java)
- [DeviceLocalScheduleService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/DeviceLocalScheduleService.java)
- [PackageManagerBootstrapService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/PackageManagerBootstrapService.java)
- [ScheduleFireDispatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/ScheduleFireDispatcher.java)
- [ScheduleRecurrence](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/ScheduleRecurrence.java)
- [SoftwareBundleOnlineDispatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/SoftwareBundleOnlineDispatcher.java)
- [SoftwareDeviceLocalScheduleService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/SoftwareDeviceLocalScheduleService.java)
- [SoftwareScheduleFireDispatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/SoftwareScheduleFireDispatcher.java)

## Module Role

Rmm Services sits between persisted RMM domain data and agent-facing delivery channels:

1. Schedule services discover active work and select target machines.
2. Eligibility and platform checks prevent dispatch to unmanaged, offline, unsupported, or incorrectly configured devices.
3. Fire dispatchers persist execution headers and leaf records before publishing messages.
4. Delivery routing and retry state preserve work for offline devices and transient delivery failures.
5. Agent responses are handled by adjacent listener and result-processing services in the broader OpenFrame client module.

The module consumes shared data, repository, routing, cryptography, and NATS abstractions from OpenFrame OSS Library. The application configuration in this repository supplies the service runtime and infrastructure endpoints.

## Architecture Overview

```mermaid
flowchart LR
    Schedules["Persisted RMM Schedules"] --> Local["Device-Local Schedule Services"]
    Bundles["Software Bundles"] --> Online["Online Dispatchers"]
    Reports["Package-Manager Reports"] --> Bootstrap["Package-Manager Bootstrap"]
    Devices["Machine State and Timezone"] --> Eligibility["Eligibility and Time Resolution"]
    Eligibility --> Local
    Local --> Fire["Schedule Fire Dispatchers"]
    Online --> Fire
    Bootstrap --> Records["Execution Records"]
    Fire --> Records
    Fire --> Retry["Retry State"]
    Fire --> Router["Delivery Router"]
    Bootstrap --> Nats["NATS Agent Messages"]
    Router --> Nats
```

## Core Components

### Device Dispatch Eligibility

`DeviceDispatchEligibility` defines the minimum device state for dispatch:

- A machine must be non-null and have a status contained in `DeviceStatus.CONNECTED` to be considered managed.
- A dispatchable machine must additionally report `TelemetryStatus.ONLINE`.
- The helper is intentionally small and reusable. Device-local schedule services use the managed check before evaluating a device, while online dispatch paths use the stronger dispatchability concept.

This separates durable enrollment state from current reachability. A connected device can remain managed while being temporarily offline.

### Device-Local Occurrence Calculation

`DeviceLocalOccurrence` converts a schedule's stored wall-clock start and repeat interval into the occurrence currently due for a device:

- The first occurrence is not due before the start instant in the device's zone.
- A null repeat represents a one-time schedule.
- A positive repeat is evaluated from the device-local wall clock and the current instant.
- Invalid time-zone identifiers return no zone instead of aborting the scheduling pass.
- `latestPossibleFireAt` uses a stored zone when available and falls back to the global `UTC-12` boundary when the device has not reported a zone.
- Sentinel helpers compare the occurrence with the last persisted occurrence to make repeated scheduler ticks idempotent.

The occurrence timestamp persisted by the schedule services is derived from the wall-clock occurrence using UTC, while the actual fire instant is calculated using the device's reported zone.

### Device-Local Script Scheduling

`DeviceLocalScheduleService` evaluates active script schedules whose trigger is date-time and whose time reference is device-local. Its flow is:

1. Load active schedules.
2. Resolve target machine identifiers through the schedule target resolver.
3. Load existing per-machine dispatch sentinels and machine records.
4. For each machine, branch on online versus offline telemetry state.
5. Calculate the current local occurrence and reject invalid or unknown time zones.
6. Apply the configured catch-up or reconnect window.
7. Persist `FIRED`, `MISSED`, or `ARMED_FOR_RECONNECT` state before dispatching.
8. Delegate message construction and fan-out to `ScheduleFireDispatcher`.

Online machines are dispatched only when the occurrence is within the fire window. Offline machines either become missed or are held for reconnect according to the schedule's offline behavior. A duplicate-key race while writing the sentinel is treated as evidence that another scheduler instance won the dispatch, preventing duplicate execution.

### Schedule Fire Dispatch

`ScheduleFireDispatcher` converts one script schedule fire into durable execution state and agent deliveries. It:

- Resolves active scripts in the schedule's stored order.
- Removes duplicate script identifiers and ignores missing or inactive scripts.
- Creates one shared execution identifier for the fire.
- Stores a schedule execution header and one queued leaf row per script-machine pair.
- Builds one shared batch payload and publishes one delivery seed per machine.
- Applies route-level offline rules, including skip and wait-for-reconnect behavior.
- Arms a reconnect sentinel when the delivery route does not already hold an offline machine.
- Stores retry payloads before routing the delivery.

Persisting execution state before publication gives the service an auditable record even when delivery or agent processing is delayed.

### Schedule Recurrence

`ScheduleRecurrence` advances a recurring schedule's next run beyond the current time. Null, zero, and negative repeat values produce no next run. When a schedule is overdue, the method advances repeatedly until the returned instant is strictly after `now`, preventing repeated immediate runs caused by scheduler lag.

### Package-Manager Bootstrap

`PackageManagerBootstrapService` responds to a package-manager report by dispatching the tenant's seeded system bootstrap script:

1. Find the reporting machine and require a managed device.
2. Resolve the canonical bootstrap script for the reported package-manager type.
3. Ignore the report when the tenant has not seeded that system script.
4. Suppress an in-flight or recently dispatched bootstrap using execution history and the configured cooldown.
5. Create a system-bootstrap execution record.
6. Decrypt stored script environment variables in the tenant's `SCRIPT_ENV_VAR` encryption context.
7. Publish the bootstrap script to the agent through the NATS publisher.

The service is enabled only when `openframe.rmm.package-manager-bootstrap.enabled` is true. Secrets are decrypted only at dispatch time so encrypted values remain stored at rest.

### Online Software Bundle Dispatch

`SoftwareBundleOnlineDispatcher` dispatches a software bundle immediately to one machine. It is enabled by `openframe.rmm.software.enabled` and performs several gates before sending work:

- The bundle must contain packages.
- The machine must have a usable package manager.
- The package manager must support the package.
- The selected software script must be seeded for the tenant.
- The machine operating system must be supported by that script.

For eligible package-update orders, it delegates to the package-update dispatch and auto-update policy services. Otherwise, it creates a deterministic software execution identifier, saves a queued execution, builds package-manager arguments, publishes a software script message, and stores retry state.

### Device-Local Software Scheduling

`SoftwareDeviceLocalScheduleService` applies the device-local scheduling algorithm to software schedules. It uses a software-specific target resolver and dispatch repository, but shares the same occurrence and sentinel rules as script schedules.

The service additionally:

- Restricts evaluation to managed primary machine records.
- Re-evaluates criteria-selected targets to avoid dispatching devices that no longer match.
- Uses the software feature flag as a runtime gate.
- Treats offline occurrences as missed after the catch-up window; recurring schedules with an unknown device time zone wait until a zone is reported.
- Delegates compatible package dispatch to `SoftwareScheduleFireDispatcher`.

### Software Schedule Fire Dispatch

`SoftwareScheduleFireDispatcher` fans a software schedule package out to compatible devices. For each package it:

1. Resolves the package-manager-specific software script.
2. Filters targets by operating-system support and package-manager availability.
3. Splits eligible machines between administrative package-update orders and direct script execution.
4. Enables or updates auto-update policy for order-based targets.
5. Saves queued execution rows for direct-script targets.
6. Publishes one software message per direct-script machine and stores retry state.

This split allows policy-aware package updates and direct script execution to share one scheduling path without sending incompatible commands to devices.

## Scheduling And Idempotency

The module is designed for repeated scheduler ticks and concurrent service instances. Its safeguards include:

- Per-schedule, per-machine local-dispatch sentinels.
- Last-occurrence comparisons that ignore already handled occurrences.
- Duplicate-key handling when competing instances claim the same sentinel.
- Explicit fire windows for late scheduler ticks.
- Reconnect sentinels with expiration times.
- Deterministic execution identifiers for software bundle and software schedule package operations.
- Execution headers and leaf rows that make fan-out state observable.

A scheduler tick should therefore be treated as a reconciliation pass, not as a one-shot event handler.

## Offline And Reconnect Behavior

There are two related offline mechanisms:

1. **Device-local evaluation:** the schedule service determines whether a local occurrence is still within its fire or reconnect window. It records a missed occurrence, holds a delivery, or arms a reconnect retry.
2. **Delivery routing:** the fire dispatcher applies a `ScheduleOfflineRule` to the delivery route. A route may skip an offline device or hold the batch until the reconnect deadline.

The local sentinel is written before dispatch for online fires and before arming or holding reconnect work. This ordering prevents repeated scheduler ticks from producing multiple fires for one occurrence.

## Data And Messaging Boundaries

The provided components interact with these library abstractions:

- **Repositories:** machine, script, schedule, execution, local-dispatch, and online-dispatch repositories provide durable reads and writes.
- **Target resolvers:** script and software schedule resolvers convert schedule targeting rules into machine identifiers.
- **Delivery:** `DeliveryRouter`, delivery seeds, offline rules, and retry stores manage routing and recovery.
- **NATS publishers:** script bootstrap and software publishers deliver agent commands.
- **Execution models:** schedule headers, script execution rows, software execution identifiers, and dispatch sentinels record lifecycle state.
- **Package management:** registries, handlers, availability checks, eligibility services, and policy services adapt RMM operations to device capabilities.

The module does not expose an HTTP endpoint in the supplied components. External API and controller behavior belongs to the broader API service modules; Rmm Services is the client-side execution and delivery coordination layer.

## Configuration Gates And Values

The supplied code reads or requires these configuration properties:

| Property | Purpose |
| --- | --- |
| `openframe.rmm.schedule.device-local.catchup-seconds` | Maximum late-fire window for device-local schedules. |
| `openframe.rmm.package-manager-bootstrap.enabled` | Enables package-manager bootstrap dispatch. |
| `openframe.rmm.package-manager-bootstrap.cooldown-seconds` | Suppresses duplicate bootstrap dispatches during the cooldown. |
| `openframe.rmm.software.enabled` | Enables software bundle and software schedule dispatch. |

The actual values are deployment configuration rather than constants in this module. They should be reviewed alongside the environment configuration used by the `openframe-client` service.

## Operational Flow

```mermaid
sequenceDiagram
    participant Scheduler as "Client Scheduler"
    participant Local as "Device-Local Service"
    participant Repo as "RMM Repositories"
    participant Fire as "Fire Dispatcher"
    participant Router as "Delivery Router"
    participant Agent as "RMM Agent"

    Scheduler->>Local: Evaluate active schedule at now
    Local->>Repo: Load targets, machines, and sentinel
    Repo-->>Local: Schedule state and device state
    Local->>Local: Resolve local occurrence and offline rule
    Local->>Repo: Save FIRED, MISSED, or reconnect state
    Local->>Fire: Dispatch one schedule fire
    Fire->>Repo: Save execution header and leaf rows
    Fire->>Router: Route delivery seed per machine
    Router-->>Agent: Deliver script or software message
    Agent-->>Router: Agent result and delivery outcome
```

## Failure Handling And Observability

The services log enough identifiers to correlate a scheduling decision with its execution:

- tenant, schedule, bundle, package, and machine identifiers
- execution and script identifiers
- occurrence and fire times
- selected time zones and configured windows
- offline behavior and reconnect deadlines
- skipped, missed, held, and dispatched outcomes

Schedule evaluation catches per-schedule failures so one malformed schedule does not stop the remaining schedules in the tick. Invalid time zones, missing scripts, unsupported platforms, unknown machines, and missing package managers are handled as explicit skips or missed work rather than unchecked dispatches.

## Relationship To The OpenFrame Client

Rmm Services is one part of the larger `openframe-client-core` runtime. Adjacent client areas provide the scheduler triggers, agent-facing listeners, result processing, logging, platform integration, and lifecycle services that invoke or consume these services. The current module's direct source ownership is OpenFrame OSS Library, while this repository packages and runs that library through the OpenFrame client application.

The repository consumes the following pinned upstream artifacts relevant to this runtime:

- `com.openframe.oss:openframe-client-core:7.0.11`
- `com.openframe.oss:openframe-data-mongo-sync:7.0.11`
- `com.openframe.oss:openframe-data-redis:7.0.11`
- `com.openframe.oss:openframe-core:7.0.11`

These relationships come from the repository's generated ecosystem facts. The Rmm Services source links above should be used when inspecting implementation details or version-specific behavior.
