# Api Processors

## Overview

The Api Processors module provides default post-processing hooks for lifecycle events handled by the OpenFrame API service. It is supplied by the `com.openframe.oss:openframe-api-service-core` library at version `7.0.11`, which this repository consumes to run `openframe/services/openframe-api`.

The module contains four Spring components:

- `DefaultAgentRegistrationSecretProcessor` observes generated and deactivated agent registration secrets.
- `DefaultInvitationProcessor` observes created and revoked user invitations.
- `DefaultSSOConfigProcessor` observes saved, deleted, and toggled single sign-on configurations.
- `DefaultUserProcessor` observes user deletion, retrieval, and update operations.

Each implementation is intentionally lightweight. The default behavior records a debug message and does not alter the processed object or response. Deployments can replace a default processor with an application-specific implementation of the corresponding processor interface.

## Module Context

Api Processors is a child module of the upstream OpenFrame API service core. The classes are assembled into the API service rather than published as source code by this repository.

- **Consumed library:** `com.openframe.oss:openframe-api-service-core:7.0.11`
- **Runtime service:** `openframe/services/openframe-api`
- **Package:** `com.openframe.api.service.processor`
- **Primary integration mechanism:** Spring component scanning and conditional bean registration

The implementation classes depend on domain documents and API response DTOs supplied by neighboring API and data modules. Those dependencies provide the event payloads; Api Processors supplies the default extension behavior after the corresponding operation completes.

## Architecture Overview

```mermaid
flowchart LR
    Operation["API Service Operation"] --> Hook["Processor Interface Hook"]
    Hook --> Secret["Default Agent Registration Secret Processor"]
    Hook --> Invite["Default Invitation Processor"]
    Hook --> Sso["Default SSO Config Processor"]
    Hook --> User["Default User Processor"]
    Secret --> Log["Debug Logging"]
    Invite --> Log
    Sso --> Log
    User --> Log
    Override["Application Specific Processor"] -.-> Hook
```

The processor interfaces form the extension boundary. A default implementation is registered only when the application context does not already contain another implementation of that interface. Consequently, an application-specific bean can take over processing without modifying the library classes.

## Processor Lifecycle

```mermaid
flowchart TD
    Start["API Operation Completes"] --> Payload["Domain Object or API Response Is Available"]
    Payload --> Resolve["Spring Resolves Processor Bean"]
    Resolve --> Existing{{"Custom Implementation Available?"}}
    Existing -->|"Yes"| Custom["Invoke Custom Processor"]
    Existing -->|"No"| Default["Invoke Default Processor"]
    Default --> Debug["Write Debug-Level Lifecycle Message"]
    Custom --> End["Processing Hook Returns"]
    Debug --> End
```

The source classes do not perform persistence, transport, retries, authorization, or response transformation. They log identifiers, provider information, enabled state, or response counts and then return.

## Agent Registration Secret Processing

`DefaultAgentRegistrationSecretProcessor` is the fallback implementation for `AgentRegistrationSecretProcessor`.

### Responsibilities

- Logs when an agent registration secret has been generated.
- Logs when an agent registration secret has been deactivated.
- Includes the secret identifier in both messages.
- Accepts the decrypted key on generation but does not log or otherwise process that value.

The decrypted key is therefore not exposed by the default debug messages. The default implementation is a safe no-op hook for deployments that do not need an additional action such as integration with an external secret-management or notification system.

### Lifecycle Methods

| Method | Payload | Default behavior |
| --- | --- | --- |
| `postProcessSecretGenerated` | `AgentRegistrationSecret` and decrypted key | Logs the generated secret identifier at debug level |
| `postProcessSecretDeactivated` | `AgentRegistrationSecret` | Logs the deactivated secret identifier at debug level |

Source: [DefaultAgentRegistrationSecretProcessor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultAgentRegistrationSecretProcessor.java)

## Invitation Processing

`DefaultInvitationProcessor` is the fallback implementation for `InvitationProcessor`.

### Responsibilities

- Logs when an invitation is created.
- Logs when an invitation is revoked.
- Includes the invitation identifier and email address in both messages.

The class does not send invitations, revoke them, update their status, or persist changes. Those responsibilities remain with the API service operation that invokes the hook.

### Lifecycle Methods

| Method | Payload | Default behavior |
| --- | --- | --- |
| `postProcessInvitationCreated` | `Invitation` | Logs the invitation identifier and email at debug level |
| `postProcessInvitationRevoked` | `Invitation` | Logs the invitation identifier and email at debug level |

Source: [DefaultInvitationProcessor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultInvitationProcessor.java)

## SSO Configuration Processing

`DefaultSSOConfigProcessor` is the fallback implementation for `SSOConfigProcessor`.

### Responsibilities

- Logs when an SSO configuration is saved.
- Logs when an SSO configuration is deleted.
- Logs when an SSO configuration is toggled.
- Includes the provider for all lifecycle events and the enabled state for save and toggle events.

The default implementation does not validate providers, contact an identity provider, or change the enabled state. It is an observability hook that can be replaced when a deployment needs synchronization, auditing, or provider-specific behavior.

### Lifecycle Methods

| Method | Payload | Default behavior |
| --- | --- | --- |
| `postProcessConfigSaved` | `SSOConfig` | Logs provider and enabled state at debug level |
| `postProcessConfigDeleted` | `SSOConfig` | Logs provider at debug level |
| `postProcessConfigToggled` | `SSOConfig` | Logs provider and enabled state at debug level |

Source: [DefaultSSOConfigProcessor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultSSOConfigProcessor.java)

## User Processing

`DefaultUserProcessor` is the fallback implementation for `UserProcessor`.

### Responsibilities

- Logs the identifier of a deleted user.
- Logs the number of users returned by a paginated user query.
- Logs the identifier of an individually returned user.
- Logs the identifier of an updated user.

There are two retrieval hooks with different payload types: `UserPageResponse` for collection results and `UserResponse` for an individual user result. The page hook reports the item count rather than individual user details.

### Lifecycle Methods

| Method | Payload | Default behavior |
| --- | --- | --- |
| `postProcessUserDeleted` | `User` | Logs the deleted user identifier at debug level |
| `postProcessUserGet` | `UserPageResponse` | Logs the number of returned items at debug level |
| `postProcessUserGet` | `UserResponse` | Logs the returned user identifier at debug level |
| `postProcessUserUpdated` | `User` | Logs the updated user identifier at debug level |

Source: [DefaultUserProcessor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultUserProcessor.java)

## Spring Bean Selection

All four implementations use the same registration pattern:

- `@Component` makes the fallback implementation eligible for component scanning.
- `@ConditionalOnMissingBean` prevents the fallback from being selected when another implementation of the processor interface is present.
- The `ignored` attribute excludes the default class itself from the missing-bean check, avoiding a self-satisfying condition.
- Lombok `@Slf4j` supplies the debug logger used by each lifecycle method.

This design makes the module open for deployment-specific behavior while keeping the OSS runtime functional without additional configuration.

```mermaid
flowchart TD
    Scan["Spring Component Scan"] --> Candidate["Default Processor Candidate"]
    Candidate --> Check{{"Interface Implementation Already Present?"}}
    Check -->|"No"| Register["Register Default Bean"]
    Check -->|"Yes"| Skip["Skip Default Bean"]
    Register --> Runtime["API Service Uses Default Hook"]
    Skip --> RuntimeCustom["API Service Uses Custom Hook"]
```

## Extension Guidance

A deployment that needs behavior beyond debug logging should provide a bean implementing the relevant processor interface. Typical extension responsibilities may include:

- Emitting an audit event after a user or invitation lifecycle change.
- Synchronizing SSO configuration with an external identity provider.
- Publishing secret lifecycle events to a controlled secret-management workflow.
- Updating metrics or notifying another service after user retrieval or mutation.

Implementations should avoid logging sensitive values. In particular, the default secret-generation hook receives a decrypted key but intentionally logs only the secret identifier.

## Operational Characteristics

- **Side effects:** None in the default implementations beyond debug logging.
- **Failure behavior:** The source classes contain no explicit error handling or retry logic.
- **Logging level:** Debug.
- **Threading:** No asynchronous execution is declared by these classes.
- **Persistence:** None.
- **Transport:** None.
- **Configuration:** Bean selection is controlled by the Spring application context.

The processor hooks should therefore be treated as synchronous extension points whose performance and failure characteristics may change when an application replaces a default implementation.

## Relationship to the API Service

Api Processors sit behind API operations that manage users, invitations, SSO settings, and agent registration secrets. Controllers, data fetchers, domain services, and repositories own request handling and data access; these processors provide optional post-operation behavior.

```mermaid
flowchart LR
    Request["API Request"] --> Controller["API Controller or Data Fetcher"]
    Controller --> Domain["Domain Service and Repository"]
    Domain --> Entity["Persisted Domain State"]
    Domain --> Processor["Api Processor Hook"]
    Processor --> DefaultBehavior["Default Debug Observation"]
    Processor -.-> CustomBehavior["Optional Deployment Behavior"]
    Entity --> Response["API Response"]
```

The concrete controllers and data fetchers are outside this module. This document describes only the processor extension layer and the behavior supplied by its four default classes.

## Source and Version Reference

All implementation source files are part of the upstream OpenFrame OSS Library and are consumed by this repository through the API service core artifact at version `7.0.11`:

- [Agent registration secret processor source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultAgentRegistrationSecretProcessor.java)
- [Invitation processor source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultInvitationProcessor.java)
- [SSO configuration processor source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultSSOConfigProcessor.java)
- [User processor source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/processor/DefaultUserProcessor.java)
