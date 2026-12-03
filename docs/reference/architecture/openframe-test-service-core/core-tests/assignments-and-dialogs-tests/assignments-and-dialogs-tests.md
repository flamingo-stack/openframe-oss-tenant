# Assignments And Dialogs Tests

## Purpose

The Assignments And Dialogs Tests module is an end-to-end test slice of the OpenFrame test service. It validates two related SaaS capabilities exposed through the test service APIs:

- Item assignments between a knowledge-base article and tickets, articles, devices, and organizations.
- Dialog management for administrator-owned dialogs and Fae client dialogs, including lifecycle status, mode, search, statistics, unread-message tracking, and technician handoff.

The tests are implemented in the upstream `com.openframe.oss:openframe-test-service-core` artifact at version `7.0.11`. This repository runs that test service through `openframe/services/openframe-test`.

## Module Boundaries

The module contains two ordered JUnit 5 test classes:

| Test class | Scope | Main API surfaces |
| --- | --- | --- |
| `AssignmentsTest` | Knowledge-base item assignment lifecycle | `AssignmentApi`, `KnowledgeBaseApi`, `TicketApi`, `DeviceApi` |
| `DialogsTest` | Dialog search, lifecycle, mode, unread state, and status | `DialogApi`, `MessageApi`, `TicketApi`, `DeviceApi` |

The test classes share the test service's common `BaseTest` setup and DTO/helper model. They do not share mutable fixtures with one another. Each class creates its own data and performs cleanup in lifecycle hooks.

## Architecture Overview

```mermaid
flowchart LR
    Runner["JUnit 5 Test Runner"] --> Assignments["AssignmentsTest"]
    Runner --> Dialogs["DialogsTest"]
    Assignments --> AssignmentApi["Assignment API"]
    Assignments --> KnowledgeBaseApi["Knowledge Base API"]
    Assignments --> TicketApi["Ticket API"]
    Assignments --> DeviceApi["Device API"]
    Dialogs --> DialogApi["Dialog API"]
    Dialogs --> MessageApi["Message API"]
    Dialogs --> DialogTicketApi["Ticket API"]
    Dialogs --> DialogDeviceApi["Device API"]
    AssignmentApi --> TestService["OpenFrame Test Service"]
    KnowledgeBaseApi --> TestService
    TicketApi --> TestService
    DeviceApi --> TestService
    DialogApi --> TestService
    MessageApi --> TestService
    TestService --> Tenant["OpenFrame Tenant APIs and Data Stores"]
```

The test classes are not application services. They are black-box clients of the test service and verify externally observable API behavior through typed request and response objects.

## Test Execution Model

Both classes use JUnit 5 method ordering to create a predictable scenario:

1. A fixture or prerequisite is created.
2. The feature is exercised through the test API facade.
3. Assertions verify returned identifiers, types, state, counts, and related entity data.
4. Later tests use assumptions when an earlier prerequisite was skipped or failed.
5. Cleanup removes test-created relationships and resources after the class completes.

A run-specific identifier is included in created names. This reduces collisions with other end-to-end runs and permits title-based searches to be scoped to the current execution.

## Assignments Test

`AssignmentsTest` validates the assignment model using a newly created knowledge-base article as the source item. It creates three articles, one ticket, and optionally locates a configured QA Windows device. The source test is available in the [AssignmentsTest source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/AssignmentsTest.java).

### Fixture Creation

The `@BeforeAll` method creates:

- A knowledge-base folder.
- The source article and two target articles.
- A ticket whose title is unique to the test run.
- Resolved and archived ticket status identifiers for cleanup.
- The QA Windows device, when it is present in the device search results.

The ticket identifier is normalized with `RelayIds`. This is important because assignment mutations expect the API service's `Ticket` global identifier while the ticket fixture may expose either a raw or already-global identifier.

### Covered Behaviors

The ordered cases verify the following contract:

1. A new article has no assignment counts and no ticket assignments.
2. A ticket can be assigned to an article.
3. Two knowledge-base articles can be assigned to an article, with distinct assignment identifiers.
4. A Windows device can be assigned when the QA device is available.
5. Assignments can be listed independently by target type.
6. Assignment search, ascending and descending sort, page size, cursors, and page metadata work together.
7. Per-target-type counts agree with the filtered list counts.
8. A ticket can be unassigned.
9. Repeating an unassign operation is harmless and leaves counts unchanged.
10. All assignments of one target type can be removed without deleting the target articles.
11. The device assignment can be removed and the final counts become empty when no assignments remain.

### Assignment Data Flow

```mermaid
sequenceDiagram
    participant Test as "AssignmentsTest"
    participant API as "Assignment API"
    participant KB as "Knowledge Base API"
    participant Ticket as "Ticket API"
    participant Device as "Device API"

    Test->>KB: Create folder and articles
    Test->>Ticket: Create assignment target ticket
    Test->>Device: Find optional QA Windows device
    Test->>API: Read counts and typed assignment list
    Test->>API: Assign ticket, articles, and optional device
    API-->>Test: ItemAssignment DTOs and target data
    Test->>API: Search, sort, page, and count assignments
    API-->>Test: Connection page and per-type counts
    Test->>API: Unassign one target or all targets of a type
    API-->>Test: Updated assignment state
    Test->>KB: Archive fixture folder and child articles
    Test->>Ticket: Resolve and archive fixture ticket
```

### Assignment State Invariants

The assertions establish several useful invariants for maintainers:

- Assignment IDs decode as `ItemAssignment` global IDs.
- The source item type and target type are preserved in the assignment.
- Resolved targets expose the expected GraphQL typename and target-specific fields.
- `filteredCount` describes all matches even when a page contains only one node.
- Cursor pagination advances from the first target to the second and reports previous and next page state correctly.
- Removing an assignment removes the relationship, not the target entity.
- A repeated ticket unassign is idempotent from the observable test perspective.

### Conditional Device Coverage

The QA Windows device case is guarded with `assumeTrue`. If the expected device is not listed, the device-specific assignment and cleanup assertions are skipped rather than treated as an application failure. The article, ticket, search, pagination, count, and unassignment cases remain independently meaningful.

## Dialogs Test

`DialogsTest` validates administrator dialog management and the technician-facing lifecycle of a Fae dialog. It does not require an AI provider. The source test is available in the [DialogsTest source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/DialogsTest.java).

### Dialog Fixture Modes

The class uses two dialog paths:

- An administrator-owned dialog created by `DialogFixture.open()` for rename, list filtering, search, statistics, archive, and unarchive coverage.
- A client-owned Fae dialog created by `DialogFixture.openClient()` for technician handoff, unread messages, read acknowledgement, and status transitions.

The Fae path requires a configured target machine. `MachineConfig` supplies the operating system and hostname, `DeviceApi` verifies that the enrolled machine is listed, and `AgentSession` temporarily supplies the agent identity needed to create and exercise the client dialog.

### Covered Behaviors

The ordered cases verify the following contract:

1. A dialog can be renamed and found through active-list and title-search queries.
2. Dialog statistics include a total, per-status counts, and a formatted average resolution time.
3. Archiving removes a dialog from active results and unarchiving restores it as active.
4. A Fae dialog can be switched to `DIRECT` mode for technician handling.
5. A client message in a technician-held dialog increments the technician-side unread count without marking the sender's side unread.
6. Marking messages read clears the counter and is safe to repeat.
7. A dialog can move to `ON_HOLD` and then `RESOLVED`, with resolution time metadata set on resolution.

The accepted dialog statuses are `ACTIVE`, `ACTION_REQUIRED`, `ON_HOLD`, `RESOLVED`, and `ARCHIVED`.

### Dialog Lifecycle Flow

```mermaid
flowchart TD
    Open["Open administrator dialog"] --> Rename["Rename and search dialog"]
    Rename --> Statistics["Read dialog statistics"]
    Statistics --> Archive["Archive dialog"]
    Archive --> Restore["Unarchive dialog"]
    Restore --> DeviceGate{{"Target machine configured?"}}
    DeviceGate -->|"No"| Cleanup["Clean up administrator fixture"]
    DeviceGate -->|"Yes"| Client["Open Fae client dialog"]
    Client --> Direct["Switch dialog to DIRECT mode"]
    Direct --> Message["Send client message"]
    Message --> Unread["Verify technician unread count"]
    Unread --> Read["Mark messages read"]
    Read --> Hold["Set dialog ON_HOLD"]
    Hold --> Resolve["Set dialog RESOLVED"]
    Resolve --> Cleanup
```

### Authentication Context Handling

`DialogsTest` deliberately changes authentication context during the Fae scenario:

1. It opens an `AgentSession` for the enrolled machine.
2. It creates or interacts with the client dialog as the agent.
3. It calls `releaseAgent()` before administrator assertions.
4. An `@AfterEach` hook always restores the administrator context if a test fails while the agent bearer is active.

This reset is part of the test's correctness. Without it, a later administrator operation could accidentally run with the agent credentials and produce misleading failures.

### Unread Counter Semantics

The unread-message test first transitions the dialog's ticket to `TECH_REQUIRED`, then sends a client-chat message. The expected distinction is:

- The client-side view has an unread count of zero because a sender does not count its own message as unread.
- The technician-side view has an unread count of one.
- `markDialogMessagesRead` clears the technician-side count.
- Repeating the operation remains harmless.

### Cleanup

The administrator dialog fixture performs its own cleanup. The client dialog fixture resolves and archives its associated ticket and archives the dialog. This keeps test-created conversations and tickets from remaining active after the test suite completes.

## Dependencies And Runtime Context

The module is supplied by the pinned upstream artifact `com.openframe.oss:openframe-test-service-core:7.0.11`, consumed by this repository's OpenFrame test service. The test classes use supporting APIs and DTOs from that same artifact, including assignment, dialog, ticket, device, knowledge-base, message, Relay ID, and agent-session helpers.

The repository ecosystem records this service as part of the OpenFrame OSS Tenant service. Its surrounding runtime uses the tenant's API and data services, but this module itself only asserts behavior through the test-service API facade. No downstream consumers are recorded for the tenant repository in the available ecosystem snapshot.

## Maintenance Guidance

When extending this module:

- Keep each fixture run-specific by using `RunId` in names and search probes.
- Preserve method ordering when a test depends on state created by an earlier case.
- Add an assumption for optional infrastructure such as a configured target machine or QA device.
- Update cleanup whenever a new resource or relationship is created.
- Preserve the distinction between raw IDs and Relay global IDs at API boundaries.
- Restore the administrator authentication context after any agent-scoped operation.
- Prefer assertions on both response payloads and subsequent reads so mutations are verified for persistence.

## Source And Ownership

The implementation is maintained in the OpenFrame OSS Library and consumed by this repository's OpenFrame test service:

- [AssignmentsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/AssignmentsTest.java)
- [DialogsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/DialogsTest.java)
