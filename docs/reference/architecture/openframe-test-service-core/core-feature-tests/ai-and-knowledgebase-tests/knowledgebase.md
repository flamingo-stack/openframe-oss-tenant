# Knowledgebase

The Knowledgebase module is an end-to-end feature test suite for the OpenFrame knowledge-base experience. It validates folder and article organization, article lifecycle transitions, attachments, tags, and the persistence of those changes through the test API.

The module is implemented by `KnowledgeBaseTest` in the OpenFrame OSS Library test service and is executed by this repository's OpenFrame test service. The suite is classified primarily with `feature`, `saas`, and `read` tags. Its source is available in the [KnowledgeBaseTest.java source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/KnowledgeBaseTest.java).

## Purpose and Scope

Knowledgebase verifies the externally observable behavior of the knowledge-base API rather than testing persistence classes directly. It uses the following test-facing API abstractions:

- `KnowledgeBaseApi` for folders, articles, attachments, tags, trees, and lifecycle mutations.
- `AttachmentApi` for uploading and downloading binary content through returned URLs.
- `TagApi` for creating an article tag.
- Knowledgebase DTOs for item types, article statuses, attachment payloads, tags, and mutation results.

The suite covers these capabilities:

1. Creating and discovering root folders.
2. Creating draft articles inside folders.
3. Reading folders, folder trees, article trees, and individual items.
4. Renaming and moving folders.
5. Updating article fields.
6. Publishing, unpublishing, archiving, and unarchiving articles.
7. Creating permanent and temporary attachment upload URLs.
8. Uploading, linking, downloading, and deleting attachments.
9. Applying, listing, and removing tags.
10. Deleting folders while archiving their child articles.

## Module Context

Knowledgebase is a child feature-test module under the core feature tests and the AI-and-knowledgebase test group. It depends on the shared test base and DTO and API support supplied by the OpenFrame test service. The tested runtime behavior is provided by the deployed OpenFrame services behind those APIs; this file documents the test contract visible from the suite.

```mermaid
flowchart TD
    TestRunner["OpenFrame Test Runner"] --> KnowledgeBaseTest["KnowledgeBaseTest"]
    KnowledgeBaseTest --> KnowledgeBaseApi["KnowledgeBaseApi"]
    KnowledgeBaseTest --> AttachmentApi["AttachmentApi"]
    KnowledgeBaseTest --> TagApi["TagApi"]
    KnowledgeBaseApi --> KnowledgeBaseService["Knowledgebase API"]
    AttachmentApi --> ObjectStorage["Attachment Storage"]
    TagApi --> KnowledgeBaseService
```

## Test Lifecycle

The class uses JUnit 5 ordered execution. The order is intentional: early tests create data that later tests can discover and mutate. The suite is therefore not a collection of entirely independent tests.

```mermaid
flowchart LR
    Setup["Create folder"] --> Draft["Create draft article"]
    Draft --> Reads["Read folders, trees, and items"]
    Reads --> Files["Exercise attachment flows"]
    Files --> FolderMutations["Rename and move folders"]
    FolderMutations --> ArticleMutations["Update and change article status"]
    ArticleMutations --> TempFiles["Manage temporary attachments"]
    TempFiles --> Tags["Tag and untag article"]
    Tags --> Unpublish["Unpublish published article"]
    Unpublish --> Cleanup["Archive created articles"]
```

The numbered sequence is:

| Order | Operation | Main contract |
| ---: | --- | --- |
| 1 | Create folder | A root folder has an identifier, folder type, requested name, and no parent. |
| 2 | Create draft article | A new article belongs to a folder and starts in `DRAFT` status. |
| 3 | Get root folders | Root folder filtering returns non-empty, timestamped folder records. |
| 5 | Get folder tree | The folder tree contains folder-only nodes and an existing root folder. |
| 6 | Get article tree | The article tree contains article-only nodes with identifiers. |
| 7 | Get item by identifier | Folder and article lookups preserve identity, type, and name. |
| 8 | Upload and download attachment | A permanent attachment can be uploaded and downloaded with the same size. |
| 9 | Rename folder | A folder keeps its identifier while its name changes. |
| 10 | Move folder | A folder keeps its identifier and receives the requested parent. |
| 11 | Update article | Name, content, and summary are changed and `updatedAt` advances. |
| 12 | Publish article | A draft becomes `PUBLISHED`. |
| 13 | Archive article | An article becomes `ARCHIVED` and appears in archived results. |
| 14 | Unarchive article | An archived article is restored under a supplied folder. |
| 15 | Delete temporary attachment | A temporary upload can be removed before it is linked. |
| 16 | Link temporary attachment | An uploaded temporary file can be attached to an article and downloaded. |
| 17 | Delete article attachment | The deleted attachment no longer appears on the article. |
| 18 | Delete folder | Folder deletion is requested with child-article archiving enabled. |
| 19 | Tag and untag article | Tag assignment and removal are persisted and reflected in subtree queries. |
| 20 | Unpublish article | A published article returns to `DRAFT` and is discoverable as a draft. |

There is no order 4 in the source class. The gap does not represent a documented operation; the later tests continue with the explicitly assigned order values.

## Core Domain Model

### Knowledgebase Items

Folders and articles are represented by `KnowledgeBaseItem`. The `type` field distinguishes the two kinds of node:

- `FOLDER` identifies an organizational container.
- `ARTICLE` identifies readable knowledge content.

Both kinds expose an identifier, name, parent identifier, and timestamps. Articles additionally expose content, summary, status, author, attachments, and tags.

Root folders are identified by a `null` `parentId`. Articles created by the suite use a folder identifier as their parent. Moving a folder changes its parent without changing its identifier.

### Article Statuses

The tested article state transitions are:

```mermaid
stateDiagram-v2
    [*] --> DRAFT: create article
    DRAFT --> PUBLISHED: publish
    PUBLISHED --> DRAFT: unpublish
    DRAFT --> ARCHIVED: archive
    PUBLISHED --> ARCHIVED: archive
    ARCHIVED --> DRAFT: unarchive into folder
```

The suite verifies both the mutation response and, where relevant, a subsequent read. Publishing must set `PUBLISHED` and a non-blank publication timestamp. Unpublishing must persist `DRAFT`. Archiving must make the article discoverable through archived-article retrieval. Unarchiving must remove the archived status and assign the supplied folder as the parent.

### Authors and Timestamps

A newly created article must include an author with a non-blank identifier and email. Folder and article records are expected to expose non-blank creation and update timestamps where the test checks them. Article updates and lifecycle changes must produce a non-blank updated timestamp; the field update test explicitly verifies that it changes.

### Attachments

The suite distinguishes permanent article attachments from temporary attachments:

- A permanent attachment upload request is created for an article, then the returned upload URL is used to upload the file.
- A temporary attachment is created independently, uploaded, and later linked to an article.
- Temporary attachments can be deleted before linking.
- An attachment download URL is obtained from the attachment identifier.
- The downloaded byte count must equal the generated input file size.

Attachment metadata is part of the contract. The returned file name, content type, file size, identifier, and creation date are checked. Dates are interpreted in UTC, and successful attachment creation is expected to occur on the current UTC date.

```mermaid
sequenceDiagram
    participant Test as Knowledgebase Test
    participant API as KnowledgeBaseApi
    participant Store as Attachment Storage
    Test->>API: Create upload URL
    API-->>Test: Attachment metadata and upload URL
    Test->>Store: Upload file to URL
    Test->>API: Request download URL
    API-->>Test: Download URL
    Test->>Store: Download file
    Store-->>Test: File bytes
    Test->>Test: Compare downloaded size with input size
```

### Tags

The tag test creates an idempotent tag with the key `QA_KB_ARTICLE_TAG` for entity type `KNOWLEDGE_ARTICLE`. It then verifies that:

1. Adding the tag returns the article with the tag.
2. A subsequent item read still contains the tag.
3. An unfiltered tag query contains the tag.
4. A folder-scoped tag query contains the tag when the tagged article is in that folder's subtree.
5. Removing the tag updates both the mutation response and a subsequent item read.
6. Attempting to add an unknown tag produces GraphQL errors rather than silently succeeding.

The initial article-creation test contains commented-out tag setup and attachment code. The active tag behavior is exercised by the dedicated order-19 test.

## Read Behavior

The read tests establish the minimum shape and filtering guarantees expected by callers:

- Root-folder filtering returns at least one folder, and every result has a non-blank identifier and name, `FOLDER` type, and `null` parent.
- Folder-tree retrieval returns only folders and includes a known root folder.
- Article-tree retrieval returns only articles with non-blank identifiers.
- Item lookup works for both folders and articles and preserves the expected identifier, type, and name.
- Archived-article retrieval includes an article immediately after it is archived.
- Draft retrieval can discover an article after it is unpublished.

These checks also make later mutation tests resilient to the initial environment: most tests select an existing root folder or article through helper methods rather than relying on a hard-coded identifier.

## Mutation Behavior

### Folder Operations

`createFolder` creates a root folder when its parent argument is `null`. `renameFolder` changes only the name from the test's perspective. `moveToFolder` assigns a new parent folder and is tested with a newly created parent and child so the operation does not depend on two pre-existing root folders.

Folder deletion is invoked with an input that requests child-article archiving. The test checks the boolean success result, while the input name documents the intended safety behavior: deleting a folder archives its articles rather than leaving them active in the removed hierarchy.

### Article Operations

`createArticle` receives generated draft content, summary, and name plus a folder identifier. The response must preserve those values and start in `DRAFT` status with no publication timestamp.

`updateArticle` changes the article fields while retaining the existing parent folder. The response must preserve the article identifier, apply the requested values, and update its modification timestamp.

Publish, unpublish, archive, and unarchive operations are stateful. The tests validate status values and then perform reads to ensure the state is persisted beyond the immediate mutation response.

### Attachment Operations

Permanent attachment creation returns a payload containing both attachment metadata and an upload URL. Temporary attachment creation returns a temporary attachment object with its own upload URL. Successful mutation payloads must have no user errors. Deletion returns a `MutationDeletePayload` whose deleted identifier matches the requested attachment identifier.

Linking a deleted temporary attachment is expected to produce an empty result and must not add the deleted file to the article. Linking a valid temporary attachment must make it visible on a refetched article.

## Data Flow and Assertions

```mermaid
flowchart TD
    Input["Generated test input"] --> Mutation["Knowledgebase mutation"]
    Mutation --> Response["Mutation response"]
    Response --> Immediate["Validate identifier, type, status, and fields"]
    Response --> FollowUp["Follow-up read"]
    FollowUp --> Persisted["Validate persisted state"]
    Input --> Binary["Generated attachment file"]
    Binary --> Upload["Upload URL"]
    Upload --> Download["Download URL"]
    Download --> Size["Compare byte count"]
```

Assertions are generally layered:

1. The response is non-null and contains a non-blank identifier.
2. The response has the expected item type or article status.
3. Requested names, content, summaries, parent identifiers, and metadata are preserved.
4. A follow-up query confirms persistence when the operation changes stored state.
5. Error paths verify user errors or GraphQL errors where failure is expected.

## Test Data and Isolation

Generated names and files are supplied by static methods from `KnowledgeBaseGenerator`. This avoids collisions between runs and provides attachment metadata that can be compared deterministically.

The test keeps identifiers for articles created by the tag and unpublish tests in `createdArticleIds`. The `@AfterAll` method attempts to archive each of those articles. Cleanup is deliberately best effort: exceptions and assertion failures during cleanup are ignored so that cleanup cannot mask the result of a failed test.

Earlier tests mutate existing environment data, including renaming a root folder, archiving an existing article, and deleting a root folder. Consequently, the suite is intended for a test environment where those mutations are acceptable. The class comment explicitly describes the suite as changing real data in place.

## Failure Interpretation

Common failure categories map to distinct contract violations:

| Failure symptom | Likely contract violation |
| --- | --- |
| Missing root folder or article | Test data is absent, filtering is incorrect, or the environment is not provisioned. |
| Wrong item type | Folder and article projections are mixed or the API mapping is incorrect. |
| Blank author or timestamp | The response projection omits required metadata. |
| Status does not change | Article lifecycle mutation was rejected or not persisted. |
| Attachment metadata mismatch | Upload initialization did not retain the requested file metadata. |
| Downloaded size differs | Upload, storage, download, or content-type handling is incorrect. |
| Deleted attachment remains listed | Article attachment associations were not removed. |
| Unknown tag produces no error | Tag validation is too permissive or the mutation hides a failure. |
| Mutation response is correct but follow-up read is stale | The write path and read path are inconsistent, or persistence is delayed beyond the test contract. |

## Maintenance Guidance

When changing the Knowledgebase API or its DTOs, update the affected assertions and the corresponding generated inputs together. Preserve the ordered setup where a test depends on data created earlier. When adding a new lifecycle transition, test both the immediate mutation response and a subsequent read. For attachment changes, retain the end-to-end upload and download check so metadata correctness is not mistaken for binary transfer correctness.

Keep source references pointed to the versioned OpenFrame OSS Library file above. This repository runs the test service, but the `KnowledgeBaseTest` implementation and its supporting test-service APIs belong to the OpenFrame OSS Library artifact.
