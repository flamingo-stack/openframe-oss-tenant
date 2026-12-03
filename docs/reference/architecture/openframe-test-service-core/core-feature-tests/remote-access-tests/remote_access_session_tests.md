# Remote Access Session Tests

## Overview

The Remote Access Session Tests module is the end-to-end test class `RemoteAccessSessionTest` from the OpenFrame test service. It verifies the remote-access request and session lifecycle against a real enrolled device, including request creation, policy- or device-based approval, session creation, session termination, audit history, pagination, and invalid-input behavior.

The test is supplied by the `com.openframe.oss:openframe-test-service-core` artifact at version `7.0.11` and runs in this repository through the OpenFrame test service. The implementation is maintained in the [RemoteAccessSessionTest source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/RemoteAccessSessionTest.java).

The test is deliberately stateful. Ordered test methods share the device, request, session, and cleanup state so that each assertion follows the lifecycle created by the preceding method.

## Module Role

Remote Access Session Tests validates the boundary between the technician-facing remote-access API and the device-facing machine API. It checks both the request record and the session record, ensuring that identifiers, ownership, policy decisions, timestamps, status transitions, and audit projections remain consistent.

The class is marked with the following JUnit tags:

- `saas` identifies the SaaS integration-test environment.
- `needs-device` indicates that a real enrolled machine is required.
- `remote-access` groups the remote-access scenarios.
- `feature`, `read`, and `negative` classify individual behaviors.

The target machine is the Windows device with hostname `vm115982`. When multiple records exist for that hostname, the test prefers the record whose status is `ONLINE` over copies in `PENDING_DELETION`.

## Architecture Overview

```mermaid
flowchart LR
    Test["RemoteAccessSessionTest"] --> TechnicianApi["Technician RemoteAccessApi"]
    Test --> MachineApi["Device RemoteAccessMachineApi"]
    Test --> AuthApi["AgentAuthApi"]
    TechnicianApi --> Service["OpenFrame Remote Access Service"]
    MachineApi --> Service
    AuthApi --> Agent["Enrolled Windows Agent"]
    Agent --> Device["vm115982"]
    Service --> RequestStore["Request State And Audit"]
    Service --> SessionStore["Session State And History"]
```

`RemoteAccessApi` represents technician or tenant operations such as creating, reading, revoking, listing, and ending remote-access records. `RemoteAccessMachineApi` represents the device endpoint used to acknowledge and approve a pending request. `AgentAuthApi` obtains an agent-scoped token from credentials read from the enrolled device over SSH.

## Dependencies And Collaborators

| Collaborator | Responsibility in this module |
| --- | --- |
| `BaseTest` | Provides the common integration-test foundation inherited by the test class. |
| `DeviceApi` | Lists candidate machines using the Windows operating-system filter. |
| `RemoteAccessApi` | Creates and reads requests, reads active sessions, ends sessions, revokes requests, and retrieves request and session connections. |
| `RemoteAccessMachineApi` | Acknowledges and approves requests through the device-facing endpoint. |
| `AgentAuthApi` | Exchanges the device's client credentials for an agent token. |
| `DeviceGenerator` | Produces the operating-system filter used to locate Windows devices. |
| `FleetWait` | Waits for another session owned by the same account to end before starting. |
| `AgentIdentity` | Reads the enrolled machine identity and client credentials. |
| `SshMachineVerifier` | Supplies the SSH-backed source used by `AgentIdentity`. |
| Remote-access DTOs | Model requests, sessions, audit rows, connection edges, payloads, and status responses. |
| AssertJ and JUnit 5 | Provide assertions, assumptions, ordering, display names, and tags. |

The test consumes the remote-access API and DTO contracts from the OpenFrame test service rather than implementing domain behavior itself.

## Shared State And Preconditions

The class uses JUnit 5's `@TestMethodOrder(OrderAnnotation.class)` and stores lifecycle state in static fields:

- `device` is the selected `Machine` record.
- `created` is the request created by the first test.
- `requestId` identifies that request.
- `sessionId` identifies the active session opened by the request.
- `sessionEnded` records whether the session-ending test completed.
- `revokedRequestId` identifies the additional request used by the pending-revocation scenario.

The generated reason is unique per run: `E2E remote access ` followed by a generated run identifier. Request and session identifiers must match a 26-character Crockford-base32 ULID pattern. This guards against accidentally receiving a Relay identifier or another identifier type.

Before creating a request, the test waits up to 180 seconds for an active session owned by the current account to disappear. If another run still owns the device, the scenario is skipped rather than interfering with that run.

## Request And Session Lifecycle

```mermaid
stateDiagram-v2
    [*] --> DeviceSelected
    DeviceSelected --> RequestCreated
    RequestCreated --> Pending: Approval required
    RequestCreated --> Approved: Silent access or policy approval
    RequestCreated --> Denied: Deny access policy
    Pending --> Approved: Device approves
    Pending --> Revoked: Technician revokes
    Approved --> Active: Session is opened
    Active --> Ended: Technician ends session
    Ended --> [*]
    Denied --> [*]
    Revoked --> [*]
```

At creation, the resolved mode determines the initial request status:

| Resolved mode | Initial status | Decision source | Session outcome |
| --- | --- | --- | --- |
| `APPROVAL_REQUIRED` | `PENDING` | Not yet resolved | The device must approve the request. |
| `SILENT_ACCESS` | `APPROVED` | `POLICY` | An active session can be opened without a device approval dialog. |
| `DENY_ACCESS` | `DENIED` | `POLICY` | No session is opened. |

For policy-settled requests, the test confirms that the server records `resolvedAt` at creation. For approval-required requests, `resolvedAt` remains unset until the device decides.

## Ordered Test Scenarios

### Device Selection

`pickDevice` runs before all tests and obtains Windows devices using `DeviceGenerator.osDevicesFilter(WINDOWS)`. It selects hostname `vm115982`, preferring `ONLINE`. If the device is unavailable, device-dependent tests are skipped through `requireDevice`.

### Request Creation

`testCreateRequest` verifies that an idle device accepts a request and that the response contains no user-error codes. It checks the following request fields:

- A 26-character ULID request identifier.
- The OpenFrame machine identifier rather than the machine's global identifier.
- A nonblank technician identifier.
- Session kind `DESKTOP`.
- The unique test reason.
- No ticket association.
- A non-null `recordingEnabled` value.
- An expiration after creation.
- A nonblank resolved mode.
- The mode-specific initial status and decision source.

If the account already has a live request, the test uses an assumption to avoid claiming another run's request.

### Request Readback

`testReadRequest` reads the request by identifier and verifies that the device, technician, mode, reason, and timestamps survive the round trip. An approval-required request may still be in either `PENDING` or `DELIVERED`; a policy-settled request must remain in its creation status.

The test compares API timestamps at millisecond precision because the mutation response can contain more precision than the persisted and read-back representation.

### Duplicate Request Behavior

`testCreateAgainReturnsOwnRequest` checks idempotent behavior for a second create operation while the original request still occupies the device. The API must:

1. Return no refusal code.
2. Set `created` to `false`.
3. Return the caller's existing live request.
4. Preserve the existing request identifier and status.

The test does not attempt this behavior after the original request has stopped occupying the device.

### Device Approval And Policy Settlement

The class covers both branches of request settlement:

- In `testDeviceApprovesPendingRequest`, an `APPROVAL_REQUIRED` request is acknowledged and approved using an agent token. Both calls must return HTTP 200, the response must name the request, and the request must become `APPROVED` with decision source `USER`.
- In `testDeviceApproveOnPolicySettledRequest`, a policy-settled request rejects a device approval with HTTP 409. The response contains the already-settled status, and the request remains unchanged with decision source `POLICY`.

The agent token is only accepted when the identity read over SSH belongs to the selected machine. This prevents the test from approving a request with credentials from a different enrolled device.

### Revoke Behavior

`testRevokeSettledRequest` verifies that a settled request cannot be revoked. The API returns `REMOTE_ACCESS_REQUEST_SETTLED`, sets `created` to `false`, attaches the settled request, and leaves state unchanged.

`testRevokePendingRequest` covers the positive revocation path when the resolved mode is `APPROVAL_REQUIRED`. It creates a second request after the primary session has been released, revokes it, and verifies status `REVOKED`, decision source `TECHNICIAN`, and a populated `resolvedAt`.

### Active Session Creation And Readback

When the request is `APPROVED`, `testActiveSession` reads the device's active session and checks that:

- The session identifier is a 26-character ULID.
- The session belongs to the created request and selected device.
- The technician, session kind, mode, reason, and recording setting are copied from the request.
- The session status is `ACTIVE`.
- `startedAt` is set.
- `endedAt`, `endReason`, and `durationMs` are unset.
- Recording state is `PROCESSING` when recording is enabled and `NONE` otherwise.
- No chat dialog identifier is exposed for `SILENT_ACCESS`.

`testReadSession` then reads the same session by identifier and re-applies the active-session invariants.

### Session Termination

`testEndSession` ends the caller's session and verifies the terminal transition:

- The response has no user-error codes.
- The returned session is the expected session.
- Status becomes `ENDED`.
- A technician-initiated end has reason `ADMIN`.
- `endedAt` is not before `startedAt`.
- `durationMs` is populated and non-negative.
- A subsequent session read reports `ENDED`.
- The device has no active session.
- The associated request becomes `EXPIRED`.

`testEndEndedSession` verifies idempotent refusal for a second end operation. The API returns `REMOTE_SESSION_ENDED` and includes the unchanged ended session.

### Session History

`testSessionHistory` retrieves the device's session connection from the request creation timestamp. It verifies that the ended session appears in history with its request, status, end reason, and technician. It also checks that:

- Every edge has a cursor.
- Nodes are ordered newest first by `startedAt`.
- `totalCount` is at least the number of returned edges.
- `first=0` is clamped to one row.
- `first=500` is capped at 100 rows.
- An omitted page size defaults to no more than 20 rows.

### Request Audit History

`testRequestAudit` retrieves the device's request audit connection and verifies that the created request is represented with its current status. The audit row must preserve the device, mode, policy scope, decision source, reason, technician, and linked session.

The test also verifies newest-first ordering and the same lower and upper pagination clamps used for session history.

### Unknown Device Inputs

`testCreateRequestForUnknownDevice` sends create requests using:

- A generated machine identifier that does not exist.
- The selected machine's global identifier instead of its OpenFrame machine identifier.

Both inputs must return `DEVICE_NOT_FOUND`, no request, and `created=false`. This protects the API contract that remote-access creation accepts a machine identifier, not a Relay global identifier.

## Request And Session Data Flow

```mermaid
sequenceDiagram
    participant Test as RemoteAccessSessionTest
    participant Api as Technician API
    participant Machine as Device API
    participant Agent as Enrolled Agent
    participant Store as Remote Access Store

    Test->>Api: Create request for machine
    Api->>Store: Persist request and resolve policy
    Store-->>Api: Request status and mode
    Api-->>Test: Request payload
    Test->>Machine: Acknowledge and approve when required
    Machine->>Agent: Device-side approval
    Agent->>Store: Submit device decision
    Store-->>Machine: Approved status
    Machine-->>Test: Status response
    Test->>Api: Read active session
    Api->>Store: Load session for machine
    Store-->>Api: Active session
    Api-->>Test: Session record
    Test->>Api: End session
    Api->>Store: Mark session ended and expire request
    Store-->>Api: Ended session
    Api-->>Test: Session payload
```

## Cleanup And Failure Recovery

`cleanup` runs after the ordered suite and is designed to undo state left by a failed test:

1. It attempts to revoke the extra request created by the pending-revocation scenario.
2. It attempts to revoke the primary request.
3. It attempts to end any session opened by the primary request on the selected device.

The cleanup helpers are deliberately tolerant of already-settled requests and sessions. This allows cleanup to run after a successful lifecycle as well as after a partial failure without turning an existing terminal state into a new test failure.

## Operational Requirements

To run the module successfully, the environment must provide:

- A tenant containing the enrolled Windows machine `vm115982`.
- A reachable device agent for the machine endpoint scenarios.
- SSH access sufficient for `SshMachineVerifier` to read the agent identity and credentials.
- Valid agent authentication backed by the selected machine's client credentials.
- Remote-access API availability for request, session, and connection operations.
- Permission for the test account to create and end remote-access sessions.

Because the class uses a shared QA device and account, concurrent executions can cause assumptions to skip scenarios while another run owns the device. The 180-second wait reduces, but does not eliminate, this contention.

## Invariants Verified

The module provides coverage for the following cross-resource invariants:

- A request is tied to one OpenFrame machine identifier and one technician.
- A request's resolved mode controls its initial state and decision source.
- Device approval is valid only for a live approval-required request.
- An approved request opens a session for the same device, technician, mode, reason, and recording setting.
- Ending a session records an administrative end and expires its request.
- Terminal operations are rejected with stable domain error codes while returning the settled resource.
- Session and request history retain the same identifiers and relationships exposed by the live APIs.
- Connection results provide cursor-based edges, newest-first ordering, total counts, and bounded page sizes.
- Invalid or wrong-namespace device identifiers do not create remote-access requests.

## Source And Ownership

The executable test belongs to the OpenFrame OSS Library repository and is consumed by OpenFrame OSS Tenant through `com.openframe.oss:openframe-test-service-core:7.0.11`. Runtime execution is associated with the tenant's OpenFrame test service. The source link above is pinned to the revision represented by the supplied component code.
