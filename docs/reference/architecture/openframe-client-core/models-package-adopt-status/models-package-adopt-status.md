# Models Package Adopt Status

The Models Package Adopt Status module defines the wire contract used by the OpenFrame client to report the result of adopting an existing package installation. It is implemented in the OpenFrame OSS Library's Rust client and consumed at runtime by this repository's `openframe-client` application through the `openframe_agent_lib` artifact.

The module is deliberately focused on transport data rather than adoption behavior. It supplies a subject-building function, a top-level status message, a state discriminator, successful adoption outcomes, and failure reasons. Package-adoption execution is handled elsewhere by the package-manager and command-listener components.

## Module Scope

The Models Package Adopt Status module provides five public contract elements:

- `package_adopt_status_subject`, which derives the NATS subject for a machine.
- `PackageAdoptStatusMessage`, which carries request identity, machine identity, time, state, and human-readable context.
- `AdoptState`, which distinguishes a completed adoption from a failed attempt.
- `AdoptOutcome`, which classifies successful adoption behavior.
- `AdoptFailReason`, which classifies why adoption could not complete.

The source is maintained in the OpenFrame OSS Library and is pinned by this repository through the `openframe_agent_lib` client dependency. The documented implementation is available in the [OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_adopt_status.rs).

## Architectural Role

The module sits between the package-adoption workflow and the client's message-publishing infrastructure. An adoption runner produces an `AdoptState`, wraps it in a `PackageAdoptStatusMessage`, and publishes the serialized message to the machine-specific subject returned by `package_adopt_status_subject`.

The model does not perform package discovery, package-manager operations, authorization, retries, or NATS connection management. Those responsibilities remain in the surrounding client services. This separation lets consumers depend on a stable event schema while the adoption implementation evolves independently.

```mermaid
flowchart LR
    Request["Package Adopt Request"] --> Runner["Package Adoption Workflow"]
    Runner --> State["Adopt State"]
    State --> Message["Package Adopt Status Message"]
    Machine["Machine Identifier"] --> Subject["Machine Status Subject"]
    Message --> Serializer["Serde Serialization"]
    Subject --> Publisher["NATS Message Publisher"]
    Serializer --> Publisher
    Publisher --> Backend["OpenFrame Backend"]
```

## Contract Components

### Package Adopt Status Subject

`package_adopt_status_subject(machine_id: &str) -> String` creates a machine-scoped subject using the constant kind `package-adopt.status`.

The resulting pattern is:

```text
machine.<machine_id>.package-adopt.status
```

For example, a machine identifier of `machine-42` produces the subject `machine.machine-42.package-adopt.status`. The function centralizes subject construction so publishers and subscribers use the same routing convention.

The function does not validate or normalize the supplied machine identifier. Callers are therefore responsible for providing the canonical identifier used by the rest of the client and backend.

### Package Adopt Status Message

`PackageAdoptStatusMessage` is a serializable Rust structure with camel-case field names on the wire. It contains:

| Field | Type | Purpose |
| --- | --- | --- |
| `event_id` | `String` | Identifies this emitted status event. |
| `request_id` | `String` | Correlates the status with the adoption request. |
| `machine_id` | `String` | Identifies the client machine reporting the result. |
| `at` | `String` | Carries the event timestamp supplied by the caller. |
| `state` | `AdoptState` | Encodes completion or failure details. |
| `message` | `String` | Provides human-readable status context. |

The `state` field is flattened during serialization. Consequently, the state discriminator and its fields appear alongside the top-level message fields rather than under a nested `state` object.

### Adoption State

`AdoptState` is a tagged enum. Its serialized discriminator is `state`, and the discriminator values use screaming snake case:

- `DONE` identifies a completed adoption and includes `outcome` and `restartRequired`.
- `FAILED` identifies an unsuccessful adoption and includes `reason`.

The enum is exhaustive from the model's perspective: a consumer should branch on the discriminator and treat unknown future values according to its compatibility policy.

### Successful Adoption Outcomes

`AdoptOutcome` describes what happened when adoption completed:

| Wire value | Meaning |
| --- | --- |
| `ADOPTED_IN_PLACE` | The existing installation was brought under management without reinstalling it. |
| `REINSTALLED` | The package was installed again as part of adoption. |
| `ALREADY_MANAGED` | The installation was already managed, so no new adoption was required. |

A `DONE` state also carries `restartRequired`. This boolean is independent of the outcome and tells downstream consumers whether a restart is needed after the adoption operation.

### Adoption Failure Reasons

`AdoptFailReason` gives consumers a stable machine-readable explanation for a `FAILED` state:

| Wire value | Interpretation |
| --- | --- |
| `NOT_SUPPORTED` | The requested adoption operation is not supported in the current environment. |
| `MANAGER_MISSING` | The required package manager is unavailable. |
| `NO_USER_SESSION` | Adoption requires a user session that is not present. |
| `NOT_FOUND` | The target package or installation could not be found. |
| `IDENTITY_UNKNOWN` | The installation identity could not be determined. |
| `IDENTITY_MISMATCH` | The discovered identity does not match the requested package. |
| `NEEDS_ADMIN` | Administrative privileges are required. |
| `NOT_OLDER` | The candidate installation does not meet the expected age or version condition. |
| `VERSION_UNKNOWN` | The installed version could not be determined. |
| `APP_RUNNING` | The target application is currently running. |
| `RUNNING_UNKNOWN` | The running state could not be determined. |
| `RESTART_PENDING` | A restart is already pending and prevents adoption. |
| `MANAGER_ERROR` | The package manager reported an operational error. |
| `TIMEOUT` | The operation did not complete within its allowed time. |

These values separate actionable environmental conditions, such as `NEEDS_ADMIN` or `APP_RUNNING`, from lookup and package-manager failures. The human-readable `message` should supplement the enum rather than replace it.

## Serialization Contract

All public model types derive `Serialize`. The serialization rules are:

- Struct fields use camel case, such as `eventId`, `requestId`, `machineId`, and `restartRequired`.
- `AdoptState` uses a `state` discriminator.
- State and enum variants use screaming snake case.
- `AdoptState` is flattened into the enclosing status message.
- `AdoptOutcome` and `AdoptFailReason` are scalar string values in serialized output.

A successful status therefore has the following shape:

```json
{
  "eventId": "event-123",
  "requestId": "request-456",
  "machineId": "machine-42",
  "at": "2026-01-15T12:00:00Z",
  "state": "DONE",
  "outcome": "ADOPTED_IN_PLACE",
  "restartRequired": false,
  "message": "Existing installation adopted"
}
```

A failed status has this shape:

```json
{
  "eventId": "event-124",
  "requestId": "request-456",
  "machineId": "machine-42",
  "at": "2026-01-15T12:01:00Z",
  "state": "FAILED",
  "reason": "NEEDS_ADMIN",
  "message": "Administrative privileges are required"
}
```

The timestamp is represented as a string, so timestamp format and clock-source policy are determined by the caller. The model itself does not parse or validate `at`.

## Status Flow

The status event represents the reporting side of adoption. A request is correlated by `requestId`, evaluated by the adoption workflow, converted into one of the two state branches, and published under the machine-specific subject.

```mermaid
flowchart TD
    Start["Adoption Request"] --> Evaluate["Evaluate Target Installation"]
    Evaluate --> Decision{"Adoption Completed?"}
    Decision -->|"Yes"| Outcome["Select Adoption Outcome"]
    Outcome --> Restart["Set Restart Requirement"]
    Restart --> Done["Build DONE Status"]
    Decision -->|"No"| Reason["Select Failure Reason"]
    Reason --> Failed["Build FAILED Status"]
    Done --> Serialize["Serialize Status Message"]
    Failed --> Serialize
    Serialize --> Publish["Publish Machine Status Event"]
```

## Integration Boundaries

### Adoption Producers

The package-manager adoption workflow is the natural producer of this model. It determines whether an installation can be adopted, selects an outcome or failure reason, and supplies the identifiers and message text. The status model does not invoke that workflow; it only represents its result.

The command-listener layer is the command-facing boundary for package adoption. It can receive an adoption command and coordinate execution, while this module provides the event contract used to report the resulting state.

### Transport

The subject function provides the routing key, while the message structure provides the payload. A NATS publisher or equivalent transport adapter is responsible for connection state, delivery, acknowledgement, and retry behavior. None of those concerns are encoded in `PackageAdoptStatusMessage`.

### Backend Consumers

Backend consumers can use `requestId` to correlate an event with a command, `machineId` to scope the event, and `state` plus `outcome` or `reason` to drive status handling. Consumers should not infer success from `message`; they should use the machine-readable discriminator and enum values.

## Compatibility Considerations

- Preserve the `package-adopt.status` kind when changing implementation details.
- Preserve the `machine.<machine_id>.<kind>` subject structure so existing subscriptions continue to receive events.
- Treat `state`, `outcome`, and `reason` as protocol values rather than display labels.
- Keep `message` suitable for operators, but do not require it for machine decisions.
- Account for the flattened state representation when writing deserializers.
- Plan for additive enum variants and unknown values when building forward-compatible consumers.
- Keep `requestId` stable across retries so repeated status events remain correlatable.

## Relationship to the Client Package

Models Package Adopt Status is one of the package-management message contracts in the OpenFrame client. It complements the package-adoption request model and the package-update status model, while remaining independent of package execution, installation persistence, and result-outbox mechanics. Those neighboring concerns are represented by separate modules in the supplied module tree and should remain responsible for their own schemas and lifecycle behavior.

## Testing And Maintenance

The source file declares a colocated test module through `package_adopt_status_tests.rs`. Maintenance tests should verify at least:

- Subject construction for representative machine identifiers.
- Camel-case field serialization.
- Flattening of `AdoptState` into the top-level JSON object.
- Exact discriminator and enum spellings.
- Presence of `restartRequired` for `DONE` states.
- Presence of `reason` for `FAILED` states.
- Serialization of every success outcome and failure reason.

When adding a new state or enum value, update producers, consumers, compatibility tests, and operational documentation together. A model-only change can compile successfully while still breaking a downstream event parser.

## Reference Implementation

The implementation belongs to the OpenFrame OSS Library artifact used by this repository's client runtime. Refer to the verified [package adoption status source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_adopt_status.rs) for the authoritative Rust declarations and serialization attributes.
