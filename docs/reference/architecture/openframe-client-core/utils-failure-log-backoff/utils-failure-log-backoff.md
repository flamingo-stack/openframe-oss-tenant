# Utils Failure Log Backoff

The Utils Failure Log Backoff module provides an in-memory policy for reducing duplicate failure logs while leaving the caller's retry cadence unchanged. It tracks a consecutive failure streak, determines whether the current attempt should emit a log, records whether a failure was actually logged, and reports the completed streak when service recovers.

The module is implemented in the OpenFrame client core library and runs as part of the client processes shipped by OpenFrame OSS Tenant. Its implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library.

## Source And Runtime Context

- **Library:** OpenFrame OSS Library
- **Artifact:** `openframe_agent_lib`
- **Pinned tenant dependency:** `v0.0.5`, as recorded in the repository ecosystem metadata
- **Source file:** [`failure_log_backoff.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/failure_log_backoff.rs)
- **Runtime location:** OpenFrame client processes that need to report repeatedly failing operations

The module is deliberately independent of transport, retry, persistence, and logging backends. A caller owns the retry loop and decides how to emit a message; `FailureLogBackoff` only supplies the emission decision and streak information.

## Responsibilities

The Utils Failure Log Backoff module has four responsibilities:

1. Track the length and start time of the current consecutive failure streak.
2. Decide whether a failure attempt is eligible for a log before the attempt runs.
3. Track the timestamp of the most recent emitted failure log.
4. End and summarize the streak when a success occurs.

It does not perform the operation being retried, sleep between attempts, schedule retries, write log files, publish messages, or persist state across process restarts.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Retrying Caller"] --> Decision["should_log()"]
    Decision --> Attempt["Operation Attempt"]
    Attempt --> Outcome{"Success?"}
    Outcome -->|"No"| Failure["record_failure(logged)"]
    Failure --> State["FailureLogBackoff State"]
    State --> Decision
    Outcome -->|"Yes"| Success["record_success()"]
    Success --> Report["Optional Recovery Log"]
    Success --> Reset["Fresh Backoff State"]
```

The caller invokes `should_log` before an attempt. After the attempt fails, it passes the decision outcome to `record_failure`. After the attempt succeeds, it calls `record_success`; the returned streak summary can be used to emit an immediate recovery message.

## Core Data Model

`FailureLogBackoff` contains three fields:

| Field | Meaning | Lifecycle |
| --- | --- | --- |
| `failures: u64` | Number of failures in the current consecutive streak | Incremented by `record_failure`; reset after success |
| `first_failure: Option<Instant>` | Monotonic timestamp at which the current streak began | Set on the first failure; cleared after success |
| `last_logged: Option<Instant>` | Monotonic timestamp of the most recent emitted failure log | Updated only when `record_failure(true)` is called |

The implementation uses `std::time::Instant`, so elapsed-time calculations are monotonic and are not affected by wall-clock changes.

## Backoff Policy

The policy is defined by four constants:

| Constant | Value | Effect |
| --- | --- | --- |
| `LOG_EVERY_FAILURES` | `5` | The first four failures are eligible for logging on every attempt |
| `THROTTLED_INTERVAL` | `2 minutes` | Repeated failures are eligible at most once per two minutes before the slow phase |
| `SLOW_AFTER` | `1 hour` | Boundary at which the long-standing failure phase begins |
| `SLOW_INTERVAL` | `1 hour` | Repeated failures are eligible at most once per hour after the slow phase begins |

The effective policy is:

| Failure streak and duration | `should_log` behavior |
| --- | --- |
| Fewer than five failures | Return `true` for every attempt |
| At least five failures and failing for less than one hour | Return `true` only when the last emitted failure log is at least two minutes old |
| At least five failures and failing for one hour or longer | Return `true` only when the last emitted failure log is at least one hour old |

The interval is calculated from the beginning of the current streak. The policy throttles logging only; it never changes the caller's attempt frequency.

## Component Interaction

```mermaid
sequenceDiagram
    participant Caller as Retrying Caller
    participant Backoff as FailureLogBackoff
    participant Op as Operation
    participant Log as Log Sink
    Caller->>Backoff: should_log()
    Backoff-->>Caller: true or false
    Caller->>Op: attempt operation
    Op-->>Caller: success or failure
    alt failure
        Caller->>Backoff: record_failure(logged)
        Backoff-->>Caller: streak length
        opt logging was allowed
            Caller->>Log: emit failure log
        end
    else success
        Caller->>Backoff: record_success()
        Backoff-->>Caller: completed streak or None
        opt completed streak exists
            Caller->>Log: emit recovery summary
        end
    end
```

The `logged` argument is important. The backoff state records `last_logged` only when the caller confirms that a failure log was emitted. A failure that was not logged must not advance the log throttle window.

## Public API

### `new()`

Creates an empty backoff state:

- `failures` is `0`.
- `first_failure` is `None`.
- `last_logged` is `None`.

A new instance returns `true` from `should_log`, because there is no prior logged failure that could require throttling.

### `should_log()`

Returns whether the current attempt's failure log should be emitted. The method is intended to be called before the operation is attempted.

The method returns `true` when either of these conditions applies:

- No failure streak or prior logged failure has been established.
- The current policy interval has elapsed since `last_logged`.

It returns `false` only after the streak reaches the throttled phase and the required interval has not elapsed.

### `record_failure(logged: bool)`

Adds one failure to the current streak and returns the new streak length.

Behavior:

1. Increment `failures`.
2. Set `first_failure` if this is the first failure in the streak.
3. If `logged` is `true`, set `last_logged` to the current monotonic time.
4. If `logged` is `false`, preserve the previous `last_logged` value.

The method does not decide whether a log should have been emitted. The caller should obtain that decision from `should_log` and pass the actual emission result to `record_failure`.

### `record_success()`

Ends the current failure streak and returns one of two results:

- `Some((failures, duration))` when a failure streak was active
- `None` when no failure had been recorded

The tuple contains the completed streak length and the elapsed time since its first failure. After producing the result, the method resets the instance to the same state as `new()`.

This reset makes the next failure a new streak and ensures that a recovered operation is not penalized by an earlier incident. The returned summary lets the caller report recovery immediately without requiring the backoff object to write the recovery log itself.

### `Default`

`FailureLogBackoff` implements `Default` by delegating to `new()`.

## State Transitions

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Failing: record_failure(false or true)
    Failing --> Failing: record_failure(false or true)
    Failing --> Healthy: record_success()
    Healthy --> Healthy: record_success() returns None
```

The state machine has no explicit enum. The presence of `first_failure` represents an active failure streak. `failures` and `last_logged` refine the behavior within that streak.

## Process Flow

```mermaid
flowchart TD
    Start["Before Operation Attempt"] --> Decide["Call should_log()"]
    Decide --> Attempt["Run Operation"]
    Attempt --> Result{"Operation Succeeds?"}
    Result -->|"Yes"| EndStreak["Call record_success()"]
    EndStreak --> Summary{"Completed Streak Returned?"}
    Summary -->|"Some"| Recovery["Emit Recovery Summary"]
    Summary -->|"None"| Ready["Ready For Next Attempt"]
    Recovery --> Ready
    Result -->|"No"| Record["Call record_failure(logged)"]
    Record --> Retry["Continue Existing Retry Cadence"]
    Retry --> Start
```

## Usage Contract

A typical integration follows this ordering:

```rust
let should_log = backoff.should_log();
let succeeded = perform_operation();

if succeeded {
    if let Some((failures, failing_for)) = backoff.record_success() {
        report_recovery(failures, failing_for);
    }
} else {
    let failures = backoff.record_failure(should_log);
    if should_log {
        report_failure(failures);
    }
}
```

The example preserves the operation's existing retry cadence. It uses the pre-attempt decision as the actual logging result, which is appropriate when log emission is synchronous and guaranteed by the caller. If emission can fail independently, pass whether the log was actually emitted rather than assuming that the decision alone means a log was written.

## Operational Characteristics

### In-Memory Scope

All state is held in the `FailureLogBackoff` instance. Restarting the client loses the failure streak and starts a fresh policy window. This is appropriate for suppressing duplicate logs during one running process, but it is not a durable incident history.

### No Retry Coupling

The module does not sleep, delay, cancel, or reschedule work. A caller may continue retrying at any cadence while using the backoff decision solely to control diagnostic output.

### Recovery Visibility

A successful attempt resets the state immediately. If a streak existed, `record_success` returns its length and duration so the caller can emit a recovery event even when intermediate failure logs were throttled.

### Monotonic Timing

Using `Instant` avoids incorrect interval calculations caused by system-clock adjustments. The returned `Duration` measures elapsed runtime time, not a wall-clock timestamp.

## Edge Cases And Invariants

- The first failure starts the timer; constructing the object does not.
- The first four failures remain eligible for logging on every attempt.
- The fifth failure enters throttled behavior only after it is recorded; the pre-attempt decision for that attempt uses the prior streak count.
- `last_logged` changes only for a failure recorded with `logged == true`.
- Calling `record_success` without an active streak returns `None` and leaves the object reset.
- Calling `record_success` after failures always clears the streak, including when no failure log was emitted.
- A new streak starts after every success, regardless of the previous streak's duration.
- The two-minute phase applies while the elapsed failure duration is below one hour; the hourly phase applies at one hour and beyond.

## Relationship To Neighboring Client Concerns

The module is a low-level utility within the OpenFrame client core. It can be composed with client services, connection managers, publishers, or health checks that need to report repeated failures, but it does not depend on those higher-level services. Logging parsers, log shipping, NATS publishing, and service retry managers remain responsible for their own data handling and delivery behavior.

When documenting an integration, describe the owning caller separately: the caller determines what constitutes an attempt and what message is emitted, while Utils Failure Log Backoff determines only whether repeated failure output is currently eligible.

## Testing Considerations

Tests for this module should verify policy boundaries and state transitions rather than real waiting where possible. The implementation's test module is colocated as `failure_log_backoff_tests.rs` in the upstream library source.

Important scenarios include:

1. A new instance allows logging.
2. The first four recorded failures remain log-eligible.
3. A logged failure updates the throttle timestamp.
4. An unlogged failure does not move the throttle timestamp.
5. The two-minute interval suppresses and later permits a log.
6. A streak lasting one hour switches to the hourly interval.
7. `record_success` returns the completed count and duration.
8. `record_success` resets the object so a later failure begins a new streak.
9. `record_success` returns `None` when no failure is active.

## Summary

Utils Failure Log Backoff is a small, deterministic policy object that protects operators from repetitive failure noise without hiding recovery or altering work execution. Its contract is centered on three calls: decide with `should_log`, account for the result with `record_failure`, and close the incident with `record_success`. The implementation is provided by OpenFrame OSS Library and consumed by the OpenFrame client runtime in OpenFrame OSS Tenant.
