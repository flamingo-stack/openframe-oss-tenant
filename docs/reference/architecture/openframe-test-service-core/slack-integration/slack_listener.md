# Slack Listener

The Slack Listener module is a JUnit Platform test-execution listener from the `openframe-test-service-core` library. It collects results from a test plan, keeps counts safe under parallel execution, formats a single human-readable report, and delegates delivery to the companion Slack Client.

The implementation is provided by the OpenFrame OSS Library at [`SlackListener.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/listener/SlackListener.java). In this repository, the module runs as part of the OpenFrame test service and consumes the library at version `7.0.11`.

## Purpose And Scope

Slack Listener exists at the boundary between automated test execution and operational notification. Its responsibilities are deliberately narrow:

- Observe JUnit Platform test and container lifecycle events.
- Count successful, failed, and skipped cases.
- Preserve useful failure, abort, and disable reasons.
- Account for tests beneath skipped or aborted containers.
- Collect detail lines safely when JUnit invokes callbacks concurrently.
- Order report details by severity when the report is sent.
- Build a summary containing the environment, tag, and totals.
- Hand the summary and details to Slack Client for delivery.

Slack Listener does not authenticate with Slack, choose a transport, split messages for Slack limits, or perform HTTP calls. Those concerns belong to Slack Client.

## Module Position

Slack Listener is a child of the test-service integration area:

```mermaid
flowchart TD
    TestService["OpenFrame Test Service"] --> TestCore["openframe-test-service-core"]
    TestCore --> SlackIntegration["Slack Integration"]
    SlackIntegration --> SlackListener["Slack Listener"]
    SlackIntegration --> SlackClient["Slack Client"]
    SlackListener --> JUnit["JUnit Platform"]
    SlackListener --> SlackClient
    SlackClient --> Slack["Slack API or Webhook"]
```

The library source is maintained in `openframe-oss-lib`, while this repository consumes the resulting test-service functionality through its pinned library dependency. The listener therefore contributes reporting behavior to test execution without becoming a service endpoint or a standalone deployment unit.

## Main Components

### Slack Listener

`SlackListener` implements `TestExecutionListener`. It owns the test-run state and report formatting.

| Member | Responsibility |
| --- | --- |
| `SlackListener(SlackClient)` | Injects the delivery collaborator. |
| `testPlanExecutionStarted(TestPlan)` | Stores the plan and resets state when the previous report has been marked as sent. |
| `executionFinished(TestIdentifier, TestExecutionResult)` | Records successful, failed, or aborted outcomes. |
| `executionSkipped(TestIdentifier, String)` | Records explicitly skipped tests or containers. |
| `sendResults(String, String, String)` | Builds and sends the final summary and detail report. |
| `caseCount(TestIdentifier)` | Counts one test or the test descendants of a container. |
| `describe(TestIdentifier)` | Produces a display name, including a container's case count where available. |
| `failureMessage(TestExecutionResult)` | Extracts and truncates a failure message. |
| `abortReason(TestExecutionResult)` | Extracts an abort reason and removes JUnit's assumption prefix. |
| `skipReason(String)` | Normalizes JUnit's generated disabled-test reason. |
| `truncateMessage(String)` | Keeps only the first line and limits it to 300 characters. |
| `header(int, int, int)` | Selects the report status indicator. |

### Slack Client

Slack Client is the injected delivery adapter used by Slack Listener. Its source is available in the same library package as the listener. It supports bot-token delivery, webhook delivery, and logging when no Slack transport is configured.

For threaded reports, Slack Client:

1. Splits detail text into chunks of at most 3,000 characters by line.
2. Posts the summary through the bot API and replies in its thread when a bot is configured.
3. Sends a combined, chunked message sequence when only a webhook is configured.
4. Logs the report instead of sending it when neither transport is configured.

Slack Listener remains independent of these transport details by calling only `postThreadedReport(summary, details)`.

## State And Concurrency

JUnit may invoke listener callbacks from multiple worker threads. Slack Listener uses a concurrency model matched to its workload:

- `AtomicInteger` counters prevent lost increments for passed, failed, and skipped cases.
- `CopyOnWriteArrayList<Detail>` permits concurrent appends and safe iteration while creating the report.
- `volatile TestPlan` makes the current plan visible to callbacks that calculate descendant counts.
- `volatile boolean reported` coordinates run reset and report completion across the test-plan thread and the pipeline thread.
- Detail entries are appended as events arrive and sorted only during reporting.

The list is intentionally copy-on-write because test results are written only once per case and the final report needs a read pass without holding an explicit lock. The stable sort preserves execution order among entries with the same severity rank.

```mermaid
flowchart LR
    Workers["JUnit Worker Threads"] --> Events["Listener Callbacks"]
    Events --> Counters["Atomic Counters"]
    Events --> Results["Copy-On-Write Detail List"]
    Plan["Test Plan"] --> ContainerCount["Descendant Case Counting"]
    ContainerCount --> Counters
    Results --> Sort["Stable Severity Sort"]
    Counters --> Report["Report Builder"]
    Sort --> Report
    Report --> Client["Slack Client"]
```

## Test Lifecycle Flow

The lifecycle begins when JUnit announces the test plan and ends when the surrounding test pipeline calls `sendResults`. The listener does not send automatically from an individual callback, which allows it to produce one consolidated report.

```mermaid
sequenceDiagram
    participant JUnit as JUnit Platform
    participant Listener as Slack Listener
    participant Client as Slack Client
    participant Slack as Slack
    JUnit->>Listener: testPlanExecutionStarted(testPlan)
    Listener->>Listener: Store plan and reset prior report state
    JUnit->>Listener: executionFinished(identifier, result)
    Listener->>Listener: Increment counter and append detail
    JUnit->>Listener: executionSkipped(identifier, reason)
    Listener->>Listener: Count test or descendants and append skip detail
    Note over JUnit,Listener: Callbacks may arrive concurrently during parallel execution
    JUnit-->>Listener: Test plan execution completes
    Listener->>Listener: Build summary and stable severity ordering
    Listener->>Client: postThreadedReport(summary, details)
    Client->>Slack: Post summary and detail chunks
    Slack-->>Client: Delivery response
    Client-->>Listener: Return after delivery attempt
    Listener->>Listener: Mark report as reported
```

## Result Classification

### Successful Results

A successful result increments the passed counter only when the identifier represents an actual test. It adds a `:white_check_mark:` detail line using the test display name. Successful containers do not add a separate detail line or counter entry.

### Failed Results

A failed result increments the failed counter and adds a `:x:` line. The line contains the identifier description and the first line of the throwable message, truncated to 300 characters. If no throwable message is available, the listener uses `Unknown error`.

Unlike successful containers, failed containers are recorded. This makes class-level failures visible when setup or another container-level operation prevents normal test execution.

### Aborted Results

An aborted result is treated as skipped rather than failed. The listener:

- Counts one case for a test identifier.
- Counts all descendant test identifiers for a container.
- Removes the `Assumption failed: ` prefix when JUnit supplies it.
- Preserves the assumption's message as the actionable reason.
- Falls back to `Test aborted` when no useful reason exists.

This distinction prevents an unmet tenant precondition from incorrectly turning the report red while still making the skipped condition visible.

### Explicitly Skipped Results

`executionSkipped` handles disabled tests and containers. The listener counts the identifier or its test descendants and records a `:fast_forward:` line.

JUnit's generated reason for an annotation without a custom message often ends with `is @Disabled`. That implementation detail is normalized to `Disabled`; an explicit disable reason is retained. A skip is also logged immediately at info level.

## Container Accounting

JUnit can report an outcome for a class or other container without emitting an individual callback for every descendant test. `caseCount` keeps report totals reconcilable with the runner's test inventory:

```mermaid
flowchart TD
    Outcome["Container Outcome"] --> IsTest{{"Is a Test?"}}
    IsTest -->|"Yes"| One["Count One Case"]
    IsTest -->|"No"| Plan["Read Stored Test Plan"]
    Plan --> Descendants["Find Descendant Test Identifiers"]
    Descendants --> Count["Count Test Descendants"]
    One --> Total["Update Skipped Counter"]
    Count --> Total
```

If a container outcome arrives before a plan is available, the method returns zero for descendant counting. This avoids inventing a total from incomplete information.

## Report Construction

`sendResults` accepts three caller-provided values:

- `tag`: identifies the test selection or run category.
- `domain`: identifies the target environment.
- `baseUrl`: supplies the suffix for non-local environments.

The environment is rendered as `https://localhost` for the local domain. Other domains are rendered using the domain and base URL, with the resulting URL formatted for Slack inline code.

The summary contains:

1. A `Test Report` heading and status indicator.
2. The environment.
3. The tag.
4. Passed, failed, and skipped totals.

The details section contains the collected lines sorted by rank:

| Rank | Result | Indicator |
| ---: | --- | --- |
| 0 | Failed | `:x:` |
| 1 | Skipped or aborted | `:fast_forward:` |
| 2 | Passed | `:white_check_mark:` |

Sorting at send time means failures lead the threaded report, skips follow, and successful cases form the inventory at the end. Java's stable sort keeps execution order within each rank. If no details exist, the summary is marked with `:x: No test results`.

```mermaid
flowchart TD
    Inputs["Tag, Domain, Base URL"] --> Summary["Build Summary"]
    Counters["Passed, Failed, Skipped Counters"] --> Summary
    Details["Collected Detail Lines"] --> Rank["Sort by Severity Rank"]
    Rank --> DetailText["Build Detail Text"]
    Summary --> Delivery["postThreadedReport"]
    DetailText --> Delivery
    Delivery --> SlackClient["Slack Client"]
```

## Status Indicator Rules

The report header distinguishes three operational states:

```mermaid
flowchart TD
    Start["Evaluate Totals"] --> Failed{{"Failed Count Greater Than Zero?"}}
    Failed -->|"Yes"| Red["Red Circle"]
    Failed -->|"No"| Passed{{"Passed Count Greater Than Zero?"}}
    Passed -->|"Yes"| Green["Green Circle"]
    Passed -->|"No"| Skipped{{"Skipped Count Greater Than Zero?"}}
    Skipped -->|"Yes"| Yellow["Yellow Circle"]
    Skipped -->|"No"| EmptyRed["Red Circle"]
```

An all-skipped run is yellow rather than green, and an empty run is red. This prevents a run with no successful execution from being mistaken for a healthy test phase.

## Delivery Boundary

Slack Listener delegates all delivery behavior to Slack Client:

```mermaid
flowchart LR
    Listener["Slack Listener"] -->|"summary and details"| Client["Slack Client"]
    Client --> BotCheck{{"Bot Credentials Configured?"}}
    BotCheck -->|"Yes"| Bot["Slack Bot API"]
    BotCheck -->|"No"| WebhookCheck{{"Webhook Configured?"}}
    WebhookCheck -->|"Yes"| Webhook["Slack Webhook"]
    WebhookCheck -->|"No"| Log["Log Report Locally"]
```

This separation provides two useful properties:

- Test-result semantics remain test-framework code and can be reasoned about without networking details.
- Transport changes, chunking, and fallback logging remain localized to Slack Client.

Delivery failures are logged by Slack Client. Slack Listener marks `reported` after the delivery method returns, including when the client has logged a transport failure. A caller that needs stronger delivery guarantees must add that policy outside the listener; the listener itself treats the client call as the report boundary.

## Operational Considerations

### Parallel Test Execution

The listener is designed for parallel JUnit execution. Counters must not be replaced with ordinary integers, and the detail collection must not be replaced with a non-thread-safe mutable list without also adding synchronization.

### Message Size

Slack Listener does not enforce message-size limits. Slack Client splits detail text into 3,000-character line-preserving chunks before delivery. Long individual lines are truncated only for failure, abort, and skip messages; passed test display names are not truncated by the listener.

### Repeated Runs

At the start of a test plan, state is reset only when `reported` is true. After `sendResults` returns, `reported` becomes true, allowing the next plan to clear counters and details. This protects an in-progress run from being reset by an unexpected duplicate start callback while the prior report is still outstanding.

### Missing Slack Configuration

When no bot credentials or webhook URL are configured, Slack Client logs the report instead of silently discarding it. This permits local test execution without Slack while leaving the report available in logs.

## Extension And Maintenance Guidance

When changing Slack Listener, preserve these invariants:

- Every callback may execute concurrently with other callbacks.
- A container outcome must account for descendant tests where a plan is available.
- Assumption failures are skipped outcomes, not ordinary failures.
- Failure and skip messages should remain short enough to be useful in Slack.
- Detail ordering must keep failures before skips and passes.
- The listener should remain independent of Slack transport implementation.
- Report status must distinguish failed, successful, skipped-only, and empty runs.

The canonical implementation and its adjacent Slack Client should be reviewed together when changing report formatting, delivery behavior, or lifecycle assumptions. Both source files are part of the `openframe-test-service-core` artifact in the OpenFrame OSS Library.

## Related Source

- [Slack Listener source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/listener/SlackListener.java)
