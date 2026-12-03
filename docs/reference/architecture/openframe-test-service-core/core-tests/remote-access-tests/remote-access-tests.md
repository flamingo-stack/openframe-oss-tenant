# Remote Access Tests

The Remote Access Tests module is an end-to-end test suite for remote-access policy resolution and remote-session lifecycle behavior. It is provided by the `com.openframe.oss:openframe-test-service-core` artifact from OpenFrame OSS Library at version `7.0.11`, and it runs through this repository's OpenFrame test service.

The module contains two complementary suites:

- [Remote Access Policy Test](remote_access_policy_test.md) verifies policy inheritance, scope precedence, invalid identifiers, pipeline setup, and state restoration.
- [Remote Access Session Test](remote_access_session_test.md) verifies request creation, device approval, policy-settled requests, session creation and termination, audit history, pagination, and cleanup.

The implementations are maintained in OpenFrame OSS Library:

- [`RemoteAccessPolicyTest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/RemoteAccessPolicyTest.java)
- [`RemoteAccessSessionTest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/RemoteAccessSessionTest.java)

## Purpose And Scope

Remote Access Tests protect the contract between the OpenFrame API, an enrolled device, the technician-facing test client, and the device-side agent. They exercise both the policy that determines how a session is settled and the request-to-session lifecycle that follows.

The module validates that:

1. Remote-access mode resolves from the most specific available scope.
2. Organization and device overrides can be set, read, and cleared without changing unrelated scopes.
3. Invalid organization and device identifiers produce stable domain or GraphQL error codes.
4. A request records the resolved policy, technician, device, reason, timestamps, and session kind.
5. `APPROVAL_REQUIRED` leaves a request pending until the device answers.
6. Policy-settled modes produce the expected approved or denied state immediately.
7. An approved request creates an active session, and ending it creates durable history.
8. Repeated operations on settled requests or ended sessions are rejected without changing state.
9. Pipeline setup can enable unattended access and teardown restores the tenant's original mode.
10. Failed runs make a best-effort attempt to remove only state created by the suite.

## Architecture Overview

The tests are black-box integration tests. JUnit invokes the test classes, API clients issue GraphQL or machine-endpoint calls, and DTOs represent the returned policy, request, session, and error contracts.

```mermaid
flowchart LR
    Runner["JUnit 5 Runner"] --> PolicyTest["Remote Access Policy Test"]
    Runner --> SessionTest["Remote Access Session Test"]
    PolicyTest --> PolicyApi["Remote Access Policy API"]
    PolicyTest --> OrganizationApi["Organization API"]
    PolicyTest --> DeviceApi["Device API"]
    SessionTest --> RemoteApi["Remote Access API"]
    SessionTest --> MachineApi["Remote Access Machine API"]
    SessionTest --> AgentAuth["Agent Auth API"]
    PolicyApi --> OpenFrameApi["OpenFrame API"]
    OrganizationApi --> OpenFrameApi
    DeviceApi --> OpenFrameApi
    RemoteApi --> OpenFrameApi
    MachineApi --> DeviceAgent["Enrolled Device Agent"]
    AgentAuth --> DeviceAgent
```

The runtime relationship is:

- The tenant service hosts the system under test and supplies the environment, credentials, and test-service execution context.
- OpenFrame OSS Library supplies the test classes, API clients, DTOs, generators, fixtures, and helpers.
- The OpenFrame API persists and resolves remote-access policy, request, and session state.
- The enrolled Windows device supplies the machine endpoint used to acknowledge and approve requests.

## Policy Resolution

The policy suite verifies a most-specific-wins chain:

```mermaid
flowchart TD
    Device["Device Override"] --> DeviceCheck{{"Override Present?"}}
    DeviceCheck -->|"Yes"| DeviceMode["DEVICE Effective Mode"]
    DeviceCheck -->|"No"| Organization["Organization Override"]
    Organization --> OrganizationCheck{{"Override Present?"}}
    OrganizationCheck -->|"Yes"| OrganizationMode["ORGANIZATION Effective Mode"]
    OrganizationCheck -->|"No"| Tenant["Tenant Mode"]
    Tenant --> TenantCheck{{"Mode Present?"}}
    TenantCheck -->|"Yes"| TenantMode["TENANT Effective Mode"]
    TenantCheck -->|"No"| Defaults["Code Default"]
    Defaults --> DefaultMode["DEFAULTS Effective Mode"]
```

A stored `mode` is null when a scope has no override. `effectiveMode` always reports the mode that applies, while `effectiveScope` identifies the scope that supplied it. The policy suite confirms that clearing an override restores the previously inherited mode and scope.

The session suite records the resolved mode and policy scope at request creation. This makes the decision auditable even if policy changes later.

## Request And Session Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING: APPROVAL_REQUIRED request
    [*] --> APPROVED: SILENT_ACCESS request
    [*] --> DENIED: DENY_ACCESS request
    PENDING --> APPROVED: Device approves
    PENDING --> REVOKED: Technician revokes
    APPROVED --> ACTIVE: Session opens
    ACTIVE --> ENDED: Technician ends session
    APPROVED --> EXPIRED: Session or request expires
    PENDING --> EXPIRED: Request expires
    APPROVED --> [*]
    DENIED --> [*]
    REVOKED --> [*]
    ENDED --> [*]
    EXPIRED --> [*]
```

The lifecycle assertions establish these invariants:

- Request and session identifiers are 26-character ULIDs.
- A request is tied to an OpenFrame machine identifier, not a Relay global identifier.
- A second live request from the same caller returns the caller's existing request with `created=false`.
- A device approval changes a pending request to `APPROVED` and records `USER` as the decision source.
- A request settled by policy cannot be approved by the device and returns HTTP 409 with the settled status.
- Ending a session changes it to `ENDED`, records `ADMIN` as the end reason, sets duration, and expires the associated request.
- Ending an already ended session returns `REMOTE_SESSION_ENDED` and leaves the original session unchanged.

## Test Execution Coordination

The two classes use ordered tests because later assertions depend on state established by earlier cases. Assumptions intentionally skip environment-dependent cases rather than mutating an unrelated device.

The policy suite uses the tags `remote-access-setup` and `remote-access-teardown` to coordinate with unattended session tests. Setup changes the tenant mode to `SILENT_ACCESS` and stores the previous value in `PipelineContext`. Teardown restores that value. This avoids an approval gate that would wait for a person at the device during a pipeline run.

The session suite selects the enrolled Windows machine `vm115982`, preferring an online copy when duplicate records exist. Before creating a request, it waits for another session from the same account to finish. If the device is unavailable or occupied by another run, JUnit assumptions skip the affected case.

## Cleanup And Isolation

Both suites use `@AfterAll` recovery logic:

- Policy cleanup clears a device override only when this suite may have set it, clears its organization override when applicable, and archives its throwaway organization if normal teardown did not complete.
- Session cleanup attempts to revoke a request and end a session opened by that request. Settled operations are safe no-ops or return the documented settled-state response.

This ownership tracking is important in shared QA environments. The tests do not overwrite pre-existing device or organization overrides that they did not create.

## API And Contract Surface

The module exercises the following upstream contracts:

| Area | Main types and operations |
| --- | --- |
| Policy | `RemoteAccessPolicyApi`, `OrganizationRemoteAccessPolicy`, `DeviceRemoteAccess`, policy payloads |
| Organization setup | `OrganizationApi`, `OrganizationGenerator`, `CreateOrganizationRequest` |
| Device discovery | `DeviceApi`, `DeviceGenerator`, `Machine`, `DeviceStatus` |
| Remote request and session | `RemoteAccessApi`, request and session DTOs, connection and audit DTOs |
| Device response | `RemoteAccessMachineApi` acknowledgement and approval operations |
| Agent identity | `AgentAuthApi`, `AgentIdentity`, `SshMachineVerifier` |
| Pipeline state | `PipelineContext` and `RunId` |
| Assertions and waiting | AssertJ, JUnit assumptions, and `FleetWait` |

The tests distinguish mutation-level `UserError` values from transport-level GraphQL errors. Unknown organizations use `ORGANIZATION_NOT_FOUND`; unknown devices use `DEVICE_NOT_FOUND`. GraphQL refusals can still return HTTP 200 with null data and an error extension code.

## Failure Diagnosis

Use the suite and order to localize failures:

- Policy orders 1–4 indicate organization creation, inheritance, override, clearing, or organization validation problems.
- Policy orders 6–9 indicate device discovery, device-scope precedence, or device validation problems. Skips usually mean the expected device is absent or already has an unrelated override.
- A setup failure can leave the tenant mode unchanged, causing approval-required sessions to wait for device interaction.
- A teardown failure should be checked against `PipelineContext` and the tenant's current mode.
- Session orders 1–6 cover request creation, idempotency, device approval, policy settlement, and revocation.
- Session orders 7–12 cover active-session reads, termination, session history, and request audit history.
- Session orders 13–14 cover pending-request revocation and invalid device identifiers.

When investigating a failure, first determine whether the operation was expected to be live, policy-settled, or already terminal. Then compare the request's recorded `mode`, `policyScope`, `decisionSource`, and timestamps with the corresponding session state.

## Source And Version

Remote Access Tests are assembled into the tenant service from OpenFrame OSS Library's `openframe-test-service-core` artifact, pinned at version `7.0.11`. The detailed behavior and exact assertions are documented in [Remote Access Policy Test](remote_access_policy_test.md) and [Remote Access Session Test](remote_access_session_test.md).
