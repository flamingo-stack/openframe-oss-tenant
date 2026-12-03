# Knowledge Base Tests

## Responsibility

The Knowledge Base Tests suite validates knowledge base folders, articles, attachments, tags, publication states, and mutation persistence. It is an ordered JUnit 5 scenario that combines `KnowledgeBaseApi`, `AttachmentApi`, and `TagApi`.

Source: [KnowledgeBaseTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/KnowledgeBaseTest.java).

## Test Data and APIs

The suite uses knowledge base generators for folder names, draft articles, attachment files, update requests, and mutation inputs. `KnowledgeBaseApi` handles folders, articles, trees, attachment metadata, temporary attachments, publication state, and tags. `AttachmentApi` performs the actual upload and download. `TagApi` creates an idempotent tag for article tagging scenarios.

## Scenario Flow

```mermaid
flowchart TD
    Folder["Create folder"] --> Article["Create draft article"]
    Article --> Reads["Read folders, trees, and items"]
    Reads --> Files["Upload, link, download, and delete attachments"]
    Files --> Mutations["Rename, move, update, publish, and archive"]
    Mutations --> Tags["Add and remove article tags"]
    Tags --> Status["Publish and unpublish an article"]
    Status --> Cleanup["Archive created articles"]
```

## Folder and Article Creation

The first test creates a root folder and verifies its identifier, folder type, name, and null parent. The next test locates a root folder and creates a draft article beneath it. It verifies the article's identity, parent, content, summary, draft status, absent publication timestamp, and populated author.

## Read Operations

The suite validates the following read views:

- Root-folder filtering returns nonblank identifiers, names, timestamps, folder types, and null parent identifiers.
- The folder tree contains only folder nodes and includes an existing root folder.
- The article tree contains only article nodes with identifiers.
- Item lookup returns matching folder and article identity, type, and name.
- Archived-article lookup returns articles that have been archived.

Several read tests deliberately use existing data, so an environment without at least one root folder or article fails with an explicit assertion rather than silently passing.

## Attachment Lifecycle

For a normal article attachment, the suite requests an upload URL, verifies attachment metadata, uploads a generated file, obtains a download URL, downloads the bytes, and compares the byte count with the generated file size.

Temporary attachments follow a separate lifecycle. The suite creates a temporary upload, uploads the file, deletes the temporary record, and verifies that linking the deleted temporary identifier returns no linked attachments and does not add the file to the article. A second scenario links a valid temporary attachment to an article, confirms that it is persisted, downloads it, and checks its size.

Deleting a linked attachment must return the deleted identifier and remove the attachment from the refetched article.

```mermaid
sequenceDiagram
    participant Test as Test Suite
    participant KB as Knowledge Base API
    participant Store as Attachment Storage
    Test->>KB: Request upload URL
    KB-->>Test: Attachment metadata and upload URL
    Test->>Store: Upload generated file
    Test->>KB: Request download URL
    KB-->>Test: Download URL
    Test->>Store: Download file
    Store-->>Test: File bytes
    Test->>Test: Compare byte count and metadata
```

## Article Mutations and Lifecycle

The suite exercises in-place mutations against existing data:

- Rename a root folder and verify the same identifier with a new name.
- Create a parent and child root folder, move the child, and verify its new parent.
- Update article name, content, and summary while preserving its parent and changing `updatedAt`.
- Publish a draft and verify `PUBLISHED` status and an updated timestamp.
- Archive an article and verify that it appears in the archived list.
- Unarchive an archived article into a selected root folder and verify that it is no longer archived and has the supplied parent.
- Delete a folder using the archive-children option and verify the operation reports success.

The suite also checks the reverse publication transition. It creates a draft article, publishes it, then unpublishes it and verifies that the article returns to `DRAFT` and is discoverable as a draft.

## Tags

A generated article receives an idempotently created `QA_KB_ARTICLE_TAG` tag for entity type `KNOWLEDGE_ARTICLE`. The suite checks that the tag is returned by the mutation, persisted on item reread, listed globally, and visible when querying tags for the containing folder subtree.

Removing the tag must be reflected both in the mutation response and in a subsequent item read. Attempting to add a run-scoped unknown tag must return GraphQL errors.

## Ordering and Cleanup

The test method order is significant. Some methods create data for later methods, while others intentionally mutate existing records. Newly created article identifiers are recorded in a static list. The `@AfterAll` hook attempts to archive those articles and ignores cleanup exceptions so that a cleanup failure does not replace the original assertion failure.

The suite does not restore every mutation made to pre-existing folders or articles. It should therefore run against a test environment where such in-place mutations are acceptable and where the service supports the expected archive and publication transitions.
