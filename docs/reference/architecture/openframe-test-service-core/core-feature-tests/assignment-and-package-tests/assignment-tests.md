# Assignment Tests

## Overview

The Assignment Tests module is an end-to-end feature test for item assignments in the OpenFrame test service. It verifies that a knowledge-base article can be assigned to tickets, other knowledge-base articles, and devices, and that those relationships can be queried, searched, sorted, paged, counted, and removed.

The test is implemented by `AssignmentsTest` in the OpenFrame OSS Library and is executed by this repository's OpenFrame test service. The source component is available in [AssignmentsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/AssignmentsTest.java).

The test is tagged `saas`, `feature`, and `assignments`, and uses ordered JUnit 5 execution because later cases depend on fixtures and assignments created by earlier cases.

## Purpose and Scope

Assignment Tests protects the assignment behavior exposed through the test service APIs. Its scope includes:

- Creating an isolated folder, three draft articles, and a ticket.
- Discovering an optional Windows device fixture.
- Assigning a ticket, articles, and a device to a source article.
- Resolving assignment targets into their expected GraphQL types and fields.
- Listing assignments by target type.
- Searching, sorting, and cursor-paging assignment connections.
- Comparing per-type counts with the filtered size of each assignment list.
- Removing one assignment, all assignments of a type, and an optional device assignment.
- Verifying repeated removal is idempotent.
- Cleaning up assignments and all generated fixtures after the test class completes.

The test does not validate organization assignment creation. It queries the organization target type to confirm that an empty result remains empty when no organization has been assigned.

## Position in the Test Service

The module belongs to the assignment-and-package feature-test area of the OpenFrame test service. It exercises the assignment API alongside the broader test-service DTOs, helper utilities, and domain APIs rather than implementing assignment behavior itself.

```mermaid
flowchart LR
    TestRunner["JUnit Test Runner"] --> AssignmentTest["AssignmentsTest"]
    AssignmentTest --> AssignmentApi["AssignmentApi"]
    AssignmentTest --> KnowledgeBaseApi["KnowledgeBaseApi"]
    AssignmentTest --> TicketApi["TicketApi"]
    AssignmentTest --> DeviceApi["DeviceApi"]
    AssignmentApi --> ApiService["OpenFrame API Service"]
    KnowledgeBaseApi --> ApiService
    TicketApi --> ApiService
    DeviceApi --> ApiService
    ApiService --> AssignmentData["Assignment And Domain Data"]
```

The APIs and DTOs used here are supplied by the OpenFrame test-service core. The system under test is the OpenFrame API service, while the test class coordinates setup, assertions, and cleanup.

## Fixtures and State

`createFixtures` runs once before the ordered test methods. It creates a unique prefix from `RunId.next()`, preventing collisions between concurrent or repeated end-to-end runs.

| Fixture | Creation | Role |
| --- | --- | --- |
| Folder | `KnowledgeBaseApi.createFolder` | Parent for generated articles |
| Source article | `KnowledgeBaseApi.createArticle` | Item whose assignments are tested |
| First target article | `KnowledgeBaseApi.createArticle` | First article assignment |
| Second target article | `KnowledgeBaseApi.createArticle` | Second article assignment |
| Ticket | `TicketApi.createTicket` | Ticket assignment target |
| Windows device | `DeviceApi.searchDevice` | Optional device assignment target |
| Ticket status identifiers | `TicketApi.resolveSystemStatusId` | Cleanup transitions before archival |

The source and target articles are draft articles in the generated folder. The ticket title and article names include the unique run identifier. The device is selected only when a device matching the Windows operating-system filter has hostname `vm115982`; its absence causes device-specific tests to be skipped rather than failed.

## Identifier Handling

Assignment mutations require a global ticket identifier. Ticket creation may return either a raw identifier or an already migrated global identifier, so setup normalizes the value with `RelayIds.raw` and then builds a `Ticket` global identifier with `RelayIds.toGlobalId`.

This normalization is significant because the created ticket object and the assignment API do not necessarily use the same identifier representation. The test asserts that the resolved assignment target uses the normalized global identifier.

```mermaid
flowchart TD
    TicketCreation["Create Ticket"] --> RawIdentifier["Extract Raw Or Existing Identifier"]
    RawIdentifier --> GlobalIdentifier["Build Ticket Global Identifier"]
    GlobalIdentifier --> AssignmentMutation["Assign Ticket"]
    AssignmentMutation --> ResolvedTarget["Resolve Ticket Target"]
    ResolvedTarget --> IdentifierAssertion["Assert Global Identifier"]
```

## Assignment Model

The test treats an assignment as a relationship between a source item and a target. The source is always the generated knowledge-base article. Each relationship records:

- The source item type, `KNOWLEDGE_ARTICLE`.
- The target type, such as `TICKET`, `KNOWLEDGE_ARTICLE`, or `DEVICE`.
- The target global identifier.
- An assignment identifier with the `ItemAssignment` global-id prefix.
- A display name derived from the target.
- A creation timestamp.
- A resolved target object with target-specific fields.

```mermaid
classDiagram
    class SourceItem {
        itemId
        itemType KNOWLEDGE_ARTICLE
    }
    class ItemAssignment {
        assignmentId
        targetType
        displayName
        createdAt
        target
    }
    class TicketTarget {
        ticketNumber
        title
        statusKind
    }
    class ArticleTarget {
        name
    }
    class DeviceTarget {
        machineId
        hostname
    }
    SourceItem --> ItemAssignment : owns
    ItemAssignment --> TicketTarget : resolves
    ItemAssignment --> ArticleTarget : resolves
    ItemAssignment --> DeviceTarget : resolves
```

Target display names are type-specific:

- A ticket is displayed as its ticket number followed by its title.
- A knowledge-base article is displayed by its title or name.
- A device is displayed by its hostname.

## Ordered Test Flow

The eleven ordered cases form a lifecycle test. Assumptions protect dependent cases when an earlier setup or assignment case did not complete successfully.

```mermaid
flowchart TD
    Case1["1. Verify New Article Is Empty"] --> Case2["2. Assign Ticket"]
    Case2 --> Case3["3. Assign Two Articles"]
    Case3 --> Case4["4. Assign Optional Windows Device"]
    Case4 --> Case5["5. List By Target Type"]
    Case5 --> Case6["6. Search Sort And Page"]
    Case6 --> Case7["7. Compare Counts And Lists"]
    Case7 --> Case8["8. Unassign Ticket"]
    Case8 --> Case9["9. Repeat Ticket Unassign"]
    Case9 --> Case10["10. Unassign All Articles"]
    Case10 --> Case11["11. Unassign Device"]
    Case11 --> Cleanup["After All Cleanup"]
```

### Empty State

The first case verifies that a newly created article has no per-type count rows, no ticket assignments, and an empty ticket connection. This establishes the baseline before any mutation occurs.

### Ticket Assignment

The ticket case calls `AssignmentApi.assignItem` with the source article, source type `KNOWLEDGE_ARTICLE`, target type `TICKET`, and the normalized ticket global identifier. It verifies the assignment identifier, stored types, display name, timestamp, target typename, target identifier, ticket number, title, and lifecycle status kind.

### Article Assignments

The article case assigns two separate articles using the same source and target types. It verifies that each target resolves as a `KnowledgeBaseItem`, each display name matches the article name, and the two assignments receive distinct identifiers.

### Optional Device Assignment

The device case is guarded by `assumeTrue`. When the expected Windows device is present, it verifies that the assignment resolves as a `Machine` and carries the device global identifier, machine identifier, and hostname. When the device is unavailable, the case is skipped and later device cleanup remains conditional.

## Query Semantics

### Filtering by Target Type

The listing case requests connections for knowledge-base articles, tickets, and organizations independently. It verifies that:

- The article connection contains exactly the two article target identifiers.
- The ticket connection contains exactly the ticket target identifier.
- The organization connection is empty.
- `filteredCount` reflects the number of matches for each requested type.
- Every node in the article connection reports the requested article target type.

### Search, Sort, and Pagination

The search and pagination case exercises the connection arguments supported by `AssignmentApi.assignedItems`:

- A display-name search returns only the matching article.
- Ascending display-name sorting returns target 1 before target 2.
- A page size of one produces two pages.
- The first page reports another page and a filtered count of two.
- The cursor from the first page retrieves target 2.
- The second page reports no next page and does report a previous page.
- Descending display-name sorting returns target 2 first.

The test distinguishes total filtered results from the number of nodes in the current page. This guards against implementations that incorrectly report page size as the filtered count.

```mermaid
sequenceDiagram
    participant Test as Assignment Test
    participant Api as Assignment API
    participant Store as Assignment Store
    Test->>Api: Request article assignments, ascending, page size one
    Api->>Store: Filter and sort assignments
    Store-->>Api: First page and end cursor
    Api-->>Test: First page, count two, has next page
    Test->>Api: Request using end cursor
    Api->>Store: Continue after cursor
    Store-->>Api: Second page
    Api-->>Test: Second page, has previous page
```

## Count Consistency

The test builds an expected `EnumMap` from the assignments recorded in the local `assigned` map. It then compares that expected map with `AssignmentApi.assignedItemCounts(itemId)`.

For every `AssignmentTargetType`, it also compares:

```text
count for target type == assignedItems(source item, target type).filteredCount
```

Types with no assignments must be absent from the count response or behave as zero through `getOrDefault`. This verifies that count aggregation and connection filtering are based on the same assignment state.

## Removal and Idempotency

The removal cases validate three behaviors:

1. `unassignItem` removes a specific ticket or device relationship and returns `true`.
2. `unassignAllByType` removes every article relationship for the source item without deleting the target articles.
3. Repeating a ticket removal is safe. The resolver still returns `true`, but the count map remains unchanged because no second assignment row exists.

After each removal, the test queries the relevant connection or count response to verify the observable state rather than relying only on the mutation result.

Unassigning the article targets also confirms that relationship deletion is not target deletion: the first target article remains retrievable and retains its name.

## Failure Isolation and Cleanup

The `assigned` map records every assignment created by this test class and associates each target identifier with its target type. This supports cleanup even when a later assertion fails.

`cleanup` performs the following operations:

1. Removes every assignment still present in the tracking map with the raw unassign operation.
2. Deletes the generated folder using the helper that archives its child articles.
3. Transitions the generated ticket to `RESOLVED` and then `ARCHIVED` when the required status identifiers are available.

The cleanup method checks nullable fixture state before acting, so a failure during fixture creation does not cause a second cleanup failure. The raw cleanup operations are intentionally used to remove test residue even when the normal test assertions or resolver paths have failed.

## Dependencies and Collaborating Components

| Component | Responsibility in Assignment Tests |
| --- | --- |
| `AssignmentApi` | Creates, lists, counts, and removes item assignments |
| `KnowledgeBaseApi` | Creates articles and folders, retrieves a target article, and removes the generated folder |
| `TicketApi` | Creates the ticket, resolves system status identifiers, and transitions the ticket during cleanup |
| `DeviceApi` | Searches for the optional Windows device fixture |
| `RelayIds` | Normalizes and decodes global identifiers |
| `RunId` | Generates a unique fixture namespace |
| `DeviceGenerator` | Supplies the Windows device search filter |
| `KnowledgeBaseGenerator` | Supplies draft-article input and folder cleanup input |
| Assignment DTOs | Represent counts, target types, assignments, and connections |
| Shared sort DTO | Represents display-name sort requests |
| JUnit 5 | Controls lifecycle, ordering, tags, assumptions, and display names |
| AssertJ | Expresses state and contract assertions |

These collaborators are used as test-service interfaces and models. Assignment persistence, target resolution, and GraphQL resolver behavior remain responsibilities of the OpenFrame API service under test.

## Preconditions and Environment Considerations

- The test requires a functioning OpenFrame API test environment and authenticated `BaseTest` context.
- The test requires permission to create and remove knowledge-base folders and articles.
- The test requires permission to create and transition tickets.
- The Windows device case depends on the environment exposing hostname `vm115982`; otherwise that portion is skipped.
- Ordered execution is required. Running individual methods without the fixture lifecycle can produce skipped cases or missing state.
- Cleanup should be allowed to run after failures so generated articles, assignments, and tickets do not remain in the environment.

## Maintenance Guidance

When changing assignment behavior, update the assertions that describe the public contract rather than weakening dependent tests. In particular, preserve coverage for:

- Global identifier normalization.
- Target-specific display names and resolved fields.
- Empty target types and absent count rows.
- `filteredCount` versus page node count.
- Cursor continuation and previous-page metadata.
- Idempotent repeated unassignment.
- Relationship deletion without target deletion.
- Recovery cleanup after partial test execution.

If new assignment target types are introduced, add target-specific fixture creation, resolution assertions, list coverage, count consistency checks, and cleanup handling. The test currently models tickets, knowledge-base articles, devices, and an explicitly empty organization type.

## Source and Ownership

The implementation documented here is maintained in the OpenFrame OSS Library artifact `com.openframe.oss:openframe-test-service-core` and runs through this repository's OpenFrame test service. The source snapshot documented by this page is the commit identified in the source link above.
