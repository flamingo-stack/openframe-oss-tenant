# Ai And Knowledgebase Tests

## Purpose

The Ai And Knowledgebase Tests module is an end-to-end test slice in the OpenFrame test service. It validates AI administration, assistant dialogs, and knowledge-base behavior through the service's test APIs. The tests run against the deployed OpenFrame environment and verify both read paths and state-changing mutations.

The module is supplied by the `com.openframe.oss:openframe-test-service-core` library from the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib). The current tenant repository consumes that library at version `7.0.11`; the source files documented here are pinned to commit `7a569d782b661df3a80986fb78063b66ec1c244b`.

## Scope and Organization

The module contains three ordered JUnit 5 suites:

- [Ai Settings](ai_settings.md) — tenant and organization AI configuration, client assistant presentation, guardrails, supported models, and provider-connection checks.
- [Dialogs](dialogs.md) — dialog naming, filtering, statistics, archival, mode changes, unread counts, message-read state, and lifecycle status.
- [Knowledge Base](knowledgebase.md) — folders, articles, publication state, attachments, temporary uploads, tags, and cleanup behavior.

All three suites extend `BaseTest` and use domain-specific API clients and DTOs. Assertions use AssertJ, while JUnit assumptions make environment-dependent cases skip safely when required tenant registration or target-device configuration is unavailable.

## Architecture Overview

The test flow crosses the deployed gateway and service APIs rather than exercising implementation classes directly. AI settings and knowledge-base operations are primarily GraphQL-backed, while attachment transfer uses upload and download URLs. Dialog tests additionally coordinate admin, client, and enrolled-agent identities.

```mermaid
flowchart LR
    Runner["JUnit 5 Test Runner"] --> Suites["Ai Settings, Dialogs, Knowledge Base"]
    Suites --> Clients["Domain API Clients"]
    Clients --> Gateway["OpenFrame Gateway"]
    Gateway --> GraphQL["GraphQL Services"]
    Gateway --> REST["REST AI Configuration"]
    Gateway --> Storage["Knowledge Base Storage and Attachments"]
    Dialogs["Dialogs Suite"] --> Identity["Admin, Client, and Agent Sessions"]
    Identity --> Gateway
    Storage --> Assertions["DTO Assertions and Cleanup"]
    GraphQL --> Assertions
    REST --> Assertions
```

## Test Lifecycle

The suites are deliberately ordered where later cases depend on state created by earlier cases. The order establishes fixtures, verifies reads, exercises mutations, and restores or archives test data.

```mermaid
flowchart TD
    Start["Start Test Suite"] --> Fixture["Create or Locate Fixture"]
    Fixture --> Read["Read and Validate Current State"]
    Read --> Mutate["Apply Configuration or Content Mutation"]
    Mutate --> Verify["Read Back and Verify Persistence"]
    Verify --> Reset["Reset, Archive, or Delete Temporary State"]
    Reset --> Finish["Finish Suite"]
```

## Sub-module Responsibilities

### Ai Settings

The Ai Settings suite covers two levels of AI configuration. It verifies tenant-wide administrator and client assistant settings, then creates a throwaway organization to test inherited values, organization overrides, partial updates, quick-action inheritance, guardrail templates, rule-level approval overrides, and reset behavior. It also reads supported provider models and tests provider connectivity with a deliberately invalid key. Saving the tenant AI configuration is restricted to a pipeline-registered tenant and avoids rewriting a secret key.

See [Ai Settings](ai_settings/ai_settings.md) for the complete scenario sequence and state model.

### Dialogs

The Dialogs suite validates administrative dialog management and client Fae conversations. It checks rename and search behavior, status statistics, archive and unarchive transitions, technician handoff through DIRECT mode, role-sensitive unread counts, marking messages read, and ON_HOLD to RESOLVED status progression. Device-dependent cases use the configured target machine and an agent session, then release the agent bearer before administrator operations continue.

See [Dialogs](dialogs/dialogs.md) for identity handling, prerequisites, and cleanup details.

### Knowledge Base

The Knowledge Base suite exercises the content hierarchy and its lifecycle. It creates folders and draft articles, reads folder and article trees, updates and moves content, publishes and unpublishes articles, archives and restores content, uploads and downloads permanent attachments, manages temporary attachments, and attaches or removes tags. Created articles are archived during final cleanup so repeated runs do not leave test content behind.

See [Knowledge Base](knowledgebase/knowledgebase.md) for the content model and mutation coverage.

## State and Dependency Relationships

```mermaid
flowchart TD
    Tenant["Tenant AI Defaults"] --> Organization["Organization AI Configuration"]
    Tenant --> Guardrails["Tenant Guardrails"]
    Guardrails --> Policy["Organization Guardrail Policy"]
    Organization --> Dialog["Client Dialog"]
    Device["Enrolled Device"] --> Dialog
    Folder["Knowledge Base Folder"] --> Article["Knowledge Base Article"]
    Article --> Attachment["Article Attachment"]
    Temp["Temporary Attachment"] --> Article
    Article --> Tag["Knowledge Base Tag"]
```

## Execution Characteristics

- Tests are tagged with `saas`, `feature`, and, where useful, `read`, `needs-device`, or `needs-registered-tenant`.
- Ordered tests retain IDs and DTOs in static fields so dependent cases can assert transitions on the same fixture.
- Assumptions prevent misleading failures when a target machine, registered tenant, or prerequisite case is unavailable.
- Cleanup is best effort where appropriate and is designed to restore tenant or organization state, archive dialogs and articles, remove temporary resources, and archive throwaway organizations.
- The suites assert API contracts through DTO fields, mutation user errors, persisted timestamps, inheritance flags, status values, and read-after-write behavior.

## Source Components

The implementation is maintained in the OpenFrame OSS Library:

- [AiSettingsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/AiSettingsTest.java)
- [DialogsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/DialogsTest.java)
- [KnowledgeBaseTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/KnowledgeBaseTest.java)
