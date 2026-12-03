# Openframe Test Service Core

## Purpose

Openframe Test Service Core is the reusable Java test-support module for OpenFrame integration, API, UI, and end-to-end validation. It is supplied by the `com.openframe.oss:openframe-test-service-core` Maven dependency at version `7.0.11` and runs through the repository's OpenFrame test service.

The module provides:

- Authentication and tenant setup flows.
- API and database test helpers.
- Jackson-compatible DTOs for OpenFrame and external API responses.
- Playwright page objects and browser login flows.
- JUnit test discovery, execution, and reporting.
- Core feature, AI, external API, and administrator test suites.
- Slack reporting and resilient HTTP retry filters.

The source represented by this module is located under:

```text
openframe-oss-lib/openframe-test-service-core/src/main/java/com/openframe/test
```

Openframe Test Service Core contains **155 components** organized into test infrastructure, data-transfer models, UI support, and executable test suites.

## Architecture Overview

The module follows a layered test-service architecture. Shared infrastructure and DTOs support higher-level API and UI flows, while test suites orchestrate scenarios against deployed OpenFrame services.

```mermaid
flowchart TD
    TestRunner["Test Runner Core"] --> TestSuites["Integration and End-to-End Test Suites"]
    TestSuites --> ApiFlows["API and Database Flows"]
    TestSuites --> UiFlows["Playwright UI Flows"]
    ApiFlows --> Auth["Authentication and Tenant Setup"]
    ApiFlows --> Dtos["Request and Response DTOs"]
    ApiFlows --> Helpers["Database and HTTP Test Helpers"]
    UiFlows --> Pages["UI Page Objects"]
    UiFlows --> Login["UI Login Flow"]
    TestSuites --> Reporting["Slack Integration"]
    TestRunner --> Reporting
```

## Test Execution Flow

```mermaid
sequenceDiagram
    participant Runner as Test Runner Core
    participant Suite as Test Suite
    participant Auth as Auth Flow
    participant Api as OpenFrame API
    participant Report as Slack Integration

    Runner->>Suite: Discover and execute tests
    Suite->>Auth: Establish authenticated context
    Auth->>Api: Request authentication and tenant data
    Api-->>Auth: Return tokens and setup state
    Auth-->>Suite: Provide test context
    Suite->>Api: Execute feature scenario
    Api-->>Suite: Return response data
    Suite->>Report: Publish test outcome
```

## Repository Structure

| Area | Source Location | Components | Role |
| --- | --- | ---: | --- |
| Authentication and database support | `com/openframe/test/api` and related packages | 7 | Authenticates test flows and reads tenant-scoped data. |
| DTOs | `com/openframe/test/data/dto` | 66 | Models API, GraphQL, external API, tenant, device, ticket, software, and execution data. |
| Test helpers | `com/openframe/test` support packages | 2 | Provides resilient Rest Assured filters for rate limits and transient gateway failures. |
| Slack integration | `com/openframe/test/listener` | 2 | Collects JUnit outcomes and sends consolidated reports. |
| UI pages and login | `com/openframe/test/pages` | 12 | Encapsulates Playwright selectors, navigation, authentication, and browser actions. |
| Test runner | `com/openframe/test/runner` | 3 | Discovers, filters, and executes JUnit Platform test plans. |
| Test suites | `com/openframe/test/tests` | 63 | Validates core features, AI behavior, external APIs, and administrator workflows. |

## Core Components Documentation

### Test Infrastructure

- **Auth Flow** — Provides a common authentication lifecycle for OSS tenant and SaaS authorization flows.
- **Db Collections** — Provides MongoDB lookup helpers for organizations and tenants.
- **Test Helpers** — Adds retry and pacing behavior for HTTP `429`, `502`, and `504` responses.
- **Slack Integration** — Collects JUnit results and delivers reports through Slack Web API, webhooks, or application logs.
- **Test Runner Core** — Configures JUnit discovery, tag filtering, concurrent execution, and test inventory.

### Data-Transfer Objects

- **AI DTO** — Models AI conversations, contextual references, assistant ownership, and paginated dialog results.
- **Assignment DTO** — Represents assignment targets and cursor-based assignment edges.
- **Device DTO** — Models devices, connection status, installed agents, tags, and filter options.
- **Execution DTO** — Represents schedule runs and script-execution connection edges.
- **External Device DTO** — Models device-tag responses and tag-filter items from the External API.
- **External Ticket DTO** — Represents ticket status counts, attachments, and owners.
- **External Tool DTO** — Models tool URLs, API keys, and combined credentials.
- **Fleet DTO** — Represents Fleet software, vulnerabilities, and users.
- **Invitation DTO** — Models paginated invitation responses.
- **Knowledgebase DTO** — Represents authors, images, and tag entity types for knowledge-base data.
- **Log DTO** — Provides organization filter options for log-related flows.
- **Notification DTO** — Represents notification connection edges and pagination cursors.
- **Packagesearch DTO** — Models package-search result edges and cursors.
- **Remoteaccess DTO** — Represents remote-access request edges and technician information.
- **Schedule DTO** — Models schedule device criteria and script-schedule edges.
- **Script DTO** — Represents script requests, schedules, assignments, execution history, and authors.
- **Software DTO** — Models software, installed software, vulnerabilities, and vulnerability summaries.
- **Softwareaction DTO** — Represents software-action execution edges and progress data.
- **Tenant DTO** — Defines tenant plan and tenant status enumerations.
- **Ticket DTO** — Models ticket attachments, images, ownership, machines, users, statuses, and AI usage.
- **Timetracking DTO** — Represents time-entry connection edges.

### UI and Browser Support

- **UI Pages** — Provides Playwright page objects for authentication, devices, monitoring, scripts, remote access, and file management.
- **UI Login Flow** — Orchestrates browser authentication and returns a ready-to-use navigation context.

### Test Suites

- **Admin and Org Tests** — Validates administrator fixtures, organization lifecycle behavior, and owner-registration boundaries.
- **AI Tests** — Validates Fae and Mingo assistant behavior using API responses and independent state verification.
- **Core Feature Tests** — Covers devices, policies, users, AI, knowledge base, software, scripts, schedules, remote access, notifications, assignments, tickets, and time tracking.
- **External API Tests** — Verifies API-key authentication, resource lifecycles, pagination, filtering, validation, and cleanup behavior.

## Module Boundaries

Openframe Test Service Core is a test-support library rather than a production application. It does not own the deployed OpenFrame APIs, persistence services, gateway routes, or frontend implementation. Instead, it supplies reusable test abstractions and executable test suites that interact with those systems.

The repository provides the runtime service and deployment environment that consume the library. The reusable module itself is maintained in the `openframe-oss-lib` source tree represented by the module path above.