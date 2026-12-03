# Openframe Test Service Core

## Purpose

Openframe Test Service Core is the shared Java test-support module used by the tenant's `openframe-test` service. It provides reusable contracts, API models, browser page objects, test orchestration, integration helpers, and domain-focused test suites for validating OpenFrame workflows.

The module is supplied through the pinned Maven dependency:

- **Artifact:** `com.openframe.oss:openframe-test-service-core`
- **Version:** `7.0.11`
- **Source Package:** `com.openframe.test`
- **Indexed Components:** 155
- **Repository Path:** `openframe-oss-lib/openframe-test-service-core/src/main/java/com/openframe/test`

The module is test infrastructure rather than a production service. It coordinates test execution and represents external API, GraphQL, UI, authentication, database, Slack, and tenant-domain contracts.

## Architecture Overview

Openframe Test Service Core is organized into reusable support layers and domain-specific test suites.

```mermaid
flowchart TD
    Runner["Test Runner"] --> Support["Shared Test Support"]
    Support --> Auth["Authentication Flows"]
    Support --> ApiModels["API and GraphQL DTOs"]
    Support --> Database["Database Collection Helpers"]
    Support --> Http["HTTP and Integration Helpers"]
    Support --> Ui["UI Page Objects"]
    Support --> Reporting["Slack Integration"]
    Runner --> Suites["Domain Test Suites"]
    Suites --> ApiModels
    Suites --> Auth
    Suites --> Database
    Suites --> Ui
    Suites --> Reporting
    Suites --> OpenFrame["OpenFrame Tenant Services"]
```

The shared support layers provide common test capabilities, while the domain suites validate specific tenant-facing workflows.

## Test Execution Flow

```mermaid
sequenceDiagram
    participant Runner as Test Runner
    participant Support as Test Support
    participant Auth as Auth Flow
    participant Api as API Client
    participant System as OpenFrame Services
    participant Report as Report Listener

    Runner->>Support: Initialize configuration and fixtures
    Runner->>Auth: Establish test authentication
    Auth->>System: Authenticate against tenant services
    System-->>Auth: Return session or token data
    Runner->>Api: Execute domain test operations
    Api->>System: Send API or GraphQL requests
    System-->>Api: Return test data and results
    Api-->>Runner: Provide assertions and outcomes
    Runner->>Report: Publish execution results
```

## Core Component Documentation

The module structure contains the following documented component areas.

| Component Area | Responsibility |
| --- | --- |
| **Auth Flow** | Models reusable OAuth authentication flows for OSS and SaaS authorization topologies. |
| **Db Collections** | Provides MongoDB collection facades for organization and tenant test data. |
| **AI DTO** | Defines transport models for AI dialog context, choices, messages, and ownership. |
| **Assignment DTO** | Represents assignment targets and cursor-based assignment results. |
| **Device DTO** | Models managed devices, connection state, installed agents, and device filters. |
| **Fleet DTO** | Represents fleet software, vulnerabilities, and users. |
| **Execution DTO** | Models script executions, schedule runs, and execution result edges. |
| **External Device DTO** | Represents device and tag responses from the External API. |
| **External Ticket DTO** | Models external ticket responses, attachments, ownership, and lifecycle data. |
| **External Tool DTO** | Represents external tool URLs, API keys, and credentials. |
| **Invitation DTO** | Models paginated tenant invitation responses. |
| **Knowledgebase DTO** | Provides knowledge-base author, image, and tag entity models. |
| **Log DTO** | Represents organization filter options used by log-related tests. |
| **Notification DTO** | Models cursor-based notification result edges. |
| **Packagesearch DTO** | Represents package-search result edges and pagination cursors. |
| **Remoteaccess DTO** | Models remote-access request edges and technician information. |
| **Schedule DTO** | Represents schedule device criteria and script schedule edges. |
| **Script DTO** | Models script creation, execution, scheduling, assignments, and history. |
| **Software DTO** | Represents software inventory, installation, vulnerability, and summary data. |
| **Softwareaction DTO** | Models software-action execution result edges. |
| **Tenant DTO** | Defines tenant plan and tenant status enumerations. |
| **Ticket DTO** | Provides ticket, dialog, owner, attachment, status, and usage models. |
| **Timetracking DTO** | Represents cursor-paginated time-entry results. |
| **Helpers** | Supplies Rest Assured retry and rate-limit handling for integration tests. |
| **Slack Integration** | Aggregates JUnit outcomes and publishes test reports to Slack or logs. |
| **Test Runner** | Discovers, filters, executes, and reports JUnit test plans. |
| **UI Pages** | Provides Playwright page objects for authentication, devices, remote access, monitoring, scripts, and schedules. |
| **UI Login Flow** | Orchestrates the browser-based OpenFrame SSO login workflow. |

## Domain Test Suites

The `core-tests` area contains 38 indexed components organized into domain-focused test groups:

- Policy management
- Device management
- User and authentication workflows
- Organization and onboarding
- AI and knowledge-base workflows
- Frontend and integrated-tool workflows
- Logs and notifications
- Assignments and dialogs
- Package and software management
- Remote access
- Script scheduling and execution
- Tickets and time tracking
- API and statistics validation

Additional suites cover Fae AI workflows, Mingo AI workflows, and External API behavior.

## Module Boundaries

Openframe Test Service Core does not own production business logic, database schemas, gateway routing, or service deployment. Instead, it consumes the tenant's exposed APIs and UI behavior through reusable test abstractions.

Its primary boundaries are:

1. **Authentication boundary** — establishes test sessions and OAuth credentials.
2. **API boundary** — serializes and deserializes GraphQL and REST payloads.
3. **Persistence-observation boundary** — reads selected MongoDB collections for independent verification.
4. **Browser boundary** — drives the OpenFrame UI through Playwright page objects.
5. **Execution boundary** — runs JUnit plans and coordinates listeners.
6. **Reporting boundary** — publishes aggregated results to Slack or application logs.