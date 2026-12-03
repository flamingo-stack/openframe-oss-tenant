# Rmm Services

## Overview

The Rmm Services module is the remote monitoring and management execution layer used by the OpenFrame client. It evaluates whether devices can receive work, translates schedules into device-local occurrences, dispatches scripts and software operations, bootstraps missing package managers, and records delivery state for reliable processing.

The implementation documented here is supplied by the OpenFrame OSS Library through `com.openframe.oss:openframe-client-core` version `7.0.11`. In this repository it runs as part of the `openframe/services/openframe-client` service. The source implementations are therefore maintained in the library, while this tenant repository supplies the service assembly, configuration, and runtime delivery environment.

## Module Boundaries

Rmm Services coordinates four related concerns:

- **Eligibility:** distinguish managed devices from devices that are currently online and dispatchable.
- **Scheduling:** calculate device-local occurrences, handle online and offline devices, persist occurrence sentinels, and dispatch scheduled script fires.
- **Software operations:** validate package-manager and operating-system compatibility, then route software work through direct scripts or administrative package-update orders.
- **Bootstrap:** dispatch tenant-seeded system scripts that install or repair a device package manager, with cooldown and in-flight suppression.

The module does not implement endpoint execution, schedule authoring, package-manager command generation, persistence internals, or NATS transport itself. Those capabilities arrive through injected repositories, resolvers, package-manager handlers, delivery routers, publishers, and data models.

## Architecture Overview

```mermaid
flowchart LR
    Trigger["RMM Trigger"] --> Eligibility["Device Eligibility"]
    Trigger --> Scheduling["Device-Local Scheduling"]
    Trigger --> Software["Software Dispatch"]
    Trigger --> Bootstrap["Package Manager Bootstrap"]
    Eligibility --> DeviceState["Machine State"]
    Scheduling --> ScheduleData["Schedule Repositories"]
    Scheduling --> ScheduleDelivery["Schedule Delivery"]
    Software --> PackageManagers["Package Manager Services"]
    Software --> SoftwareDelivery["Software NATS Delivery"]
    Bootstrap --> BootstrapDelivery["Bootstrap NATS Delivery"]
    ScheduleDelivery --> Agent["OpenFrame Client Agent"]
    SoftwareDelivery --> Agent
    BootstrapDelivery --> Agent
```

At runtime, the client service combines the library components with device records, RMM schedule and script repositories, execution ledgers, NATS delivery channels, retry stores, encryption services, and package-management policies.

## Component Groups

### Scheduling

The scheduling group evaluates active date-time schedules that use device-local time. It resolves target machines, interprets a schedule wall clock in each machine's reported time zone, and records `FIRED`, `MISSED`, or reconnect-related state before delivery. It uses duplicate-key handling on per-device sentinels so concurrent scheduler ticks do not dispatch the same occurrence twice.

See [Scheduling](scheduling.md) for occurrence calculation, online and offline behavior, fire windows, recurrence, persistence, and delivery flows.

### Software Dispatch

The software group supports both immediate software bundles and scheduled software operations. It checks package-manager availability, resolves action-specific tenant scripts, filters targets by operating-system and package-manager support, and splits eligible devices between administrative package-update orders and direct software scripts. Direct messages are persisted for retry after being queued and published.

See [Software Dispatch](software-dispatch.md) for compatibility checks, device-local software scheduling, execution identifiers, and delivery paths.

### Bootstrap And Eligibility

The bootstrap group responds to package-manager reports by locating a tenant-seeded system script, suppressing duplicate or too-frequent attempts, persisting a bootstrap execution, decrypting script environment variables in the tenant context, and publishing the command. The shared eligibility utility defines the difference between a managed device and a currently dispatchable device.

See [Bootstrap And Eligibility](bootstrap-and-eligibility.md) for the bootstrap flow, secret handling, suppression rules, and eligibility predicates.

## End-To-End Dispatch Flow

```mermaid
flowchart TD
    Start["RMM Work Requested"] --> Managed{"Managed Device?"}
    Managed -->|"No"| Ignore["Ignore Work"]
    Managed -->|"Yes"| Type{"Operation Type"}
    Type -->|"Scheduled Script"| Due["Calculate Due Occurrence"]
    Type -->|"Software"| Compatibility["Check Package Manager And OS"]
    Type -->|"Package Bootstrap"| BootstrapCheck["Resolve Seeded System Script"]
    Due --> Window{"Within Fire Window?"}
    Window -->|"No"| Missed["Record MISSED"]
    Window -->|"Yes"| ScriptFire["Record FIRED And Dispatch"]
    Compatibility --> Route{"Order Or Direct Script?"}
    Route -->|"Order"| Admin["Dispatch Administrative Update"]
    Route -->|"Direct Script"| SoftwareScript["Queue And Publish Software Message"]
    BootstrapCheck --> BootstrapMessage["Persist And Publish Bootstrap Message"]
```

## Scheduling And Idempotency

Scheduling uses durable state as the ownership boundary for an occurrence. A `ScheduleLocalMachineTimeDispatch` record stores the latest occurrence and status for a schedule-machine pair. The worker records the status before dispatching; if another worker wins the unique-key race, the losing worker stops. Reconnect handling uses a corresponding first-online sentinel.

This ordering provides at-most-once scheduling for a particular occurrence while leaving message retry to the delivery layer. It also means the persistence constraints on the sentinel repositories are part of the correctness model.

The scheduling path treats missing or invalid device time zones conservatively. Online recurring work waits for a reported zone. A one-shot occurrence without a known zone uses a latest-possible bound rather than guessing a local time. Offline retry behavior can either hold a delivery route or arm a reconnect retry until its deadline; otherwise the occurrence is marked missed after the effective window expires.

## Software Execution Model

Software operations use two delivery strategies:

1. **Administrative package-update order:** eligible targets receive policy updates and package-update dispatch through the package-management services.
2. **Direct software script:** other compatible targets receive a package-manager-specific script message over the software NATS channel.

A scheduled package can be split across both strategies. Direct targets receive queued execution rows, a stable software execution identifier, a `ScriptMessage`, and retry state. Missing scripts, unsupported platforms, unavailable package managers, and empty package collections are handled as eligibility outcomes and do not create delivery for the affected target.

## Bootstrap And Security Model

Package-manager bootstrap is enabled only when `openframe.rmm.package-manager-bootstrap.enabled` is `true`. The service requires a connected machine and a tenant-seeded system script. An existing queued or running bootstrap, or a dispatch within `openframe.rmm.package-manager-bootstrap.cooldown-seconds`, suppresses a new attempt.

Stored script environment variables remain encrypted until message construction. They are revealed using the current tenant, a tenant encryption context, and the `SCRIPT_ENV_VAR` purpose. The resulting values are placed in the outbound bootstrap message and are not written to logs by the service. The NATS and client delivery path must therefore be treated as a secret-bearing boundary.

## Configuration Surface

The provided components read these properties directly:

- `openframe.rmm.schedule.device-local.catchup-seconds`: fallback window for device-local schedule catch-up.
- `openframe.rmm.software.enabled`: registers software bundle and software schedule dispatch components when set to `true`.
- `openframe.rmm.package-manager-bootstrap.enabled`: registers package-manager bootstrap dispatch when set to `true`.
- `openframe.rmm.package-manager-bootstrap.cooldown-seconds`: suppresses repeated bootstrap dispatches during the cooldown period.

Other behavior is data-driven through schedule fields, machine telemetry and time-zone reports, package-manager policies, script metadata, offline rules, and tenant configuration. The supplied code does not establish deployed defaults for these properties.

## Dependencies And Runtime Collaborators

| Collaborator | Role in Rmm Services |
| --- | --- |
| Machine repositories | Load management status, telemetry status, operating system, and device time zone. |
| Schedule repositories and target resolvers | Find active schedules and resolve assigned or criteria-based machines. |
| Script repositories | Resolve tenant-seeded system, software, and scheduled scripts. |
| Execution repositories | Persist schedule headers, script execution rows, and bootstrap attempts. |
| Delivery router and NATS publishers | Route schedule, software, and bootstrap messages to the client. |
| Retry stores | Preserve messages for delivery recovery. |
| Package-manager registry and handlers | Select scripts and arguments for a package-manager type. |
| Package-update services | Apply administrative update policies and dispatch eligible package operations. |
| Encryption services | Decrypt tenant-scoped script environment variables at the outbound boundary. |

## Operational Failure Behavior

Rmm Services generally isolates ineligible work rather than failing an entire evaluation:

- Unknown, disconnected, unmanaged, or offline devices are skipped or marked missed according to the operation's policy.
- Missing scripts and incompatible operating systems remove only the affected package or target.
- Invalid time zones defer processing or produce a conservative missed result.
- Empty schedules and bundles produce no delivery.
- Duplicate-key races suppress the losing dispatch attempt.
- Per-schedule evaluation errors are logged so other schedules can continue.
- Direct delivery failures depend on the surrounding retry and result-processing infrastructure.

## Source Context

The following verified library sources define the core Rmm Services components:

- [DeviceDispatchEligibility](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/DeviceDispatchEligibility.java)
- [DeviceLocalOccurrence](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/DeviceLocalOccurrence.java)
- [DeviceLocalScheduleService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/DeviceLocalScheduleService.java)
- [PackageManagerBootstrapService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/PackageManagerBootstrapService.java)
- [ScheduleFireDispatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/ScheduleFireDispatcher.java)
- [SoftwareBundleOnlineDispatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/SoftwareBundleOnlineDispatcher.java)
- [SoftwareDeviceLocalScheduleService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/SoftwareDeviceLocalScheduleService.java)
- [SoftwareScheduleFireDispatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/SoftwareScheduleFireDispatcher.java)
- [ScheduleRecurrence](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/ScheduleRecurrence.java)
