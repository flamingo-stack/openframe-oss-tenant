# Tickets Test

## Overview

Tickets Test is a SaaS feature-test suite for the OpenFrame ticketing workflow. It validates ticket retrieval, creation, search, assignment, device and organization relationships, lifecycle transitions, custom status administration, notes, file attachments, filtering, ordering, statistics, and bulk archival.

The test is implemented by `TicketsTest` in the OpenFrame OSS Library test service and is run by this repository's `openframe-test` service. The source component is available in the pinned library revision at [TicketsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TicketsTest.java).

Tickets Test is an integration and end-to-end suite rather than a unit-test collection. It communicates with the ticketing API through test-service API clients, uses generated DTOs and request objects, and validates persisted results by rereading resources after mutations.

## Purpose And Scope

The suite protects the externally observable ticketing contract for a tenant. Its coverage includes:

- Ticket list, detail lookup, title search, and device filtering.
- Ticket creation with an administrator assignee, device, organization, and ticket tag.
- Ticket editing, assignment, unassignment, device unlinking, and organization unlinking.
- Ticket ordering within a lifecycle column.
- System lifecycle transitions such as resolve and archive.
- Invalid transition handling, including direct archive attempts for active tickets.
- One-operation ticket takeover and persistence of the resulting assignment and status.
- Custom ticket-status creation, editing, deletion, protection of system statuses, and ordering.
- Transition-rule exposure and per-status ticket statistics.
- Ticket notes and attachment staging, upload, linking, download, and deletion.
- Bulk archival narrowed by organization and assignee.
- Cleanup of test-created tickets, custom statuses, and temporary attachments.

The class is tagged for SaaS execution and uses JUnit 5 method ordering where fixture dependencies require a known sequence.

## Architectural Context

Tickets Test sits in the test-service layer. `TicketsTest` owns scenario orchestration, while API clients perform GraphQL or HTTP operations and DTOs represent the returned domain objects. Generators create filters and mutation inputs so the test remains focused on behavior and invariants.

```mermaid
flowchart LR
    TestRunner["JUnit 5 Test Runner"] --> TicketsTest["TicketsTest"]
    TicketsTest --> TicketApi["TicketApi"]
    TicketsTest --> DeviceApi["DeviceApi"]
    TicketsTest --> UserApi["UserApi"]
    TicketsTest --> TagApi["TagApi"]
    TicketsTest --> AttachmentApi["AttachmentApi"]
    TicketsTest --> Generators["Ticket And Device Generators"]
    TicketApi --> TicketService["OpenFrame Ticket API"]
    DeviceApi --> DeviceService["OpenFrame Device API"]
    UserApi --> UserService["OpenFrame User API"]
    TagApi --> TagService["OpenFrame Tag API"]
    AttachmentApi --> Storage["Attachment Storage"]
    TicketService --> TenantData["Tenant Ticket Data"]
    DeviceService --> TenantData
    UserService --> TenantData
    TagService --> TenantData
```

### Library And Runtime Boundary

The implementation is supplied by `com.openframe.oss:openframe-test-service-core`, which this repository consumes as part of the OpenFrame OSS Library dependency set. The test itself runs in the tenant's `openframe-test` service and reaches the configured tenant APIs and attachment storage. The library source link above is the authoritative implementation reference for this module.

## Component Responsibilities

| Component | Responsibility in Tickets Test |
| --- | --- |
| `TicketsTest` | Defines ordered scenarios, assertions, run-scoped state, and cleanup. |
| `TicketApi` | Lists, reads, creates, updates, assigns, transitions, reorders, filters, and deletes ticket resources and statuses. It also exposes notes, attachments, transition rules, statistics, and bulk operations. |
| `DeviceApi` | Selects a pipeline-scoped device, preferring online devices and falling back to offline devices. |
| `UserApi` | Finds administrator users and resolves the current authenticated user. |
| `TagApi` | Creates the idempotent `QA_TICKET_TAG` fixture used by ticket creation scenarios. |
| `AttachmentApi` | Uploads staged files and downloads linked attachments for byte-level verification. |
| `TicketGenerator` | Builds ticket inputs, filters, status requests, ordering inputs, and selects tickets from connections. |
| Ticket DTOs | Model tickets, connections, tags, statuses, notes, attachments, transition rules, statistics, and mutation payloads. |
| `RelayIds` | Compares raw note and attachment identifiers with Relay-compatible GraphQL identifiers. |
| `RunId` | Makes note and attachment test content unique to the current test run. |

## Test Inventory

| Scenario | Main behavior verified | Fixture or ordering concern |
| --- | --- | --- |
| List tickets | A ticket connection exists and every returned ticket has required identity, number, title, and status fields. | Uses existing tenant data. |
| List ticket tags | Ticket tags have identifiers and non-empty keys. | Requires at least one tag. |
| Create ticket tag | A ticket tag is created with the expected key, entity type, and timestamp. | Ordered first so later ticket creation always has a ticket tag. The fixed key makes the operation idempotent. |
| Create ticket | Ticket fields, ownership, organization, device, assignee, and tag are persisted. | Uses a pipeline-scoped device and its organization. |
| Search ticket | Searching by an existing ticket title returns that ticket. | Reads a ticket before searching. |
| Reorder ticket | A ticket moves within its own lifecycle column and receives a different order key. | Creates an additional ticket and requires a column with at least two tickets. |
| Resolve ticket | A ticket moves to the `RESOLVED` status definition and receives `resolvedAt`. | Creates a ticket owned by the current run. |
| Archive active ticket is rejected | A non-terminal ticket cannot move directly to `ARCHIVED`, and the error code is `TICKET_INVALID_TRANSITION`. | Uses a fresh ticket to avoid shared-tenant state. |
| Archive ticket | A resolved ticket moves to `ARCHIVED`. | Reads an existing resolved ticket. |
| Take over a ticket | One operation changes both assignee and lifecycle status, and invalid takeover leaves both unchanged. | Uses a fresh ticket and the current user. |
| Notes and attachments | Notes can be added, edited, deleted, and reread. Files can be staged, uploaded, attached, downloaded, deleted, and discarded. | Tracks staged files immediately to make cleanup safe after assertion failures. |
| Filter tickets by device | A device filter returns only tickets linked to the selected device, and unlinking removes the ticket from that result. | Uses a run-created ticket. |
| Edit, reassign, and unlink | Partial updates preserve unrelated fields, assignment changes persist, and device and organization unlinking are independent. | Uses a run-created ticket. |
| Create ticket status | A custom status is created, listed, and deleted. | Cleanup also records status identifiers. |
| Delete ticket status | An unused custom status can be removed and disappears from status listings. | Creates a disposable custom status. |
| Delete system status is rejected | System statuses cannot be deleted and return `TICKET_STATUS_SYSTEM_PROTECTED`. | Uses the system `RESOLVED` status. |
| Status definitions, rules, and statistics | Custom status edits and ordering persist, transition rules describe valid moves, and statistics are internally consistent. | Creates two custom statuses and removes them during cleanup. |
| Resolve tickets for bulk archive | One assigned and one unassigned ticket can both be resolved without assigning the unassigned ticket. | Stores identifiers for the next ordered test. |
| Archive resolved tickets | Bulk archive honors organization and assignee filters and leaves the unassigned ticket resolved. | Depends on the preceding ordered setup. |
| Get ticket | Detail lookup returns the selected ticket with an owner and ticket number. | Reads a ticket from the tenant. |

## Data And Invariant Model

Tickets Test checks both legacy and lifecycle-aware fields where the API exposes both. Lifecycle assertions use `statusDefinition` as the source of truth because transitions do not necessarily synchronize the legacy `status` enum.

A newly created ticket must:

- Have an `id`, `ticketNumber`, title, description, organization, device, owner, and selected tag.
- Resolve to a non-terminal status definition, not `RESOLVED` or `ARCHIVED`.
- Preserve the selected administrator assignee.
- Belong to the organization that owns the selected device.

A ticket lifecycle must obey these rules:

- Active tickets may be resolved.
- Resolved tickets may be archived.
- Active tickets cannot be archived directly.
- A takeover can move a ticket to `TECH_REQUIRED` and assign it to the caller.
- A takeover directly to `ARCHIVED` from `TECH_REQUIRED` is rejected without changing the ticket.
- System status definitions remain protected from deletion.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Resolved: resolve
    Resolved --> Archived: archive
    Active --> Active: edit or assign
    Active --> TechRequired: takeover
    TechRequired --> TechRequired: edit or assign
    TechRequired --> Archived: rejected
    Resolved --> Resolved: invalid update
    Archived --> Archived: protected terminal state
```

The suite also verifies relational behavior:

- A ticket linked to a device is returned by a filter for that device.
- Removing the device link removes the ticket from that device's filtered result.
- Removing the device link preserves the organization until the organization is explicitly unlinked.
- A partial title or description update preserves the device link.
- Resolving an unassigned ticket does not assign it implicitly.

## End-To-End Data Flow

The primary fixture flow creates a tag and ticket, mutates the ticket, and rereads it through the API to verify persistence.

```mermaid
sequenceDiagram
    participant Runner as Test Runner
    participant Suite as Tickets Test
    participant Users as User API
    participant Devices as Device API
    participant Tags as Tag API
    participant Tickets as Ticket API
    participant Files as Attachment API

    Runner->>Suite: Start ordered scenario
    Suite->>Users: Find administrator or current user
    Suite->>Devices: Select pipeline-scoped device
    Suite->>Tags: Read or create ticket tag
    Suite->>Tickets: Create ticket with organization and device
    Tickets-->>Suite: Return ticket DTO
    Suite->>Tickets: Update, assign, transition, or filter
    Tickets-->>Suite: Return mutation result
    Suite->>Tickets: Reread ticket or connection
    Tickets-->>Suite: Return persisted state
    Suite->>Files: Upload or download attachment when required
    Files-->>Suite: Return bytes or upload result
    Suite->>Suite: Assert invariants
```

## Ticket Lifecycle Scenarios

### Creation And Ownership

`testCreateTicket` obtains an administrator, selects an online device when possible, and creates a ticket under that device's organization. The test verifies that the API returns the generated identity and ticket number, echoes title and description, sets an administrator owner, preserves the requested assignee, and attaches the selected tag.

The helper `newOwnTicket` repeats the same organization-safe fixture pattern for scenarios that mutate data. It records each created ticket in `createdTickets`, allowing the class-level cleanup routine to archive tickets left in active or resolved states.

### Retrieval, Search, And Filtering

The list test requests up to 20 tickets and collects all missing-field problems before asserting. This produces a useful failure message that identifies every malformed edge rather than stopping at the first one.

The search test obtains an existing title and searches using that title. The device-filter test creates a ticket, builds a filter using its device and current status definition, verifies that only that device is represented, unlinks the device, and confirms that the former result no longer contains the ticket.

### Assignment And Takeover

The edit scenario validates independent assignment mutations: unassigning clears `assignedTo`, assigning the current user sets it, and a subsequent detail read confirms persistence.

The takeover scenario verifies a compound operation. It moves the ticket to `TECH_REQUIRED` and assigns the caller in one request. It then attempts an invalid direct archive takeover and confirms that the API returns a message and preserves both the status and assignee.

### Ordering

Ticket ordering is scoped to a lifecycle column. The test creates a second active ticket, finds a column with at least two tickets, moves the last ticket before the first, and verifies that:

- The returned ticket has the same identifier.
- The ticket remains in the original status-definition column.
- The order key is present and changed.

This avoids treating order keys from different status columns as comparable.

## Notes And Attachment Flow

The notes and attachments scenario exercises the complete temporary-file lifecycle:

1. Create a run-unique note on a run-created ticket.
2. Confirm the note identifier, raw ticket identifier, content, and author.
3. Edit the note and verify its identifier and update timestamp remain valid.
4. Delete the note and verify it is absent from ticket details.
5. Create a temporary attachment upload URL and record its identifier immediately.
6. Upload the generated file using the presigned URL.
7. Link the staged attachment to the ticket with a partial ticket update.
8. Verify filename and byte size.
9. Request a download URL and compare downloaded bytes with the original file.
10. Delete the linked attachment and verify it is absent.
11. Create another staged attachment and explicitly discard it without linking it.

```mermaid
flowchart TD
    Start["Create run ticket"] --> NoteAdd["Add note"]
    NoteAdd --> NoteEdit["Edit note"]
    NoteEdit --> NoteDelete["Delete note"]
    NoteDelete --> Stage["Stage temporary file"]
    Stage --> Upload["Upload file bytes"]
    Upload --> Attach["Link file to ticket"]
    Attach --> Download["Download and compare bytes"]
    Download --> AttachmentDelete["Delete ticket attachment"]
    AttachmentDelete --> Discard["Discard unused staged file"]
    Discard --> Complete["Attachment flow complete"]
```

The `stagedAttachmentIds` collection is intentionally updated immediately after staging. This protects the tenant from orphaned storage objects if an assertion fails before the attachment is linked or discarded.

## Status Administration And Bulk Operations

Custom status tests verify that a status is created with the requested name and color, has kind `CUSTOM`, is not marked as a system status, appears in the status list, can be edited, and can be reordered before and after another custom status. Disposable custom status identifiers are recorded in `createdStatusIds` for cleanup.

The transition-rule test confirms that the API exposes a non-empty transition matrix, that every rule has a source status, that `RESOLVED` can transition to `ARCHIVED`, and that `TECH_REQUIRED` cannot transition directly to `ARCHIVED`. Statistics are checked for a total count, per-status entries, non-negative counts, and a per-status sum no greater than the total.

The bulk archive pair deliberately creates two tickets in the same organization: one assigned to the current user and one unassigned. Both are resolved. The bulk archive filter includes the organization and assignee, so only the assigned ticket is archived. The unassigned ticket remains resolved, proving that the filter is applied rather than merely performing a tenant-wide archive.

## Execution Order And Shared State

Most read-only scenarios can run independently, but the class uses `@Order` for fixture-dependent operations:

- Order 0 creates the stable ticket tag fixture.
- Order 1 creates a ticket used by the creation path.
- Order 2 performs title search.
- Order 3 ensures there are enough tickets to test reordering.
- Orders 4 and 5 validate resolve and archive behavior.
- Order 6 validates takeover.
- Order 7 covers notes and attachments, then creates a custom status.
- Order 8 covers ticket filtering and assignment or unlinking, and deletes a custom status in its own scenario.
- Order 9 validates status editing, ordering, rules, and statistics.
- Orders 10 and 11 prepare and execute filtered bulk archival.

The class-level `RUN_ID` makes generated note content distinguishable. The mutable collections are test-run bookkeeping, not production state: `createdTickets` tracks tickets, `createdStatusIds` tracks custom statuses, and `stagedAttachmentIds` tracks temporary uploads.

## Cleanup And Failure Recovery

`cleanupOwnTicketsAndStatuses` runs after all tests and uses raw API calls that do not throw. It:

1. Deletes any staged temporary attachments still recorded.
2. Resolves each run-created ticket that is neither resolved nor archived.
3. Archives each run-created ticket that is not already archived.
4. Deletes custom status definitions recorded during the run.

The cleanup intentionally targets only resources created by this class. Existing tenant tickets and system statuses are not modified by cleanup. Because cleanup inspects the current ticket kind before transitioning, it can recover from failures at different points in the ordered scenarios.

## Environment Assumptions

Successful execution requires a tenant environment with:

- At least one administrator user.
- At least one device visible to the pipeline-scoped filters, online or offline.
- Ticket lifecycle system statuses including `RESOLVED`, `ARCHIVED`, and `TECH_REQUIRED`.
- Ticket APIs enabled for reads, mutations, status administration, notes, attachments, and bulk operations.
- Attachment storage that accepts the presigned upload and download operations.
- A tenant configuration that permits the test user to perform the requested ticket operations.

The tests intentionally avoid relying on arbitrary shared-tenant records for mutations. They select pipeline-scoped devices and create their own tickets when a scenario needs a specific lifecycle state. This makes assertions deterministic and keeps cleanup bounded to the current run.

## Failure Diagnosis

When a test fails, use the assertion description to identify the contract area:

- Missing ticket fields point to list projection or DTO mapping problems.
- Organization and device mismatches point to ticket creation validation or fixture scoping.
- A missing `statusDefinition` points to lifecycle projection or transition handling.
- A wrong transition error code points to lifecycle rule enforcement.
- A stale assignment or link after rereading points to persistence or mutation handling.
- Attachment byte mismatches point to upload, storage, download, or content-type handling.
- Unexpected bulk-archive results point to organization or assignee filter evaluation.
- Cleanup failures may leave run-created data behind, but the raw cleanup calls are designed to continue through individual failures.

The source implementation and its assertions remain the definitive details for API method names and DTO fields; this document describes the module's behavioral contract and execution structure.