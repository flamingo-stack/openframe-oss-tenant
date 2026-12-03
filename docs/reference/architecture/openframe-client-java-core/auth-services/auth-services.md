# Auth Services

## Overview

The Auth Services module provides the device-facing authentication primitives used by the OpenFrame client service. It generates short-lived access tokens, issues refresh tokens, guards token issuance against deleted machines and blocked tenants, and records failed authentication attempts for audit purposes.

The implementation is supplied by the OpenFrame OSS Library dependency `com.openframe.oss:openframe-client-core` at version `7.0.11`. In this tenant deployment, the library code runs as part of the `openframe-client` service.

The module contains five Spring-managed components:

- `AccessTokenGenerator` creates signed access tokens for an OAuth client.
- `RefreshTokenGenerator` creates initial and subsequent refresh tokens with a bounded refresh counter.
- `MachineTokenGuard` prevents token issuance to deleted machines and machines belonging to blocked tenants when the guard is enabled.
- `MachineDeletedAuditFailureStatus` maps deleted-machine failures to HTTP `410 Gone`.
- `AgentAuthAudit` records failed device authentication attempts and classifies their outcomes.

Source implementation: [Auth Services in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/auth)

## Architectural Role

Auth Services sits between the client authentication endpoint and the shared security, persistence, and audit layers. It does not implement the JWT cryptography itself. Instead, it constructs claims and delegates signing to `JwtService`. It also delegates machine and tenant lookups to repositories and delegates audit persistence and outcome classification to the audit subsystem.

```mermaid
flowchart LR
    endpoint["Client Authentication Endpoint"] --> guard["Machine Token Guard"]
    guard --> machineRepo["Machine Repository"]
    guard --> tenantRepo["Tenant Repository"]
    guard --> access["Access Token Generator"]
    access --> jwt["JWT Service"]
    endpoint --> refresh["Refresh Token Generator"]
    refresh --> jwt
    endpoint --> audit["Agent Auth Audit"]
    audit --> resolver["Audit Outcome Resolver"]
    audit --> recorder["Audit Recorder"]
    failureStatus["Machine Deleted Audit Failure Status"] --> endpoint
```

The guard and failure-status components work together to give agents distinct behavior for permanent and reversible failures:

- A deleted machine is rejected with `410 Gone`, allowing the agent to stop retrying, stop its tools, and eventually uninstall.
- A blocked tenant is rejected with `403 Forbidden`, allowing the agent to pause and retry after the tenant is unblocked.
- Missing machine or tenant records do not themselves cause rejection. The guard refuses only when it finds positive evidence of a deleted machine or blocked tenant.

## Component Responsibilities

### Access Token Generator

`AccessTokenGenerator` is a Spring `@Component` that produces an access token for an `OAuthClient` and a supplied grant type.

Its `generate` operation:

1. Builds a `JwtClaimsSet`.
2. Sets the issuer to `https://auth.openframe.com`.
3. Sets issue and expiration timestamps.
4. Uses the OAuth client ID as the JWT subject.
5. Adds the machine ID, grant type, and client roles as claims.
6. Delegates token creation to `JwtService`.

The access-token lifetime is injected from `security.oauth2.token.access.expiration-seconds` and is exposed through `expirationSeconds` for consumers that need to reason about the configured lifetime.

The generated claims are:

| Claim | Value | Purpose |
| --- | --- | --- |
| `iss` | `https://auth.openframe.com` | Identifies the token issuer. |
| `iat` | Current instant | Records when the token was issued. |
| `exp` | Issue time plus configured lifetime | Limits token validity. |
| `sub` | `OAuthClient.clientId` | Identifies the authenticated client. |
| `machine_id` | `OAuthClient.machineId` | Associates the token with a machine. |
| `grant_type` | Method argument | Preserves the authentication grant used. |
| `roles` | `OAuthClient.roles` | Carries client authorization roles. |

### Refresh Token Generator

`RefreshTokenGenerator` issues refresh tokens through two operations:

- `generate(clientId)` creates the initial token with `refresh_count` set to `0`.
- `generateNext(clientId, refreshCount)` creates the next token with `refresh_count` incremented by one.

Both token forms contain the client ID as `sub`, issue and expiration timestamps, and are signed by `JwtService`. The lifetime comes from `security.oauth2.token.refresh.expiration-seconds`. The configured `security.oauth2.token.refresh.max-refresh-count` is exposed as `maxRefreshCount` so the refresh workflow can enforce its upper bound.

The generator itself increments the count but does not enforce the maximum. Enforcement belongs to the caller that validates a presented refresh token and decides whether another refresh is allowed.

```mermaid
flowchart TD
    start["Refresh Request"] --> validate["Validate Refresh Token"]
    validate --> count{"Refresh Count Below Maximum?"}
    count -->|"yes"| next["Generate Next Token"]
    next --> increment["Set Count To Current Count Plus One"]
    increment --> sign["Sign With JWT Service"]
    sign --> response["Return Refresh Token"]
    count -->|"no"| reject["Reject Refresh Request"]
```

### Machine Token Guard

`MachineTokenGuard` is an optional policy gate invoked before an access token is issued. The policy is controlled by `openframe.client.token.reject-deleted-machines`, which defaults to `false`.

When enabled and given a non-null machine ID, the guard:

1. Loads the machine by machine ID.
2. Rejects the request with `MachineDeletedException` if the machine status is `DELETED`.
3. Reads the machine tenant ID when the machine exists.
4. Loads the tenant when the tenant ID has text.
5. Rejects the request with `TenantBlockedException` if the tenant status is `BLOCKED`.
6. Returns normally in all other cases.

A machine pending deletion is not rejected by this component because only the `DELETED` device status is checked. This allows the machine to receive the uninstall instruction associated with its lifecycle.

The guard uses positive checks only: an absent machine or absent tenant does not result in rejection. This behavior avoids turning incomplete lookup data into a blanket authentication failure and is consistent with the gateway-side policy described by the component.

### Machine Deleted Audit Failure Status

`MachineDeletedAuditFailureStatus` implements the shared `AuditFailureStatus` contract. Its `statusOf` method maps `MachineDeletedException` to `HttpStatus.GONE` and returns an empty result for all other failures.

This mapping is important to client lifecycle behavior. A `410 Gone` response communicates that the machine identity is permanently invalid, unlike a conventional authentication failure that could cause repeated retries.

### Agent Auth Audit

`AgentAuthAudit` records failed device authentication attempts as the `DEVICE_AUTH_FAIL` audit action.

For each failure, it determines the audit outcome as follows:

- `BadJwtException` is explicitly classified as `REFUSED`, using the exception message as the reason.
- Other failures are classified through `AuditOutcomeResolver`.

The audit target is derived from the client ID by removing the `agent_` prefix. The recorded details include `request: token` and the supplied grant type. `AuditRecorder.recordOnce` receives a deduplication key composed of the grant type and client ID, with `-` used when the client ID is null.

```mermaid
flowchart TD
    failure["Authentication Failure"] --> jwtFailure{"Bad JWT Exception?"}
    jwtFailure -->|"yes"| refused["Outcome: REFUSED"]
    jwtFailure -->|"no"| resolve["Resolve Failure Outcome"]
    refused --> target["Remove agent_ Prefix From Client ID"]
    resolve --> target
    target --> record["Record DEVICE_AUTH_FAIL Once"]
```

## Authentication and Failure Flow

The expected device-token flow combines policy checks, token generation, and failure handling at the authentication boundary.

```mermaid
sequenceDiagram
    participant Agent as "OpenFrame Agent"
    participant Endpoint as "Authentication Endpoint"
    participant Guard as "Machine Token Guard"
    participant Machine as "Machine Repository"
    participant Tenant as "Tenant Repository"
    participant Generator as "Access Token Generator"
    participant JWT as "JWT Service"
    participant Audit as "Agent Auth Audit"

    Agent->>Endpoint: Request access token
    Endpoint->>Guard: Check machine token policy
    Guard->>Machine: Find machine by machine ID
    Machine-->>Guard: Machine status and tenant ID
    Guard->>Tenant: Find tenant when needed
    Tenant-->>Guard: Tenant status
    alt Machine is deleted
        Guard-->>Endpoint: MachineDeletedException
        Endpoint->>Audit: Record failed authentication
        Endpoint-->>Agent: HTTP 410 Gone
    else Tenant is blocked
        Guard-->>Endpoint: TenantBlockedException
        Endpoint->>Audit: Record failed authentication
        Endpoint-->>Agent: HTTP 403 Forbidden
    else Token is allowed
        Guard-->>Endpoint: Allow request
        Endpoint->>Generator: Generate access token
        Generator->>JWT: Sign access-token claims
        JWT-->>Generator: Signed token
        Generator-->>Endpoint: Access token
        Endpoint-->>Agent: Bearer access token
    end
```

The exact endpoint controller is outside the supplied Auth Services component set. The module should therefore be understood as the policy and token-generation layer used by that endpoint, not as the endpoint itself.

## Configuration Contract

The supplied components read the following properties:

| Property | Consumer | Effect |
| --- | --- | --- |
| `security.oauth2.token.access.expiration-seconds` | `AccessTokenGenerator` | Access-token lifetime. |
| `security.oauth2.token.refresh.expiration-seconds` | `RefreshTokenGenerator` | Refresh-token lifetime. |
| `security.oauth2.token.refresh.max-refresh-count` | `RefreshTokenGenerator` and its caller | Maximum refresh count exposed to the refresh workflow. |
| `openframe.client.token.reject-deleted-machines` | `MachineTokenGuard` | Enables or disables deleted-machine and blocked-tenant token rejection. Defaults to `false`. |

`JwtService` configuration, signing keys, endpoint wiring, and persistence implementation are provided by shared security and data modules rather than by Auth Services itself. The module assumes that `JwtService` is correctly configured to sign tokens and that the machine, tenant, and audit beans are available in the Spring application context.

## Data and Security Boundaries

Auth Services handles security-sensitive values including client IDs, machine IDs, roles, grant types, and signed JWT claims. The component boundaries are deliberate:

- Token generators construct claims but delegate signing to `JwtService`.
- `MachineTokenGuard` reads lifecycle state but does not mutate machine or tenant records.
- `AgentAuthAudit` records failure metadata but does not issue or revoke tokens.
- `MachineDeletedAuditFailureStatus` translates a domain exception into an HTTP status without handling the response itself.

The access-token generator includes client roles and machine identity in the token. Any downstream authorization logic that trusts these claims must validate the JWT signature, issuer, and expiration through the shared security configuration.

The refresh-token count is an application-level control signal. Because `generateNext` accepts the current count as an argument, the caller remains responsible for validating that count, enforcing `maxRefreshCount`, and preventing replay or concurrent-refresh inconsistencies.

## Operational Considerations

- Keep access-token lifetimes short enough to limit the impact of token exposure.
- Configure refresh-token lifetime and maximum refresh count together with the refresh endpoint's validation policy.
- Enable `openframe.client.token.reject-deleted-machines` when the deployment requires deleted agents to stop retrying and uninstall.
- Monitor `DEVICE_AUTH_FAIL` audit events for repeated authentication failures, malformed JWTs, and unexpected grant-type patterns.
- Treat `410 Gone` as a terminal machine-identity signal and `403 Forbidden` as a potentially recoverable tenant-policy signal.
- Ensure repository lookups and audit recording are available during authentication processing, since guard and audit failures can affect the token request outcome.

## Component Source References

All five components are implemented in the OpenFrame OSS Library at version `7.0.11`:

- [AccessTokenGenerator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/auth/AccessTokenGenerator.java)
- [AgentAuthAudit.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/auth/AgentAuthAudit.java)
- [MachineDeletedAuditFailureStatus.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/auth/MachineDeletedAuditFailureStatus.java)
- [MachineTokenGuard.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/auth/MachineTokenGuard.java)
- [RefreshTokenGenerator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/auth/RefreshTokenGenerator.java)
