# Slack Client

The Slack Client module provides a small notification adapter for the OpenFrame test service. It sends plain-text messages and multi-part reports through either the Slack Web API or an incoming webhook. When no delivery mechanism is configured, it preserves the notification content in application logs instead of failing the caller.

The implementation is supplied by the `com.openframe.oss:openframe-test-service-core` artifact from OpenFrame OSS Library and is used by this repository's `openframe-test` service. The source is available in [SlackClient.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/listener/SlackClient.java).

## Purpose And Scope

Slack Client has three responsibilities:

- Select a configured delivery mechanism using deterministic precedence.
- Send a single message or a summary with detail chunks.
- Report delivery failures through structured logs without propagating Slack transport exceptions to the caller.

It is intentionally not a general Slack SDK wrapper. It exposes only the notification operations required by the test-service listener layer and delegates protocol details to the Slack Java SDK.

## Module Context

Slack Client belongs to the Slack integration area of `openframe-test-service-core` alongside the Slack listener. The listener is expected to decide when a notification should be emitted, while Slack Client decides how that notification is delivered.

```mermaid
flowchart LR
    TestService["OpenFrame Test Service"] --> Listener["Slack Listener"]
    Listener --> Client["Slack Client"]
    Client --> WebApi["Slack Web API"]
    Client --> Webhook["Slack Incoming Webhook"]
    Client --> Logs["Application Logs"]
    Library["OpenFrame Test Service Core"] --> Client
```

The repository consumes the upstream OpenFrame OSS Library artifact at version `7.0.11`, according to the repository ecosystem metadata. Slack Client itself is a Java class from that artifact rather than a class defined in this repository.

## Public API

### Constructors

| Constructor | Configuration | Resulting mode |
| --- | --- | --- |
| `SlackClient(String botToken, String channelId, String webHookUrl)` | Bot token, channel ID, and optional webhook URL | Enables bot delivery when both bot values are present. Webhook is the fallback when bot values are incomplete. |
| `SlackClient(String botToken, String channelId)` | Bot token and channel ID | Bot delivery only. |
| `SlackClient(String webHookUrl)` | Webhook URL | Webhook delivery only. |

The constructor stores values as supplied. Validation is deferred until a message is posted, and there is no constructor-time network call.

### `postMessage`

`postMessage(String text)` sends one text message using the following precedence:

1. Bot API, if both `botToken` and `channelId` are non-null and non-blank.
2. Incoming webhook, if `webHookUrl` is non-null and non-blank.
3. Logging fallback when neither mode is configured.

The method has no return value. Callers observe failures through logs rather than an exception raised by Slack Client.

### `postThreadedReport`

`postThreadedReport(String summary, String details)` treats the summary and details differently by transport:

- **Bot mode:** posts the summary as the root message, obtains its Slack timestamp, then posts each details chunk as a reply in that thread.
- **Webhook mode:** combines summary and details, splits the combined text, and posts each chunk as an independent webhook message. Incoming webhook delivery is therefore sequential but is not threaded by this implementation.
- **Fallback mode:** logs the summary and each details chunk locally.

Details are split with a maximum target size of 3,000 characters. Splitting occurs at newline boundaries whenever possible.

## Delivery Selection

The mode checks are deliberately simple. A bot is configured only when both bot token and channel ID are present and non-blank. A webhook is configured when its URL is present and non-blank.

```mermaid
flowchart TD
    Start["Notification requested"] --> BotCheck{{"Bot token and channel ID configured?"}}
    BotCheck -->|"Yes"| Bot["Send through Slack Web API"]
    BotCheck -->|"No"| WebhookCheck{{"Webhook URL configured?"}}
    WebhookCheck -->|"Yes"| Webhook["Send through incoming webhook"]
    WebhookCheck -->|"No"| Fallback["Log notification locally"]
    Bot --> Finish["Return to caller"]
    Webhook --> Finish
    Fallback --> Finish
```

Bot configuration has priority over webhook configuration. Consequently, an object constructed with valid bot credentials and a valid webhook URL always uses the bot API.

## Single-Message Flow

For bot delivery, Slack Client obtains the shared Slack SDK instance, creates a `chat.postMessage` request with the configured channel and text, and evaluates the response's `isOk()` flag. A successful response produces an informational log. A Slack API error or transport exception produces an error log.

For webhook delivery, it builds a webhook payload containing the text and sends it to the configured URL. HTTP status code `200` is treated as success. Any other response code or an `IOException` is logged as an error.

```mermaid
sequenceDiagram
    participant Caller
    participant Client as Slack Client
    participant Slack as Slack SDK
    participant Destination as Slack Destination
    Caller->>Client: postMessage(text)
    Client->>Client: Select bot, webhook, or logging mode
    alt Bot mode
        Client->>Slack: chat.postMessage(channel, text)
        Slack->>Destination: Publish message
        Destination-->>Slack: API response
        Slack-->>Client: Chat response
    else Webhook mode
        Client->>Slack: send(webhook URL, payload)
        Slack->>Destination: Publish webhook payload
        Destination-->>Slack: HTTP response
        Slack-->>Client: Webhook response
    else No configuration
        Client->>Client: Write warning and message lines to logs
    end
    Client-->>Caller: Return without transport exception
```

## Threaded Report Flow

In bot mode, the timestamp returned for the summary is the correlation key for all detail replies. Each detail chunk is sent in order. A failed reply is logged, but processing continues with the remaining chunks because the loop does not abort on an unsuccessful thread response.

```mermaid
flowchart TD
    Report["Threaded report requested"] --> Split["Split details into newline-aware chunks"]
    Split --> Mode{{"Selected transport"}}
    Mode -->|"Bot"| Summary["Post summary to channel"]
    Summary --> SummaryOk{{"Summary accepted?"}}
    SummaryOk -->|"No"| Stop["Log error and stop report"]
    SummaryOk -->|"Yes"| Timestamp["Read summary timestamp"]
    Timestamp --> Replies["Post each chunk as a thread reply"]
    Replies --> ReplyResult{{"Reply accepted?"}}
    ReplyResult -->|"No"| ReplyLog["Log reply error"]
    ReplyResult -->|"Yes"| Next["Continue to next chunk"]
    ReplyLog --> Next
    Next --> More{{"More chunks?"}}
    More -->|"Yes"| Replies
    More -->|"No"| Complete["Report complete"]
    Mode -->|"Webhook"| Combined["Combine summary and chunks"]
    Combined --> WebhookChunks["Split combined text"]
    WebhookChunks --> WebhookSend["Send chunks as webhook messages"]
    WebhookSend --> Complete
    Mode -->|"Fallback"| LogReport["Log summary and chunks"]
    LogReport --> Complete
```

## Chunking Behavior

The private `splitIntoChunks` helper builds chunks line by line:

1. Split the input on newline characters.
2. Add lines to the current chunk while the resulting length remains within the configured maximum.
3. Start a new chunk before a line that would exceed the maximum, provided the current chunk is not empty.
4. Append the final non-empty chunk.

The maximum constant is `3000` characters. The algorithm favors preserving complete lines over strict enforcement of the limit. A single line longer than 3,000 characters is not subdivided and can therefore produce a chunk larger than the nominal maximum. Empty input produces no chunks.

For bot reports, only `details` is chunked. The summary is always sent separately as the root message. For webhook reports, the summary is concatenated with the details before a second chunking pass, so the summary participates in the webhook chunk size.

## Error Handling And Observability

Slack Client catches SDK and I/O failures at the delivery boundary:

| Operation | Failure condition | Behavior |
| --- | --- | --- |
| Bot message | `IOException`, `SlackApiException`, or non-OK Slack response | Log an error; return normally. |
| Webhook message | `IOException` or response code other than `200` | Log an error; return normally. |
| Bot threaded summary | Exception or non-OK summary response | Log an error; do not send detail replies when the summary fails. |
| Bot threaded reply | Non-OK reply response | Log an error; continue with later chunks. |
| No configured transport | Missing valid bot pair and missing webhook URL | Log a warning and then log the notification text. |

The fallback path logs each line separately. This keeps multi-line reports readable in line-oriented logging systems, but it also means the fallback is an observability mechanism rather than a durable notification queue.

## Configuration And Security Considerations

Slack Client receives credentials and endpoints through constructor arguments. The class does not load configuration, rotate tokens, validate URL schemes, or redact values itself. The owning listener or service configuration layer is responsible for:

- Supplying the bot token and channel ID as a matching pair.
- Protecting the bot token and webhook URL as secrets.
- Avoiding accidental inclusion of credentials in ordinary application logs.
- Selecting the appropriate channel or webhook for the test environment.
- Handling lifecycle and replacement of the client when configuration changes.

The class logs message content in fallback mode and logs Slack response errors in failure paths. Callers should avoid placing secrets or sensitive test data in notification text.

## Operational Characteristics

- **Synchronous delivery:** Each SDK call completes before the public method returns.
- **No retry policy:** Failed sends are logged once; Slack Client does not retry or back off.
- **No durability:** Messages are not queued or persisted locally.
- **Bot report ordering:** Summary and replies are sent sequentially, preserving chunk order.
- **Webhook report ordering:** Combined chunks are sent sequentially, but Slack receives them as separate non-threaded messages.
- **Failure isolation:** Transport failures are contained within the client and do not escape through the public methods.
- **SDK dependency:** Slack protocol behavior is delegated to the Slack Java SDK types `Slack`, `Payload`, `ChatPostMessageResponse`, and `WebhookResponse`.

## Extension Guidance

Changes to Slack Client should preserve the transport selection contract unless all callers are reviewed. In particular:

- Keep bot mode ahead of webhook mode when both are configured.
- Preserve the no-throw behavior expected by notification callers.
- Keep report chunk ordering deterministic.
- Treat webhook threading as a separate capability rather than assuming that sequential webhook posts form a Slack thread.
- Add tests for blank credentials, empty details, long single-line details, failed summaries, failed replies, non-200 webhook responses, and mixed bot plus webhook configuration.

## Summary

Slack Client is a boundary adapter for test-service notifications. It provides a compact API for single messages and reports, prefers authenticated bot delivery, supports webhook delivery as a fallback, and degrades to logs when Slack is unavailable or unconfigured. Its most important behavioral distinction is that bot reports are true Slack threads while webhook reports are a sequence of standalone messages.
