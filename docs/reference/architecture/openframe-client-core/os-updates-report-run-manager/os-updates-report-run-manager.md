# Os Updates Report Run Manager

The Os Updates Report Run Manager is the periodic orchestration component for operating-system update reporting in the OpenFrame client. It schedules inventory reads, prevents overlapping reads, converts platform data into a machine report, and delivers that report through NATS.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is used by this repository's OpenFrame client. The source file is [report_run_manager.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_updates/report_run_manager.rs).

## Purpose And Scope

The manager owns the run loop around OS update reporting. It does not itself implement Windows Update discovery or NATS serialization. Instead, it coordinates these responsibilities:

- Delaying the first report until the client has been running for two minutes.
- Reading OS update information without blocking the asynchronous runtime.
- Enforcing a five-minute read deadline and a thirty-second publish deadline.
- Publishing a report hourly after a successful, usable read.
- Retrying failed reads and publishes after fifteen minutes.
- Stopping when the platform abstraction reports that OS updates are unsupported.
- Logging changes in manageability only when the manageability result changes.
- Avoiding concurrent inventory reads and limiting repeated failure logs.

The component is therefore a scheduler and reliability boundary, not an update installer. It observes update state and reports it; it does not apply updates.

## Position In The Client

The manager is part of the OpenFrame client service layer. Its immediate collaborators are the OS update platform adapter, the report builder, and the report publisher.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> Manager["Os Updates Report Run Manager"]
    Manager --> Platform["OS Updates Platform Adapter"]
    Platform --> Inventory["Windows Inventory"]
    Manager --> Report["OS Updates Report Builder"]
    Report --> Message["Machine OS Updates Message"]
    Manager --> Publisher["OS Updates Report Publisher"]
    Publisher --> Nats["NATS Message Publisher"]
    Nats --> Backend["OpenFrame Backend"]
```

The implementation is one child module of the `openframe-client-core` library. Related client services, such as the OS updates report publisher and the OS updates report builder, provide the adjacent transformation and delivery stages. Their exact implementation details remain in the OpenFrame OSS Library source referenced by the module tree.

## Main Components

### Os Updates Report Run Manager

`OsUpdatesReportRunManager` stores an `OsUpdatesReportPublisher`. Its constructor, `new`, injects that publisher. Its `start` method logs startup and launches the asynchronous run loop with the platform OS update reader and fixed timing values.

The manager's internal loop maintains four pieces of state:

- An `InProgress` guard for detecting an unfinished inventory read.
- A `FailureLogBackoff` instance for reducing repeated publish-failure warnings.
- The last logged `Manageability` value.
- Whether the previous attempt was unsettled, which determines retry versus normal interval scheduling.

### Platform OS Update Reader

The platform adapter supplies an optional pair consisting of `WindowsInventory` and `Manageability`. On Windows, inventory collection gathers system facts, applicable updates, scan dates, update history, reboot signals, management signals, Defender facts, BitLocker facts, and write-filter facts. The manageability gate evaluates those facts and can return reasons such as unsupported edition or version, Windows Server Update Services policy, Group Policy, mobile-device management, Configuration Manager, disabled update services, write filters, or BitLocker pre-boot input protection.

The manager treats `None` as a normal indication that OS update reporting is not supported on the current operating system and exits the loop without retrying.

### Report Builder

The report builder converts inventory and manageability into `MachineOsUpdatesMessage`. The resulting message includes the report timestamp, Windows platform, architecture, OS version, build, product name, authorization mode, and manageability. Update state is included only when the device is manageable and the required system facts are available.

### Os Updates Report Publisher

The publisher obtains the machine identifier from the agent configuration service and publishes to a machine-specific OS update subject. It serializes the report, checks the NATS payload limit, and removes the update item list when necessary while retaining a `TooLarge` confidence marker. Delivery uses an acknowledged NATS publish, so the run manager can treat acknowledgement failure or timeout as an unsuccessful report attempt.

## Timing And Retry Policy

The manager uses the following fixed timing values:

| Setting | Duration | Meaning |
| --- | ---: | --- |
| First delay | 2 minutes | Delay before the first inventory read. |
| Normal interval | 1 hour | Delay after a settled successful report. |
| Retry delay | 15 minutes | Delay after a read or publish failure, or after an unreadable result. |
| Read limit | 5 minutes | Maximum time allowed for the inventory reader thread to answer. |
| Publish timeout | 30 seconds | Maximum time allowed for the publisher to complete. |

A successful report normally schedules the next run one hour later. If the successful result is marked unreadable, the manager uses the retry delay instead, because the report was delivered but the source data is not sufficiently reliable for normal cadence.

```mermaid
stateDiagram-v2
    [*] --> WaitingFirstRun
    WaitingFirstRun --> Reading: "2 minute delay"
    Reading --> Unsupported: "reader returns None"
    Reading --> ReadFailure: "read error or 5 minute timeout"
    Reading --> Publishing: "inventory and manageability returned"
    Publishing --> Published: "acknowledged within 30 seconds"
    Publishing --> PublishFailure: "publish error or timeout"
    Published --> WaitingHourly: "settled and readable"
    Published --> WaitingRetry: "delivered but unreadable"
    ReadFailure --> WaitingRetry: "15 minute retry"
    PublishFailure --> WaitingRetry: "15 minute retry"
    WaitingRetry --> Reading: "retry delay elapsed"
    WaitingHourly --> Reading: "1 hour interval elapsed"
    Unsupported --> [*]
```

The `next_delay` helper preserves a simple retry state machine. A settled result, or the first successful attempt after an unsettled attempt, returns to the normal interval. Otherwise, the next delay is the retry interval.

## Inventory Read Lifecycle

Inventory reads are synchronous platform operations, but the manager runs them on a named OS thread called `os-updates-read`. This keeps potentially slow platform calls away from the Tokio runtime thread.

Before starting a read, the manager checks the `InProgress` guard. If a previous read remains active, the new attempt fails rather than starting a second platform scan. When the reader thread finishes, it drops its guard and sends the optional result through a Tokio one-shot channel. The asynchronous side waits for the channel with the five-minute deadline.

```mermaid
sequenceDiagram
    participant Orchestrator as "Run Orchestrator"
    participant Guard as "In Progress Guard"
    participant ReaderThread as "OS Updates Read Thread"
    participant Adapter as "Platform Adapter"
    participant Builder as "Report Builder"
    participant Publisher as "Report Publisher"

    Orchestrator->>Guard: Check for active read
    alt Read already active
        Guard-->>Orchestrator: Report an error
    else No active read
        Orchestrator->>Guard: Begin read
        Orchestrator->>ReaderThread: Spawn named reader thread
        ReaderThread->>Adapter: Read platform inventory
        Adapter-->>ReaderThread: Optional inventory and manageability
        ReaderThread->>Guard: Release read guard
        ReaderThread-->>Orchestrator: Send result through one-shot channel
        Orchestrator->>Builder: Build machine OS updates message
        Builder-->>Orchestrator: Return report message
        Orchestrator->>Publisher: Publish with 30 second timeout
        Publisher-->>Orchestrator: Acknowledgement or error
    end
```

If the reader thread cannot be spawned, ends without sending a result, or exceeds the read deadline, the attempt is recorded as a read failure. The loop logs the failure and schedules a retry.

## Report Construction And Delivery

After a successful read, the manager logs the current manageability status when it differs from the previously logged value. A manageable device produces an informational message stating that OS updates are manageable. A non-manageable device logs the reasons and relevant inventory categories to help diagnose the condition.

The manager then calls the report builder and publisher in sequence:

1. `report` maps the inventory to `MachineOsUpdatesMessage`.
2. The publisher resolves the machine identifier.
3. The publisher creates the machine-specific OS update subject.
4. The serialized payload is compared with the NATS payload limit.
5. Oversized update lists are omitted and marked with reduced list confidence.
6. The publisher performs an acknowledged NATS publish.
7. The manager records success or schedules a retry.

```mermaid
flowchart TD
    ReadResult["Inventory And Manageability"] --> ManageabilityLog["Log Manageability If Changed"]
    ManageabilityLog --> Build["Build Machine OS Updates Message"]
    Build --> SizeCheck{"Payload Within Limit?"}
    SizeCheck -->|"Yes"| AckPublish["Acknowledged NATS Publish"]
    SizeCheck -->|"No"| Trim["Omit Update List And Mark Too Large"]
    Trim --> AckPublish
    AckPublish -->|"Success"| Schedule["Schedule Next Run"]
    AckPublish -->|"Failure Or Timeout"| Retry["Schedule Retry"]
```

## Manageability Semantics

Manageability is distinct from whether update information can be read. The platform layer may collect inventory successfully while determining that the device should not be managed by the client. In that case, the report still carries manageability and device facts, but the report builder omits the active update state.

The manager also distinguishes a specifically unreadable manageability result. A report with an unreadable reason can still be delivered, but it uses the retry cadence rather than waiting an hour. This gives the client an opportunity to recover from a transient or incomplete platform read.

## Failure Handling And Observability

### Read Failures

Read failures include an active prior read, inability to create the reader thread, a reader that ends early, and a reader that exceeds five minutes. These failures do not terminate the manager. They produce an error log and a fifteen-minute retry.

### Publish Failures

Publish failures include serialization or configuration errors returned by the publisher, NATS delivery errors, and the thirty-second publish timeout. The manager uses `FailureLogBackoff` so repeated failures do not flood the logs. When delivery succeeds after one or more failures, it records a recovery message with the failure duration.

### Unsupported Platforms

An absent platform result is treated as a terminal, expected condition. The manager logs that OS updates are not reported on the current operating system and exits its task.

### Manageability Changes

Manageability is logged only when its value changes. This avoids repeating the same diagnostic inventory on every hourly run while still exposing transitions, such as a device becoming manageable or acquiring a new blocking reason.

## Concurrency And Runtime Boundaries

The manager combines Tokio and standard-thread primitives deliberately:

- The outer schedule and timeouts run in Tokio.
- The platform read runs on a dedicated standard thread.
- A one-shot channel transfers the read result back to the asynchronous task.
- `InProgress` prevents overlapping reads.
- The publisher remains asynchronous and is bounded by a timeout.

This arrangement protects the client runtime from blocking operating-system APIs while also preventing unbounded accumulation of reader threads when a platform call becomes slow.

## Startup Contract

Calling `OsUpdatesReportRunManager::start` is non-blocking. It logs that the manager is starting and spawns the internal task. The caller does not receive a join handle from `start`; lifecycle ownership is therefore held by the Tokio task and the surrounding client runtime.

The manager depends on an already configured `OsUpdatesReportPublisher`. Machine identity and NATS connectivity are resolved when a report is published, rather than during manager construction.

## Operational Summary

For maintainers diagnosing this module, inspect the stages in this order:

1. Confirm that `start` is called by the client runtime.
2. Check whether the first two-minute delay has elapsed.
3. Check read-thread timeout and active-read errors.
4. Inspect manageability reasons when reports contain no update state.
5. Check payload-size warnings for reports whose update lists were removed.
6. Check NATS acknowledgement and publish-timeout errors.
7. Compare retry cadence with the one-hour normal interval.

The authoritative implementation and its colocated tests are in the OpenFrame OSS Library source file linked above. This repository consumes that library implementation through the OpenFrame client artifact rather than reimplementing the run manager locally.
