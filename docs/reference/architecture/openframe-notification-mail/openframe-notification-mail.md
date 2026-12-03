# Openframe Notification Mail

## Purpose

The Openframe Notification Mail module provides the email-delivery abstraction used by OpenFrame services for account and organization notifications. It is supplied by the `com.openframe.oss:openframe-notification-mail` Maven artifact from OpenFrame OSS Library at version `7.0.11`.

The module exposes provider-specific implementations of the shared `EmailService` contract:

- `SmtpEmailService` sends supported messages through Spring's `JavaMailSender`.
- `HubspotApiEmailService` sends templated messages through the HubSpot Marketing API.

The tenant repository consumes this module as a library. The module itself does not define a standalone application, controller, persistence layer, or message broker integration.

## Architecture Overview

The provider is selected through the `openframe.mail.provider` property. SMTP is the default when the property is absent, while the HubSpot implementation is enabled explicitly with `hubspot-api`.

```mermaid
flowchart LR
    Caller["OpenFrame Service"] --> Contract["EmailService Contract"]
    Contract --> Decision{"openframe.mail.provider"}
    Decision -->|"smtp or missing"| Smtp["SmtpEmailService"]
    Decision -->|"hubspot-api"| Hubspot["HubspotApiEmailService"]
    Smtp --> MailSender["Spring JavaMailSender"]
    Hubspot --> WebClient["Spring WebClient"]
    MailSender --> SmtpProvider["Configured SMTP Server"]
    WebClient --> HubspotApi["HubSpot Marketing API"]
```

The two implementations are mutually selected by Spring Boot conditional bean registration. Both are Spring services and implement the same notification operations, but their supported message set and delivery behavior differ.

## Provider Selection

| Provider value | Implementation | Default | Delivery mechanism |
|---|---|---:|---|
| `smtp` | `SmtpEmailService` | No, but selected when the property is missing | Spring `JavaMailSender` |
| `hubspot-api` | `HubspotApiEmailService` | No | Reactive `WebClient` calling HubSpot Marketing API |

The conditions are defined on the provider classes:

- `SmtpEmailService` uses `@ConditionalOnProperty` with `havingValue = "smtp"` and `matchIfMissing = true`.
- `HubspotApiEmailService` uses `@ConditionalOnProperty` with `havingValue = "hubspot-api"`.

An application should configure one provider deliberately when it needs behavior beyond the SMTP-supported operations, especially email verification and download-link messages.

## Notification Operations

| Operation | SMTP | HubSpot API | Data passed to the message |
|---|---|---|---|
| Invitation | Supported | Supported | Invitation identifier expanded into a link |
| Password reset | Supported | Supported | Reset token expanded into a link |
| Email verification | Not supported | Supported | Verification token expanded into a link |
| Ownership transfer | Supported | Supported | No custom properties |
| Account deletion | Supported | Supported | No custom properties |
| Download link | Not supported | Supported | Download identifier as `download_id` |
| Generic template send | Not exposed by the SMTP implementation | Supported through the public `send` method | Caller-provided template ID and properties |

## Invitation And Authentication Links

Both providers construct links from configured templates rather than assembling URLs internally.

- Invitation links replace `{id}` with the invitation identifier.
- Password-reset links replace `{token}` with the reset token.
- HubSpot email-verification links replace `{token}` with the verification token.

The SMTP provider reads invitation and password-reset templates. The HubSpot provider additionally reads the email-verification template. Empty defaults are permitted by the property declarations, so deployment configuration is responsible for supplying usable templates before sending link-based notifications.

```mermaid
sequenceDiagram
    participant Service as "OpenFrame Service"
    participant Mail as "EmailService"
    participant Provider as "Selected Provider"
    participant Recipient as "Recipient Mailbox"

    Service->>Mail: sendPasswordResetEmail(to, token)
    Mail->>Provider: Expand reset template with token
    alt SMTP provider
        Provider->>Provider: Build plain-text message
        Provider->>Recipient: Send through JavaMailSender
    else HubSpot provider
        Provider->>Provider: Build template payload with link
        Provider->>Recipient: Send through HubSpot API
    end
    Provider-->>Service: Return after provider call
```

## SMTP Provider

The [SMTP provider source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-notification-mail/src/main/java/com/openframe/notification/mail/service/SmtpEmailService.java) is a synchronous, plain-text implementation.

### Supported Behavior

`SmtpEmailService` injects `JavaMailSender` and creates a `SimpleMailMessage` for each supported notification. It sets the recipient, subject, and body, then calls `mailSender.send(message)`.

The supported messages are:

- Invitation email with a registration link.
- Password-reset email with a reset link.
- Ownership-transfer email.
- Account-deleted email.

After a successful send, the service logs the subject and recipient at info level.

### Unsupported Behavior

SMTP intentionally rejects two operations by throwing `UnsupportedOperationException`:

- Email verification, because the implementation directs deployments to the HubSpot provider.
- Download-link delivery, because the implementation directs deployments to the HubSpot provider.

These failures occur before any SMTP send is attempted. Callers and operational configuration should therefore select HubSpot when those operations are part of the application flow.

## HubSpot API Provider

The [HubSpot API provider source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-notification-mail/src/main/java/com/openframe/notification/mail/service/HubspotApiEmailService.java) uses HubSpot single-send email templates.

### Initialization

At bean initialization, `@PostConstruct` creates a `WebClient` with the configured `openframe.mail.hubspot.base-url`. Each send uses the `/marketing/v4/email/single-send` path, a JSON content type, and a bearer token from `openframe.mail.hubspot.access-token`.

### Payload Shape

The provider builds a payload with three logical sections:

- `emailId`: the configured HubSpot template identifier.
- `message`: recipient, sender, and subject.
- `customProperties`: template properties such as `link` or `download_id`.

The sender is read from `openframe.mail.from`. Template IDs are configured independently for invitations, password resets, verification, ownership transfer, account deletion, and download links.

### Response Handling

The request is executed through `WebClient` and then blocked, so the public service operation completes synchronously from the caller's perspective.

- Any 2xx response is treated as success and its response body is released.
- A non-2xx response is read as text when available and converted into an `IllegalStateException` containing the status and response body.
- Debug logging records the operation context and template ID, but deliberately does not log the payload because it can contain recipients and working reset or verification links.
- Successful sends are recorded at info level without exposing the message payload.

## Configuration Reference

The following keys are read directly by the two provider implementations. Spring Mail connection properties used by `JavaMailSender` are supplied by the surrounding application and are not defined in these two source files.

| Property | Used by | Purpose |
|---|---|---|
| `openframe.mail.provider` | Both | Selects `smtp` or `hubspot-api`; missing selects SMTP |
| `openframe.mail.from` | HubSpot | Sender address placed in the HubSpot message |
| `openframe.invitations.link-template` | Both | Invitation template containing `{id}` |
| `openframe.password-reset.link-template` | Both | Reset template containing `{token}` |
| `openframe.email-verify.link-template` | HubSpot | Verification template containing `{token}` |
| `openframe.mail.hubspot.access-token` | HubSpot | Bearer token for HubSpot API authentication |
| `openframe.mail.hubspot.base-url` | HubSpot | Base URL used to construct the `WebClient` |
| `openframe.mail.hubspot.invitation-email-id` | HubSpot | Invitation template ID |
| `openframe.mail.hubspot.reset-email-id` | HubSpot | Password-reset template ID |
| `openframe.mail.hubspot.verify-email-id` | HubSpot | Verification template ID |
| `openframe.mail.hubspot.owner-transfer-email-id` | HubSpot | Ownership-transfer template ID |
| `openframe.mail.hubspot.delete-account-email-id` | HubSpot | Account-deletion template ID |
| `openframe.mail.hubspot.download-link-email-id` | HubSpot | Download-link template ID |

## Operational Considerations

### Provider Compatibility

Use SMTP when the application requires the four plain-text operations implemented by `SmtpEmailService`. Use HubSpot when email verification or download-link notifications are required, or when the application needs provider-managed templates and custom properties.

### Secret And Token Handling

The HubSpot access token is used as a bearer credential and should be supplied through the deployment's secret-management mechanism. Link-bearing payloads are intentionally excluded from debug logs. SMTP credentials are managed by the Spring Mail configuration used to construct `JavaMailSender`.

### Error Semantics

The module does not provide a retry queue, persistence-backed outbox, or fallback from one provider to the other. SMTP errors are propagated by `JavaMailSender`; unsupported SMTP operations fail explicitly. HubSpot non-2xx responses are propagated as `IllegalStateException`. Reliability, retry, alerting, and transaction-boundary decisions belong to the consuming service.

### Blocking Behavior

Although the HubSpot implementation uses the reactive `WebClient` API, it calls `block()` before returning. Consumers should treat all provider methods as synchronous and should avoid invoking them from latency-sensitive reactive event-loop code without an appropriate scheduling strategy.

## Dependency And Runtime Placement

This repository consumes the module from OpenFrame OSS Library as the pinned Maven dependency `com.openframe.oss:openframe-notification-mail:7.0.11`. The library implementation is assembled into tenant services that need notification delivery; the module does not choose which service invokes it.

At runtime, the flow is:

```mermaid
flowchart TD
    Application["Tenant Application"] --> Configuration["Spring Configuration"]
    Configuration --> BeanSelection["Conditional Bean Selection"]
    BeanSelection --> SmtpBean["SMTP Email Service"]
    BeanSelection --> HubspotBean["HubSpot API Email Service"]
    SmtpBean --> SmtpTransport["SMTP Transport"]
    HubspotBean --> HubspotTransport["HubSpot Single-Send Endpoint"]
```

## Source Components

| Component | Responsibility | Source |
|---|---|---|
| `HubspotApiEmailService` | Provider-selected HubSpot implementation, template payload construction, response validation, and sensitive-payload-safe logging | [HubspotApiEmailService.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-notification-mail/src/main/java/com/openframe/notification/mail/service/HubspotApiEmailService.java) |
| `SmtpEmailService` | Default provider implementation for supported plain-text notifications using Spring Mail | [SmtpEmailService.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-notification-mail/src/main/java/com/openframe/notification/mail/service/SmtpEmailService.java) |

## Summary

Openframe Notification Mail centralizes notification delivery behind a provider-neutral service contract while keeping transport concerns in separate Spring beans. SMTP offers a simple default for core plain-text notifications. HubSpot adds template-driven verification and download-link messages, explicit HTTP response validation, and protection against logging sensitive link payloads. The consuming application must supply the provider configuration, link templates, credentials, and any required external-service reliability policy.
