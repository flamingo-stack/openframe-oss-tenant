# Remote Access Tests

## Purpose

The Remote Access Tests module is the end-to-end contract suite for remote-access policy resolution and remote-session lifecycle behavior. It runs in the OpenFrame test service and consumes the `com.openframe.oss:openframe-test-service-core` artifact at version `7.0.11` from the OpenFrame OSS Library.

The module verifies two connected concerns. The detailed child documentation is authoritative for each test class:

- [Remote Access Policy Tests](remote_access_policy_tests/remote_access_policy_tests.md) verify tenant, organization, and device policy inheritance, overrides, validation failures, and pipeline setup and teardown.
- [Remote Access Session Tests](remote_access_session_tests/remote_access_session_tests.md) verify request creation, device approval, policy-settled requests, session start and end, audit history, pagination, and negative paths.

The test classes are defined in the OpenFrame OSS Library and executed by this repository's `openframe/services/openframe-test` service. Their source files are maintained upstream:

- [`RemoteAccessPolicyTest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/RemoteAccessPolicyTest.java)
- [`RemoteAccessSessionTest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/RemoteAccessSessionTest.java)

## Scope and Execution Model

Both suites extend `BaseTest` and use ordered JUnit 5 tests. State is intentionally shared within each class so later cases can inspect artifacts created by earlier cases. Assumptions turn unavailable environment prerequisites into skipped tests rather than false failures.

The tests are tagged for selective execution:

| Suite | Important tags | Primary prerequisite |
| --- | --- | --- |
| Policy tests | `oss`, `remote-access-policy`, `saas`, `feature`, `remote-access-setup`, `remote-access-teardown` | A tenant and, for device cases, the enrolled Windows device `vm115982` |
| Session tests | `saas`, `needs-device`, `remote-access`, `feature`, `read`, `negative` | The enrolled Windows device `vm115982`, an agent identity accessible over SSH, and a free device |

The session suite does not change policy mode. The policy suite's setup case changes the tenant to `SILENT_ACCESS` for other remote-access tests, stores the prior mode in `PipelineContext`, and restores that mode during teardown.

## Architecture Overview

```mermaid
flowchart LR
    Runner["OpenFrame Test Service"] --> Policy["Remote Access Policy Tests"]
    Runner --> Session["Remote Access Session Tests"]
    Policy --> PolicyApi["Remote Access Policy API"]
    Session --> SessionApi["Remote Access API"]
    Session --> MachineApi["Remote Access Machine API"]
    PolicyApi --> GraphQL["OpenFrame GraphQL API"]
    SessionApi --> GraphQL
    MachineApi --> Agent["Enrolled Device Agent"]
    GraphQL --> Tenant["Tenant, Organization, and Device State"]
    Agent --> Device["Windows Device"]
```

At runtime, the policy suite exercises GraphQL policy queries and mutations. The session suite exercises technician-facing request and session operations through `RemoteAccessApi`, while `RemoteAccessMachineApi` represents the device-side acknowledgement and approval path. `AgentAuthApi` mints the device agent token from credentials read through the SSH verifier.

## Policy Resolution

A remote-access mode is resolved from the most specific available scope. The policy tests assert the effective mode and the scope that supplied it, rather than checking only the stored override.

```mermaid
flowchart TD
    DeviceOverride["Device Override"] --> DeviceDecision{{"Override Present?"}}
    DeviceDecision -->|"Yes"| DeviceMode["Effective Device Mode"]
    DeviceDecision -->|"No"| OrganizationOverride["Organization Override"]
    OrganizationOverride --> OrganizationDecision{{"Override Present?"}}
    OrganizationDecision -->|"Yes"| OrganizationMode["Effective Organization Mode"]
    OrganizationDecision -->|"No"| TenantMode["Tenant Mode"]
    TenantMode --> TenantDecision{{"Tenant Override Present?"}}
    TenantDecision -->|"Yes"| TenantEffective["Effective Tenant Mode"]
    TenantDecision -->|"No"| DefaultMode["Code Default"]
```

The policy suite covers the tenant-to-organization inheritance path, organization override and clearing, device inheritance, device override and clearing, and the `DEFAULTS` fallback scope. It also verifies that device and organization overrides retain author and timestamp metadata.

## Remote Session Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING: APPROVAL_REQUIRED request
    [*] --> APPROVED: SILENT_ACCESS request
    [*] --> DENIED: DENY_ACCESS request
    PENDING --> APPROVED: Device approves
    PENDING --> REVOKED: Technician revokes
    APPROVED --> ACTIVE: Session opens
    ACTIVE --> ENDED: Technician ends
    APPROVED --> EXPIRED: Request expires
    ENDED --> [*]
    REVOKED --> [*]
    DENIED --> [*]
    EXPIRED --> [*]
```

A request stores the resolved mode at creation time. `APPROVAL_REQUIRED` leaves the request `PENDING` until the device answers; `SILENT_ACCESS` settles it as `APPROVED`; and `DENY_ACCESS` settles it as `DENIED`. Only an approved request opens an `ACTIVE` session. Ending that session marks it `ENDED`, records the `ADMIN` end reason and duration, frees the device, and expires the originating request.

## Cross-Suite Invariants

The two suites collectively establish these invariants:

1. Policy resolution is hierarchical: a device override wins over an organization override, which wins over the tenant setting, which falls back to the code default.
2. A policy override is distinct from the effective mode. Clearing an override restores inheritance and removes override metadata.
3. A request uses the machine ID, not a Relay global ID, as its device identifier.
4. A request and its session use plain 26-character Crockford-base32 ULIDs for `requestId` and `sessionId`.
5. A settled request cannot be approved again or revoked; the APIs return the settled object and a domain error code.
6. A session can be ended once. Repeating the operation returns `REMOTE_SESSION_ENDED` without changing the ended record.
7. Device and request history are newest first, expose cursors, and clamp pagination to supported bounds.

## Test Isolation and Cleanup

The suites are designed for shared QA infrastructure rather than an isolated test database. They prefer an online copy of `vm115982`, wait up to 180 seconds for an active session owned by the same account to finish, and skip when another technician owns the device. The policy suite creates a throwaway organization with a run-specific name and archives it after verification.

`@AfterAll` cleanup is defensive. It uses raw API calls where necessary so a partially executed ordered sequence can still clear a device or organization override, revoke a live request, end a session opened by the test, and archive a temporary organization. Cleanup does not overwrite pre-existing device policy state: the suite first assumes that the selected device has no device override.

## Dependencies and Boundaries

The module's direct test implementation comes from `com.openframe.oss:openframe-test-service-core:7.0.11`. The test classes rely on shared APIs, DTOs, generators, wait helpers, and authentication helpers from that artifact. The deployed OpenFrame services and the enrolled agent provide the system under test; this module does not implement remote-access policy or session behavior itself.

For deployment and service configuration, refer to the platform documentation. This module documents the observable contract encoded by the tests and the environment assumptions required to execute them.

## Failure Diagnosis

- A policy inheritance failure usually indicates an unexpected override at device or organization scope, or a tenant mode that was not restored by a previous run.
- `DEVICE_HAS_LIVE_REQUEST` and `DEVICE_HAS_ACTIVE_SESSION` indicate shared-device contention, not necessarily a product defect.
- A missing device, mismatched SSH identity, or unavailable agent causes an assumption-based skip.
- A `REMOTE_ACCESS_REQUEST_SETTLED` or `REMOTE_SESSION_ENDED` response is expected in the idempotency and negative cases.
- GraphQL lookup failures can return HTTP `200` with an error payload. Assertions therefore inspect both the status code and GraphQL error extensions.
