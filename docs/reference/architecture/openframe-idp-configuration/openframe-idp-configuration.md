# Openframe Idp Configuration

The Openframe Idp Configuration module initializes and maintains the OAuth client used by the OpenFrame gateway. It runs inside the OpenFrame Management service and persists the gateway client in MongoDB through the shared OAuth repository infrastructure.

The module is delivered by the `com.openframe.oss:openframe-idp-configuration` artifact at version `7.0.11`. Its implementation is maintained in the OpenFrame OSS Library:

[IdpConfigurationScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-idp-configuration/src/main/java/com/openframe/management/scheduler/IdpConfigurationScheduler.java)

## Purpose and Scope

Openframe Idp Configuration provides startup reconciliation for the gateway's confidential OAuth client. It has two operating modes:

- **Creation:** creates the default registered client when no client exists for the configured client ID.
- **Reconciliation:** updates an existing client when its custom grants, authentication methods, or configured secret no longer match the management service configuration.

The scheduler is intentionally narrow. On an existing client it does not reconcile redirect URIs, scopes, proof-key requirements, consent settings, token lifetimes, or refresh-token reuse settings. Those values are applied when the client is first created and remain managed by the existing registration unless another component changes them.

## Runtime Context

The module is a library component rather than a standalone application. The OpenFrame Management application supplies its Spring runtime, configuration properties, MongoDB connection, password encoder, and scheduled-task infrastructure.

```mermaid
flowchart LR
    Management["OpenFrame Management service"] --> Scheduler["IdpConfigurationScheduler"]
    Scheduler --> Repository["RegisteredClientMongoRepository"]
    Repository --> Mongo["MongoDB OAuth client store"]
    Scheduler --> Encoder["PasswordEncoder"]
    Gateway["OpenFrame Gateway"] -->|"OAuth client credentials"| Mongo
```

The scheduler and its persistence path are assembled from the following runtime roles:

| Role | Responsibility |
| --- | --- |
| `IdpConfigurationScheduler` | Performs one-time initialization and reconciliation. |
| `RegisteredClientMongoRepository` | Finds and saves the gateway's `MongoRegisteredClient`. |
| `PasswordEncoder` | Hashes the configured secret and verifies whether an existing hash matches. |
| MongoDB | Stores the registered OAuth client used by the authorization infrastructure. |
| OpenFrame Gateway | Uses the configured client ID, secret, and redirect URI during OAuth exchanges. |

## Activation and Scheduling

The component is registered only when the following property is enabled:

```yaml
openframe:
  management:
    idp:
      init:
        enabled: true
```

When enabled, Spring schedules `initializeDefaultIdp` with an initial delay of five seconds. The task uses a fixed delay of `Long.MAX_VALUE`, which effectively makes it a startup initialization task rather than a recurring reconciliation loop.

The method is also protected by ShedLock:

- Lock name: `IdpConfigurationScheduler_initializeDefaultIdp`
- Maximum lock duration: ten minutes
- Minimum lock duration: one minute

This prevents multiple management instances from initializing the same client concurrently when the service starts as a cluster.

```mermaid
sequenceDiagram
    participant Spring as Spring scheduler
    participant Lock as ShedLock
    participant Scheduler as IdpConfigurationScheduler
    participant Repo as RegisteredClientMongoRepository
    participant Mongo as MongoDB

    Spring->>Scheduler: Invoke after 5 seconds
    Scheduler->>Lock: Acquire initialization lock
    Lock-->>Scheduler: Lock granted
    Scheduler->>Repo: findByClientId(gatewayClientId)
    Repo->>Mongo: Query registered client
    Mongo-->>Repo: Existing client or empty result
    Repo-->>Scheduler: Optional client
    Scheduler->>Repo: Create or reconcile, when required
    Repo->>Mongo: Save changed client
    Scheduler->>Lock: Release after invocation
```

## Configuration Inputs

The scheduler reads five values from Spring configuration:

| Property | Use |
| --- | --- |
| `openframe.gateway.oauth.client-id` | Identifies the gateway's registered OAuth client. |
| `openframe.gateway.oauth.client-secret` | Secret presented by the gateway and stored as a password hash. |
| `openframe.gateway.oauth.redirect-uri` | Redirect URI assigned when the client is created. |
| `security.oauth2.token.access.expiration-seconds` | Access-token lifetime assigned during creation. |
| `security.oauth2.token.refresh.expiration-seconds` | Refresh-token lifetime assigned during creation. |

The initialization feature itself is controlled by `openframe.management.idp.init.enabled`. If this property is absent or not set to `true`, the component is not created and no client initialization occurs.

## OAuth Client Defaults

When the gateway client does not exist, `create` builds a `MongoRegisteredClient` with the following defaults:

| Client setting | Configured value |
| --- | --- |
| Client ID | `openframe.gateway.oauth.client-id` |
| Client secret | Password-encoded `openframe.gateway.oauth.client-secret` |
| Authentication method | `client_secret_basic` |
| Standard grants | `authorization_code`, `refresh_token` |
| Custom grants | `urn:openframe:params:oauth:grant-type:apple-native`, `urn:openframe:params:oauth:grant-type:signup-ticket` |
| Redirect URI | The configured gateway redirect URI |
| Scopes | `openid`, `profile`, `email`, `offline_access` |
| Proof key | Required |
| Authorization consent | Not required |
| Access-token TTL | `security.oauth2.token.access.expiration-seconds` |
| Refresh-token TTL | `security.oauth2.token.refresh.expiration-seconds` |
| Refresh-token reuse | Disabled |

The custom grants support two specialized exchanges:

- The Apple-native grant supports the native Sign in with Apple exchange.
- The signup-ticket grant supports redeeming a bound mobile signup ticket.

The client is deliberately restricted to `client_secret_basic`. The `none` authentication method is not allowed because PKCE alone must not allow an unauthenticated party to redeem an authorization code for this confidential gateway client.

## Initialization and Reconciliation Flow

The main decision is made by `initializeDefaultIdp`:

1. Query MongoDB by the configured gateway client ID.
2. Call `create` when no client is found.
3. Call `reconcile` when a client is found.
4. Propagate runtime failures after logging the client ID and exception.

```mermaid
flowchart TD
    Start["Management service starts"] --> Enabled{"IDP initialization enabled?"}
    Enabled -->|"No"| Disabled["Scheduler is not registered"]
    Enabled -->|"Yes"| Delay["Wait 5 seconds"]
    Delay --> Lock["Acquire ShedLock"]
    Lock --> Lookup["Find client by configured client ID"]
    Lookup --> Exists{"Client exists?"}
    Exists -->|"No"| Create["Create and save default client"]
    Exists -->|"Yes"| Reconcile["Reconcile grants, auth methods, and secret"]
    Reconcile --> Changed{"Any value changed?"}
    Changed -->|"No"| Complete["Log client already matches"]
    Changed -->|"Yes"| Save["Save updated client"]
    Create --> Complete
    Save --> Complete
    Complete --> Release["Release lock"]
```

## Reconciliation Rules

`reconcile` evaluates three independent changes and saves the client only when at least one is required.

### Custom Grants

`addMissingCustomGrants` copies the existing grant set into a mutable set, handles a null grant collection as empty, and adds both custom grants. Existing standard or custom grants are preserved. This makes the operation additive rather than destructive.

This path supports upgrades from deployments created before the custom grants existed. Without the grants, the token endpoint can reject Apple-native or signup-ticket exchanges with `unauthorized_client`.

### Authentication Methods

`syncAuthenticationMethods` replaces the existing authentication method set whenever it differs from exactly `client_secret_basic`. This also removes legacy `none` authentication from existing registrations.

### Client Secret

`syncClientSecret` verifies the configured plaintext secret against the stored password hash. If the hash matches, no write occurs. If the client has no secret or the configured secret has changed, the scheduler encodes the new value and saves it.

The plaintext secret is never persisted by this component. The log records whether the secret changed, but does not log the secret itself.

```mermaid
flowchart LR
    Existing["Existing registered client"] --> Grants["Add missing custom grants"]
    Grants --> Methods["Set authentication methods to client_secret_basic"]
    Methods --> Secret["Compare configured secret with stored hash"]
    Secret --> Match{"Secret matches?"}
    Match -->|"Yes"| Decision["Save only if grants or methods changed"]
    Match -->|"No"| Encode["Encode configured secret"]
    Encode --> Decision2["Save updated client"]
    Decision --> Persist["Persist when changed"]
    Decision2 --> Persist
```

## Secret Rotation Behavior

Secret rotation requires coordinated restarts:

1. Update `openframe.gateway.oauth.client-secret`.
2. Restart the OpenFrame Management service so the scheduler stores a hash of the new secret.
3. Restart all OpenFrame Gateway instances so they read the same new secret.

Until both sides use the same value, gateway authentication can fail. The scheduler's stored hash may already represent the new secret while a gateway still sends the old one, or a gateway may send the new value before management has reconciled the stored hash. Token exchange, refresh, and revoke operations can therefore be rejected during an uncoordinated rotation.

## Error Handling and Observability

The public scheduled method wraps initialization in a `try` block. Any `RuntimeException` is logged with the configured client ID and rethrown. Rethrowing allows the scheduling and application infrastructure to observe the failed initialization instead of treating it as a successful startup operation.

Successful paths emit these operational outcomes:

- A newly created client is logged with its client ID and redirect URI.
- An unchanged client is logged as already existing.
- An updated client is logged with booleans indicating whether custom grants, authentication methods, or the secret changed.

The logs do not expose the configured client secret or its encoded value.

## Security Considerations

- **Secret storage:** only the password-encoded client secret is saved to MongoDB.
- **Confidential-client authentication:** the gateway must authenticate with `client_secret_basic`.
- **PKCE:** proof-key use is required for the newly created client.
- **Grant minimization:** only the authorization-code, refresh-token, Apple-native, and signup-ticket grants are enabled.
- **Concurrency:** ShedLock limits duplicate initialization across management replicas.
- **Failure visibility:** initialization failures are logged and propagated.
- **Configuration sensitivity:** the client secret should be supplied through the deployment's protected configuration mechanism and must not be committed in plaintext.

## Integration Boundaries

The module relies on neighboring platform capabilities without owning them:

- The OpenFrame Management application hosts the scheduler.
- The OAuth data layer provides `MongoRegisteredClient` and `RegisteredClientMongoRepository`.
- The authorization-server components consume the registered client during OAuth processing.
- The OpenFrame Gateway uses the client credentials and redirect URI when communicating with the identity-provider flow.
- MongoDB provides persistence for the registered client document.

The source implementation belongs to the OpenFrame OSS Library, while this repository supplies the service runtime and deployment configuration that activates it.

## Operational Checklist

Use the following checklist when enabling or troubleshooting the module:

1. Confirm `openframe.management.idp.init.enabled` is `true` in the management service configuration.
2. Confirm the gateway client ID, secret, and redirect URI are present and consistent across management and gateway deployments.
3. Confirm the access and refresh token expiration properties are set before first client creation.
4. Confirm management can connect to MongoDB and access the OAuth client collection.
5. Inspect management logs for creation, reconciliation, or initialization failure messages.
6. After rotating the secret, restart management and all gateway instances together.
7. For an existing client, remember that this module repairs grants, authentication methods, and the secret, but does not update the original redirect URI or token TTL values.

## Summary

Openframe Idp Configuration is a one-time, lock-protected OAuth client bootstrapper for the OpenFrame Gateway. It creates a secure confidential client on first start and performs targeted upgrade-safe reconciliation on later starts. Its most important maintenance responsibilities are preserving the two custom OAuth grants, enforcing `client_secret_basic`, and keeping the MongoDB password hash synchronized with the configured gateway secret.
