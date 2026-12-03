# Audit Logging

The Audit Logging module records the save lifecycle of integrated tool-agent documents in the MongoDB-backed data layer. It is implemented by `IntegratedToolAgentChangeLogger`, a Spring Data MongoDB event listener supplied by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact.

The logger observes both sides of a persistence operation:

- **Before save**: records the agent state received immediately before MongoDB persistence.
- **After save**: records the agent state after the save event has completed.

This module is deliberately narrow. It emits structured application log entries; it does not write audit records to a MongoDB audit collection, alter the document, publish a message, or expose an API endpoint.

## Module Context

Audit Logging belongs to the MongoDB synchronous data-access layer rather than to an application service. The implementation comes from the upstream `com.openframe.oss:openframe-data-mongo-sync` library, which this repository consumes at version `7.0.11`.

| Item | Value |
| --- | --- |
| Implementation | `IntegratedToolAgentChangeLogger` |
| Package | `com.openframe.data.audit` |
| Framework role | Spring Data MongoDB event listener |
| Observed document | `IntegratedToolAgent` |
| Event phases | `BeforeSaveEvent` and `AfterSaveEvent` |
| Output | SLF4J `INFO` log entries |
| Persistence side effects | None |
| Upstream artifact | `com.openframe.oss:openframe-data-mongo-sync:7.0.11` |

The implementation source is available in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/audit/IntegratedToolAgentChangeLogger.java).

## Responsibilities

The logger has four responsibilities:

1. Register itself as a Spring component so that the MongoDB event infrastructure can discover it.
2. Receive `BeforeSaveEvent<IntegratedToolAgent>` callbacks.
3. Receive `AfterSaveEvent<IntegratedToolAgent>` callbacks.
4. Convert selected document fields into a compact, consistent log message.

It does not decide whether a tool agent may be saved, validate the document, assign a version, calculate publication state, or retry a failed write. Those concerns remain with the persistence and domain layers that produce the MongoDB events.

## Architecture Overview

The application persistence path supplies MongoDB lifecycle events. Spring Data dispatches events for documents matching the listener's generic type, and the logger converts each matching event into an application log entry.

```mermaid
flowchart LR
    Caller["Application Service"] --> MongoTemplate["Spring Data MongoDB"]
    MongoTemplate --> Before["BeforeSaveEvent<IntegratedToolAgent>"]
    MongoTemplate --> After["AfterSaveEvent<IntegratedToolAgent>"]
    Before --> Logger["IntegratedToolAgentChangeLogger"]
    After --> Logger
    Logger --> Slf4j["SLF4J Application Log"]
    MongoTemplate --> Database["MongoDB"]
```

The listener is passive with respect to persistence. It observes the lifecycle but does not control the write path or change the event source.

## Component Design

### IntegratedToolAgentChangeLogger

`IntegratedToolAgentChangeLogger` extends `AbstractMongoEventListener<IntegratedToolAgent>`. The generic type restricts the listener's intended scope to `IntegratedToolAgent` documents.

The class is annotated with `@Component`, making it eligible for component scanning. Its `@Slf4j` annotation provides the logger used by the private logging method. The class overrides two event callbacks:

| Callback | Event type | Logged phase | Source used |
| --- | --- | --- | --- |
| `onBeforeSave` | `BeforeSaveEvent<IntegratedToolAgent>` | `before` | `event.getSource()` |
| `onAfterSave` | `AfterSaveEvent<IntegratedToolAgent>` | `after` | `event.getSource()` |

Both callbacks follow the same pattern: obtain the event source and delegate to `log(String phase, IntegratedToolAgent agent)`. Keeping formatting in one method ensures that before-save and after-save entries have the same field set and state representation.

### Logged Fields

The logger extracts the following values from the agent:

| Log field | Source | Meaning |
| --- | --- | --- |
| `id` | `agent.getId()` | Integrated tool-agent identifier |
| `v` | `agent.getDocumentVersion()` | Persistence document version |
| `agentVersion` | `agent.getVersion()` | Tool-agent version value |
| `release` | `agent.isReleaseVersion()` | Whether the version is marked as a release |
| `publish` | `formatPublishState(agent.getPublishState())` | Normalized publication state |

The phase is included in the message name as `save-before` or `save-after`, allowing operators to compare the state observed around a save operation.

## Publication State Formatting

`formatPublishState` converts the nullable `PublishState` value into a short operational status:

| Input condition | Formatted value |
| --- | --- |
| `PublishState` is `null` | `none` |
| `PublishState.isPublished()` is `true` | `published` |
| Not published and attempts equal `0` | `pending` |
| Not published and attempts greater than `0` | `pending(attempts=N)` |

The method checks the published flag before reading the attempt count. Consequently, a published state is always reported as `published`, even if its attempt count is nonzero. A missing publication state is represented explicitly as `none` rather than as a blank value.

## Save Event Flow

The following flow describes the behavior for a normal save operation. The logger receives the event source supplied by Spring Data and emits one log entry per callback.

```mermaid
flowchart TD
    Start["IntegratedToolAgent save requested"] --> DispatchBefore["Spring Data dispatches before-save event"]
    DispatchBefore --> ReadBefore["Read event source"]
    ReadBefore --> FormatBefore["Format identity, versions, release flag, and publication state"]
    FormatBefore --> EmitBefore["Emit INFO save-before entry"]
    EmitBefore --> Persist["MongoDB save proceeds"]
    Persist --> DispatchAfter["Spring Data dispatches after-save event"]
    DispatchAfter --> ReadAfter["Read event source"]
    ReadAfter --> FormatAfter["Format identity, versions, release flag, and publication state"]
    FormatAfter --> EmitAfter["Emit INFO save-after entry"]
```

The implementation does not explicitly catch exceptions. Any exception raised while reading the event source or formatting values is therefore governed by the surrounding Spring Data event-processing behavior and application logging configuration.

## Log Message Contract

The logger emits an `INFO` message with this template:

```text
save-{phase} id={id} v={documentVersion} agentVersion={version} release={releaseVersion} publish={publishState}
```

The phase is either `before` or `after`. A representative entry, using illustrative values, has this shape:

```text
save-before id=agent-42 v=7 agentVersion=2.4.1 release=true publish=published
save-after id=agent-42 v=7 agentVersion=2.4.1 release=true publish=published
```

The examples describe the message shape only. The logger does not guarantee that the two entries have identical values: a save operation or persistence lifecycle may expose different document state at the two phases.

## Operational Uses

The entries support operational questions such as:

- Which integrated tool agent was being saved?
- Which document version and agent version were visible at each lifecycle phase?
- Was the saved version a release version?
- Was publication absent, pending, retried, or complete?
- Did a save produce both a before-save and an after-save observation?

Because the output is application logging rather than a dedicated audit store, retention, indexing, access control, export, and alerting depend on the deployment's logging pipeline. The source component defines no log appender, retention policy, dashboard, or alert rule.

## Failure And Edge Cases

### Missing Publication State

A null `PublishState` is handled safely and produces `publish=none`. This prevents null publication metadata from causing a formatting failure.

### Pending Publication

A pending state with no attempts produces `publish=pending`. Once attempts are greater than zero, the count is included as `publish=pending(attempts=N)`.

### Published State

A published state produces `publish=published` without exposing the attempt count.

### Missing Or Optional Identity Values

The logger passes the values returned by the agent directly to the logging framework. The implementation does not add fallback values or validate the identifier, document version, or agent version. Any null representation for those fields is therefore determined by the logging framework's argument formatting.

### Duplicate Or Repeated Events

The component does not deduplicate events or correlate before and after entries with a generated operation identifier. Correlation is expected to use the agent identifier and the surrounding log context, if the deployment supplies one.

## Integration Requirements

For the module to be active at runtime:

1. The `openframe-data-mongo-sync` library must be on the application classpath.
2. Spring component scanning must discover `com.openframe.data.audit.IntegratedToolAgentChangeLogger`.
3. Spring Data MongoDB event publication must be enabled for the persistence configuration.
4. The application's logging configuration must retain `INFO` entries from the logger's package or logger name.

These requirements describe framework integration implied by the implementation. The component itself does not define application-specific MongoDB connection settings or logging configuration.

## Testing Considerations

Tests for this module should verify behavior at the observable logging boundary:

- A before-save event produces a `save-before` message.
- An after-save event produces a `save-after` message.
- The identifier, document version, agent version, and release flag are included.
- A null publication state formats as `none`.
- An unpublished state with zero attempts formats as `pending`.
- An unpublished state with attempts formats as `pending(attempts=N)`.
- A published state formats as `published`.
- The listener does not mutate the `IntegratedToolAgent` source or the persistence event.

Tests should avoid treating the illustrative log values in this document as fixed runtime data. The contract is the message structure and state mapping, not particular identifiers or versions.

## Scope And Limitations

Audit Logging is a lifecycle logging adapter for integrated tool-agent saves. It is not a general-purpose audit subsystem. In particular, the implementation does not provide:

- An `AuditEvent` persistence model or audit repository integration.
- User, tenant, request, or actor attribution.
- A durable audit history independent of application log retention.
- Change diffs between the pre-save and post-save states.
- A correlation identifier linking the two lifecycle messages.
- Redaction or encryption of logged values.
- A public API or administrative query surface.

Systems requiring those capabilities must provide them in the surrounding application or a separate audit design rather than assuming they are supplied by this listener.

## Source Reference

The implementation documented here is maintained in the OpenFrame OSS Library:

- [IntegratedToolAgentChangeLogger.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/audit/IntegratedToolAgentChangeLogger.java)
