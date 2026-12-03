# Audit And Access Events

## Purpose

Audit And Access Events normalize identity changes, cloud-provider audit records, MeshCentral events, and remote-session audit records. These sources are generally pre-enriched or structurally different from standard CDC rows, so several implementations construct `DeserializedDebeziumMessage` directly.

## Identity Access Changes

`AccessChangeEventDeserializer` requires a valid ISO 8601 `occurredAt`. It maps profile creation and directory account link or unlink actions to identity unified event types. Unknown actions remain `UNKNOWN` and are marked for skipped processing. The event ID combines `accessChangeId` with `organizationId` when available. Details preserve actor, target, system, evidence, reason, connection, and sign-in fields.

## Google Workspace

`GoogleWorkspaceAuditEventDeserializer` handles one event per poller record. It uses `activityTime` when valid, preserves the nested `event` object and connection metadata, and stores the actor email as the user ID. The identifier combines `uniqueQualifier`, `eventKey` or `eventIndex`, and organization ID so multi-organization fan-out does not overwrite events. Event names containing `_FAILURE` map to the Google Workspace failure type; otherwise the source event type is mapped with an `OTHER` fallback.

The nested parameter union is intentionally passed through. Consumers must account for string, Boolean, integer, multi-value, and nested multi-message parameter representations rather than assuming every parameter has a string `value`.

## Microsoft 365

`Microsoft365AuditEventDeserializer` processes Microsoft Graph directory audits. It prefers `activityDateTime`, uses `auditId` plus organization ID for idempotent identity, and stores `initiatedBy`, `targetResources`, `additionalDetails`, and connection metadata. `failure` and `timeout` results map to the Microsoft 365 failure type. Other categories use mapped types with an `OTHER` fallback. The initiated user's principal name becomes the normalized user ID.

## MeshCentral

`MeshCentralEventDeserializer` accepts either an object or a JSON string. It extracts node ID, event type, action, message, domain, Mongo-style object IDs, timestamps, and numeric message IDs. Event type and action are combined when both exist. Timeline statistics are marked to skip processing. Agent-log fields `msgid` and `msgArgs` are retained as details.

## Remote Sessions

`RemoteSessionAuditEventDeserializer` handles remote-session lifecycle audit records directly. It uses the session and event type as the identity, maps the event type to `UnifiedEventType`, attaches the Mesh node and machine IDs, and records technician context. The display message currently describes deletion by technician and the details retain session, technician ID, and technician name.

```mermaid
flowchart TD
    Access["Access Change"] --> Identity["Identity Event"]
    Google["Google Workspace Audit"] --> Cloud["Cloud Audit Event"]
    Microsoft["Microsoft 365 Audit"] --> Cloud
    Mesh["MeshCentral Event"] --> Tool["Tool Audit Event"]
    Session["Remote Session Audit"] --> Tool
    Identity --> Output["Normalized Audit Message"]
    Cloud --> Output
    Tool --> Output
```

## Failure And Replay Behavior

Cloud audit records preserve source payloads and use organization-aware identifiers because one source record can fan out to multiple organizations. Invalid source timestamps fall back to the processing timestamp. Access changes are stricter: missing or malformed occurrence time produces a skipped message rather than an inferred event day.

## Source Files

- [AccessChangeEventDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/AccessChangeEventDeserializer.java)
- [GoogleWorkspaceAuditEventDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/GoogleWorkspaceAuditEventDeserializer.java)
- [Microsoft365AuditEventDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/Microsoft365AuditEventDeserializer.java)
- [MeshCentralEventDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/MeshCentralEventDeserializer.java)
- [RemoteSessionAuditEventDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/RemoteSessionAuditEventDeserializer.java)
