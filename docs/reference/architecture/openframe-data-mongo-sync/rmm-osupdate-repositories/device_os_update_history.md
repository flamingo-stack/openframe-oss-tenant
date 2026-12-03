# Device Os Update History

The Device Os Update History module is the persistence boundary for the historical record of operating-system update activity for managed devices. It belongs to the RMM OS-update repository group in `openframe-data-mongo-sync`, alongside the OS Update Catalog, OS Update Devices, and Device OS State modules.

The module is concerned with durable history rather than current state. A current-state view answers what an update-related device condition is now; the history view answers what happened, when it happened, and how the update progressed over time. This separation allows update workflows to remain operationally simple while preserving an audit-oriented record for APIs, reporting, troubleshooting, and support workflows.

> The supplied module tree does not include the implementation component list or source bodies for this module. The design below is therefore based on the module's repository placement, its neighboring RMM OS-update modules, and the surrounding OpenFrame service boundaries. Exact class names, field names, indexes, and query signatures should be confirmed against the implementation before using this page as an API contract.

## Module Context

Device Os Update History is part of the `openframe-data-mongo-sync` artifact. That artifact provides synchronous MongoDB persistence for the service layer. The module is a repository-side component: it should not own update scheduling, operating-system inspection, update execution, or API transport.

Its expected responsibilities are:

- Store historical update records for a device.
- Retrieve records for one device in a stable, useful order.
- Support lookup of an individual history record when the domain requires it.
- Preserve outcome, status, and timing information supplied by the update workflow.
- Keep persistence concerns separate from the current Device OS State and OS Update Catalog data.
- Provide a durable record that can be consumed by higher-level RMM services and API data access code.

Its expected non-responsibilities are:

- Deciding whether a device is eligible for an update.
- Selecting or resolving an update package from the catalog.
- Calling an operating-system update provider.
- Performing retries, scheduling, or command dispatch.
- Publishing events directly to clients.
- Defining HTTP or GraphQL endpoints.

## Architectural Position

The module sits between update orchestration and MongoDB. Update services produce domain-level history information, while the repository translates that information into the persistence representation used by the synchronous MongoDB data layer.

```mermaid
flowchart LR
    Orchestrator["OS Update Orchestration"] --> HistoryPort["History Repository Boundary"]
    HistoryPort --> HistoryModule["Device Os Update History"]
    HistoryModule --> Mongo["MongoDB"]
    HistoryModule -.-> State["Device OS State"]
    HistoryModule -.-> Catalog["OS Update Catalog"]
    HistoryModule --> ReadModels["RMM Read Services"]
```

The solid path represents the primary write and read responsibility. The dotted relationships represent neighboring data concerns that may be used by the application layer when assembling an update view; they do not imply that the history module owns state or catalog data.

## Relationship to Neighboring Modules

The RMM OS-update repository group separates three complementary data sets:

| Module | Primary question | Relationship to Device Os Update History |
| --- | --- | --- |
| OS Update Catalog | Which operating-system updates are known or available? | Supplies update identity or catalog context when a history record refers to an update. |
| OS Update Devices | Which devices are associated with OS-update management? | Supplies device-oriented persistence used to scope or coordinate update operations. |
| Device OS State | What is the device's current OS-update state? | Holds the current view; history retains prior transitions and outcomes. |
| Device Os Update History | What update activity has occurred for this device? | Stores the append-oriented historical view. |

Keeping these concerns separate prevents a new update event from overwriting the current state without leaving an explanation of how that state was reached.

## Data Model Responsibilities

The exact persistence schema is not available in the supplied component listing. Conceptually, a history entry normally needs enough information to correlate an update attempt with a device and to explain its result. The persistence model is expected to cover the following categories:

| Category | Purpose |
| --- | --- |
| Device identity | Identifies the managed device whose update activity is recorded. |
| Update identity | Associates the activity with a catalog item, OS version, package, or update operation. |
| Lifecycle status | Records the meaningful stage or outcome of the update attempt. |
| Timing | Preserves creation, start, completion, and, where applicable, last-change timestamps. |
| Result details | Stores success, failure, cancellation, or other terminal information supplied by the workflow. |
| Correlation data | Connects the record to an operation, command, job, or external update identifier when one exists. |
| Diagnostic context | Retains non-secret error or provider information useful for support and reporting. |

The model should distinguish an update attempt from the current device state. For example, a failed attempt may remain in history after a later attempt succeeds, while Device OS State reflects only the latest applicable condition.

## Persistence Boundary

The repository boundary should make storage operations explicit and should avoid leaking MongoDB-specific details into update orchestration. A typical interaction contract is:

- Create or persist a history record when an update operation reaches a recordable lifecycle point.
- Update a record only when the domain treats the lifecycle as one operation whose status evolves; otherwise append a new event or attempt according to the application contract.
- Find history by device identity, with deterministic ordering and pagination where supported.
- Find a record by its domain identifier or operation correlation identifier where supported.
- Return an empty result for a device with no recorded history rather than manufacturing a current-state entry.

The choice between an append-only event model and a mutable attempt model is an implementation detail that must be verified from the source. Consumers should rely on the repository contract, not on MongoDB collection mechanics.

## Write Flow

The write path begins after an update service has enough information to record a meaningful lifecycle transition. The repository persists the history without deciding whether the transition is valid from an operating-system perspective.

```mermaid
sequenceDiagram
    participant Update as Update Orchestrator
    participant Repo as History Repository
    participant Mapper as Persistence Mapping
    participant Mongo as MongoDB
    Update->>Repo: Submit update activity
    Repo->>Mapper: Convert domain record
    Mapper->>Mongo: Insert or update history document
    Mongo-->>Mapper: Persistence result
    Mapper-->>Repo: Stored record
    Repo-->>Update: Return persistence outcome
```

A failure to persist should remain distinguishable from a failed operating-system update. The update workflow may have completed unsuccessfully, while the history write itself may also fail; callers need enough error information to apply the platform's retry or outbox policy.

## Read Flow

Read consumers typically request history as part of a device details view, an RMM operational screen, a support investigation, or an API response. The module should return persisted records and leave presentation, authorization, and aggregation to the consuming layer.

```mermaid
flowchart TD
    Request["History Read Request"] --> Scope["Resolve Device Scope"]
    Scope --> Repository["Device Os Update History Repository"]
    Repository --> Query["Build Device And Time Query"]
    Query --> Store["Read MongoDB History"]
    Store --> Order["Apply Stable Ordering"]
    Order --> Result["Return History Records"]
    Result --> Consumer["Service Or API Consumer"]
```

Stable ordering is important when multiple updates share a timestamp or when records are paged. The concrete sort keys and pagination mechanism are implementation details and should be documented here once the repository source is available.

## Lifecycle Semantics

The history module should preserve the distinction between operational phases and terminal outcomes. A representative lifecycle is shown below; the actual status vocabulary must come from the domain model.

```mermaid
stateDiagram-v2
    [*] --> Recorded
    Recorded --> InProgress
    InProgress --> Succeeded
    InProgress --> Failed
    InProgress --> Cancelled
    Failed --> InProgress
    Succeeded --> [*]
    Cancelled --> [*]
```

The transition from Failed back to InProgress represents a later attempt, not necessarily mutation of the original record. Whether retries create a new record or revise an existing one depends on the implementation's identity and idempotency rules.

## Idempotency and Consistency Considerations

History writes commonly receive duplicate notifications because update commands, message delivery, or process retries may be repeated. The persistence implementation should therefore make its duplicate-handling behavior explicit.

Important questions for maintainers include:

- What field uniquely identifies an update attempt or lifecycle event?
- Can the same operation be safely written more than once?
- Is a duplicate ignored, merged, or recorded as a separate attempt?
- Are status transitions guarded against moving a terminal record backward?
- Which timestamp is used for ordering when application time and persistence time differ?
- Does a device-history query include incomplete records?
- What happens when an update references a device or catalog item that is not present locally?

These rules are especially important when the history repository is called from asynchronous update processing but implemented through the synchronous MongoDB artifact.

## Error Handling

Persistence failures should be classified separately from domain outcomes:

| Condition | Meaning | Expected consumer concern |
| --- | --- | --- |
| No history found | The device has no persisted update records in the requested scope. | Render an empty history or continue without history. |
| Validation failure | The record lacks required identity or lifecycle data. | Reject the write and fix the producer contract. |
| Duplicate operation | The same operation was submitted again. | Apply the repository's idempotency policy. |
| MongoDB availability failure | The store could not accept or return the request. | Use the owning service's retry, outbox, or failure policy. |
| Serialization or mapping failure | Domain and persistence representations are incompatible. | Treat as an implementation or deployment defect. |

The repository should not silently convert infrastructure failures into an empty history result. Doing so would make an unavailable history store look like a device with no update activity.

## Security and Data Handling

Device update history may contain device identifiers, operating-system information, provider responses, and diagnostic messages. The module should follow the data access and logging conventions established by the parent MongoDB artifact and the consuming service.

In particular:

- Do not persist access tokens, private keys, or raw credentials as diagnostic context.
- Avoid logging complete history documents when identifiers or provider responses are sensitive.
- Enforce tenant and device scope before returning records to a caller.
- Keep authorization in the service or API boundary unless the repository contract explicitly carries tenant scope.
- Use bounded diagnostic fields so a provider error cannot create unbounded documents.

## Operational Behavior

The module is part of the synchronous MongoDB persistence path. Operational behavior therefore depends on the MongoDB configuration and repository conventions supplied by `openframe-data-mongo-sync`, while update-specific meaning comes from the RMM OS-update services.

For production readiness, maintainers should verify:

- The history collection has indexes matching its most frequent device and time-range queries.
- Query ordering remains deterministic under pagination.
- History retention is defined separately from current-state retention.
- Large diagnostic payloads are bounded or externalized.
- Duplicate writes are observable without producing excessive log volume.
- Database outages are surfaced to the owning workflow and do not appear as normal empty results.
- Tenant boundaries are included in the effective query scope.

## Testing Strategy

Tests for this module should cover the persistence contract rather than re-test operating-system update logic. Recommended coverage includes:

1. Mapping a valid domain record to its MongoDB representation and back.
2. Persisting a new history record.
3. Reading records for one device in the documented order.
4. Returning an empty result for a device without history.
5. Handling duplicate operation identifiers according to the idempotency policy.
6. Preserving terminal outcomes and timestamps.
7. Rejecting missing device or operation identity when those fields are required.
8. Propagating MongoDB and mapping failures without converting them to successful results.
9. Enforcing tenant scope when it is part of the repository contract.
10. Verifying indexes or query plans for the principal history lookup.

Integration tests should use the same MongoDB conventions as the surrounding synchronous data modules. Contract tests should verify that update services and API read consumers agree on status and identifier semantics.

## Dependencies and Consumers

The module's direct architectural dependencies are:

- `openframe-data-mongo-sync` for synchronous MongoDB repository infrastructure.
- `openframe-data-mongo-common` for shared persistence and device-domain types where applicable.
- The RMM OS-update service layer for update lifecycle information.
- API or read-service consumers that expose device update history to operators or clients.

The module should remain independent of transport-specific controllers and should not depend on a particular UI representation. This keeps the same persisted history usable by operational APIs, background reporting, and support tooling.

## Maintenance Checklist

When changing Device Os Update History, review the following together:

- Domain identifiers and status transitions in the OS-update services.
- Device OS State synchronization rules.
- OS Update Catalog references and deletion behavior.
- MongoDB indexes, retention, and migration needs.
- Tenant and authorization scope at every read path.
- Retry and duplicate-delivery behavior of the calling workflow.
- API or reporting consumers that deserialize history records.
- Tests for both successful and infrastructure-failure paths.

A schema change is not complete until writers, repository reads, and all consumers agree on the new representation and its lifecycle semantics.

## Summary

Device Os Update History provides the durable historical view for operating-system update activity. It complements, rather than replaces, current Device OS State and catalog data. Its core value is preserving the sequence and outcome of update operations behind a stable repository boundary, while leaving scheduling, execution, authorization, transport, and presentation to the appropriate OpenFrame layers.
