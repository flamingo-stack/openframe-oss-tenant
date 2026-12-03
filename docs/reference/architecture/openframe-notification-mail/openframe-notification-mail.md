# Openframe Notification Mail

## Purpose

The Openframe Notification Mail module provides the application-facing email delivery abstraction used by OpenFrame services. It supplies two Spring-managed implementations of the shared `EmailService` contract:

- `SmtpEmailService`, which sends plain-text messages through Spring's `JavaMailSender`.
- `HubspotApiEmailService`, which sends transactional messages through the HubSpot single-send API using configured email templates.

The module is consumed by OpenFrame OSS Tenant services through the pinned Maven artifact `com.openframe.oss:openframe-notification-mail:7.0.11`. The implementation runs inside the tenant service applications; it is not a standalone process or HTTP service.

## Position in OpenFrame OSS Tenant

Openframe Notification Mail is an upstream library module from the OpenFrame OSS Library repository. The tenant repository assembles it with the application and service-core artifacts that need notification delivery. The repository's ecosystem metadata records the following dependency edge:

- `flamingo-stack/openframe-oss-tenant` consumes `com.openframe.oss:openframe-notification-mail` version `7.0.11` from `flamingo-stack/openframe-oss-lib`.

The source implementation is maintained in the upstream library:

- [HubspotApiEmailService source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-notification-mail/src/main/java/com/openframe/notification/mail/service/HubspotApiEmailService.java)
- [SmtpEmailService source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-notification-mail/src/main/java/com/openframe/notification/mail/service/SmtpEmailService.java)

## Architecture Overview

Both providers implement the same notification contract, while Spring property conditions ensure that only the configured provider is registered as the active service.

```mermaid
flowchart LR
    Caller["Application notification caller"] --> Contract["EmailService contract"]
    Contract --> Provider{{"Configured provider?"}}
    Provider -->|"smtp or missing"| SMTP["SmtpEmailService"]
    Provider -->|"hubspot-api"| HubSpot["HubspotApiEmailService"]
    SMTP --> MailSender["Spring JavaMailSender"]
    MailSender --> SMTPServer["Configured SMTP server"]
    HubSpot --> WebClient["Spring WebClient"]
    WebClient --> HubSpotAPI["HubSpot single-send API"]
```

### Provider Selection

`SmtpEmailService` is conditional on `openframe.mail.provider=smtp` and also uses `matchIfMissing=true`. SMTP is therefore the default implementation when no provider is explicitly selected.

`HubspotApiEmailService` is conditional on `openframe.mail.provider=hubspot-api`. When this value is selected, the HubSpot implementation is created and the SMTP implementation is not selected by its condition.

The module does not define fallback behavior between providers after a send failure. Provider selection happens during Spring bean creation, and delivery failures propagate from the selected transport.

## Notification Operations

The provider contract exposes these notification categories:

| Operation | SMTP | HubSpot API | Data used |
|---|---:|---:|---|
| Invitation email | Supported | Supported | Recipient and invitation identifier or link |
| Password reset email | Supported | Supported | Recipient and reset token or link |
| Email verification email | Not supported | Supported | Recipient and verification token or link |
| Ownership transfer email | Supported | Supported | Recipient |
| Account deletion email | Supported | Supported | Recipient |
| Download link email | Not supported | Supported | Recipient and download identifier |
| Generic templated send | Not exposed by the SMTP implementation | Supported | Template identifier, recipient, subject, and custom properties |

### Invitation and Password Reset

Both implementations construct a link from a configured template:

- Invitation links replace `{id}` with the invitation identifier.
- Password-reset links replace `{token}` with the reset token.

SMTP embeds the resulting link directly in a plain-text message. HubSpot sends the link as the template custom property named `link`.

### Email Verification

Email verification is deliberately provider-specific. HubSpot sends a templated verification message using the configured verification link template and email ID. SMTP throws `UnsupportedOperationException`, so deployments that require email verification must use the HubSpot provider.

### Ownership Transfer and Account Deletion

Both providers support these lifecycle notifications. SMTP generates fixed plain-text content. HubSpot selects the configured template and sends no custom properties for either operation.

### Download Links

HubSpot sends the configured download-link template with a custom property named `download_id`. SMTP does not implement this notification and throws `UnsupportedOperationException`.

## SMTP Provider

`SmtpEmailService` is a Spring `@Service` with constructor-injected `JavaMailSender`. Its supported messages are built with `SimpleMailMessage`, containing a recipient, subject, and plain-text body.

### SMTP Behavior

1. The caller invokes an operation on the `EmailService` contract.
2. The service resolves any invitation or password-reset link template.
3. The service creates a `SimpleMailMessage`.
4. `JavaMailSender.send` submits the message to the configured SMTP transport.
5. A successful submission is logged with the subject and recipient.

```mermaid
sequenceDiagram
    participant Caller
    participant SMTP as "SmtpEmailService"
    participant Sender as "JavaMailSender"
    participant Server as "SMTP server"
    Caller->>SMTP: Send supported notification
    SMTP->>SMTP: Resolve link template when required
    SMTP->>Sender: Send SimpleMailMessage
    Sender->>Server: Submit plain-text email
    Server-->>Sender: Delivery submission result
    Sender-->>SMTP: Return or throw
    SMTP-->>Caller: Complete or propagate failure
```

### SMTP Limitations

SMTP does not provide template IDs, custom properties, or provider-specific API payloads. The following calls fail immediately with an explicit unsupported-operation exception:

- `sendEmailVerificationEmail`
- `sendDownloadLinkEmail`

The SMTP implementation also does not define `send(String templateId, ...)` as a public generic templating operation in the provided component. Generic template delivery is a HubSpot capability.

## HubSpot API Provider

`HubspotApiEmailService` is a conditional Spring `@Service` that uses a `WebClient` initialized after construction. Its `@PostConstruct` method creates a client with the configured HubSpot base URL.

### HubSpot Request Flow

For each send, the service creates a JSON payload with three logical sections:

- `emailId`: the configured HubSpot transactional email template identifier.
- `message`: recipient, sender, and subject.
- `customProperties`: template variables such as `link` or `download_id`.

The client posts the payload to `/marketing/v4/email/single-send` with a bearer token and `application/json` content type.

```mermaid
flowchart TD
    Start["Notification requested"] --> Select["Select configured HubSpot template"]
    Select --> Properties["Build custom properties"]
    Properties --> Payload["Build email payload"]
    Payload --> Request["POST single-send endpoint"]
    Request --> Status{{"2xx response?"}}
    Status -->|"yes"| Success["Release response body and log success"]
    Status -->|"no"| ErrorBody["Read response body"]
    ErrorBody --> Failure["Raise IllegalStateException"]
```

The reactive request is terminated with `block()`, so the public send methods behave synchronously from the caller's perspective. A successful 2xx response releases its body and completes. A non-2xx response is converted into an `IllegalStateException` containing the HTTP status and response body.

### HubSpot Logging and Sensitive Data

The implementation intentionally does not log the request payload. This prevents recipients and working password-reset or verification links from appearing in logs. Debug logging identifies the operation and template ID, while info logging records successful delivery context without logging the payload.

## Configuration Reference

The following keys are read by the provided implementations.

### Provider Selection and Sender Identity

| Property | Used by | Purpose |
|---|---|---|
| `openframe.mail.provider` | Both conditions | Selects `smtp` or `hubspot-api`; SMTP is the default when absent |
| `openframe.mail.from` | HubSpot | Sender address placed in the HubSpot message payload |

SMTP transport properties are supplied through Spring Boot mail configuration and are consumed by `JavaMailSender`. The exact SMTP property set is outside the provided module components.

### Link Templates

| Property | Default | Used for |
|---|---|---|
| `openframe.invitations.link-template` | Empty string | Invitation link, with `{id}` replaced |
| `openframe.password-reset.link-template` | Empty string | Password-reset link, with `{token}` replaced |
| `openframe.email-verify.link-template` | Empty string | HubSpot verification link, with `{token}` replaced |

The templates are treated as strings and substituted directly. The implementations do not validate that a placeholder exists before sending.

### HubSpot Settings

| Property | Default | Purpose |
|---|---|---|
| `openframe.mail.hubspot.access-token` | Required | Bearer token for HubSpot API authorization |
| `openframe.mail.hubspot.base-url` | Required | Base URL used to construct the `WebClient` |
| `openframe.mail.hubspot.invitation-email-id` | Empty string | Invitation template ID |
| `openframe.mail.hubspot.reset-email-id` | Empty string | Password-reset template ID |
| `openframe.mail.hubspot.verify-email-id` | Empty string | Email-verification template ID |
| `openframe.mail.hubspot.owner-transfer-email-id` | Empty string | Ownership-transfer template ID |
| `openframe.mail.hubspot.delete-account-email-id` | Empty string | Account-deletion template ID |
| `openframe.mail.hubspot.download-link-email-id` | Empty string | Download-link template ID |

The component declares template ID defaults as empty strings, but the resulting provider requests still depend on valid IDs configured for the enabled notification types.

## Failure and Operational Semantics

- Transport errors from `JavaMailSender` propagate to the caller.
- Unsupported SMTP operations fail synchronously with `UnsupportedOperationException`.
- HubSpot non-2xx responses fail with `IllegalStateException` after the response body is read.
- HubSpot calls are made with `block()`, so callers should account for network latency and failures on the calling thread.
- The module does not show retry, queueing, persistence, or delivery-status reconciliation logic.
- HubSpot request payloads are intentionally excluded from logs because they may contain recipients and active links.

## Security Considerations

- Keep `openframe.mail.hubspot.access-token` in secret-managed configuration rather than source control.
- Treat invitation, password-reset, and verification links as credentials while they are valid.
- Avoid enabling request or body logging around the HubSpot `WebClient`, because transport-level body logging could expose the same sensitive data that the service-level logs omit.
- Configure sender and template identifiers per environment; an incorrect template ID can cause provider rejection or an unintended message template.
- Use HubSpot when email verification or download-link notifications are required, since the SMTP implementation explicitly does not support those operations.

## Component Responsibilities

| Component | Responsibility | Source |
|---|---|---|
| `HubspotApiEmailService` | Conditional HubSpot implementation, template selection, payload construction, authenticated API request, response validation, and sensitive-payload-safe logging | [Upstream source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-notification-mail/src/main/java/com/openframe/notification/mail/service/HubspotApiEmailService.java) |
| `SmtpEmailService` | Default SMTP implementation, plain-text message construction, supported-operation delivery, and explicit unsupported-operation failures | [Upstream source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-notification-mail/src/main/java/com/openframe/notification/mail/service/SmtpEmailService.java) |

## End-to-End Selection Summary

```mermaid
flowchart LR
    Config["openframe.mail.provider"] --> Decision{{"Provider configured?"}}
    Decision -->|"missing or smtp"| Plain["Plain-text SMTP notifications"]
    Decision -->|"hubspot-api"| Templates["HubSpot template notifications"]
    Plain --> SupportedSMTP["Invitation, reset, ownership, deletion"]
    Plain --> UnsupportedSMTP["Verification and download link rejected"]
    Templates --> SupportedHubSpot["Invitation, reset, verification, ownership, deletion, download link"]
```

Openframe Notification Mail therefore acts as a small policy and transport boundary: callers use notification operations, while deployment configuration determines whether messages are rendered as local plain text over SMTP or as provider-managed HubSpot templates.