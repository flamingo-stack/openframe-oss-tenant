# Result Listeners

## Overview

The Result Listeners module consumes remote-management (RMM) execution results from NATS and forwards them to the shared RMM result-processing service. It is implemented in the `openframe-client-core` artifact of the OpenFrame OSS Library and runs inside this repository's OpenFrame client service.

The module provides one reusable listener pipeline for several result categories:

- Command execution results
- Regular script execution results
- Bootstrap script execution results
- Software execution results, when software management is enabled

Each listener subscribes to a dedicated wildcard subject, extracts the target machine identifier from the subject, deserializes the payload into the appropriate result model, and delegates processing to `RmmResultService`.

## Module Context

The Result Listeners module belongs to the `openframe-client-java-core` RMM listener area in the module tree, while its implementation is supplied by the `openframe-client-core` library artifact.

| Item | Value |
| --- | --- |
| Runtime service | OpenFrame client |
| Source artifact | `com.openframe.oss:openframe-client-core` |
| Library version consumed by this repository | `7.0.11` |
| Java package | `com.openframe.client.listener.rmm` |
| Messaging transport | NATS |
| Processing delegate | `RmmResultService` |
| Payload parser | `RmmResultParser` |

The library source is maintained in the [OpenFrame OSS Library Result Listener sources](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm).

## Responsibilities

The module is responsible for:

1. Creating NATS dispatchers after the Spring application is ready.
2. Subscribing to the result subject for each enabled result category.
3. Extracting a machine identifier from the incoming NATS subject.
4. Parsing the binary message payload into a typed `RmmResultMessage` implementation.
5. Logging operational metadata such as result type, machine identifier, execution identifier, exit code, and timeout state.
6. Passing the typed result to `RmmResultService` for domain processing.
7. Draining each dispatcher during application shutdown.
8. Recording failures without logging the raw payload, which may contain sensitive command or script output.

The module does not define the result persistence, retry, delivery, or domain-state logic. Those concerns remain behind `RmmResultService` and the surrounding client service layer.

## Architecture Overview

`AbstractRmmResultListener` contains the lifecycle and message-processing algorithm. The concrete listeners only provide the subject, payload type, and human-readable label.

```mermaid
flowchart LR
    Nats["NATS result subjects"] --> Dispatcher["NATS Dispatcher"]
    Dispatcher --> Base["AbstractRmmResultListener"]
    Base --> Extractor["NatsTopicMachineIdExtractor"]
    Base --> Parser["RmmResultParser"]
    Base --> Service["RmmResultService"]
    Service --> Domain["RMM result processing"]
    Config["Spring application lifecycle"] --> Base
```

The listeners are Spring components. Spring injects the NATS connection and the shared collaborators into each concrete listener. The software listener additionally depends on a feature property and is not registered unless software processing is enabled.

## Listener Implementations

| Listener | Subject | Payload type | Label | Activation |
| --- | --- | --- | --- | --- |
| `CommandResultListener` | `machine.*.command-execution.result` | `CommandResultMessage` | `command` | Always registered as a component |
| `ScriptResultListener` | `machine.*.script-execution.result` | `ScriptResultMessage` | `script` | Always registered as a component |
| `ScriptBootstrapResultListener` | `machine.*.script-bootstrap-execution.result` | `ScriptResultMessage` | `bootstrap script` | Always registered as a component |
| `SoftwareResultListener` | `machine.*.software-execution.result` | `ScriptResultMessage` | `software` | Enabled only when `openframe.rmm.software.enabled=true` |

The wildcard segment in each subject identifies the machine. The exact extraction rules are owned by `NatsTopicMachineIdExtractor`; the listener does not parse subject segments directly.

### Command Results

`CommandResultListener` handles results published on `machine.*.command-execution.result`. It parses each payload as a `CommandResultMessage` and routes the result through the common RMM processing service.

Source: [CommandResultListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/CommandResultListener.java)

### Script Results

`ScriptResultListener` handles results published on `machine.*.script-execution.result`. It uses the shared `ScriptResultMessage` model used by script execution reporting.

Source: [ScriptResultListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptResultListener.java)

### Bootstrap Script Results

`ScriptBootstrapResultListener` handles the bootstrap-specific subject `machine.*.script-bootstrap-execution.result`. Although it uses the same `ScriptResultMessage` payload class as regular scripts, its separate subject and label preserve the distinction between bootstrap and ordinary script execution.

Source: [ScriptBootstrapResultListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptBootstrapResultListener.java)

### Software Results

`SoftwareResultListener` handles `machine.*.software-execution.result` and also uses `ScriptResultMessage` as its payload model. The listener is guarded by Spring Boot's `@ConditionalOnProperty`:

```yaml
openframe:
  rmm:
    software:
      enabled: true
```

When the property is absent or has a value other than `true`, Spring does not create this listener, so it does not subscribe to the software result subject.

Source: [SoftwareResultListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/SoftwareResultListener.java)

## Common Processing Pipeline

All four concrete listeners inherit the same behavior from `AbstractRmmResultListener<T>`.

```mermaid
flowchart TD
    Ready["Application ready"] --> Subscribe["Create dispatcher and subscribe"]
    Subscribe --> Message["Receive NATS message"]
    Message --> Subject["Read subject and payload bytes"]
    Subject --> Machine["Extract machine identifier"]
    Machine --> Parse["Parse typed result message"]
    Parse --> Log["Log result metadata"]
    Log --> Process["Call RmmResultService.processResult"]
    Process --> Complete["Message handling complete"]
    Machine --> Failure["Handle processing failure"]
    Parse --> Failure
    Log --> Failure
    Process --> Failure
    Failure --> ErrorLog["Log subject and payload size"]
```

### Subscription Initialization

The base listener observes `ApplicationReadyEvent`. Once the application is ready, it:

1. Creates a dispatcher from the injected NATS `Connection`.
2. Subscribes the dispatcher to the concrete listener's subject.
3. Registers the base class message handler.
4. Logs the subject and listener label.

If dispatcher creation or subscription fails, the listener logs the failure and throws a runtime exception. This makes an inability to establish a required result subscription visible during application startup rather than silently leaving the client without result handling.

### Message Handling

For every message, the base class obtains the subject and raw payload bytes. It then extracts the machine identifier and invokes `RmmResultParser.parse`, passing the listener-specific message class.

After parsing, the listener logs non-payload metadata:

- Listener label
- Machine identifier
- Execution identifier
- Exit code
- Timeout state

The typed result is then passed to `RmmResultService.processResult(machineId, resultMessage)`.

### Failure Handling

The complete message-processing operation is enclosed in one exception boundary. Failures in machine ID extraction, payload parsing, metadata access, or result processing are caught and logged. The error log includes the subject and payload size, but not the raw payload.

This behavior prevents a malformed message or downstream processing exception from escaping the NATS callback and keeps potentially sensitive command and script output out of application logs. The provided implementation does not explicitly implement a retry, dead-letter, or negative-acknowledgement operation; follow-up handling depends on the NATS delivery semantics and the downstream service design.

## Lifecycle and Shutdown

The dispatcher is stored by the base listener after subscription. During bean destruction, `cleanup()` checks whether a dispatcher was created. If so, it drains the dispatcher with a five-second timeout.

```mermaid
stateDiagram-v2
    [*] --> Constructed
    Constructed --> Subscribed: Application ready
    Subscribed --> Processing: Result message received
    Processing --> Subscribed: Handler returns
    Subscribed --> Draining: Bean destruction
    Draining --> Stopped: Drain succeeds or fails
    Stopped --> [*]
```

A successful drain is logged. If draining fails, the listener logs the error and allows shutdown to continue. This makes cleanup best-effort while still allowing in-flight NATS work a bounded period to finish.

## Dependency Roles

| Dependency | Role in Result Listeners |
| --- | --- |
| NATS `Connection` | Creates the dispatcher used for subscriptions. |
| NATS `Dispatcher` | Receives messages for the configured subject and invokes the callback. |
| `NatsTopicMachineIdExtractor` | Derives the machine identifier from a result subject. |
| `RmmResultParser` | Converts payload bytes into the concrete result message type. |
| `RmmResultService` | Applies the client application's result-processing behavior. |
| `RmmResultMessage` | Common generic bound for result payload models. |
| `CommandResultMessage` | Typed command execution result payload. |
| `ScriptResultMessage` | Typed script, bootstrap script, and software result payload. |

The dependency direction is intentionally narrow: listener classes coordinate transport and parsing, then delegate domain behavior instead of embedding result-specific business rules.

## Operational Considerations

### Subject Coverage

The subject patterns are fixed in the listener implementations. A publisher must use the corresponding `machine.<machine-id>...` subject shape for a result to match. A mismatch in the operation segment or suffix prevents delivery to that listener.

### Software Feature Gate

Software result consumption is opt-in through `openframe.rmm.software.enabled=true`. Enabling or disabling the property changes whether the Spring bean and its NATS subscription exist; it does not alter the other three listener subscriptions.

### Observability

Subscription success and shutdown drain status are logged using the listener label. Per-message logs include execution and outcome metadata useful for diagnosing result flow without exposing result content.

When investigating failures, correlate the listener label, subject, machine identifier, and execution identifier where available. Parsing failures may not provide an execution identifier because parsing occurs before the success metadata log.

### Sensitive Data Handling

Raw payload bytes are deliberately excluded from error logs. Script output and command output can contain secrets, credentials, or other machine data. Any diagnostic tooling added around this module should preserve the same metadata-only logging policy.

## Extension Guidance

To add another RMM result category, follow the existing specialization pattern:

1. Create a Spring component extending `AbstractRmmResultListener<ConcreteResultMessage>`.
2. Inject the same four constructor dependencies and pass them to the protected superclass constructor.
3. Return the exact NATS subject from `subject()`.
4. Return the matching payload class from `messageType()`.
5. Return a concise operational label from `label()`.
6. Add a conditional property only when the subscription is an optional feature.
7. Keep business processing in `RmmResultService` or an appropriate downstream service rather than duplicating it in the listener.

The base class is deliberately constructed with protected access through Lombok's required-arguments constructor, so concrete listeners provide the public construction boundary used by Spring dependency injection.

## Source Components

- [AbstractRmmResultListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/AbstractRmmResultListener.java)
- [CommandResultListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/CommandResultListener.java)
- [ScriptBootstrapResultListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptBootstrapResultListener.java)
- [ScriptResultListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptResultListener.java)
- [SoftwareResultListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/SoftwareResultListener.java)
