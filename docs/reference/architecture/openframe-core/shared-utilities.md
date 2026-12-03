# Shared Utilities

The Shared Utilities module is the reusable utility layer of the `openframe-core` library. It provides small, dependency-light contracts and helpers used by OpenFrame services for asset URL resolution, connection-termination classification, notification text normalization, and canonical string normalization.

The module is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-core`, pinned by OpenFrame OSS Tenant at version `7.0.11`. The component source is maintained in the OpenFrame OSS Library repository rather than this repository.

## Purpose And Scope

Shared Utilities centralizes behavior that must remain consistent across service boundaries:

- **Asset URL resolution:** defines an extension point for resolving tenant- or deployment-specific asset URLs.
- **Client disconnect detection:** distinguishes expected remote connection termination from server-side failures.
- **Plain-text conversion:** turns HTML and common Markdown notification content into compact, display-safe text and excerpts.
- **String normalization:** provides a null-safe, locale-independent lower-and-trim operation.

The module intentionally contains no application workflow or persistence logic. It is consumed by higher-level OpenFrame components, which decide when to invoke these contracts and helpers.

## Architecture Overview

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] --> Core["openframe-core 7.0.11"]
    Core --> Assets["AssetsBaseUrlProvider"]
    Core --> Disconnect["ClientDisconnectClassifier"]
    Core --> Text["PlainText"]
    Core --> Strings["Strings"]
    Assets --> Resolver["Download link resolution"]
    Disconnect --> Reactive["Reactive and Netty error handling"]
    Text --> Notifications["Notification and push text"]
    Strings --> Inputs["Canonical user or configuration input"]
```

`AssetsBaseUrlProvider` is an interface, while the remaining components are static or utility-style helpers. This keeps the common module usable by services that need shared semantics without importing a service-specific implementation.

## Component Responsibilities

### Assets Base URL Provider

`AssetsBaseUrlProvider` is a single-method extension point in `com.openframe.core.service`. Implementations return the base URL used to replace the `{assetsBaseUrl}` placeholder in download-link templates.

Behavior:

- A non-blank value supplies the dynamically resolved asset base URL.
- A blank or null value tells the downstream resolver to fall back to the static `openframe.assets.base-url` property.
- The interface does not provide a default implementation.
- The contract allows a tenant-aware deployment to derive an URL from the current tenant or request context.

The interface is located in `openframe-core` so implementors do not need to depend on a NATS messaging module merely to provide asset URL resolution. The associated download-link resolver performs the fallback behavior outside this module.

**Source:** [AssetsBaseUrlProvider.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/service/AssetsBaseUrlProvider.java)

### Client Disconnect Classifier

`ClientDisconnectClassifier` exposes `isClientDisconnect(Throwable error)`, which identifies failures caused by the remote peer closing a connection. Typical causes include a browser navigation, an agent reconnect, or a load balancer terminating an idle stream.

The classifier:

1. Returns `false` for a null error.
2. Unwraps Reactor exceptions before inspecting the throwable chain.
3. Walks each cause while tracking object identity to avoid cycles.
4. Recognizes Reactor Netty `AbortedException` and `PrematureCloseException`.
5. Recognizes `ClosedChannelException` and its platform-specific subclasses.
6. Examines `IOException` messages for case-insensitive indicators such as `broken pipe`, `connection reset`, `prematurely closed`, and `connection has been closed`.
7. Returns `false` when no known disconnect condition is found.

This classification is deliberately conservative. An arbitrary exception or an unrelated `IOException` is not treated as a client disconnect unless its type or message matches the known conditions.

```mermaid
flowchart TD
    Start["Throwable received"] --> NullCheck{"Is the throwable null?"}
    NullCheck -->|"yes"| FalseNull["Return false"]
    NullCheck -->|"no"| Unwrap["Unwrap Reactor exception"]
    Unwrap --> Visit["Visit throwable and causes"]
    Visit --> KnownType{"Known disconnect type?"}
    KnownType -->|"yes"| TrueType["Return true"]
    KnownType -->|"no"| IoCheck{"IOException with known message?"}
    IoCheck -->|"yes"| TrueMessage["Return true"]
    IoCheck -->|"no"| MoreCauses{"More unseen causes?"}
    MoreCauses -->|"yes"| Visit
    MoreCauses -->|"no"| FalseUnknown["Return false"]
```

**Source:** [ClientDisconnectClassifier.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/util/ClientDisconnectClassifier.java)

### Plain Text

`PlainText` converts rich notification content into normalized plain text and provides character- or byte-bounded excerpts. It is intended for one-line notification surfaces and push titles, where retaining markup or paragraph layout is undesirable.

#### Sanitization Pipeline

`sanitize(String value)` returns null when the input is null, empty, or whitespace-only. Otherwise it applies the following ordered transformations:

1. Removes HTML-like tags.
2. Replaces Markdown images with their alternative text.
3. Replaces Markdown links with their link text.
4. Removes emphasis markers for bold, italic, and strikethrough forms.
5. Removes inline and fenced code markers while retaining code content.
6. Removes leading Markdown heading markers.
7. Removes mid-line heading markers.
8. Removes blockquote markers.
9. Removes unordered and ordered list markers.
10. Collapses all remaining whitespace to single spaces and trims the result.

The transformation order is part of the behavior: image and link text are preserved before formatting markers are removed. The implementation comments also identify parity with the web client's notification markup stripping behavior as an important compatibility constraint.

#### Excerpt Operations

`sanitizeAndExcerpt(String value, int maxChars)` sanitizes first and then applies character-based excerpting.

`excerpt(String value, int maxChars)` follows these rules:

- Null remains null.
- A non-positive limit disables truncation and returns the original value.
- Values within the limit are returned unchanged.
- Truncated values reserve space for the Unicode ellipsis character `…`.
- A cut is adjusted to avoid splitting a UTF-16 surrogate pair.
- If the cut lands inside a word, the result backs off to the preceding space when possible.
- Trailing whitespace and selected punctuation are removed before the ellipsis is appended.

`excerptToBytes(String value, int maxBytes)` applies the same general excerpt model using UTF-8 byte length instead of Java character count. It iterates by Unicode code point, ensuring that the byte budget does not split a code point. If the byte budget cannot accommodate the ellipsis, the method returns an empty string for a non-null over-limit value.

```mermaid
flowchart LR
    Input["Rich notification text"] --> Sanitize["Strip markup"]
    Sanitize --> Collapse["Collapse whitespace"]
    Collapse --> Limit{"Apply limit?"}
    Limit -->|"characters"| CharExcerpt["Code-point-safe character excerpt"]
    Limit -->|"UTF-8 bytes"| ByteExcerpt["Code-point-safe byte excerpt"]
    CharExcerpt --> Boundary["Back off word boundary and punctuation"]
    ByteExcerpt --> Boundary
    Boundary --> Output["Plain text with ellipsis when truncated"]
```

The helper is not an HTML or Markdown parser. Its patterns target the supported notification markup forms and should be treated as presentation normalization rather than full document interpretation.

**Source:** [PlainText.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/util/PlainText.java)

### Strings

`Strings.lowerTrimmed(String value)` provides canonical lower-case normalization:

- Null, empty, and whitespace-only input returns null.
- Text is trimmed before case conversion.
- Conversion uses `Locale.ROOT`, making behavior independent of the host machine's locale.

This is appropriate for identifiers and comparison values where surrounding whitespace and locale-specific casing should not affect equality. It does not validate the resulting content or perform Unicode normalization.

**Source:** [Strings.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/util/Strings.java)

## Component Interaction

The components do not call one another directly. They form independent policy primitives that higher-level services compose according to their use case.

```mermaid
sequenceDiagram
    participant Service as OpenFrame service
    participant Provider as AssetsBaseUrlProvider
    participant Resolver as Download resolver
    participant Error as ClientDisconnectClassifier
    participant Text as PlainText
    participant Normalize as Strings

    Service->>Provider: Resolve deployment asset base URL
    Provider-->>Resolver: Return URL or blank
    Resolver-->>Service: Produce download link
    Service->>Error: Classify reactive failure
    Error-->>Service: Disconnect or server fault
    Service->>Text: Sanitize notification content
    Text-->>Service: Plain text or excerpt
    Service->>Normalize: Normalize comparison input
    Normalize-->>Service: Trimmed lower-case value or null
```

## Runtime Data Flows

### Asset Link Resolution

1. A higher-level service creates or processes a download-link template containing `{assetsBaseUrl}`.
2. If an `AssetsBaseUrlProvider` bean exists, the resolver asks it for the current base URL.
3. A non-blank provider result is substituted into the template.
4. A null or blank result causes the resolver to use `openframe.assets.base-url`.
5. The resulting link is returned to the caller.

The provider itself does not read configuration, inspect requests, or construct links.

### Reactive Disconnect Handling

1. A reactive operation raises a Reactor, Netty, channel, or I/O exception.
2. The caller passes the throwable to `ClientDisconnectClassifier.isClientDisconnect`.
3. The classifier unwraps and traverses the cause chain.
4. Known disconnect types and messages are treated as expected peer termination.
5. Callers can suppress noisy error reporting or choose a non-failure response for that case; this policy remains outside Shared Utilities.

### Notification Normalization

1. A service receives text that may contain HTML or supported Markdown.
2. `PlainText.sanitize` removes presentation syntax and normalizes whitespace.
3. The service optionally applies `excerpt` or `excerptToBytes` for a target surface.
4. The resulting value is suitable for one-line notifications, push titles, or bounded transport fields.

### Canonical String Handling

1. A caller supplies a potentially padded or inconsistently cased value.
2. `Strings.lowerTrimmed` checks whether meaningful text exists.
3. The value is trimmed and lower-cased with `Locale.ROOT`.
4. The normalized value is used for stable comparisons or lookup keys.

## Dependencies And Integration Boundaries

Shared Utilities is part of `com.openframe.oss:openframe-core` and is consumed at runtime by this repository through the OpenFrame OSS Library dependency pinned at `7.0.11`.

The implementation has these notable boundaries:

- `AssetsBaseUrlProvider` defines a contract without coupling consumers to the download or messaging implementation.
- `ClientDisconnectClassifier` uses Reactor and Reactor Netty exception types, but does not depend on a particular service's error-reporting policy.
- `PlainText` uses Java UTF-8 and regular-expression facilities plus Spring's `StringUtils.hasText` for blank-value detection.
- `Strings` uses Spring's `StringUtils.hasText` and Java's root locale.

```mermaid
flowchart TD
    Library["OpenFrame OSS Library"] --> CoreArtifact["com.openframe.oss:openframe-core"]
    CoreArtifact --> Shared["Shared Utilities"]
    Shared --> Contract["Asset URL contract"]
    Shared --> Classification["Disconnect classification"]
    Shared --> Formatting["Text formatting"]
    Shared --> Normalization["String normalization"]
    Contract --> Deployment["Deployment-specific implementation"]
    Classification --> ReactiveStack["Reactor and Netty stack"]
    Formatting --> NotificationSurface["Notification and push surfaces"]
    Normalization --> DomainServices["Higher-level domain services"]
```

## Operational Considerations

- **Provider fallback:** A provider returning null or blank is not an error by contract; it intentionally delegates to the static asset base URL property.
- **Disconnect logging:** A classified disconnect is an expected transport event, but callers should still decide whether metrics or tracing should record it.
- **Message matching:** IOException classification depends on a small set of case-insensitive message fragments. New platform-specific messages may require an implementation update.
- **Markup support:** `PlainText` supports the patterns encoded in its regular expressions, not arbitrary HTML or full Markdown syntax.
- **Length units:** Character limits and UTF-8 byte limits are different constraints. Callers should select `excerpt` or `excerptToBytes` based on the receiving system's actual limit.
- **Null propagation:** All four utilities deliberately use null-friendly contracts in different ways. Callers should preserve or handle null rather than assuming an empty string.
- **Locale stability:** `Strings.lowerTrimmed` is safe for machine-oriented normalization because it uses `Locale.ROOT`; it should not be used as a user-facing localization mechanism.

## Maintenance Guidance

Changes to this module can affect multiple OpenFrame services even when those services do not directly own the source files. In particular:

- Keep the `PlainText` rule order aligned with the web client's notification stripping behavior.
- Add disconnect signatures only when they represent expected remote termination, otherwise genuine faults may be hidden.
- Preserve the null and blank semantics of the asset provider and string helper contracts.
- Test Unicode supplementary characters when changing excerpt logic.
- Test both character and byte boundaries for `PlainText` truncation.
- Keep source and behavior documentation aligned with the OpenFrame OSS Library version consumed by OpenFrame OSS Tenant.

## Summary

Shared Utilities provides the common policies that sit beneath OpenFrame service workflows: dynamic asset URL extension, expected disconnect classification, notification text cleanup and bounded excerpts, and locale-stable string normalization. Its small, independent components allow service modules to share consistent behavior without importing application-specific orchestration or persistence concerns.
