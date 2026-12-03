# Tickets And Timetracking Tests

## Purpose

The Tickets And Timetracking Tests module is an end-to-end GraphQL validation suite for ticket lifecycle management and employee time tracking. It is implemented by the upstream `openframe-test-service-core` artifact and executed by this repository's `openframe-test` service.

The suite validates both successful workflows and rejected operations against a SaaS tenant. It uses API clients, DTOs, generators, Relay-ID helpers, and shared test fixtures from the upstream test-service library rather than calling GraphQL operations directly from each test.

## Module Location and Ownership

- **Runtime service:** `openframe/services/openframe-test`
- **Library:** `com.openframe.oss:openframe-test-service-core`
- **Pinned library version:** `7.0.11`
- **Upstream source repository:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- **Primary package:** `com.openframe.test.tests`
- **Test classes:** `TicketsTest` and `TimeTrackingTest`

Source files:

- [TicketsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TicketsTest.java)
- [TimeTrackingTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TimeTrackingTest.java)

## Architecture Overview

The module is a thin acceptance-test layer over domain-specific API clients. Test methods create tenant-scoped fixtures, invoke an API client, and assert DTO state or GraphQL errors. The ticket suite also coordinates device, user, tag, attachment, and Relay-ID helpers.

```mermaid
flowchart LR
    Runner["JUnit 5 Test Runner"] --> TicketTest["TicketsTest"]
    Runner --> TimeTest["TimeTrackingTest"]
    TicketTest --> TicketApi["Ticket, Device, User, Tag, Attachment APIs"]
    TimeTest --> TimeApi["TimeTracking API"]
    TicketTest --> TicketDtos["Ticket and Shared DTOs"]
    TimeTest --> TimeDtos["Time Tracking DTOs"]
    TicketApi --> GraphQL["Tenant GraphQL API"]
    TimeApi --> GraphQL
    TicketTest --> Cleanup["Best-Effort Fixture Cleanup"]
    TimeTest --> Cleanup
```

## Test Classes

### Tickets Test

[`TicketsTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TicketsTest.java) validates the complete ticket lifecycle and related resources:

- Lists tickets and verifies mandatory identifiers and fields.
- Creates and searches tickets, including organization, device, assignee, owner, and tag associations.
- Reads ticket details and ticket tags.
- Reorders tickets within a lifecycle status column.
- Resolves and archives tickets through status definitions.
- Rejects invalid transitions, including archiving a non-resolved ticket.
- Creates, edits, reorders, and deletes custom ticket statuses.
- Protects system statuses from deletion.
- Takes ownership of a ticket and verifies assignment persistence.
- Adds, edits, and deletes ticket notes.
- Stages, uploads, attaches, downloads, and deletes ticket files.
- Filters tickets by device and verifies that unlinking removes the ticket from the filtered result.
- Edits ticket content, assigns and unassigns users, and unlinks device and organization associations.
- Reads transition rules and ticket statistics.
- Exercises bulk archiving with organization and assignee filters.

The test deliberately treats `statusDefinition` as the lifecycle source of truth. It does not assume a literal initial status because tenant lifecycle configuration may begin with different live status kinds.

### Time Tracking Test

[`TimeTrackingTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TimeTrackingTest.java) validates timer and manual-entry behavior:

- Starts, pauses, resumes, and stops the caller's timer.
- Verifies elapsed work time excludes the pause interval.
- Confirms current-timer lookup and completed-entry lookup.
- Rejects pausing without an active timer, starting a second timer, and editing a running timer.
- Creates, edits, lists, and deletes a manual entry.
- Verifies employee time statistics for a filtered period.
- Rejects manual entries without notes or an associated ticket.
- Documents a disabled zero-duration validation case pending the upstream error-mapping fix.

The test records created entry IDs and cancels active timers during cleanup so failed or repeated runs do not leave active timers or distort employee statistics.

## Ticket Workflow

```mermaid
stateDiagram-v2
    [*] --> Live
    Live --> Live: Edit, assign, reorder, take over
    Live --> Resolved: Resolve or transition
    Live --> Archived: Invalid direct archive rejected
    Resolved --> Archived: Archive
    Resolved --> Resolved: Bulk archive filter excludes ticket
    Archived --> [*]
```

A new ticket must start in a non-terminal status. Valid terminal progression is represented by status-definition kinds: a live status can transition to `RESOLVED`, and a resolved ticket can transition to `ARCHIVED`. The suite also verifies that a rejected transition leaves both status and assignment unchanged.

## Ticket Resource and Fixture Flow

```mermaid
sequenceDiagram
    participant Test as "TicketsTest"
    participant APIs as "Domain API Clients"
    participant Tenant as "Tenant GraphQL API"
    participant Store as "Tenant Data Store"

    Test->>APIs: Select pipeline-scoped device and admin user
    APIs->>Tenant: Query devices, users, and ticket tags
    Tenant-->>APIs: Return tenant fixtures
    Test->>APIs: Create ticket with organization, device, assignee, and tag
    APIs->>Tenant: Mutate ticket
    Tenant->>Store: Persist ticket and relationships
    Store-->>Tenant: Return ticket DTO
    Tenant-->>APIs: Return ticket
    Test->>APIs: Transition, edit, filter, or attach resources
    APIs->>Tenant: Execute GraphQL operation
    Tenant-->>Test: Return DTO or GraphQL errors
    Test->>APIs: Archive or delete run-owned fixtures
```

Ticket fixtures are intentionally created on a pipeline-scoped device and its organization. This avoids relying on arbitrary shared-tenant records and prevents cross-organization ticket creation failures. The `@AfterAll` cleanup archives tickets left in non-terminal states, deletes temporary attachments, and removes custom statuses.

## Time Tracking Workflow

```mermaid
flowchart TD
    Start["Start timer"] --> Running["RUNNING entry"]
    Running --> Pause["Pause timer"]
    Pause --> Paused["PAUSED entry"]
    Paused --> Resume["Resume timer"]
    Resume --> Running
    Running --> Stop["Stop timer"]
    Stop --> Completed["COMPLETED timer entry"]
    Running --> Guard["Second start or edit"]
    Guard --> Error["GraphQL validation error"]
    Start --> Manual["Create manual entry"]
    Manual --> CompletedManual["COMPLETED manual entry"]
    CompletedManual --> Edit["Edit duration or notes"]
    Edit --> Delete["Delete entry"]
    Completed --> Delete
    Delete --> EndState["Entry removed"]
```

Timer duration is measured by the server. The test waits between lifecycle operations, then checks that `durationSeconds + breakSeconds` matches elapsed wall-clock time within a one-second tolerance. Manual entries derive `endedAt` from `startedAt + durationSeconds` and are queried through employee filters and statistics.

## Execution Ordering and Preconditions

Both classes use JUnit 5 method ordering where stateful scenarios depend on earlier setup:

- `TicketsTest` creates a reusable ticket tag before cases that require at least one tag.
- Ticket creation precedes reorder, resolve, and bulk-archive scenarios that need run-owned tickets.
- `TimeTrackingTest` cancels a leftover timer in `@BeforeAll` before starting a new timer.
- Later time-tracking cases use the user identity captured by the timer lifecycle test and skip with an assumption if that prerequisite fails.

Tests tagged `feature` exercise product behavior. Read-only and SaaS tags identify tenant-facing coverage, while negative cases assert expected GraphQL rejection behavior. The zero-duration manual-entry test is explicitly disabled until validation exceptions are mapped to a usable GraphQL error.

## Cleanup and Isolation

The module is designed for shared SaaS environments:

- Ticket creation uses pipeline-scoped devices and matching organizations.
- Generated ticket titles and notes include a run identifier.
- Created tickets are tracked and moved through resolution to archival during teardown.
- Temporary staged files are deleted even when attachment assertions fail.
- Custom ticket statuses are deleted after status tests.
- Active timers are cancelled and created time entries are deleted on teardown.
- Raw cleanup methods are used by the ticket suite where cleanup must not mask the original assertion failure.

## Sub-Module Documentation

The implementation is split into two focused test-class sub-modules:

- [Tickets Test](tickets-test.md) — ticket queries, mutations, lifecycle rules, attachments, notes, status definitions, and cleanup.
- [Time Tracking Test](time-tracking-test.md) — timer lifecycle, manual entries, statistics, validation guards, and cleanup.

## Dependencies and Boundaries

The module depends on the upstream test-service library for API clients and test models. The supplied components show these principal boundaries:

- `TicketApi`, `TimeTrackingApi`, and related API clients encapsulate GraphQL requests.
- Ticket DTOs represent tickets, status definitions, transition rules, notes, attachments, statistics, and mutation payloads.
- Time-tracking DTOs represent timers, entries, filters, and employee statistics.
- `TicketGenerator`, device generators, attachment fixtures, and `RelayIds` provide deterministic inputs and ID conversion.
- `BaseTest` provides tenant-aware context such as the caller identity and pipeline scoping.

This module verifies externally observable behavior. It does not implement ticket or time-tracking business rules, persistence, GraphQL schema resolution, or authorization; those responsibilities belong to the service and libraries under test.
