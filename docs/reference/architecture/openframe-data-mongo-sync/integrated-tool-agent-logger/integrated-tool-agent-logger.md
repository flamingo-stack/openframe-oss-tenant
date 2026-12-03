# Integrated Tool Agent Logger

The Integrated Tool Agent Logger records the persistence lifecycle of integrated tool-agent documents. It is a Spring-managed MongoDB event listener from the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact. For each `IntegratedToolAgent` save, it emits structured, human-readable log information immediately before and immediately after persistence.

The module is intentionally narrow: it observes save events and reports the agent identifier, document version, agent version, release status, and publication state. It does not alter the document, block persistence, publish messages, or write an audit record to a separate store.

## Source And Ownership

The implementation is supplied by the OpenFrame OSS Library and consumed by OpenFrame OSS Tenant through the `com.openframe.oss:openframe-data-mongo-sync` dependency. The dependency is pinned to version `7.0.11` in the tenant ecosystem.

Implementation source: [IntegratedToolAgentChangeLogger.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/audit/IntegratedToolAgentChangeLogger.java)

## Purpose And Scope

The Integrated Tool Agent Logger provides a low-overhead diagnostic view of integrated tool-agent saves. Its responsibilities are:

- Subscribe to MongoDB `BeforeSaveEvent` and `AfterSaveEvent` events for `IntegratedToolAgent` documents.
- Capture the document's identity and version metadata at each lifecycle phase.
- Normalize publication state into stable log values.
- Emit one informational log message for the pre-save phase and one for the post-save phase.

The logger does not provide change history, calculate a field-level diff, or determine whether a save was caused by a user action, an API request, a scheduled process, or another application workflow.

## Architectural Position

The class sits at the persistence boundary. The domain object enters the MongoDB event lifecycle, the listener reads selected fields, and the application logging framework receives the resulting message.

```mermaid
flowchart LR
    Domain["Integrated Tool Agent"] --> MongoLifecycle["MongoDB Save Lifecycle"]
    MongoLifecycle --> Before["Before Save Event"]
    MongoLifecycle --> After["After Save Event"]
    Before --> Logger["Integrated Tool Agent Logger"]
    After --> Logger
    Logger --> LogFacade["SLF4J Logging Facade"]
    LogFacade --> LogOutput["Application Log Output"]
```

The logger is part of the library-backed data layer rather than an OpenFrame OSS Tenant service endpoint. The tenant receives the behavior when the MongoDB synchronization module is included and its Spring component is discovered.

## Component Structure

`IntegratedToolAgentChangeLogger` extends Spring Data MongoDB's `AbstractMongoEventListener<IntegratedToolAgent>`. The generic type limits the listener to integrated tool-agent entities, while the `@Component` annotation allows Spring component scanning to register it.

```mermaid
classDiagram
    class AbstractMongoEventListener~IntegratedToolAgent~ {
        onBeforeSave(BeforeSaveEvent)
        onAfterSave(AfterSaveEvent)
    }
    class IntegratedToolAgentChangeLogger {
        onBeforeSave(BeforeSaveEvent)
        onAfterSave(AfterSaveEvent)
        log(String, IntegratedToolAgent)
        formatPublishState(PublishState)
    }
    class IntegratedToolAgent {
        getId()
        getDocumentVersion()
        getVersion()
        isReleaseVersion()
        getPublishState()
    }
    class PublishState {
        isPublished()
        getAttempts()
    }
    AbstractMongoEventListener~IntegratedToolAgent~ <|-- IntegratedToolAgentChangeLogger
    IntegratedToolAgentChangeLogger --> IntegratedToolAgent
    IntegratedToolAgent --> PublishState
```

### Main Component

**IntegratedToolAgentChangeLogger**

- **Framework role:** Spring component and MongoDB event listener.
- **Observed type:** `IntegratedToolAgent`.
- **Lifecycle hooks:** `onBeforeSave` and `onAfterSave`.
- **Logging level:** `INFO` through the Lombok-generated SLF4J logger.
- **Mutation behavior:** None. The source entity is read but not changed.
- **Failure behavior:** The implementation contains no explicit error handling or retry logic. It only performs field reads and message formatting.

## Save Lifecycle Flow

A save produces two independent listener callbacks. Each callback delegates to the same private logging method with a different phase label.

```mermaid
sequenceDiagram
    participant Repository as Mongo Repository
    participant Events as Spring Data Events
    participant Listener as Integrated Tool Agent Logger
    participant Logs as Application Logs
    Repository->>Events: Begin save of Integrated Tool Agent
    Events->>Listener: BeforeSaveEvent
    Listener->>Listener: Read metadata and format publish state
    Listener->>Logs: INFO save-before
    Events->>Repository: Continue persistence
    Repository-->>Events: Save completed
    Events->>Listener: AfterSaveEvent
    Listener->>Listener: Read metadata and format publish state
    Listener->>Logs: INFO save-after
```

The two messages make it possible to compare metadata observed before persistence with metadata observed after persistence. The implementation itself does not correlate the messages with a request identifier or persistence operation identifier; consumers that need correlation must rely on surrounding logging context.

## Event Handling

### Before Save

`onBeforeSave` obtains the event source as an `IntegratedToolAgent` and invokes the internal logger with the phase value `before`. This records the state visible to the listener before MongoDB save processing completes.

### After Save

`onAfterSave` obtains the event source and invokes the same internal logger with the phase value `after`. This records the state visible after the save event has been emitted.

Both callbacks use the same extraction and formatting path. This keeps the message schema consistent across lifecycle phases and avoids separate formatting rules for pre-save and post-save output.

## Logged Metadata

The private `log` method reads the following values from the source document:

| Field | Source operation | Meaning in the log |
|---|---|---|
| `id` | `getId()` | Integrated tool-agent document identifier |
| `documentVersion` | `getDocumentVersion()` | Persistence or document version value |
| `version` | `getVersion()` | Integrated tool-agent version value |
| `release` | `isReleaseVersion()` | Whether the agent version is marked as a release |
| `publish` | `getPublishState()` and `formatPublishState(...)` | Normalized publication state |

The emitted message follows this format:

```text
save-{phase} id={id} v={documentVersion} agentVersion={version} release={releaseVersion} publish={publishState}
```

For example, the phase-specific prefix is `save-before` before persistence and `save-after` after persistence. The logger passes values as SLF4J arguments rather than constructing the entire message through string concatenation.

## Publication State Normalization

The `formatPublishState` method converts the nullable `PublishState` value into a compact status string.

```mermaid
flowchart TD
    Start["Publish State"] --> Exists{{"State Present?"}}
    Exists -->|"No"| None["none"]
    Exists -->|"Yes"| Published{{"Published?"}}
    Published -->|"Yes"| PublishedValue["published"]
    Published -->|"No"| Attempts{{"Attempts Equal Zero?"}}
    Attempts -->|"Yes"| Pending["pending"]
    Attempts -->|"No"| PendingAttempts["pending(attempts=N)"]
```

The mapping is:

| Condition | Formatted value |
|---|---|
| `PublishState` is `null` | `none` |
| `PublishState.isPublished()` is `true` | `published` |
| Not published and attempts equal `0` | `pending` |
| Not published and attempts greater than `0` | `pending(attempts=N)` |

The formatter deliberately reports a pending state rather than exposing the complete publication-state object. This keeps the log field stable while retaining the retry-attempt count when it is meaningful.

## Data Flow And Side Effects

```mermaid
flowchart TD
    Event["MongoDB Save Event"] --> Source["Event Source"]
    Source --> Identity["Read Identity And Versions"]
    Source --> Release["Read Release Flag"]
    Source --> Publication["Read Publication State"]
    Publication --> Normalize["Normalize Publication State"]
    Identity --> Message["Build Structured Log Arguments"]
    Release --> Message
    Normalize --> Message
    Message --> Info["Emit INFO Log"]
    Info --> NoMutation["No Entity Mutation"]
    Info --> NoPublish["No External Publication"]
```

The observable side effect is an application log entry. In particular, the listener does not:

- Change fields on `IntegratedToolAgent`.
- Replace or modify the MongoDB event source.
- Start a publication attempt.
- Send a message through NATS, Kafka, or another transport.
- Persist a separate audit document.
- Throw a domain-level validation error based on publication state.

## Runtime Integration

At runtime, the behavior depends on the normal Spring and Spring Data MongoDB application context:

1. Component scanning discovers `IntegratedToolAgentChangeLogger` because it is annotated with `@Component`.
2. Spring Data MongoDB dispatches save events to listeners registered for `IntegratedToolAgent`.
3. The listener handles the pre-save and post-save callbacks.
4. Lombok's `@Slf4j` supplies the SLF4J logger used for the informational messages.
5. The configured application logging backend determines where the messages are routed and retained.

No public HTTP route, command-line option, or dedicated configuration property is defined by this component.

## Operational Interpretation

The log entries are useful for tracing version and publication transitions:

- A `save-before` entry shows what the listener observed before save processing completed.
- A `save-after` entry shows what the listener observed after the save event.
- `publish=none` indicates that no publication-state object was present on the source entity.
- `publish=pending` indicates an unpublished state with no recorded attempts.
- `publish=pending(attempts=N)` indicates an unpublished state after one or more attempts.
- `publish=published` indicates that the publication state reports success.

The logger should be interpreted as an observation mechanism, not as proof that an external publication occurred. The `published` value comes from the entity's `PublishState`; the logger does not independently verify downstream delivery.

## Design Characteristics

### Shared Formatting Path

Both event callbacks call one private method. This ensures that field names and publication-state formatting remain identical for the two phases.

### Null-Safe Publication Reporting

A missing publication state is represented explicitly as `none` instead of causing a null dereference. Other document fields are read directly from the domain object and are expected to be handled according to the domain model's normal contracts.

### Low Coupling

The component depends on the MongoDB event abstraction, the integrated tool-agent document, and the publication-state value object. It does not depend on controllers, services, message publishers, or repositories beyond the event mechanism that invokes it.

### Non-Blocking Intent

The implementation performs synchronous field reads and a single log call in each callback. It contains no network call, persistence call, scheduling operation, or retry loop of its own.

## Testing Considerations

Tests for this module should focus on observable logging behavior and event dispatch integration:

1. Invoke `onBeforeSave` with an integrated tool-agent source and verify a `save-before` message.
2. Invoke `onAfterSave` with the same type of source and verify a `save-after` message.
3. Verify that identifiers, document versions, agent versions, and release flags are represented in the expected argument positions.
4. Cover all publication-state mappings: `null`, published, pending with zero attempts, and pending with recorded attempts.
5. Verify that handling an event does not mutate the source document.
6. In an application-context test, verify that the component is discovered and receives the relevant MongoDB events.

Because the implementation uses a generated SLF4J logger, tests should capture log output through the project's logging-test facilities or verify the listener through an appropriately configured application context rather than relying on a private method directly.

## Extension Guidance

Changes to this component should preserve the distinction between lifecycle observation and business processing. If additional metadata is required, add it to the shared logging path so that `save-before` and `save-after` remain symmetric. If publication retries, audit persistence, notifications, or message delivery are needed, those responsibilities should be implemented in the corresponding domain service or event-processing component rather than hidden inside this observer.

When changing the log message, consider downstream log queries and dashboards. The existing keys `id`, `v`, `agentVersion`, `release`, and `publish` form the stable operational vocabulary exposed by this module.

## Summary

The Integrated Tool Agent Logger is a focused persistence-observation component. It listens to MongoDB save events for integrated tool-agent documents, emits pre-save and post-save informational messages, and normalizes publication state into a small set of operational values. Its implementation is supplied by the OpenFrame OSS Library's MongoDB synchronization module and runs as part of the Spring application context without introducing an endpoint, message flow, or additional persistence side effect.
