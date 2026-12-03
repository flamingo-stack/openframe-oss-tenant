# Event Deserializers

## Overview

The Event Deserializers module belongs to the OpenFrame Stream Service Core library, consumed by this repository's `openframe-stream` service. It converts heterogeneous event records into the canonical `DeserializedDebeziumMessage` model used by downstream stream handlers, enrichment services, event storage, analytics, and user-facing logs.

The implementation is supplied by OpenFrame OSS Library version `7.0.11`. The source files are linked below to the pinned upstream revision.

Although most inputs arrive through Debezium, several deserializers also process records produced by pollers or application services. The module therefore normalizes both CDC-style records and pre-enriched audit or execution events while preserving source payloads and producing stable identifiers.

## Responsibilities

- Select the event-specific fields from a JSON `after` record.
- Resolve source event types to unified OpenFrame event types.
- Extract agent, machine, tenant, organization, and user context when available.
- Choose the event timestamp and derive the UTC ingest day.
- Generate deterministic event identifiers for idempotent processing.
- Build readable messages and structured error, result, and detail payloads.
- Mark events as visible or skipped according to source-specific rules.
- Enrich Fleet policy and query events using cached Fleet MDM metadata.
- Protect sensitive script environment values before placing execution input into logs.

## Architecture Overview

```mermaid
flowchart LR
    Source["Debezium or Poller Event"] --> Router["Message Type Router"]
    Router --> Base["Integrated Tool Event Deserializer"]
    Router --> Direct["Direct Event Deserializers"]
    Base --> Specialized["Fleet, MeshCentral, OS Update, and RMM Specializations"]
    Specialized --> Normalized["Deserialized Debezium Message"]
    Direct --> Normalized
    Normalized --> Handlers["Stream Handlers and Enrichment"]
    Normalized --> Storage["Event Logs and Analytics"]
```

`IntegratedToolEventDeserializer` provides the template for tool-backed events. Concrete implementations override extraction hooks, while direct implementations build the canonical message themselves when their input shape or validation policy differs substantially.

## Module Groups

### Shared Normalization

[Shared Normalization](shared_normalization/shared_normalization.md) documents the abstract template, common identifier and timestamp rules, details assembly, and the native RMM result base class. Use it as the entry point for understanding behavior shared by the specialized groups below.

### Fleet Events

[Fleet Events](fleet_events/fleet_events.md) covers Fleet activity, host software, policy activity, policy membership, and scheduled query result records, including tenant resolution and cache usage.

### Audit And Access Events

[Audit And Access Events](audit_and_access_events/audit_and_access_events.md) covers identity access changes, Google Workspace audit events, Microsoft 365 audit events, MeshCentral events, and remote-session audit events.

### Execution And Operating-System Events

[Execution And Operating-System Events](execution_and_os_events/execution_and_os_events.md) covers native command and script results plus operating-system update history events.

## Event-Type Inventory

| Deserializer | Input family | Canonical behavior |
| --- | --- | --- |
| `IntegratedToolEventDeserializer` | Shared base | Template for tool-backed events |
| `RmmResultDeserializer` | Native RMM results | Shared command and script extraction |
| `FleetEventDeserializer` | Fleet activity | Activity mapping and Fleet tenant propagation |
| `FleetHostSoftwareDeserializer` | Fleet host software CDC | Minimal marker for software reconciliation |
| `FleetPolicyActivityDeserializer` | Fleet policy activity | Policy lookup, mutation cache eviction, and policy details |
| `FleetPolicyMembershipEventDeserializer` | Fleet policy membership | Pass/fail event and policy metadata |
| `FleetQueryResultEventDeserializer` | Fleet query results | Query lookup and output/error normalization |
| `AccessChangeEventDeserializer` | Identity access changes | Action validation and readable identity messages |
| `GoogleWorkspaceAuditEventDeserializer` | Google Workspace Reports API | Per-event and per-organization idempotency |
| `Microsoft365AuditEventDeserializer` | Microsoft Graph audit API | Per-organization identifiers and failure classification |
| `MeshCentralEventDeserializer` | MeshCentral event documents | Nested JSON parsing and agent-log details |
| `RemoteSessionAuditEventDeserializer` | Remote-session audit records | Session identity, technician context, and deletion messages |
| `OsUpdateHistoryEventDeserializer` | Device OS update history | Install/uninstall and success/failure classification |
| `CommandResultDeserializer` | Native command execution | Command input lookup and result enrichment |
| `ScriptResultDeserializer` | Saved-script execution | Script lookup, outcome classification, and secret removal |

## Common Processing Flow

```mermaid
flowchart TD
    Start["Incoming Record"] --> Presence{{"Payload Row Present?"}}
    Presence -->|"No"| Skip["Return Null or Skipped Message"]
    Presence -->|"Yes"| Extract["Extract Source Fields"]
    Extract --> Time["Resolve Event Timestamp"]
    Time --> Identity["Build Stable Tool Event ID"]
    Identity --> Type["Map to Unified Event Type"]
    Type --> Details["Build Message, Error, Result, and Details"]
    Details --> Output["Return Deserialized Message"]
```

The exact behavior differs by family. CDC-backed tool events generally use the Debezium processing timestamp as a fallback, while poller-produced audit records prefer their source activity timestamp. Delete-oriented Fleet host software records may use the `before` row because their `after` row is empty.

## Data Contract

The normalized output commonly contains:

- The original Debezium payload and serialized source row.
- `sourceEventType` and a mapped `unifiedEventType`.
- A deterministic `toolEventId` where the source provides enough identity.
- UTC `eventTimestamp` and `ingestDay`.
- Agent or machine identifiers, when the source supports them.
- Tenant, organization, and user context when present or resolvable.
- A readable `message` for logs and operational views.
- JSON `details`, with separate error and result sections where applicable.
- Processing and visibility flags.

## Configuration And Dependencies

The module uses Jackson JSON nodes, OpenFrame event and message enums, Debezium payload models, Fleet SDK models, repositories, and stream mapping utilities. Fleet policy and query deserializers optionally use `ClusterTenantIdResolver`; when present, a Fleet `team_id` is converted to the canonical tenant before an API or cache lookup. Without the resolver, the deployment-specific Fleet client path is used.

The upstream implementation is versioned in the following verified source files:

- [IntegratedToolEventDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/IntegratedToolEventDeserializer.java)
- [RmmResultDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/RmmResultDeserializer.java)

## Operational Considerations

### Idempotency

The shared base uses a UUID derived from a composite tool, table or collection, and source identifier. If no source identifier exists, it falls back to a content hash. Google Workspace, Microsoft 365, and RMM result implementations add source-specific identity components to prevent collisions across organizations or execution types.

### Invalid Or Incomplete Records

Most implementations treat a missing `after` row as absent input. Access changes additionally require a parseable `occurredAt`, and unknown actions are returned as skipped messages. Timestamp parse failures generally fall back to the Debezium processing timestamp. Optional field parsing avoids turning absent fields into literal string values.

### Sensitive Data

`ScriptResultDeserializer` removes the values of environment variables marked as secret before adding the stored script to result details. Consumers should preserve this boundary and should not reconstruct secrets from source records in user-facing logs.

## Maintenance Guidance

When adding a deserializer:

1. Decide whether the event fits the shared integrated-tool template or needs direct output construction.
2. Define the stable identity fields before implementing display text.
3. Prefer source timestamps, but document and test the processing-time fallback.
4. Map failures explicitly rather than relying only on a generic unknown type.
5. Keep raw source data available while normalizing fields needed by downstream handlers.
6. Add tests for null rows, malformed timestamps, missing identifiers, replay behavior, and tenant boundaries.

## Related Stream Processing

The Event Deserializers module is one stage in the OpenFrame Stream Service Core pipeline. Event handlers, enrichment, software reconciliation, and Kafka stream configuration consume the normalized output. Those neighboring components are outside this documentation scope; refer to the platform's stream-service documentation for their deployment and topology details.
