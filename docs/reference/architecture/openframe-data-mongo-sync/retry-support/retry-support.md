# Retry Support

Retry Support provides observability for Spring Retry operations that protect MongoDB-backed updates from transient write conflicts. Its single component, `OptimisticLockingRetryListener`, listens to retry lifecycle events, filters for retryable data-access failures, and emits stable logs for retry attempts, successful recovery, and exhausted retries.

The module is supplied by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact, version `7.0.11` in this repository's dependency graph. The implementation source is available in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/retry/OptimisticLockingRetryListener.java).

## Purpose And Scope

Retry Support does not perform the retry itself. Spring Retry invokes the listener around a retryable operation, while the listener supplies focused logging for two failure categories:

- `OptimisticLockingFailureException`, representing a concurrent update conflict.
- `TransientDataAccessResourceException`, representing a temporary data-access resource failure.

Other exceptions are deliberately ignored by the listener. This keeps retry telemetry specific to optimistic-lock and transient-resource recovery rather than treating every retry callback as an optimistic-locking event.

The component is registered as a Spring bean named `optimisticLockingRetryListener`, allowing the surrounding retry configuration to discover it as a `RetryListener`.

## Architecture Overview

The module sits between Spring Retry and the MongoDB-backed persistence operations assembled by `openframe-data-mongo-sync`. It observes lifecycle callbacks but does not own persistence, transaction boundaries, retry policies, or exception recovery.

```mermaid
flowchart LR
    Operation["MongoDB Update Operation"] --> Retry["Spring Retry Policy"]
    Retry --> Listener["Optimistic Locking Retry Listener"]
    Retry --> Result["Operation Result"]
    Listener --> Filter["Retryable Failure Filter"]
    Filter --> Logs["Structured Retry Logs"]
    Listener -.-> Retry
```

### Component Responsibilities

| Component | Responsibility | Relationship To Retry Support |
|---|---|---|
| Spring Retry | Executes the callback again according to the configured retry policy | Calls `onError` after a failed attempt and `close` when the retry context ends |
| `OptimisticLockingRetryListener` | Filters exceptions and records retry outcomes | Core component of this module |
| MongoDB data-access operation | Reads or writes persistence state | Produces the exceptions observed by the listener |
| SLF4J | Sends warning, informational, and error records to the configured logging backend | Receives the listener's retry telemetry |

## Core Component

### `OptimisticLockingRetryListener`

`OptimisticLockingRetryListener` implements Spring Retry's `RetryListener` interface and is annotated with Lombok's `@Slf4j` and Spring's `@Component`.

#### Registration

- Spring bean name: `optimisticLockingRetryListener`
- Interface: `org.springframework.retry.RetryListener`
- Package: `com.openframe.data.retry`
- Artifact: `com.openframe.oss:openframe-data-mongo-sync:7.0.11`

#### Constants

| Constant | Meaning |
|---|---|
| `METHOD_NAME_KEY` | Retry-context attribute key, `context.name`, used to identify the retried operation |
| `UPDATE_NOT_SAVED_MARKER` | Stable alert marker, `OPTIMISTIC_LOCK_UPDATE_NOT_SAVED`, used when a retry is exhausted and the update was not saved |

The marker is intentionally fixed even if surrounding log wording changes. Alerting and log searches can therefore depend on the marker rather than on the complete message text.

## Retry Lifecycle

Spring Retry supplies a `RetryContext`, the callback being retried, and the relevant exception to the listener. The listener handles the lifecycle in two stages.

```mermaid
sequenceDiagram
    participant Retry as Spring Retry
    participant Listener as Retry Listener
    participant Callback as Data Access Callback
    participant Log as Logging Backend
    Retry->>Callback: Execute update
    Callback-->>Retry: Retryable exception
    Retry->>Listener: onError(context, callback, throwable)
    Listener->>Listener: Check exception type
    Listener->>Log: WARN retry attempt, method, and failure
    Retry->>Callback: Execute next attempt
    alt Update succeeds
        Retry->>Listener: close(context, callback, null)
        Listener->>Log: INFO retry succeeded and count
    else Retries are exhausted
        Retry->>Listener: close(context, callback, final throwable)
        Listener->>Log: ERROR stable marker and unsaved update
    end
```

### Error Callback

`onError` is called after a failed retry attempt. Its behavior is:

1. Call `isRetried` with the thrown exception.
2. Return without logging when the exception is not an optimistic-locking or transient-resource failure.
3. Read the retry count from `context.getRetryCount()`.
4. Read the operation name from the `context.name` retry-context attribute.
5. Emit a warning containing the attempt number, method name, and exception text.

The warning format is:

```text
OLE retry attempt {attempt} on {method} failed: {exception}
```

The listener logs `throwable.toString()` rather than a full stack trace. This keeps repeated retry messages concise while preserving the exception type and message.

### Close Callback

`close` is called when the retry context finishes. Its behavior is:

1. Read the retry count.
2. Return when the count is zero, because no retry occurred.
3. Read the operation name from the context.
4. Emit an informational record when the operation eventually succeeds.
5. Emit an error record only when the final exception remains retryable.
6. Ignore a non-retryable final exception rather than misclassifying it as a lost optimistic-lock update.

Successful recovery uses the following format:

```text
OLE retry succeeded on {method} after {attempts} retry(ies)
```

Exhaustion uses the stable marker and the following format:

```text
OPTIMISTIC_LOCK_UPDATE_NOT_SAVED OLE retry exhausted on {method} after {attempts} retry(ies), update not saved: {exception}
```

## Exception Classification

The private `isRetried` method defines the module's complete classification boundary:

```mermaid
flowchart TD
    Failure["Retry Callback Failure"] --> Classification{"Retryable Data Access Failure?"}
    Classification -->|"OptimisticLockingFailureException"| RetryLog["Record Retry Telemetry"]
    Classification -->|"TransientDataAccessResourceException"| RetryLog
    Classification -->|"Any Other Throwable"| Ignore["Do Not Log As OLE Retry"]
    RetryLog --> Lifecycle["Continue Retry Lifecycle"]
```

This exact-type check means the listener does not inspect nested causes or classify arbitrary subclasses unless they satisfy the Java `instanceof` relationship. The policy that determines whether another attempt occurs remains outside this module.

## Data And Context Flow

The listener consumes only retry metadata and failure information. It does not read or mutate the MongoDB entity, update payload, or repository state.

```mermaid
flowchart LR
    Context["RetryContext"] --> Count["Retry Count"]
    Context --> Name["context.name"]
    Throwable["Throwable"] --> TypeCheck["isRetried"]
    Count --> Message["Attempt or Completion Message"]
    Name --> Message
    TypeCheck --> Message
    Message --> Logger["SLF4J Logger"]
```

### Context Attribute Dependency

The operation name is obtained with `context.getAttribute("context.name")`. If the retry infrastructure does not populate this attribute, `String.valueOf` produces the text `null`; the listener still logs the lifecycle event without failing the retry flow. This makes the listener observational rather than a source of additional retry failures.

## Logging Semantics

| Lifecycle condition | Level | Output intent |
|---|---:|---|
| Retryable exception after an attempt | `WARN` | Identify a failed optimistic-lock or transient-resource attempt |
| Retryable operation later succeeds | `INFO` | Confirm recovery and report the number of retries |
| Retryable operation remains failed at close | `ERROR` | Signal that the update was not saved and provide a stable alert marker |
| No retry occurred | None | Avoid noise for ordinary successful operations |
| Non-retryable exception | None from this listener | Avoid misclassification |

The log output is designed around operational triage:

- Warning records show contention or transient resource pressure.
- Informational records show that retry recovered the operation.
- Error records identify a potentially lost background update.
- `OPTIMISTIC_LOCK_UPDATE_NOT_SAVED` is suitable for alert rules and searches.

## Process Behavior

```mermaid
stateDiagram-v2
    [*] --> FirstAttempt
    FirstAttempt --> RetryAttempt: Retryable failure
    FirstAttempt --> [*]: Success or non-retryable completion
    RetryAttempt --> RetryAttempt: Another attempt permitted
    RetryAttempt --> Recovered: Callback succeeds
    RetryAttempt --> Exhausted: Retryable failure at close
    Recovered --> [*]
    Exhausted --> [*]
```

The listener does not select the number of attempts, delay, backoff strategy, or recovery callback. Those decisions belong to the Spring Retry configuration that invokes it. The listener reports what happened after the retry framework has made those decisions.

## Integration Boundaries

Retry Support is part of the synchronous MongoDB data layer supplied by `openframe-data-mongo-sync`. Its runtime relationship to the wider application is therefore indirect:

1. A service or repository operation executes through a Spring Retry-enabled persistence path.
2. Spring Retry creates or updates a `RetryContext`.
3. The listener observes retry callbacks.
4. The MongoDB operation either succeeds after another attempt or finishes with the final exception.
5. Logs are forwarded through the application's configured SLF4J backend.

The listener is not an HTTP endpoint, message consumer, command handler, or public data model. No API route or external payload is defined by this module.

## Operational Guidance

### Alerting

Alert on the stable marker `OPTIMISTIC_LOCK_UPDATE_NOT_SAVED`. Treat matching records as failed persistence updates that require investigation, especially for background processing or asynchronous workflows.

### Investigation

When investigating a retry event, correlate:

- The operation name reported from `context.name`.
- The retry count.
- The exception type and message.
- The surrounding application logs for the affected entity or workflow.
- MongoDB availability and concurrent writers when the exception is transient or contention-related.

### Noise Control

A successful retry produces both warning records for failed attempts and one informational completion record. This is intentional: warnings show contention occurred, while the completion record confirms that the final state was recovered. Operations teams should distinguish recovered retries from the stable error marker rather than treating every warning as data loss.

## Design Constraints

- **Observability only:** The listener never changes retry policy or persistence state.
- **Narrow classification:** Only optimistic-locking and transient data-access resource failures are logged as retry events.
- **Stable failure marker:** Alert integrations can depend on `OPTIMISTIC_LOCK_UPDATE_NOT_SAVED`.
- **Safe lifecycle handling:** A zero retry count exits without logging, and missing context names do not throw an additional exception.
- **Final-failure precision:** A final non-retryable throwable is not labeled as an exhausted optimistic-locking retry.

## Summary

Retry Support is a small, focused integration component in the OpenFrame MongoDB synchronization layer. `OptimisticLockingRetryListener` turns Spring Retry lifecycle events into actionable logs while preserving a strict distinction between retryable persistence conflicts, successful recovery, and genuinely unsaved updates. Retry execution remains owned by Spring Retry; this module provides the diagnostic contract needed to operate that behavior safely.
