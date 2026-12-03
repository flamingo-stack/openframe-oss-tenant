# Device Lifecycle Service

The Device Lifecycle Service manages the transition of a device from `PENDING` to `MANAGED` after the device has demonstrated that it is reachable and that every required, operating-system-compatible tool is connected. It is implemented by `DeviceLifecycleService` in the OpenFrame OSS Library's `openframe-client-core` artifact and runs inside this repository's OpenFrame client service.

Source: [`DeviceLifecycleService.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/DeviceLifecycleService.java)

## Purpose and Scope

The service provides a guarded promotion workflow:

- It can be disabled through the `openframe.features.devices.managed-status.enabled` feature flag.
- It evaluates only devices currently in `PENDING` status.
- It requires a post-registration heartbeat or other valid last-seen report.
- It requires all required tools supported by the device's operating system to have connected with a non-blank agent tool identifier.
- It performs the status change with a conditional write so concurrent lifecycle checks produce at most one promotion event.
- It publishes `DeviceFirstConnectedEvent` after a successful transition.

The service does not register devices, establish tool connections, collect heartbeats, or define the required-tool set. Those responsibilities belong to the surrounding client, registration, listener, and data-service components. This module coordinates their persisted state at the point where the device becomes managed.

## Module Context

The module is part of the Java client service assembled from the `openframe-client-core` library at version `7.0.11`. The tenant service supplies the runtime, configuration, persistence connections, and deployment manifests; the lifecycle implementation comes from the library source linked above.

```mermaid
flowchart LR
    Client["OpenFrame Client Service"] --> Lifecycle["Device Lifecycle Service"]
    Lifecycle --> MachineRepo["Machine Repository"]
    Lifecycle --> ToolRepo["Tool Connection Repository"]
    Lifecycle --> ToolSupport["Tool OS Support Service"]
    Lifecycle --> MachineWriter["Machine Writer"]
    Lifecycle --> EventBus["Application Event Publisher"]
    MachineRepo --> Mongo["Machine State"]
    ToolRepo --> MongoTools["Tool Connection State"]
    EventBus --> FirstConnected["Device First Connected Event"]
```

## Responsibilities

### Feature-Gated Promotion

`promoteIfReady(String machineId)` is the public entry point. When managed status is disabled, it returns immediately. This default-safe behavior prevents the service from writing `MANAGED` while that status is not enabled for the deployment.

When the flag is enabled, the service loads the machine by its machine identifier. An unknown identifier is ignored and logged as a warning rather than treated as an error. A known machine is passed to the eligibility checks.

### Eligibility Evaluation

A machine is eligible only when all of the following conditions hold:

1. Its current status is `PENDING`.
2. Its `lastSeen` value is present and is later than `registeredAt`, unless the registration timestamp is absent.
3. Every required tool type that is supported on the machine's operating system has a connected tool record.
4. Each connected tool record has a non-blank `agentToolId`.

The checks are intentionally ordered so inexpensive state checks reject ineligible machines before repository work for tool connections is performed.

### Atomic Promotion

The final write changes the machine status from `PENDING` to `MANAGED` only if the stored status is still `PENDING`. The conditional criterion is the concurrency guard. If a heartbeat and a tool connection trigger promotion checks at the same time, one conditional update succeeds and publishes the event; the other observes no matching row and exits without publishing a duplicate event.

### Promotion Announcement

After a successful write, the service logs the transition and publishes `DeviceFirstConnectedEvent` with the promoted machine. Consumers can use this event to react to the device's first successful connection without coupling themselves to the status-update implementation.

## Component Relationships

| Component | Role in the workflow |
| --- | --- |
| `MachineRepository` | Loads the machine by machine identifier. |
| `Machine` | Supplies status, registration timestamp, last-seen timestamp, and machine identifier. |
| `ToolConnectionRepository` | Finds connected tool records for the machine and eligible tool types. |
| `ToolOsSupportService` | Removes required tools unsupported by the machine's operating system. |
| `MachineWriter` | Performs the conditional `PENDING` to `MANAGED` update. |
| `MachineWriteResult` | Provides the updated machine after a successful write. |
| `ApplicationEventPublisher` | Publishes the first-connected event after promotion. |
| `DeviceFirstConnectedEvent` | Announces a successful first connection and promotion. |
| `DeviceStatus` | Defines the lifecycle states, including `PENDING` and `MANAGED`. |
| `ToolConnection` and `ConnectionStatus` | Represent tool connectivity and filter for `CONNECTED` records. |
| `ToolType` and `REQUIRED_TOOL_TYPES` | Define the tool categories required for management. |

## Promotion Flow

```mermaid
flowchart TD
    Start["Promotion Check"] --> Flag{"Managed Status Enabled?"}
    Flag -->|"No"| Skip["Return Without Writing"]
    Flag -->|"Yes"| Load["Load Machine by Identifier"]
    Load --> Found{"Machine Found?"}
    Found -->|"No"| Unknown["Warn and Ignore Unknown Machine"]
    Found -->|"Yes"| Pending{"Status Is PENDING?"}
    Pending -->|"No"| NotPending["Return"]
    Pending -->|"Yes"| Reported{"Reported After Registration?"}
    Reported -->|"No"| AwaitReport["Remain PENDING"]
    Reported -->|"Yes"| Tools["Resolve Supported Required Tools"]
    Tools --> Connected{"All Required Tools Connected?"}
    Connected -->|"No"| AwaitTools["Remain PENDING"]
    Connected -->|"Yes"| Conditional["Conditional Update: PENDING to MANAGED"]
    Conditional --> Updated{"Update Succeeded?"}
    Updated -->|"No"| Concurrent["Another Check Already Promoted"]
    Updated -->|"Yes"| Publish["Publish Device First Connected Event"]
```

## Data and State Rules

### Registration and Reporting Timestamps

The `hasReported` check treats a machine as reported when `lastSeen` is non-null and either `registeredAt` is absent or `lastSeen` is strictly after `registeredAt`. A heartbeat at exactly the registration timestamp does not satisfy the check. This prevents registration-time state from being mistaken for evidence that the device subsequently reported in.

### Operating-System-Aware Tool Requirements

The service starts with the shared `REQUIRED_TOOL_TYPES` set and removes tool types that `ToolOsSupportService` identifies as unsupported for the machine. It then queries for connected records only for the remaining set. A connection counts only when:

- Its status is `CONNECTED`.
- Its tool type is present in the eligible required set.
- Its `agentToolId` is not blank.

A device with no remaining supported required tools satisfies the tool requirement because the eligible set is empty. This follows directly from the set containment check and is useful for operating systems where all globally required tools are unsupported.

### State Transition Invariant

The service never unconditionally overwrites a machine status. The update criteria require the persisted status to remain `PENDING`, which preserves the following invariant:

```text
Only a machine that is still PENDING can be promoted to MANAGED.
```

The invariant also makes retries safe. Repeated calls after promotion do not perform another update or emit another first-connected event.

## Concurrency and Event Semantics

```mermaid
sequenceDiagram
    participant TriggerA as Lifecycle Trigger A
    participant TriggerB as Lifecycle Trigger B
    participant Service as Device Lifecycle Service
    participant Store as Machine Store
    participant Events as Application Event Publisher

    TriggerA->>Service: promoteIfReady(machineId)
    TriggerB->>Service: promoteIfReady(machineId)
    Service->>Store: Read machine and eligibility state
    Service->>Store: Conditional update where status is PENDING
    Store-->>Service: One update succeeds
    Service->>Events: Publish DeviceFirstConnectedEvent
    Service->>Store: Concurrent conditional update
    Store-->>Service: No matching PENDING machine
    Service-->>TriggerB: Log concurrent promotion and return
```

The event is published only from the successful conditional-write path. A failed conditional write is interpreted as a concurrent promotion, not as a processing failure. This behavior avoids duplicate downstream reactions while allowing multiple independent triggers to race safely.

## Configuration

The service reads the following property:

| Property | Default | Effect |
| --- | --- | --- |
| `openframe.features.devices.managed-status.enabled` | `false` | Enables promotion from `PENDING` to `MANAGED` when set to `true`. |

With the default value, promotion is disabled and no machine state is changed. This is a rollback-safety measure: if managed status is disabled, the service does not create `MANAGED` records that an older deployment may not understand.

Configuration is supplied by the host OpenFrame client deployment. The service itself does not persist or dynamically refresh the flag; it receives the configured value through Spring dependency injection.

## Operational Behavior

### Successful Promotion

A successful promotion produces an informational log containing the machine identifier and publishes `DeviceFirstConnectedEvent`. Downstream event consumers should treat the event as a one-time transition notification, while the machine's persisted status remains the source of truth.

### Expected Non-Promotion

The following outcomes are normal and do not indicate service failure:

- Managed status is disabled.
- The machine identifier is unknown.
- The machine is already outside `PENDING`.
- No report exists after registration.
- One or more supported required tools are not connected.
- A concurrent lifecycle check has already promoted the machine.

Debug logging distinguishes the report and tool-readiness cases. Unknown machines are logged at warning level, and successful promotion is logged at info level.

### Failure Boundaries

The class delegates persistence and event delivery to injected collaborators. Repository or writer failures are not converted into a promotion event by this service. A deployment should therefore monitor the client service's repository, MongoDB, and application-event processing behavior separately from normal eligibility rejections.

## Implementation Outline

The central algorithm can be summarized as follows:

```java
if (!managedStatusEnabled) {
    return;
}

Machine machine = machineRepository.findByMachineId(machineId);
if (machine.status != PENDING) {
    return;
}
if (!reportedAfterRegistration(machine)) {
    return;
}
if (!allSupportedRequiredToolsConnected(machine)) {
    return;
}

conditionallyUpdateStatus(machineId, PENDING, MANAGED);
if (updateSucceeded) {
    publish(DeviceFirstConnectedEvent);
}
```

This outline describes the control flow; the authoritative implementation is the linked source file.

## Testing Considerations

Tests for this module should cover the observable rules rather than implementation details:

- Promotion is skipped when the feature flag is false.
- Unknown machines are ignored.
- Non-`PENDING` machines are not updated.
- A missing `lastSeen` prevents promotion.
- A `lastSeen` at or before `registeredAt` prevents promotion.
- A `lastSeen` after `registeredAt` permits the reporting check.
- Unsupported required tools are excluded from the requirement.
- Connected tools with blank `agentToolId` do not satisfy the requirement.
- Missing connected tool types prevent promotion.
- A successful conditional update changes the status and publishes exactly one event.
- A failed conditional update does not publish an event.
- Repeated calls after promotion are harmless.

## Extension and Maintenance Guidance

When changing this service, preserve the separation between eligibility and the atomic write:

1. Add or adjust eligibility rules before the conditional update.
2. Keep the `PENDING` criterion on the write so concurrent triggers remain safe.
3. Publish the first-connected event only after a successful write.
4. Consider rollback compatibility before changing the feature-flag default or introducing new lifecycle states.
5. Update tests for both positive and non-promotion paths, especially operating-system-specific tool support.

The service is intentionally small, but it is a coordination boundary between machine persistence, tool connectivity, operating-system capability detection, and event-driven client behavior.
