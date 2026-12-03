# Ai And Knowledgebase Tests

## Purpose

The Ai And Knowledgebase Tests module is an end-to-end test grouping in `openframe-test-service-core`. It validates tenant-wide and organization-specific AI settings, AI provider configuration, knowledge base content management, attachments, tags, and article lifecycle behavior through the test service APIs.

The module is implemented by two ordered JUnit 5 suites:

- [`Ai Settings Tests`](ai-and-knowledgebase-tests/ai-settings-tests/ai-settings-tests.md) validates assistant configuration, organization overrides, guardrails, supported models, provider connectivity checks, and conditional configuration persistence.
- [`Knowledge Base Tests`](ai-and-knowledgebase-tests/knowledge-base-tests/knowledge-base-tests.md) validates folders, articles, attachments, tags, article status transitions, and cleanup behavior.

The suites are library-owned code from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/AiSettingsTest.java) and [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/KnowledgeBaseTest.java). This repository runs them through its `openframe-test` service.

## Architecture Overview

The module is an API-level validation layer rather than a unit-test library. Each suite uses domain-specific API facades, DTOs, generators, assertions, and ordered state transitions.

```mermaid
flowchart LR
    Runner["OpenFrame Test Service"] --> Suites["Ai And Knowledgebase Tests"]
    Suites --> Ai["AI Settings Suite"]
    Suites --> Kb["Knowledge Base Suite"]
    Ai --> AiApi["AiSettingsApi and OrganizationApi"]
    Kb --> KbApi["KnowledgeBaseApi, AttachmentApi, and TagApi"]
    AiApi --> Platform["OpenFrame APIs and persistence"]
    KbApi --> Platform
    Ai --> Cleanup["Ordered assertions and cleanup"]
    Kb --> Cleanup
```

## Test Boundaries

| Area | Primary coverage | State model |
| --- | --- | --- |
| AI settings | Tenant assistant configs, client views, organization AI overrides, quick actions, guardrails, supported models, provider configuration | Reads baseline state, applies reversible mutations, then resets created organization data |
| Knowledge base | Folder and article CRUD, trees, publication lifecycle, attachments, temporary uploads, tags | Creates or mutates test data in order and performs best-effort article archival afterward |

Both suites are tagged with JUnit feature-oriented metadata where appropriate. The AI suite is additionally tagged `saas` and `ai-settings`; the Knowledge Base suite is tagged `saas` for its service-facing cases.

## Shared Execution Model

The tests use ordered execution because later cases deliberately consume state established by earlier cases. Assumptions prevent misleading failures when a prerequisite setup test did not produce the required object.

```mermaid
flowchart TD
    Start["Start ordered suite"] --> Setup["Create or read prerequisite state"]
    Setup --> Exercise["Call domain API facade"]
    Exercise --> Assert["Assert response and persisted state"]
    Assert --> Next["Run next ordered case"]
    Next --> Exercise
    Assert --> Cleanup["Reset or archive test state"]
    Cleanup --> Finish["Finish suite"]
```

## Component Relationships

- `AiSettingsTest` uses `AiSettingsApi` for AI configuration operations and `OrganizationApi` plus `OrganizationGenerator` for an isolated organization.
- `KnowledgeBaseTest` uses `KnowledgeBaseApi` for knowledge base operations, `AttachmentApi` for binary transfer, and `TagApi` for tag creation.
- Both suites use DTOs as contract assertions: returned identifiers, enums, timestamps, inheritance flags, user errors, and nested objects are checked rather than only checking HTTP-level success.
- Both suites use generated or run-scoped names to reduce collisions during repeated execution.

## Data Safety and Cleanup

The AI suite creates a throwaway organization, modifies its client view, client AI configuration, and guardrails, and archives the organization in an `@AfterAll` method. Cleanup uses raw reset/archive operations so it can still run when a normal assertion has already failed.

The Knowledge Base suite creates temporary articles and records their identifiers. Its `@AfterAll` method attempts to archive those articles and deliberately ignores cleanup exceptions so cleanup cannot mask the original test failure. Some cases also mutate existing folders and articles in place; those cases therefore require an environment where such shared test data is acceptable.

## Dependency and Delivery Context

This module is part of the repository's Maven-published test artifact `com.openframe:openframe-test` at version `1.0.0-SNAPSHOT`. The test implementation itself is supplied by the pinned upstream dependency `com.openframe.oss:openframe-test-service-core` version `7.0.11` from OpenFrame OSS Library.

At runtime, the repository's test service is deployed as the `openframe-test` service. The test suites exercise the configured OpenFrame APIs and persistence services; they do not define those APIs themselves.

## Operational Considerations

1. Run the AI suite with a tenant whose assistant configuration and supported model catalog are available.
2. The AI configuration save test is conditional: it runs only for a pipeline-registered tenant and only when no tenant API key must be round-tripped.
3. The Knowledge Base suite requires at least one usable root folder and article for several read and mutation cases.
4. Attachment tests require upload and download URLs that are reachable from the test runtime.
5. Because the suites are ordered, an isolated test method run may need pre-existing data or may be skipped by assumptions.

## Source Components

The documented source components are:

- `AiSettingsTest::AiSettingsTest`, from OpenFrame OSS Library.
- `KnowledgeBaseTest::KnowledgeBaseTest`, from OpenFrame OSS Library.

See [Ai Settings Tests](ai-and-knowledgebase-tests/ai-settings-tests/ai-settings-tests.md) and [Knowledge Base Tests](ai-and-knowledgebase-tests/knowledge-base-tests/knowledge-base-tests.md) for method-level behavior, state transitions, and assertions. No additional repository-local implementation is inferred from these two source files.
