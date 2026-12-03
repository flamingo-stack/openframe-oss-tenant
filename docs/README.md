
# OpenFrame OSS Tenant Documentation

Welcome to the documentation for **OpenFrame OSS Tenant**, the deployable tenant service repository that powers [OpenFrame](https://openframe.ai), the unified, AI-driven MSP platform built by [Flamingo](https://flamingo.run).

## 📚 Table of Contents

### Getting Started

- [Introduction](./getting-started/introduction.md) - OpenFrame OSS Tenant is the deployable tenant service that powers OpenFrame, the unified, AI-driven MSP platform built by Flamingo
- [Prerequisites](./getting-started/prerequisites.md) - What you need installed, configured, and accessible before working with the OpenFrame OSS Tenant repository
- [Quick Start](./getting-started/quick-start.md) - Gets a single OpenFrame OSS Tenant service building and running locally in about 5 minutes
- [First Steps](./getting-started/first-steps.md) - What to do right after you have an OpenFrame OSS Tenant deployment running

### Development

- [Development Hub](./development/README.md) - The hub for everyone building, testing, securing, and contributing to OpenFrame OSS Tenant
- [Architecture Overview](./development/architecture/README.md) - OpenFrame OSS Tenant is the deployable tenant service repository for the OpenFrame platform
- [Contributing Guidelines](./development/contributing/guidelines.md) - Contributing guidelines for the repository
- [Security](./development/security/README.md) - The security model of OpenFrame OSS Tenant: how services authenticate and authorize requests, how secrets and sensitive data are handled
- [Development Environment Setup](./development/setup/environment.md) - Setting up a local development environment for OpenFrame OSS Tenant
- [Local Development](./development/setup/local-development.md) - OpenFrame OSS Tenant is a multi-module Maven project composed of several Spring Boot services, plus a thin Rust client binary
- [Testing](./development/testing/README.md) - OpenFrame OSS Tenant is a multi-module Spring Boot and Rust platform; most domain logic lives in the pinned OpenFrame OSS Library

### Reference

Reference docs are generated from the actual source code and live in `./reference/architecture/`. Start here:

- [OpenFrame OSS Tenant Overview](./reference/architecture/README.md) - `openframe-oss-tenant` is the deployable OpenFrame tenant service repository
- [Ecosystem: OpenFrame OSS Tenant](./reference/architecture/ecosystem.md) - OpenFrame OSS Tenant is a service (bash, java, rust)

**Application entry points:**

- [Openframe Api Applications](./reference/architecture/openframe-api-applications/openframe-api-applications.md) - The executable Spring Boot application for the OpenFrame tenant API
- [Openframe Authorization Server App](./reference/architecture/openframe-authorization-server-app/openframe-authorization-server-app.md) - The executable Spring Boot entry point for the OpenFrame authorization server
- [Openframe Client App](./reference/architecture/openframe-client-app/openframe-client-app.md) - The Spring Boot entry point for the OpenFrame client service
- [Openframe Config Server App](./reference/architecture/openframe-config-server-app/openframe-config-server-app.md) - The executable Spring Boot entry point for the OpenFrame configuration service
- [Openframe External Api App](./reference/architecture/openframe-external-api-app/openframe-external-api-app.md) - The Spring Boot entry point for OpenFrame's external-facing API service
- [Openframe Gateway App](./reference/architecture/openframe-gateway-app/openframe-gateway-app.md) - The Spring Boot entry point for the OpenFrame edge gateway
- [Openframe Management App](./reference/architecture/openframe-management-app/openframe-management-app.md) - The Spring Boot entry point for the management service
- [Openframe Stream App](./reference/architecture/openframe-stream-app/openframe-stream-app.md) - The Spring Boot entry point for the OpenFrame tenant's event-stream processing service

**API service core:**

- [Openframe Api Lib](./reference/architecture/openframe-api-lib/openframe-api-lib.md) - The shared Java API-domain library consumed by the OpenFrame API service
- [Openframe Api Service Core](./reference/architecture/openframe-api-service-core/openframe-api-service-core.md) - The primary application-service module for the OpenFrame API
- [Api Agentkey Services](./reference/architecture/openframe-api-service-core/api-agentkey-services/api-agentkey-services.md) - Strategy-based abstraction for viewing and rotating agent credentials
- [Api Config](./reference/architecture/openframe-api-service-core/api-config/api-config.md) - The Spring configuration layer for the API service
- [Api Controllers](./reference/architecture/openframe-api-service-core/api-controllers/api-controllers.md) - The HTTP boundary for the OpenFrame API service
- [Api Datafetchers Rmm](./reference/architecture/openframe-api-service-core/api-datafetchers-rmm/api-datafetchers-rmm.md) - The Remote Monitoring and Management GraphQL surface
  - [Command And Execution](./reference/architecture/openframe-api-service-core/api-datafetchers-rmm/command-and-execution.md) - RMM command dispatch, script authoring, and scheduling
  - [Os Update Management](./reference/architecture/openframe-api-service-core/api-datafetchers-rmm/os-update-management.md) - The operating-system update domain through the GraphQL API
  - [Security And Vulnerability](./reference/architecture/openframe-api-service-core/api-datafetchers-rmm/security-and-vulnerability.md) - The vulnerability inventory used by OpenFrame's RMM GraphQL API
  - [Software Management](./reference/architecture/openframe-api-service-core/api-datafetchers-rmm/software-management.md) - Discovering installed software, assessing exposure, and dispatching operations
- [Api Datafetchers](./reference/architecture/openframe-api-service-core/api-datafetchers/api-datafetchers.md) - The GraphQL boundary for tenant-facing API operations
- [Api Dataloaders](./reference/architecture/openframe-api-service-core/api-dataloaders/api-dataloaders.md) - Request-scoped batching for related GraphQL fields
  - [Count Loaders](./reference/architecture/openframe-api-service-core/api-dataloaders/count-loaders.md) - GraphQL DataLoader adapters for resolving device-count fields
  - [Entity Loaders](./reference/architecture/openframe-api-service-core/api-dataloaders/entity-loaders.md) - Batched GraphQL lookups for entity objects
  - [Relationship Loaders](./reference/architecture/openframe-api-service-core/api-dataloaders/relationship-loaders.md) - GraphQL DataLoader implementations for resolving related collections
- [Api Domain Validation](./reference/architecture/openframe-api-service-core/api-domain-validation/api-domain-validation.md) - Extension point for deciding whether domain values already exist
- [Api Dto And Contracts](./reference/architecture/openframe-api-service-core/api-dto-and-contracts/api-dto-and-contracts.md) - Request, response, filter, sort, authentication, and OpenID Connect data shapes
- [Api Packagesearch Services](./reference/architecture/openframe-api-service-core/api-packagesearch-services/api-packagesearch-services.md) - The package-manager integration layer used by the OpenFrame API
  - [Api Packagesearch Services (provider adapters)](./reference/architecture/openframe-api-service-core/api-packagesearch-services/api-packagesearch-services/api-packagesearch-services.md) - The provider-adapter layer
- [Api Processor Services](./reference/architecture/openframe-api-service-core/api-processor-services/api-processor-services.md) - Default post-processing hooks for agent registration lifecycle events
- [Api Relay](./reference/architecture/openframe-api-service-core/api-relay/api-relay.md) - GraphQL Relay integration for the OpenFrame API service
- [Api Tenant Domain Provider](./reference/architecture/openframe-api-service-core/api-tenant-domain-provider/api-tenant-domain-provider.md) - Supplies the tenant domain associated with the current HTTP request

**Authorization and security:**

- [Openframe Authorization Service Core](./reference/architecture/openframe-authorization-service-core/openframe-authorization-service-core.md) - The multi-tenant authentication and authorization runtime
- [Openframe Idp Configuration](./reference/architecture/openframe-idp-configuration/openframe-idp-configuration.md) - Provisions and maintains the OAuth client used by the OpenFrame gateway
- [Openframe Security Core](./reference/architecture/openframe-security-core/openframe-security-core.md) - Shared security library for creating and validating JWTs
- [Openframe Security Oauth](./reference/architecture/openframe-security-oauth/openframe-security-oauth.md) - The OAuth boundary used by the OpenFrame gateway

**Client service (Java):**

- [Openframe Client Core Java](./reference/architecture/openframe-client-core-java/openframe-client-core-java.md) - The Java client-service module for enrollment, authentication, messaging, and registration
- [Agent Registration Processors](./reference/architecture/openframe-client-core-java/agent-registration-processors/agent-registration-processors.md) - Extension point for post-processing newly registered agents
- [Agent Registration Services](./reference/architecture/openframe-client-core-java/agent-registration-services/agent-registration-services.md) - Registration-time operations for newly registered clients
- [Agent Registration Transformers](./reference/architecture/openframe-client-core-java/agent-registration-transformers/agent-registration-transformers.md) - Converts tool-reported agent identifiers into required identifiers
- [Auth Services](./reference/architecture/openframe-client-core-java/auth-services/auth-services.md) - The authentication boundary for the OpenFrame client service
- [Config](./reference/architecture/openframe-client-core-java/config/config.md) - Spring configuration that assembles core runtime infrastructure
- [Controller](./reference/architecture/openframe-client-core-java/controller/controller.md) - The HTTP entry point for the OpenFrame client service
- [Core Listeners](./reference/architecture/openframe-client-core-java/core-listeners/core-listeners.md) - The event-ingestion boundary for the OpenFrame client service
  - [Agent Tool Lifecycle Listeners](./reference/architecture/openframe-client-core-java/core-listeners/agent_tool_lifecycle_listeners.md) - Connects asynchronous agent and tool lifecycle events
  - [Connectivity Listeners](./reference/architecture/openframe-client-core-java/core-listeners/connectivity_listeners.md) - Tracks whether managed machines are online
  - [Machine Inventory Listeners](./reference/architecture/openframe-client-core-java/core-listeners/machine_inventory_listeners.md) - Receives machine inventory events from NATS JetStream
- [Datafetcher](./reference/architecture/openframe-client-core-java/datafetcher/datafetcher.md) - The GraphQL read path for client feature flags
- [Delivery Listeners](./reference/architecture/openframe-client-core-java/delivery-listeners/delivery-listeners.md) - The client-side boundary for remote delivery work
- [Device Lifecycle Service](./reference/architecture/openframe-client-core-java/device-lifecycle-service/device-lifecycle-service.md) - Promotes a registered device from PENDING to MANAGED
- [Dto](./reference/architecture/openframe-client-core-java/dto/dto.md) - Data-transfer objects for client provisioning and metrics publication
- [Metrics](./reference/architecture/openframe-client-core-java/metrics/metrics.md) - Micrometer gauges for the device-online dispatch pipeline
- [Osupdate Parsers](./reference/architecture/openframe-client-core-java/osupdate-parsers/osupdate-parsers.md) - Converts operating-system update reports into normalized domain records
  - [Pending And Update Parsing](./reference/architecture/openframe-client-core-java/osupdate-parsers/pending-and-update-parsing.md) - Converts OS update reports into normalized records
  - [Report Context And Enum Normalization](./reference/architecture/openframe-client-core-java/osupdate-parsers/report-context-and-enum-normalization.md) - A focused part of the OS update parser
  - [State And History Parsing](./reference/architecture/openframe-client-core-java/osupdate-parsers/state-and-history-parsing.md) - Converts OS update reports into state and history documents
- [Osupdate Services](./reference/architecture/openframe-client-core-java/osupdate-services/osupdate-services.md) - The operating-system update domain service layer
- [Package Adopt Listeners](./reference/architecture/openframe-client-core-java/package-adopt-listeners/package-adopt-listeners.md) - Receives package-adoption status events and reconciles them
  - [Package Adopt Status Listener](./reference/architecture/openframe-client-core-java/package-adopt-listeners/package_adopt_status_listener.md) - Receives package-adoption status events through NATS JetStream
  - [Package Adopt Status Processor](./reference/architecture/openframe-client-core-java/package-adopt-listeners/package_adopt_status_processor.md) - Finalizes package-adoption operations
- [Package Update Listeners](./reference/architecture/openframe-client-core-java/package-update-listeners/package-update-listeners.md) - Processes package-update lifecycle events
  - [Package Update Listeners (detail)](./reference/architecture/openframe-client-core-java/package-update-listeners/package_update_listeners.md) - Consumes package-update status events and coordinates delivery completion
- [Publisher](./reference/architecture/openframe-client-core-java/publisher/publisher.md) - Emits command-result and event-log messages to Kafka
- [Rmm Listeners](./reference/architecture/openframe-client-core-java/rmm-listeners/rmm-listeners.md) - The inbound event boundary for RMM activity
- [Rmm Services](./reference/architecture/openframe-client-core-java/rmm-services/rmm-services.md) - The runtime coordination layer for RMM operations
- [Rmm Watchdog Services](./reference/architecture/openframe-client-core-java/rmm-watchdog-services/rmm-watchdog-services.md) - The republishing layer for RMM delivery messages that need retry
- [Scheduler](./reference/architecture/openframe-client-core-java/scheduler/scheduler.md) - Recurring background work for the OpenFrame client service

**Client agent (Rust) — selected modules:**

The Rust client agent (`openframe-client-core`) contains well over a hundred focused modules covering authentication, registration, messaging, logging, package management, tool lifecycle, platform-specific installers, and self-update. Key entry points:

- [Openframe Client Core](./reference/architecture/openframe-client-core/openframe-client-core.md) - The Rust client-agent foundation used by the OpenFrame client application
- [Cli Entrypoint](./reference/architecture/openframe-client-core/cli-entrypoint/cli-entrypoint.md) - The command-line boundary for the OpenFrame client
- [Agent Auth Service](./reference/architecture/openframe-client-core/agent-auth-service/agent-auth-service.md) - Coordinates authentication for the OpenFrame client agent
- [Agent Registration Service](./reference/architecture/openframe-client-core/agent-registration-service/agent-registration-service.md) - Coordinates first registration and restoration of an existing machine identity
- [Agent Configuration Service](./reference/architecture/openframe-client-core/agent-configuration-service/agent-configuration-service.md) - Client-side persistence boundary for an agent's identity and authentication state
- [Registration Client](./reference/architecture/openframe-client-core/registration-client/registration-client.md) - The HTTP boundary used to establish, restore, and remove a machine's registration
- [Registration Processor](./reference/architecture/openframe-client-core/registration-processor/registration-processor.md) - Ensures an OpenFrame agent has a usable machine identity
- [Nats Connection Manager](./reference/architecture/openframe-client-core/nats-connection-manager/nats-connection-manager.md) - Creates, publishes, monitors, and replaces the client's NATS connection
- [Nats Message Publisher](./reference/architecture/openframe-client-core/nats-message-publisher/nats-message-publisher.md) - Asynchronous publishing boundary for NATS and NATS JetStream
- [Execution Service](./reference/architecture/openframe-client-core/execution-service/execution-service.md) - The client-side execution boundary for running remote-management scripts
- [Executor Core](./reference/architecture/openframe-client-core/executor-core/executor-core.md) - The platform-neutral contract for running scripts
- [Executor Unix](./reference/architecture/openframe-client-core/executor-unix/executor-unix.md) - Unix-specific implementation for running client scripts
- [Executor Windows](./reference/architecture/openframe-client-core/executor-windows/executor-windows.md) - Windows-specific script execution backend
- [Doctor Core](./reference/architecture/openframe-client-core/doctor-core/doctor-core.md) - Diagnostic orchestration layer for the OpenFrame client
- [Doctor Checks](./reference/architecture/openframe-client-core/doctor-checks/doctor-checks.md) - Preflight diagnostics for installation prerequisites
- [Doctor Healing](./reference/architecture/openframe-client-core/doctor-healing/doctor-healing.md) - Converts failed diagnostic results into remediation actions
  - [Doctor Healing Webview2](./reference/architecture/openframe-client-core/doctor-healing-webview2/doctor-healing-webview2.md) - Windows-specific remediation for the Microsoft Edge WebView2 Runtime
- [Service Core](./reference/architecture/openframe-client-core/service-core/service-core.md) - The lifecycle boundary for the OpenFrame Client daemon
- [Service Adapter](./reference/architecture/openframe-client-core/service-adapter/service-adapter.md) - A single service-management API across macOS, Windows, and Unix-like systems
- [Tool Installation Service](./reference/architecture/openframe-client-core/tool-installation-service/tool-installation-service.md) - Installs, repairs, and reinstalls managed tools
- [Tool Uninstall Service](./reference/architecture/openframe-client-core/tool-uninstall-service/tool-uninstall-service.md) - Removes installed tool agents
- [Tool Restart Service](./reference/architecture/openframe-client-core/tool-restart-service/tool-restart-service.md) - Coordinates a safe restart of an installed tool
- [Tool Run Manager](./reference/architecture/openframe-client-core/tool-run-manager/tool-run-manager.md) - Supervises installed, non-service tools
- [Tool Agent Update Service](./reference/architecture/openframe-client-core/tool-agent-update-service/tool-agent-update-service.md) - Manages in-place updates and repairs for installed tool agents
- [Tool Api Client](./reference/architecture/openframe-client-core/tool-api-client/tool-api-client.md) - Authenticated HTTP adapter for retrieving tool assets from the Tool API
- [Package Manager Core](./reference/architecture/openframe-client-core/package-manager-core/package-manager-core.md) - Platform-neutral foundation for package-manager discovery
- [Package Manager Package Update](./reference/architecture/openframe-client-core/package-manager-package-update/package-manager-package-update.md) - Durable, single-worker orchestration for updating OS packages
- [Package Manager Adopt](./reference/architecture/openframe-client-core/package-manager-adopt/package-manager-adopt.md) - Client-side worker for taking ownership of already-installed applications
- [Openframe Client Update Service](./reference/architecture/openframe-client-core/openframe-client-update-service/openframe-client-update-service.md) - Coordinates safe, self-updating replacement of the running client binary
- [Openframe Client Info Service](./reference/architecture/openframe-client-core/openframe-client-info-service/openframe-client-info-service.md) - Maintains persisted identity and update state of the client binary
- [Update Handler Service](./reference/architecture/openframe-client-core/update-handler-service/update-handler-service.md) - Reconciles on-disk client-update state with the running binary
- [Update State Service](./reference/architecture/openframe-client-core/update-state-service/update-state-service.md) - Persists and recovers the updater's progress
- [Update Cleanup Service](./reference/architecture/openframe-client-core/update-cleanup-service/update-cleanup-service.md) - Removes obsolete executable backups and stale updater artifacts
- [Last Known Good Service](./reference/architecture/openframe-client-core/last-known-good-service/last-known-good-service.md) - Durable rollback protection for client binaries
- [Logging Core](./reference/architecture/openframe-client-core/logging-core/logging-core.md) - Initialization and orchestration layer for the client logging subsystem
- [Logging Nats Streaming](./reference/architecture/openframe-client-core/logging-nats-streaming/logging-nats-streaming.md) - Tails local log files and publishes batches over NATS
- [Logging Shipping](./reference/architecture/openframe-client-core/logging-shipping/logging-shipping.md) - Asynchronous, batched delivery of client log messages
- [Logging Parser](./reference/architecture/openframe-client-core/logging-parser/logging-parser.md) - Converts heterogeneous log lines into structured entries
- [Logging Rotation](./reference/architecture/openframe-client-core/logging-rotation/logging-rotation.md) - Controls bounded growth of the client log file
- [Logging Metrics](./reference/architecture/openframe-client-core/logging-metrics/logging-metrics.md) - In-process metrics layer for the OpenFrame client
- [Mesh Self Heal Service](./reference/architecture/openframe-client-core/mesh-self-heal-service/mesh-self-heal-service.md) - Watches the MeshCentral agent log and heals authentication/liveness issues
- [Remote Access Mode Service](./reference/architecture/openframe-client-core/remote-access-mode-service/remote-access-mode-service.md) - Applies an installation-time remote access preference
- [Machine Id Service](./reference/architecture/openframe-client-core/machine-id-service/machine-id-service.md) - Provides a locally generated, persistent machine identity
- [Machine Heartbeat Publisher](./reference/architecture/openframe-client-core/machine-heartbeat-publisher/machine-heartbeat-publisher.md) - Creates and publishes a lightweight liveness message
- [Deactivation Service](./reference/architecture/openframe-client-core/deactivation-service/deactivation-service.md) - Safety controller for a tenant that is no longer available
- [Deregistration Service](./reference/architecture/openframe-client-core/deregistration-service/deregistration-service.md) - Reports an uninstalling client to the platform before data removal
- [Platform Uninstall](./reference/architecture/openframe-client-core/platform-uninstall/platform-uninstall.md) - Cleanup workflow for Windows and macOS

  > The reference tree includes many more Rust client modules (registration models, platform-specific installers, package-manager matchers, and tool-update strategies) under `./reference/architecture/openframe-client-core/`. Browse the directory for the full list.

**Config server:**

- [Openframe Config Core](./reference/architecture/openframe-config-core/openframe-config-core.md) - The configuration-server foundation used by the `openframe-config` service

**Gateway and management:**

- [Openframe Gateway Service Core](./reference/architecture/openframe-gateway-service-core/openframe-gateway-service-core.md) - The reusable gateway runtime used by the `openframe-gateway` service
- [Openframe Management Service Core](./reference/architecture/openframe-management-service-core/openframe-management-service-core.md) - The management-plane runtime used by the `openframe-management` service
- [Openframe External Api Service Core](./reference/architecture/openframe-external-api-service-core/openframe-external-api-service-core.md) - The reusable Spring MVC and domain-integration layer for the external REST API
- [Openframe Notification Mail](./reference/architecture/openframe-notification-mail/openframe-notification-mail.md) - Application-facing email delivery abstraction

**Shared core libraries:**

- [Openframe Core](./reference/architecture/openframe-core/openframe-core.md) - The shared Java foundation consumed by the tenant services
  - [Email Policy](./reference/architecture/openframe-core/email-policy.md) - Safeguard for identifying disposable email domains
  - [Jackson Compatibility](./reference/architecture/openframe-core/jackson-compatibility.md) - Preserves Jackson 2 behavior while the platform uses Jackson 3 APIs
  - [Shared Utilities](./reference/architecture/openframe-core/shared-utilities.md) - Reusable utility layer of `openframe-core`
  - [Validation](./reference/architecture/openframe-core/validation.md) - Reusable input-validation primitives
- [Openframe Data Device Aspect](./reference/architecture/openframe-data-device-aspect/openframe-data-device-aspect.md) - Keeps device-oriented analytical data synchronized
- [Openframe Data Redis](./reference/architecture/openframe-data-redis/openframe-data-redis.md) - Redis integration module consumed by the OpenFrame API service
- [Openframe Data Mongo Reactive](./reference/architecture/openframe-data-mongo-reactive/openframe-data-mongo-reactive.md) - Reactive MongoDB persistence module
- [Openframe Data Mongo Common](./reference/architecture/openframe-data-mongo-common/openframe-data-mongo-common.md) - Shared MongoDB domain-model and persistence-support module
  - [Audit Conversion](./reference/architecture/openframe-data-mongo-common/audit-conversion.md) - MongoDB value converter for audit-oriented JSON text
  - [Device Documents](./reference/architecture/openframe-data-mongo-common/device-documents.md) - MongoDB document model for managed devices
  - [Organization Onboarding](./reference/architecture/openframe-data-mongo-common/organization-onboarding.md) - Shared document value objects for organization onboarding
  - [Package Search Tenancy](./reference/architecture/openframe-data-mongo-common/package-search-tenancy.md) - Package-catalog persistence slice
  - [Ticket Toolagent](./reference/architecture/openframe-data-mongo-common/ticket-toolagent.md) - Vocabulary for ticket ownership, activity, and tool-agent installation
- [Openframe Data Mongo Sync](./reference/architecture/openframe-data-mongo-sync/openframe-data-mongo-sync.md) - The synchronous MongoDB persistence module. This module groups dozens of repository families (agent, assignment, audit, auth-user, connector, delivery, device, email, event, feature-flags, knowledgebase, notification, OAuth, onboarding, organization, push-device, RMM, sequence, ticket, time-tracking, tool, and user repositories, plus the RMM software-matching sub-pipeline with Brew matching, manager matchers, and program correlation). Browse `./reference/architecture/openframe-data-mongo-sync/` for the complete list.
- [Sdk Fleetmdm](./reference/architecture/sdk-fleetmdm/sdk-fleetmdm.md) - The tenant repository's Java-facing model boundary for Fleet MDM data
- [Openframe Tool Agent Nats Installation](./reference/architecture/openframe-tool-agent-nats-installation/openframe-tool-agent-nats-installation.md) - Runtime command-argument preparation for integrated tool agents

**Stream processing:**

- [Openframe Stream Service Core](./reference/architecture/openframe-stream-service-core/openframe-stream-service-core.md) - The stream-processing library used by the Openframe Stream application
- [Configuration And Kafka Streams](./reference/architecture/openframe-stream-service-core/configuration_and_kafka_streams.md) - Configures the stream-processing runtime and defines the enrichment topology
- [Event Deserializers](./reference/architecture/openframe-stream-service-core/event_deserializers.md) - Converts heterogeneous events into normalized records
- [Event Handlers And Destinations](./reference/architecture/openframe-stream-service-core/event_handlers_and_destinations.md) - Event-routing and persistence layer consuming Debezium change events
- [Enrichment And Software Reconciliation](./reference/architecture/openframe-stream-service-core/enrichment_and_software_reconciliation.md) - Adds tenant, organization, machine, execution, and software context
- [Audit And Access Events](./reference/architecture/openframe-stream-service-core/audit_and_access_events/audit_and_access_events.md) - Normalizes identity changes, cloud-provider audit records, and MeshCentral events
- [Execution And Operating-System Events](./reference/architecture/openframe-stream-service-core/execution_and_os_events/execution_and_os_events.md) - Normalizes command, script, and OS update history events
- [Fleet Events](./reference/architecture/openframe-stream-service-core/fleet_events/fleet_events.md) - Normalizes Fleet MDM activity and result records
- [Shared Normalization](./reference/architecture/openframe-stream-service-core/shared_normalization/shared_normalization.md) - Reusable pipeline used by most Event Deserializers

**Test service core:**

- [Openframe Test Service Core](./reference/architecture/openframe-test-service-core/openframe-test-service-core.md) - Shared Java test-support module used by the `openframe-test` service
- [Core Tests](./reference/architecture/openframe-test-service-core/core-tests/core-tests.md) - Central integration-test grouping covering tenant-facing workflows, including:
  - [Ai And Knowledgebase Tests](./reference/architecture/openframe-test-service-core/core-tests/ai-and-knowledgebase-tests/ai-and-knowledgebase-tests.md)
  - [Api And Stats Tests](./reference/architecture/openframe-test-service-core/core-tests/api-and-stats-tests/api-and-stats-tests.md)
  - [Assignments And Dialogs Tests](./reference/architecture/openframe-test-service-core/core-tests/assignments-and-dialogs-tests/assignments-and-dialogs-tests.md)
  - [Device Management Tests](./reference/architecture/openframe-test-service-core/core-tests/device-management-tests/device-management-tests.md)
  - [Integration And Frontend Tests](./reference/architecture/openframe-test-service-core/core-tests/integration-and-frontend-tests/integration-and-frontend-tests.md)
  - [Logs And Notifications Tests](./reference/architecture/openframe-test-service-core/core-tests/logs-and-notifications-tests/logs-and-notifications-tests.md)
  - [Organization And Onboarding Tests](./reference/architecture/openframe-test-service-core/core-tests/organization-and-onboarding-tests/organization-and-onboarding-tests.md)
  - [Package And Software Tests](./reference/architecture/openframe-test-service-core/core-tests/package-and-software-tests/package-and-software-tests.md)
  - [Policy Management Tests](./reference/architecture/openframe-test-service-core/core-tests/policy-management-tests/policy-management-tests.md)
  - [Remote Access Tests](./reference/architecture/openframe-test-service-core/core-tests/remote-access-tests/remote-access-tests.md)
  - [Script Scheduling And Execution Tests](./reference/architecture/openframe-test-service-core/core-tests/script-scheduling-and-execution-tests/script-scheduling-and-execution-tests.md)
  - [Tickets And Timetracking Tests](./reference/architecture/openframe-test-service-core/core-tests/tickets-and-timetracking-tests/tickets-and-timetracking-tests.md)
  - [User And Auth Tests](./reference/architecture/openframe-test-service-core/core-tests/user-and-auth-tests/user-and-auth-tests.md)
- [External Api Tests](./reference/architecture/openframe-test-service-core/external-api-tests/external-api-tests.md) - End-to-end contract suite for the External API
- [Ai Tests Mingo](./reference/architecture/openframe-test-service-core/ai-tests-mingo/ai-tests-mingo.md) - End-to-end validation suite for Mingo, OpenFrame's administrative AI assistant
- [Ai Tests Fae](./reference/architecture/openframe-test-service-core/ai-tests-fae/ai-tests-fae.md) - End-to-end verification suite for Fae, the client-facing AI assistant
- [Test Runner](./reference/architecture/openframe-test-service-core/test-runner/test-runner.md) - Reusable JUnit Platform orchestration layer
- [Auth Flow](./reference/architecture/openframe-test-service-core/auth-flow/auth-flow.md) - Reusable authentication test abstraction
- [Ui Login Flow](./reference/architecture/openframe-test-service-core/ui-login-flow/ui-login-flow.md) - Reusable Playwright workflow for authenticating a browser session
- [Ui Pages](./reference/architecture/openframe-test-service-core/ui-pages/ui-pages.md) - Browser-automation page-object layer
- [Slack Integration](./reference/architecture/openframe-test-service-core/slack-integration/slack-integration.md) - Publishes one consolidated report per JUnit test-plan execution
- [Helpers](./reference/architecture/openframe-test-service-core/helpers/helpers.md) - Reusable Rest Assured filters for integration tests
- [Db Collections](./reference/architecture/openframe-test-service-core/db-collections/db-collections.md) - Synchronous MongoDB access helpers for the test service

  > Many DTO modules (device, execution, fleet, invitation, knowledgebase, notification, package-search, remote-access, schedule, script, software, ticket, time-tracking) back these test suites — browse `./reference/architecture/openframe-test-service-core/` for the full list.

### Diagrams

Visual documentation - View Mermaid diagrams in: `./diagrams/architecture/`

These diagrams map one-to-one to the reference architecture modules above (for example `agent-auth-service.mmd`, `execution-service.mmd`, `openframe-client-core.mmd`) and show the internal structure and relationships of each module.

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
