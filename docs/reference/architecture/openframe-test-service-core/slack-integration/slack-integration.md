# Slack Integration

## Overview

The Slack Integration module connects the OpenFrame test service to Slack and publishes one consolidated test report for each JUnit Platform execution. It is implemented by two components from the `com.openframe.oss:openframe-test-service-core` artifact, consumed by this repository's `openframe/services/openframe-test` service:

- [`SlackClient`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/listener/SlackClient.java) sends messages through either the Slack Web API or an incoming webhook.
- [`SlackListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/listener/SlackListener.java) collects JUnit results, classifies outcomes, and delegates the final report to `SlackClient`.

The integration is notification-oriented: a Slack configuration is optional, and an unconfigured client logs the report instead of failing the test run.

## Architecture Overview

```mermaid
flowchart LR
    JUnit["JUnit Platform"] --> Listener["SlackListener"]
    Listener --> Counters["Atomic counters"]
    Listener --> Details["Concurrent result details"]
    Listener --> Client["SlackClient"]
    Client --> Decision{"Delivery configured?"}
    Decision -->|"Bot token and channel"| WebAPI["Slack Web API"]
    Decision -->|"Webhook URL"| Webhook["Slack incoming webhook"]
    Decision -->|"Neither"| Logs["Application logs"]
```

`SlackListener` is attached to the JUnit execution lifecycle. It records outcomes as tests and containers finish, then builds a summary and detail body when `sendResults` is called. `SlackClient` selects the strongest available delivery path in this order:

1. Bot token plus channel ID through `chat.postMessage`.
2. Webhook URL through Slack's webhook API.
3. Local logging as a safe no-op fallback.

## Components

Detailed component documentation is available in [Slack Client](slack_client.md) and [Slack Listener](slack_listener.md).

### Slack Client

`SlackClient` owns transport selection and message formatting at the Slack boundary. It accepts one of three configurations:

- A bot token and channel ID for Web API delivery.
- A webhook URL for webhook delivery.
- No usable credentials, which activates logging-only behavior.

The client exposes two operations:

- `postMessage(text)` sends one message using the selected transport.
- `postThreadedReport(summary, details)` sends a summary followed by report details. Bot delivery uses a Slack thread; webhook delivery sends the combined report as sequential webhook messages.

The client limits report chunks to 3,000 characters. Splitting occurs at newline boundaries where possible, preserving complete lines until adding another line would exceed the limit. Bot failures and I/O failures are logged rather than propagated to the test runner.

### Slack Listener

`SlackListener` implements JUnit Platform's `TestExecutionListener`. It maintains three atomic counters and a copy-on-write list of detail records so callbacks can safely arrive from parallel test workers.

The listener handles these lifecycle events:

- `testPlanExecutionStarted` stores the plan and resets state when the previous report has been marked as sent.
- `executionFinished` counts successful tests, failures, and aborted executions. Successful container executions are not counted as tests.
- `executionSkipped` records skipped tests or containers and estimates the number of descendant test cases for a skipped container.
- `sendResults` renders the report and sends it through `SlackClient`.

Failure, skip, and pass detail lines are ranked and sorted only when the report is sent. This keeps concurrent writes simple while ensuring failures appear before skips and passes. Stable sorting preserves execution order within each outcome group.

## Result Classification

```mermaid
flowchart TD
    Finished["Execution outcome"] --> Successful{"Successful?"}
    Successful -->|"Test"| Passed["Increment passed and record check mark"]
    Successful -->|"Container"| Ignore["Do not count container as a test"]
    Successful -->|"No"| Failed{"Failed?"}
    Failed -->|"Yes"| Failure["Increment failed and record error"]
    Failed -->|"No"| Aborted["Treat as skipped and record reason"]
    Skipped["Explicitly skipped"] --> SkipCount["Count test or descendant cases"]
    Aborted --> SkipCount
```

Aborted executions are treated as skipped, not failed. When an abort message begins with JUnit's `Assumption failed: ` prefix, the prefix is removed so the report retains the test author's reason. Disabled tests with JUnit's generated `is @Disabled` reason are normalized to `Disabled`.

Failure, abort, and skip messages are reduced to their first line and truncated to 300 characters. This prevents one exception or framework-generated reason from overwhelming the report.

## Report Format

`sendResults(tag, domain, baseUrl)` produces a summary containing:

- The `Test Report` title.
- A status marker: red when failures exist or nothing ran, green when at least one test passed without failures, and yellow when tests only skipped.
- The target environment, rendered as `https://localhost` for the local domain or as a domain-qualified HTTPS URL for other environments.
- The test tag.
- Passed, failed, and skipped totals.

The threaded detail body contains one line per recorded result, grouped in this order:

1. Failures, prefixed with `:x:`.
2. Skips and aborts, prefixed with `:fast_forward:`.
3. Passes, prefixed with `:white_check_mark:`.

If no detail records exist, the summary explicitly reports that no test results were available.

## Delivery Flows

### Bot Delivery

```mermaid
sequenceDiagram
    participant Runner as "JUnit runner"
    participant Listener as "SlackListener"
    participant Client as "SlackClient"
    participant Slack as "Slack Web API"

    Runner->>Listener: Test callbacks
    Runner->>Listener: sendResults(tag, domain, baseUrl)
    Listener->>Client: postThreadedReport(summary, details)
    Client->>Slack: Post summary to channel
    Slack-->>Client: Return thread timestamp
    Client->>Slack: Post each detail chunk in thread
    Slack-->>Client: Return message status
    Client-->>Listener: Complete without raising delivery failure
```

The summary message is posted first. Its returned timestamp becomes the thread root, and each detail chunk is posted with that timestamp. A failed summary stops threaded delivery because there is no reliable thread root. A failed individual reply is logged and does not prevent attempts to send later chunks.

### Webhook Delivery

Webhook delivery does not create a Slack thread. The summary and details are combined, split again at the 3,000-character limit, and sent as sequential webhook messages. A successful webhook response is identified by HTTP status code 200; other responses are logged with their status and message.

### Logging Fallback

When no bot credentials and no webhook URL are configured, the client logs a warning and writes each report line to the application log. This preserves local diagnostic value and avoids making Slack availability a prerequisite for test execution.

## Concurrency and State Management

Parallel JUnit execution is a central design constraint:

- `AtomicInteger` prevents lost increments on pass, failure, and skip counters.
- `CopyOnWriteArrayList` allows concurrent result insertion and safe iteration during report construction without a lock.
- `reported` is volatile so the test-plan callback and the pipeline thread that sends results observe the report lifecycle consistently.
- `testPlan` is volatile because skipped or aborted containers use it to count descendant test cases.

State is reset only when a new plan starts after the previous report is considered reported. The listener therefore accumulates one report per execution cycle and avoids clearing an active run's results.

## Operational Considerations

- Slack delivery is best-effort. Authentication errors, API errors, non-success webhook responses, and I/O failures are logged.
- Bot delivery requires both a non-blank bot token and channel ID. A token without a channel does not activate the bot path.
- Webhook delivery requires a non-blank webhook URL.
- Reports larger than a single Slack message are chunked before transport.
- The webhook path preserves the report content but does not provide threaded navigation.
- No Slack configuration causes logging rather than a hard failure, which is suitable for local runs and environments where notifications are intentionally disabled.

## Source and Ownership

The implementation is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-test-service-core` and is consumed at runtime by this repository's OpenFrame test service. The source files documented here are:

- [`SlackClient.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/listener/SlackClient.java)
- [`SlackListener.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/listener/SlackListener.java)
