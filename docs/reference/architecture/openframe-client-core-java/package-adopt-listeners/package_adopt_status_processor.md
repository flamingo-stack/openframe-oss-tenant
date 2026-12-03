# Package Adopt Status Processor

## Overview

The Package Adopt Status Processor finalizes package-adoption operations reported by an OpenFrame client. It consumes a `PackageAdoptStatusMessage`, verifies that the report belongs to a known machine and an adoption request, then records completion or failure across device state, execution history, aggregate request status, and delivery tracking.

The implementation is supplied by the OpenFrame OSS Library `openframe-client-core` artifact and runs in this repository's `openframe-client` service. The processor is enabled only when `openframe.rmm.software.enabled` is set to `true`.

Source: [PackageAdoptStatusProcessor.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageadopt/PackageAdoptStatusProcessor.java)

## Responsibilities

The Package Adopt Status Processor has five responsibilities:

1. **Correlate reports with requests** by machine ID and request ID.
2. **Ignore unrelated reports** when the machine is unknown, the request is missing, or the request is not a package-adoption action.
3. **Complete successful adoption operations** with a human-readable summary and optional restart guidance.
4. **Fail unsuccessful operations** using an error assembled from the engine's reason and message.
5. **Roll up device outcomes** into the parent package request and update delivery tracking.

It does not initiate package adoption, execute package-manager commands, or discover software. Those activities occur elsewhere in the client workflow. This processor handles the status transition after the package-adoption engine has reported an outcome.

## Position in the Client Workflow

The processor belongs to the Java client listener path for package adoption. A status listener or equivalent event consumer supplies the machine ID and status message; the processor then coordinates persistence and delivery bookkeeping.

```mermaid
flowchart LR
    Engine["Package Adoption Engine"] -->|"PackageAdoptStatusMessage"| Listener["Package Adopt Status Listener"]
    Listener --> Processor["Package Adopt Status Processor"]
    Processor --> MachineRepo["Machine Repository"]
    Processor --> RequestRepo["Package Update Request Repository"]
    Processor --> DeviceStateRepo["Package Update Device State Repository"]
    Processor --> Recorder["Package Update Execution Recorder"]
    Processor --> Tracker["Delivery Tracker"]
```

The processor is part of the `openframe-client-core` library consumed by this repository's `openframe-client` service. The implementation source is maintained in the separate OpenFrame OSS Library repository.

## Construction and Activation

`PackageAdoptStatusProcessor` is a Spring component with constructor injection provided by Lombok's `@RequiredArgsConstructor`. It is active only under the following condition:

```text
openframe.rmm.software.enabled=true
```

The component also uses Lombok's `@Slf4j` for operational logging. Its collaborators are:

| Collaborator | Role |
| --- | --- |
| `MachineRepository` | Resolves the reported machine and provides its tenant ID. |
| `PackageUpdateRequestRepository` | Finds the correlated request and persists rolled-up request status. |
| `PackageUpdateDeviceStateRepository` | Atomically finishes the machine's in-progress adoption state. |
| `PackageUpdateExecutionRecorder` | Records successful or failed execution history. |
| `DeliveryTracker` | Marks adoption delivery as complete or failed. |

## Processing Contract

The public entry point is:

```java
public void process(String machineId, PackageAdoptStatusMessage event)
```

Processing follows this order:

1. Read `requestId` from the event.
2. Resolve the machine by `machineId`.
3. Use the machine's tenant ID and the event request ID to find a package-update request.
4. Require the request action to be `SoftwareAction.ADOPT`.
5. Route `State.DONE` to completion processing.
6. Route every other state to failure processing.

The request lookup is tenant-aware. This prevents a request ID from being accepted solely because it exists without establishing that it belongs to the reported machine's tenant.

```mermaid
flowchart TD
    Start["Status Event"] --> Resolve["Resolve Machine"]
    Resolve -->|"Unknown machine"| Ignore["Log and Ignore"]
    Resolve -->|"Known machine"| Lookup["Find Request by Tenant and Request ID"]
    Lookup -->|"Missing or non-ADOPT request"| Ignore
    Lookup -->|"ADOPT request"| StateCheck{"DONE?"}
    StateCheck -->|"Yes"| Complete["Complete Adoption"]
    StateCheck -->|"No"| Fail["Fail Adoption"]
```

## Successful Status Processing

When the event state is `State.DONE`, the processor derives a summary from the event outcome and restart flag.

| Event outcome | Summary |
| --- | --- |
| No outcome | `Adopted.` |
| `ADOPTED_IN_PLACE` | `Adopted in place.` |
| `REINSTALLED` | `Reinstalled.` |
| `ALREADY_MANAGED` | `Already managed by Homebrew.` |

When `restartRequired` is `true`, the processor appends ` Restart the app.` to the selected summary. A missing outcome therefore still produces a valid generic success message.

The completion sequence is:

1. Call `finishInProgress` for the tenant, request, and machine with `COMPLETED` and no error.
2. If no in-progress state was finished, log that the operation is no longer adopting and stop. This makes duplicate or late `DONE` events harmless.
3. Record the successful execution and summary.
4. Recalculate the aggregate request status with `rollUp`.
5. Mark the package-adoption delivery as done.
6. Log the adopted software and correlation identifiers.

```mermaid
sequenceDiagram
    participant E as Adoption Engine
    participant P as Status Processor
    participant S as Device State Repository
    participant R as Execution Recorder
    participant Q as Request Repository
    participant D as Delivery Tracker
    E->>P: DONE status
    P->>S: Finish in-progress state as COMPLETED
    alt State was already finalized
        S-->>P: false
        P-->>E: Ignore duplicate or late status
    else State was active
        S-->>P: true
        P->>R: Record successful execution and summary
        P->>Q: Roll up parent request status
        P->>D: Mark package adoption delivery done
    end
```

## Failed Status Processing

For a non-`DONE` event, the processor constructs an error string from the event's `reason` and `message`:

- If the reason is blank and the message is present, use the message.
- If both reason and message are blank, use `Adoption failed`.
- If the reason is present and the message is blank, use the reason.
- If both are present, use the format `reason: message`.

The processor then attempts to finish the in-progress device state as `FAILED`. If that state has already been finalized, it logs and ignores the late report. Otherwise it records the failure, rolls up the parent request, and tries to fail the corresponding delivery.

Delivery failure is conditional: the processor first looks up the existing package-adoption delivery, extracts its dispatch ID, builds a `DeliveryRef`, and calls `DeliveryTracker.fail`. A missing delivery record does not prevent the execution failure from being persisted.

```mermaid
flowchart TD
    Event["Non-DONE Status"] --> Error["Build Error from Reason and Message"]
    Error --> Finish["Finish In-Progress State as FAILED"]
    Finish -->|"Already finalized"| Ignore["Log and Ignore"]
    Finish -->|"Transition succeeded"| Record["Record Failed Execution"]
    Record --> Rollup["Roll Up Request Status"]
    Rollup --> DeliveryLookup["Find Package Adoption Delivery"]
    DeliveryLookup -->|"Found"| DeliveryFail["Fail Delivery"]
    DeliveryLookup -->|"Not found"| Log["Retain Persisted Failure and Log"]
```

## Engine-Initiated Failure

The public method

```java
public void failByEngine(PackageUpdateRequest request, String machineId, String error)
```

handles failures detected by the local engine rather than received as a status event. It reuses the same `failInProgress` transition used by event-driven failures:

1. Finish the device state as `FAILED`.
2. Record the failed execution.
3. Roll up the request status.
4. Log the engine failure if the state transition succeeded.

If the request is no longer in progress, the method logs that no further adoption action is needed and does not repeat persistence or delivery work. Unlike `fail`, this path does not perform an explicit delivery lookup and failure call after the state transition; it is intended for engine-side failure handling where the surrounding workflow owns delivery behavior.

## Request Status Roll-Up

The `rollUp` method recalculates the request-level status from all device states belonging to the same tenant and request:

```java
public void rollUp(PackageUpdateRequest request)
```

It obtains all `PackageUpdateDeviceState` records, delegates status calculation to `PackageUpdateDeviceStateReducer.rollUpStatus`, and returns without writing when:

- the reducer produces no status, or
- the calculated status equals the request's current status.

When the status changes, the processor updates the request status, sets `updatedAt` to the current `Instant`, and saves the request. This avoids unnecessary writes while ensuring that a device-level completion or failure can advance the aggregate request state.

```mermaid
flowchart LR
    DeviceStates["All Device States"] --> Reducer["Package Update Device State Reducer"]
    Reducer -->|"No result or unchanged"| NoWrite["No Request Write"]
    Reducer -->|"Changed status"| Update["Set Status and updatedAt"]
    Update --> Save["Save Package Update Request"]
```

## Idempotency and Late Events

The processor uses the repository's `finishInProgress` result as the transition guard. A `false` result means that the machine-level operation was not active, so the processor does not record a second terminal execution or repeat completion work.

This behavior protects against:

- duplicate engine reports,
- delayed messages arriving after another component finalized the operation, and
- repeated failure handling after an engine-side failure.

Unknown machines and unmatched requests are also ignored rather than creating state. These safeguards make status processing correlation-driven and side-effect limited.

## Error Handling and Observability

The processor does not throw an application-level exception for an unknown machine, absent request, duplicate terminal event, or absent delivery record. Instead, it emits structured log messages containing relevant identifiers such as:

- machine ID,
- tenant-derived request correlation,
- request ID, and
- software ID when a request is available.

Successful adoption is logged at info level. Ignored reports and already-finalized operations are logged at info level. Unknown machines and failed adoption operations are logged at warn level. The event's normalized error string is reused for both execution history and delivery failure where applicable.

## Dependency Relationships

The processor directly depends on package-adoption and package-update domain types:

- `PackageAdoptStatusMessage` supplies state, outcome, restart, reason, and message data.
- `PackageUpdateRequest` identifies the tenant, request, software, action, and aggregate status.
- `PackageUpdateDeviceState` supplies the device-level records used during roll-up.
- `SoftwareAction` restricts correlation to `ADOPT` requests.
- `SoftwareActionStatus` represents `COMPLETED` and `FAILED` terminal states.
- `MachineDelivery` and `DeliveryRef` connect execution outcomes to delivery tracking.

The processor also delegates aggregate status policy to `PackageUpdateDeviceStateReducer` and execution history persistence to `PackageUpdateExecutionRecorder`. Those collaborators are intentionally kept outside this class so the processor coordinates the workflow without duplicating state-reduction or recording rules.

## Operational Considerations

- Enable software RMM processing before expecting this component to be created by Spring.
- Preserve the original request ID and machine ID when publishing adoption status events; both are required for correlation.
- Treat `DONE` as the only success state. Any other state is interpreted as a failure report by this implementation.
- Include an outcome when possible to provide a precise user-facing summary.
- Include a reason and message for actionable failure diagnostics; the processor preserves both in a normalized format.
- Do not assume that a successful device transition means the aggregate request is complete. The processor recalculates the request status across all device states.

## Summary

The Package Adopt Status Processor is the terminal state coordinator for package adoption in the OpenFrame client. It validates event ownership, performs guarded device-level transitions, records execution outcomes, updates request-level status, and synchronizes delivery tracking. Its design emphasizes tenant-aware correlation, idempotent terminal handling, and preservation of engine-provided diagnostics while leaving package execution and aggregate reduction to dedicated collaborators.
