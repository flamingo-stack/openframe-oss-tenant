# Openframe Idp Configuration

The Openframe Idp Configuration module provisions and maintains the OAuth client used by the OpenFrame gateway. It runs inside the OpenFrame management service and stores the client in MongoDB through the shared authorization data model.

The module is delivered by the `com.openframe.oss:openframe-idp-configuration` artifact at version `7.0.11`. Its implementation is provided by the OpenFrame OSS Library and consumed by this repository's OpenFrame management service.

Source: [IdpConfigurationScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-idp-configuration/src/main/java/com/openframe/management/scheduler/IdpConfigurationScheduler.java)

## Purpose

Openframe Idp Configuration performs three related startup tasks:

- Creates the gateway's registered OAuth client when the client does not yet exist.
- Adds custom grant types to clients created by older deployments.
- Reconciles the gateway authentication method and stored client-secret hash with the current service configuration.

The scheduler is deliberately scoped to the gateway client identified by `openframe.gateway.oauth.client-id`. It does not provision arbitrary OAuth clients.

## Runtime Context

The module is a Spring component in the management application. It is enabled only when `openframe.management.idp.init.enabled` is set to `true`.

```mermaid
flowchart LR
    ManagementApp["OpenFrame Management Service"] --> Scheduler["IdpConfigurationScheduler"]
    Scheduler --> Repository["RegisteredClientMongoRepository"]
    Repository --> Mongo["MongoDB OAuth Client Store"]
    Scheduler --> Encoder["PasswordEncoder"]
    Gateway["OpenFrame Gateway"] -->|"OAuth client credentials"| Idp["Authorization Server"]
    Idp --> Mongo
```

The scheduler and authorization server share the registered-client data. The management service writes the client configuration, while the authorization server reads it during client authentication and token processing. The gateway uses the configured client identifier, secret, and redirect URI when it participates in the OAuth flow.

## Core Component

### IdpConfigurationScheduler

`com.openframe.management.scheduler.IdpConfigurationScheduler` is a required-arguments, logged Spring component. Its responsibilities are concentrated in four operations:

| Operation | Responsibility |
| --- | --- |
| `initializeDefaultIdp` | Look up the configured gateway client and choose creation or reconciliation. |
| `create` | Build and persist a complete `MongoRegisteredClient` for a first deployment. |
| `reconcile` | Update only settings that must be brought into line for an existing client. |
| `syncClientSecret` | Compare the configured secret with the stored password hash and replace the hash when they differ. |

The class depends on two collaborators:

- `RegisteredClientMongoRepository` reads and writes `MongoRegisteredClient` records.
- `PasswordEncoder` hashes new secrets and checks whether the configured secret matches the stored hash.

## Initialization Lifecycle

The initialization method is scheduled with an initial delay of five seconds and a fixed delay of `Long.MAX_VALUE`. In practice, this makes the task a startup-oriented, one-time operation rather than a normal recurring reconciliation loop.

A ShedLock named `IdpConfigurationScheduler_initializeDefaultIdp` coordinates execution when multiple management-service instances start together. The lock has a maximum duration of ten minutes and a minimum duration of one minute.

```mermaid
flowchart TD
    Start["Management service starts"] --> Enabled{"Initialization enabled?"}
    Enabled -->|"No"| Disabled["Scheduler is not created"]
    Enabled -->|"Yes"| Delay["Wait five seconds"]
    Delay --> Lock["Acquire ShedLock"]
    Lock --> Lookup["Find client by configured client ID"]
    Lookup --> Found{"Client exists?"}
    Found -->|"No"| Create["Create and save registered client"]
    Found -->|"Yes"| Reconcile["Reconcile grants, auth method, and secret"]
    Create --> Release["Release lock"]
    Reconcile --> Release
    Release --> Complete["Initialization complete"]
```

If repository access or persistence fails with a runtime exception, the scheduler logs the gateway client identifier and rethrows the exception. This preserves the startup failure signal instead of silently leaving the identity-provider configuration incomplete.

## First-Start Client Creation

When no registered client matches `openframe.gateway.oauth.client-id`, the module creates a `MongoRegisteredClient` with the following policy:

| Client property | Value or source |
| --- | --- |
| Client ID | `openframe.gateway.oauth.client-id` |
| Client secret | Password-encoded value from `openframe.gateway.oauth.client-secret` |
| Authentication method | `client_secret_basic` |
| Grant types | `authorization_code`, `refresh_token`, the Apple native grant, and the signup-ticket grant |
| Redirect URI | `openframe.gateway.oauth.redirect-uri` |
| Scopes | `openid`, `profile`, `email`, and `offline_access` |
| Proof key | Required |
| Authorization consent | Not required |
| Access-token lifetime | `security.oauth2.token.access.expiration-seconds` |
| Refresh-token lifetime | `security.oauth2.token.refresh.expiration-seconds` |
| Refresh-token reuse | Disabled |

The secret is never stored as the configured plaintext value. The scheduler passes it through the injected `PasswordEncoder` before saving the client.

## Existing-Client Reconciliation

If the client already exists, the scheduler does not replace the entire record. It performs three targeted checks and saves the record only when at least one check changes it.

### Custom Grant Synchronization

The scheduler adds these custom grants when they are missing:

- `urn:openframe:params:oauth:grant-type:apple-native`
- `urn:openframe:params:oauth:grant-type:signup-ticket`

A null grant collection is treated as empty. Existing grant types are preserved, and the two custom grants are added through set union. This supports upgrades from deployments that predate the custom grant types and prevents the token endpoint from rejecting the corresponding exchanges as unauthorized clients.

### Authentication-Method Synchronization

The existing client's authentication methods are replaced with exactly `client_secret_basic` when they differ from the configured policy. The `none` method is intentionally excluded because the gateway is a confidential client and authenticates with HTTP Basic credentials. Allowing `none` would permit authorization-code redemption with PKCE alone for this client.

### Secret Rotation

The scheduler verifies the configured secret against the stored hash with `PasswordEncoder.matches`. If the stored value is absent or does not match, it encodes the new secret and saves the replacement hash.

Secret rotation requires coordinated restarts:

1. Management starts and writes the hash for the new configured secret.
2. The gateway starts with the same configured secret.
3. The authorization server validates gateway exchanges against the updated client record.

Until both the stored hash and gateway configuration use the same secret, client authentication, token exchange, refresh, and revoke operations can fail with `invalid_client` or an equivalent authentication error.

## Reconciliation Boundaries

The existing-client path intentionally updates only custom grants, authentication methods, and the secret. It does not reconcile the existing client's redirect URI, scopes, proof-key requirement, consent requirement, token lifetimes, or refresh-token reuse setting.

This distinction matters during operations:

- First creation applies the complete policy shown in the creation table.
- Subsequent startup runs preserve existing values outside the three explicit reconciliation checks.
- Changing a redirect URI, scope set, token lifetime, or proof-key policy requires a separate migration or administrative update; changing the application configuration alone does not cause this scheduler to update the existing record.

## OAuth Policy Flow

```mermaid
sequenceDiagram
    participant Mgmt as Management Service
    participant Repo as Registered Client Repository
    participant Mongo as MongoDB
    participant Gateway as OpenFrame Gateway
    participant Auth as Authorization Server

    Mgmt->>Repo: Find configured gateway client ID
    Repo->>Mongo: Query registered client
    Mongo-->>Repo: Existing client or no result
    alt No registered client
        Mgmt->>Mgmt: Build complete client policy
        Mgmt->>Mgmt: Encode configured client secret
        Mgmt->>Repo: Save new registered client
        Repo->>Mongo: Insert client record
    else Existing registered client
        Mgmt->>Mgmt: Add missing custom grants
        Mgmt->>Mgmt: Set client_secret_basic when needed
        Mgmt->>Mgmt: Replace secret hash when needed
        Mgmt->>Repo: Save only when a change exists
        Repo->>Mongo: Update client record
    end
    Gateway->>Auth: OAuth request with configured client credentials
    Auth->>Mongo: Read registered client policy
    Mongo-->>Auth: Client configuration
    Auth-->>Gateway: Authenticate or reject request
```

## Configuration Inputs

The component reads these properties through Spring value injection:

| Property | Used for |
| --- | --- |
| `openframe.management.idp.init.enabled` | Enables or disables component registration. |
| `openframe.gateway.oauth.client-id` | Identifies the gateway's registered client. |
| `openframe.gateway.oauth.client-secret` | Supplies the gateway secret for hashing and verification. |
| `openframe.gateway.oauth.redirect-uri` | Sets the redirect URI during first creation. |
| `security.oauth2.token.access.expiration-seconds` | Sets the access-token TTL during first creation. |
| `security.oauth2.token.refresh.expiration-seconds` | Sets the refresh-token TTL during first creation. |

The repository and encoder are injected by Spring. The repository must point to the same OAuth registered-client store used by the authorization server, and the encoder must be compatible with the hashes already stored there.

## Security Considerations

- Client secrets are persisted as password hashes, not plaintext.
- The gateway uses `client_secret_basic`, enforcing confidential-client authentication.
- Proof-key enforcement is enabled for newly created clients.
- Authorization consent is disabled for the gateway's service client.
- Refresh-token reuse is disabled for newly created clients.
- Custom grants are explicitly allowlisted instead of accepting arbitrary grant values.
- ShedLock reduces duplicate initialization and concurrent updates across management replicas.

## Operational Behavior

### Startup Ordering

The five-second initial delay gives the management application time to finish basic startup before it accesses the registered-client repository. It is not a readiness probe and does not guarantee that every external dependency is available.

### Multiple Replicas

When multiple management instances initialize concurrently, ShedLock elects one lock holder. The lock name must remain stable across replicas for coordination to work. A lock that expires after ten minutes can allow another attempt if the original execution remains stuck longer than the configured maximum.

### Logging

The scheduler logs:

- An error and the client identifier when initialization fails.
- Creation of a new registered client, including the client identifier and redirect URI.
- A no-op when the existing client is already aligned.
- Which reconciliation categories changed when an existing client is updated.

The secret itself is not included in these log messages.

## Failure Modes and Recovery

| Condition | Result | Recovery |
| --- | --- | --- |
| Initialization property is disabled | Component is not registered and no client is created or reconciled. | Enable `openframe.management.idp.init.enabled` and restart management. |
| MongoDB lookup or save fails | The error is logged and rethrown. | Restore repository connectivity and restart or retry management initialization. |
| Gateway secret differs from the stored hash | The stored hash is replaced during initialization. | Restart management and all gateway instances with the same secret. |
| Existing client lacks custom grants | Missing grants are added and persisted. | Allow initialization to complete, then retry the affected OAuth exchange. |
| Existing client allows `none` authentication | Authentication methods are replaced with `client_secret_basic`. | Ensure the gateway sends Basic authentication with the configured secret. |
| Redirect URI or token lifetime changed after creation | The existing record is not changed by this module. | Apply a separate registered-client migration or administrative update. |

## Component Relationship Summary

```mermaid
flowchart TD
    Config["Spring configuration properties"] --> Scheduler["IdpConfigurationScheduler"]
    Scheduler --> Policy["Gateway OAuth policy"]
    Scheduler --> Encoder["PasswordEncoder"]
    Encoder --> SecretHash["Encoded client-secret hash"]
    Policy --> Client["MongoRegisteredClient"]
    SecretHash --> Client
    Client --> Repository["RegisteredClientMongoRepository"]
    Repository --> Store["MongoDB"]
    Store --> Authorization["Authorization server client validation"]
    Authorization --> Gateway["OpenFrame Gateway OAuth flow"]
```

## Maintenance Notes

When changing this module, preserve the distinction between first-start creation and existing-client reconciliation. Any new property added to the creation builder is not automatically applied to existing clients unless an explicit reconciliation rule is implemented.

Changes to grant identifiers, authentication methods, or secret encoding affect the authorization server and gateway together. Validate those changes against the corresponding authorization-server configuration and the gateway's OAuth client settings before release.
