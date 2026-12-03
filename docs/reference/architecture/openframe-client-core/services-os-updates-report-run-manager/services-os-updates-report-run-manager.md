# Services Os Updates Report Run Manager

The Services Os Updates Report Run Manager is the scheduling and delivery loop for Windows operating-system update inventory in the OpenFrame client. It periodically reads the local update state, converts the result into a machine OS updates message, and publishes that message through NATS.

The implementation is supplied by the OpenFrame OSS Library `openframe_agent_lib` artifact and is run by this repository's `clients/openframe-client` application. The source file is [report_run_manager.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_updates/report_run_manager.rs).

## Purpose And Scope

The manager provides a long-lived background task that:

- waits before the first inventory read so client startup can complete,
- prevents overlapping or indefinitely stuck reads,
- handles platforms that do not expose OS update reporting,
- records and logs changes in Windows update manageability,
- publishes a normalized report with acknowledgement semantics,
- retries failed reads and publications without stopping the client, and
- reduces repeated failure logging through backoff.

The module coordinates the operation but does not itself implement Windows Update inspection, message construction, or NATS transport. Those responsibilities belong to the platform reader, report builder, and report publisher respectively.

## Architecture Overview

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Manager["OsUpdatesReportRunManager"]
    Manager --> Reader["Platform OS Updates Reader"]
    Reader --> Inventory["WindowsInventory and Manageability"]
    Manager --> Report["OS Updates Report Builder"]
    Report --> Message["MachineOsUpdatesMessage"]
    Manager --> Publisher["OsUpdatesReportPublisher"]
    Publisher --> Config["Agent Configuration Service"]
    Publisher --> Nats["NATS Message Publisher"]
    Nats --> Backend["OS Updates Consumers"]
```

The manager is a thin orchestration layer. Its constructor receives an `OsUpdatesReportPublisher`; the `start` method clones that publisher and launches the asynchronous run loop. The run loop supplies the platform's OS update reader as a callback, which keeps scheduling independent from the platform-specific implementation.

## Core Components

### `OsUpdatesReportRunManager`

The manager owns one `OsUpdatesReportPublisher`. It is intentionally cheap to construct and does not perform an inventory read synchronously. Calling `start` logs startup and creates a Tokio task for the recurring loop.

### `new`

`new(publisher)` stores the publisher in the manager. Publisher construction and its dependencies are handled outside this module.

### `start`

`start()` starts the background task and returns immediately. The task is detached through `tokio::spawn`, so the caller can continue initializing other client services.

### `run`

The private `run` function owns the scheduling state:

- `InProgress` prevents a second read from starting while the previous reader is still active.
- `FailureLogBackoff` limits repetitive warning logs during a sustained failure.
- `logged_manageability` remembers the last manageability result so the detailed status is logged only when it changes.
- `unsettled` tracks whether the previous cycle failed or produced an unreadable result.
- `delay` selects the initial, normal, or retry wait.

Each iteration sleeps first, reads inventory, logs a manageability transition when needed, publishes a report, and then calculates the next delay.

## Timing And Scheduling

The loop uses the following fixed timing values:

| Timing | Duration | Meaning |
| --- | ---: | --- |
| First delay | 120 seconds | Delay before the first inventory read after startup |
| Normal interval | 3,600 seconds | One-hour delay after a settled successful cycle |
| Retry delay | 900 seconds | Fifteen-minute delay after a failed or unsettled cycle |
| Read limit | 300 seconds | Maximum time allowed for the platform reader to answer |
| Publish timeout | 30 seconds | Maximum time allowed for the publisher operation |

The normal interval is selected after a successful, settled cycle. A failure schedules a retry. After a retry succeeds, the next cycle returns to the normal interval. A successful publication is not enough to use the normal interval when manageability reports `NotManageable` with the `Unreadable` reason; that condition remains on the retry cadence so the client can try to obtain readable inventory again.

```mermaid
stateDiagram-v2
    [*] --> InitialWait
    InitialWait --> Reading: "120 seconds"
    Reading --> Publishing: "inventory available"
    Reading --> Stopped: "OS reporting unsupported"
    Reading --> RetryWait: "read error or timeout"
    Publishing --> NormalWait: "publish succeeds and result is settled"
    Publishing --> RetryWait: "publish fails"
    Publishing --> RetryWait: "result is unreadable"
    NormalWait --> Reading: "3600 seconds"
    RetryWait --> Reading: "900 seconds"
    Stopped --> [*]
```

## Read Lifecycle

The platform reader is invoked on a dedicated named thread, `os-updates-read`, rather than directly on the asynchronous runtime. This isolates potentially blocking operating-system inspection from Tokio tasks.

The read operation follows these steps:

1. The manager checks `InProgress`. If an earlier read is active, the current cycle fails instead of starting an overlapping read.
2. The manager marks a read as active and creates a Tokio one-shot channel.
3. A reader thread calls the platform source callback.
4. The thread releases the in-progress marker and sends the optional result to the Tokio task.
5. The asynchronous side waits up to five minutes for the channel.
6. A completed read returns either a `WindowsInventory` plus `Manageability` pair or no supported result.

A missing result is treated as a normal terminal condition for this task: the manager logs that OS updates are not reported on the OS and returns. A thread-spawn failure, a reader timeout, an early channel termination, or an overlapping read is treated as an error and causes a retry.

```mermaid
sequenceDiagram
    participant RunLoop as "Run Loop"
    participant Guard as "InProgress Guard"
    participant ReaderThread as "Reader Thread"
    participant PlatformReader as "Platform Reader"
    RunLoop->>Guard: Check for active read
    Guard-->>RunLoop: Permit or error
    RunLoop->>ReaderThread: Spawn os-updates-read
    ReaderThread->>PlatformReader: Read local update inventory
    PlatformReader-->>ReaderThread: Inventory or no result
    ReaderThread->>Guard: Release read marker
    ReaderThread-->>RunLoop: Send result over one-shot channel
    RunLoop->>RunLoop: Apply five-minute timeout
```

## Inventory And Report Construction

The Windows platform reader gathers the raw facts used by the report, including:

- system facts such as architecture, operating-system name, version, and build,
- applicable updates, scan timestamps, and update history,
- reboot and reboot-pending signals,
- Windows Update management signals and service state,
- Defender and BitLocker facts, and
- write-filter information when available.

The report builder converts that inventory and the calculated manageability into `MachineOsUpdatesMessage`. The message identifies the platform as Windows and carries the inventory timestamp. System facts populate architecture, OS version, build, and product name when available. A manageable device receives an update state; a device that is not manageable does not receive that state.

The resulting message includes these conceptual areas:

| Area | Content |
| --- | --- |
| Identity and timing | Report timestamp and Windows platform |
| System description | Architecture, OS version, build, and product name when readable |
| Authorization | OS update authorization state |
| Manageability | `Manageable` or `NotManageable` with reasons |
| Update state | Patch state, scan state, update list, and Windows-specific details when the inventory supports them |

## Publication Flow

`OsUpdatesReportPublisher` obtains the machine ID from the agent configuration service and builds a machine-scoped NATS subject in the form `machine.<machine-id>.<OS-updates-subject-suffix>`. It serializes the message and publishes it with acknowledgement through `NatsMessagePublisher`.

Before publishing, the publisher checks the NATS payload limit. If the serialized report is too large, it removes the detailed update list and marks the list confidence as `TooLarge`, preserving the rest of the report. The manager places a 30-second timeout around the complete publisher operation. A timeout is reported as an error, including a diagnostic that NATS may be disconnected.

```mermaid
flowchart TD
    Inventory["Windows inventory"] --> Build["Build MachineOsUpdatesMessage"]
    Build --> Size["Serialize and check payload limit"]
    Size --> Decision{{"Payload within limit?"}}
    Decision -->|"Yes"| Publish["Publish acknowledged NATS message"]
    Decision -->|"No"| Trim["Omit update list and mark TooLarge"]
    Trim --> Publish
    Publish --> Result["Return success or publication error"]
```

## Manageability Logging

The manager logs detailed manageability information only when the value changes. For a manageable device it records that OS updates are manageable. For a non-manageable device it records the reasons and diagnostic inventory groups, including system, management, write-filter, and BitLocker facts.

This change-sensitive behavior avoids repeating large diagnostic structures every hour while still making transitions visible. The manageability value itself remains part of every published report.

## Failure Handling

Read failures and publication failures are deliberately non-fatal to the client process:

- Read failures are logged as errors and use the retry delay.
- Publication failures are logged as warnings only when the failure-log backoff permits it.
- A successful cycle after one or more publication failures records recovery and logs that delivery is working again.
- A timed-out read is bounded by the five-minute read limit.
- A timed-out publication is bounded by the 30-second publish limit.
- Unsupported OS reporting stops this manager rather than retrying forever.

The in-progress guard also protects the process from a slow reader. If a previous read remains active, the manager does not create another reader thread on top of it.

## Integration Points

| Integration | Role in This Module |
| --- | --- |
| Platform OS updates reader | Produces the optional inventory and manageability pair |
| Windows inventory model | Carries system, update, security, management, and reboot facts |
| OS updates report builder | Maps inventory into `MachineOsUpdatesMessage` |
| `OsUpdatesReportPublisher` | Resolves machine identity, applies payload handling, and publishes |
| Agent configuration service | Supplies the machine ID for the NATS subject |
| NATS message publisher | Sends the acknowledged report to the backend |
| `InProgress` utility | Prevents concurrent reads |
| `FailureLogBackoff` utility | Suppresses repetitive failure warnings |
| Tokio runtime | Schedules the loop, timeouts, and one-shot result delivery |

These integrations are assembled by the OpenFrame OSS Library and consumed by the OpenFrame client runtime in this repository. The module does not expose an HTTP endpoint, CLI command, or persistent database of its own.

## Operational Characteristics

- **Startup behavior:** No report is emitted during the first two minutes after the manager starts.
- **Cadence:** Healthy reports are emitted hourly.
- **Platform behavior:** An unsupported platform causes the manager task to stop after logging an informational message.
- **Windows behavior:** Inventory and manageability are derived from local Windows update and system signals.
- **Delivery behavior:** Publication requires an acknowledgement and is bounded by a 30-second timeout.
- **Payload behavior:** Oversized update lists are omitted rather than preventing the complete report from being delivered.
- **Concurrency behavior:** At most one platform read is active at a time.
- **Recovery behavior:** Failed cycles retry after fifteen minutes and return to hourly operation after recovery, subject to the unreadable-manageability rule.

## Testing Considerations

The source file declares a colocated test module at `report_run_manager_tests.rs`. The most important behaviors to preserve when changing this module are timing-state transitions, prevention of overlapping reads, read and publish timeouts, unsupported-platform termination, manageability-change logging, payload-publication error propagation, and recovery from repeated failures.

When testing scheduling logic, the `ReportTiming` values should be shortened through the test-facing run function rather than relying on real two-minute, fifteen-minute, or one-hour waits. When testing publication, use a publisher that can represent success, failure, and a delayed future so the 30-second timeout path can be exercised deterministically.
