# Audit Logging

The Audit Logging module provides MongoDB lifecycle logging for `IntegratedToolAgent` documents. It is implemented by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and is activated as a Spring component when the MongoDB synchronization module is present.

Its responsibility is deliberately narrow: observe the persistence lifecycle of an integrated tool-agent configuration and emit structured application logs immediately before and after MongoDB saves. The module does not create audit records, modify the document, publish events, or replace the audit repository.

## Module Context

Audit Logging belongs to the `openframe-data-mongo-sync` data layer. The repository consumes this library at version `7.0.11` through the `com.openframe.oss:openframe-data-mongo-sync` dependency. The implementation source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/audit/IntegratedToolAgentChangeLogger.java).

The listener observes the `IntegratedToolAgent` MongoDB document, which is stored in the `integrated_tool_agents` collection. Configuration is typically loaded during management-service startup, merged into the stored document, and saved through the integrated tool-agent service. Those saves are the events observed by this module.

```mermaid
flowchart LR
    Config["Agent Configuration"] --> Initializer["Integrated Tool-Agent Initializer"]
    Initializer --> Service["Integrated Tool-Agent Service"]
    Service --> Repository["Mongo Repository"]
    Repository --> Mongo["MongoDB integrated_tool_agents"]
    Repository -.-> Listener["Integrated Tool-Agent Change Logger"]
    Listener --> Logs["Application Logs"]
```

## Responsibilities

The module has four concrete responsibilities:

- Register a Spring-managed Mongo event listener for `IntegratedToolAgent`.
- Observe `BeforeSaveEvent` and log the state that is about to be persisted.
- Observe `AfterSaveEvent` and log the state after the save callback completes.
- Normalize publication status into a compact, searchable value.

It does not:

- Persist a separate audit-event document.
- Record field-level diffs between the old and new versions.
- Change publication state or retry counters.
- Prevent a save from completing.
- Emit a message to Kafka, NATS, or another external transport.

## Component Structure

### Integrated Tool-Agent Change Logger

`IntegratedToolAgentChangeLogger` extends Spring Data MongoDB's `AbstractMongoEventListener<IntegratedToolAgent>`. The `@Component` annotation makes it discoverable by Spring, while `@Slf4j` supplies the logger.

The listener exposes two lifecycle hooks:

- `onBeforeSave(BeforeSaveEvent<IntegratedToolAgent>)` logs with the phase `before`.
- `onAfterSave(AfterSaveEvent<IntegratedToolAgent>)` logs with the phase `after`.

Both hooks delegate to the same private logging method. Centralizing formatting keeps the before-save and after-save records consistent and makes them directly comparable in log search tools.

```mermaid
classDiagram
    class AbstractMongoEventListener~IntegratedToolAgent~
    class IntegratedToolAgentChangeLogger {
        +onBeforeSave(event)
        +onAfterSave(event)
        -log(phase, agent)
        -formatPublishState(publishState)
    }
    class IntegratedToolAgent {
        +id: String
        +documentVersion: Long
        +version: String
        +releaseVersion: boolean
        +publishState: PublishState
    }
    class PublishState {
        +published: boolean
        +attempts: int
    }
    AbstractMongoEventListener~IntegratedToolAgent~ <|-- IntegratedToolAgentChangeLogger
    IntegratedToolAgentChangeLogger --> IntegratedToolAgent
    IntegratedToolAgent --> PublishState
```

## Logged Fields

Each lifecycle message uses the following pattern:

```text
save-{phase} id={id} v={documentVersion} agentVersion={version} release={releaseVersion} publish={publishState}
```

The fields are:

| Field | Source | Meaning |
| --- | --- | --- |
| `phase` | Listener hook | `before` or `after`, identifying the save lifecycle phase. |
| `id` | `IntegratedToolAgent.id` | MongoDB document identifier. |
| `v` | `IntegratedToolAgent.documentVersion` | Optimistic-lock document version managed by Spring Data. |
| `agentVersion` | `IntegratedToolAgent.version` | Version of the integrated agent configuration. |
| `release` | `IntegratedToolAgent.releaseVersion` | Whether the record represents a release agent. |
| `publish` | `IntegratedToolAgent.publishState` | Normalized publication state. |

The logger intentionally records identifying and state metadata rather than command arguments, download URLs, assets, credentials, or the complete document. This keeps the lifecycle signal compact and avoids duplicating the full configuration in application logs.

## Publication-State Formatting

`formatPublishState` converts the nullable `PublishState` value to one of four representations:

| Document state | Log value |
| --- | --- |
| `publishState == null` | `none` |
| `published == true` | `published` |
| `published == false` and `attempts == 0` | `pending` |
| `published == false` and `attempts > 0` | `pending(attempts=N)` |

This is a presentation-only transformation. The listener does not increment attempts or otherwise mutate `PublishState`.

```mermaid
flowchart TD
    Start["Publish State"] --> Exists{{"State present?"}}
    Exists -->|"No"| None["none"]
    Exists -->|"Yes"| Published{{"Published?"}}
    Published -->|"Yes"| PublishedText["published"]
    Published -->|"No"| Attempts{{"Attempts equal zero?"}}
    Attempts -->|"Yes"| Pending["pending"]
    Attempts -->|"No"| PendingAttempts["pending(attempts=N)"]
```

## Save Lifecycle

The normal flow begins when a service saves an `IntegratedToolAgent`. Spring Data MongoDB dispatches a before-save event, performs the persistence operation and associated callbacks, then dispatches an after-save event.

```mermaid
sequenceDiagram
    participant Caller as Configuration Service
    participant Repo as Mongo Repository
    participant Listener as Change Logger
    participant DB as MongoDB
    Caller->>Repo: save(agent)
    Repo->>Listener: BeforeSaveEvent
    Listener->>Listener: Format metadata
    Listener-->>Repo: Log save-before
    Repo->>DB: Persist integrated tool-agent document
    DB-->>Repo: Save result
    Repo->>Listener: AfterSaveEvent
    Listener->>Listener: Format metadata
    Listener-->>Repo: Log save-after
    Repo-->>Caller: Saved agent
```

The `before` message indicates that the repository save operation has reached the pre-save lifecycle. The `after` message indicates that the save operation has completed its database interaction and post-save event dispatch. These records are useful for correlating a requested save with its completion, but they should not be interpreted as a durable audit trail unless logs are retained and protected as such.

## Interaction With Configuration Updates

The listener is passive, but its records reflect state transitions performed elsewhere in the library. The integrated tool-agent service can:

- Create a document from an `IntegratedToolAgentConfiguration`.
- Merge configuration fields into an existing document.
- Reset publication state to pending when a non-release agent's version or assets change.
- Update a release agent's version and reset publication state to pending.
- Mark an agent published or non-published.

The management initializer loads configuration resources, applies deployment-provided version and operating-system overrides, and delegates persistence to that service. Consequently, startup initialization can produce the same before-save and after-save log records as runtime configuration changes.

```mermaid
flowchart TD
    Startup["Management Startup"] --> Load["Load Agent Configuration"]
    Load --> Overrides["Apply Version and Platform Overrides"]
    Overrides --> Update["Update Integrated Tool-Agent"]
    Update --> Change{{"Version or Assets Changed?"}}
    Change -->|"Yes"| Reset["Set Publish State to pending"]
    Change -->|"No"| Save["Save Document"]
    Reset --> Save
    Save --> Before["Log save-before"]
    Before --> Mongo["Write MongoDB Document"]
    Mongo --> After["Log save-after"]
```

## Data Model Boundary

The listener reads only five properties from `IntegratedToolAgent`:

- `id`, the MongoDB identifier.
- `documentVersion`, the optimistic-lock version.
- `version`, the agent version.
- `releaseVersion`, the release-versus-configured-agent flag.
- `publishState`, the publication status and attempt count.

The document itself also contains tenant identity, a human-readable key, tool identity, session type, download configurations, assets, command arguments, and operational status. Those fields remain outside this logging module's output. Tenant isolation and document persistence are provided by the surrounding MongoDB data layer rather than by the listener.

## Operational Guidance

### Log Correlation

Search for `save-before` and `save-after` together with the document `id` or `agentVersion`. A normal successful save should produce both phases. The version field `v` helps identify optimistic-lock progression when multiple updates occur close together.

### Publication Diagnostics

The `publish` value provides a compact diagnostic signal:

- `none` indicates that no publication state is attached to the document.
- `pending` indicates that publication is pending without recorded attempts.
- `pending(attempts=N)` indicates repeated non-publication attempts.
- `published` indicates that the document is marked published.

The listener cannot distinguish why a publication attempt failed. Investigate the publishing workflow and its own logs when the attempt count increases.

### Failure Interpretation

The listener contains no exception handling around logging and does not veto persistence explicitly. If the surrounding logging infrastructure reports an error, the behavior should be evaluated according to the configured logging backend and Spring Data event processing. The module itself has no retry, buffering, or durable event-store mechanism.

## Testing Considerations

Tests for this module should verify behavior at the formatting boundary and event boundary:

1. A before-save event produces a `save-before` message.
2. An after-save event produces a `save-after` message.
3. Null publication state is rendered as `none`.
4. A published state is rendered as `published`.
5. An unpublished state with zero attempts is rendered as `pending`.
6. An unpublished state with attempts is rendered as `pending(attempts=N)`.
7. The listener does not mutate the agent or its publication state.

Because the current implementation writes through SLF4J, tests can use a controlled logging appender or an equivalent logger capture mechanism. A full MongoDB integration test is useful for validating event registration, but the formatting rules can be tested without a database.

## Extension Points and Constraints

When extending the module, preserve the following constraints:

- Keep lifecycle phase names stable so existing log queries continue to work.
- Avoid logging secrets, command arguments, or complete configuration payloads.
- Treat publication formatting as a read-only representation.
- Keep before-save and after-save fields aligned for reliable comparison.
- Add fields only when their operational value outweighs their logging and privacy cost.
- If durable compliance auditing is required, introduce a separate audit persistence or event-publishing design rather than treating application logs as the audit store.

## Source Reference

The implementation documented here is the library source file [IntegratedToolAgentChangeLogger.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/audit/IntegratedToolAgentChangeLogger.java). The module is consumed by OpenFrame OSS Tenant through the pinned `openframe-data-mongo-sync` library artifact.
