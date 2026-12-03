# Utils Failure Log Backoff

## Overview

The Utils Failure Log Backoff module provides a small, in-memory policy for reducing repetitive failure logs while preserving the caller's existing retry cadence. It is implemented by the `FailureLogBackoff` type in the OpenFrame client library and is consumed at runtime by the OpenFrame client distributed with OpenFrame OSS Tenant.

The policy has three phases:

1. Log each failure during the first four failures.
2. Once the streak reaches five failures, emit at most one failure log every two minutes for up to one hour.
3. After the streak has lasted one hour, emit at most one failure log every hour.

A successful attempt immediately ends the failure streak. The success itself is not throttled: `record_success` returns the completed streak so the caller can report recovery immediately.

The implementation source is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/failure_log_backoff.rs). In this repository, the implementation is supplied by the `openframe_agent_lib` Cargo dependency, pinned in the repository ecosystem at version `v0.0.5`.

## Responsibilities

Utils Failure Log Backoff is deliberately narrower than a retry mechanism. It does not schedule attempts, delay network calls, cancel work, or alter service availability. Its responsibilities are limited to:

- Tracking the length of the current consecutive failure streak.
- Recording when the streak began.
- Recording when a failure was last actually logged.
- Deciding whether logs for the next attempt should be emitted.
- Returning the completed streak duration when recovery occurs.
- Resetting all state after success.

The caller owns the operation's retry loop and calls `should_log` before an attempt. After the attempt, it calls either `record_failure` or `record_success`.

## Architecture Overview

The module is a stateful utility at the boundary between an attempt loop and the logging system. It has no direct dependency on a logger, network client, persistence layer, or timer service. Time is measured with monotonic `Instant` values, so wall-clock adjustments do not change the backoff decision.

```mermaid
flowchart LR
    AttemptLoop["Caller Retry Loop"] -->|"should_log before attempt"| Backoff["FailureLogBackoff"]
    Backoff -->|"true or false"| AttemptLoop
    AttemptLoop -->|"failure and emitted flag"| RecordFailure["record_failure"]
    RecordFailure --> Backoff
    AttemptLoop -->|"success"| RecordSuccess["record_success"]
    RecordSuccess -->|"streak summary or none"| RecoveryLog["Immediate Recovery Log"]
    Backoff -->|"policy decision"| LogSink["Caller Logging"]
```

### Runtime Ownership

The type is provided by the upstream OpenFrame OSS Library rather than reimplemented in this repository. OpenFrame OSS Tenant packages the OpenFrame client as one of its runtime services, so the module's behavior is part of the client artifact's operational behavior. The module itself is not a standalone process or deployed service.

## State Model

`FailureLogBackoff` contains three fields:

| Field | Meaning |
| --- | --- |
| `failures` | Number of consecutive failures in the current streak. |
| `first_failure` | Monotonic timestamp of the first failure in the current streak. It is absent when no streak is active. |
| `last_logged` | Monotonic timestamp of the most recent failure for which the caller actually emitted a log. It is absent until a failure is logged. |

The state starts empty. A failure creates a streak and records its start time. A success returns the active streak summary, if one exists, and replaces the state with a new empty instance.

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Failing: record_failure
    Failing --> Failing: record_failure
    Failing --> Healthy: record_success
    Healthy --> Healthy: record_success returns none
```

The state machine does not represent whether an individual operation is currently running. `should_log` is a read-only decision about the next attempt's failure output, and `record_failure` must be told whether output was actually emitted.

## Logging Policy

The policy is defined by four constants in the implementation:

| Policy Constant | Value | Effect |
| --- | ---: | --- |
| `LOG_EVERY_FAILURES` | `5` | Failures below five are eligible for logging on every attempt. |
| `THROTTLED_INTERVAL` | `2 minutes` | Interval used after the streak reaches five failures and before one hour has elapsed. |
| `SLOW_AFTER` | `1 hour` | Duration at which the long-standing failure policy begins. |
| `SLOW_INTERVAL` | `1 hour` | Interval used after the failure streak has lasted at least one hour. |

The internal `log_interval` function maps the failure count and elapsed streak duration to an optional interval:

```mermaid
flowchart TD
    Start["Evaluate failure logging"] --> Count{"At least five failures?"}
    Count -->|"No"| Every["Log this failure"]
    Count -->|"Yes"| Duration{"Failure streak at least one hour?"}
    Duration -->|"No"| TwoMinutes["Require two minutes since last log"]
    Duration -->|"Yes"| OneHour["Require one hour since last log"]
```

An absent interval means every failure is eligible for logging. A present interval means the caller should log only when the elapsed time since `last_logged` is greater than or equal to that interval.

## Component Reference

### FailureLogBackoff

`FailureLogBackoff` is the complete policy object. It is public, has no generic parameters, and stores only the current streak and monotonic timestamps. It implements `Default` by delegating to `new`.

The type is suitable for a single logical failure stream. Separate independent operations should use separate instances if their failures must not influence each other's logging cadence.

### new

`new` constructs an empty policy object:

- `failures` is zero.
- `first_failure` is absent.
- `last_logged` is absent.

Because the type also implements `Default`, callers can use either `FailureLogBackoff::new()` or the default-construction form supported by their context.

### should_log

`should_log` answers whether the current attempt's failure logs should be emitted. It should be called before the attempt, not after it.

Its behavior is:

- Return `true` when no failure streak exists.
- Return `true` while fewer than five failures have been recorded.
- Return `true` after the throttling threshold when no failure has yet been logged.
- After a logged failure, return `true` only when the applicable interval has elapsed since `last_logged`.

The method does not mutate state and does not itself record a log. This separation is important: the caller must pass the actual emission result to `record_failure` so failed or suppressed logging does not incorrectly advance the log clock.

### record_failure

`record_failure(logged: bool)` adds one failure to the current streak and returns the new streak length.

The method also:

1. Sets `first_failure` to the current monotonic time only if the streak did not already exist.
2. Updates `last_logged` only when `logged` is `true`.
3. Leaves `last_logged` unchanged when the failure was intentionally suppressed.

The `logged` argument describes what happened, not what `should_log` predicted. A caller that decides not to emit a log should pass `false`; a caller that emits a log should pass `true`.

### record_success

`record_success` ends the current failure streak and returns one of two results:

- `Some((failures, duration))` when at least one failure was active. The tuple contains the completed streak length and the elapsed time since the first failure.
- `None` when the policy was already healthy.

After calculating the result, the method resets the object to the same state produced by `new`. This makes the next failure a new streak and restores immediate logging eligibility.

## Failure And Recovery Flow

A typical caller sequence is shown below. The retry operation remains under the caller's control throughout the process.

```mermaid
sequenceDiagram
    participant Attempt as Attempt Loop
    participant Policy as FailureLogBackoff
    participant Logger as Log Sink
    Attempt->>Policy: should_log()
    Policy-->>Attempt: true or false
    Attempt->>Attempt: Execute operation
    alt operation fails
        Attempt->>Logger: Emit failure when decision allows
        Attempt->>Policy: record_failure(logged)
        Policy-->>Attempt: Current streak length
    else operation succeeds
        Attempt->>Policy: record_success()
        Policy-->>Attempt: Completed streak summary or none
        Attempt->>Logger: Emit recovery immediately when a streak ended
    end
```

### Example Timeline

Assume the caller logs the first five failures and the failures occur close together:

| Attempt | Failure count before attempt | `should_log` expectation | After attempt |
| ---: | ---: | --- | --- |
| 1 | 0 | `true` | Record failure, usually logged. |
| 2 | 1 | `true` | Record failure, usually logged. |
| 3 | 2 | `true` | Record failure, usually logged. |
| 4 | 3 | `true` | Record failure, usually logged. |
| 5 | 4 | `true` | Record fifth failure, usually logged. |
| 6 | 5 | `false` until two minutes pass | Record failure with `logged = false` if suppressed. |
| Later | 5 or more | `true` at each two-minute boundary | Record the actual emission decision. |
| After one hour | 5 or more | `true` at each one-hour boundary | Use the hourly interval for the continuing streak. |
| Recovery | Any active count | Not applicable | `record_success` returns the streak and resets state. |

The threshold is evaluated using the state at the time `should_log` is called. Therefore, the fifth failure is still eligible for logging, and throttling affects subsequent attempts once the fifth failure has been recorded.

## Integration Contract

The caller should follow this ordering:

1. Call `should_log` before executing the operation.
2. Execute the operation using the caller's normal retry and timeout rules.
3. If the operation fails, emit a log only according to the decision and pass the actual result to `record_failure`.
4. If the operation succeeds, call `record_success`.
5. When `record_success` returns a tuple, report recovery using the returned count and duration.

```rust
let emit_failure = backoff.should_log();
let result = perform_operation();

match result {
    Ok(value) => {
        if let Some((failures, failing_for)) = backoff.record_success() {
            report_recovery(failures, failing_for);
        }
        use_value(value);
    }
    Err(error) => {
        if emit_failure {
            log_failure(&error);
        }
        backoff.record_failure(emit_failure);
    }
}
```

The example is illustrative: `perform_operation`, `report_recovery`, `log_failure`, and `use_value` are caller-defined and are not supplied by this module.

## Operational Characteristics

### Retry Independence

The module changes only logging frequency. It never sleeps and never returns a retry delay. A caller can continue retrying at the same cadence while reducing duplicate log volume.

### Recovery Visibility

Recovery is not throttled. The caller receives the completed streak from `record_success` immediately, which supports a clear recovery event containing both the number of failures and the total failing duration.

### Monotonic Time

The implementation uses `Instant`, not a wall-clock timestamp. This avoids incorrect intervals caused by clock synchronization, manual clock changes, or daylight-saving transitions. The stored timestamps are process-local and are not intended for serialization.

### Memory And Concurrency

The state is constant-sized: it stores one integer and two optional timestamps. The type does not provide synchronization or persistence. If accessed from multiple threads, the caller must provide synchronization; normally, one instance should be owned by the task or service loop that owns the associated failure stream.

### Process Restart

Because the policy is in memory, a process restart discards the failure streak and its timestamps. The next operation is consequently eligible for logging. This is appropriate for a log-throttling utility because it avoids suppressing diagnostics after a fresh process start.

## Edge Cases

- A newly constructed instance returns `true` from `should_log`.
- Calling `record_success` without an active streak returns `None` and leaves the policy healthy.
- If a failure is suppressed, `last_logged` is not advanced. The next eligible log is measured from the last failure that was actually logged.
- If the first failure was not logged, `should_log` continues to return `true` until a logged failure establishes `last_logged`; this prevents the policy from suppressing a streak that has not produced an initial diagnostic.
- A success after any active streak resets both the count and elapsed-time origin, even if the caller does not emit a recovery log.
- The one-hour transition is based on elapsed time since `first_failure`, not time since the most recent logged failure.

## Testing Considerations

Tests for callers integrating this module should verify behavior at policy boundaries rather than relying on exact wall-clock timestamps:

- The first four failures are log-eligible.
- The fifth failure is log-eligible and establishes the throttled phase for later attempts.
- A subsequent attempt is suppressed before two minutes have elapsed since the last logged failure.
- A failure becomes eligible at the two-minute boundary.
- A continuing streak uses the hourly interval after one hour.
- `record_success` returns the completed count and duration and resets the policy.
- A healthy `record_success` returns `None`.
- Passing `logged = false` does not move the last-logged timestamp.

The upstream source contains the module's unit-test declaration in the same Rust module. Integration tests in OpenFrame OSS Tenant should treat the upstream implementation as the source of truth and avoid depending on private helper details such as `log_interval`.

## Summary

Utils Failure Log Backoff is a focused diagnostic-volume control used by the OpenFrame client. It records consecutive failures, logs every early failure, then applies two-minute and hourly intervals as the failure persists. It never changes retry timing, uses monotonic elapsed time, reports recovery immediately, and resets cleanly after success. Its runtime implementation comes from the OpenFrame OSS Library's `openframe_agent_lib` artifact rather than from tenant-specific service code.
