# Api Processor Services

## Overview

The Api Processor Services module provides the default post-processing hooks used by the OpenFrame API service for lifecycle events involving agent registration secrets, invitations, single sign-on configuration, and users. The module is part of the `com.openframe.oss:openframe-api-service-core` library, pinned by this repository at version `7.0.11`, and runs in this repository's `openframe/services/openframe-api` service.

The implementations are intentionally lightweight. Each processor is a Spring component that records a debug-level event and provides an extension point for deployments that need tenant-specific, commercial, or otherwise customized behavior.

## Responsibilities

The module has four processor implementations:

| Processor | Domain event coverage | Default behavior |
| --- | --- | --- |
| `DefaultAgentRegistrationSecretProcessor` | Secret generated and secret deactivated | Logs the secret identifier at debug level. The decrypted key is accepted by the hook but is not logged or persisted by the default implementation. |
| `DefaultInvitationProcessor` | Invitation created and invitation revoked | Logs the invitation identifier and email address at debug level. |
| `DefaultSSOConfigProcessor` | SSO configuration saved, deleted, and toggled | Logs the provider and, where relevant, the enabled state at debug level. |
| `DefaultUserProcessor` | User deleted, user list fetched, user fetched, and user updated | Logs the affected user identifier or the number of returned users at debug level. |

## Architecture Overview

The processors sit between API service workflows and optional deployment-specific side effects. The API service invokes an interface-level processor hook after a domain operation. Spring supplies a default implementation only when the application context does not contain another implementation of that processor interface.

```mermaid
flowchart LR
    ApiWorkflow["OpenFrame API workflow"] --> ProcessorContract["Processor interface"]
    ProcessorContract --> SecretProcessor["Agent registration secret processor"]
    ProcessorContract --> InvitationProcessor["Invitation processor"]
    ProcessorContract --> SsoProcessor["SSO configuration processor"]
    ProcessorContract --> UserProcessor["User processor"]
    SecretProcessor --> DebugLog["SLF4J debug log"]
    InvitationProcessor --> DebugLog
    SsoProcessor --> DebugLog
    UserProcessor --> DebugLog
    CustomBean["Deployment-specific processor bean"] -.-> ProcessorContract
```

The implementation classes are supplied by the OpenFrame OSS Library source repository rather than defined in this tenant repository. Their source files are linked below:

- [`DefaultAgentRegistrationSecretProcessor`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultAgentRegistrationSecretProcessor.java)
- [`DefaultInvitationProcessor`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultInvitationProcessor.java)
- [`DefaultSSOConfigProcessor`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultSSOConfigProcessor.java)
- [`DefaultUserProcessor`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultUserProcessor.java)

## Bean Selection and Extension Model

Each default implementation is annotated with `@Component`, so it is discovered through Spring component scanning. It is also annotated with `@ConditionalOnMissingBean`, which makes the default conditional:

1. The API service declares or discovers a processor contract.
2. Spring checks whether an alternate bean implements that contract.
3. If no alternate bean is present, the corresponding default processor is registered.
4. The default processor handles the callback by writing a debug log entry.
5. If a deployment supplies an implementation, that implementation can replace the default behavior without changing the API workflow.

```mermaid
flowchart TD
    Start["API service starts"] --> Scan["Spring scans processor components"]
    Scan --> Check["Is a custom processor bean present?"]
    Check -->|"Yes"| Custom["Use deployment-specific processor"]
    Check -->|"No"| Default["Register conditional default processor"]
    Custom --> Event["API workflow emits lifecycle callback"]
    Default --> Event
    Event --> SideEffect["Custom side effect or default debug logging"]
```

This arrangement keeps the OSS behavior safe and observable while allowing a consuming application to add actions such as notifications, audit integration, external identity synchronization, or tenant-specific provisioning. Those actions are not implemented by the default classes described here.

## Event Processing Flows

### Agent Registration Secret Processing

`DefaultAgentRegistrationSecretProcessor` implements two callbacks:

- `postProcessSecretGenerated(AgentRegistrationSecret secret, String decryptedKey)` logs the generated secret identifier.
- `postProcessSecretDeactivated(AgentRegistrationSecret secret)` logs the deactivated secret identifier.

The generated secret callback receives a decrypted key, but the default implementation deliberately does not include that value in its log message. This avoids exposing credential material through debug logging.

```mermaid
sequenceDiagram
    participant Workflow as "Agent registration workflow"
    participant Processor as "Secret processor"
    participant Log as "Debug logger"

    Workflow->>Processor: postProcessSecretGenerated(secret, decryptedKey)
    Processor->>Log: Log generated secret identifier
    Workflow->>Processor: postProcessSecretDeactivated(secret)
    Processor->>Log: Log deactivated secret identifier
```

### Invitation Processing

`DefaultInvitationProcessor` handles invitation lifecycle callbacks:

- `postProcessInvitationCreated(Invitation invitation)` logs the invitation identifier and email address.
- `postProcessInvitationRevoked(Invitation invitation)` logs the invitation identifier and email address.

The processor does not send the invitation, change its status, or persist it. Those responsibilities remain with the API workflow and its domain services.

### SSO Configuration Processing

`DefaultSSOConfigProcessor` handles three configuration callbacks:

- `postProcessConfigSaved(SSOConfig config)` logs the provider and enabled state.
- `postProcessConfigDeleted(SSOConfig config)` logs the provider.
- `postProcessConfigToggled(SSOConfig config)` logs the provider and enabled state.

The default implementation is observational only. It does not validate provider settings, provision an identity provider, or alter the persisted configuration.

### User Processing

`DefaultUserProcessor` handles four user-related callbacks:

- `postProcessUserDeleted(User user)` logs the deleted user's identifier.
- `postProcessUserGet(UserPageResponse response)` logs the number of users in the returned page.
- `postProcessUserGet(UserResponse response)` logs the fetched user's identifier.
- `postProcessUserUpdated(User user)` logs the updated user's identifier.

The overloaded `postProcessUserGet` methods distinguish between a paginated response and a single-user response. The default implementation reports only summary information and does not log the complete response object.

## Operational Characteristics

### Logging

All four processors use Lombok's `@Slf4j` to obtain an SLF4J logger and emit debug-level messages. Consequently:

- Processor callbacks do not produce normal informational logs by default.
- Debug logging should be enabled only when lifecycle troubleshooting is required.
- The default secret processor avoids logging the decrypted registration key.
- User list processing logs a count rather than the complete user collection.

### Failure Behavior

The provided implementations contain no external calls, persistence operations, or explicit exception handling. Under normal conditions, each callback performs a log operation and returns. Custom implementations may introduce additional failure modes and should define whether their side effects are synchronous, retried, or isolated from the primary API operation.

### Security Considerations

The secret-generation callback accepts sensitive key material. Implementations replacing the default bean should preserve the default's logging behavior and avoid writing decrypted keys to logs, metrics, traces, or unencrypted storage. Invitation email addresses, provider names, and user identifiers can also be considered tenant data and should be exposed only at an appropriate log level and sink.

## Component Reference

### `DefaultAgentRegistrationSecretProcessor`

- **Package:** `com.openframe.api.service.processor`
- **Contract:** `AgentRegistrationSecretProcessor`
- **Domain type:** `AgentRegistrationSecret`
- **Callbacks:** secret generated, secret deactivated
- **Spring behavior:** Conditional default when no alternate contract implementation exists

### `DefaultInvitationProcessor`

- **Package:** `com.openframe.api.service.processor`
- **Contract:** `InvitationProcessor`
- **Domain type:** `Invitation`
- **Callbacks:** invitation created, invitation revoked
- **Spring behavior:** Conditional default when no alternate contract implementation exists

### `DefaultSSOConfigProcessor`

- **Package:** `com.openframe.api.service.processor`
- **Contract:** `SSOConfigProcessor`
- **Domain type:** `SSOConfig`
- **Callbacks:** configuration saved, deleted, and toggled
- **Spring behavior:** Conditional default when no alternate contract implementation exists

### `DefaultUserProcessor`

- **Package:** `com.openframe.api.service.processor`
- **Contract:** `UserProcessor`
- **Domain types:** `User`, `UserPageResponse`, and `UserResponse`
- **Callbacks:** user deleted, paginated user fetch, single-user fetch, and user updated
- **Spring behavior:** Conditional default when no alternate contract implementation exists

## Runtime Integration

The module is assembled into the API service through the OpenFrame OSS Library dependency. In this tenant deployment, the relevant library artifact is `com.openframe.oss:openframe-api-service-core:7.0.11`. The API service's surrounding configuration, controllers, data fetchers, repositories, and domain services invoke these processor contracts as part of their normal workflows; the four classes documented here provide the fallback post-processing behavior.

At the repository level, the API service is delivered as the `openframe-api` container image by the release workflow and is deployed through the tenant manifests. The processor module itself does not define routes, database connections, message topics, or scheduled jobs.

## Maintenance Guidance

When extending this module:

1. Keep processor callbacks narrowly focused on post-processing.
2. Preserve conditional bean selection so OSS deployments retain a usable default.
3. Never log decrypted registration keys or other credential material.
4. Use stable identifiers and aggregate counts instead of dumping full domain objects.
5. Document whether custom side effects are synchronous or asynchronous.
6. Add tests at the API workflow level when a processor changes externally visible behavior.

## Source and Version

The documented implementations come from the OpenFrame OSS Library at commit `7a569d782b661df3a80986fb78063b66ec1c244b`. This repository consumes the corresponding API service core artifact at version `7.0.11`.
