# Core Feature Tests

## Purpose

The Core Feature Tests module is the end-to-end validation suite for the OpenFrame tenant platform. It is implemented by the `com.openframe.oss:openframe-test-service-core:7.0.11` library and executed by the repository's `openframe-test` service.

The module validates tenant-facing behavior through public API and GraphQL contracts rather than production implementation details. Coverage includes:

- Device inventory, lifecycle, logs, and tags
- Fleet policy management and compliance evaluation
- User authentication, invitations, onboarding, and organization workflows
- AI settings, dialogs, and knowledge-base operations
- Software inventory, package search, bundles, and integrated tools
- Script execution, scheduling, targeting, and execution history
- Remote-access policies and session lifecycle
- Notifications, frontend support, logs, and operational statistics
- Assignments, tickets, time tracking, and package operations
- API keys and owner-registration workflows

The module is located in the upstream test-service source under `openframe-test-service-core/src/main/java/com/openframe/test`. This tenant repository provides the service application that runs the tests and supplies the deployed environment and supporting infrastructure.

## Architecture Overview

Core Feature Tests use a layered integration-test architecture. JUnit test classes orchestrate scenarios, shared fixtures create tenant-scoped state, domain-specific API clients invoke the deployed services, and assertions validate response contracts and persisted outcomes.

```mermaid
flowchart TD
    Runner["JUnit 5 Test Runner"] --> Suite["Core Feature Tests"]
    Suite --> Fixtures["Shared Fixtures and Test Context"]
    Suite --> Clients["Domain API Clients"]
    Suite --> Assertions["AssertJ Assertions and JUnit Assumptions"]
    Clients --> Gateway["OpenFrame Gateway"]
    Gateway --> APIs["Tenant API and GraphQL Services"]
    APIs --> Mongo["MongoDB Persistence"]
    APIs --> Redis["Redis State"]
    APIs --> Fleet["Fleet MDM and Device Services"]
    APIs --> Mesh["MeshCentral Remote Access"]
    Suite --> Cleanup["Ordered Cleanup and State Restoration"]
    Fixtures --> Cleanup
```

## Test Organization

The module is organized by product capability. Most test groups extend shared base-test infrastructure, use ordered JUnit scenarios, and preserve test-owned state for later assertions and cleanup. Environment-dependent tests use assumptions to skip safely when required tenant, device, or external-service prerequisites are unavailable.

```mermaid
flowchart LR
    Core["Core Feature Tests"] --> Identity["Identity and Tenant Workflows"]
    Core --> Devices["Device and Fleet Workflows"]
    Core --> Automation["Scripts and Schedules"]
    Core --> Software["Software and Tool Workflows"]
    Core --> Support["Support and Collaboration"]
    Core --> Platform["Platform and Operational Features"]
    Identity --> UserAuth["User and Auth Tests"]
    Identity --> Onboarding["Onboarding and Invitations Tests"]
    Devices --> DeviceMgmt["Device Management Tests"]
    Devices --> Policies["Policy Management Tests"]
    Automation --> ScriptSchedule["Script and Schedule Tests"]
    Software --> SoftwareTools["Software and Tools Tests"]
    Support --> Tickets["Tickets and Timetracking Tests"]
    Support --> Remote["Remote Access Tests"]
    Platform --> Notifications["Notification and Frontend Tests"]
    Platform --> Logs["Logs and Stats Tests"]
```

## Core Components Documentation

- [Policy Management Tests](policy-management-tests.md) — validates policy creation, assignment, deletion, triggering, and compliance aggregation.
- [Device Management Tests](device-management-tests.md) — covers device inventory, telemetry, logs, tags, cleanup, and lifecycle behavior.
- [User and Auth Tests](user-and-auth-tests.md) — validates authentication tokens, password resets, invitations, user lifecycle, and tenant ownership.
- [AI and Knowledgebase Tests](ai-and-knowledgebase-tests.md) — covers AI settings, assistant dialogs, and knowledge-base workflows.
- [Software and Tools Tests](software-and-tools-tests.md) — validates software inventory, bundles, action history, package operations, and integrated tools.
- [Script and Schedule Tests](script-and-schedule-tests.md) — covers script authoring, execution, scheduling, device targeting, and execution history.
- [Remote Access Tests](remote-access-tests.md) — validates remote-access policy resolution and remote-session lifecycle behavior.
  - [Remote Access Policy Tests](remote_access_policy_tests/remote_access_policy_tests.md)
  - [Remote Access Session Tests](remote_access_session_tests/remote_access_session_tests.md)
- [Notification and Frontend Tests](notification-and-frontend-tests.md) — covers notifications, unread state, feature flags, and frontend activity events.
- [Onboarding and Invitations Tests](onboarding-and-invitations-tests.md) — validates onboarding progress and invitation-driven user workflows.
  - [Onboarding Tests](onboarding-and-invitations-tests/onboarding-tests/onboarding-tests.md)
  - [Invitation Tests](onboarding-and-invitations-tests/invitation-tests/invitation-tests.md)
- [Logs and Stats Tests](logs-and-stats-tests.md) — validates log retrieval and provides operational fleet-statistics coverage.
- [Assignment and Package Tests](assignment-and-package-tests.md) — covers assignment lifecycle and package-catalog search behavior.
- [Tickets and Timetracking Tests](tickets-and-timetracking-tests.md) — validates ticket lifecycle operations and employee time tracking.
- [Miscellaneous Core Feature Tests](miscellaneous-core-feature-tests.md) — covers API keys, organization management, owner registration, and negative registration cases.
  - [API Key Tests](api_keys_tests.md)
  - [Organization Tests](organization_tests.md)
  - [Owner Registration Tests](owner_registration_tests.md)
  - [Negative Registration Tests](negative_registration_tests.md)

## Related Core Components

The test suite depends on shared test infrastructure and DTOs supplied by the OpenFrame OSS Library:

- `auth-flow`, `test-runner-core`, and `test-helpers` provide common execution and authentication support.
- Domain DTO groups provide request and response contracts for devices, tickets, software, scripts, schedules, remote access, notifications, and tenant management.
- API clients and fixture utilities provide the integration boundary used by the feature tests.
- Database and external-service helpers support validation against MongoDB, Redis, Fleet MDM, and MeshCentral state.

The tenant service application is defined under `openframe/services/openframe-test`, while the reusable test components are published in the `com.openframe.oss:openframe-test-service-core` artifact.