# Retry Support

Retry Support provides observability for Spring Retry operations that protect MongoDB-backed updates from transient write conflicts. It is implemented by `OptimisticLockingRetryListener`, a Spring component from the `com.openframe.oss:openframe-data-mongo-sync` library at version `7.0.11`.

The module does not perform retries itself. Instead, it listens to retry lifecycle events, identifies retryable data-access failures, and emits stable logs for attempts, successful recovery, and exhausted retries. Retry behavior is enabled by the neighboring `RetryConfiguration` component, which activates Spring Retry for the MongoDB synchronization module.

## Purpose and Scope

Retry Support addresses a narrow but important failure mode: concurrent updates to the same persisted document. An optimistic-lock conflict or transient data-access problem can be temporary, so the surrounding Spring Retry operation may attempt the update again. The listener makes that behavior visible without generating misleading alerts for unrelated exceptions.

The module is responsible for:

- Recognizing `OptimisticLockingFailureException` and `TransientDataAccessResourceException` as retryable failures.
- Logging each failed retry attempt at warning level.
- Logging a recovered operation at info level after at least one retry.
- Logging an exhausted retry at error level with a stable `OPTIMISTIC_LOCK_UPDATE_NOT_SAVED` marker.
- Recording the retry context name and retry count in each relevant message.

The module is not responsible for:

- Choosing the retry policy or maximum retry count.
- Repeating the callback directly.
- Persisting failed updates after all attempts are exhausted.
- Retrying arbitrary exceptions.
- Resolving conflicts through application-specific merge logic.

## Architecture Overview

Retry Support sits between Spring Retry's lifecycle and the application's data-access operations. `RetryConfiguration` enables the retry infrastructure, while `OptimisticLockingRetryListener` observes the lifecycle and writes diagnostic logs.

```mermaid
flowchart LR
    Config["Retry Configuration"] -->|"Enables Spring Retry"| Retry["Spring Retry Infrastructure"]
    Operation["MongoDB Update Callback"] --> Retry
    Retry -->|"Lifecycle events"| Listener["Optimistic Locking Retry Listener"]
    Listener -->|"Retryable failures"| Logs["Structured Operational Logs"]
    Retry -->|"Final callback outcome"| Outcome["Success or Exhaustion"]
    Outcome --> Listener
```

The implementation is supplied by the OpenFrame OSS Library rather than duplicated in this repository. The source file is available in the library at [OptimisticLockingRetryListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/retry/OptimisticLockingRetryListener.java).

## Components

### Optimistic Locking Retry Listener

`com.openframe.data.retry.OptimisticLockingRetryListener` is a Spring `@Component` registered under the bean name `optimisticLockingRetryListener`. It implements Spring Retry's `RetryListener` interface and participates in two lifecycle callbacks:

- `onError(...)` runs when an attempt fails.
- `close(...)` runs when the retry operation finishes, whether it succeeds or fails.

The listener uses the retry context attribute `context.name` as the operation identifier. If that attribute is absent, the implementation still produces a log entry by rendering the value as a string.

### Retry Configuration

`RetryConfiguration` is a neighboring configuration component in `openframe-data-mongo-sync`. It is annotated with `@Configuration` and `@EnableRetry`, which turns on Spring Retry support for the application context. The configuration does not define the retry policy in the provided component; policy annotations or imported configuration elsewhere determine when and how callbacks are retried.

## Retryable Failure Classification

The private `isRetried(Throwable)` predicate defines the module's retry boundary:

| Exception | Meaning in Retry Support | Listener behavior |
|---|---|---|
| `OptimisticLockingFailureException` | A versioned document update conflicted with another update. | Log the failed attempt and, if final, report an unsaved update. |
| `TransientDataAccessResourceException` | A temporary data-access resource failure occurred. | Log the failed attempt and, if final, report an unsaved update. |
| Any other `Throwable` | Outside this listener's retry classification. | Ignore it in `onError`; do not label it as an optimistic-lock retry in `close`. |

This classification prevents generic failures from being reported as optimistic-locking conflicts. It also means that adding another retryable exception requires a deliberate change to the listener's predicate and its operational semantics.

## Lifecycle and Data Flow

The listener receives the retry context, callback, and thrown exception from Spring Retry. It uses the context retry count and operation name to make logs useful for diagnosing contention.

```mermaid
sequenceDiagram
    participant Callback as MongoDB Update Callback
    participant Retry as Spring Retry
    participant Listener as Retry Listener
    participant Log as Application Log

    Retry->>Callback: Invoke update
    Callback-->>Retry: Retryable data-access failure
    Retry->>Listener: onError(context, callback, throwable)
    Listener->>Log: Warn with attempt and method
    Retry->>Callback: Invoke update again
    alt Update succeeds after retry
        Callback-->>Retry: Success
        Retry->>Listener: close(context, callback, null)
        Listener->>Log: Info with retry count
    else Retry attempts are exhausted
        Callback-->>Retry: Retryable failure
        Retry->>Listener: close(context, callback, throwable)
        Listener->>Log: Error with stable unsaved-update marker
    end
```

## Processing Rules

### Failed Attempt Handling

When `onError(...)` receives a retryable exception, the listener:

1. Reads the current retry count from `RetryContext`.
2. Reads the operation name from `context.name`.
3. Emits a warning containing the exception's string representation.
4. Returns without logging when the exception is not one of the two supported retryable types.

The warning represents an attempt that failed, not necessarily a lost update. A later retry may still succeed.

### Completion Handling

When `close(...)` is called, the listener first reads the total retry count. If the count is zero, it returns without logging because the operation completed without requiring retry support.

For operations that did require at least one retry:

- A `null` final throwable means recovery succeeded. The listener emits an info message stating that the operation succeeded and how many retries were used.
- A final throwable that is retryable means recovery failed. The listener emits an error message containing `OPTIMISTIC_LOCK_UPDATE_NOT_SAVED`, the operation name, retry count, and final exception.
- A final throwable that is not retryable is not classified as an exhausted optimistic-lock retry by this listener.

```mermaid
flowchart TD
    Start["Retry lifecycle closes"] --> Count["Read retry count"]
    Count --> Zero{"Retry count is zero?"}
    Zero -->|"Yes"| NoLog["Return without log"]
    Zero -->|"No"| Throwable["Inspect final throwable"]
    Throwable --> Success{"Final throwable is null?"}
    Success -->|"Yes"| Recovered["Info: retry succeeded"]
    Success -->|"No"| Retryable{"Throwable is retryable?"}
    Retryable -->|"Yes"| Exhausted["Error: update not saved"]
    Retryable -->|"No"| Ignore["Do not classify as OLE exhaustion"]
```

## Log Contract

The log messages form an operational contract for monitoring and incident investigation. The stable marker is intended for alert matching and must remain unchanged even if surrounding message wording evolves.

| Event | Level | Stable content | Interpretation |
|---|---|---|---|
| Retry attempt fails | `WARN` | `OLE retry attempt` | A retryable conflict or transient resource failure occurred, but recovery may still succeed. |
| Retry succeeds | `INFO` | `OLE retry succeeded` | The operation recovered after one or more retries. |
| Retry is exhausted | `ERROR` | `OPTIMISTIC_LOCK_UPDATE_NOT_SAVED` | The final retryable failure prevented the update from being saved. |

The listener logs `throwable.toString()` rather than a full stack trace. This keeps the retry signal focused on the failure type and message while preserving the operation name and retry count.

## Operational Example

For an operation named `updateDevice`, a sequence of two failed attempts followed by success is represented conceptually as:

```text
WARN  OLE retry attempt 1 on updateDevice failed: OptimisticLockingFailureException: ...
WARN  OLE retry attempt 2 on updateDevice failed: OptimisticLockingFailureException: ...
INFO  OLE retry succeeded on updateDevice after 2 retry(ies)
```

If all configured attempts fail with a retryable exception, the completion event contains the stable alert marker:

```text
ERROR OPTIMISTIC_LOCK_UPDATE_NOT_SAVED OLE retry exhausted on updateDevice after 3 retry(ies), update not saved: OptimisticLockingFailureException: ...
```

The exact exception text depends on the Spring Data and MongoDB failure that reaches the listener.

## Integration and Dependencies

Retry Support is part of the MongoDB synchronization library consumed by OpenFrame OSS Tenant:

- Library: `com.openframe.oss:openframe-data-mongo-sync`
- Pinned library version: `7.0.11`
- Package: `com.openframe.data.retry`
- Framework contracts: Spring Retry, Spring Data access exceptions, Spring component scanning, and Lombok logging
- Persistence context: MongoDB synchronization and repository operations

The listener is discovered through component scanning. A retry-enabled operation must execute within the Spring Retry infrastructure for the listener callbacks to be invoked. The listener does not create a database connection and has no direct persistence dependency of its own.

```mermaid
flowchart TD
    App["OpenFrame Service"] --> Library["openframe-data-mongo-sync 7.0.11"]
    Library --> Config["RetryConfiguration"]
    Library --> Listener["OptimisticLockingRetryListener"]
    Config --> SpringRetry["Spring Retry"]
    SpringRetry --> Mongo["MongoDB Repository Operation"]
    Listener --> Logs["Application Logs"]
```

## Configuration Considerations

Retry Support has no module-local properties in the provided implementation. Retry behavior is controlled by the surrounding Spring Retry configuration and the annotations or policies applied to the operation being retried.

When configuring or reviewing a retryable operation, verify that:

- Spring Retry is enabled through the application context.
- The operation exposes a meaningful `context.name` value when possible.
- The retry policy is bounded so a persistent conflict does not create an unbounded loop.
- Monitoring searches for `OPTIMISTIC_LOCK_UPDATE_NOT_SAVED` to detect updates that were not persisted.
- Retry counts and log volume are appropriate for the expected contention level.
- Callers treat an exhausted retry as a failed update and do not assume the document was saved.

## Failure Modes and Recovery

### Repeated Optimistic-Lock Conflicts

Repeated `OptimisticLockingFailureException` events indicate sustained contention or stale document versions. The listener reports the attempts and emits the unsaved-update marker if the policy is exhausted. Recovery belongs to the calling service, which may need to reload state, reconcile changes, or surface the failure.

### Transient Data-Access Failure

A `TransientDataAccessResourceException` may indicate a temporary database or resource problem. Successful retry is reported at info level. Exhaustion is reported as an unsaved update because the callback did not complete successfully.

### Non-Retryable Exception

The listener deliberately does not relabel unrelated exceptions as optimistic-lock failures. Such exceptions must be diagnosed through the owning operation's error handling and logs.

### Missing Operation Name

If `context.name` is absent, the listener renders it as `null` text. Retry accounting still works, but logs are less actionable. Retryable operations should provide stable names where the framework permits it.

## Testing and Verification Guidance

The implementation should be verified around the following observable behaviors:

- A non-retryable exception produces no retry warning.
- A retryable exception produces one warning per failed retry callback.
- A zero-retry completion produces no completion log.
- A successful completion after retries produces an info log with the retry count.
- An exhausted optimistic-lock retry produces an error containing `OPTIMISTIC_LOCK_UPDATE_NOT_SAVED`.
- A final non-retryable throwable is not reported as optimistic-lock exhaustion.
- The operation name is taken from `context.name`.

The code graph associates tests with this definition, but the available snapshot does not expose their file-level details. Test implementations should therefore be consulted in the library repository when changing logging text, exception classification, or retry lifecycle behavior.

## Maintenance Notes

`OptimisticLockingRetryListener` is intentionally small, but its log marker and exception classification have system-wide operational impact. Changes should be reviewed for:

- Alert compatibility with `OPTIMISTIC_LOCK_UPDATE_NOT_SAVED`.
- Correct interpretation of Spring Retry's retry count, which is the number of retries rather than the initial invocation.
- Continued separation between retryable data-access failures and unrelated exceptions.
- Compatibility with the `RetryContext` attribute name `context.name`.
- The distinction between a recovered update and an update that was never saved.

## Source Reference

The implementation documented here is maintained in the OpenFrame OSS Library:

- [OptimisticLockingRetryListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/retry/OptimisticLockingRetryListener.java)
