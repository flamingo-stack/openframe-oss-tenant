# Models Package Update Status

The Models Package Update Status module defines the wire-level event contract for package-update lifecycle reporting in the OpenFrame client. It describes why an update is waiting, whether it completed successfully, or why it failed. The model is implemented by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is consumed at runtime by the OpenFrame client packaged in OpenFrame OSS Tenant.

The module is intentionally focused on immutable message data and status semantics. It does not perform package-manager operations, acquire application locks, close applications, or publish messages itself. Those responsibilities belong to the package-update services and listeners that create and transport this model.

## Source And Ownership

- **Runtime library:** `openframe_agent_lib`
- **Upstream repository:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- **Pinned tenant dependency:** `openframe_agent_lib` version `v0.0.5`
- **Source file:** [`package_update_status.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_update_status.rs)
- **Message kind:** `package-update.status`
- **Subject pattern:** `machine.<machine_id>.package-update.status`

## Responsibilities

The Models Package Update Status module provides four related capabilities:

1. **Event identity:** It supplies the message kind and derives the machine-scoped NATS subject.
2. **Lifecycle representation:** It represents `WAITING`, `DONE`, and `FAILED` update states.
3. **State-specific detail:** It attaches waiting, completion, or failure information only when relevant.
4. **Failure policy metadata:** It identifies which failure reasons are retryable and exposes their wire names.

The module uses Serde serialization and deserialization. Struct fields use camelCase on the wire, while enum values use `SCREAMING_SNAKE_CASE`.

## Architecture Overview

The status model sits between package-update execution and status consumers. The update command and package-manager services determine the facts; this module packages those facts into a stable event; the publisher and server-side listeners can then route and persist the event.

```mermaid
flowchart LR
    CommandListener["Package Update Command"] --> UpdateRun["Package Update Run Manager"]
    UpdateRun --> StatusModel["Models Package Update Status"]
    StatusModel --> Publisher["NATS Message Publisher"]
    Publisher --> Subject["Machine Scoped Status Subject"]
    Subject --> Consumers["Server And Client Consumers"]
    PackageRef["Package Reference"] --> StatusModel
    UpdateSource["Update Source"] --> StatusModel
    Gate["Update Gate And Lock State"] --> UpdateRun
```

The model depends directly on the sibling package-update types `PackageRef` and `UpdateSource`. The surrounding package-update flow is represented in the module tree by the package-update command listener, package-manager update runner, update orders, update gate, and status reporter.

## Public Data Model

### Package Update Status Message

`PackageUpdateStatusMessage` is the top-level event envelope. It contains identity, timing, source, package, current state, and an optional state-specific payload.

| Field | Type | Wire form | Purpose |
| --- | --- | --- | --- |
| `event_id` | `String` | `eventId` | Identifies this lifecycle event. |
| `request_id` | `String` | `requestId` | Correlates all events produced for one update request. |
| `machine_id` | `String` | `machineId` | Identifies the machine reporting the update. |
| `at` | `String` | `at` | Records the event timestamp supplied by the caller. |
| `source` | `UpdateSource` | `source` | Identifies how or why the update was requested. |
| `package` | `PackageRef` | `package` | Identifies the package being updated. |
| `installed_version` | `Option<String>` | `installedVersion` | Version installed when the event was produced, when known. |
| `available_version` | `Option<String>` | `availableVersion` | Target or discovered version, when known. |
| `state` | `UpdateStatus` | `state` | Current lifecycle state. |
| `waiting` | `Option<Waiting>` | `waiting` | Waiting details when `state` is `WAITING`. |
| `done` | `Option<Done>` | `done` | Completion details when `state` is `DONE`. |
| `failed` | `Option<Failed>` | `failed` | Failure details when `state` is `FAILED`. |

Optional fields are omitted during serialization when they are absent. This keeps a status event focused on the active lifecycle state and permits partial version information.

### Lifecycle States

`UpdateStatus` has three wire values:

| Rust variant | Wire value | Meaning |
| --- | --- | --- |
| `Waiting` | `WAITING` | The update cannot proceed yet and is waiting for a condition to change. |
| `Done` | `DONE` | The update reached a terminal successful outcome. |
| `Failed` | `FAILED` | The update reached a terminal unsuccessful outcome. |

A status event is a snapshot of one lifecycle transition or outcome. The `request_id` provides correlation across multiple snapshots, while `event_id` distinguishes individual events.

## Waiting State

`Waiting` explains why execution is deferred and whether the client is prompting or counting down before continuing.

| Field | Type | Wire form | Purpose |
| --- | --- | --- | --- |
| `reason` | `WaitReason` | `reason` | Condition preventing immediate execution. |
| `phase` | `WaitPhase` | `phase` | Current interaction phase. |
| `holders` | `Vec<HolderInfo>` | `holders` | Applications or users associated with the blocking condition. Defaults to an empty list. |
| `closes_at` | `Option<String>` | `closesAt` | Optional deadline for the waiting or close phase. |

`WaitReason` supports the following conditions:

- `APP_RUNNING`: an application is running and may need to be closed before package changes.
- `MANAGER_BUSY`: the package manager is already handling another operation.
- `NO_USER_SESSION`: no interactive user session is available for the required action.

`WaitPhase` distinguishes `PROMPT` from `COUNTDOWN`. A prompt indicates that user-facing coordination is required; a countdown indicates that a previously announced transition is progressing toward its deadline.

`HolderInfo` identifies a blocking application through `app` and may include the associated `user`. The user field is optional because the application may be known without a resolvable user identity.

## Completion State

`Done` records a successful terminal outcome:

| Field | Type | Wire form | Purpose |
| --- | --- | --- | --- |
| `result` | `DoneResult` | `result` | Whether a package version changed. |
| `reboot_required` | `bool` | `rebootRequired` | Indicates whether the machine must reboot to finish the update. |
| `relaunched` | `bool` | `relaunched` | Indicates whether a closed application or related process was relaunched. |

`DoneResult` has two wire values:

- `UPGRADED`: the package was changed to a newer version.
- `ALREADY_LATEST`: the requested package was already at the latest applicable version.

Both outcomes are successful. Consumers should not interpret `ALREADY_LATEST` as a failure or as evidence that the request was ignored.

## Failure State

`Failed` records a terminal unsuccessful outcome:

| Field | Type | Wire form | Purpose |
| --- | --- | --- | --- |
| `reason` | `FailReason` | `reason` | Categorizes the failure. |
| `exit_code` | `Option<i64>` | `exitCode` | Optional process or package-manager exit code. |
| `message` | `Option<String>` | `message` | Optional diagnostic text. |

`FailReason` supports these wire values:

| Variant | Wire value | Retryable | Interpretation |
| --- | --- | --- | --- |
| `ManagerError` | `MANAGER_ERROR` | Yes | The package manager reported an operational error. |
| `ManagerMissing` | `MANAGER_MISSING` | No | The required package manager is not installed or discoverable. |
| `CloseFailed` | `CLOSE_FAILED` | Yes | Required application closing did not complete. |
| `Timeout` | `TIMEOUT` | Yes | The operation exceeded its permitted time. |
| `NotSupported` | `NOT_SUPPORTED` | No | The requested operation is unsupported on the platform or manager. |
| `Superseded` | `SUPERSEDED` | No | A newer or conflicting request replaced this request. |
| `NotInstalled` | `NOT_INSTALLED` | No | The target package is not installed. |
| `NotUpgradable` | `NOT_UPGRADABLE` | No | The package cannot be upgraded from its current state. |

The `retryable` method returns `true` only for `MANAGER_ERROR`, `TIMEOUT`, and `CLOSE_FAILED`. The `name` method returns the exact uppercase wire name for each failure reason, which is useful when status handling needs a stable string without serializing the entire enum.

## Event Routing

The `package_update_status_subject` function creates a machine-scoped subject from a machine identifier:

```text
machine.<machine_id>.package-update.status
```

For example, a machine identifier of `device-42` produces the subject `machine.device-42.package-update.status`. The subject keeps update events isolated by machine while preserving a consistent suffix for subscribers.

```mermaid
flowchart TD
    Request["Update Request"] --> MachineId["Machine Identifier"]
    MachineId --> SubjectBuilder["package_update_status_subject"]
    SubjectBuilder --> Subject["machine.machine_id.package-update.status"]
    Status["PackageUpdateStatusMessage"] --> Publisher["Status Publisher"]
    Subject --> Publisher
    Publisher --> Subscriber["Status Subscriber"]
```

The function performs string composition only. It does not validate, normalize, or escape the supplied machine identifier. Callers are therefore responsible for supplying the canonical machine identifier used by the rest of the client.

## Lifecycle And State Transitions

The normal lifecycle begins when a package-update request is accepted and ends with either a successful `DONE` event or a `FAILED` event. Waiting events may occur more than once as application, manager, or session conditions change.

```mermaid
stateDiagram-v2
    [*] --> WAITING
    WAITING --> WAITING: "Condition remains unresolved"
    WAITING --> DONE: "Package operation succeeds"
    WAITING --> FAILED: "Operation cannot continue"
    DONE --> [*]
    FAILED --> [*]
```

A waiting event should include `waiting` and normally omit `done` and `failed`. A done event should include `done` and normally omit `waiting` and `failed`. A failed event should include `failed` and normally omit `waiting` and `done`. The Rust type system permits all optional payload fields to be present, so producers must preserve this semantic invariant when constructing messages.

## End-To-End Processing Flow

```mermaid
sequenceDiagram
    participant Listener as "Command Listener"
    participant Runner as "Package Update Runner"
    participant Gate as "Update Gate"
    participant Model as "Status Model"
    participant Nats as "NATS Publisher"
    participant Consumer as "Status Consumer"
    Listener->>Runner: "Accept update request"
    Runner->>Gate: "Check manager and application conditions"
    Gate-->>Runner: "Return gate decision"
    Runner->>Model: "Create WAITING event when blocked"
    Model->>Nats: "Publish machine scoped status"
    Nats->>Consumer: "Deliver status event"
    Runner->>Model: "Create DONE or FAILED event"
    Model->>Nats: "Publish terminal status"
    Nats->>Consumer: "Deliver terminal event"
```

The model does not decide whether an update is blocked. The update gate and package-manager services supply that decision, while the status reporter maps it to `Waiting`, `Done`, or `Failed` detail.

## Integration With Neighboring Components

The module tree shows several nearby components that provide the surrounding behavior:

- **Package update command listener:** receives the update command and starts handling it.
- **Package update run manager:** coordinates package-manager execution and restart-related signals.
- **Package update orders:** tracks submitted, active, changed, and completed update orders.
- **Package update status reporter:** reports rejected or superseded requests and is the closest producer-side integration point for status events.
- **Package manager core:** identifies package managers, dependencies, and package presence.
- **Package manager update gate:** evaluates application, holder, and operational conditions before an update proceeds.
- **NATS message publisher:** transports the status event after the subject has been derived.
- **Result store and delivery services:** provide durable delivery and settlement behavior for broader client results, when the surrounding service routes status through that infrastructure.

These components are referenced by role rather than duplicated here. Their implementation-specific contracts should be documented with their respective modules when those files are generated.

## Serialization Contract

The model derives `Serialize` and `Deserialize` for all public structs and enums.

- Struct names and fields use camelCase on the wire.
- Enum values use `SCREAMING_SNAKE_CASE`.
- `waiting`, `done`, `failed`, `installedVersion`, `availableVersion`, `closesAt`, `exitCode`, and `message` are omitted when absent.
- `holders` defaults to an empty list when omitted during deserialization.
- `eventId`, `requestId`, `machineId`, and `at` are required fields.
- `state`, `source`, and `package` are required fields.

A representative serialized shape is:

```json
{
  "eventId": "event-123",
  "requestId": "request-456",
  "machineId": "device-42",
  "at": "2026-01-15T12:00:00Z",
  "source": "USER",
  "package": {},
  "installedVersion": "1.2.0",
  "availableVersion": "1.3.0",
  "state": "WAITING",
  "waiting": {
    "reason": "APP_RUNNING",
    "phase": "PROMPT",
    "holders": [
      {
        "app": "ExampleApp",
        "user": "operator"
      }
    ]
  }
}
```

The `source` and `package` values are represented symbolically in this example because their complete schemas belong to the neighboring package-update model components.

## Operational Guidance

### For Producers

- Set `state` and the matching detail payload together.
- Preserve `request_id` across every event in one update attempt.
- Use a new `event_id` for each lifecycle event.
- Include version fields whenever the package manager can provide reliable values.
- Use `FailReason::retryable` rather than duplicating retry policy in callers.
- Publish to the subject returned by `package_update_status_subject`.

### For Consumers

- Route by the `state` field before reading state-specific payloads.
- Treat `DONE` with `ALREADY_LATEST` as successful completion.
- Use `requestId` to correlate waiting and terminal events.
- Use `eventId` for deduplication when delivery can be retried.
- Treat retryability as an advisory policy signal, not proof that an immediate retry is safe.
- Display `message` and `exitCode` as diagnostics rather than stable reason identifiers.

### For Diagnostics

When investigating an update, start with the machine subject and request identifier, then inspect the sequence of states. A repeated `WAITING` sequence usually indicates an unresolved gate condition; a terminal retryable failure suggests transient operational remediation; a terminal non-retryable failure generally indicates an unsupported, superseded, or inapplicable request.

## Boundary Conditions

The model deliberately leaves several policies to its callers:

- It does not enforce that only one detail payload matches `state`.
- It does not validate timestamp format for `at` or `closes_at`.
- It does not validate package or update-source values.
- It does not decide retry timing or retry count.
- It does not guarantee event ordering across transports.
- It does not include a generic error payload beyond `FailReason`, optional exit code, and optional message.

Consequently, producers should enforce semantic consistency before publishing, and consumers should tolerate missing optional diagnostic fields.

## Summary

Models Package Update Status is the shared event contract for package-update progress and outcome reporting in the OpenFrame client. It provides machine-scoped routing, correlated lifecycle events, structured waiting details, explicit successful outcomes, and categorized failures with retryability metadata. Execution services determine what happened; this module provides the stable representation that allows the rest of the platform to observe and act on it.
