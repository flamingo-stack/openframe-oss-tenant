# Retry Listener

The Retry Listener module provides observability for Spring Retry operations that handle optimistic-locking and transient data-access conflicts. It is implemented by `OptimisticLockingRetryListener`, a Spring-managed listener from the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact.

The listener deliberately keeps retry logging narrow: it records retryable failures, successful recovery, and exhausted retries where an update was not saved. It does not log unrelated exceptions through these callbacks.

## Module Scope

The module contains one core component:

| Component | Role |
| --- | --- |
| `OptimisticLockingRetryListener` | Implements Spring Retry's `RetryListener` contract and logs the lifecycle of retryable persistence conflicts. |

The implementation is supplied by the upstream OpenFrame OSS Library and consumed by this repository through `com.openframe.oss:openframe-data-mongo-sync`, pinned here at version `7.0.11`.

Source: [`OptimisticLockingRetryListener.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/retry/OptimisticLockingRetryListener.java)

## Responsibilities

The listener has four responsibilities:

1. Identify failures eligible for retry logging.
2. Log each failed retry attempt with the retry count and operation name.
3. Log successful completion after one or more retries.
4. Emit a stable alert marker when retries are exhausted and the update was not saved.

It does not perform the retry, modify the retry policy, persist data, or transform exceptions. Those concerns belong to the surrounding Spring Retry operation and persistence layer.

## Architecture Overview

The listener sits between Spring Retry's callback lifecycle and the application's logging system. The retry operation invokes the listener; the listener classifies the exception and emits a lifecycle-specific log entry.

```mermaid
flowchart LR
    Operation["Retryable persistence operation"] --> Retry["Spring Retry interceptor"]
    Retry --> Listener["Optimistic Locking Retry Listener"]
    Listener --> Classifier["Retryable exception classifier"]
    Classifier --> Logs["SLF4J logs"]
    Retry --> Persistence["Mongo persistence operation"]
    Persistence --> Retry
```

### Dependency Boundaries

The implementation depends on these external contracts:

- Spring Retry's `RetryListener`, `RetryCallback`, and `RetryContext` provide lifecycle callbacks and retry metadata.
- Spring DAO's `OptimisticLockingFailureException` identifies optimistic-lock conflicts.
- Spring DAO's `TransientDataAccessResourceException` identifies transient data-access failures that may succeed on a later attempt.
- Lombok's `@Slf4j` supplies the class logger.
- Spring's `@Component` registers the listener in the application context under the bean name `optimisticLockingRetryListener`.

```mermaid
flowchart TD
    SpringRetry["Spring Retry lifecycle"] --> Listener["OptimisticLockingRetryListener"]
    SpringDao["Spring DAO exceptions"] --> Classifier["isRetried classifier"]
    Classifier --> Listener
    SpringContext["Spring application context"] --> Bean["optimisticLockingRetryListener bean"]
    Bean --> Listener
    Listener --> Slf4j["SLF4J logging"]
```

## Component Design

### OptimisticLockingRetryListener

`OptimisticLockingRetryListener` implements `RetryListener` and is registered as a Spring component. It is stateless: it reads information from the supplied `RetryContext` and does not retain retry state between callbacks or operations.

The class defines two stable context and alert identifiers:

| Identifier | Meaning |
| --- | --- |
| `METHOD_NAME_KEY` | The retry-context attribute key, `context.name`, used to obtain the operation name. |
| `UPDATE_NOT_SAVED_MARKER` | The fixed text `OPTIMISTIC_LOCK_UPDATE_NOT_SAVED`, used by alert processing to recognize an exhausted optimistic-lock update. |

The operation name is read with `String.valueOf`. If the retry context has no `context.name` attribute, the resulting log message uses the literal value `null` rather than throwing another exception.

## Retry Classification

The private `isRetried` method recognizes exactly two exception types:

- `OptimisticLockingFailureException`
- `TransientDataAccessResourceException`

The check uses `instanceof`, so subclasses of either exception are also accepted. Any other throwable is treated as non-retryable for listener logging purposes.

```mermaid
flowchart TD
    Failure["Throwable received"] --> Optimistic["Optimistic locking failure?"]
    Optimistic -->|"yes"| Retryable["Retryable"]
    Optimistic -->|"no"| Transient["Transient data-access failure?"]
    Transient -->|"yes"| Retryable
    Transient -->|"no"| Other["Not logged by this listener"]
    Retryable --> Lifecycle["Lifecycle-specific log handling"]
```

This classification controls logging only. The listener does not decide whether another retry is scheduled. The active retry policy is supplied by the caller or Spring Retry configuration outside this component.

## Lifecycle Behavior

### `onError`

Spring Retry invokes `onError` after a retry callback fails. The method:

1. Classifies the throwable with `isRetried`.
2. Returns immediately for unrelated exceptions.
3. Reads the current retry count from `RetryContext.getRetryCount()`.
4. Reads the operation name from the `context.name` context attribute.
5. Emits a warning containing the attempt number, operation name, and throwable text.

The warning format is:

```text
OLE retry attempt {attempt} on {method} failed: {throwable}
```

`RetryContext.getRetryCount()` is used as supplied by Spring Retry. The listener does not independently increment or reinterpret that value.

### `close`

Spring Retry invokes `close` when the retry lifecycle ends. The method first reads the retry count and returns when it is zero. This suppresses completion messages for operations that did not need a retry.

For operations that did retry, the result is determined as follows:

| Condition | Behavior |
| --- | --- |
| Retry count is zero | No log is emitted. |
| Retry count is greater than zero and `throwable` is `null` | Logs successful recovery at `INFO`. |
| Retry count is greater than zero and the throwable is retryable | Logs exhausted retries at `ERROR` with the stable update-not-saved marker. |
| Retry count is greater than zero and the throwable is not retryable | No log is emitted by `close`. |

The success format is:

```text
OLE retry succeeded on {method} after {attempts} retry(ies)
```

The exhausted-retry format is:

```text
OPTIMISTIC_LOCK_UPDATE_NOT_SAVED OLE retry exhausted on {method} after {attempts} retry(ies), update not saved: {throwable}
```

The wording intentionally distinguishes a lost background update from an unrelated terminal exception. The fixed marker remains stable even if the surrounding message changes.

## End-to-End Flow

```mermaid
sequenceDiagram
    participant Operation as Retryable operation
    participant Spring as Spring Retry
    participant Listener as Retry Listener
    participant Store as Persistence layer
    participant Log as Logging system
    Operation->>Spring: Start retry lifecycle
    Spring->>Store: Execute callback
    Store-->>Spring: Success or throwable
    alt Retryable failure and another attempt is allowed
        Spring->>Listener: onError(context, callback, throwable)
        Listener->>Log: WARN retry attempt
        Spring->>Store: Execute callback again
    else Retryable failure with no remaining attempts
        Spring->>Listener: onError(context, callback, throwable)
        Listener->>Log: WARN retry attempt
        Spring->>Listener: close(context, callback, throwable)
        Listener->>Log: ERROR update not saved marker
    else Retry succeeds after retry
        Spring->>Listener: close(context, callback, null)
        Listener->>Log: INFO retry succeeded
    end
```

## State Transitions

The listener's observable states are driven by Spring Retry callbacks rather than by internal mutable state.

```mermaid
stateDiagram-v2
    [*] --> Initial
    Initial --> RetryAttemptFailed: onError with retryable exception
    RetryAttemptFailed --> RetryAttemptFailed: another retryable failure
    RetryAttemptFailed --> Recovered: close with null throwable
    RetryAttemptFailed --> Exhausted: close with retryable throwable
    Initial --> [*]: close with zero retries
    Recovered --> [*]
    Exhausted --> [*]
```

An unrelated exception does not transition into a listener-specific logging state. `onError` ignores it, and `close` also ignores a non-retryable terminal throwable after retries have occurred.

## Logging and Operations

The logs provide three operational signals:

- **Warning:** a retryable conflict or transient resource failure occurred during an attempt.
- **Informational:** the operation eventually succeeded after retries.
- **Error:** all retries ended with a retryable failure, so the update was not saved.

The exhausted-retry error includes `OPTIMISTIC_LOCK_UPDATE_NOT_SAVED`. Consumers can use this stable marker for alert rules or log searches without depending on the complete human-readable message.

The listener logs `Throwable.toString()` rather than a full stack trace. This keeps retry-attempt and exhaustion records concise and prevents the listener from producing a second failure while reporting the original exception.

## Configuration Considerations

The supplied component defines no retry limits, backoff interval, exception policy, scheduler, or persistence operation. Those values must therefore be investigated in the Spring Retry configuration and calling service that uses this listener.

The code does establish these integration requirements:

- The listener must be discovered by Spring component scanning.
- A retry context should provide `context.name` when meaningful operation names are desired in logs.
- Retryable failures must be represented by `OptimisticLockingFailureException`, `TransientDataAccessResourceException`, or a subclass for this listener to report them.
- Alerting that detects lost updates should search for `OPTIMISTIC_LOCK_UPDATE_NOT_SAVED`.

## Failure and Edge-Case Behavior

| Situation | Result |
| --- | --- |
| First callback succeeds without retry | No listener log from `close`, because the retry count is zero. |
| A retryable exception occurs | `onError` emits a warning for the failed attempt. |
| A non-retryable exception occurs | `onError` returns without logging it. |
| A later attempt succeeds | `close` emits an informational recovery message. |
| All attempts fail with a retryable exception | `close` emits an error with the update-not-saved marker. |
| A context has no operation name | Logs contain `null` for the method value. |
| A terminal throwable is non-retryable after retries | `close` emits no listener-specific message. |

## Maintenance Notes

When changing this component, preserve the following contracts unless the surrounding observability and alerting systems are updated together:

- Keep `OPTIMISTIC_LOCK_UPDATE_NOT_SAVED` stable.
- Keep classification aligned with the exceptions that the persistence layer can safely retry.
- Avoid logging unrelated failures as optimistic-lock conflicts.
- Preserve the distinction between an intermediate retry warning, successful recovery, and exhausted retries.
- Treat retry counts and context attributes as Spring Retry metadata rather than locally maintained state.

## Summary

The Retry Listener module is a focused adapter between Spring Retry and operational logging. Its single component recognizes optimistic-lock and transient data-access failures, reports failed attempts, confirms eventual recovery, and marks updates that were not saved after retry exhaustion. Persistence behavior and retry policy remain outside the module, keeping the listener small, stateless, and suitable for reuse across Mongo-backed services.
