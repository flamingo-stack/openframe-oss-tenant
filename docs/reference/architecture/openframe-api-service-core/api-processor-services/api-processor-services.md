# Api Processor Services

## Purpose

The Api Processor Services module provides the default post-processing extension points used by the OpenFrame API service. It belongs to the `openframe-api-service-core` artifact in the OpenFrame OSS Library and is executed by this repository's `openframe/services/openframe-api` service.

The module does not own the primary user, invitation, SSO, or agent-registration-secret workflows. Instead, it supplies safe default implementations that observe lifecycle events after those workflows complete. Each implementation records a debug-level message and can be replaced by an application-specific Spring bean.

## Module Location and Ownership

- **Library artifact:** `com.openframe.oss:openframe-api-service-core`
- **Library version consumed by this repository:** `7.0.11`
- **Package:** `com.openframe.api.service.processor`
- **Runtime service:** `openframe/services/openframe-api`
- **Extension mechanism:** Spring component scanning with `@ConditionalOnMissingBean`

The implementations are defined in the OpenFrame OSS Library rather than this repository:

- [Default Agent Registration Secret Processor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultAgentRegistrationSecretProcessor.java)
- [Default Invitation Processor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultInvitationProcessor.java)
- [Default SSO Config Processor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultSSOConfigProcessor.java)
- [Default User Processor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultUserProcessor.java)

## Architecture Overview

The module is an adapter boundary between API workflow services and optional deployment-specific behavior. API workflows publish lifecycle callbacks to processor interfaces. Spring supplies a default implementation only when the application has not supplied another implementation.

```mermaid
flowchart LR
    ApiWorkflow["API workflow services"] --> ProcessorContract["Processor interfaces"]
    ProcessorContract --> DefaultProcessors["Default processor beans"]
    ProcessorContract -.-> CustomProcessors["Optional custom processor beans"]
    DefaultProcessors --> DebugLog["Debug-level lifecycle logs"]
    CustomProcessors --> DeploymentBehavior["Deployment-specific behavior"]
```

The dashed edge represents an alternative: a custom implementation replaces the corresponding default bean. The default classes do not call external services, mutate persistence state, or publish messages.

## Components

### Default Agent Registration Secret Processor

`DefaultAgentRegistrationSecretProcessor` implements the agent registration-secret lifecycle extension point.

It handles:

- `postProcessSecretGenerated(AgentRegistrationSecret secret, String decryptedKey)`, logging the generated secret identifier.
- `postProcessSecretDeactivated(AgentRegistrationSecret secret)`, logging the deactivated secret identifier.

The decrypted key is accepted by the callback contract but is not logged or otherwise processed by the default implementation. This is an important security property: the no-op implementation does not expose the secret material in application logs.

### Default Invitation Processor

`DefaultInvitationProcessor` implements invitation lifecycle callbacks.

It handles:

- `postProcessInvitationCreated(Invitation invitation)`, logging the invitation identifier and email address.
- `postProcessInvitationRevoked(Invitation invitation)`, logging the invitation identifier and email address.

The implementation is observational only. It does not send email, change invitation state, or perform additional persistence work.

### Default SSO Config Processor

`DefaultSSOConfigProcessor` implements SSO configuration callbacks.

It handles:

- `postProcessConfigSaved(SSOConfig config)`, logging the provider and enabled state.
- `postProcessConfigDeleted(SSOConfig config)`, logging the provider.
- `postProcessConfigToggled(SSOConfig config)`, logging the provider and enabled state.

The processor is suitable for OSS deployments that need the callback contract but do not need tenant-specific provisioning, synchronization, or audit integration.

### Default User Processor

`DefaultUserProcessor` implements user lifecycle and retrieval callbacks.

It handles:

- `postProcessUserDeleted(User user)`, logging the deleted user's identifier.
- `postProcessUserGet(UserPageResponse response)`, logging the number of returned users.
- `postProcessUserGet(UserResponse response)`, logging the fetched user's identifier.
- `postProcessUserUpdated(User user)`, logging the updated user's identifier.

The overloaded retrieval callbacks distinguish between a page response and a single-user response. Neither callback changes the response or its items.

## Lifecycle Flow

The four processors follow the same integration pattern: a workflow completes its primary operation, invokes a processor callback, and continues with the default or customized post-processing behavior.

```mermaid
sequenceDiagram
    participant Workflow as "API workflow"
    participant Contract as "Processor contract"
    participant Spring as "Spring bean"
    participant Log as "Debug logger"

    Workflow->>Contract: Complete primary operation
    Contract->>Spring: Invoke lifecycle callback
    alt Default bean selected
        Spring->>Log: Record non-sensitive event details
        Log-->>Spring: Logging completed
    else Custom bean supplied
        Spring->>Spring: Run deployment-specific behavior
    end
    Spring-->>Workflow: Return from callback
```

The callback API is synchronous from the processor implementation's perspective. The default implementations perform only a log statement, so they add no network or database dependency to the API workflow.

## Spring Bean Selection

Every default processor is annotated with `@Component` and with a conditional declaration equivalent to:

```java
@ConditionalOnMissingBean(
    value = ProcessorContract.class,
    ignored = DefaultProcessor.class
)
```

This provides two operating modes:

1. **Default mode:** If no implementation of the processor interface exists, Spring registers the default component.
2. **Customized mode:** If the application supplies another implementation of the same processor interface, Spring does not register the default component.

This arrangement keeps the OSS behavior useful without forcing downstream deployments to modify the library classes. Custom implementations should preserve the callback contract and should avoid logging sensitive values, especially the decrypted agent registration key.

## Event Coverage

| Processor | Lifecycle events | Default effect |
| --- | --- | --- |
| Agent registration secret | Generated, deactivated | Debug log with secret identifier |
| Invitation | Created, revoked | Debug log with identifier and email |
| SSO configuration | Saved, deleted, toggled | Debug log with provider and selected state |
| User | Deleted, fetched page, fetched single user, updated | Debug log with identifier or result count |

## Data and Side Effects

The default implementations use domain objects supplied by the API service:

- `AgentRegistrationSecret`
- `Invitation`
- `SSOConfig`
- `User`
- `UserPageResponse`
- `UserResponse`

They read only the fields needed for diagnostics. No default processor:

- writes to a repository,
- changes a domain object,
- calls an HTTP endpoint,
- publishes to Kafka or NATS,
- sends an email, or
- persists an audit record.

The only observable side effect is a debug-level SLF4J log entry. Consequently, normal business state remains owned by the API controllers, domain services, and persistence components that invoke these extension points.

## Operational and Security Considerations

### Logging Level

All default messages use debug level. They are therefore intended for development and targeted diagnostics rather than as an operational event stream. Enabling debug logging for the relevant package may increase log volume for user retrieval callbacks.

### Sensitive Data

The generated-secret callback receives `decryptedKey`, but the default implementation deliberately logs only the secret identifier. Custom implementations must apply the same principle and must not emit the decrypted key or other credentials.

Invitation callbacks include an email address in debug output. Deployments with strict privacy requirements should review log retention and debug logging settings, or provide a custom processor that removes or redacts the address.

### Replacement Behavior

Because replacement is based on Spring bean presence, a custom implementation must be discoverable in the application context and must implement the exact processor interface. A bean in an unrelated package or a class that does not implement the contract will not replace the default.

## Testing and Verification Guidance

When validating an integration that uses this module, verify:

1. The API service starts with the default processor beans when no custom implementations are configured.
2. Each relevant workflow invokes the expected callback after the primary operation succeeds.
3. A custom processor suppresses the matching default bean through conditional configuration.
4. Secret-generation logs contain the secret identifier but never the decrypted key.
5. User page retrieval logs the item count, while single-user retrieval logs the returned user identifier.
6. Debug logging can be disabled without changing the primary workflow result.

## Dependency and Deployment Context

This module is part of the API service layer supplied by `com.openframe.oss:openframe-api-service-core` at version `7.0.11`. The tenant service consumes that library as part of its OpenFrame service composition. The processor implementations are therefore runtime extension points of the API service, not independently deployed processes.

The module has no standalone endpoint or datastore. Its behavior is reached indirectly through API operations that create, revoke, save, delete, toggle, retrieve, or update the corresponding domain resources.

## Summary

Api Processor Services provides conservative default lifecycle hooks for agent registration secrets, invitations, SSO configuration, and users. Spring conditional registration makes these hooks available out of the box while preserving a clean customization boundary for deployments that need additional side effects. In its default form, the module is intentionally low-risk: it records diagnostic information, avoids secret disclosure, and leaves business state and integration behavior to the surrounding API service.
