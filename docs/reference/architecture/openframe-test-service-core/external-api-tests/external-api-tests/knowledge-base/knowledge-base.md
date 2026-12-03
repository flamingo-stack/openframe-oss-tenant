# Knowledge Base Tests

`ExternalKnowledgeBaseTest` validates the folder, article, tag, attachment, and lifecycle contracts under the External API knowledge-base surface.

## Fixture Graph

The class creates a root folder, a child folder, and an article. It then moves and updates the article, creates a unique GraphQL tag and attaches it, uploads an attachment, and exercises publish, unpublish, archive, restore, and deletion behavior.

```mermaid
flowchart TD
    Root["Root Folder"] --> Child["Sub-folder"]
    Root --> Article["Article"]
    Article --> Tag["Tenant Tag"]
    Article --> Attachment["Uploaded Attachment"]
    Article --> Published["Published State"]
    Published --> Archived["Archived State"]
```

## Folder and Article Behavior

The suite verifies root and nested folder creation, renaming, folder listing, item ordering, item reads, moving items, and rejection of moving a folder into its own descendant. Articles begin as drafts, retain API-key-derived author fields, and omit content from collection projections while returning it from single-item reads.

Article updates preserve the parent and status when those fields are not requested. Publishing stamps the first publication time. Unpublishing returns the article to draft without clearing that first-publication timestamp. Archiving and unarchiving validate the expected status transitions and folder placement.

## Tags and Attachments

A unique tag is created through the GraphQL tag API because the External API cannot create tags. The Relay global ID is converted to the raw ID expected by the External API. The suite verifies add, list across the tenant, list within a folder subtree, remove, and unknown-tag errors.

Attachment tests validate upload metadata, an HTTP upload URL, byte-for-byte download equality, and a `404` after deletion. The temporary file and attachment are removed during teardown when possible.

## Deletion and Cleanup

A non-empty folder cannot be deleted without a child action. Deleting it with `ARCHIVE` removes the folder, archives child articles, and detaches them to the root. Cleanup uses raw best-effort calls to remove attachments, archive remaining articles, delete folders, and delete the generated tag. Dependent cases use assumptions so missing earlier fixtures are reported as skips.

## Source

- [ExternalKnowledgeBaseTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalKnowledgeBaseTest.java)
