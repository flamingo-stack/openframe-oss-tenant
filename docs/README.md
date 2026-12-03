
# Project Documentation

Welcome to the documentation for **OpenFrame OSS Tenant**, the deployable service and platform repository at the heart of [OpenFrame](https://openframe.ai) ([www.flamingo.run/openframe](https://www.flamingo.run/openframe)) — the unified, AI-driven platform from [Flamingo](https://flamingo.run) that integrates multiple MSP tools into a single interface.

## 📚 Table of Contents

### Getting Started

- [Introduction](./getting-started/introduction.md) - **OpenFrame OSS Tenant** is the deployable service and platform repository at the heart of OpenFrame
- [Prerequisites](./getting-started/prerequisites.md) - OpenFrame OSS Tenant is a polyglot service repository: Java/Spring Boot microservices (built with Maven, JDK 25), a Rust client agent (built with Cargo), and Kubernetes manifests
- [Quick Start](./getting-started/quick-start.md) - OpenFrame OSS Tenant is the deployable service and platform repository for the OpenFrame multi-service environment
- [First Steps](./getting-started/first-steps.md) - This page picks up right after you have installed OpenFrame OSS Tenant, either by cloning the repository and running Maven locally or by deploying the Helm charts

### Development

- [Development Overview](./development/README.md) - The entry point for contributing to OpenFrame OSS Tenant, the deployable service and platform repository of the OpenFrame multi-service environment
- [Architecture Overview](./development/architecture/README.md) - OpenFrame OSS Tenant is the deployable service repository of the OpenFrame platform, assembling Spring Boot applications (Java 25, Spring Boot 4.1.1)
- [Contributing Guidelines](./development/contributing/guidelines.md) - Contributing guidelines for OpenFrame OSS Tenant's Spring Boot applications (API, authorization server, gateway, and more) and Rust client
- [Security](./development/security/README.md) - OpenFrame OSS Tenant assembles its security posture from three layers across the deployable services
- [Build the Client Binary (Environment Setup)](./development/setup/environment.md) - A guide to setting up a local workstation to build, run, and debug the OpenFrame OSS Tenant repository
- [Local Development](./development/setup/local-development.md) - Covers cloning OpenFrame OSS Tenant, building its Java services and Rust client, running services locally, and enabling hot reload
- [Testing](./development/testing/README.md) - OpenFrame OSS Tenant is a multi-module Maven project (Spring Boot 4.1.1, Java 25) plus a thin Rust client binary; covers where tests live and how to run them

### Reference

**Reference docs are in `./reference/architecture/`.**

- [OpenFrame OSS Tenant Overview](./reference/architecture/README.md) - Deployable service and platform repository for the OpenFrame multi-service environment
- [Ecosystem: OpenFrame OSS Tenant](./reference/architecture/ecosystem.md) - OpenFrame OSS Tenant is a service (bash, java, rust) and how it relates to the rest of the organization's repositories

Core application entry points:

- [Openframe Api Applications](./reference/architecture/openframe-api-applications/openframe-api-applications.md) - Executable entry point for the OpenFrame API service
- [Openframe Authorization Server Applications](./reference/architecture/openframe-authorization-server-applications/openframe-authorization-server-applications.md) - Executable entry point for the authorization-server service
- [Openframe Client Applications](./reference/architecture/openframe-client-applications/openframe-client-applications.md) - Spring Boot application entry point for the OpenFrame client service
- [Openframe Config Applications](./reference/architecture/openframe-config-applications/openframe-config-applications.md) - Executable entry-point module for the configuration service
- [Openframe External Api Applications](./reference/architecture/openframe-external-api-applications/openframe-external-api-applications.md) - Spring Boot entry point for the tenant's external API service
- [Openframe Gateway Applications](./reference/architecture/openframe-gateway-applications/openframe-gateway-applications.md) - Executable Spring Boot entry point for the gateway service
- [Openframe Management Applications](./reference/architecture/openframe-management-applications/openframe-management-applications.md) - Executable entry point for the management service
- [Openframe Stream Applications](./reference/architecture/openframe-stream-applications/openframe-stream-applications.md) - Executable entry point for the stream-processing service

Service-core modules (API):

- [Openframe Api Lib](./reference/architecture/openframe-api-lib/openframe-api-lib.md) - Shared Java API-domain library published by OpenFrame OSS Library
- [Openframe Api Service Core](./reference/architecture/openframe-api-service-core/openframe-api-service-core.md) - Shared Java service layer for the OpenFrame API
- [Agent Key Services](./reference/architecture/openframe-api-service-core/agent-key-services/agent-key-services.md) - API-service strategies for reading and rotating agent credentials
- [Api Config](./reference/architecture/openframe-api-service-core/api-config/api-config.md) - Spring and GraphQL configuration boundary for the API service
- [Api Controllers](./reference/architecture/openframe-api-service-core/api-controllers/api-controllers.md) - HTTP boundary for the OpenFrame API service
- [Api Datafetchers](./reference/architecture/openframe-api-service-core/api-datafetchers/api-datafetchers.md) - GraphQL boundary for the OpenFrame API service
- [Api Datafetchers Rmm](./reference/architecture/openframe-api-service-core/api-datafetchers-rmm/api-datafetchers-rmm.md) - GraphQL presentation layer for remote monitoring and management
  - [Command Dispatch](./reference/architecture/openframe-api-service-core/api-datafetchers-rmm/command_dispatch.md) - GraphQL mutation boundary for ad-hoc RMM command execution
  - [OS Update Management](./reference/architecture/openframe-api-service-core/api-datafetchers-rmm/os_update_management.md) - OS inventory, updates, history, and policy management
  - [Script Automation](./reference/architecture/openframe-api-service-core/api-datafetchers-rmm/script_automation.md) - Reusable scripts, saved schedules, device targeting, manual dispatch
  - [Software And Vulnerability Management](./reference/architecture/openframe-api-service-core/api-datafetchers-rmm/software_and_vulnerability_management.md) - Software inventory, vulnerabilities, bundles, installation and updates
- [Api Dataloaders](./reference/architecture/openframe-api-service-core/api-dataloaders/api-dataloaders.md) - GraphQL DGS batch loaders used by the API service
  - [Aggregate Loaders](./reference/architecture/openframe-api-service-core/api-dataloaders/aggregate-loaders.md) - DataLoader adapters that resolve aggregate values
  - [Entity Loaders](./reference/architecture/openframe-api-service-core/api-dataloaders/entity-loaders.md) - Asynchronous, batched lookup components for GraphQL fields
  - [Relationship Loaders](./reference/architecture/openframe-api-service-core/api-dataloaders/relationship-loaders.md) - DataLoader implementations resolving collection-valued relationships
- [Api Domain Validation](./reference/architecture/openframe-api-service-core/api-domain-validation/api-domain-validation.md) - Extension point to decide if a domain already exists
- [Api Dto And Contracts](./reference/architecture/openframe-api-service-core/api-dto-and-contracts/api-dto-and-contracts.md) - Typed request, response, filter, sort, and auth payloads
  - [Audit Contracts](./reference/architecture/openframe-api-service-core/api-dto-and-contracts/audit-contracts.md) - Request-side value objects for filtering audit log queries
  - [Force Update Contracts](./reference/architecture/openframe-api-service-core/api-dto-and-contracts/force-update-contracts.md) - DTOs for forcing client or tool-agent updates
  - [Invitation Contracts](./reference/architecture/openframe-api-service-core/api-dto-and-contracts/invitation-contracts.md) - Request shape for changing an invitation's status
  - [OAuth Contracts](./reference/architecture/openframe-api-service-core/api-dto-and-contracts/oauth-contracts.md) - DTOs for authorization-code and social sign-in exchanges
  - [OIDC Contracts](./reference/architecture/openframe-api-service-core/api-dto-and-contracts/oidc-contracts.md) - DTOs used by the OpenID Connect integration
  - [Organization Contracts](./reference/architecture/openframe-api-service-core/api-dto-and-contracts/organization-contracts.md) - Typed sorting contract for the organizations GraphQL query
- [Api Processors](./reference/architecture/openframe-api-service-core/api-processors/api-processors.md) - Default post-processing hooks for lifecycle events
- [Api Relay](./reference/architecture/openframe-api-service-core/api-relay/api-relay.md) - GraphQL Relay integration layer
- [Package Search Services](./reference/architecture/openframe-api-service-core/package-search-services/package-search-services.md) - Package-manager-specific service layer for package discovery
- [Tenant Domain Provider](./reference/architecture/openframe-api-service-core/tenant-domain-provider/tenant-domain-provider.md) - Supplies the tenant domain for the current HTTP request

Authorization, client, and config modules:

- [Openframe Authorization Service Core](./reference/architecture/openframe-authorization-service-core/openframe-authorization-service-core.md) - Reusable authorization-server runtime used by `openframe-authorization-server`
- [Openframe Client Core](./reference/architecture/openframe-client-core/openframe-client-core.md) - Rust client foundation used by the OpenFrame client application
- [Openframe Client Java Core](./reference/architecture/openframe-client-java-core/openframe-client-java-core.md) - Shared Java module supplying runtime capabilities of the client service
- [Openframe Config Core](./reference/architecture/openframe-config-core/openframe-config-core.md) - Configuration-server support module for the Config service
  - [Config Git Cache Repair](./reference/architecture/openframe-config-core/openframe-config-core/config-git-cache-repair/config-git-cache-repair.md) - Repairs a persistent Spring Cloud Config Git clone at startup
  - [Config Server Configuration](./reference/architecture/openframe-config-core/openframe-config-core/config-server-configuration/config-server-configuration.md) - Activation point for Spring Cloud Config Server
  - [Logging Configuration Controller](./reference/architecture/openframe-config-core/openframe-config-core/logging-config-controller/logging-config-controller.md) - Exposes approved Logback XML resources
- [Openframe Core](./reference/architecture/openframe-core/openframe-core.md) - Shared foundation library used by the OpenFrame services
  - [Email Domain Policy](./reference/architecture/openframe-core/email_domain_policy.md) - Configurable protection against disposable or blocked email domains
  - [Jackson Compatibility](./reference/architecture/openframe-core/jackson_compatibility.md) - Preserves Jackson 2 deserialization behavior on Jackson 3
  - [Shared Service Contracts](./reference/architecture/openframe-core/shared_service_contracts.md) - Service-level extension point for resolving downloadable-asset base URL
  - [Text And String Utilities](./reference/architecture/openframe-core/text_and_string_utilities.md) - Reusable text normalization and identifier utilities
  - [Validation Primitives](./reference/architecture/openframe-core/validation_primitives.md) - Reusable Java validation building blocks

Data-access modules:

- [Openframe Data Device Aspect](./reference/architecture/openframe-data-device-aspect/openframe-data-device-aspect.md) - Keeps device search and analytics projections synchronized
- [Openframe Data Mongo Common](./reference/architecture/openframe-data-mongo-common/openframe-data-mongo-common.md) - Shared domain-model module for MongoDB-backed services
  - [Audit And Retention](./reference/architecture/openframe-data-mongo-common/audit-and-retention.md) - Persistence behavior for audit payloads and retention
  - [Client And Rmm Vocabulary](./reference/architecture/openframe-data-mongo-common/client-and-rmm-vocabulary.md) - Enumerated values for client installation and OS modes
  - [Device Model](./reference/architecture/openframe-data-mongo-common/device-model.md) - MongoDB document and embedded value objects for managed devices
  - [Organization And Onboarding](./reference/architecture/openframe-data-mongo-common/organization-and-onboarding.md) - Document types and workflow vocabulary for organizations and onboarding
  - [Ticket And Tool Agent](./reference/architecture/openframe-data-mongo-common/ticket-and-tool-agent.md) - Ticket-owner, ticket-activity, and requester-matching vocabulary
- [Openframe Data Mongo Common Repository](./reference/architecture/openframe-data-mongo-common-repository/openframe-data-mongo-common-repository.md) - Small shared persistence layer
  - [Package Search Repository](./reference/architecture/openframe-data-mongo-common-repository/package_search_repository.md) - MongoDB persistence and search behavior for the package catalog
  - [Tenant Id Provider](./reference/architecture/openframe-data-mongo-common-repository/tenant_id_provider.md) - Supplies the tenant identifier for the MongoDB data layer
- [Openframe Data Mongo Reactive](./reference/architecture/openframe-data-mongo-reactive/openframe-data-mongo-reactive.md) - Non-blocking MongoDB persistence boundary
- [Openframe Data Mongo Sync](./reference/architecture/openframe-data-mongo-sync/openframe-data-mongo-sync.md) - Synchronous MongoDB persistence module (repositories for agents, assignments, audit, auth, connectors, delivery, devices, email, events, feature flags, knowledgebase, notifications, OAuth, onboarding, organizations, push devices, RMM, sequences, tickets, time tracking, tools, users, and more — see sub-pages under `openframe-data-mongo-sync/`)
- [Openframe Data Redis](./reference/architecture/openframe-data-redis/openframe-data-redis.md) - Redis integration module

External API, gateway, and management modules:

- [Openframe External Api Service Core](./reference/architecture/openframe-external-api-service-core/openframe-external-api-service-core.md) - REST-facing external API used by API-key clients
- [Openframe Gateway Service Core](./reference/architecture/openframe-gateway-service-core/openframe-gateway-service-core.md) - Reusable gateway layer for the Gateway application
  - [Nats Websocket Policy](./reference/architecture/openframe-gateway-service-core/nats-websocket-policy.md) - Protects the NATS-over-WebSocket path
  - [Security And Gateway Filters](./reference/architecture/openframe-gateway-service-core/security-and-gateway-filters.md) - Reactive request-protection and client-observability layer
  - [Websocket Relay And Tool Routing](./reference/architecture/openframe-gateway-service-core/websocket-relay-and-tool-routing.md) - Gateway-side WebSocket proxy boundary for tool integrations
- [Openframe Idp Configuration](./reference/architecture/openframe-idp-configuration/openframe-idp-configuration.md) - Initializes and maintains the OAuth client used by the gateway
- [Openframe Management Service Core](./reference/architecture/openframe-management-service-core/openframe-management-service-core.md) - Management-plane implementation for `openframe-management`
- [Openframe Notification Mail](./reference/architecture/openframe-notification-mail/openframe-notification-mail.md) - Email-delivery abstraction for account and organization notifications
- [Openframe Security Core](./reference/architecture/openframe-security-core/openframe-security-core.md) - Shared JWT and authorization-support module
- [Openframe Security Oauth](./reference/architecture/openframe-security-oauth/openframe-security-oauth.md) - OAuth boundary used by the gateway
- [Openframe Stream Service Core](./reference/architecture/openframe-stream-service-core/openframe-stream-service-core.md) - Event-normalization and fan-out layer running inside `openframe-stream`
- [Openframe Tool Agent Nats Installation](./reference/architecture/openframe-tool-agent-nats-installation/openframe-tool-agent-nats-installation.md) - Runtime integration for resolving Fleet MDM tool-installation command arguments
- [Sdk Fleetmdm](./reference/architecture/sdk-fleetmdm/sdk-fleetmdm.md) - Java model layer for the Fleet MDM integration

Rust client-core capabilities (agent runtime, selected modules — see `./reference/architecture/openframe-client-core/` for the full set):

- [Agent Auth Service](./reference/architecture/openframe-client-core/agent-auth-service/agent-auth-service.md) - Authentication orchestration for the client agent
- [Agent Registration Service](./reference/architecture/openframe-client-core/agent-registration-service/agent-registration-service.md) - Coordinates first-time agent enrollment and reinstall recovery
- [Execution Service](./reference/architecture/openframe-client-core/execution-service/execution-service.md) - Client-side execution boundary for remote scripts
- [Executor Core](./reference/architecture/openframe-client-core/executor-core/executor-core.md) - Platform-neutral execution contract
- [Executor Unix](./reference/architecture/openframe-client-core/executor-unix/executor-unix.md) - Unix-specific script execution backend
- [Executor Windows](./reference/architecture/openframe-client-core/executor-windows/executor-windows.md) - Windows script execution backend
- [Logging Core](./reference/architecture/openframe-client-core/logging-core/logging-core.md) - Initializes the process-wide tracing subscriber
- [Logging Nats Streaming](./reference/architecture/openframe-client-core/logging-nats-streaming/logging-nats-streaming.md) - Tails and publishes local client/tool logs
- [Nats Connection Manager](./reference/architecture/openframe-client-core/nats-connection-manager/nats-connection-manager.md) - Establishes and observes the client's NATS connection
- [Tool Installation Service](./reference/architecture/openframe-client-core/tool-installation-service/tool-installation-service.md) - Turns a remote tool-installation request into a runnable, connected tool
- [Tool Run Manager](./reference/architecture/openframe-client-core/tool-run-manager/tool-run-manager.md) - Process-supervision service for installed tools
- [Openframe Client Update Service](./reference/architecture/openframe-client-core/openframe-client-update-service/openframe-client-update-service.md) - Coordinates self-updates for the client agent

> The `openframe-client-core` reference area documents well over a hundred focused Rust modules (platform adapters, package-manager support, update orchestration, telemetry publishers, and more). Browse `./reference/architecture/openframe-client-core/` for the complete list; each module page follows the same `<module>/<module>.md` naming pattern shown above.

Client Java-core capabilities:

- [Agent Registration Processors](./reference/architecture/openframe-client-java-core/agent-registration-processors/agent-registration-processors.md) - Default post-registration extension point
- [Agent Registration Services](./reference/architecture/openframe-client-java-core/agent-registration-services/agent-registration-services.md) - Registration-time services used by the client service
- [Agent Registration Transformers](./reference/architecture/openframe-client-java-core/agent-registration-transformers/agent-registration-transformers.md) - Normalizes tool-reported agent identifiers
- [Auth Services](./reference/architecture/openframe-client-java-core/auth-services/auth-services.md) - Device-facing authentication primitives
- [Config](./reference/architecture/openframe-client-java-core/config/config.md) - Spring configuration for the client service
- [Controller](./reference/architecture/openframe-client-java-core/controller/controller.md) - HTTP boundary for the client service
- [Core Listeners](./reference/architecture/openframe-client-java-core/core-listeners/core-listeners.md) - Event-ingestion boundary for machine, user, tool, and delivery events
- [Delivery Listeners](./reference/architecture/openframe-client-java-core/delivery-listeners/delivery-listeners.md) - Message-ingress and result-processing boundary for delivery operations
- [Device Lifecycle Service](./reference/architecture/openframe-client-java-core/device-lifecycle-service/device-lifecycle-service.md) - Manages device transition from `PENDING` to `MANAGED`
- [Dto](./reference/architecture/openframe-client-java-core/dto/dto.md) - Request and message objects used by the client Java service
- [Feature Flags Datafetcher](./reference/architecture/openframe-client-java-core/feature-flags-datafetcher/feature-flags-datafetcher.md) - Exposes client feature-flag configuration through GraphQL
- [Metrics](./reference/architecture/openframe-client-java-core/metrics/metrics.md) - Runtime observability for the DEVICE_ONLINE dispatch queue
- [Osupdate Parsers](./reference/architecture/openframe-client-java-core/osupdate-parsers/osupdate-parsers.md) - Converts OS update reports into normalized domain documents
  - [Parser Components](./reference/architecture/openframe-client-java-core/osupdate-parsers/parser-components.md) - Components that normalize OS update reports
- [Osupdate Services](./reference/architecture/openframe-client-java-core/osupdate-services/osupdate-services.md) - Operating-system update domain layer
  - [Catalog Classification And Refresh](./reference/architecture/openframe-client-java-core/osupdate-services/catalog_classification_and_refresh.md) - Maintains the OS update catalog and device projections
  - [Device Os State](./reference/architecture/openframe-client-java-core/osupdate-services/device_os_state.md) - Persists the latest OS update report per tenant and machine
  - [History Retention And Logging](./reference/architecture/openframe-client-java-core/osupdate-services/history_retention_and_logging.md) - Records OS update history and durable log events
  - [Pending Update Reconciliation](./reference/architecture/openframe-client-java-core/osupdate-services/pending_update_reconciliation.md) - Maintains persisted pending-update lists
- [Package Adopt Listeners](./reference/architecture/openframe-client-java-core/package-adopt-listeners/package-adopt-listeners.md) - Consumes package-adoption status events
- [Package Update Listeners](./reference/architecture/openframe-client-java-core/package-update-listeners/package-update-listeners.md) - Event-driven backend boundary for package-update status
- [Publisher](./reference/architecture/openframe-client-java-core/publisher/publisher.md) - Default event-log publishing adapter
- [Rmm Listeners](./reference/architecture/openframe-client-java-core/rmm-listeners/rmm-listeners.md) - Inbound event boundary for RMM activity
  - [Device Online Arming](./reference/architecture/openframe-client-java-core/rmm-listeners/device_online_arming.md) - Converts device-online events into durable dispatch markers
  - [Jetstream Listeners](./reference/architecture/openframe-client-java-core/rmm-listeners/jetstream_listeners.md) - Receives RMM events from NATS JetStream
  - [Result Listeners](./reference/architecture/openframe-client-java-core/rmm-listeners/result_listeners.md) - Consumes RMM execution results and forwards them for processing
- [Rmm Services](./reference/architecture/openframe-client-java-core/rmm-services/rmm-services.md) - Runtime coordination layer for RMM operations
- [Rmm Watchdog Services](./reference/architecture/openframe-client-java-core/rmm-watchdog-services/rmm-watchdog-services.md) - Delivery-recovery boundary for RMM work
- [Scheduler](./reference/architecture/openframe-client-java-core/scheduler/scheduler.md) - Coordinates recurring background work

Test-service core (end-to-end and integration test suites — selected highlights; browse `./reference/architecture/openframe-test-service-core/` for the complete list):

- [Openframe Test Service Core](./reference/architecture/openframe-test-service-core/openframe-test-service-core.md) - Reusable Java test-support module for integration, API, UI, and end-to-end validation
- [Core Feature Tests](./reference/architecture/openframe-test-service-core/core-feature-tests/core-feature-tests.md) - End-to-end validation suite for the tenant platform
- [External Api Tests](./reference/architecture/openframe-test-service-core/external-api-tests/external-api-tests.md) - Contract and regression suite for the tenant-facing External API
- [Ai Tests](./reference/architecture/openframe-test-service-core/ai-tests/ai-tests.md) - End-to-end validation for Fae and Mingo AI assistants
- [Auth Flow](./reference/architecture/openframe-test-service-core/auth-flow/auth-flow.md) - Fluent abstraction for obtaining OpenFrame authentication tokens
- [Test Runner Core](./reference/architecture/openframe-test-service-core/test-runner-core/test-runner-core.md) - Reusable JUnit Platform orchestration layer
- [Slack Integration](./reference/architecture/openframe-test-service-core/slack-integration/slack-integration.md) - Publishes consolidated test reports to Slack
- [Ui Login Flow](./reference/architecture/openframe-test-service-core/ui-login-flow/ui-login-flow.md) - Reusable Playwright authentication workflow
- [Ui Pages](./reference/architecture/openframe-test-service-core/ui-pages/ui-pages.md) - Playwright page-object layer for browser tests

### Diagrams

Visual documentation - View Mermaid diagrams in: `./diagrams/architecture/`

The diagrams directory contains architecture diagrams generated per module (component relationships, call graphs, and data flows) corresponding to the reference docs above — for example `README.mmd`, `agent-auth-service.mmd`, `executor-core.mmd`, and `device-model.mmd`.

### CLI Tools

The OpenFrame CLI tools is maintained in a separate repository:
- **Repository**: [flamingo-stack/openframe-cli](https://github.com/flamingo-stack/openframe-cli)
- **Installation**: [Installation Guide](https://github.com/flamingo-stack/openframe-cli#installation)
- **Documentation**: [CLI Documentation](https://github.com/flamingo-stack/openframe-cli/tree/main/docs)

**Note**: CLI tools are NOT located in this repository. Always refer to the external repository for installation and usage.

## 📖 Quick Links
- [Project README](../README.md) - Main project README
- [Contributing](../CONTRIBUTING.md) - How to contribute
- [License](../LICENSE.md) - License information

---
*Documentation generated by [🦩 flamingo Code Documentation](https://flamingo.run)*
