# Result Listeners

The Result Listeners module consumes remote-management execution results from NATS and hands them to the shared RMM result-processing service. It is implemented in the `openframe-client-core` library and runs as part of the OpenFrame client service in this repository.

The module provides one reusable subscription workflow and four concrete result listeners:

- Command execution results
- Script execution results
- Bootstrap script execution results
- Software execution results, when software management is enabled

The implementation is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-client-core` version `7.0.11`.

## Purpose And Scope

Result Listeners translate incoming NATS messages into typed RMM result messages and associate each result with the machine that produced it. They do not execute commands, persist results directly, or expose HTTP endpoints. Instead, they form the inbound messaging boundary for completed RMM work.

For every accepted message, the module:

1. Receives a message from a type-specific NATS subject.
2. Extracts the machine identifier from the subject.
3. Parses the payload into the expected result-message type.
4. Logs non-sensitive execution metadata.
5. Delegates the typed result to `RmmResultService`.

Malformed messages and processing failures are logged with metadata only. Raw command, script, and software output is deliberately excluded from error logs.

## Position In The Client Architecture

Result Listeners sit between the NATS transport and the RMM result-processing service. The surrounding client components are responsible for producing execution requests and for the downstream handling of the result after delegation.

```mermaid
flowchart LR
    Producer["RMM Execution Producer"] -->|"NATS result subject"| Transport["NATS Connection"]
    Transport --> Listeners["Result Listeners"]
    Listeners --> Parser["RMM Result Parser"]
    Listeners --> MachineId["Machine ID Extractor"]
    Listeners --> Service["RMM Result Service"]
    Service --> Processing["Result Processing And Persistence"]
```

The listener classes come from the OpenFrame OSS Library source tree:

- [AbstractRmmResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/AbstractRmmResultListener.java)
- [CommandResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/CommandResultListener.java)
- [ScriptBootstrapResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptBootstrapResultListener.java)
- [ScriptResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptResultListener.java)
- [SoftwareResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/SoftwareResultListener.java)

## Component Model

### Abstract RMM Result Listener

`AbstractRmmResultListener<T>` contains the common subscription and dispatch algorithm. Its generic type is constrained to `RmmResultMessage`, allowing each concrete listener to select the appropriate message representation while sharing the same handling path.

The abstract class receives four collaborators through its protected constructor:

| Collaborator | Responsibility |
| --- | --- |
| `Connection` | Creates the NATS dispatcher used for the subscription. |
| `RmmResultParser` | Converts message bytes into the listener's declared result type. |
| `RmmResultService` | Processes the machine-associated result. |
| `NatsTopicMachineIdExtractor` | Extracts the machine identifier from the NATS subject. |

Each subclass supplies three values:

- `subject()`: the NATS subject pattern.
- `messageType()`: the payload type passed to the parser.
- `label()`: the human-readable operation name used in logs and lifecycle errors.

### Concrete Listeners

| Listener | Result Type | Subject Pattern | Label | Activation |
| --- | --- | --- | --- | --- |
| `CommandResultListener` | `CommandResultMessage` | `machine.*.command-execution.result` | `command` | Spring component, always registered when component scanning is active. |
| `ScriptResultListener` | `ScriptResultMessage` | `machine.*.script-execution.result` | `script` | Spring component, always registered when component scanning is active. |
| `ScriptBootstrapResultListener` | `ScriptResultMessage` | `machine.*.script-bootstrap-execution.result` | `bootstrap script` | Spring component, always registered when component scanning is active. |
| `SoftwareResultListener` | `ScriptResultMessage` | `machine.*.software-execution.result` | `software` | Registered only when `openframe.rmm.software.enabled` is `true`. |

The wildcard in each subject represents the machine-specific portion of the topic. The exact extraction rules are encapsulated by `NatsTopicMachineIdExtractor`, so callers do not need to duplicate topic parsing logic.

## Subscription Lifecycle

Subscriptions begin after Spring publishes `ApplicationReadyEvent`. This ensures that the application has completed startup before each listener creates a dispatcher and begins receiving results.

On startup, the common listener performs the following operations:

1. Create a dispatcher from the injected NATS connection.
2. Subscribe the dispatcher to the subclass-provided subject.
3. Register the common message handler.
4. Log the subscription label and subject.

If dispatcher creation or subscription fails, the listener logs the failure and throws a runtime exception. This makes a failed result subscription visible as an application startup failure rather than silently leaving the client without result handling.

```mermaid
stateDiagram-v2
    [*] --> WaitingForApplicationReady
    WaitingForApplicationReady --> DispatcherCreated: Application ready
    DispatcherCreated --> Subscribed: Subscribe succeeds
    DispatcherCreated --> StartupFailed: Create or subscribe fails
    Subscribed --> ReceivingResults
    ReceivingResults --> ReceivingResults: Message arrives
    ReceivingResults --> Draining: Application shutdown
    Draining --> [*]: Drain completes or fails with logged error
    StartupFailed --> [*]
```

## Message Processing Flow

The message callback reads the subject and payload from the NATS message, then processes them inside one exception boundary. This prevents an invalid message from escaping the callback and disrupting the listener's message-processing path.

```mermaid
sequenceDiagram
    participant Nats as NATS
    participant Listener as Result Listener
    participant Extractor as Machine ID Extractor
    participant Parser as RMM Result Parser
    participant Service as RMM Result Service

    Nats->>Listener: Deliver result message
    Listener->>Extractor: Extract machine ID from subject
    Extractor-->>Listener: Machine ID
    Listener->>Parser: Parse payload as declared message type
    Parser-->>Listener: Typed result message
    Listener->>Service: Process machine ID and typed result
    Service-->>Listener: Processing completes
    Listener-->>Nats: Continue receiving messages
```

For successful processing, the listener logs the operation label, machine identifier, execution identifier, exit code, and timeout state. These fields provide operational visibility without recording the result payload.

For failures, the listener logs:

- The operation label.
- The source subject.
- The payload size in bytes.
- The exception.

The raw payload is not logged because it may contain sensitive command output, script output, or software-operation details.

## Shutdown And Draining

The common listener owns the NATS dispatcher lifecycle. During bean destruction, its `@PreDestroy` method drains the dispatcher with a five-second timeout. Draining allows already-dispatched work to finish while preventing new work from continuing indefinitely during shutdown.

If no dispatcher was created, cleanup does nothing. If draining fails, the listener logs the error and does not rethrow it from cleanup.

```mermaid
flowchart TD
    Shutdown["Application Shutdown"] --> Exists{{"Dispatcher Exists?"}}
    Exists -->|"No"| Complete["Cleanup Complete"]
    Exists -->|"Yes"| Drain["Drain Dispatcher For Five Seconds"]
    Drain --> Success["Log Successful Drain"]
    Drain --> Failure["Log Drain Error"]
    Success --> Complete
    Failure --> Complete
```

## Configuration And Activation

Three listeners are unconditional Spring components: command, script, and bootstrap script results. The software listener is conditional:

```yaml
openframe:
  rmm:
    software:
      enabled: true
```

The property must be set to `true` for `SoftwareResultListener` to be instantiated and subscribe to `machine.*.software-execution.result`. The listener itself does not define a default value in the provided source; effective configuration is therefore supplied by the application environment.

The module also depends on a working NATS connection and on beans for the parser, machine-ID extractor, and RMM result service. Those collaborators are constructor-injected, which makes missing infrastructure dependencies visible during Spring bean creation.

## Error Handling And Reliability

The module uses two distinct failure policies:

### Startup Failures

Subscription setup failures are fatal to the listener startup path. The exception is wrapped in a runtime exception after being logged. This avoids an apparently healthy client that cannot consume execution results.

### Per-Message Failures

Parsing, machine-ID extraction, and downstream processing failures are caught within the message callback. The listener records diagnostic metadata and continues to accept later messages. This isolates malformed or otherwise problematic messages from the subscription lifecycle.

The provided implementation does not show an explicit retry queue, dead-letter subject, acknowledgement protocol, or persistence operation. Retry and result-storage behavior therefore belongs to `RmmResultService` or the surrounding messaging configuration, not to this module's listener classes.

## Operational Considerations

### Observability

Subscription logs identify the result category and subject. Processing logs include execution metadata such as execution identifier, exit code, and timeout status. Failure logs include payload size rather than payload content.

### Security

The logging policy is an important security boundary. Command and script results can contain sensitive output, credentials, or system information. The listener intentionally logs metadata only when processing fails and does not serialize the raw byte array into logs.

### Topic Compatibility

The producer and listener must agree on the subject patterns and payload formats. Changes to a producer's subject naming or result schema require corresponding updates to the concrete listener's subject pattern, message type, or parser behavior.

### Software Feature Flag

Software result consumption is independently switchable through `openframe.rmm.software.enabled`. Disabling this property prevents the software listener from subscribing while leaving command, script, and bootstrap-script result handling active.

## Extension Guidance

A new RMM result category should generally be implemented as a subclass of `AbstractRmmResultListener` rather than by duplicating the subscription algorithm. The subclass should:

1. Be registered as a Spring component when appropriate.
2. Use the result message type expected by `RmmResultParser`.
3. Return the exact NATS subject pattern for the category.
4. Return a stable label for logs and lifecycle messages.
5. Add a conditional property when the category is feature-gated.

The shared base class should remain responsible for dispatcher creation, parsing, machine-ID extraction, delegation, error isolation, and draining. Keeping those concerns centralized preserves consistent behavior across result categories.

## Dependency Summary

```mermaid
flowchart TD
    Base["Abstract RMM Result Listener"] --> Nats["NATS Connection And Dispatcher"]
    Base --> Parser["RMM Result Parser"]
    Base --> Extractor["NATS Topic Machine ID Extractor"]
    Base --> ResultService["RMM Result Service"]
    Command["Command Result Listener"] --> Base
    Script["Script Result Listener"] --> Base
    Bootstrap["Script Bootstrap Result Listener"] --> Base
    Software["Software Result Listener"] --> Base
    Software --> Flag["openframe.rmm.software.enabled"]
```

The implementation is assembled from the OpenFrame OSS Library's `openframe-client-core` module and is run by this repository's `openframe-client` service. The listener package itself is transport-facing; the result parser, machine-ID extraction, and business processing remain separate collaborators so they can evolve independently.
