# Dialogs

The Dialogs module is an end-to-end feature test suite for conversational dialog management in OpenFrame. It validates the dialog lifecycle through the GraphQL-facing test APIs: creation, renaming, listing, statistics, archiving, mode changes, unread-message handling, status transitions, and cleanup.

The module is implemented by `DialogsTest` in the upstream `openframe-test-service-core` artifact. In this repository, the test service runs the suite as part of the `openframe-test` service. The test is tagged `saas` and uses feature-oriented tags so it can be selected with the broader OpenFrame SaaS test suite.

[View the Dialogs test source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/DialogsTest.java)

## Purpose and Scope

DialogsTest verifies two related scenarios:

1. **Administrative dialog management**: an administrator opens a dialog, renames it, finds it through filtered and searched list queries, reads tenant statistics, and archives and restores it.
2. **Technician handoff of a client dialog**: when a configured enrolled machine is available, a client or Fae dialog is switched to `DIRECT` mode, receives a client message while a ticket is assigned to technicians, tracks the technician-side unread count, marks the messages read, and progresses through `ON_HOLD` and `RESOLVED` statuses.

The second scenario is device-dependent and does not involve an AI provider. It requires a target machine configuration and an enrolled device that can be verified through an agent session.

## Architecture Overview

The test coordinates API clients, fixtures, authentication sessions, and domain DTOs. `DialogFixture` creates and cleans up test dialogs, while the API classes perform the operations under test. `AgentSession` temporarily changes the bearer context from administrator to agent so the suite can verify role-specific unread behavior.

```mermaid
flowchart LR
    Test["DialogsTest"] --> Fixture["DialogFixture"]
    Test --> DialogApi["DialogApi"]
    Test --> MessageApi["MessageApi"]
    Test --> TicketApi["TicketApi"]
    Test --> DeviceApi["DeviceApi"]
    Test --> AgentSession["AgentSession"]
    DialogApi --> DialogService["Dialog management API"]
    MessageApi --> MessageService["Message API"]
    TicketApi --> TicketService["Ticket API"]
    DeviceApi --> DeviceService["Device API"]
    AgentSession --> DeviceService
```

### Collaborating Components

| Component | Responsibility in the module |
| --- | --- |
| `DialogsTest` | Orders the scenarios, asserts behavior, manages shared state, and restores the administrator context. |
| `DialogFixture` | Opens administrator and client dialogs and performs final dialog cleanup. |
| `DialogApi` | Renames, lists, reads, archives, restores, changes modes, changes statuses, reads statistics, resolves ticket IDs, and marks messages read. |
| `MessageApi` | Sends a client-chat message into the technician-held dialog. |
| `TicketApi` | Moves the dialog ticket to the `TECH_REQUIRED` system status. |
| `DeviceApi` | Finds the configured target machine by operating system and hostname. |
| `AgentSession` | Establishes and releases the agent bearer used for device-backed client-dialog operations. |
| `SshMachineVerifier` | Verifies that the agent session belongs to the expected enrolled machine. |
| `RelayIds` | Converts relay-style IDs into raw IDs for stable assertions. |
| `RunId` | Provides a per-run identifier used in dialog titles, searches, and message content. |
| `MachineConfig` | Supplies the optional target machine configuration and determines whether device-dependent tests can run. |

## Test State and Authentication Context

The suite uses ordered JUnit 5 tests. Static fields carry the dialog, machine, agent session, ticket ID, and scenario flags between test cases. This makes the ordered sequence intentional: later cases assume that earlier cases successfully created or configured the required state.

```mermaid
stateDiagram-v2
    [*] --> AdminDialog
    AdminDialog --> RenamedActive: rename and list
    RenamedActive --> Archived: archive
    Archived --> RenamedActive: unarchive
    RenamedActive --> ClientDialog: open client dialog
    ClientDialog --> DirectMode: switch to DIRECT
    DirectMode --> TechnicianRequired: ticket becomes TECH_REQUIRED
    TechnicianRequired --> UnreadForTechnician: client sends message
    UnreadForTechnician --> ReadForTechnician: mark messages read
    ReadForTechnician --> OnHold: update status
    OnHold --> Resolved: update status
    Resolved --> [*]: cleanup
```

Most calls run as the administrator. The device-backed flow temporarily opens an `AgentSession`, sends or reads from the client side, and then calls `releaseAgent()` so the following operation runs with the administrator bearer again. `@AfterEach` repeats that restoration defensively if a test fails while the agent session is active.

## Administrative Dialog Management

### Rename and Find a Dialog

`testRenameAndList` opens an administrator dialog and assigns it a title containing the unique run identifier. It then verifies that:

- Renaming preserves the dialog ID.
- The assigned title is persisted.
- A newly created dialog has `ACTIVE` status.
- Listing with `statuses=[ACTIVE]` and `scope=MY` returns page information.
- Every returned node satisfies the requested `ACTIVE` status filter.
- Searching with the run identifier finds the dialog through its title.

The test uses a page size of 50 and passes no cursor, so it validates the first page and the list contract without depending on a particular pagination cursor.

### Read Dialog Statistics

`testStatistics` calls `DialogApi.dialogStatistics()` and checks the aggregate contract:

- The tenant has at least one dialog.
- Status counts are present.
- Each status belongs to the supported set: `ACTIVE`, `ACTION_REQUIRED`, `ON_HOLD`, `RESOLVED`, or `ARCHIVED`.
- No status count is negative.
- The sum of status counts does not exceed the reported total.
- Average resolution time is returned in formatted form.

The test deliberately checks relationships between aggregate values instead of expecting fixed tenant-wide numbers.

### Archive and Restore

`testArchiveAndUnarchive` archives the dialog created by the first test and verifies that it appears in an `ARCHIVED` list but not in an `ACTIVE` list. It then restores the same dialog and verifies that:

- The ID remains stable.
- The restored status is `ACTIVE`.
- The dialog is again returned by the active-dialog query.

This validates both the state mutation and the visibility rules used by status-filtered list queries.

## Device-Backed Technician Handoff

The device-backed tests use assumptions rather than hard failures when the environment is not prepared. They skip when `MachineConfig.isConfigured()` is false or when the configured hostname is not listed by `DeviceApi.searchDevice(...)`. This keeps infrastructure-dependent coverage explicit without making an unavailable target machine look like a product regression.

### Prepare the Client Dialog

`testSwitchToDirectMode` performs the following setup:

1. Locate the configured machine using its operating system and hostname.
2. Open an agent session and verify that the agent identity matches the listed machine.
3. Open a client dialog with `DialogFixture.openClient()`.
4. Release the agent session so subsequent administrative assertions use the administrator context.
5. Resolve the client dialog's associated ticket ID.

The test then switches the dialog to `DialogMode.DIRECT` and verifies that the operation preserves the ID, identifies the dialog as `AgentType.CLIENT`, sets the current mode to `DIRECT`, and leaves the dialog `ACTIVE`. Repeating the same mode update must be idempotent. A subsequent read must return `DIRECT` and an initial technician unread count of zero.

### Verify Role-Specific Unread Messages

`testClientMessageIsUnreadForTechnicians` first moves the dialog ticket to `TECH_REQUIRED`. It opens an agent session, sends a `CLIENT_CHAT` message, reads the dialog from the client side, and releases the agent session. The assertions distinguish the sender's view from the technician view:

- The client-side unread count remains zero because a sender's own message is read on that side.
- The administrator or technician-side unread count becomes one.
- The dialog remains in `DIRECT` mode.

The test sets `unreadMinted` only after the technician-side unread behavior has been observed. The next test uses that flag as a prerequisite.

### Mark Messages Read

`testMarkMessagesRead` calls `DialogApi.markDialogMessagesRead(...)` as the technician and verifies that:

- The response carries the expected dialog ID.
- The response unread count is zero.
- A fresh dialog read also reports zero.
- Repeating the operation is harmless and remains zero.

This checks both persistence and idempotency of the read marker.

### Update Status and Resolution Metadata

`testUpdateStatus` changes the direct client dialog to `ON_HOLD`, then to `RESOLVED`. It verifies that:

- The ID is preserved.
- `ON_HOLD` is returned by the status endpoint.
- The mode remains `DIRECT` when status changes.
- An open dialog has no `resolvedAt` value.
- Resolving the dialog sets `resolvedAt`.
- A subsequent read returns `RESOLVED`.

The test therefore treats status and mode as independent dialog properties while expecting resolution metadata to be derived from the resolved state.

## End-to-End Process Flow

```mermaid
sequenceDiagram
    participant Test as DialogsTest
    participant Fixture as DialogFixture
    participant Dialog as DialogApi
    participant Ticket as TicketApi
    participant Message as MessageApi
    participant Agent as AgentSession

    Test->>Fixture: Open administrator dialog
    Fixture-->>Test: DialogFixture
    Test->>Dialog: Rename dialog
    Dialog-->>Test: ACTIVE dialog response
    Test->>Dialog: List and search dialogs
    Dialog-->>Test: Matching connections
    Test->>Dialog: Read statistics
    Dialog-->>Test: Status counts and resolution average
    Test->>Dialog: Archive then unarchive
    Dialog-->>Test: ARCHIVED then ACTIVE
    Test->>Fixture: Open client dialog
    Fixture-->>Test: Client dialog
    Test->>Agent: Open verified agent session
    Agent-->>Test: Enrolled machine identity
    Test->>Agent: Release agent bearer
    Test->>Dialog: Set mode to DIRECT
    Dialog-->>Test: Direct client dialog
    Test->>Ticket: Set ticket to TECH_REQUIRED
    Ticket-->>Test: Technician-held ticket
    Test->>Agent: Open agent session
    Test->>Message: Send CLIENT_CHAT message
    Message-->>Test: Message accepted
    Test->>Agent: Release agent bearer
    Test->>Dialog: Read as client and technician
    Dialog-->>Test: Role-specific unread counts
    Test->>Dialog: Mark messages read
    Dialog-->>Test: Unread count zero
    Test->>Dialog: Set ON_HOLD then RESOLVED
    Dialog-->>Test: Resolved dialog with resolvedAt
```

## Test Ordering and Preconditions

| Order | Test | Required prior state | Environment dependency |
| ---: | --- | --- | --- |
| 1 | Rename a dialog and find it in the list | None | None beyond working dialog APIs |
| 2 | Read the dialog statistics | Order 1 created a dialog | None |
| 3 | Archive and unarchive a dialog | Order 1 stored `dialog` | None |
| 4 | Hand a Fae dialog to the technician by switching it to DIRECT mode | Configured and enrolled target machine | `TARGET_*` machine configuration and agent verification |
| 5 | A client message in a technician-held dialog is unread for technicians only | Order 4 set `directMode` | Same target machine and agent access |
| 6 | Mark the dialog's messages read as a technician | Order 5 set `unreadMinted` | Same target machine and agent access |
| 7 | Put the Fae dialog on hold and resolve it through the status endpoint | Order 4 set `directMode` | Same client-dialog setup |

The device-dependent tests use JUnit assumptions. If setup is unavailable, the relevant test is skipped, and dependent tests use `requireDirectMode()` or an unread flag to skip with an explanatory message.

## Cleanup and Failure Safety

`@AfterEach restoreAdmin()` calls `releaseAgent()` after every test. This prevents an agent bearer left by a failed test from affecting the next ordered case.

`@AfterAll cleanup()` invokes fixture cleanup for the administrator dialog and the client dialog. The client fixture cleanup is responsible for resolving and archiving the associated ticket and archiving the dialog. Cleanup is conditional, so partially completed setup does not cause a null-reference failure.

The unique `RunId` also limits collisions between parallel or repeated test executions by making dialog titles, search terms, and message content run-specific.

## Supported Dialog State Model

The test establishes the following behaviorally significant states and transitions:

| State or property | Verified behavior |
| --- | --- |
| `ACTIVE` | Newly created and unarchived dialogs are active and returned by active filters. |
| `ARCHIVED` | Archived dialogs appear in archived filters and disappear from active filters. |
| `DIRECT` mode | A client dialog can be handed to technicians without changing its ID or active status. |
| `ON_HOLD` | Status changes do not alter the current mode and do not set `resolvedAt`. |
| `RESOLVED` | Resolution sets `resolvedAt` and is visible through a subsequent read. |
| Unread count | A client message increments the technician-side count but not the sender's own count; marking read resets it idempotently. |
| Statistics | Status counts use the supported status vocabulary and expose formatted average resolution time. |

## Maintenance Guidance

When extending this module:

- Preserve the ordered setup or replace shared static state with explicit fixtures and dependencies.
- Keep administrator and agent bearer transitions explicit; call `releaseAgent()` before administrator-only assertions.
- Prefer invariant assertions, such as stable IDs and valid status relationships, over fixed tenant-wide totals.
- Gate new device-backed behavior with assumptions when it genuinely requires an enrolled target machine.
- Clean up every created dialog and ticket, including partially initialized client-dialog flows.
- Add new status or mode expectations to the state table and the relevant transition test so the behavioral contract remains discoverable.
