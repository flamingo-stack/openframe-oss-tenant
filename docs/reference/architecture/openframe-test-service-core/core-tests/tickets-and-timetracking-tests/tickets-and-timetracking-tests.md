# Tickets And Timetracking Tests

## Purpose

The Tickets And Timetracking Tests module is an end-to-end GraphQL contract suite for ticket management and employee time tracking. It runs as part of the `openframe-test` service and validates behavior against a deployed OpenFrame tenant rather than testing isolated Java classes.

The module is implemented by two upstream test classes from the OpenFrame OSS Library. Detailed behavior is documented in the generated child pages below:

- [Tickets Test](tickets_and_timetracking_tests/tickets_test/tickets_test.md) validates ticket discovery, lifecycle transitions, assignment, tags, notes, attachments, device relationships, custom statuses, bulk archival, and statistics.
- [Time Tracking Test](tickets_and_timetracking_tests/time_tracking_test/time_tracking_test.md) validates timer state transitions, manual entries, employee queries, statistics, deletion, and negative validation cases.

The source classes are supplied by `com.openframe.oss:openframe-test-service-core` and executed by this repository's `openframe/services/openframe-test` service.

## Architecture Overview

The suite uses a layered test-client architecture. JUnit test methods arrange tenant data through domain-specific API clients, receive GraphQL DTOs, and assert persisted behavior. Shared test infrastructure supplies authentication, tenant context, pipeline scoping, and cleanup conventions.

```mermaid
flowchart LR
    Runner["JUnit Test Runner"] --> Base["Base Test and Tenant Context"]
    Base --> TicketTest["Tickets Test"]
    Base --> TimeTest["Time Tracking Test"]
    TicketTest --> TicketApi["Ticket API Client"]
    TicketTest --> UserApi["User API Client"]
    TicketTest --> DeviceApi["Device API Client"]
    TicketTest --> TagApi["Tag API Client"]
    TimeTest --> TimeApi["Time Tracking API Client"]
    TicketApi --> GraphQL["OpenFrame GraphQL API"]
    UserApi --> GraphQL
    DeviceApi --> GraphQL
    TagApi --> GraphQL
    TimeApi --> GraphQL
    GraphQL --> Tenant["Tenant Services and Data Stores"]
```

## Runtime Context

The tests are integration tests tagged for SaaS environments. They assume that the target tenant has the supporting services and baseline data needed for authentication, users, devices, ticket status definitions, and ticket tags.

The suite consumes the test-service artifact at version `7.0.11` through this repository's OpenFrame OSS Library dependency. The test classes themselves are maintained in the upstream library, while the tenant repository supplies the service deployment and runtime configuration.

## Test Ordering And Isolation

Both classes use JUnit method ordering where later cases depend on data established by earlier cases:

1. `TicketsTest` creates a reusable ticket tag before ticket creation scenarios, then creates tickets in a pipeline-scoped organization and device context.
2. `TimeTrackingTest` cancels any leftover timer before starting its lifecycle case, then reuses the discovered user identity for manual-entry assertions.
3. Tests record created tickets, statuses, temporary attachments, and time-entry identifiers for best-effort cleanup.
4. Ticket cleanup moves run-owned tickets through `RESOLVED` to `ARCHIVED` when necessary and removes custom statuses and temporary uploads.
5. Time-tracking cleanup cancels an active timer and deletes created entries.

This isolation is important because the target tenant can be shared. The tests avoid treating arbitrary tenant records as their own whenever a mutation is involved.

## Functional Coverage

### Ticket Management

The ticket suite covers:

- Listing tickets and validating mandatory fields.
- Listing and creating ticket tags.
- Creating, reading, searching, editing, assigning, unassigning, and unlinking tickets.
- Filtering tickets by device and confirming that unlinking removes the ticket from the device-filtered result.
- Reordering tickets within a lifecycle column.
- Resolving and archiving tickets according to status transition rules.
- Rejecting invalid transitions and deletion of system-protected statuses.
- Creating, editing, reordering, and deleting custom ticket statuses.
- Taking over a ticket in a single operation and rejecting an invalid take-over transition.
- Adding, editing, and deleting ticket notes.
- Staging, uploading, attaching, downloading, and deleting ticket attachments.
- Reading transition rules and validating status statistics.
- Archiving resolved tickets in bulk with organization and assignee filters.

See [Tickets Test](tickets_and_timetracking_tests/tickets_test/tickets_test.md) for the detailed operation matrix and invariants.

### Time Tracking

The time-tracking suite covers:

- Starting, pausing, resuming, and stopping a timer.
- Accounting for paused time separately from worked duration.
- Guarding against pausing without an active timer or starting a second timer.
- Rejecting edits while a timer is running.
- Creating, editing, listing, and deleting manual time entries.
- Resolving employee identities between raw and Relay-style identifiers.
- Reading employee time entries and aggregate statistics for a date range.
- Rejecting manual entries without notes or ticket content.
- Recording a currently disabled non-positive-duration contract test until server-side GraphQL validation errors are mapped correctly.

See [Time Tracking Test](tickets_and_timetracking_tests/time_tracking_test/time_tracking_test.md) for lifecycle states, timing assumptions, and cleanup behavior.

## Ticket Lifecycle Flow

```mermaid
flowchart TD
    Create["Create Ticket"] --> Live["Live Status"]
    Live --> Resolve["Transition to RESOLVED"]
    Resolve --> Archive["Transition to ARCHIVED"]
    Live -.->|"Rejected direct transition"| Archive
    Live --> TakeOver["Take Over and Assign"]
    TakeOver --> Live
    Live --> Edit["Edit, Reassign, or Unlink"]
    Edit --> Live
```

The assertions use `statusDefinition` as the lifecycle source of truth. The legacy ticket status field is not treated as authoritative for transitions because the tests explicitly account for the custom-status lifecycle model.

## Time-Tracking State Flow

```mermaid
stateDiagram-v2
    [*] --> RUNNING: start timer
    RUNNING --> PAUSED: pause timer
    PAUSED --> RUNNING: resume timer
    RUNNING --> COMPLETED: stop timer
    RUNNING --> [*]: cancel timer
    PAUSED --> [*]: cancel timer
    COMPLETED --> [*]
```

The timer test deliberately waits between operations. The server calculates elapsed time using its own clock, so the test verifies that worked duration plus break duration approximately equals elapsed time.

## Failure Diagnosis

When a case fails, inspect the assertion message together with the operation that produced the DTO:

- Missing ticket fields usually indicate an API projection, fixture, or tenant-data problem.
- Invalid lifecycle failures should be compared with the returned status definition and transition matrix.
- Device or organization mutation failures commonly indicate that a device was not selected from the pipeline-scoped organization.
- Timer duration failures can indicate clock granularity, insufficient waiting time, or a server-side pause calculation issue.
- Time-entry validation failures should distinguish a business-rule rejection from an unhandled GraphQL exception.
- Cleanup failures should be treated as environment hygiene risks because leftover tickets, statuses, uploads, or timers can affect later runs.

## Source And Ownership

The executable source for the ticket test is maintained in the OpenFrame OSS Library:

[Source: TicketsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TicketsTest.java)

The executable source for the time-tracking test is maintained in the OpenFrame OSS Library:

[Source: TimeTrackingTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TimeTrackingTest.java)
