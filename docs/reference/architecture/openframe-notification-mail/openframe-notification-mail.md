# Openframe Notification Mail

Openframe Notification Mail is the provider abstraction and delivery adapter used by OpenFrame services to send account and onboarding email. It is supplied by the OpenFrame OSS Library as `com.openframe.oss:openframe-notification-mail` version `7.0.11`, which this tenant repository consumes at runtime.

The module keeps notification use cases independent from transport details. Spring selects either the default SMTP implementation or the explicitly configured HubSpot API implementation. The two implementations share the `EmailService` contract but intentionally support different notification capabilities.

## Module Scope

Openframe Notification Mail handles:

- Invitation messages containing an onboarding link.
- Password-reset messages containing a reset link.
- Email-verification messages when HubSpot is selected.
- Organization-ownership transfer notices.
- Account-deletion notices.
- Download-link messages when HubSpot is selected.
- Generic HubSpot template sends through the provider-specific `send` operation.

The module does not own user accounts, invitation persistence, token generation, link routing, SMTP server configuration, HubSpot template authoring, delivery retries, or notification auditing. Those responsibilities remain with callers, application configuration, the mail provider, or surrounding infrastructure.

## Source And Artifact Boundary

The implementation is not defined in this tenant repository. It is assembled from the pinned OpenFrame OSS Library dependency:

- Artifact: `com.openframe.oss:openframe-notification-mail`
- Version: `7.0.11`
- Source repository: [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- [HubspotApiEmailService source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-notification-mail/src/main/java/com/openframe/notification/mail/service/HubspotApiEmailService.java)
- [SmtpEmailService source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-notification-mail/src/main/java/com/openframe/notification/mail/service/SmtpEmailService.java)

The tenant application consumes the library; it does not publish a separate notification-mail implementation. The module's runtime behavior is therefore determined by the library version and the consuming service's Spring configuration.

## Architecture Overview

```mermaid
flowchart LR
    Caller["OpenFrame application service"] --> Contract["EmailService contract"]
    Config["Spring mail configuration"] --> Selection["Conditional provider selection"]
    Contract --> Selection
    Selection --> SMTP["SmtpEmailService"]
    Selection --> HubSpot["HubspotApiEmailService"]
    SMTP --> MailSender["JavaMailSender"]
    MailSender --> SmtpServer["SMTP server"]
    HubSpot --> WebClient["Configured WebClient"]
    WebClient --> HubSpotApi["HubSpot Marketing API"]
```

The caller depends on the common contract rather than a concrete provider. Provider selection occurs during Spring bean creation:

- `openframe.mail.provider=smtp`, or no provider property, activates `SmtpEmailService`.
- `openframe.mail.provider=hubspot-api` activates `HubspotApiEmailService`.
- A different value activates neither implementation supplied by this module.

The two conditional annotations are the module's provider-selection mechanism. They also make the default behavior explicit: SMTP is the fallback when the provider property is absent.

## Provider Implementations

| Provider | Activation | Delivery mechanism | Supported notifications | Important limitations |
|---|---|---|---|---|
| [Hubspot Api Email Service](hubspot_api_email_service.md) | `openframe.mail.provider=hubspot-api` | Synchronous `WebClient` call to HubSpot Marketing API | Invitation, password reset, email verification, ownership transfer, account deletion, download link, and generic templated sends | Requires HubSpot access token, base URL, and template IDs; no retry or queue |
| [Smtp Email Service](smtp_email_service.md) | `openframe.mail.provider=smtp` or property absent | Spring `JavaMailSender` and SMTP | Invitation, password reset, ownership transfer, and account deletion | Verification and download-link operations throw `UnsupportedOperationException`; plain text only |

Detailed implementation behavior is documented in the linked child documents. The links point only to documentation generated for this module in this run.

## Notification Contract

Both provider classes implement `EmailService`. The shared operations are conceptually:

| Operation | Inputs | SMTP | HubSpot |
|---|---|---:|---:|
| `sendInvitationEmail` | Recipient, invitation ID | Supported | Supported |
| `sendPasswordResetEmail` | Recipient, reset token | Supported | Supported |
| `sendEmailVerificationEmail` | Recipient, verification token | Unsupported | Supported |
| `sendOwnershipTransferEmail` | Recipient | Supported | Supported |
| `sendAccountDeletedEmail` | Recipient | Supported | Supported |
| `sendDownloadLinkEmail` | Recipient, download ID | Unsupported | Supported |
| `send` | Template ID, recipient, subject, properties | Not implemented by the SMTP adapter | Supported |

The contract methods are synchronous from the caller's perspective. SMTP delegates to `JavaMailSender.send`, while HubSpot uses a reactive HTTP client internally and calls `.block()` before returning. A successful return means the provider adapter completed its local send operation; it does not establish end-user inbox delivery.

## Provider Selection And Startup

```mermaid
flowchart TD
    Start["Application startup"] --> Read["Read openframe.mail.provider"]
    Read --> HubChoice{{"Value is hubspot-api?"}}
    HubChoice -->|"Yes"| HubBean["Register HubspotApiEmailService"]
    HubChoice -->|"No"| SmtpChoice{{"Value is smtp or missing?"}}
    SmtpChoice -->|"Yes"| SmtpBean["Register SmtpEmailService"]
    SmtpChoice -->|"No"| NoBean["No provider bean from this module"]
    HubBean --> HubInit["Create WebClient from base URL"]
    SmtpBean --> SmtpReady["Use injected JavaMailSender"]
```

For HubSpot, `@PostConstruct` creates a `WebClient` with `openframe.mail.hubspot.base-url`. For SMTP, Spring supplies a configured `JavaMailSender`; the provider class does not construct the SMTP connection itself.

## Configuration Model

### Shared Link Templates

Both implementations use URL templates for the workflows that carry a token or identifier:

| Property | Placeholder | Used by |
|---|---|---|
| `openframe.invitations.link-template` | `{id}` | Invitation email |
| `openframe.password-reset.link-template` | `{token}` | Password-reset email |
| `openframe.email-verify.link-template` | `{token}` | HubSpot email-verification email |

The implementations perform literal string replacement. They do not validate that the placeholder exists, URL-encode the value, or fail fast when a template is empty. Deployment configuration must therefore provide valid templates and ensure that supplied identifiers are safe for their intended URL context.

### SMTP Properties

The SMTP adapter reads the provider selector and the invitation and reset templates directly. SMTP host, port, credentials, sender behavior, and transport security are provided through the application's standard Spring Mail configuration and the injected `JavaMailSender`.

The SMTP class constructs `SimpleMailMessage` values with a recipient, subject, and plain-text body. It does not set a sender, reply-to address, CC, BCC, attachments, HTML content, or custom headers.

### HubSpot Properties

The HubSpot adapter reads:

| Property | Purpose |
|---|---|
| `openframe.mail.provider` | Must be `hubspot-api` to activate the adapter |
| `openframe.mail.from` | Sender address placed in the HubSpot message payload |
| `openframe.mail.hubspot.access-token` | Bearer token for HubSpot API authentication |
| `openframe.mail.hubspot.base-url` | Base URL used by `WebClient` |
| `openframe.mail.hubspot.invitation-email-id` | Invitation template ID |
| `openframe.mail.hubspot.reset-email-id` | Password-reset template ID |
| `openframe.mail.hubspot.verify-email-id` | Verification template ID |
| `openframe.mail.hubspot.owner-transfer-email-id` | Ownership-transfer template ID |
| `openframe.mail.hubspot.delete-account-email-id` | Account-deletion template ID |
| `openframe.mail.hubspot.download-link-email-id` | Download-link template ID |

The HubSpot template-ID properties default to empty strings in the implementation. This permits startup with incomplete template configuration but can cause a provider rejection when a corresponding notification is sent. Secret values such as the access token should come from a secret-backed configuration source.

## End-To-End Delivery Flow

```mermaid
sequenceDiagram
    participant App as OpenFrame application
    participant Mail as EmailService implementation
    participant Transport as Provider transport
    participant Provider as External mail provider
    App->>Mail: Invoke notification operation
    Mail->>Mail: Resolve template and compose content
    Mail->>Transport: Submit synchronous send request
    Transport->>Provider: Deliver through SMTP or HubSpot API
    Provider-->>Transport: Return provider response
    Transport-->>Mail: Return or raise transport result
    Mail-->>App: Return normally or propagate failure
```

The module does not introduce an outbox, queue, retry policy, idempotency key, or persistence record. Callers that require durable delivery semantics must provide those concerns outside these two adapters.

## HubSpot Request Flow

HubSpot sends use `POST /marketing/v4/email/single-send` relative to the configured base URL. The payload contains an email template ID, message metadata, and custom properties. Typical custom properties are:

```json
{
  "emailId": "configured-template-id",
  "message": {
    "to": "recipient@example.com",
    "from": "configured-sender@example.com",
    "subject": "Reset your OpenFrame password"
  },
  "customProperties": {
    "link": "https://example.test/reset/token-value"
  }
}
```

Invitation, password-reset, and verification messages pass a `link` property. Download-link messages pass `download_id`. Ownership-transfer and account-deletion messages pass an empty property map. Generic callers can provide a caller-defined property map.

The adapter sends an authorization header using the configured bearer token and treats every 2xx response as success. For a non-2xx response it reads the response body and raises `IllegalStateException` containing the status and body. The method then blocks until the exchange completes, so failures propagate synchronously.

## SMTP Message Flow

SMTP message construction is intentionally small:

1. Replace the invitation ID or reset token in the configured URL template where applicable.
2. Choose a fixed subject and plain-text body.
3. Create a `SimpleMailMessage`.
4. Set the recipient, subject, and body.
5. Call `JavaMailSender.send`.
6. Log successful supported sends.

Email verification and download-link operations fail immediately with `UnsupportedOperationException`, directing deployments toward the HubSpot provider. They do not create or submit an SMTP message.

## Error Handling And Observability

| Condition | Result |
|---|---|
| Provider configuration selects an implementation | Corresponding Spring bean is registered |
| Provider value is unsupported | Neither supplied adapter is registered |
| Link template is empty | An empty or incomplete link can be composed; no startup validation is performed |
| SMTP transport fails | `JavaMailSender` exception propagates; no retry is performed |
| HubSpot returns non-2xx | `IllegalStateException` includes status and response body |
| HubSpot succeeds | Response body is released and a success log is written |
| Unsupported SMTP operation is called | `UnsupportedOperationException` is thrown |

The HubSpot implementation avoids logging its full payload because it contains recipients and working links, including reset links. The SMTP implementation logs the subject and recipient after a successful send. Operators should account for that difference when applying privacy and log-retention policies.

## Security And Correctness Considerations

- Store SMTP credentials and the HubSpot access token in secret-backed configuration, not source-controlled files.
- Protect invitation, reset, and verification links because they contain authorization material or onboarding credentials.
- Use HTTPS for the HubSpot base URL and secure SMTP transport according to the deployment's mail-provider requirements.
- Validate link-template origins and placeholders during deployment configuration because the module does not validate them at startup.
- Review recipient-address logging for SMTP deployments with strict privacy requirements.
- Treat provider exceptions as failed notification attempts; this module does not retry or record them.
- Configure every template ID required by the enabled notification flows, even though HubSpot properties have empty defaults.

## Testing And Maintenance Guidance

Changes to the module should be reviewed against both provider implementations and the shared `EmailService` contract. At minimum, test:

- Conditional activation for `smtp`, `hubspot-api`, missing, and unsupported provider values.
- Placeholder replacement for invitation and reset links.
- HubSpot payload fields, custom properties, authorization header, and endpoint path.
- Success and non-success response handling for HubSpot.
- SMTP message recipient, subject, body, and exception propagation.
- Explicit unsupported behavior for SMTP verification and download-link operations.
- Logging behavior, especially protection of HubSpot recipients and working links.

If a new notification operation is added, update the contract, every provider implementation, configuration documentation, and the provider capability matrix together. If a provider-specific operation cannot be supported everywhere, preserve an explicit failure rather than silently dropping the message.

## Summary

Openframe Notification Mail is a small, replaceable provider boundary. It gives OpenFrame callers one notification contract while supporting plain-text SMTP as the default and HubSpot templated delivery as an opt-in provider. The module composes links and message metadata, delegates transport, propagates failures synchronously, and leaves persistence, retries, token lifecycle, and higher-level notification policy to the surrounding application.
