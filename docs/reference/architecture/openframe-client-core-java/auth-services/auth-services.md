# Auth Services

## Overview

The Auth Services module provides machine-facing authentication support for the OpenFrame client runtime. It is implemented in the `com.openframe.oss:openframe-client-core` library and runs as part of this repository's `openframe/services/openframe-client` service.

The module has four responsibilities:

- Generate short-lived access tokens for an OAuth client.
- Generate and rotate refresh tokens with bounded refresh metadata.
- Prevent token issuance to deleted machines or machines belonging to blocked tenants.
- Record failed device-authentication attempts and map deleted-machine failures to an HTTP response that causes the client to stop retrying.

The module does not implement a complete OAuth endpoint by itself. Controllers and request-processing components invoke these Spring components, while `JwtService`, repositories, audit services, and domain exceptions provide the surrounding infrastructure.

## Architecture Overview

```mermaid
flowchart LR
    Request["Machine Token Request"] --> Guard["Machine Token Guard"]
    Guard --> MachineRepo["Machine Repository"]
    Guard --> TenantRepo["Tenant Repository"]
    Guard --> Access["Access Token Generator"]
    Access --> Jwt["JWT Service"]
    Request --> Refresh["Refresh Token Generator"]
    Refresh --> Jwt
    Request --> Failure["Authentication Failure"]
    Failure --> Audit["Agent Auth Audit"]
    Failure --> Status["Deleted Machine Status"]
    Audit --> Recorder["Audit Recorder"]
    Status --> Http["HTTP Status Mapping"]
```

The normal access-token path is guarded before token creation. The refresh-token path creates a JWT containing refresh state, while failure handling records an audit event and translates a `MachineDeletedException` to `410 Gone`.

## Module Components

### Access Token Generation

[`AccessTokenGenerator.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/auth/AccessTokenGenerator.java) is a Spring component that creates bearer access tokens through `JwtService`.

Its `generate(OAuthClient client, String grantType)` operation builds claims containing:

- Issuer `https://auth.openframe.com`.
- Current issue time and an expiration derived from `security.oauth2.token.access.expiration-seconds`.
- The OAuth client ID as the JWT subject.
- The machine ID associated with the OAuth client.
- The requested grant type.
- The client's roles.

The token type is represented internally as `Bearer`. The class exposes the configured access-token lifetime through `expirationSeconds`, which allows neighboring authentication code to use the same configured duration when constructing responses or refresh behavior.

### Refresh Token Generation

[`RefreshTokenGenerator.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/auth/RefreshTokenGenerator.java) creates refresh JWTs through the same `JwtService`.

The initial token contains the client ID as its subject, a `refresh_count` of `0`, issue time, and an expiration based on `security.oauth2.token.refresh.expiration-seconds`. `generateNext` creates a subsequent token with the supplied count incremented by one. The configured `security.oauth2.token.refresh.max-refresh-count` value is exposed as `maxRefreshCount` for the caller that enforces the refresh limit.

The generator itself creates and carries refresh-count state. The component that processes a refresh request is responsible for rejecting a request once the configured maximum has been reached.

### Machine Token Guard

[`MachineTokenGuard.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/auth/MachineTokenGuard.java) performs positive-state checks before a device token is issued.

The guard is enabled by `openframe.client.token.reject-deleted-machines`, which defaults to `false`. When enabled and given a non-null machine ID, it:

1. Looks up the machine by machine ID.
2. Rejects a machine whose status is `DELETED` with `MachineDeletedException`.
3. Resolves the machine's tenant.
4. Rejects a machine whose tenant status is `BLOCKED` with `TenantBlockedException`.
5. Allows the request when the machine or tenant cannot be found, because only positive evidence triggers refusal.

A machine pending deletion is not rejected unless its status is already `DELETED`. This preserves the ability to deliver the uninstall operation that completes the lifecycle transition.

The two rejection outcomes have intentionally different client behavior:

- `MachineDeletedException` is mapped to `410 Gone`. The client can treat this as final, stop its tools, back off, and uninstall rather than retrying indefinitely.
- `TenantBlockedException` is mapped to `403 Forbidden`. The client can pause and retry after the tenant is unblocked.

### Failed Authentication Audit

[`AgentAuthAudit.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/auth/AgentAuthAudit.java) records failed device-authentication attempts.

The `failed` operation:

- Uses `REFUSED` for `BadJwtException` failures.
- Delegates other failures to `AuditOutcomeResolver`.
- Removes the `agent_` prefix from the client ID when selecting the audit target machine ID.
- Records action `DEVICE_AUTH_FAIL`.
- Includes the token request and grant type in audit details.
- Uses a deduplication key based on grant type and client ID through `AuditRecorder.recordOnce`.

A missing client ID is represented safely as `-` in the deduplication key. This keeps malformed or incomplete authentication requests auditable without allowing null data to break failure processing.

### Deleted-Machine HTTP Status Mapping

[`MachineDeletedAuditFailureStatus.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/auth/MachineDeletedAuditFailureStatus.java) implements `AuditFailureStatus`.

It maps `MachineDeletedException` to `HttpStatus.GONE`, producing HTTP `410 Gone`. For all other failures it returns an empty result, allowing other status providers or the default error handling path to decide the response.

## Authentication Flows

### Access Token Flow

```mermaid
sequenceDiagram
    participant Client as "OpenFrame Client"
    participant Guard as "Machine Token Guard"
    participant Machine as "Machine Repository"
    participant Tenant as "Tenant Repository"
    participant Generator as "Access Token Generator"
    participant Jwt as "JWT Service"

    Client->>Guard: Request token for machine ID
    Guard->>Machine: Find machine by machine ID
    Machine-->>Guard: Machine status and tenant ID
    Guard->>Tenant: Find tenant by tenant ID
    Tenant-->>Guard: Tenant status
    alt Machine is deleted
        Guard-->>Client: MachineDeletedException
    else Tenant is blocked
        Guard-->>Client: TenantBlockedException
    else Token is allowed
        Guard->>Generator: Generate access token
        Generator->>Jwt: Sign access-token claims
        Jwt-->>Generator: Signed JWT
        Generator-->>Client: Bearer access token
    end
```

The guard is deliberately placed before access-token generation. This prevents an agent from obtaining a fresh token after the gateway has already rejected its previous token because the machine or tenant is no longer allowed to operate.

### Refresh Token Flow

```mermaid
flowchart TD
    Start["Refresh Request"] --> Validate["Validate Refresh JWT"]
    Validate --> Count["Read refresh_count"]
    Count --> Limit{"Within configured limit?"}
    Limit -->|"Yes"| Next["Generate Next Refresh Token"]
    Next --> Access["Generate Access Token"]
    Access --> Response["Return Token Response"]
    Limit -->|"No"| Reject["Reject Refresh Request"]
```

`RefreshTokenGenerator` supports both the initial token and the next-token operation. Request validation, signature verification, expiration checks, and maximum-count enforcement are performed by the surrounding authentication flow.

### Failed Authentication Flow

```mermaid
flowchart TD
    Failure["Authentication Failure"] --> Audit["Agent Auth Audit"]
    Audit --> JwtFailure{"Bad JWT?"}
    JwtFailure -->|"Yes"| Refused["Record Refused Outcome"]
    JwtFailure -->|"No"| Resolve["Resolve Failure Outcome"]
    Refused --> Record["Record DEVICE_AUTH_FAIL"]
    Resolve --> Record
    Failure --> Deleted{"Machine Deleted?"}
    Deleted -->|"Yes"| Gone["Return 410 Gone"]
    Deleted -->|"No"| Default["Continue Default Status Resolution"]
```

Auditing and HTTP status selection are separate concerns. A failed request can be recorded regardless of whether it is a deleted-machine failure, and the status mapper only claims the specific exception it understands.

## Configuration Contract

| Property | Used By | Meaning |
|---|---|---|
| `security.oauth2.token.access.expiration-seconds` | `AccessTokenGenerator` | Lifetime of generated access tokens. |
| `security.oauth2.token.refresh.expiration-seconds` | `RefreshTokenGenerator` | Lifetime of generated refresh tokens. |
| `security.oauth2.token.refresh.max-refresh-count` | `RefreshTokenGenerator` and its caller | Maximum refresh-count policy exposed to refresh processing. |
| `openframe.client.token.reject-deleted-machines` | `MachineTokenGuard` | Enables refusal of tokens for deleted machines and blocked tenants. Defaults to `false`. |

The module also depends on the configured JWT signing behavior supplied by `JwtService`. Signing keys, algorithms, and validation settings are therefore owned by the shared security configuration rather than duplicated in this module.

## Dependencies and Boundaries

The Auth Services module is supplied by the pinned `com.openframe.oss:openframe-client-core` artifact at version `7.0.11`, as recorded in this repository's ecosystem metadata. Its principal collaborators are:

- `JwtService` for signing access and refresh JWTs.
- `OAuthClient`, `Machine`, `Tenant`, and their status types for authentication context and policy decisions.
- `MachineRepository` and `TenantRepository` for machine and tenant lookups.
- `AuditRecorder` and `AuditOutcomeResolver` for durable, deduplicated failure auditing.
- `MachineDeletedException` and `TenantBlockedException` for domain-specific refusal behavior.
- Spring component and configuration injection for lifecycle and property binding.

The module does not own persistence schemas, gateway route definitions, or client retry logic. It supplies decisions and token material to those surrounding layers. In particular, the client-side handling of `410 Gone` and `403 Forbidden` is outside these five components, although the exception and status choices are designed to drive that behavior.

## Security and Operational Considerations

- Access tokens contain machine identity, grant type, and roles, so claim validation and signing-key management must remain consistent across the token issuer and resource servers.
- Access-token expiration is calculated from the current time for each generation operation.
- Refresh tokens carry a monotonic refresh counter, but callers must enforce `maxRefreshCount` and validate the token before calling `generateNext`.
- Deleted-machine refusal is opt-in through configuration. Deployments that require final device decommissioning behavior should explicitly enable `openframe.client.token.reject-deleted-machines`.
- Missing machine or tenant records do not cause refusal in `MachineTokenGuard`; this fail-open lookup behavior is intentional and should be considered when designing data consistency and deletion workflows.
- Authentication failures are recorded once per grant type and client identifier, reducing duplicate audit noise during repeated retries.
- `MachineDeletedException` must remain distinguishable from temporary authentication failures so the client receives `410 Gone` rather than a retry-oriented status.

## Source And Ownership

All five implementation components are provided by the OpenFrame OSS Library and run through this repository's OpenFrame client service. The source links in this document point to the exact library revision represented by the supplied component definitions.
