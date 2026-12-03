# Utils Failure Log Backoff

The Utils Failure Log Backoff module is a small, stateful Rust utility from the OpenFrame client core library. It reduces repetitive failure-log volume while leaving the caller's retry cadence unchanged. The module emits every failure at the beginning of a failure streak, throttles logging to once every two minutes after five failures, and slows long-running failure logging to once per hour after one hour of continuous failure.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs as part of the OpenFrame client used by OpenFrame OSS Tenant. Its source is available in [failure_log_backoff.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/failure_log_backoff.rs).

## Purpose And Scope

Utils Failure Log Backoff separates two concerns:

- **Attempt scheduling:** owned by the caller and unaffected by this utility.
- **Failure-log emission:** controlled by `should_log` so repeated failures do not flood logs.

The utility is intended for a retrying or polling operation that can call `should_log` before an attempt, then call `record_failure` after a failed attempt and `record_success` after recovery. It tracks only the current in-memory failure streak; it does not persist state across process restarts.

## Ownership And Runtime Context

The module belongs to the `openframe-client-core` module in the OpenFrame OSS Library. OpenFrame OSS Tenant consumes the client library at the pinned `openframe_agent_lib` version `v0.0.5`, as recorded in the repository ecosystem metadata.

At runtime, the utility is infrastructure for client services that need to report failures without changing their operational retry behavior. It is not an HTTP client, message publisher, scheduler, or persistence layer. It makes a local decision about whether a failure should be logged.

```mermaid
flowchart LR
    Caller["Retrying Client Operation"] --> Decision["FailureLogBackoff::should_log"]
    Decision --> Attempt["Caller Performs Attempt"]
    Attempt --> Failure["Failure"]
    Attempt --> Success["Success"]
    Failure --> RecordFailure["record_failure(logged)"]
    RecordFailure --> Decision
    Success --> RecordSuccess["record_success()"]
    RecordSuccess --> Reset["Reset Failure Streak"]
```

## Architecture Overview

Utils Failure Log Backoff has one public state object and four public operations:

| Component | Responsibility |
| --- | --- |
| `FailureLogBackoff` | Stores the current consecutive-failure state. |
| `new` | Creates an empty backoff state. |
| `should_log` | Decides whether the next attempt's failure log may be emitted. |
| `record_failure` | Extends the failure streak and records whether a log was emitted. |
| `record_success` | Reports and clears a completed failure streak. |

The private `log_interval` function converts the failure count and elapsed failure duration into a logging policy. It returns no interval while failures are still being logged individually, a two-minute interval during a shorter ongoing failure, or a one-hour interval during a long-standing failure.

```mermaid
flowchart TD
    State["FailureLogBackoff state"] --> Count["failures"]
    State --> First["first_failure"]
    State --> Last["last_logged"]
    Count --> Policy["log_interval policy"]
    First --> Duration["Elapsed failure duration"]
    Duration --> Policy
    Last --> Decision["should_log decision"]
    Policy --> Decision
    Decision --> Emit["Emit failure log"]
    Decision --> Suppress["Suppress duplicate log"]
```

## State Model

The state consists of three fields:

- `failures: u64` counts consecutive failures in the current streak.
- `first_failure: Option<Instant>` records when the current streak began.
- `last_logged: Option<Instant>` records when the most recent failure log was emitted.

`Instant` is used instead of wall-clock time, so elapsed-time comparisons are monotonic and are not affected by system clock adjustments. The state is reset by `record_success` and is initially empty after `new` or `Default::default`.

### State Invariants

The implementation maintains these practical invariants:

1. A zero-failure state has no failure start time and no last-log time.
2. Once a failure is recorded, `first_failure` remains set until success resets the object.
3. `last_logged` is updated only when the caller says the failure was actually logged.
4. A suppressed failure still increments `failures` and contributes to the duration of the streak.
5. A success always clears the complete state, whether or not a failure log was recently emitted.

## Logging Policy

The policy is defined by four constants:

| Condition | Logging behavior |
| --- | --- |
| Fewer than five consecutive failures | Log every failure. |
| At least five failures and failing for less than one hour | Log at most once every two minutes. |
| At least five failures and failing for one hour or longer | Log at most once every hour. |
| Any successful attempt | Report recovery immediately through the caller's success handling, then reset the policy. |

The threshold is based on the number of consecutive failures and the long-running threshold is based on elapsed time since the first failure. The hourly phase does not require a separate counter: once the failure duration reaches one hour, `log_interval` returns the one-hour interval.

```mermaid
flowchart TD
    Start["Evaluate next attempt"] --> Early{{"Fewer than five failures?"}}
    Early -->|"Yes"| Every["Log every failure"]
    Early -->|"No"| Long{{"Failing for at least one hour?"}}
    Long -->|"No"| TwoMinutes["Log only every two minutes"]
    Long -->|"Yes"| Hourly["Log only every hour"]
```

## Operation Lifecycle

A caller should make the logging decision before the attempt, as required by the `should_log` contract. After the attempt completes, the caller supplies the result to the appropriate state transition.

### Failure Path

1. Call `should_log` before attempting the operation.
2. Use the returned Boolean to decide whether the failure message is emitted if the attempt fails.
3. Call `record_failure` with `logged` set to the actual emission result.
4. Use the returned `u64` streak length for diagnostics, metrics, or contextual messages if needed.

The `logged` argument must describe what happened, not what the caller intended to happen. Passing `true` advances `last_logged`; passing `false` preserves the previous log timestamp while still advancing the failure count.

### Recovery Path

When an attempt succeeds, call `record_success`. The method returns `Some((failures, duration))` when a failure streak existed. The tuple contains the number of consecutive failures and the total duration from the first failure to recovery. It returns `None` when the operation was already healthy and there was no streak to close.

After producing the optional result, `record_success` replaces the object with a new empty state. The next failure therefore begins a fresh logging policy.

```mermaid
sequenceDiagram
    participant Caller as Client Operation
    participant Backoff as FailureLogBackoff
    participant Logger as Log Sink
    Caller->>Backoff: should_log()
    Backoff-->>Caller: true or false
    Caller->>Caller: Perform attempt
    alt Attempt fails
        Caller->>Logger: Emit failure when permitted
        Caller->>Backoff: record_failure(logged)
        Backoff-->>Caller: Current streak length
    else Attempt succeeds
        Caller->>Backoff: record_success()
        Backoff-->>Caller: Optional streak summary
        Backoff->>Backoff: Reset state
    end
```

## Public API Reference

### `FailureLogBackoff::new`

Creates a new backoff controller with no recorded failures. The failure count is zero and both timestamps are unset.

### `FailureLogBackoff::should_log`

Returns `true` when the current attempt's failure log should be emitted and `false` when the attempt falls inside the active throttle interval.

The method is intentionally read-only. It does not increment the failure count and does not update `last_logged`. This allows the caller to decide before an attempt and lets `record_failure` record the actual outcome afterward.

For an uninitialized state, or before a first failure has established both timestamps, the method returns `true`. This ensures the first observable failure is not silently suppressed.

### `FailureLogBackoff::record_failure`

Accepts `logged: bool` and returns the new consecutive-failure count.

The method always increments the streak and initializes `first_failure` when necessary. It updates `last_logged` only if `logged` is `true`. Consequently, suppressed failures do not postpone the next permitted log.

### `FailureLogBackoff::record_success`

Returns `Some((failure_count, failing_duration))` when success closes a failure streak, otherwise `None`. It then resets the object to the same state produced by `new`.

The duration is measured with `Instant::elapsed`, so it represents monotonic elapsed time rather than a wall-clock timestamp.

### `Default`

`Default` delegates to `new`, allowing the utility to be constructed through standard Rust defaulting patterns without changing its initial behavior.

## Example Integration Pattern

The following example illustrates the intended call order. The retry delay itself is deliberately outside the utility.

```rust
let mut backoff = FailureLogBackoff::new();

loop {
    let may_log_failure = backoff.should_log();
    let result = perform_operation();

    match result {
        Ok(value) => {
            if let Some((failures, duration)) = backoff.record_success() {
                report_recovery(failures, duration);
            }
            use_value(value);
        }
        Err(error) => {
            if may_log_failure {
                log_failure(&error);
            }
            let streak = backoff.record_failure(may_log_failure);
            record_failure_count(streak);
        }
    }

    wait_for_next_retry();
}
```

The example is a usage pattern rather than a repository route or configuration contract. The actual caller determines how attempts are made, how retries are delayed, and how logs are formatted.

## Data Flow And Timing Semantics

The timing decision depends on two elapsed durations:

- `first_failure.elapsed()` determines whether the streak has reached the one-hour slow phase.
- `last_logged.elapsed()` determines whether the current two-minute or one-hour interval has expired.

A failure that is suppressed does not update `last_logged`. If the caller continues attempting rapidly, the next permitted log occurs when the interval measured from the last emitted log expires. Once an allowed log is emitted and recorded, the interval starts again from that emission.

```mermaid
flowchart LR
    FailureEvent["Failure event"] --> FailureCount["Increment failure count"]
    FailureCount --> FirstClock["Measure from first failure"]
    FailureCount --> LastClock["Measure from last emitted log"]
    FirstClock --> Phase["Select policy phase"]
    LastClock --> Interval["Check active interval"]
    Phase --> Interval
    Interval --> Allowed{{"Interval expired?"}}
    Allowed -->|"Yes"| Logged["Emit and record log"]
    Allowed -->|"No"| Deferred["Suppress this failure log"]
```

## Integration Considerations

### Logging Behavior

The utility throttles log emission only. It does not store error details, format messages, publish telemetry, or retry the failed operation. Callers remain responsible for retaining enough context to make a throttled log useful.

### Recovery Reporting

Recovery is represented by the `Some` result from `record_success`. A caller can use the streak count and duration to emit a recovery message, metric, or event immediately. Calling `record_success` is also required to prevent a resolved incident from affecting a future, unrelated failure streak.

### Concurrency

`FailureLogBackoff` uses ordinary mutable fields and exposes `&mut self` for state-changing methods. It is designed to be owned by one operation or protected by the caller when shared across execution contexts. The type itself does not provide synchronization.

### Process Lifetime

Because timestamps are held as `Instant` values and no persistence methods exist, the policy begins from an empty state after process restart. This is appropriate for suppressing duplicate logs during a live failure streak, not for enforcing a cross-process or cross-restart rate limit.

### Boundary Conditions

The comparisons are intentionally precise:

- Failure counts `0` through `4` use per-failure logging.
- Failure count `5` activates throttling, subject to elapsed failure duration.
- A failure duration below one hour uses the two-minute interval.
- A duration of one hour or more uses the hourly interval.
- An interval is considered available when elapsed time is greater than or equal to the configured interval.

## Testing And Verification Focus

The source includes a colocated test module at `failure_log_backoff_tests.rs`. Tests for this module should verify behavior rather than implementation details, especially:

- The initial state logs.
- The first four failures are eligible for logging.
- The fifth failure begins throttling.
- A suppressed failure does not update the last-emitted timestamp.
- A logged failure restarts the active throttle interval.
- The policy changes from two minutes to one hour after one hour of continuous failure.
- `record_success` returns the completed streak and resets the state.
- `record_success` returns `None` when no failure has occurred.
- The default constructor matches `new`.

## Failure Modes And Operational Guidance

Utils Failure Log Backoff is intentionally conservative at the start of a failure streak: early failures remain visible. During a persistent outage, operators should expect fewer repeated messages rather than fewer attempts by the client. A missing failure log after throttling is therefore not evidence that the caller stopped trying.

When diagnosing behavior, inspect both the caller's retry loop and its `logged` argument. If the caller passes `false` even after emitting a message, `last_logged` will not advance and the next decision may allow another log earlier than expected. Conversely, if the caller passes `true` without emitting, the utility will delay subsequent logs based on a log that did not actually reach the sink.

## Summary

Utils Failure Log Backoff provides a focused, in-memory policy for reducing repeated failure logs:

- Every early failure is eligible for logging.
- Five or more failures switch the streak to a two-minute logging interval.
- A failure lasting at least one hour switches to an hourly interval.
- Retry timing remains the caller's responsibility.
- Success reports the completed streak and immediately resets the state.

This small utility supports reliable client diagnostics without allowing a persistent failure to overwhelm operational logs.
