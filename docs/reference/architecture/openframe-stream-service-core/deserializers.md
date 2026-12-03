# Deserializers

The Deserializers module converts event records into the canonical `DeserializedDebeziumMessage` model consumed by the OpenFrame stream service. It is implemented in the OpenFrame OSS Library's `openframe-stream-service-core` artifact and runs in this repository's `openframe-stream` service.

The module supports several event families:

- Fleet MDM activity, policy, membership, query, and software CDC records.
- MeshCentral event records, including nested JSON and agent-log metadata.
- Google Workspace and Microsoft 365 audit records that are produced by pollers rather than Debezium CDC.
- Native OpenFrame command and saved-script execution results.
- OS update history records.
- Remote-session audit records.
- Identity access-change records.

All listed implementation classes come from `com.openframe.oss:openframe-stream-service-core` version `7.0.11`. The source links below point to the library revision used by this repository.

## Purpose and Responsibilities

The module establishes a common boundary between heterogeneous source events and downstream stream processing. A deserializer is responsible for selecting the event row, extracting stable identifiers and timestamps, assigning a `MessageType`, mapping source-specific event names to `UnifiedEventType`, and constructing readable messages and structured details.

The normalized result can carry:

- The original Debezium payload and serialized source row.
- Tenant, organization, user, machine, and agent identity.
- A source event type and integrated-tool type.
- A deterministic tool-event identifier for idempotent storage.
- An event timestamp and UTC ingest day.
- Human-readable message text.
- Structured result, error, and additional-detail JSON.
- Visibility and skip-processing decisions.

## Architecture Overview

The module is part of the stream-service ingestion path. Kafka records are classified by `MessageType`, dispatched to the matching deserializer, normalized, and then passed to handlers and enrichment services elsewhere in the stream service.

```mermaid
flowchart LR
    Source["CDC or poller event"] --> Envelope["CommonDebeziumMessage"]
    Envelope --> Dispatch["MessageType dispatch"]
    Dispatch --> Family["Family-specific deserializer"]
    Family --> Normalize["DeserializedDebeziumMessage"]
    Normalize --> Enrich["Handlers and enrichment"]
    Enrich --> Stores["Event log and domain stores"]

    subgraph families["Deserializer families"]
        Fleet["Fleet events"]
        Mesh["MeshCentral events"]
        Audit["Cloud audit events"]
        Rmm["RMM results"]
        System["OS and session events"]
    end

    Family --> families
```

Most implementations are Spring components. The shared `IntegratedToolEventDeserializer` template is used by Fleet, MeshCentral, OS-update, and native RMM implementations. Standalone implementations are used where the source shape or normalization rules do not fit that template.

## Common Normalization Contract

### Integrated Tool Template

`IntegratedToolEventDeserializer` is the main reusable base class. Its `deserialize` method performs the common workflow:

1. Reads the Debezium `after` row and returns no normalized event when the row is absent or null.
2. Converts the row through `toEventNode`, allowing nested source payloads such as MeshCentral events to be unwrapped.
3. Selects a source timestamp, falling back to the Debezium processing timestamp.
4. Extracts source type, source message ID, agent ID, tenant ID, message text, and tool-event ID through subclass hooks.
5. Builds a details object containing optional error, result, and additional information.
6. Maps the source event to a unified event type through `EventTypeMapper`.
7. Generates a deterministic UUID from the tool, source table or collection, and source identifier.
8. Sets skip-processing and visibility flags from configured source-event lists.

The template also handles both relational Debezium metadata (`table`) and MongoDB metadata (`collection`). If an event has no primary identifier, it uses a content-hash-based fallback before generating the deterministic UUID.

### Details Construction

Details are assembled from three optional subclass-provided fragments:

- `getError` becomes `error`.
- `getResult` becomes `result`.
- `getDetails` becomes `additional_info` when it contains a JSON object.

Valid JSON is retained as structured JSON. Invalid error and result JSON is preserved as a string, while invalid additional details are logged and omitted. This allows source-specific data to remain inspectable without making normalization fail for a malformed optional field.

### Timestamp and Identity Rules

The normalized `ingestDay` is formatted in UTC. Event-specific timestamps take precedence over the Debezium processing timestamp when a source supplies one. Fleet-based implementations use the `team_id` field as a tenant discriminator when available; shared-cluster implementations can resolve that discriminator through `ClusterTenantIdResolver` for Fleet API lookups.

## Component Inventory

### Shared Base Classes

- [`IntegratedToolEventDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/IntegratedToolEventDeserializer.java) defines the common normalization, details, timestamp, tenant, visibility, and deterministic-ID behavior.
- [`RmmResultDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/RmmResultDeserializer.java) specializes the template for native command and script execution results. It extracts machine and execution identity, stdout and stderr, exit status, timeout state, failure information, and execution timing.

### Fleet MDM Events

- [`FleetEventDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/FleetEventDeserializer.java) handles general Fleet activity rows. It uses `activity_type` as the source type, `id` as the event identifier, `created_at` as the event timestamp, and Fleet activity mappings for readable messages.
- [`FleetPolicyActivityDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/FleetPolicyActivityDeserializer.java) enriches policy activity with policy metadata. It reads `policy_id` from activity details, resolves the policy through `FleetMdmCacheService`, evicts stale policy cache entries for edit and delete events, and places policy attributes in the result block.
- [`FleetPolicyMembershipEventDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/FleetPolicyMembershipEventDeserializer.java) converts a `passes` flag into pass or fail source types. It uses the policy and host pair as the event identity and places policy metadata, policy ID, and automation iteration into either the result or error block.
- [`FleetQueryResultEventDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/FleetQueryResultEventDeserializer.java) normalizes scheduled-query results. It resolves query names and SQL through the Fleet cache, distinguishes error from data output, and preserves either parsed JSON or plain text output.
- [`FleetHostSoftwareDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/FleetHostSoftwareDeserializer.java) handles host-software CDC rows, including deletes whose source row is in `before`. It intentionally emits a minimal normalized envelope because downstream `DeviceSoftwareHandler` resolves the tenant from `host_id`.

The Fleet policy and query deserializers use the optional cluster tenant resolver only for shared-cluster cache/API calls. In per-tenant deployments, the resolver is absent and the deployment-scoped client behavior is retained.

### MeshCentral Events

[`MeshCentralEventDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/MeshCentralEventDeserializer.java) accepts either an object node or a JSON-encoded string. It extracts:

- `nodeid` as the agent identity.
- `etype` and `action` as a combined source type when both exist.
- `_id.$oid`, or `_id`, as the source identifier.
- `domain` as the tenant discriminator.
- `msg` as the readable message.
- `$date` inside `time` as the source timestamp.
- `msgid` and `msgArgs` as agent-log details.

The deserializer skips MeshCentral server timeline statistics through its configured skip list while keeping other events visible.

### Cloud Audit Events

The cloud audit deserializers are standalone because their input is pre-enriched by pollers rather than produced directly as ordinary CDC rows.

- [`GoogleWorkspaceAuditEventDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/GoogleWorkspaceAuditEventDeserializer.java) processes one flattened Reports API event at a time. It uses `activityTime`, `eventType`, `eventName`, and `uniqueQualifier`; appends the organization ID to the event ID when present; maps failure-looking event names to `GWS_AUDIT_FAILURE`; and preserves the nested event, IP address, and connection metadata. The raw parameter union is passed through without narrowing it to only string values.
- [`Microsoft365AuditEventDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/Microsoft365AuditEventDeserializer.java) processes Microsoft Graph directory audit records. It uses `activityDateTime`, `category`, `auditId`, and `activityDisplayName`; appends the organization ID to the event ID; maps failure and timeout results to `M365_AUDIT_FAILURE`; and preserves initiator, target-resource, additional-detail, and connection data.

Both cloud audit implementations deliberately include organization identity in the tool-event ID. This prevents records fanned out to multiple organizations from overwriting one another while preserving replay idempotency.

### Access and Remote Session Events

- [`AccessChangeEventDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/AccessChangeEventDeserializer.java) handles identity profile creation and directory-account link or unlink events. It validates `occurredAt`, maps known actions to identity-specific unified event types, creates a readable action message, copies selected evidence fields into details, and marks missing timestamps or unknown actions for skipped processing.
- [`RemoteSessionAuditEventDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/RemoteSessionAuditEventDeserializer.java) handles remote-session audit events. It uses the session and event type as a composite identifier, maps the event type directly to `UnifiedEventType`, and records the technician and session information in details.

### OS Update History

[`OsUpdateHistoryEventDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/OsUpdateHistoryEventDeserializer.java) represents one device-reported install or uninstall operation as a log event. It derives the source type from operation and result, treats failed and aborted results as failures, uses `machineId:entryKey` for replay-safe identity, uses `installedAt` rather than report time, and records update identifier, operation, result, and error code in details.

### Native RMM Execution Results

- [`CommandResultDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/CommandResultDeserializer.java) binds the shared RMM logic to `COMMAND_EXECUTED`. It adds the dispatched command, shell, privilege level, and timeout to the result input by looking up the matching `CommandExecution` row using tenant, execution, and machine identity.
- [`ScriptResultDeserializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/ScriptResultDeserializer.java) binds the shared logic to `SCRIPT_EXECUTED`. It classifies success through `ExecutionOutcomeClassifier`, resolves script or software-package context, and attaches a sanitized script document to the result. Secret environment-variable values are removed before the result is serialized.

The two result types share the same inbound execution-result shape but use distinct message types and source event names. This preserves common output handling while allowing downstream routing to distinguish commands from scripts.

## Processing Flows

### Generic Integrated-Tool Flow

```mermaid
flowchart TD
    Input["Debezium payload"] --> After["Read after row"]
    After --> Valid{{"Row present?"}}
    Valid -->|"No"| Drop["Return no normalized event"]
    Valid -->|"Yes"| Event["Convert to event node"]
    Event --> Fields["Extract source fields"]
    Fields --> Time["Choose source or processing timestamp"]
    Fields --> Id["Build deterministic tool-event ID"]
    Fields --> Details["Build error, result, and additional details"]
    Time --> Output["Build DeserializedDebeziumMessage"]
    Id --> Output
    Details --> Output
    Output --> Stream["Downstream stream processing"]
```

### RMM Result Flow

```mermaid
sequenceDiagram
    participant Kafka as "Kafka record"
    participant Deserializer as "RMM result deserializer"
    participant Repository as "Execution repository"
    participant Classifier as "Outcome classifier"
    participant Stream as "Stream handlers"

    Kafka->>Deserializer: "Provide execution result"
    Deserializer->>Classifier: "Classify timeout and failure state"
    Deserializer->>Repository: "Resolve command, script, or package context"
    Repository-->>Deserializer: "Return optional execution metadata"
    Deserializer-->>Stream: "Emit normalized result and details"
```

### Identifier and Tenant Semantics

```mermaid
flowchart LR
    Row["Source row"] --> Tenant["Extract tenant discriminator"]
    Tenant --> FleetTenant["Fleet team_id or resolved tenant"]
    Tenant --> DirectTenant["Pre-enriched tenantId"]
    Row --> Key["Extract source identifier"]
    Key --> Composite["Compose stable source key"]
    Composite --> Uuid["Generate deterministic UUID"]
    FleetTenant --> Normalized["Normalized event"]
    DirectTenant --> Normalized
    Uuid --> Normalized
```

## Error Handling and Edge Cases

- Null `after` rows are ignored by the shared template and several standalone implementations. Host-software deletes are the exception: they read `before` so delete activity can still trigger downstream handling.
- Timestamp parsing failures generally fall back to the Debezium processing timestamp. Access-change events instead mark records for skipped processing when `occurredAt` is absent or invalid, because the event cannot be placed reliably on its timeline.
- Optional JSON fields are parsed when possible and retained as plain text when parsing fails. Cache lookup failures do not prevent Fleet query or policy events from being normalized; they reduce enrichment detail instead.
- Missing source identifiers use a deterministic content-hash fallback in the shared template. Specialized implementations use their documented composite identifiers or return a nullable identifier when the source cannot provide one.
- Unknown Fleet, cloud-audit, or access-change types are represented as unknown or family-specific fallback unified types and may be marked for skipped processing according to the implementation.
- Script result enrichment removes secret environment-variable values. This is a data-protection requirement, not merely a presentation choice.

## Extension Guidance

To add a new integrated-tool deserializer:

1. Extend `IntegratedToolEventDeserializer` when the source is a row-oriented event that can use the common normalization contract.
2. Implement the source hooks for agent or machine identity, tenant, event type, source identifier, message, timestamp, and details.
3. Define a `MessageType` binding and register the component through the stream-service dispatch configuration.
4. Prefer a source identifier that is stable across retries and fan-out. Include tenant or organization identity when the same source record can be copied across scopes.
5. Use `getError`, `getResult`, and `getDetails` for structured output rather than embedding unbounded source data in the readable message.
6. Use the standalone `KafkaMessageDeserializer` shape when the source requires custom validation, pre-enriched fields, or a different null/delete policy.

When changing an existing deserializer, preserve deterministic identifiers, UTC day calculation, tenant semantics, and secret-handling behavior. These fields affect idempotency, routing, search, and data protection downstream.

## Source and Ownership

The Deserializers module is owned by the OpenFrame OSS Library and consumed at runtime by this repository's `openframe-stream` service. The dependency is pinned to library version `7.0.11` in the repository ecosystem metadata. The implementation source is external to this repository; each component link in this document points to the verified library source revision used for the module.
