# Tickets Test

## Responsibility

The Tickets Test class is an ordered JUnit 5 integration suite for the ticket GraphQL API. It creates run-owned records in a pipeline-scoped organization, verifies ticket behavior through the public API client, and removes temporary data after the suite.

Source: [TicketsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TicketsTest.java)

## Dependencies And Data Flow

```mermaid
flowchart LR
    Test["Tickets Test"] --> TicketApi["Ticket API"]
    Test --> TicketGenerator["Ticket Generator"]
    Test --> DeviceApi["Device API"]
    Test --> UserApi["User API"]
    Test --> TagApi["Tag API"]
    Test --> AttachmentApi["Attachment API"]
    TicketApi --> API["GraphQL Ticket Operations"]
    DeviceApi --> API
    UserApi --> API
    TagApi --> API
    AttachmentApi --> Storage["Attachment Storage"]
    API --> Data["Tenant Ticket Data"]
```

`TicketGenerator` supplies filters, create inputs, status requests, and ordering inputs. The API clients perform the actual GraphQL calls and return DTOs such as `Ticket`, `TicketConnection`, `TicketStatusDefinition`, `TicketNote`, and `TicketAttachment`.

## Coverage Matrix

| Area | Verified behavior |
|---|---|
| Discovery | List tickets, list tags, fetch one ticket, and search by title |
| Creation | Create tickets with an administrator, device, organization, and tag |
| Assignment | Assign, unassign, take over, and preserve assignment across reads |
| Relationships | Filter by device, unlink device, and unlink organization |
| Lifecycle | Resolve, archive, reject invalid archival, and bulk archive |
| Ordering | Reorder tickets within a status column and reorder status definitions |
| Status administration | Create, edit, delete custom statuses, and protect system statuses |
| Content | Edit title and description, manage notes, and manage attachments |
| Reporting | Read transition rules and per-status ticket statistics |

## Ticket Creation And Scoping

Creation first finds an administrator and a device, preferring online devices and falling back to offline devices. The ticket is created under the device's organization. This is an important invariant because the API rejects a device selected from a different organization.

The `newOwnTicket` helper records every created ticket. It applies the first available ticket tag and uses the caller or a selected administrator as the assignee. Run-owned records are therefore distinguishable from pre-existing shared-tenant records.

## Lifecycle And Transition Rules

The suite does not assume a literal initial status. It verifies that a new ticket has a status definition whose kind is not terminal, then resolves system status identifiers by kind. This supports tenants whose initial live status is `TECH_REQUIRED` or `AI_ASSISTANCE`.

The expected lifecycle is:

```mermaid
flowchart TD
    Initial["New Live Ticket"] --> Resolved["RESOLVED"]
    Resolved --> Archived["ARCHIVED"]
    Initial -.->|"Invalid direct archive"| Archived
    Initial --> TakeOver["Take Over to TECH_REQUIRED"]
    TakeOver --> Resolved
```

The test verifies both successful and rejected mutations:

- Resolve changes the status definition to `RESOLVED` and sets `resolvedAt`.
- Archive changes a resolved ticket to `ARCHIVED`.
- Archiving a live ticket returns `TICKET_INVALID_TRANSITION` and leaves the ticket unchanged.
- Taking over a ticket updates its status and assignee atomically.
- Taking over directly to `ARCHIVED` from `TECH_REQUIRED` is rejected without changing either field.
- System statuses cannot be deleted and return `TICKET_STATUS_SYSTEM_PROTECTED`.

## Notes And Attachments

The content test exercises the complete attachment path:

1. Add a note to a run-owned ticket.
2. Edit the note and verify its identifier remains stable.
3. Delete the note and verify it is absent from ticket details.
4. Create a temporary attachment upload record.
5. Upload file bytes to the returned presigned URL.
6. Link the staged attachment through a ticket update.
7. Download the attachment and compare bytes with the source file.
8. Delete the attached file and separately discard another staged file.

The test also normalizes Relay identifiers when comparing deletion payloads. This protects the assertions from the distinction between raw database identifiers and GraphQL global identifiers.

## Custom Statuses And Statistics

Custom statuses are created with a generated request and must have kind `CUSTOM` and `isSystem` set to false. The suite verifies that they can be edited, moved before and after another custom status, and deleted.

The statistics case reads the transition matrix and checks that:

- Every rule has a source status.
- `RESOLVED` permits `ARCHIVED`.
- `TECH_REQUIRED` does not permit a direct transition to `ARCHIVED`.
- Status counts are non-negative and do not exceed the total ticket count.

## Cleanup Contract

`@AfterAll` performs best-effort cleanup:

- Temporary staged attachments are discarded.
- Run-created tickets are moved to `RESOLVED` and then `ARCHIVED` when still active.
- Run-created custom statuses are deleted.

Raw cleanup methods are used so an earlier assertion failure does not prevent remaining cleanup attempts. This is especially important in a shared tenant, where stale records could change list, search, status, or statistics results for subsequent runs.
