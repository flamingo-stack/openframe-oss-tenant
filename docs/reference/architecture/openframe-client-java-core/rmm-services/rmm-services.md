# Rmm Services

## Purpose

The Rmm Services module is the runtime coordination layer for remote monitoring and management operations in the OpenFrame client. It decides whether devices can receive work, calculates device-local schedule occurrences, persists dispatch state, publishes script and software work through delivery transports, and prevents duplicate or unsafe execution.

The module is supplied by the `com.openframe.oss:openframe-client-core` library at version `7.0.11`. The source files documented here are assembled into the tenant's OpenFrame client service; the implementation source is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib).

The module covers five closely related responsibilities:

- **Eligibility and time calculations**: determine whether a device is managed and online, calculate recurring occurrences, and interpret device time zones.
- **Script scheduling**: evaluate device-local script schedules and create schedule execution batches.
- **Software scheduling**: evaluate device-local software schedules and route compatible packages to either package-update workflows or scripts.
- **Bootstrap and delivery**: install missing package managers and publish executable work through NATS or the delivery router.
- **Reliability state**: record fired, missed, held, and reconnect-retry states so repeated scheduler ticks are safe.

## Runtime Context

Rmm Services runs inside the OpenFrame client service. It depends on device, schedule, script, software, and execution repositories supplied by the OpenFrame data libraries. It also uses delivery abstractions for NATS and offline-device routing rather than communicating with agents directly.

The service consumes device facts such as connection status, telemetry status, operating-system type, and reported time zone. It produces persisted execution records and outbound work messages. The agent later reports execution results through the client listeners, which are outside this module's supplied component set.

```mermaid
flowchart LR
    Scheduler["Scheduler or event trigger"] --> Evaluator["Rmm Services evaluators"]
    DeviceData["Machine and device data"] --> Evaluator
    ScheduleData["Schedules and package definitions"] --> Evaluator
    Evaluator --> Eligibility["Eligibility and time decisions"]
    Eligibility --> State["Dispatch sentinels and execution records"]
    Eligibility --> Dispatcher["Script or software dispatchers"]
    Dispatcher --> Router["Delivery router or NATS publisher"]
    Router --> Agent["OpenFrame client agent"]
    Agent --> Results["Execution result events"]
    Results --> State
```

## Component Inventory

| Component | Responsibility |
| --- | --- |
| `DeviceDispatchEligibility` | Defines managed and dispatchable device predicates. |
| `DeviceLocalOccurrence` | Converts a wall-clock schedule into the current occurrence, validates zones, and checks sentinel state. |
| `DeviceLocalScheduleService` | Evaluates active device-local script schedules for each target machine. |
| `ScheduleFireDispatcher` | Persists a script schedule fire, creates execution rows, and publishes one batch per target machine. |
| `ScheduleRecurrence` | Advances a recurring instant beyond the current time. |
| `PackageManagerBootstrapService` | Dispatches a seeded system script when a connected machine reports a package manager that needs bootstrapping. |
| `SoftwareBundleOnlineDispatcher` | Dispatches an on-demand software bundle to one online machine. |
| `SoftwareDeviceLocalScheduleService` | Evaluates device-local software schedules and records fired or missed occurrences. |
| `SoftwareScheduleFireDispatcher` | Resolves compatible software targets and dispatches package updates or software scripts. |

The implementation files are available in the upstream library:

- [DeviceDispatchEligibility](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/DeviceDispatchEligibility.java)
- [DeviceLocalOccurrence](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/DeviceLocalOccurrence.java)
- [DeviceLocalScheduleService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/DeviceLocalScheduleService.java)
- [ScheduleFireDispatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/ScheduleFireDispatcher.java)
- [ScheduleRecurrence](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/ScheduleRecurrence.java)
- [PackageManagerBootstrapService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/PackageManagerBootstrapService.java)
- [SoftwareBundleOnlineDispatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/SoftwareBundleOnlineDispatcher.java)
- [SoftwareDeviceLocalScheduleService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/SoftwareDeviceLocalScheduleService.java)
- [SoftwareScheduleFireDispatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/SoftwareScheduleFireDispatcher.java)

## Eligibility and Occurrence Calculation

### Device Eligibility

`DeviceDispatchEligibility` separates two related decisions:

1. A machine is **managed** when it is non-null and its status belongs to `DeviceStatus.CONNECTED`.
2. A machine is **dispatchable** when it is managed and its telemetry status is `ONLINE`.

The broader managed predicate is useful for schedule bookkeeping and software evaluation. The stricter dispatchable predicate is appropriate when work must be sent immediately.

### Device-Local Time

Device-local schedules store a wall-clock start value and use the machine's reported time zone to determine when that wall-clock time occurs. `DeviceLocalOccurrence`:

- returns no occurrence before the first fire;
- returns the start occurrence for a one-shot schedule;
- calculates the latest elapsed repeated occurrence for a recurring schedule;
- validates a stored zone identifier and treats invalid values as unavailable;
- provides a global latest-fire bound for an unknown time zone;
- compares an occurrence with its persisted sentinel to make evaluation idempotent.

The implementation deliberately keeps the wall-clock occurrence and the resulting instant distinct. This prevents a scheduler tick from treating a previously recorded occurrence as new merely because the device reports a different current time.

### Recurrence Advancement

`ScheduleRecurrence.nextRunAfter` is used for instant-based recurrence state. It rejects null or non-positive repeat intervals, starts from the stored next-run instant when present, and advances repeatedly until the result is strictly after `now`. A delayed scheduler therefore skips stale intermediate ticks instead of emitting a burst of obsolete runs.

## Script Schedule Processing

`DeviceLocalScheduleService` evaluates active schedules whose trigger is `DATE_TIME` and whose time reference is `DEVICE_LOCAL`.

The evaluation sequence is:

1. Load active device-local schedules.
2. Resolve target machine identifiers from the schedule.
3. Load existing per-machine dispatch sentinels and machine records.
4. For each target, branch on telemetry status.
5. For online machines, resolve the reported zone and calculate the current occurrence.
6. Mark a stale occurrence as `MISSED`, or atomically record it as `FIRED` before dispatching.
7. For offline machines, either mark the occurrence missed or hold and arm reconnect retry according to the schedule's offline behavior.

The per-machine sentinel is keyed by schedule and machine. A concurrent duplicate-key write is treated as a race lost by the current evaluator, so only one scheduler invocation proceeds to dispatch.

```mermaid
flowchart TD
    Start["Evaluate active device-local schedule"] --> Targets["Resolve target machines"]
    Targets --> Machine["Load machine and sentinel"]
    Machine --> Online{"Machine online?"}
    Online -->|"yes"| Zone["Parse reported time zone"]
    Online -->|"no"| Offline["Apply offline behavior"]
    Zone --> Occurrence["Calculate current occurrence"]
    Occurrence --> Seen{"Already handled?"}
    Seen -->|"yes"| Stop["Stop for this machine"]
    Seen -->|"no"| Window{"Within fire window?"}
    Window -->|"no"| Missed["Persist MISSED"]
    Window -->|"yes"| Fired["Persist FIRED"]
    Fired --> ScriptFire["Dispatch script schedule fire"]
    Offline --> Retry{"Retry on reconnect?"}
    Retry -->|"yes"| Armed["Hold or arm reconnect retry"]
    Retry -->|"no"| MissedOffline["Persist MISSED"]
```

### Offline Device Semantics

For `RETRY_ON_RECONNECT`, the service calculates a reconnect deadline from the occurrence and configured reconnect window. If the delivery route already holds the machine, the service records the occurrence and dispatches with a waiting rule. Otherwise it arms a reconnect sentinel for a later online event. If the deadline expires while the machine remains offline, the occurrence is marked missed.

For schedules that do not retry on reconnect, an offline occurrence is marked missed after the configured catch-up window. A one-shot schedule with no known time zone uses the latest possible zone bound before it is declared missed; recurring schedules wait for a reported zone.

## Script Fire Dispatch

`ScheduleFireDispatcher` turns a schedule occurrence into a durable, fan-out execution:

- resolves target machines and separates machines already held on a delivery route;
- checks current telemetry for remaining targets;
- applies skip or reconnect-waiting rules to offline machines;
- resolves only active, existing scripts while preserving schedule order and removing duplicate script identifiers;
- creates one schedule execution header with a shared execution identifier;
- creates one queued leaf execution row for every script and machine pair;
- builds one script batch and publishes one message per machine through the delivery router;
- stores retry state before dispatching the delivery seed.

The shared execution identifier allows the header, leaf rows, retry state, and outbound messages to be correlated as one schedule fire.

## Software Schedule Processing

Software scheduling mirrors script scheduling but adds package-manager and platform compatibility.

`SoftwareDeviceLocalScheduleService`:

- is enabled only when `openframe.rmm.software.enabled` is true;
- loads active device-local software schedules;
- resolves machines using the software schedule target resolver;
- rechecks criteria-based targets before firing;
- evaluates managed machines using the shared occurrence and sentinel logic;
- fires online machines within the catch-up window;
- marks offline occurrences as missed after their latest valid fire time.

Unlike script schedules, this service uses skip semantics for offline software schedules. It does not arm reconnect delivery from the device-local evaluator.

`SoftwareScheduleFireDispatcher` then resolves the package manager handler, script definition, operating-system compatibility, and package-manager support. Eligible targets split into two paths:

- **Package-update path**: package-update eligibility is satisfied, so auto-update policy is enabled and an administrative package update is dispatched.
- **Script path**: the handler builds package arguments, queued execution rows are stored, and a software script message is published with retry state.

```mermaid
flowchart LR
    SoftwareSchedule["Software schedule fire"] --> Platform["Resolve machine platforms"]
    Platform --> Script["Resolve software script"]
    Script --> Compatible["Filter OS and package-manager support"]
    Compatible --> Order{"Eligible for package update?"}
    Order -->|"yes"| PackageUpdate["Apply auto-update policy and dispatch update"]
    Order -->|"no"| Queue["Persist queued execution"]
    Queue --> Publish["Publish software script and retry state"]
```

## Online Software Bundles

`SoftwareBundleOnlineDispatcher` handles an immediate bundle for one machine. It first requires packages and a usable package manager. For every package it:

1. selects the package-manager handler and action-specific script code;
2. loads the tenant's seeded software script;
3. verifies package-manager support on the machine;
4. verifies the machine operating system is supported by the script;
5. creates a deterministic execution identifier for the bundle, manager, and package;
6. routes eligible operations through package-update services or publishes a software script message;
7. stores retry state for script delivery.

Missing scripts, unsupported package managers, and unsupported operating systems are logged and skipped rather than converted into executable work.

## Package-Manager Bootstrap

`PackageManagerBootstrapService` is conditionally enabled by `openframe.rmm.package-manager-bootstrap.enabled`. It responds to a package-manager report from a machine by:

- loading the machine and requiring a connected device status;
- locating the tenant's seeded system bootstrap script;
- suppressing duplicate work when a previous bootstrap is queued or running;
- suppressing dispatch during the configured cooldown window;
- creating a running system-bootstrap execution record;
- decrypting stored script environment variables in a tenant-scoped `SCRIPT_ENV_VAR` encryption context;
- tokenizing default arguments and publishing the bootstrap script through the NATS bootstrap publisher.

The service does not dispatch to unknown or disconnected machines, and it does not create a bootstrap execution when the required seeded script is absent.

## Persistence and Delivery Guarantees

The module uses persistence as part of dispatch coordination rather than as a passive audit trail.

| State or record | Purpose |
| --- | --- |
| Device-local dispatch sentinel | Records the last occurrence and status per schedule and machine. |
| Reconnect sentinel | Tracks first observation, expiration, and online retry state. |
| Schedule execution header | Correlates one schedule fire across all machines and scripts. |
| Script execution leaf row | Tracks one script and machine execution pair. |
| Software execution row | Tracks package action, package manager, package name, and target machine. |
| Retry store entry | Preserves outbound payload state for delivery retry. |

The typical ordering is to persist a dispatch decision before publishing. This protects against scheduler restarts and makes duplicate scheduler ticks harmless. Where the delivery layer owns an offline route, the dispatcher supplies an explicit waiting rule instead of bypassing that route.

## Configuration and Feature Gates

The supplied implementations read the following configuration properties:

| Property | Used by | Effect |
| --- | --- | --- |
| `openframe.rmm.schedule.device-local.catchup-seconds` | Script and software device-local schedule services | Defines the normal late-fire window. |
| `openframe.rmm.package-manager-bootstrap.enabled` | Package-manager bootstrap service | Enables system bootstrap dispatch when set to `true`. |
| `openframe.rmm.package-manager-bootstrap.cooldown-seconds` | Package-manager bootstrap service | Prevents repeated bootstrap dispatch within the cooldown period. |
| `openframe.rmm.software.enabled` | Software bundle and software schedule dispatchers | Enables software management behavior when set to `true`. |

Additional schedule fields influence behavior, including trigger, time reference, start time, repeat interval, offline behavior, reconnect window, selected scripts or packages, target selection mode, and creator identity.

## Operational Considerations

- **Time zones**: device-local recurring schedules cannot safely advance without a valid reported time zone. The evaluator skips those ticks until the device reports one.
- **Late scheduler ticks**: the catch-up window prevents old occurrences from being dispatched after their useful time.
- **Concurrent schedulers**: duplicate-key handling on sentinels prevents two evaluators from firing the same occurrence.
- **Offline devices**: retry behavior is explicit and differs between script and software device-local schedules.
- **Seeded scripts**: bootstrap, software, and scheduled script dispatch require the corresponding tenant script to exist and be active where applicable.
- **Platform compatibility**: software work is filtered by operating system and package-manager support before execution records or messages are created.
- **Secrets**: bootstrap environment variables are decrypted only when constructing the outbound agent message, using the tenant encryption context.
- **Observability**: structured logs include schedule, bundle, machine, tenant, execution, and package identifiers at decision and dispatch boundaries.

## End-to-End Processing Summary

```mermaid
sequenceDiagram
    participant Trigger as Scheduler or event
    participant Rmm as Rmm Services
    participant Store as Repositories
    participant Route as Delivery router or NATS
    participant Agent as Client agent

    Trigger->>Rmm: Evaluate due work
    Rmm->>Store: Load targets, device state, and sentinels
    Store-->>Rmm: Return current state
    Rmm->>Rmm: Validate eligibility and occurrence
    Rmm->>Store: Persist sentinel and execution records
    Rmm->>Route: Publish script, software, or bootstrap work
    Route-->>Agent: Deliver executable message
    Agent-->>Route: Return execution or delivery result
    Route-->>Store: Persist result state
```

## Boundaries and Related Modules

Rmm Services is a client-side orchestration module. It relies on the surrounding OpenFrame libraries for repository contracts, device and RMM documents, cryptography, package-manager handlers, NATS message models, and delivery routing. It does not define the API-facing schedule model, Mongo persistence implementations, or result listeners itself.

Those surrounding concerns are intentionally described by their owning modules and libraries. This page documents only the RMM service behavior represented by the supplied core components.
