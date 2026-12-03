# Remote Access Session Tests

## Purpose

The Remote Access Session Tests module verifies the request and session lifecycle against an enrolled Windows device. It is implemented by `RemoteAccessSessionTest` from `com.openframe.oss:openframe-test-service-core:7.0.11` and executed by the tenant's `openframe-test` service.

Source: [RemoteAccessSessionTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/RemoteAccessSessionTest.java)

## Collaborators And Boundary

- `DeviceApi` selects the Windows device `vm115982`, preferring an `ONLINE` record.
- `RemoteAccessApi` creates, reads, revokes, lists, and ends technician-side requests and sessions.
- `RemoteAccessMachineApi` acknowledges and approves requests through the device endpoint.
- `AgentAuthApi`, `AgentIdentity`, and `SshMachineVerifier` obtain an agent token tied to the selected machine.
- `FleetWait` waits up to 180 seconds for a session held by the same account to end.
- Remote-access DTOs represent requests, sessions, audit rows, connections, and status responses.

```mermaid
flowchart LR
    Test["RemoteAccessSessionTest"] --> Technician["Technician RemoteAccessApi"]
    Test --> Machine["Device RemoteAccessMachineApi"]
    Test --> Auth["AgentAuthApi"]
    Technician --> Service["Remote Access Service"]
    Machine --> Service
    Auth --> Agent["Enrolled Device Agent"]
    Service --> RequestStore["Request And Audit State"]
    Service --> SessionStore["Session And History State"]
```

## Lifecycle Contract

```mermaid
stateDiagram-v2
    [*] --> Pending: APPROVAL_REQUIRED
    [*] --> Approved: SILENT_ACCESS
    [*] --> Denied: DENY_ACCESS
    Pending --> Approved: Device approves
    Pending --> Revoked: Technician revokes
    Approved --> Active: Session opens
    Active --> Ended: Technician ends
    Ended --> [*]
    Revoked --> [*]
    Denied --> [*]
```

At creation, `APPROVAL_REQUIRED` produces `PENDING`, `SILENT_ACCESS` produces `APPROVED`, and `DENY_ACCESS` produces `DENIED`. Policy-settled requests record decision source `POLICY`; device approval records `USER`; technician revocation records `TECHNICIAN`.

## Ordered Scenarios

1. Select the device and create a request with a run-specific reason.
2. Verify request identifiers, device and technician ownership, desktop session kind, timestamps, recording state, mode, and initial status.
3. Read the request back by ID and verify persistence.
4. Create again while the request occupies the device and verify the caller's existing request is returned with `created=false`.
5. For `APPROVAL_REQUIRED`, acknowledge and approve through the machine endpoint.
6. For policy-settled modes, verify device approval returns HTTP `409` and leaves state unchanged.
7. Verify settled requests cannot be revoked and return `REMOTE_ACCESS_REQUEST_SETTLED`.
8. Read the active session opened by an approved request and verify copied fields.
9. Read the session by ID, end it, and verify `ENDED`, `ADMIN`, duration, and request expiration.
10. Verify a second end returns `REMOTE_SESSION_ENDED` with the unchanged session.
11. Verify session history and request audit connections, including cursors, newest-first ordering, totals, and bounded pagination.
12. In approval-required mode, create and revoke a second pending request.
13. Verify unknown machine IDs and Relay global IDs return `DEVICE_NOT_FOUND` without creating a request.

Cases are ordered with JUnit `OrderAnnotation`; assumptions skip dependent cases when a prerequisite did not produce state.

## Data Invariants

Request and session IDs must be 26-character Crockford-base32 ULIDs. A request uses the OpenFrame machine ID, not the machine's global ID. An active session copies the request's device, technician, session kind, mode, reason, and recording setting. While active, `endedAt`, `endReason`, and `durationMs` are null. Ending a session sets those values, frees the device, and changes the originating request to `EXPIRED`.

For history connections, edges have cursors, nodes are newest first, `totalCount` is at least the returned edge count, `first=0` is clamped to one, `first=500` is capped at 100, and an omitted page size defaults to at most 20.

## Device Approval Flow

```mermaid
sequenceDiagram
    participant Test as Session Test
    participant API as Technician API
    participant Machine as Machine API
    participant Store as Remote Access Store
    Test->>API: Create request for machine
    API->>Store: Resolve policy and persist request
    Store-->>API: Request status
    API-->>Test: Request payload
    Test->>Machine: Acknowledge request with agent token
    Test->>Machine: Approve request
    Machine->>Store: Record device decision
    Store-->>Machine: APPROVED status
    Test->>API: Read active session
    API-->>Test: ACTIVE session
    Test->>API: End session
    API->>Store: End session and expire request
```

The token is accepted only when the SSH-read machine identity matches the selected device. This prevents a different agent from approving the request.

## Contention And Cleanup

The suite shares a QA device and account. It waits for the account's active session, skips when another technician owns the device, and does not interfere with another run's live request. The `@AfterAll` hook attempts to revoke the extra request, revoke the primary request, and end any session opened by the primary request. These operations are tolerant of already-settled state so cleanup works after both successful and partial runs.

## Error Semantics

The tests distinguish successful payloads from business refusals. A settled request returns `REMOTE_ACCESS_REQUEST_SETTLED`; an ended session returns `REMOTE_SESSION_ENDED`; an unknown or wrong-namespace device returns `DEVICE_NOT_FOUND`. Device approval of a policy-settled request returns HTTP `409` with the settled status. These responses are expected contract behavior, not transport failures.
