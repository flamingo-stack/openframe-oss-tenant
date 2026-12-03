# Core Tests

## Purpose

The **Core Tests** module is the central integration-test grouping for the OpenFrame test service. It validates tenant-facing workflows through public APIs, shared test fixtures, domain-specific DTOs, and asynchronous service behavior rather than testing isolated implementation classes.

The module is supplied by the pinned `com.openframe.oss:openframe-test-service-core` artifact at version `7.0.11`. It is consumed by this repository's `openframe-test` service.

The module contains 38 indexed components organized into 13 functional test areas covering authentication, onboarding, devices, policies, packages, scripts, remote access, tickets, notifications, AI, frontend integrations, and API statistics.

## Module Location

The Core Tests documentation is represented in the test-service structure at:

`openframe-oss-lib/openframe-test-service-core/src/main/java/com/openframe/test`

The executable test implementations are maintained in the OpenFrame OSS Library, while this repository provides the service and deployment context in which they run.

## Architecture Overview

```mermaid
flowchart TD
    Runner["JUnit 5 Test Runner"] --> Base["Shared BaseTest Context"]
    Base --> Fixtures["Tenant Fixtures and Test Helpers"]
    Base --> ApiClients["Domain API Clients"]
    ApiClients --> GraphQL["OpenFrame GraphQL and API Surfaces"]
    GraphQL --> Services["Tenant Services and Data Stores"]
    Services --> Results["Assertions, Cleanup, and Test Reports"]
    Fixtures --> Results
```

Core Tests use a layered execution model:

1. The test runner starts an ordered or independently selectable test suite.
2. Shared test infrastructure establishes authentication, tenant context, fixtures, and cleanup behavior.
3. Domain-specific API clients create or query test data.
4. Tests verify API responses and, where appropriate, persisted or asynchronous results.
5. Test-owned resources are removed or restored after execution.

## Test Area Architecture

```mermaid
flowchart LR
    Core["Core Tests"] --> Identity["Identity and Tenant Lifecycle"]
    Core --> Device["Device and Fleet Management"]
    Core --> Automation["Scripts, Packages, and Remote Access"]
    Core --> Collaboration["Tickets, Dialogs, Notifications, and Knowledge Base"]
    Core --> Platform["Frontend, API, Statistics, and Integration Checks"]
    Identity --> Auth["User and Auth Tests"]
    Identity --> Org["Organization and Onboarding Tests"]
    Device --> DeviceTests["Device Management Tests"]
    Device --> Policy["Policy Management Tests"]
    Automation --> Script["Script Scheduling and Execution Tests"]
    Automation --> Package["Package and Software Tests"]
    Automation --> Remote["Remote Access Tests"]
    Collaboration --> Ticket["Tickets and Timetracking Tests"]
    Collaboration --> Knowledge["AI and Knowledgebase Tests"]
    Collaboration --> Dialog["Assignments and Dialogs Tests"]
    Collaboration --> Logs["Logs and Notifications Tests"]
    Platform --> Frontend["Integration and Frontend Tests"]
    Platform --> Api["API and Stats Tests"]
```

## Core Components Documentation

- [Policy Management Tests](policy-management-tests/policy-management-tests.md) — Validates policy creation, assignment, deletion, targeting, and compliance aggregation.
- [Device Management Tests](device-management-tests/device-management-tests.md) — Covers device discovery, metadata, logs, tags, Fleet and Mesh integrations, cleanup, and removal.
- [User and Auth Tests](user-and-auth-tests/user-and-auth-tests.md) — Verifies users, authentication tokens, invitations, password recovery, and tenant ownership.
- [Organization and Onboarding Tests](organization-and-onboarding-tests/organization-and-onboarding-tests.md) — Tests organization lifecycle, owner registration, tenant ownership, and onboarding.
- [AI and Knowledgebase Tests](ai-and-knowledgebase-tests/ai-and-knowledgebase-tests.md) — Covers AI settings, provider configuration, knowledge-base folders, articles, attachments, tags, and article lifecycle behavior.
- [Integration and Frontend Tests](integration-and-frontend-tests/integration-and-frontend-tests.md) — Validates frontend feature flags, dashboard events, and integrated-tool queries.
- [Logs and Notifications Tests](logs-and-notifications-tests/logs-and-notifications-tests.md) — Tests log filtering and retrieval together with notification inbox, read-state, deletion, and settings behavior.
- [Assignments and Dialogs Tests](assignments-and-dialogs-tests/assignments-and-dialogs-tests.md) — Covers knowledge-base assignments and technician or client dialog workflows.
- [Package and Software Tests](package-and-software-tests/package-and-software-tests.md) — Validates package search, software inventory, software bundles, action history, execution, filtering, and pagination.
- [Remote Access Tests](remote-access-tests/remote-access-tests.md) — Tests remote-access policy resolution and request-to-session lifecycle behavior.
- [Script Scheduling and Execution Tests](script-scheduling-and-execution-tests/script-scheduling-and-execution-tests.md) — Covers script authoring, scheduling, device targeting, dispatch, and execution history.
- [Tickets and Timetracking Tests](tickets-and-timetracking-tests/tickets-and-timetracking-tests.md) — Validates ticket lifecycle operations and employee time-tracking behavior.
- [API and Stats Tests](api-and-stats-tests/api-and-stats-tests.md) — Covers API-key lifecycle behavior and the statistics collection test path.

## Execution and Dependencies

Core Tests depend on the shared test-service infrastructure for:

- Authentication and tenant context.
- API clients and DTOs.
- Test data generation and cleanup.
- Access to deployed OpenFrame services.
- Asynchronous operation polling and result verification.

The module is therefore intended for configured integration environments. Its tests exercise the deployed OpenFrame contract across service boundaries, including API, persistence, messaging, Fleet, and Mesh-related behavior where required by the individual test area.