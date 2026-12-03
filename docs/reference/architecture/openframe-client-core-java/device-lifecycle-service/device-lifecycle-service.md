# Device Lifecycle Service

The Device Lifecycle Service promotes a registered device from `PENDING` to `MANAGED` after the device has demonstrated that it is operational. Promotion is deliberately conservative: managed status must be enabled, the machine must have reported after registration, and every required tool supported by the machine's operating system must have a valid connected agent tool.

The service is implemented in the OpenFrame OSS Library's `openframe-client-core` artifact and runs as part of this repository's OpenFrame client service. The source implementation is available in [DeviceLifecycleService.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/DeviceLifecycleService.java).

## Responsibilities

The Device Lifecycle Service has four responsibilities:

- Guard the managed-status feature behind `openframe.features.devices.managed-status.enabled`.
- Load a machine and evaluate whether it has completed the first-connection prerequisites.
- Verify required tool connectivity while excluding tools unsupported by the machine's operating system.
- Atomically change the machine status and publish a `DeviceFirstConnectedEvent` exactly once for a successful promotion.

The service does not register machines, create tool connections, or perform the heartbeat itself. Those activities are performed by the surrounding client registration, listener, and reporting flows. This service coordinates the state transition once those signals are persisted.

## Position in the Client Architecture

The service belongs to the Java client service layer supplied by `com.openframe.oss:openframe-client-core`. It sits between persisted machine and tool state and the application event mechanism.

```mermaid
flowchart LR
    Registration["Device Registration"] --> MachineState["Machine Repository"]
    Heartbeat["Heartbeat Reporting"] --> MachineState
    ToolListeners["Tool Connection Listeners"] --> ToolState["Tool Connection Repository"]
    Trigger["Promotion Trigger"] --> Lifecycle["Device Lifecycle Service"]
    MachineState --> Lifecycle
    ToolState --> Lifecycle
    OsSupport["Tool OS Support Service"] --> Lifecycle
    Lifecycle --> Writer["Machine Writer"]
    Writer --> MachineState
    Lifecycle --> Event["Device First Connected Event"]
```

A trigger may be produced by any client flow that knows new device state has arrived. The implementation itself is intentionally safe to call repeatedly: a machine that is no longer `PENDING` is ignored, and a concurrent promotion is suppressed by the conditional write.

## Promotion Contract

A machine is promoted only when all of the following conditions are true:

1. The managed-status feature is enabled.
2. A machine with the requested machine ID exists.
3. The machine status is `PENDING`.
4. `lastSeen` is present and is later than `registeredAt`, unless `registeredAt` is absent.
5. Every required tool type that is supported by the machine's operating system has a connected tool connection.
6. Each counted connection has a non-blank `agentToolId`.
7. The conditional status update still finds the machine in `PENDING` state.

If any prerequisite fails, the method returns without changing the machine or publishing an event.

## Public Entry Point

### `promoteIfReady`

`promoteIfReady(String machineId)` is the public entry point. Its behavior is:

- When managed status is disabled, return immediately. This preserves rollback compatibility because no device can enter a status that older deployments may not understand.
- When the machine ID is unknown, log a warning and ignore the request.
- When the machine exists, evaluate it with the private eligibility checks.

The method does not throw an error for an unknown machine. This makes late or duplicated promotion signals harmless from the caller's perspective.

## Eligibility Evaluation

### Pending Status Guard

Only machines whose current status is `DeviceStatus.PENDING` are eligible. Existing `MANAGED` devices and devices in any other state are left unchanged.

### First Heartbeat Requirement

The `hasReported` check compares the machine's timestamps:

```text
eligible = lastSeen is not null
           and (registeredAt is null or lastSeen is after registeredAt)
```

This prevents registration alone from promoting a device. A heartbeat must be observed after registration when a registration timestamp is available. If the timestamps are equal, the device remains pending because the implementation uses a strict `isAfter` comparison.

### Required Tool Requirement

The service starts with the shared `REQUIRED_TOOL_TYPES` set. It then removes tool types reported as unsupported by `ToolOsSupportService` for the machine. The remaining set is the machine-specific requirement.

The service queries `ToolConnectionRepository` for connections matching:

- the machine ID,
- one of the remaining required tool types, and
- `ConnectionStatus.CONNECTED`.

It counts only connections with a non-blank `agentToolId`, maps them to their tool types, and requires the resulting set to contain every supported required type. Multiple connections of the same type do not weaken the requirement, because the check is set-based.

```mermaid
flowchart TD
    Start["Load Pending Machine"] --> Reported{"Heartbeat after registration?"}
    Reported -->|"No"| StayPending["Remain PENDING"]
    Reported -->|"Yes"| Required["Load Required Tool Types"]
    Required --> Filter["Remove OS-Unsupported Tools"]
    Filter --> Connected["Find CONNECTED Tool Connections"]
    Connected --> AgentId["Keep Connections with Agent Tool IDs"]
    AgentId --> Complete{"All Supported Required Types Present?"}
    Complete -->|"No"| StayPending
    Complete -->|"Yes"| Promote["Attempt Atomic Promotion"]
```

## Atomic Promotion

The final transition is performed by `MachineWriter` with a status predicate requiring the stored status to still be `PENDING`:

```text
match: machineId = requested ID and status = PENDING
update: status = MANAGED
```

This predicate is the concurrency guard. For example, a heartbeat-triggered promotion and a tool-connection-triggered promotion may evaluate the same machine at nearly the same time. Only the first conditional update can match. The other update receives no write result and does not publish a second event.

On a successful write, the service:

1. Obtains the updated machine from `MachineWriteResult`.
2. Logs the `PENDING` to `MANAGED` transition with the machine ID.
3. Publishes `DeviceFirstConnectedEvent` with the promoted machine.

```mermaid
sequenceDiagram
    participant Trigger as Promotion Trigger
    participant Service as Device Lifecycle Service
    participant MachineRepo as Machine Repository
    participant ToolRepo as Tool Connection Repository
    participant Writer as Machine Writer
    participant Events as Application Event Publisher

    Trigger->>Service: promoteIfReady(machineId)
    Service->>MachineRepo: findByMachineId(machineId)
    MachineRepo-->>Service: Pending machine
    Service->>ToolRepo: Find supported connected tools
    ToolRepo-->>Service: Tool connections
    Service->>Writer: Update status where current status is PENDING
    alt Conditional update succeeds
        Writer-->>Service: Updated machine
        Service->>Events: Publish DeviceFirstConnectedEvent
    else Another caller promoted first
        Writer-->>Service: No matching write
        Service-->>Trigger: No-op
    end
```

## Collaborating Components

| Collaborator | Role in Device Lifecycle Service |
| --- | --- |
| `MachineRepository` | Loads the machine by its stable machine ID. |
| `ToolConnectionRepository` | Finds connected tool connections for the machine and required tool types. |
| `MachineWriter` | Applies the guarded status update and returns the post-write machine. |
| `ToolOsSupportService` | Identifies required tool types unsupported by the machine's operating system. |
| `ApplicationEventPublisher` | Emits `DeviceFirstConnectedEvent` after a successful promotion. |
| `Machine` | Supplies status, machine ID, registration timestamp, and last-seen timestamp. |
| `ToolConnection` | Supplies tool type, connection status, and agent tool ID. |
| `DeviceStatus` | Defines the lifecycle states, including `PENDING` and `MANAGED`. |
| `ConnectionStatus` | Identifies whether a tool connection is connected. |
| `ToolType` | Identifies the tool categories required for device readiness. |

These collaborators are constructor-injected through Lombok's `@RequiredArgsConstructor`. The class is a Spring `@Service` and uses SLF4J logging through Lombok's `@Slf4j`.

## Configuration

The feature is controlled by the following property:

```yaml
openframe:
  features:
    devices:
      managed-status:
        enabled: false
```

The default is `false`. Deployments must explicitly enable the feature before any device can be promoted. Keeping the default disabled ensures that deployments which do not yet support the `MANAGED` state continue to operate safely.

The service does not define scheduling, retry, or persistence connection settings. Those concerns belong to the caller and the injected repositories and writer.

## State Transition Behavior

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PENDING: Missing heartbeat or tool connection
    PENDING --> MANAGED: Feature enabled and all prerequisites met
    MANAGED --> MANAGED: Repeated promotion request ignored
```

The transition is one-way within this service. There is no demotion path, cleanup path, or explicit retry loop. A later invocation can re-evaluate a still-pending machine after the missing heartbeat or tool connection has been persisted.

## Failure And Concurrency Handling

### Feature Disabled

The service exits before reading the machine repository. No database query, tool query, write, or event publication occurs.

### Unknown Machine

An unknown machine ID produces a warning log and no state change. This accommodates delayed messages and race conditions between deletion or registration flows and promotion signals.

### Incomplete Device Readiness

A missing or non-subsequent heartbeat, unsupported-required-tool filtering result, absent connection, disconnected connection, or blank `agentToolId` leaves the machine pending. The service logs diagnostic messages for the heartbeat and tool-readiness failures.

### Concurrent Promotion

The conditional `PENDING` predicate ensures that only one caller can transition a machine and publish the first-connected event. A caller that loses the race logs a debug message and performs no additional action.

### Event Publication Boundary

The event is published only after `MachineWriter` reports a successful update. Consumers therefore receive the first-connected event only for a promotion accepted by the persistence layer. Event consumer behavior is outside this module's implementation.

## Observability

The service emits the following useful log signals:

- Warning when a promotion request references an unknown machine.
- Debug message when no post-registration heartbeat exists.
- Debug message when required tools are not all connected.
- Info message when a device is promoted, including its machine ID.
- Debug message when another caller has already promoted the device.

There are no metrics or explicit exception mappings in the class itself. Operational dashboards should correlate these logs with machine heartbeat and tool-connection reporting if promotion throughput needs to be diagnosed.

## Testing Considerations

The code graph identifies the service in integration-test coverage through `FleetRegistrationRecoveryIT` and `MachineFieldLevelWritesIT` in the OpenFrame OSS Library. The source repository's test files should be consulted for the current fixture and persistence setup before adding cases.

Recommended behavior-focused cases include:

- managed status disabled causes an immediate no-op;
- unknown machine IDs are ignored;
- non-pending machines are not changed;
- a missing heartbeat leaves a machine pending;
- a heartbeat at exactly the registration timestamp does not qualify;
- a heartbeat after registration qualifies for the next check;
- unsupported required tools are excluded from the requirement;
- disconnected tools and blank agent tool IDs do not satisfy readiness;
- all supported required tools cause a guarded `PENDING` to `MANAGED` update;
- a successful update publishes one `DeviceFirstConnectedEvent`;
- a conditional-update race publishes no duplicate event.

## Source And Ownership

- Implementation: [DeviceLifecycleService.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/DeviceLifecycleService.java)
- Providing artifact: `com.openframe.oss:openframe-client-core`
- Runtime role: Java OpenFrame client service used by OpenFrame OSS Tenant
- Feature default: managed status disabled

The implementation is supplied by the OpenFrame OSS Library at version `7.0.11` for this repository's Maven dependency set. Changes to lifecycle semantics should therefore be reviewed against the library version consumed by the tenant service, along with the machine persistence and event consumers that depend on the transition.
