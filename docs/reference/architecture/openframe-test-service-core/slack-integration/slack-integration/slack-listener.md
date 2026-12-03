# Slack Integration/Slack Listener

The Slack Integration/Slack Listener module is a JUnit Platform test-execution listener used by the OpenFrame test service. It collects outcomes from a complete test-plan run, accounts for parallel execution, converts results into a readable summary and detail thread, and delegates publication to `SlackClient`.

The implementation is provided by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-test-service-core` and is consumed by this repository's OpenFrame test service. The source is maintained in the library repository at [SlackListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/listener/SlackListener.java).

## Purpose and Scope

The Slack Integration/Slack Listener module has four responsibilities:

- Observe JUnit Platform lifecycle and test outcome callbacks.
- Maintain thread-safe pass, failure, and skip totals.
- Preserve individual outcome details and order them by operational importance when reporting.
- Format and publish one threaded Slack report for the run.

It does not execute tests, create Slack connections, or determine test assertions. Test execution is supplied by JUnit Platform, while message delivery is delegated to `SlackClient`.

## Position in the Test-Service Architecture

The listener sits between the JUnit Platform execution pipeline and the Slack publication client. The test plan supplies the inventory needed to count skipped containers, and the listener retains that plan until outcomes are received.

```mermaid
flowchart LR
    Runner["JUnit Platform Runner"] -->|"Lifecycle callbacks"| Listener["Slack Integration/Slack Listener"]
    Plan["TestPlan"] -->|"Descendant case counts"| Listener
    Listener -->|"postThreadedReport"| Client["SlackClient"]
    Client -->|"Threaded report"| Slack["Slack"]
```

The module is a child of the test-service integration tests and has a sibling Slack client module in the documented module tree. The Slack Integration/Slack Listener module owns result aggregation and formatting; the Slack client owns the transport boundary.

## Core Components

### SlackListener

`SlackListener` implements JUnit Platform's `TestExecutionListener` interface. Its constructor receives a `SlackClient`, which is retained for the final publication step.

The listener maintains the following state:

| State | Type | Purpose |
| --- | --- | --- |
| Slack client | `SlackClient` | Publishes the summary and details as one threaded report. |
| Successful count | `AtomicInteger` | Counts successful test cases. |
| Failed count | `AtomicInteger` | Counts failed tests and containers. |
| Skipped count | `AtomicInteger` | Counts skipped or aborted test cases. |
| Result details | `CopyOnWriteArrayList<Detail>` | Stores formatted outcome lines safely during parallel execution. |
| Reported flag | `volatile boolean` | Separates a completed report from the next test-plan run. |
| Test plan | `volatile TestPlan` | Supports descendant counting for skipped or aborted containers. |

### Detail

`Detail` is a private record containing a ranking value and a rendered line. The ranking determines the report order:

1. Failed outcomes.
2. Skipped outcomes.
3. Passed outcomes.

Sorting is deferred until publication. This keeps callback-time accumulation append-oriented and makes the sort stable, so outcomes retain execution order within each category.

## Lifecycle and State Management

A test-plan run begins in `testPlanExecutionStarted(TestPlan)`. The listener stores the plan and, when the previous report has been marked complete, resets all counters and accumulated detail lines. It then marks the run as not yet reported.

The `reported` flag is initially `true`, allowing the first run to initialize normally. After `sendResults` publishes the report, the flag returns to `true`, allowing the next test plan to start with a clean state.

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> Collecting: "testPlanExecutionStarted"
    Collecting --> Collecting: "executionFinished or executionSkipped"
    Collecting --> Reported: "sendResults"
    Reported --> Collecting: "next testPlanExecutionStarted"
```

This design assumes a listener instance is reused across test-plan runs and that publication follows collection for each run. The volatile fields provide visibility between the test-plan execution thread, worker threads, and the thread that invokes report publication.

## Outcome Processing

### Successful Outcomes

A successful test increments the successful counter only when the identifier represents an individual test. It adds a green-check detail line using the test display name. Successful containers do not add a separate detail line or count.

### Failed Outcomes

A failed identifier increments the failed counter and adds a red failure line. The line includes a description of the test or container and a failure message. If JUnit provides no throwable message, the listener uses `Unknown error`.

Failure messages are normalized before insertion into the report:

- Only the first line is retained.
- Messages longer than 300 characters are truncated and suffixed with an ellipsis.

### Aborted Outcomes

An aborted outcome is treated as skipped rather than failed. The listener increments the skip count by the number of test cases represented by the identifier and records the abort reason.

When an assumption failure uses JUnit's `Assumption failed: ` prefix, that prefix is removed so the report preserves the test author's useful explanation. Empty or missing reasons become `Test aborted`.

### Explicitly Skipped Outcomes

`executionSkipped` handles disabled tests and skipped containers. It increments the skip count using the same case-counting logic as aborted outcomes, stores a yellow-forward detail line, and logs the skipped item and normalized reason.

JUnit's generated reason for a disabled test can contain a fully qualified method signature ending in `is @Disabled`. That generated text is collapsed to `Disabled`; an explicit custom disable reason is retained. Skip reasons are also limited to the first line and 300 characters.

## Case Counting for Containers

The listener must keep report totals reconcilable with the test runner's test inventory. For an individual test, `caseCount` returns one. For a container, it uses the stored `TestPlan` and counts descendant identifiers that are tests.

This allows a disabled or aborted class to contribute all cases that did not run, rather than disappearing from the report or contributing only one container. If no test plan is available for a container, the fallback count is zero.

```mermaid
flowchart TD
    Outcome["Skipped or aborted outcome"] --> IsTest{"Individual test?"}
    IsTest -->|"Yes"| One["Count one case"]
    IsTest -->|"No"| PlanCheck{"TestPlan available?"}
    PlanCheck -->|"No"| Zero["Count zero cases"]
    PlanCheck -->|"Yes"| Descendants["Inspect descendant identifiers"]
    Descendants --> Filter["Keep identifiers marked as tests"]
    Filter --> Count["Count descendant test cases"]
```

## Report Construction

`sendResults(String tag, String domain, String baseUrl)` builds two messages:

- A summary containing the report title, status indicator, environment, tag, and totals.
- A detail message containing the ranked outcome lines.

The environment is rendered as `https://localhost` when the domain is `localhost`. For other domains, it is rendered as a domain-based HTTPS URL using the supplied base URL. The tag is included unchanged in the summary.

The status indicator has three meaningful states:

| Condition | Indicator | Meaning |
| --- | --- | --- |
| At least one failure | Red circle | The run contains failures. |
| No failures and at least one pass | Green circle | The run produced passing test cases. |
| No failures or passes, but at least one skip | Yellow circle | The phase ran only skipped cases. |
| No outcomes | Red circle | Nothing ran or no result was collected. |

The no-outcome case is intentionally not green. A run in which every case is skipped, or in which no result was collected, should remain visible as an operational condition.

```mermaid
flowchart TD
    Start["Collected counters"] --> FailureCheck{"Failed count greater than zero?"}
    FailureCheck -->|"Yes"| Red["Red status"]
    FailureCheck -->|"No"| PassedCheck{"Passed count greater than zero?"}
    PassedCheck -->|"Yes"| Green["Green status"]
    PassedCheck -->|"No"| SkippedCheck{"Skipped count greater than zero?"}
    SkippedCheck -->|"Yes"| Yellow["Yellow status"]
    SkippedCheck -->|"No"| EmptyRed["Red status for no results"]
```

When details exist, the listener sorts them by rank using a stable comparator and appends each line to the detail message. When no details exist, it adds a `No test results` marker to the summary instead.

## End-to-End Processing Flow

```mermaid
sequenceDiagram
    participant JUnit as JUnit Platform
    participant Listener as Slack Integration/Slack Listener
    participant Client as SlackClient
    participant Slack as Slack
    JUnit->>Listener: testPlanExecutionStarted(testPlan)
    JUnit->>Listener: executionFinished or executionSkipped
    Listener->>Listener: Update atomic totals and append detail
    JUnit->>Listener: More callbacks, potentially in parallel
    Listener->>Listener: Sort details by failure, skip, pass
    Listener->>Client: postThreadedReport(summary, details)
    Client->>Slack: Publish threaded report
    Listener->>Listener: Mark report as reported
```

## Concurrency Design

JUnit can invoke listener callbacks from multiple worker threads when tests execute in parallel. The implementation addresses the shared-state hazards directly:

- `AtomicInteger` prevents lost increments on outcome counters.
- `CopyOnWriteArrayList` makes per-outcome appends safe and allows reporting to iterate without holding a lock.
- `volatile` visibility is used for `reported` and `testPlan` because those values are accessed across lifecycle and worker threads.
- Ordering is performed only at send time, avoiding insertion-time coordination among workers.

The copy-on-write list is appropriate for the expected scale described by the implementation: writes occur once per test and the report is read after collection. The trade-off is that each append copies the backing array, so this approach is not intended as a general-purpose high-volume event store.

## Dependency Boundaries

The direct dependency boundary is small:

```mermaid
flowchart LR
    Listener["Slack Integration/Slack Listener"] -->|"JUnit API"| JUnit["JUnit Platform TestExecutionListener"]
    Listener -->|"Injected collaborator"| Client["SlackClient"]
    Listener -->|"Logging"| Lombok["Lombok Slf4j"]
```

- JUnit Platform supplies `TestExecutionListener`, `TestIdentifier`, `TestPlan`, and `TestExecutionResult`.
- `SlackClient` receives already formatted messages through `postThreadedReport`.
- Lombok supplies the logger used for skipped-outcome diagnostics.
- Java concurrency and collection classes provide the aggregation primitives.

The OpenFrame OSS Tenant repository consumes the containing OpenFrame OSS Library at version `7.0.11`. The source link above points to the library repository because the listener implementation is owned there.

## Operational Behavior and Edge Cases

### Parallel Test Execution

Results may arrive in any order. The final report deliberately groups failures before skips and passes, while preserving callback order inside each group.

### Disabled Classes and Failed Setup

A skipped or aborted container can represent many test cases. The listener includes the container name and case count, preventing an entire class from becoming invisible when a condition disables it or setup aborts execution.

### Assumption Failures

Assumption failures are classified as skips and retain the assumption message without the JUnit prefix. This distinguishes unavailable tenant state or unmet prerequisites from product failures.

### Long or Multiline Messages

Failure, abort, and skip messages are reduced to one line and capped at 300 characters. This keeps threaded reports readable and prevents stack-trace-like output from overwhelming the summary.

### Empty Runs

A run with no collected details receives a red status and an explicit `No test results` marker. This makes an empty or misconfigured test phase actionable rather than silently successful.

## Maintenance Notes

When changing this module, preserve the following invariants:

- Keep counters and result storage safe for parallel callbacks.
- Keep container case counts aligned with the JUnit test-plan inventory.
- Keep failures, skips, and passes distinguishable in both totals and detail lines.
- Preserve message truncation and first-line normalization before posting to Slack.
- Keep report publication behind `SlackClient` rather than coupling the listener to transport details.
- Reset state only at the beginning of a new run after the prior report has been marked complete.

For the transport-side implementation, refer to the sibling Slack client module documentation when it is available in the generated documentation set. The listener itself should remain focused on JUnit observation, aggregation, classification, and report formatting.
