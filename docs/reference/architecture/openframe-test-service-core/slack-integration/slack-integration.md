# Slack Integration

The Slack Integration module connects the OpenFrame test service to Slack and publishes one consolidated report for each JUnit test-plan execution. It is implemented in the upstream `openframe-test-service-core` artifact and consumed by this repository's `openframe-test` service.

## Purpose

The module has two responsibilities:

- **Slack Client** — selects a configured delivery mechanism, sends ordinary messages, and posts reports as a summary followed by detail messages.
- **Slack Listener** — observes JUnit execution events, aggregates outcomes safely during parallel execution, formats a report, and delegates delivery to the Slack Client.

The implementation is deliberately tolerant of missing Slack configuration: when neither a bot nor a webhook is configured, report content is written to the application log instead of being discarded silently.

## Module Location and Provenance

The implementation comes from the upstream OpenFrame OSS Library artifact `com.openframe.oss:openframe-test-service-core` at version `7.0.11`. The source files are:

- [`SlackClient.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/listener/SlackClient.java)
- [`SlackListener.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/listener/SlackListener.java)

## Architecture Overview

```mermaid
flowchart LR
    JUnit["JUnit Test Plan"] --> Listener["Slack Listener"]
    Listener --> Counters["Atomic Counters"]
    Listener --> Details["Concurrent Test Details"]
    Listener --> Report["Summary and Details"]
    Report --> Client["Slack Client"]
    Client --> Bot["Slack Bot API"]
    Client --> Webhook["Slack Webhook"]
    Client --> Logs["Application Logs"]
```

`SlackListener` is the event-driven aggregation layer. `SlackClient` is the delivery abstraction. The listener does not know whether the report is sent through the Slack Web API, a webhook, or the logging fallback.

## Sub-Modules

- [Slack Client](slack-integration/slack-client.md) handles configuration selection, message delivery, chunking, and fallback logging.
- [Slack Listener](slack-integration/slack-listener.md) converts JUnit lifecycle events into counters and prioritized report details.

## End-to-End Flow

```mermaid
sequenceDiagram
    participant Runner as "JUnit Runner"
    participant Listener as "Slack Listener"
    participant Client as "Slack Client"
    participant Slack as "Slack"

    Runner->>Listener: Start test plan
    Listener->>Listener: Reset counters and details
    Runner->>Listener: Report test outcomes
    Listener->>Listener: Count and classify outcomes
    Runner->>Listener: Request final report
    Listener->>Client: Send summary and details
    Client->>Slack: Post summary
    Slack-->>Client: Return message timestamp
    Client->>Slack: Post detail replies
```

## Outcome Classification

The listener reports three outcome categories:

| Outcome | Marker | Counter behavior | Ordering |
| --- | --- | --- | --- |
| Passed | `:white_check_mark:` | Increments only for test identifiers | Last |
| Failed | `:x:` | Increments for the reported execution identifier | First |
| Skipped or aborted | `:fast_forward:` | Counts one test or all descendant tests for a container | Between failures and passes |

Failures are shown first, followed by skips, then passes. Sorting happens when the report is sent, preserving execution order within each category through a stable sort.

## Delivery Selection

The client chooses delivery in this order:

1. A bot token and channel ID are both present: use the Slack Web API.
2. Otherwise, a non-blank webhook URL is present: use the Slack webhook API.
3. Otherwise, log a warning and write the message lines to the application log.

This precedence is applied independently of whether the caller sends a single message or a threaded report.

## Report Structure

A normal report contains:

- A `*Test Report*` heading with a status indicator.
- The environment derived from `domain` and `baseUrl`.
- The supplied test tag.
- Passed, failed, and skipped totals.
- A detail section listing individual outcomes, with failures first.

The status indicator distinguishes failure, successful execution, skip-only execution, and no-result execution. A run with no failures is not automatically green: if every case is skipped, it receives a yellow indicator; if nothing ran, it receives a red indicator.

## Concurrency and Lifecycle

JUnit may invoke listener callbacks concurrently. The listener therefore uses atomic counters and a copy-on-write detail list. The test plan reference and report state are volatile so the execution thread and the reporting pipeline observe current values.

At the start of a new plan, state is reset only when the previous report has been marked as sent. After `sendResults` delegates the report, the listener marks the run as reported, allowing the next plan to initialize a clean aggregation state.

## Operational Considerations

- Bot delivery requires both a bot token and a channel ID.
- Webhook delivery requires only a non-blank webhook URL.
- Bot threaded reports use the timestamp returned for the summary message as the thread root.
- Webhook reports cannot create a Slack thread through this implementation, so the summary and details are combined and sent in chunks.
- Messages are split on line boundaries with a maximum target chunk size of 3,000 characters.
- Failure and webhook API errors are logged; they are not rethrown to the test runner.
- Slack credentials and webhook URLs should be supplied through the service's existing configuration mechanism rather than embedded in test code.

## Dependencies

The module relies on JUnit Platform listener types for execution events, the Slack Java SDK for bot and webhook calls, and Lombok for logging. It is packaged as part of `openframe-test-service-core`, which this repository consumes from the OpenFrame OSS Library.

## Related Module Documentation

The two detailed documents linked above are the complete child documentation generated for this module. No additional local links are included because the implementation source belongs to the upstream library repository.
