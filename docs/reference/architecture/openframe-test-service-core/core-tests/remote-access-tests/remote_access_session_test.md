# Remote Access Session Test

## Overview

The Remote Access Session Test is an end-to-end SaaS test for the remote-access request and session lifecycle. It runs from the OpenFrame test service against an enrolled Windows device, verifies technician and device-facing behavior, and cleans up resources left by the test.

The test is implemented by `RemoteAccessSessionTest` in the OpenFrame OSS Library test service core. This repository runs that library component through the `openframe-test` service. The source implementation is available in [RemoteAccessSessionTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/RemoteAccessSessionTest.java).

The test validates:

- Device selection and availability handling for the enrolled Windows host `vm115982`.
- Creation, lookup, duplicate creation, approval, denial, revocation, and expiration behavior for remote-access requests.
- Device-agent acknowledgement and approval behavior.
- Creation, lookup, termination, and history behavior for remote sessions.
- Request and session audit connections, ordering, cursors, totals, and pagination bounds.
- Negative cases such as busy devices, settled requests, ended sessions, unknown device identifiers, and Relay global identifiers.
- Cleanup of live requests and sessions after a run, including recovery from partially failed runs.

## Module Context

The test belongs to the `remote-access-tests` area of the OpenFrame test service core. It is tagged as a SaaS, device-dependent, remote-access feature test and uses ordered JUnit 5 execution.

```mermaid
flowchart LR
    Test["Remote Access Session Test"] --> TestService["OpenFrame Test Service"]
    TestService --> Api["Remote Access API Helpers"]
    TestService --> MachineApi["Remote Access Machine API"]
    TestService --> AuthApi["Agent Auth API"]
    Api --> Platform["OpenFrame Remote Access APIs"]
    MachineApi --> Device["Enrolled Windows Device"]
    AuthApi --> Device
```

The test uses the following principal collaborators from the test-service support layer:

| Collaborator | Responsibility in the test |
| --- | --- |
| `DeviceApi` | Lists candidate devices using an operating-system filter. |
| `RemoteAccessApi` | Creates, reads, revokes, ends, and queries remote-access requests and sessions. |
| `RemoteAccessMachineApi` | Represents device-agent acknowledgement and approval operations. |
| `AgentAuthApi` | Mints an agent token from credentials read from the enrolled device. |
| `DeviceGenerator` | Builds the Windows device filter. |
| `FleetWait` | Waits for another session on the shared test device to end. |
| `AgentIdentity` and `SshMachineVerifier` | Read and verify the device identity over SSH before agent operations. |
| `BaseTest` | Supplies the common test-service test foundation. |

## Test Setup And Isolation

The class uses static state because its ordered test methods form one lifecycle scenario:

- `device` is the selected Windows machine.
- `created` is the request created by the run.
- `requestId` identifies that request.
- `sessionId` identifies the session opened from the approved request.
- `sessionEnded` gates tests that require an ended session.
- `revokedRequestId` identifies the additional request created for the revoke case.

A unique `RunId` is incorporated into the request reason. This makes requests attributable to the current run while preserving the test's ability to inspect the persisted reason.

The device is selected before the test suite runs. The selector filters for Windows devices, matches hostname `vm115982`, and prefers an `ONLINE` copy when multiple records exist. If the device is absent, tests are skipped through JUnit assumptions rather than reported as functional failures.

Because the device and account are shared, the first lifecycle test waits up to 180 seconds for an active session owned by another run to disappear. A request or session that belongs to another run is not modified.

## Request And Session Lifecycle

The primary scenario deliberately follows one request through its complete lifecycle. The resolved access mode determines whether the device must approve the request or whether policy settles it immediately.

```mermaid
stateDiagram-v2
    [*] --> DeviceSelected
    DeviceSelected --> RequestCreated
    RequestCreated --> Pending: approval required
    RequestCreated --> Approved: silent access policy
    RequestCreated --> Denied: deny access policy
    Pending --> Approved: device approves
    Pending --> Revoked: technician revokes
    Approved --> Active: session opens
    Active --> Ended: technician ends session
    Ended --> [*]
    Denied --> [*]
    Revoked --> [*]
```

The test does not change the device's remote-access mode. Instead, it asserts the behavior for whichever mode is resolved by the server:

| Resolved mode | Request status at creation | Decision source | Device approval |
| --- | --- | --- | --- |
| `APPROVAL_REQUIRED` | `PENDING` | Not yet resolved | Required through the machine endpoint |
| `SILENT_ACCESS` | `APPROVED` | `POLICY` | Not required |
| `DENY_ACCESS` | `DENIED` | `POLICY` | Not required |

An approved request opens an `ACTIVE` session. Ending that session records the administrative end reason, sets duration data, makes the device available again, and causes the originating request to read as `EXPIRED`.

## Ordered Test Flow

The `@Order` annotations make the methods a single stateful scenario. Assumptions protect later methods when an earlier prerequisite cannot be established.

### 1. Select And Reserve A Device

`pickDevice` selects the target Windows machine. `testCreateRequest` then waits for the account's active session on that machine to be absent. A busy-device response is treated as an environmental contention case and causes the scenario to skip rather than interfere with another technician's work.

### 2. Create A Remote-Access Request

The test creates a desktop request with the run-specific reason and verifies:

- The request identifier is a 26-character Crockford-base32 ULID.
- The request uses the OpenFrame machine identifier, not the machine's global Relay identifier.
- The calling technician is recorded.
- The session kind is desktop.
- The reason is persisted.
- No ticket is associated with the request.
- `recordingEnabled` is explicitly populated.
- The expiration deadline is after creation.
- The resolved mode, initial status, decision source, and resolution timestamp are mutually consistent.

### 3. Read And Recreate The Request

`testReadRequest` verifies that a request lookup preserves its identity, device, technician, mode, reason, and timestamps.

`testCreateAgainReturnsOwnRequest` checks idempotent behavior while the caller's request still occupies the device. A second create returns `created=false`, no user error, and the existing request rather than opening another request.

### 4. Resolve Approval-Dependent Requests

For `APPROVAL_REQUIRED`, the test obtains a device-agent token, acknowledges the request, and approves it through the machine API. It then verifies the 200 response, the `APPROVED` status, the `USER` decision source, and a populated resolution timestamp.

For policy-settled modes, the test instead verifies that a device approval attempt returns HTTP 409 with the already-settled request status. The persisted request remains unchanged and continues to identify `POLICY` as the decision source.

### 5. Verify The Active Session

When the request is approved, `testActiveSession` reads the device's active session and checks that it belongs to the request, device, and technician. It also verifies that request properties are copied into the session:

- Session kind
- Access mode
- Reason
- Recording flag

An active session must have status `ACTIVE`, a start timestamp, and no end timestamp, end reason, or duration. Its recording state is `PROCESSING` when recording is enabled and `NONE` otherwise.

The test also verifies that silent access does not create a session chat identifier, because silent access sends nothing to the device.

### 6. Read And End The Session

`testReadSession` confirms that direct session lookup returns the expected request relationship. `testEndSession` ends the caller's session and verifies:

- No user error is returned.
- The returned session is the expected session.
- The status becomes `ENDED`.
- The end reason is `ADMIN`.
- `endedAt` is not before `startedAt`.
- `durationMs` is populated and non-negative.
- A subsequent session lookup reads `ENDED`.
- The device has no active session.
- The originating request reads `EXPIRED`.

`testEndEndedSession` then confirms idempotent refusal: ending an ended session returns `REMOTE_SESSION_ENDED` and the unchanged ended session.

### 7. Verify Session History And Request Audit

The session history query must contain the session opened by the test. Its row must preserve the request, ended status, administrative end reason, and technician. Every edge must have a cursor, rows must be newest first, and `totalCount` must cover at least the returned edge count.

The test also validates session pagination boundaries:

- A requested page size of `0` is clamped to `1`.
- A requested page size of `500` is clamped to `100`.
- An omitted page size defaults to at most `20` edges.

The request audit query must contain the originating request and preserve its device, current status, mode, policy scope, decision source, reason, technician, and linked session. Request audit rows are newest first and expose the same lower and upper page-size clamping behavior.

### 8. Revoke A Pending Request

When the resolved mode is `APPROVAL_REQUIRED`, the test creates a second request after the primary session has ended and revokes it. It verifies that revocation:

- Returns no user error.
- Produces `REVOKED` status.
- Records `TECHNICIAN` as the decision source.
- Sets `resolvedAt`.
- Is visible through a subsequent request lookup.

When the mode is policy-settled, this branch is skipped because no request remains live for revocation.

### 9. Validate Unknown Device Identifiers

The final negative case submits a fabricated machine identifier and the selected machine's global identifier. Both must return `DEVICE_NOT_FOUND`, `created=false`, and no request object. This protects the contract that request creation accepts the OpenFrame machine identifier rather than a global Relay identifier.

## Error And Conflict Contracts

The test documents several response contracts through assertions:

| Situation | Expected result |
| --- | --- |
| Another technician owns a live request or session | The scenario skips rather than changing that state. |
| Caller creates again while its request occupies the device | Existing request is returned with `created=false` and no error code. |
| Device approves a policy-settled request | HTTP 409 with the settled request status. |
| Technician revokes a settled request | `REMOTE_ACCESS_REQUEST_SETTLED`, `created=false`, and the settled request attached. |
| Technician ends an ended session | `REMOTE_SESSION_ENDED` and the ended session attached. |
| Unknown machine identifier | `DEVICE_NOT_FOUND`, `created=false`, and no request. |
| Machine global identifier supplied where machine ID is required | `DEVICE_NOT_FOUND`, `created=false`, and no request. |

## Authentication And Device Verification

Device-side approval requires an agent token. The helper reads the agent identity over SSH, verifies that the SSH target is enrolled as the selected machine, and only then exchanges the machine ID, client ID, and client secret for agent credentials.

```mermaid
sequenceDiagram
    participant Test as Remote Access Session Test
    participant SSH as SSH Machine Verifier
    participant Agent as Enrolled Device
    participant Auth as Agent Auth API
    participant Machine as Remote Access Machine API

    Test->>SSH: Read agent identity
    SSH->>Agent: Inspect client credentials
    Agent-->>SSH: Machine and client identity
    SSH-->>Test: Verified identity
    Test->>Auth: Exchange client credentials
    Auth-->>Test: Agent token
    Test->>Machine: Acknowledge request
    Machine-->>Test: HTTP 200
    Test->>Machine: Approve request
    Machine-->>Test: Approved status
```

If the SSH identity does not match the selected machine, the test is skipped. This prevents an approval token from one enrolled agent being used against another device.

## Cleanup And Failure Recovery

`cleanup` runs after all tests and is intentionally defensive. It attempts to revoke the separately created pending request, revoke the primary request if it is still live, and end a session opened by the primary request. The helper operations are designed to be safe when the corresponding resource is already settled or absent.

This cleanup strategy protects shared test infrastructure when a test fails between resource creation and its normal lifecycle transition. It also avoids treating already-settled requests or sessions as new failures.

## Time And Identifier Semantics

The test checks two persistence details explicitly:

- Request and session identifiers are expected to be plain 26-character ULIDs, not Relay identifiers.
- Server timestamps are returned at full precision by mutations but are read back at millisecond precision. The `millis` helper truncates expected timestamps to milliseconds before comparing persisted values.

These assertions make the test sensitive to contract changes in identifier generation and timestamp serialization.

## Execution Considerations

The test is marked with:

- `saas`: runs against the SaaS integration environment.
- `needs-device`: requires the enrolled Windows host and SSH access to it.
- `remote-access`: groups it with remote-access coverage.
- `feature`: identifies functional feature cases.
- `read`: identifies lookup and history checks.
- `negative`: identifies conflict and invalid-input checks.

The scenario is not a unit test. It depends on a running OpenFrame environment, a reachable test tenant, an enrolled online device, valid test credentials, and the remote-access APIs exposed by the test service. Shared-device contention can cause an assumption-based skip, especially while another run owns a live request or session.

## Coverage Summary

Remote Access Session Test provides a contract-level check across the following boundaries:

1. Technician-facing request creation and lookup.
2. Device-facing acknowledgement and approval.
3. Policy-resolved access modes.
4. Active-session materialization and field propagation.
5. Technician-driven session termination.
6. Request and session history connections.
7. Cursor and page-size behavior.
8. Error responses for settled, ended, busy, and unknown resources.
9. Cleanup and isolation on a shared enrolled device.

The test focuses on the remote-access lifecycle and its API contracts. It does not change remote-access policy, validate the implementation of the underlying remote desktop transport, or replace lower-level unit tests for request and session persistence.
