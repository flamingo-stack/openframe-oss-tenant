# Os Updates Report Run Manager

The Os Updates Report Run Manager is the client-side scheduler for operating-system update inventory reports. It runs in the OpenFrame client supplied by the OpenFrame OSS Library, reads platform-specific update information, derives a report, and publishes that report through the NATS-backed update-report publisher.

The module is intentionally asynchronous and defensive. It delays the first scan, prevents overlapping reads, limits both platform reads and message publication, retries transient failures, and stops when the current operating system does not support update reporting.

The implementation is provided by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. The source file is available at [report_run_manager.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_updates/report_run_manager.rs).

## Responsibilities

The Os Updates Report Run Manager has five primary responsibilities:

1. Start a background Tokio task without blocking client startup.
2. Read a Windows update inventory and its manageability assessment on a dedicated operating-system reader thread.
3. Convert the inventory and manageability result into the report payload.
4. Publish the payload with a bounded timeout.
5. Schedule the next attempt according to success, failure, and inventory readability.

It does not itself implement Windows Update inspection, report construction, or transport details. Those concerns are delegated to the platform reader, report builder, and `OsUpdatesReportPublisher`.

## Module Position

This module sits between platform discovery and report delivery:

```mermaid
flowchart LR
    ClientStart["OpenFrame Client Startup"] --> Manager["Os Updates Report Run Manager"]
    Manager --> Reader["Platform OS Updates Reader"]
    Reader --> Inventory["Windows Inventory"]
    Inventory --> Report["OS Updates Report Builder"]
    Report --> Publisher["Os Updates Report Publisher"]
    Publisher --> Nats["NATS Message Transport"]
```

The supplied module tree places this component under the OpenFrame client service layer, beside the following related responsibilities:

- `platform-os-updates` supplies the platform-level `read` operation.
- `platform-os-updates-windows-read` supplies Windows inventory collection.
- `platform-os-updates-windows-model` supplies `WindowsInventory`, `Manageability`, and manageability reasons.
- `os-updates-report` transforms inventory data into a report.
- `os-updates-report-publisher` publishes the resulting report.
- `utils-in-progress` prevents concurrent reads.
- `utils-failure-log-backoff` reduces repetitive failure logging.

These names identify modules in the provided tree; no additional local documentation links are assumed.

## Public API

### `OsUpdatesReportRunManager`

Owns an `OsUpdatesReportPublisher` and provides the lifecycle entry point for periodic reporting.

### `new`

```rust
pub fn new(publisher: OsUpdatesReportPublisher) -> Self
```

Constructs a manager by storing the publisher. Construction does not perform I/O, create a thread, or start scheduling.

### `start`

```rust
pub fn start(&self)
```

Logs that the manager is starting and spawns the asynchronous run loop. The method returns immediately; all subsequent delays, reads, and publications occur in the spawned Tokio task.

## Runtime Configuration

The implementation uses fixed timing constants rather than externally supplied configuration:

| Setting | Duration | Purpose |
| --- | ---: | --- |
| First delay | 120 seconds | Wait after startup before the first scan. |
| Regular interval | 3,600 seconds | Wait between settled reports. |
| Retry delay | 900 seconds | Retry after an unsuccessful or incomplete attempt. |
| Read limit | 300 seconds | Bound the platform inventory read. |
| Publish timeout | 30 seconds | Bound report publication and detect a disconnected NATS path. |

The schedule is represented by `ReportTiming`, which keeps the first, regular, retry, and read-limit durations together for the run loop and its testable helper functions.

## End-To-End Processing

Each loop iteration follows this sequence:

1. Sleep for the current delay.
2. Check whether a previous read is still active.
3. Spawn the platform read on a named `os-updates-read` thread.
4. Wait for the reader result, enforcing the five-minute read limit.
5. Stop permanently if the platform returns no update source.
6. Log a changed manageability state once.
7. Build a report from the inventory and manageability result.
8. Publish it with a 30-second timeout.
9. Select the regular or retry delay for the next iteration.

```mermaid
sequenceDiagram
    participant Manager as Os Updates Report Run Manager
    participant Reader as Platform Reader
    participant Builder as Report Builder
    participant Publisher as Report Publisher
    Manager->>Manager: Sleep until the scheduled attempt
    Manager->>Reader: Start bounded inventory read
    Reader-->>Manager: Inventory and manageability
    Manager->>Builder: Build report from inventory
    Builder-->>Manager: Report payload
    Manager->>Publisher: Publish with timeout
    Publisher-->>Manager: Success or failure
    Manager->>Manager: Select regular or retry delay
```

## Read Isolation And Timeout Handling

The `read` helper protects the platform reader from overlap:

- It checks `InProgress::view()` before starting.
- If another read is active, it returns an error instead of starting a second reader.
- It marks the operation active with `InProgress::begin()`.
- It creates a one-shot channel for the reader result.
- It executes the synchronous source function on a dedicated thread.
- The reader drops its in-progress guard before sending the result.
- Tokio waits for the channel with the configured read limit.

This arrangement keeps a potentially blocking operating-system API away from the asynchronous runtime while still allowing the manager to enforce a deadline.

```mermaid
flowchart TD
    Check["Check InProgress state"] --> Active{"Previous read active?"}
    Active -->|"Yes"| ReadError["Return overlap error"]
    Active -->|"No"| Thread["Spawn os-updates-read thread"]
    Thread --> Source["Call platform source"]
    Source --> Channel["Send result through one-shot channel"]
    Channel --> Limit{"Read completes within five minutes?"}
    Limit -->|"Yes"| Continue["Continue to report creation"]
    Limit -->|"No"| Timeout["Return read timeout error"]
```

If thread creation fails, the error is enriched with the context `spawn the reader thread`. If the receiver ends before a result arrives, the operation fails with a reader-ended-early error. A timeout or read error does not terminate the manager; it moves to the retry path.

## Scheduling State Machine

The run loop tracks `unsettled`, which records whether the previous attempt needs a retry. The `next_delay` helper applies these rules:

- A successful settled report uses the regular one-hour interval.
- A failed read or failed publication uses the 15-minute retry delay.
- The first successful retry returns to the regular interval.
- A successful publication with an unreadable inventory remains on the retry cadence, because the report cannot be considered fully settled.

The helper uses `std::mem::replace` to consume the prior unsettled state and prepare the state for the next iteration. This makes a retry one-shot: once a retry succeeds, the following schedule returns to the normal interval unless the inventory remains unreadable.

```mermaid
stateDiagram-v2
    [*] --> InitialWait
    InitialWait --> Reading: 120 seconds elapsed
    Reading --> RetryWait: Read fails
    Reading --> Unsupported: Source returns no data
    Reading --> Publishing: Inventory is available
    Publishing --> RetryWait: Publish fails or times out
    Publishing --> RegularWait: Publish succeeds and data is settled
    Publishing --> RetryWait: Publish succeeds but inventory is unreadable
    RetryWait --> Reading: 900 seconds elapsed
    RegularWait --> Reading: 3600 seconds elapsed
    Unsupported --> [*]
```

## Manageability Reporting

The manager remembers the last manageability value in `logged_manageability`. It logs only when that value changes, avoiding repeated diagnostic messages on every hourly report.

For manageable devices, it records that operating-system updates are manageable. For non-manageable devices, it includes:

- The reasons reported by the platform model.
- System facts.
- Management signals.
- Write-filter facts.
- BitLocker facts.

The `Unreadable` reason has special scheduling behavior. A report may still be published, but the manager treats the result as unsettled and retries sooner. This distinguishes a successfully transmitted report from a report whose underlying update inventory is complete and readable.

## Publication Boundary

The `publish` helper builds the report by calling `report(inventory, manageability)` and passes it to `OsUpdatesReportPublisher::publish`. The publication future is wrapped in a 30-second timeout.

A timeout is reported as an error stating that NATS may be disconnected. The run loop then applies the same failure handling used for other publication errors:

- Record the failure in `FailureLogBackoff`.
- Emit a warning only when the backoff permits it.
- Schedule a retry after 15 minutes.

When publication resumes successfully, the manager records the recovered failure period and logs that delivery is working again.

## Failure And Recovery Behavior

| Condition | Immediate behavior | Next action |
| --- | --- | --- |
| Previous read is active | Reject the new read | Retry on the retry cadence |
| Reader thread cannot start | Return contextual error | Retry |
| Reader exceeds five minutes | Return timeout error | Retry |
| Reader ends without a result | Return channel error | Retry |
| Platform has no update source | Log unsupported platform | Stop the run loop |
| Report publication exceeds 30 seconds | Treat as transport failure | Retry and back off logs |
| Report publication fails | Record failure and warn according to backoff | Retry |
| Publication succeeds | Record recovery if needed | Use regular interval unless unreadable |
| Manageability changes | Emit a new diagnostic entry | Continue normally |

The unsupported-platform case is intentionally terminal for this manager. It means the source returned `None`, not that a transient read failed. By contrast, errors from reading or publishing keep the loop alive for later recovery.

## Concurrency And Ownership

The manager stores the publisher by value and clones it into the spawned task. This allows `start` to borrow the manager briefly while the long-lived task owns the publisher independently.

The run loop requires the platform source to be cloneable, sendable, and static because each read invocation is moved into a newly created thread. The read result crosses back into Tokio through a one-shot channel. The `InProgress` guard is released inside the reader thread before the result is sent, ensuring the next read can begin only after the previous source call has finished.

No explicit cancellation handle is exposed by `start`. The task continues until the source is unsupported or the surrounding Tokio runtime shuts down.

## Observability

The module emits structured tracing events at the following points:

- Startup of the run manager.
- Unsupported operating-system reporting.
- Read failures.
- Changes in manageability.
- Publication failures, subject to failure-log backoff.
- Recovery after a period of publication failures.

The failure backoff affects log volume, not retry behavior. Failed operations continue to schedule retries even when a particular warning is suppressed.

## Testing Considerations

The source file declares a sibling test module, `report_run_manager_tests.rs`, behind the test configuration flag. The internal `run`, `read`, `publish`, and `next_delay` functions are structured so timing, source outcomes, overlap handling, and publication failures can be exercised without changing the public manager API.

Important test scenarios include:

- The first attempt waits for the initial delay.
- A successful settled report schedules the regular interval.
- A failed read schedules a retry.
- A failed publication schedules a retry.
- A successful retry returns to the regular interval.
- An unreadable inventory remains on the retry cadence.
- A source returning `None` stops further work.
- An active `InProgress` read prevents overlap.
- Reader and publisher timeouts become errors.
- Manageability details are logged only when the state changes.

## Operational Summary

At runtime, the Os Updates Report Run Manager is a low-frequency background reporter rather than an update installer. It gathers local operating-system update state, reports whether that state is manageable, and forwards the resulting snapshot to the server-side reporting path. Its safeguards isolate blocking platform calls, bound external operations, reduce duplicate logs, and maintain periodic recovery attempts when either local inspection or remote delivery is temporarily unavailable.
