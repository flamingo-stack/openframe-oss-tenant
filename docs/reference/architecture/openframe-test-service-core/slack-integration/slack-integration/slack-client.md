# Slack Integration/Slack Client

The Slack Integration/Slack Client module provides a small notification adapter for the OpenFrame test service. It sends plain messages and report-style notifications to Slack through either the Slack Web API or an incoming webhook. When neither transport is configured, it preserves test execution by logging the notification locally instead of failing the caller.

The implementation is supplied by the `com.openframe.oss:openframe-test-service-core` artifact from OpenFrame OSS Library version `7.0.11`. The source of truth for the implementation is [`SlackClient.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/listener/SlackClient.java).

## Purpose and Scope

Slack Integration/Slack Client centralizes notification delivery for test and integration workflows. Its responsibilities are deliberately narrow:

- Select a configured Slack transport.
- Post a single message.
- Post a summary followed by detailed report content.
- Split long report content into line-preserving chunks of at most 3,000 characters where possible.
- Log failures and provide a local logging fallback when Slack is unavailable or not configured.

The module does not manage Slack credentials, provision channels, retry failed requests, or persist delivery state. Those concerns remain outside this client.

## Position in the System

The module is a child of the test-service integration area in `openframe-test-service-core`. It is a library component consumed by the OpenFrame test service rather than a standalone process.

```mermaid
flowchart LR
    TestService["OpenFrame Test Service"] --> SlackClient["Slack Integration/Slack Client"]
    SlackClient --> BotApi["Slack Web API"]
    SlackClient --> Webhook["Slack Incoming Webhook"]
    SlackClient --> LocalLog["Application Logs"]
    TestService --> TestResults["Test Results and Reports"]
    TestResults --> SlackClient
```

The client is assembled into the tenant repository through the pinned `openframe-test-service-core` dependency. Runtime behavior therefore depends on the version of the external library included by the service.

## Public API

The class is `com.openframe.test.listener.SlackClient`.

### Constructors

| Constructor | Use |
| --- | --- |
| `SlackClient(String botToken, String channelId, String webHookUrl)` | Enables bot delivery when the token and channel are present, with webhook details also available as a fallback transport selection path. |
| `SlackClient(String botToken, String channelId)` | Configures bot delivery without a webhook. |
| `SlackClient(String webHookUrl)` | Configures webhook delivery without a bot token or channel. |

The three-argument constructor stores the supplied values without validation. Validation occurs when a message is posted.

### `postMessage`

`postMessage(String text)` sends one message using this priority order:

1. Slack Web API through the bot token and channel ID, when both are non-null and non-blank.
2. Slack incoming webhook, when the webhook URL is non-null and non-blank.
3. Local logging, when neither transport is configured.

The method returns `void`. Callers observe failures through application logs rather than exceptions propagated by the client.

### `postThreadedReport`

`postThreadedReport(String summary, String details)` sends a summary and detailed content:

- With a bot configuration, the summary is posted first. Its returned Slack timestamp becomes the thread parent, and each detail chunk is posted as a thread reply.
- With a webhook configuration, the summary and detail chunks are combined and sent as sequential webhook messages. Incoming webhooks do not create a Slack thread in this implementation.
- Without Slack configuration, the summary and each detail chunk are written to the application log.

## Transport Selection

Transport selection is deterministic and happens independently for each public operation. A bot configuration takes precedence over a webhook configuration when both are supplied.

```mermaid
flowchart TD
    Start["Notification request"] --> BotConfigured{"Bot token and channel configured?"}
    BotConfigured -->|"Yes"| BotTransport["Use Slack Web API"]
    BotConfigured -->|"No"| WebhookConfigured{"Webhook URL configured?"}
    WebhookConfigured -->|"Yes"| WebhookTransport["Use Slack incoming webhook"]
    WebhookConfigured -->|"No"| LogFallback["Log notification locally"]
    BotTransport --> Complete["Return to caller"]
    WebhookTransport --> Complete
    LogFallback --> Complete
```

A value is considered configured only when it is non-null and not blank. Whitespace-only credentials are treated as absent.

## Single-Message Flow

The bot path uses the Slack SDK's `chatPostMessage` operation with the configured channel and message text. A successful response is recorded at info level. A non-successful Slack response is recorded at error level with the API error value.

The webhook path builds a Slack webhook payload containing the text and sends it to the configured URL. HTTP status code `200` is treated as success. Any other response code is recorded at error level with the response code and message.

```mermaid
sequenceDiagram
    participant Caller as Test Service
    participant Client as Slack Integration/Slack Client
    participant Slack as Slack Transport
    Caller->>Client: postMessage(text)
    Client->>Client: Select configured transport
    alt Bot transport
        Client->>Slack: chatPostMessage(channel, text)
        Slack-->>Client: API response
    else Webhook transport
        Client->>Slack: Send webhook payload(text)
        Slack-->>Client: Webhook response
    else No transport
        Client->>Client: Write warning and message to logs
    end
    Client-->>Caller: Return void
```

## Threaded Report Flow

Threaded reports have two phases on the bot path:

1. Post the summary as a normal channel message.
2. Read the summary timestamp and use it as `thread_ts` for every detail reply.

If the summary fails, the client logs the error and stops without attempting detail replies. If an individual thread reply fails, the client logs the error and continues with remaining chunks.

Webhook delivery has different semantics. The client joins the summary and details with blank-line and newline separators, splits the resulting text again at the 3,000-character limit, and posts each resulting part as an independent webhook message. The webhook path is therefore sequential message delivery, not true Slack threading.

```mermaid
flowchart TD
    Report["Summary and details"] --> SplitDetails["Split details into 3,000-character chunks"]
    SplitDetails --> BotReport{"Bot transport?"}
    BotReport -->|"Yes"| PostSummary["Post summary"]
    PostSummary --> SummaryOk{"Summary accepted?"}
    SummaryOk -->|"No"| Stop["Log error and stop"]
    SummaryOk -->|"Yes"| ThreadReplies["Post each chunk with parent timestamp"]
    ThreadReplies --> Finish["Log per-reply failures and finish"]
    BotReport -->|"No"| Combine["Combine summary and details"]
    Combine --> SplitCombined["Split combined report"]
    SplitCombined --> WebhookMessages["Post chunks sequentially by webhook"]
    WebhookMessages --> Finish
```

## Chunking Algorithm

The private `splitIntoChunks` method receives the detail text and a maximum length of `3,000`. It processes input one line at a time:

1. Split the text on newline characters.
2. Append lines to the current chunk while the next line fits.
3. When adding a line would exceed the limit, emit the current chunk and start a new one.
4. Preserve newline separators between lines within a chunk.
5. Emit the final non-empty chunk.

This approach prefers line boundaries and does not split an individual line. Consequently, a single line longer than 3,000 characters remains longer than the configured limit. Empty input produces no chunks, while a trailing newline is not represented as a separate empty chunk because Java's default `split` behavior discards trailing empty elements.

## Failure Handling and Observability

The client is best-effort. It catches transport exceptions and logs them rather than exposing checked exceptions to the caller.

| Situation | Behavior |
| --- | --- |
| Slack bot API returns success | Log successful delivery at info level. |
| Slack bot API returns an error response | Log the Slack error at error level. |
| Bot API call throws `IOException` or `SlackApiException` | Log the exception at error level. |
| Webhook returns HTTP 200 | Log successful delivery at info level. |
| Webhook returns another status code | Log the status and message at error level. |
| Webhook call throws `IOException` | Log the exception at error level. |
| No transport is configured | Log a warning, then log the notification content line by line at info level. |
| Summary post fails for a bot threaded report | Log the error and skip all thread replies. |
| One bot thread reply fails | Log the error and continue posting later chunks. |

Because the public methods return `void` and suppress transport exceptions, successful method return does not guarantee that Slack accepted the message. Operational monitoring should use the emitted logs when delivery confirmation matters.

## Configuration Contract

Slack Integration/Slack Client expects its caller to provide credentials and destination information through constructor arguments. The source file does not define environment-variable names, configuration properties, secret loading, or credential validation.

| Input | Required for | Validation |
| --- | --- | --- |
| Bot token | Bot delivery | Non-null and not blank. |
| Channel ID | Bot delivery | Non-null and not blank. |
| Webhook URL | Webhook delivery | Non-null and not blank. |

For production use, credentials should be injected through the surrounding service's secret-management mechanism. They should not be written to source control or application logs. The fallback logger prints message content, so callers should avoid including secrets or other sensitive material in notification text.

## Dependencies

The implementation uses the following direct code dependencies:

- Slack Java SDK `Slack` facade for Web API and webhook delivery.
- Slack Java SDK `SlackApiException` and response types for transport results.
- Slack Java SDK `Payload` for webhook request construction.
- Lombok `@Slf4j` for the class logger.
- Java collection and I/O types for chunking and exception handling.

The component's external library ownership is important: the implementation is defined in OpenFrame OSS Library's `openframe-test-service-core`, while this tenant repository runs the assembled test service that consumes that library.

## Design Characteristics and Constraints

### Stateless Delivery Adapter

The client stores only constructor-supplied connection details. It does not retain messages, thread timestamps, response history, or retry state. Each call creates a fresh Slack SDK request.

### Bot and Webhook Semantics Differ

Bot delivery supports a real Slack thread because the API returns a message timestamp. Webhook delivery cannot use that timestamp in this implementation and instead sends multiple independent messages.

### No Retry or Backoff

Transient network failures, non-success responses, and rate limits are logged once. Retry, backoff, deduplication, and dead-letter behavior must be implemented by a higher-level caller if required.

### Content-Length Edge Case

The line-preserving chunker does not break oversized lines. A report containing one very long line can exceed the nominal 3,000-character target. Callers that require a strict hard limit must pre-wrap or separately segment long lines before invoking the client.

## Operational Guidance

- Prefer bot credentials when threaded reports are required.
- Use a webhook when a simple channel notification is sufficient and a bot token is not available.
- Confirm that the bot has permission to post in the configured channel.
- Treat info-level success logs as transport acknowledgements, not proof that downstream users read the message.
- Monitor error logs for Slack API errors, webhook status failures, and I/O exceptions.
- Keep report details free of secrets because the no-configuration fallback logs the full content.
- Test both configured and unconfigured paths so test execution remains diagnosable when Slack is unavailable.

## Summary

Slack Integration/Slack Client is a lightweight, synchronous notification adapter for the OpenFrame test service. It chooses bot delivery, webhook delivery, or local logging based on constructor inputs; supports true threaded reports only through the bot API; and uses line-aware chunking for detailed reports. Its intentionally best-effort behavior keeps notification failures from interrupting the test workflow while exposing delivery problems through structured application logs.
