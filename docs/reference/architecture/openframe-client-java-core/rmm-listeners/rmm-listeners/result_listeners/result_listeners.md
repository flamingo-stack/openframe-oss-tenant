# Result Listeners

The Result Listeners sub-module consumes RMM command, script, bootstrap-script, and optional software execution results from ordinary NATS subjects. It is supplied by `com.openframe.oss:openframe-client-core:7.0.11` and runs in the OpenFrame client service.

## Shared Processing

`AbstractRmmResultListener` creates a dispatcher after `ApplicationReadyEvent`, subscribes to a concrete subject, extracts the machine ID with `NatsTopicMachineIdExtractor`, parses bytes with `RmmResultParser`, and delegates the typed result to `RmmResultService.processResult`. Processing failures log the subject and payload size rather than sensitive command or script output. Shutdown drains the dispatcher for five seconds.

## Concrete Listeners

| Listener | Subject | Message type | Gate |
| --- | --- | --- | --- |
| `CommandResultListener` | `machine.*.command-execution.result` | `CommandResultMessage` | Always active |
| `ScriptResultListener` | `machine.*.script-execution.result` | `ScriptResultMessage` | Always active |
| `ScriptBootstrapResultListener` | `machine.*.script-bootstrap-execution.result` | `ScriptResultMessage` | Always active |
| `SoftwareResultListener` | `machine.*.software-execution.result` | `ScriptResultMessage` | `openframe.rmm.software.enabled=true` |

The concrete classes provide only the subject, message class, and operational label. Business processing remains in the shared RMM service.

## Flow

```mermaid
flowchart TD
    Ready["Application ready"] --> Subscribe["Subscribe to result subject"]
    Subscribe --> Receive["Receive NATS message"]
    Receive --> Extract["Extract machine ID"]
    Extract --> Parse["Parse typed result"]
    Parse --> Process["Process through RMM result service"]
    Process --> Done["Complete"]
    Parse --> Error["Log metadata and payload size"]
```

## Source

Implementation is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm).
