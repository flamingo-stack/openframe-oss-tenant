# Text And String Utilities

The Text And String Utilities module provides small, reusable Java utilities for common text normalization, plain-text extraction, bounded excerpts, identifier normalization, and classification of client-side connection closures. It is part of the `openframe-core` library supplied by OpenFrame OSS Library and is consumed at runtime by services in the OpenFrame OSS Tenant.

The module contains three public utility classes:

- `PlainText` converts HTML and selected Markdown into notification-safe plain text and creates character- or UTF-8-byte-bounded excerpts.
- `Strings` normalizes non-blank strings by trimming and lowercasing with the root locale.
- `ClientDisconnectClassifier` identifies expected remote-connection termination errors while traversing wrapped causes.

## Module Position

The implementation comes from the `com.openframe.oss:openframe-core` artifact in OpenFrame OSS Library. The repository ecosystem records the OpenFrame OSS Library dependency at version `7.0.11`; the supplied source headers identify the exact source revision used for these components.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] --> Core["openframe-core library"]
    Core --> Utilities["Text And String Utilities"]
    Utilities --> PlainText["PlainText"]
    Utilities --> Strings["Strings"]
    Utilities --> Disconnect["ClientDisconnectClassifier"]
    PlainText --> Notifications["Notification and push text"]
    Strings --> Keys["Normalized identifiers"]
    Disconnect --> ErrorHandling["Reactive connection error handling"]
```

## Responsibilities

| Utility | Primary responsibility | Main output |
| --- | --- | --- |
| `PlainText` | Remove supported markup, normalize whitespace, and bound text | `String` or `null` |
| `Strings` | Trim and case-normalize meaningful input | Lowercase `String` or `null` |
| `ClientDisconnectClassifier` | Distinguish expected client disconnects from server faults | `boolean` |

These classes are stateless. `PlainText` and `ClientDisconnectClassifier` use private constructors and static methods, while Lombok's `@UtilityClass` generates equivalent utility semantics for `Strings`.

## Architecture Overview

The module has no persistence, configuration, network calls, or mutable shared state. Its dependencies are deliberately narrow: Java standard-library text and exception APIs, Spring's `StringUtils`, Lombok, and Reactor Netty/Reactor exception types.

```mermaid
flowchart TD
    Input["Application input"] --> TextPath["PlainText sanitization and excerpt path"]
    Input --> StringPath["Strings normalization path"]
    Error["Reactive or I/O throwable"] --> DisconnectPath["ClientDisconnectClassifier path"]
    TextPath --> Markup["Ordered markup removal"]
    Markup --> Whitespace["Whitespace collapse"]
    Whitespace --> Limits["Character or byte limit"]
    StringPath --> Presence["Spring hasText check"]
    Presence --> Locale["Trim and Locale.ROOT lowercase"]
    DisconnectPath --> Unwrap["Reactor unwrap and cause traversal"]
    Unwrap --> Match["Exception type or message matching"]
    Limits --> TextResult["Plain text result"]
    Locale --> StringResult["Normalized string result"]
    Match --> DisconnectResult["Disconnect classification"]
```

## PlainText

`PlainText` is the main text-processing component. It is designed for content that may originate as rich notification or Markdown-like text but must be rendered as a compact, single-line plain-text value.

### Sanitization Pipeline

`sanitize(String value)` performs the following steps:

1. Returns `null` when the input does not contain text according to Spring's `StringUtils.hasText`.
2. Removes HTML-like tags matching `<[^>]+>`.
3. Converts Markdown images to their alt text. The image destination is discarded.
4. Converts Markdown links to their visible link text. The destination is discarded.
5. Removes emphasis delimiters for one to three asterisks or underscores and strikethrough delimiters.
6. Removes backtick delimiters from inline or fenced code-like spans while preserving the code body.
7. Removes line-start Markdown headings and replaces mid-line heading markers with a space.
8. Removes blockquote markers.
9. Removes unordered and ordered list markers.
10. Collapses all whitespace, including paragraph and line breaks, into single spaces and trims the result.
11. Returns `null` if markup removal and whitespace normalization leave no content.

The replacement order is intentional. It mirrors the web client's notification-markup stripping order, so changing the order can cause server-generated text and client-rendered text to diverge.

```mermaid
flowchart LR
    Raw["Raw text"] --> HTML["Remove HTML tags"]
    HTML --> Images["Extract image alt text"]
    Images --> Links["Extract link text"]
    Links --> Emphasis["Remove emphasis markers"]
    Emphasis --> Code["Remove code markers"]
    Code --> Headings["Remove heading markers"]
    Headings --> Quote["Remove blockquote markers"]
    Quote --> Lists["Remove list markers"]
    Lists --> Collapse["Collapse whitespace"]
    Collapse --> Result["Plain text or null"]
```

### Excerpting By Characters

`sanitizeAndExcerpt(String value, int maxChars)` composes sanitization and character-based excerpting. It first calls `sanitize`, then passes the result to `excerpt`.

`excerpt(String value, int maxChars)` follows these rules:

- `null` remains `null`.
- A non-positive limit returns the original value without truncation.
- Text at or below the limit is returned unchanged.
- The Unicode ellipsis character (`…`) is reserved as part of the limit.
- If the limit cannot accommodate the ellipsis, the method returns only `…`.
- The cut is adjusted to avoid splitting a UTF-16 surrogate pair.
- When the cut lands inside a word, the text backs off to the last space when one exists.
- If the cut is already at whitespace, no unnecessary word is removed.
- Trailing whitespace and selected punctuation are removed before appending the ellipsis.

The character limit is based on Java string length, while the surrogate-safe adjustment prevents a low surrogate from becoming detached from its preceding high surrogate.

### Excerpting By UTF-8 Bytes

`excerptToBytes(String value, int maxBytes)` is intended for limits imposed by byte-oriented transports or storage fields.

Its behavior differs from character excerpting in several important ways:

- It measures the UTF-8 encoding length rather than Java character length.
- It iterates by Unicode code point, so supplementary characters are considered as complete code points.
- The UTF-8 size of `…` is reserved from the byte budget.
- If the limit cannot accommodate the ellipsis, the method returns an empty string.
- The same word-boundary and trailing-punctuation cleanup used by character excerpts is applied after the byte-safe cut.

This means a byte-limited excerpt can be shorter than a character-limited excerpt for non-ASCII content.

### Supported Markup Patterns

| Pattern category | Treatment |
| --- | --- |
| HTML-like tags | Removed |
| Markdown image | Alt text retained |
| Markdown link | Link text retained |
| Emphasis and strikethrough | Delimiters removed |
| Inline or fenced backticks | Code body retained |
| Line-start heading | Marker removed |
| Mid-line heading marker | Replaced with a space |
| Blockquote marker | Removed |
| Ordered or unordered list marker | Removed |
| Other unsupported syntax | Preserved as ordinary text |

The implementation is intentionally regex-based rather than a full HTML or Markdown parser. It should therefore be treated as a focused notification-text sanitizer, not as a general-purpose document sanitizer.

## Strings

`Strings.lowerTrimmed(String value)` normalizes values used as case-insensitive identifiers or lookup keys:

1. `StringUtils.hasText` rejects `null`, empty strings, and strings containing only whitespace.
2. Meaningful values are trimmed.
3. The result is lowercased with `Locale.ROOT`.
4. Blank input returns `null` rather than an empty string.

Using `Locale.ROOT` makes normalization deterministic across host locales and avoids language-specific casing behavior. The method does not perform Unicode normalization, internal whitespace collapsing, punctuation removal, or validation.

```mermaid
flowchart TD
    Value["Input value"] --> HasText{"Contains text?"}
    HasText -->|"No"| Null["Return null"]
    HasText -->|"Yes"| Trim["Trim surrounding whitespace"]
    Trim --> Lower["Lowercase with Locale.ROOT"]
    Lower --> Normalized["Return normalized string"]
```

## ClientDisconnectClassifier

`ClientDisconnectClassifier.isClientDisconnect(Throwable error)` identifies failures that normally mean the remote peer closed a connection rather than the server experiencing an application fault.

Typical examples include a client navigating away, an agent reconnecting, or a load balancer closing an idle stream.

### Classification Algorithm

The method applies the following process:

1. A `null` throwable returns `false`.
2. The initial throwable is passed through Reactor's `Exceptions.unwrap`.
3. The unwrapped throwable and each cause are visited in order.
4. An identity-based set prevents cycles in malformed cause chains.
5. A throwable is classified as a disconnect when it is one of the supported exception types or an `IOException` with a recognized message.
6. The first matching throwable returns `true`; otherwise the method returns `false`.

```mermaid
flowchart TD
    Throwable["Throwable"] --> NullCheck{"Is null?"}
    NullCheck -->|"Yes"| False["Return false"]
    NullCheck -->|"No"| Unwrap["Reactor Exceptions.unwrap"]
    Unwrap --> Seen["Track throwable identity"]
    Seen --> TypeCheck{"Disconnect type?"}
    TypeCheck -->|"Yes"| True["Return true"]
    TypeCheck -->|"No"| IoCheck{"IOException message matches?"}
    IoCheck -->|"Yes"| True
    IoCheck -->|"No"| CauseCheck{"Unseen cause exists?"}
    CauseCheck -->|"Yes"| Seen
    CauseCheck -->|"No"| False
```

### Recognized Exception Types

The following exception types are always treated as client disconnects:

- Reactor Netty `AbortedException`.
- `ClosedChannelException`, including subclasses such as stackless closed-channel variants.
- Reactor Netty `PrematureCloseException`.

Platform-specific Netty native I/O exceptions are not referenced directly. Instead, their `IOException` messages are checked so the utility does not require a platform-classifier dependency.

### Recognized I/O Messages

For `IOException` instances, the message is lowercased with `Locale.ROOT` and matched for these phrases:

- `broken pipe`
- `connection reset`
- `prematurely closed`
- `connection has been closed`

A missing I/O message is not considered a match. Other exception types and unrelated messages return `false` unless a matching cause appears later in the chain.

## Component Interaction

The utilities are independent, but application code can combine them at boundaries where text and transport behavior meet. For example, a reactive handler may classify a disconnect before logging an error, while notification preparation sanitizes and bounds user-visible content.

```mermaid
sequenceDiagram
    participant Handler as Reactive handler
    participant Classifier as ClientDisconnectClassifier
    participant Formatter as PlainText
    participant Sink as Notification or log sink
    Handler->>Classifier: Classify throwable
    Classifier-->>Handler: Disconnect or server fault
    Handler->>Formatter: Sanitize and excerpt content
    Formatter-->>Handler: Bounded plain text
    Handler->>Sink: Emit appropriate result
```

This diagram represents composition at the application boundary, not a direct dependency between the three utility classes.

## Edge Cases And Operational Guidance

### Text Handling

- `sanitize` returns `null` for blank input and for input that becomes empty after processing.
- HTML-like removal is pattern-based and should not be assumed to provide complete HTML security sanitization.
- Markdown destinations are intentionally discarded, so the result is suitable for display text rather than link preservation.
- Excerpting does not re-sanitize its input. Call `sanitizeAndExcerpt` when both operations are required.
- Non-positive excerpt limits disable truncation rather than producing an empty result.
- Character excerpts and byte excerpts have different budgets because UTF-8 characters can occupy multiple bytes.
- Only a defined set of trailing punctuation characters is removed before the ellipsis: whitespace, comma, semicolon, colon, period, and hyphen.

### Identifier Handling

- `lowerTrimmed` converts blank input to `null`; callers should not assume an empty-string result.
- Internal spaces and punctuation remain unchanged.
- Locale-independent lowercasing is appropriate for stable keys but does not replace domain-specific validation.

### Connection Handling

- The classifier is intended to suppress or downgrade expected disconnect noise, not to determine whether a request is safe to retry.
- A matching cause anywhere in the chain is sufficient for `true`.
- Cause-cycle protection is based on object identity rather than `equals`.
- Message matching is deliberately phrase-based because some native Netty exception classes are platform-specific.
- A genuine application exception nested inside a disconnect exception can still be classified as a disconnect if any visited cause matches; callers should apply their own retry and observability policy.

## Dependency And Source References

The three implementation files are supplied by OpenFrame OSS Library's `openframe-core` artifact. The source links below are the verified references from the component headers:

- [`ClientDisconnectClassifier`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/util/ClientDisconnectClassifier.java)
- [`PlainText`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/util/PlainText.java)
- [`Strings`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/util/Strings.java)

The source links point to the library repository because these classes are not defined in the tenant repository. The tenant consumes the library at the pinned ecosystem version documented for its dependency graph.

## Summary

Text And String Utilities is a low-level support module with three focused responsibilities:

- `PlainText` produces compact, markup-reduced text and safe excerpts for character- and byte-limited surfaces.
- `Strings` provides deterministic nullable lowercase normalization.
- `ClientDisconnectClassifier` recognizes expected remote connection termination across wrapped Reactor Netty and I/O failures.

Together, these utilities centralize boundary behavior that would otherwise be duplicated across OpenFrame services, while keeping formatting, normalization, and disconnect classification explicit and independently testable.
