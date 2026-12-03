# Auth Services

## Overview

The Auth Services module is the authentication boundary for the OpenFrame client service. It is supplied by the `openframe-client-core` artifact from the OpenFrame OSS Library and contains five Spring components for issuing JWTs, protecting machine-token issuance, and recording authentication failures.

The module does not itself define HTTP controllers or persistence implementations. It coordinates shared security, audit, machine, and tenant repositories supplied by other OpenFrame libraries.

## Module Position

Auth Services sits between client authentication entry points and shared security and data infrastructure. Token generators create claims through `JwtService`; the guard checks machine and tenant state through repositories; audit components translate authentication failures into recorded outcomes and HTTP status mappings.

```mermaid
flowchart LR
    Entry["Client Authentication Entry Point"] --> Services["Auth Services"]
    Services --> Jwt["JwtService"]
    Services --> MachineRepo["Machine Repository"]
    Services --> TenantRepo["Tenant Repository"]
    Services --> Audit["Audit Recorder and Resolver"]
    Services --> Response["Token or Authentication Outcome"]
```

## Source Components

All five components are in the OpenFrame OSS Library, artifact `com.openframe.oss:openframe-client-core`, version `7.0.11` in this repository.

| Component | Responsibility |
| --- | --- |
| `AccessTokenGenerator` | Builds and signs access-token claims for an OAuth client and grant type. |
| `RefreshTokenGenerator` | Builds and signs initial and subsequent refresh-token claims. |
| `MachineTokenGuard` | Refuses tokens for deleted machines or machines belonging to blocked tenants when enabled. |
| `AgentAuthAudit` | Records failed device authentication with an outcome, reason, machine target, and request details. |
| `MachineDeletedAuditFailureStatus` | Maps `MachineDeletedException` to HTTP `410 Gone`. |

Source: [Auth Services in the OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/auth)

## Token Generation

### Access Tokens

`AccessTokenGenerator.generate` builds a JWT for an `OAuthClient` and a supplied grant type, then delegates signing to `JwtService`. The claims are:

| Claim | Meaning |
| --- | --- |
| `iss` | Fixed issuer `https://auth.openframe.com`. |
| `iat` | Current issuance time. |
| `exp` | Issuance time plus `security.oauth2.token.access.expiration-seconds`. |
| `sub` | The OAuth client ID. |
| `machine_id` | The machine ID associated with the client. |
| `grant_type` | The grant used to obtain the token. |
| `roles` | Roles assigned to the OAuth client. |

The token type constant is `Bearer`, although the supplied generator does not add it to the JWT claims.

### Refresh Tokens

`RefreshTokenGenerator.generate` creates an initial refresh token with the client ID as `sub`, `refresh_count` set to `0`, and an expiration controlled by `security.oauth2.token.refresh.expiration-seconds`. `generateNext` increments the supplied refresh count before placing it in the next token. The configured `security.oauth2.token.refresh.max-refresh-count` is exposed by the component for callers that enforce the refresh limit; the generator itself does not show that limit check.

```mermaid
flowchart TD
    Request["Authentication request"] --> Guard["Check machine and tenant state"]
    Guard --> Allowed{{"Token allowed?"}}
    Allowed -->|"No"| Failure["Raise authentication failure"]
    Allowed -->|"Yes"| Kind{{"Access or refresh token?"}}
    Kind -->|"Access"| Access["Build access claims"]
    Kind -->|"Refresh"| Refresh["Build refresh claims"]
    Access --> Sign["Sign with JwtService"]
    Refresh --> Sign
    Sign --> Result["Return JWT"]
```

## Machine Token Protection

`MachineTokenGuard.requireTokenAllowed` is active only when `openframe.client.token.reject-deleted-machines` is enabled and a machine ID is present. It uses positive evidence only: a missing machine or tenant does not cause refusal.

The guard refuses:

- A machine whose status is `DELETED`, by throwing `MachineDeletedException`.
- A machine belonging to a tenant whose status is `BLOCKED`, by throwing `TenantBlockedException`.

A machine pending deletion is not refused unless its status is already `DELETED`. This distinction allows the client to receive a final uninstall or deactivation instruction.

The intended client behavior differs by failure: deleted machines are terminal and map to `410 Gone`, while blocked tenants map to `403 Forbidden` and may recover after an unblock.

## Authentication Auditing

`AgentAuthAudit.failed` records the `DEVICE_AUTH_FAIL` action through `AuditRecorder.recordOnce`. It removes the `agent_` prefix from the client ID when deriving the machine target. The audit details include `request=token` and the supplied grant type.

A `BadJwtException` is explicitly classified as `REFUSED` with the exception message. Other failures are classified through `AuditOutcomeResolver`. The idempotency key combines the grant type and client ID, using `-` when the client ID is absent.

`MachineDeletedAuditFailureStatus` implements `AuditFailureStatus` and returns `HttpStatus.GONE` only for `MachineDeletedException`. Other failures are left unresolved so another status provider can handle them.

```mermaid
sequenceDiagram
    participant Endpoint as Token Endpoint
    participant Guard as MachineTokenGuard
    participant Audit as AgentAuthAudit
    participant Recorder as AuditRecorder
    Endpoint->>Guard: requireTokenAllowed(machine ID)
    alt Machine deleted or tenant blocked
        Guard-->>Endpoint: Raise domain exception
        Endpoint->>Audit: failed(client ID, grant type, failure)
        Audit->>Recorder: recordOnce(DEVICE_AUTH_FAIL)
    else Allowed
        Guard-->>Endpoint: Continue token processing
    end
```

## Security Boundaries

Auth Services handles client IDs, machine IDs, roles, signed tokens, and authentication failure details. Callers should protect token inputs and outputs, avoid logging secrets, and provide the JWT signing configuration required by `JwtService`.

The guard is deliberately fail-open for missing records: only positive evidence of a deleted machine or blocked tenant refuses issuance. This behavior should remain aligned with the gateway's machine-state checks.

## Configuration

The module reads these properties:

| Property | Used by | Purpose |
| --- | --- | --- |
| `security.oauth2.token.access.expiration-seconds` | `AccessTokenGenerator` | Access-token lifetime. |
| `security.oauth2.token.refresh.expiration-seconds` | `RefreshTokenGenerator` | Refresh-token lifetime. |
| `security.oauth2.token.refresh.max-refresh-count` | `RefreshTokenGenerator` | Maximum refresh count exposed to callers. |
| `openframe.client.token.reject-deleted-machines` | `MachineTokenGuard` | Enables deleted-machine and blocked-tenant refusal checks. |

## Operational Behavior

Authentication failures should be audited through `AgentAuthAudit`. A deleted-machine failure should be surfaced as `410 Gone`, allowing the client to treat deletion as terminal; a blocked-tenant failure should be surfaced as `403 Forbidden`, allowing recovery after unblocking.

The supplied components do not implement token persistence, refresh-count enforcement, HTTP controllers, or JWT signature configuration. Those concerns belong to callers and shared OpenFrame infrastructure and must be verified there before changing deployment behavior.

## Extension and Maintenance Guidance

When changing this module:

1. Preserve the documented JWT claim names because downstream authorization depends on them.
2. Keep issuer, subject, machine identity, grant type, roles, and expiration semantics synchronized with token consumers.
3. Apply the refresh-count limit in the refresh workflow, not merely in token construction.
4. Retain the distinction between deleted machines and blocked tenants.
5. Preserve `recordOnce` idempotency keys so repeated failures do not create uncontrolled duplicate audit entries.
6. Add tests for disabled guard behavior, null machine IDs, deleted machines, blocked tenants, missing records, initial refresh tokens, and incremented refresh tokens.

## Known Scope Limits

This documentation is based on the five supplied Java components. It does not infer controller routes, repository query implementations, JWT signing algorithms, token persistence, or the caller that enforces the maximum refresh count. Those details should be documented from their owning components when available.
