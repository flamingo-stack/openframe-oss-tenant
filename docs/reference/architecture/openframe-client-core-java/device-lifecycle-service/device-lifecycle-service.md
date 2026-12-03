# Device Lifecycle Service

The Device Lifecycle Service promotes a device from `PENDING` to `MANAGED` after the device has demonstrated that it is reachable and that every required, operating-system-compatible tool is connected. It is implemented in the OpenFrame OSS Library and runs in the tenant's OpenFrame Client service.

The service is deliberately conservative: feature-flag evaluation, device state, heartbeat evidence, tool connectivity, and an atomic database update all have to agree before promotion occurs. A successful promotion emits a `DeviceFirstConnectedEvent` so downstream listeners can react exactly once to the state transition.

## Source And Runtime Context

- **Implementation:** [`DeviceLifecycleService.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/DeviceLifecycleService.java)
- **Library:** `com.openframe.oss:openframe-client-core`
- **Library version consumed by OpenFrame OSS Tenant:** `7.0.11`
- **Runtime service:** OpenFrame Client
- **Spring role:** A Spring `@Service` with constructor-injected collaborators

The tenant assembles this library component into the OpenFrame Client application. The service itself does not expose an HTTP endpoint. It is invoked from client-side lifecycle processing when device registration, heartbeat, or tool-connection state may have changed.

## Responsibilities

The Device Lifecycle Service has five responsibilities:

1. Ignore promotion requests when managed-device status is disabled.
2. Load the device and verify that it is still in the `PENDING` state.
3. Confirm that the device has reported a heartbeat after registration.
4. Confirm that all required tools supported by the device operating system are connected and have usable agent tool identifiers.
5. Atomically change the device to `MANAGED` and publish a first-connected event only when the guarded update succeeds.

It does not perform registration, establish tool connections, collect heartbeats, or persist event consumers' work. Those concerns remain in the surrounding client services and listeners.

## Architecture Overview

The service coordinates persistence, operating-system capability filtering, and application-event publication. The machine write is the consistency boundary: the update succeeds only while the machine is still `PENDING`.

```mermaid
flowchart LR
    Trigger["Lifecycle Trigger"] --> Service["Device Lifecycle Service"]
    Service --> Flag["Managed Status Feature Flag"]
    Service --> MachineRepo["Machine Repository"]
    Service --> ToolRepo["Tool Connection Repository"]
    Service --> OsSupport["Tool OS Support Service"]
    Service --> MachineWriter["Machine Writer"]
    MachineWriter --> Database["Machine Store"]
    MachineWriter --> Event["Device First Connected Event"]
    Event --> Listeners["Application Event Listeners"]
```

### Collaborators

| Collaborator | Role in Device Lifecycle Service |
| --- | --- |
| `MachineRepository` | Finds a machine by its stable machine identifier. |
| `ToolConnectionRepository` | Finds connected tool records for the machine and candidate tool types. |
| `ToolOsSupportService` | Removes required tools that are unsupported by the machine's operating system. |
| `MachineWriter` | Performs the conditional machine update from `PENDING` to `MANAGED`. |
| `ApplicationEventPublisher` | Publishes `DeviceFirstConnectedEvent` after a successful promotion. |
| `DeviceStatus` | Supplies the lifecycle states, including `PENDING` and `MANAGED`. |
| `RequiredTools.REQUIRED_TOOL_TYPES` | Defines the baseline set of tools required for promotion. |
| `ToolConnection` and `ConnectionStatus` | Represent tool connectivity and its `CONNECTED` state. |

## Lifecycle State Transition

Promotion is one-way within this service. A device must already be `PENDING`; devices in any other state are ignored. The service does not demote devices or repair incomplete registration.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Pending: "Flag disabled or eligibility check fails"
    Pending --> Managed: "Heartbeat and required tools verified"
    Pending --> Managed: "Conditional write succeeds"
    Managed --> Managed: "Repeated promotion request ignored"
```

The two `PENDING` to `MANAGED` labels represent the logical eligibility decision and the subsequent guarded persistence operation. Both are required for a completed transition.

## Promotion Algorithm

The public entry point is `promoteIfReady(String machineId)`.

### 1. Feature Flag Gate

The `openframe.features.devices.managed-status.enabled` property controls whether promotion is active. Its default is `false`:

```yaml
openframe:
  features:
    devices:
      managed-status:
        enabled: false
```

When the flag is disabled, the method returns immediately. This protects compatibility during rollout and rollback: the implementation comment notes that promoting devices while the flag is disabled could leave `MANAGED` unreadable by older code after a rollback.

### 2. Machine Lookup

With the flag enabled, the service calls `MachineRepository.findByMachineId(machineId)`.

- If the machine is found, eligibility evaluation continues.
- If the machine is absent, the service logs a warning and ignores the request.
- No machine is created as a side effect of a promotion check.

### 3. Current Status Check

Only a machine whose current status is `DeviceStatus.PENDING` can be promoted. A missing status, `MANAGED` status, or any other state causes an immediate return.

This makes repeated triggers safe. Once the device is managed, later heartbeats or tool-connection notifications do not publish another first-connected event through this service.

### 4. Heartbeat Evidence

The service considers a machine reported when:

- `lastSeen` is not null, and
- `registeredAt` is null or `lastSeen` is strictly after `registeredAt`.

The strict comparison is intentional. A heartbeat with exactly the same timestamp as registration does not establish post-registration activity. If the test fails, the machine remains `PENDING` and the service emits a debug log explaining that no heartbeat has been observed since registration.

### 5. Required Tool Evaluation

The service starts with the static `REQUIRED_TOOL_TYPES` set and copies it into an `EnumSet`. It then removes tool types unsupported by the machine's operating system using `ToolOsSupportService.unsupportedToolTypes(machine)`.

It queries the tool connection repository for records matching:

- the machine identifier,
- the filtered required tool types, and
- `ConnectionStatus.CONNECTED`.

A connection counts only when its `agentToolId` is non-blank. The service maps valid connections to their `ToolType` values and checks that the resulting set contains every filtered required type.

This means an unsupported tool is not an obstacle, but a supported required tool with no connected record or with a blank agent tool identifier is an obstacle.

```mermaid
flowchart TD
    Start["Promotion Request"] --> Enabled{"Managed Status Enabled?"}
    Enabled -->|"No"| Stop["Return"]
    Enabled -->|"Yes"| Lookup["Load Machine"]
    Lookup --> Exists{"Machine Found?"}
    Exists -->|"No"| Unknown["Warn And Return"]
    Exists -->|"Yes"| Status{"Status Is PENDING?"}
    Status -->|"No"| Stop
    Status -->|"Yes"| Heartbeat{"Post-Registration Heartbeat?"}
    Heartbeat -->|"No"| Wait["Remain PENDING"]
    Heartbeat -->|"Yes"| Required["Remove OS-Unsupported Required Tools"]
    Required --> Connected["Load CONNECTED Tool Connections"]
    Connected --> Complete{"Every Required Tool Has Agent ID?"}
    Complete -->|"No"| Wait
    Complete -->|"Yes"| Guarded["Conditional PENDING To MANAGED Write"]
    Guarded --> Updated{"Write Succeeded?"}
    Updated -->|"No"| Concurrent["Another Promotion Won"]
    Updated -->|"Yes"| Publish["Publish DeviceFirstConnectedEvent"]
```

## Atomic Promotion And Concurrency

The final write uses a status predicate rather than an unconditional replacement:

- **Predicate:** machine status is `PENDING`
- **Update:** set machine status to `MANAGED`
- **Result handling:** inspect the returned `MachineWriteResult`

The conditional write closes the race between concurrent triggers, such as a heartbeat and a tool-connection notification arriving at nearly the same time. Only the caller whose update matches `PENDING` receives an updated machine and publishes `DeviceFirstConnectedEvent`. A losing caller receives no updated result and logs that the machine was promoted concurrently.

This produces the intended event behavior:

```mermaid
sequenceDiagram
    participant Heartbeat as Heartbeat Trigger
    participant Tool as Tool Trigger
    participant Service as Device Lifecycle Service
    participant Store as Machine Store
    participant Events as Event Publisher
    Heartbeat->>Service: promoteIfReady(machineId)
    Tool->>Service: promoteIfReady(machineId)
    Service->>Store: Conditional update where status is PENDING
    Store-->>Service: One update succeeds
    Service->>Events: Publish DeviceFirstConnectedEvent
    Service->>Store: Other conditional update finds no PENDING row
    Store-->>Service: No update
```

The event is published only after the successful write, so listeners observe a device whose persisted state is already `MANAGED`.

## Data And Invariants

The service relies on the following invariants:

- `machineId` identifies the machine used for both machine and tool-connection lookups.
- A device cannot be promoted without post-registration activity.
- Required tools are evaluated relative to operating-system support.
- A connected tool without a non-blank `agentToolId` is not considered installed and usable.
- The persisted status must still be `PENDING` at write time.
- A successful state transition produces one `DeviceFirstConnectedEvent` for the winning update.

The implementation does not validate the contents of `machineId`, repair stale timestamps, or infer connectivity from records with another status.

## Logging And Operational Signals

The service uses structured message content with the machine identifier in the relevant messages:

- A warning is logged when a promotion check references an unknown machine.
- Debug logging records why an eligible-looking machine remains `PENDING` because it lacks a post-registration heartbeat.
- Debug logging records when required tools are not all connected.
- Debug logging records a concurrent promotion loser.
- Info logging records the successful `PENDING -> MANAGED` transition.

Because failed eligibility checks are intentionally non-exceptional, operators should use these logs together with machine heartbeat and tool-connection data when diagnosing a device that remains pending.

## Configuration And Rollout

The managed-status feature is disabled by default. Enabling it should be coordinated with consumers that read `DeviceStatus.MANAGED` and with the version of the OpenFrame Client deployed in the tenant.

Recommended rollout checks are:

1. Confirm that the deployed client and server-side consumers understand the `MANAGED` state.
2. Confirm that required tool definitions and operating-system support rules are populated.
3. Confirm that heartbeats update `lastSeen` after registration.
4. Enable `openframe.features.devices.managed-status.enabled` in the target environment.
5. Monitor promotion info logs and pending-device debug logs.

The service does not expose a configuration for individual required tools. The baseline comes from the library's `REQUIRED_TOOL_TYPES` definition, while operating-system exclusions are supplied by `ToolOsSupportService`.

## Failure And Retry Behavior

The service treats most non-eligible conditions as normal waiting states rather than failures:

| Condition | Behavior | Expected next opportunity |
| --- | --- | --- |
| Feature flag disabled | Return without reading the machine | Configuration change |
| Unknown machine | Warn and return | A later lifecycle trigger after registration |
| Machine is not `PENDING` | Return | No promotion action is needed |
| No post-registration heartbeat | Remain `PENDING` and debug-log | A later heartbeat-triggered check |
| Required tool is disconnected | Remain `PENDING` and debug-log | A later tool-connection-triggered check |
| Required tool has a blank agent identifier | Treat as unavailable | A later valid tool-connection-triggered check |
| Concurrent update loses the `PENDING` guard | Do not publish an event | No retry is required for promotion |

There is no local retry loop, exception-based backoff, or compensating transaction in this class. Progress depends on later lifecycle events invoking `promoteIfReady` again.

## Testing Considerations

Tests around this service should cover both eligibility and the guarded side effects:

- The feature flag prevents repository access and promotion when disabled.
- An unknown machine produces no write or event.
- Non-`PENDING` machines are not changed.
- A null or not-after `lastSeen` prevents promotion.
- A required tool unsupported by the machine operating system is excluded.
- Connected records with blank `agentToolId` do not satisfy requirements.
- All filtered required tools must be present before promotion.
- A successful conditional write publishes one `DeviceFirstConnectedEvent` containing the promoted machine.
- A conditional write with no result does not publish an event.
- Repeated calls after promotion are no-ops.

The code graph associates this class with integration tests in the OpenFrame OSS Library, including `FleetRegistrationRecoveryIT` and `MachineFieldLevelWritesIT`. Those tests provide surrounding lifecycle coverage; focused unit tests should still isolate timestamp, tool filtering, and conditional-write behavior.

## Boundaries And Extension Points

The Device Lifecycle Service is a coordinator, not a state-machine framework. Changes should preserve the boundaries below:

- Add or change lifecycle eligibility rules in this service only when they are properties of promotion itself.
- Keep operating-system capability decisions in `ToolOsSupportService`.
- Keep persistence predicates and machine field updates in the machine-writing abstraction.
- Keep reactions to first connection in event listeners rather than adding side effects directly to promotion.
- Preserve the conditional `PENDING` guard whenever changing the write path.

Any change to the meaning of `MANAGED`, the required tool set, or the event contract should be reviewed with the OpenFrame Client registration, heartbeat, tool-connection, and event-listener flows because this service is the point where those signals become a durable lifecycle transition.
