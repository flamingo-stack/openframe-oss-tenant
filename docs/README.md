# OpenFrame OSS Tenant Documentation

Welcome to the documentation for **OpenFrame OSS Tenant** — the deployable, multi-service tenant platform behind [OpenFrame](https://openframe.ai) ([flamingo.run/openframe](https://www.flamingo.run/openframe)), part of the [Flamingo](https://flamingo.run) AI-powered MSP platform.

[![OpenFrame Product Walkthrough (Beta Access)](https://img.youtube.com/vi/awc-yAnkhIo/maxresdefault.jpg)](https://www.youtube.com/watch?v=awc-yAnkhIo)

## 📚 Table of Contents

### Getting Started

- [Introduction](./getting-started/introduction.md) - OpenFrame OSS Tenant is the deployable, multi-service tenant platform behind OpenFrame
- [Prerequisites](./getting-started/prerequisites.md) - What you need installed, provisioned, and configured before working with OpenFrame OSS Tenant
- [Quick Start](./getting-started/quick-start.md) - Fast path to running OpenFrame OSS Tenant services
- [First Steps](./getting-started/first-steps.md) - What to do after you have OpenFrame OSS Tenant running, including configuration checks and key features worth exploring

### Development

- [Development Overview](./development/README.md) - Entry point for developers working on OpenFrame OSS Tenant
- [Architecture Overview](./development/architecture/README.md) - OpenFrame OSS Tenant is the deployable, multi-service tenant platform for OpenFrame, an AI-driven MSP platform
- [Contributing Guidelines](./development/contributing/guidelines.md) - How to contribute to OpenFrame OSS Tenant's Spring Boot services and Rust client
- [Security](./development/security/README.md) - Authentication, authorization, data-protection, input-validation, and secrets-management patterns used across OpenFrame OSS Tenant
- [Development Environment Setup](./development/setup/environment.md) - Setting up a local workstation for developing OpenFrame OSS Tenant
- [Local Development](./development/setup/local-development.md) - Cloning OpenFrame OSS Tenant, bringing up services locally, hot reload, and debugger configuration
- [Testing](./development/testing/README.md) - Testing approach across the Maven multi-module Java project and Rust client

### Reference

Reference docs are generated from the actual source code and live in `./reference/architecture/`.

**Core Overview**
- [OpenFrame OSS Tenant](./reference/architecture/README.md) - Top-level architecture of the deployable, multi-service tenant platform
- [Ecosystem: OpenFrame OSS Tenant](./reference/architecture/ecosystem.md) - Published artifacts, upstream dependencies, and delivery chain

**OpenFrame API Service Core**
- [Openframe Api Lib](./reference/architecture/openframe-api-lib/openframe-api-lib.md) - Shared Java API-domain library: request/response models, validation contracts, read-model queries
- [Openframe Api Service Core](./reference/architecture/openframe-api-service-core/openframe-api-service-core.md) - Shared Spring service layer for the OpenFrame API
- [Api Agentkey Services](./reference/architecture/openframe-api-service-core/api-agentkey-services/api-agentkey-services.md) - Service-layer strategies to read and rotate agent authentication keys
- [Api Config](./reference/architecture/openframe-api-service-core/api-config/api-config.md) - Spring configuration boundary for the OpenFrame API service
- [Api Controllers](./reference/architecture/openframe-api-service-core/api-controllers/api-controllers.md) - HTTP boundary for the OpenFrame API service
  - [Agent Credentials](./reference/architecture/openframe-api-service-core/api-controllers/agent_credentials.md) - Endpoints to read, rotate, and generate agent credentials
  - [Content And Operations](./reference/architecture/openframe-api-service-core/api-controllers/content_and_operations.md) - Three focused HTTP capabilities in the OpenFrame API service
  - [Device And Agent Operations](./reference/architecture/openframe-api-service-core/api-controllers/device_and_agent_operations.md) - Managing device status, OpenFrame clients, and tool agents
  - [Identity And Tenant Administration](./reference/architecture/openframe-api-service-core/api-controllers/identity_and_tenant_administration.md) - Administrative HTTP boundary for users, organizations, invitations, API keys, sign-on
- [Api Datafetchers](./reference/architecture/openframe-api-service-core/api-datafetchers/api-datafetchers.md) - GraphQL boundary for the OpenFrame API service
  - [Api Datafetchers Rmm](./reference/architecture/openframe-api-service-core/api-datafetchers-rmm/api-datafetchers-rmm.md) - GraphQL resolver layer for remote monitoring and management (RMM)
- [Api Dataloaders](./reference/architecture/openframe-api-service-core/api-dataloaders/api-dataloaders.md) - Request-scoped batching adapters for the OpenFrame GraphQL API
  - [Batch Lookups](./reference/architecture/openframe-api-service-core/api-dataloaders/batch-lookups.md) - GraphQL DataLoader implementations to resolve related objects and aggregates
  - [Batch Lookups (nested)](./reference/architecture/openframe-api-service-core/api-dataloaders/api-dataloaders/batch-lookups/batch-lookups.md) - 13 Netflix DGS `BatchLoader` implementations
- [Api Domain Validation](./reference/architecture/openframe-api-service-core/api-domain-validation/api-domain-validation.md) - Extension point to determine whether supplied domains already exist
- [Api Dto](./reference/architecture/openframe-api-service-core/api-dto/api-dto.md) - Typed request, response, filter, sorting, and identity payloads
  - [Audit](./reference/architecture/openframe-api-service-core/api-dto/audit.md) - GraphQL-facing input types to filter and sort log records
  - [Force](./reference/architecture/openframe-api-service-core/api-dto/force.md) - DTOs for requesting immediate client/tool-agent updates
  - [Invitation](./reference/architecture/openframe-api-service-core/api-dto/invitation.md) - API request object to update an invitation's status
  - [Oauth](./reference/architecture/openframe-api-service-core/api-dto/oauth.md) - DTOs for authorization-code and social-provider authentication flows
  - [Oidc](./reference/architecture/openframe-api-service-core/api-dto/oidc.md) - DTOs for OpenID Connect discovery and user-information exchange
  - [Organization](./reference/architecture/openframe-api-service-core/api-dto/organization.md) - Typed sorting vocabulary for the Organizations GraphQL query
  - [Audit (nested)](./reference/architecture/openframe-api-service-core/api-dto/api-dto/audit/audit.md) - GraphQL input DTOs for filtering/sorting log records
  - [Force (nested)](./reference/architecture/openframe-api-service-core/api-dto/api-dto/force/force.md) - Targeted update requests and tool-agent update results
  - [Invitation (nested)](./reference/architecture/openframe-api-service-core/api-dto/api-dto/invitation/invitation.md) - `UpdateInvitationStatusRequest` mutable DTO
  - [OAuth (nested)](./reference/architecture/openframe-api-service-core/api-dto/api-dto/oauth/oauth.md) - Authorization-code and token-exchange payloads
  - [OIDC (nested)](./reference/architecture/openframe-api-service-core/api-dto/api-dto/oidc/oidc.md) - Provider discovery and user-information payloads
  - [Organization (nested)](./reference/architecture/openframe-api-service-core/api-dto/api-dto/organization/organization.md) - Organization sorting vocabulary
- [Api Packagesearch Services](./reference/architecture/openframe-api-service-core/api-packagesearch-services/api-packagesearch-services.md) - Server-side abstraction for searching software packages across package managers
  - [Package Manager Clients](./reference/architecture/openframe-api-service-core/api-packagesearch-services/package_manager_clients.md) - Package-search integration client contract
  - [Package Manager Clients (nested)](./reference/architecture/openframe-api-service-core/api-packagesearch-services/api_packagesearch_services/package_manager_clients/package_manager_clients.md) - Package-search integration implementation details
- [Api Processor Services](./reference/architecture/openframe-api-service-core/api-processor-services/api-processor-services.md) - Default post-processing extension points for the OpenFrame API service
- [Api Relay](./reference/architecture/openframe-api-service-core/api-relay/api-relay.md) - GraphQL relay integration for the OpenFrame API service
- [Api Tenant Domain Provider](./reference/architecture/openframe-api-service-core/api-tenant-domain-provider/api-tenant-domain-provider.md) - Supplies the tenant domain for the current HTTP request

**Authorization, External API, Gateway, Management, Stream Service Cores**
- [Openframe Authorization Service Core](./reference/architecture/openframe-authorization-service-core/openframe-authorization-service-core.md) - Reusable authorization-server implementation for `openframe-authorization-server`
- [Openframe External Api Service Core](./reference/architecture/openframe-external-api-service-core/openframe-external-api-service-core.md) - Reusable Spring MVC and domain-integration layer for the External API
- [Openframe Gateway Service Core](./reference/architecture/openframe-gateway-service-core/openframe-gateway-service-core.md) - Reusable reactive gateway layer for the OpenFrame Gateway service
- [Openframe Idp Configuration](./reference/architecture/openframe-idp-configuration/openframe-idp-configuration.md) - Initializes and reconciles the OAuth client used by the OpenFrame gateway
- [Openframe Management Service Core](./reference/architecture/openframe-management-service-core/openframe-management-service-core.md) - Management-plane runtime used by the `openframe-management` service
- [Openframe Stream Service Core](./reference/architecture/openframe-stream-service-core/openframe-stream-service-core.md) - Event-ingestion and normalization layer for the `openframe-stream` service
  - [Configuration](./reference/architecture/openframe-stream-service-core/configuration.md) - Spring configuration layer for the stream service core
  - [Deserializers](./reference/architecture/openframe-stream-service-core/deserializers.md) - Converts event records into the canonical Debezium message model
  - [Enrichment And Streams](./reference/architecture/openframe-stream-service-core/enrichment_and_streams.md) - Event-enrichment boundary
  - [Handlers](./reference/architecture/openframe-stream-service-core/handlers.md) - Event-processing layer
  - [Software CDC](./reference/architecture/openframe-stream-service-core/software_cdc.md) - Fleet MDM software-inventory synchronization via Debezium change events

**OpenFrame Client (Java Side)**
- [Openframe Client Core Java](./reference/architecture/openframe-client-core-java/openframe-client-core-java.md) - Shared client-runtime functionality used by the OpenFrame Client service
- [Agent Registration Processors](./reference/architecture/openframe-client-core-java/agent-registration-processors/agent-registration-processors.md) - Default post-processing hook for agent registration
- [Agent Registration Services](./reference/architecture/openframe-client-core-java/agent-registration-services/agent-registration-services.md) - Coordinates work performed when a client registers a machine
- [Agent Registration Transformers](./reference/architecture/openframe-client-core-java/agent-registration-transformers/agent-registration-transformers.md) - Normalizes tool-specific agent identifiers during registration
  - [Fleet Mdm Transformer](./reference/architecture/openframe-client-core-java/agent-registration-transformers/fleet-mdm-transformer.md) - Resolves Fleet MDM agent identifiers into Fleet host IDs
  - [Meshcentral Transformer](./reference/architecture/openframe-client-core-java/agent-registration-transformers/meshcentral-transformer.md) - Converts MeshCentral agent identifiers
  - [Transformer Contract](./reference/architecture/openframe-client-core-java/agent-registration-transformers/transformer-contract.md) - Extension point for tool-specific identifier conversion
- [Auth Services](./reference/architecture/openframe-client-core-java/auth-services/auth-services.md) - Machine-facing authentication support for the client runtime
- [Config](./reference/architecture/openframe-client-core-java/config/config.md) - Spring Boot configuration for the client service
- [Controller](./reference/architecture/openframe-client-core-java/controller/controller.md) - HTTP boundary for the client service
- [Core Listeners](./reference/architecture/openframe-client-core-java/core-listeners/core-listeners.md) - Event-ingestion boundary for machine, user, and delivery events
- [Delivery Listeners](./reference/architecture/openframe-client-core-java/delivery-listeners/delivery-listeners.md) - Event-ingestion boundary for machine delivery work
- [Device Lifecycle Service](./reference/architecture/openframe-client-core-java/device-lifecycle-service/device-lifecycle-service.md) - Promotes a device from `PENDING` to `MANAGED`
- [Dto](./reference/architecture/openframe-client-core-java/dto/dto.md) - Data-transfer objects used by the client service
- [Feature Flags Datafetcher](./reference/architecture/openframe-client-core-java/feature-flags-datafetcher/feature-flags-datafetcher.md) - Exposes tenant-specific feature flags via GraphQL
- [Metrics](./reference/architecture/openframe-client-core-java/metrics/metrics.md) - Operational telemetry for the `DEVICE_ONLINE` dispatch queue
- [Osupdate Parsers](./reference/architecture/openframe-client-core-java/osupdate-parsers/osupdate-parsers.md) - Converts OS update reports into normalized data objects
- [Osupdate Services](./reference/architecture/openframe-client-core-java/osupdate-services/osupdate-services.md) - Device-side OS update domain services
- [Package Adopt Listeners](./reference/architecture/openframe-client-core-java/package-adopt-listeners/package-adopt-listeners.md) - Receives package-adoption status events from agents
- [Package Update Listeners](./reference/architecture/openframe-client-core-java/package-update-listeners/package-update-listeners.md) - Event-driven backend boundary for software package updates
  - [Package Update Listeners (nested)](./reference/architecture/openframe-client-core-java/package-update-listeners/package_update_listeners.md) - Processes package-update status events
- [Publisher](./reference/architecture/openframe-client-core-java/publisher/publisher.md) - Sends command-result events to the Kafka bus
- [Rmm Listeners](./reference/architecture/openframe-client-core-java/rmm-listeners/rmm-listeners.md) - Inbound event boundary for RMM activity
  - [Device Online Arming](./reference/architecture/openframe-client-core-java/rmm-listeners/device-online-arming.md) - Prepares active RMM scripts for one-time execution on matching devices
  - [Jetstream Listeners](./reference/architecture/openframe-client-core-java/rmm-listeners/jetstream-listeners.md) - RMM message consumers connecting to NATS JetStream
  - [Result Listeners](./reference/architecture/openframe-client-core-java/rmm-listeners/result-listeners.md) - Consumes remote-management execution results from NATS
- [Rmm Services](./reference/architecture/openframe-client-core-java/rmm-services/rmm-services.md) - Remote monitoring and management execution layer
  - [Bootstrap And Eligibility](./reference/architecture/openframe-client-core-java/rmm-services/bootstrap-and-eligibility.md) - Package-manager bootstrap execution coordination
  - [Scheduling](./reference/architecture/openframe-client-core-java/rmm-services/scheduling.md) - Device-local scheduling for RMM script execution
  - [Software Dispatch](./reference/architecture/openframe-client-core-java/rmm-services/software-dispatch.md) - Software-management execution path
- [Rmm Watchdog Services](./reference/architecture/openframe-client-core-java/rmm-watchdog-services/rmm-watchdog-services.md) - Delivery-recovery boundary that re-emits undelivered messages
- [Scheduler](./reference/architecture/openframe-client-core-java/scheduler/scheduler.md) - Periodic-work orchestration layer for the client service

**OpenFrame Client (Rust Core)**
- [Openframe Client Core](./reference/architecture/openframe-client-core/openframe-client-core.md) - Rust client subsystem used to install, authenticate, register, run, update, monitor, and uninstall OpenFrame clients
- [Auth Client](./reference/architecture/openframe-client-core/auth-client/auth-client.md) - Asynchronous OAuth token acquisition
- [Banner](./reference/architecture/openframe-client-core/banner/banner.md) - Client startup banner
- [Cli Entrypoint](./reference/architecture/openframe-client-core/cli-entrypoint/cli-entrypoint.md) - Command-line boundary for the client
- [Config Core](./reference/architecture/openframe-client-core/config-core/config-core.md) - Centralizes service-stop timing, retry, timeout, and executable-replacement budgets
- [Core Client Structs](./reference/architecture/openframe-client-core/core-client-structs/core-client-structs.md) - Top-level Rust client state and configuration values
- [Doctor Checks](./reference/architecture/openframe-client-core/doctor-checks/doctor-checks.md) - Diagnostic check layer for the client
- [Doctor Core](./reference/architecture/openframe-client-core/doctor-core/doctor-core.md) - Orchestration layer for client diagnostics
- [Doctor Healing](./reference/architecture/openframe-client-core/doctor-healing/doctor-healing.md) - Remediation coordinator for diagnostic workflows
  - [Doctor Healing Webview2](./reference/architecture/openframe-client-core/doctor-healing-webview2/doctor-healing-webview2.md) - Windows-specific WebView2 Runtime remediation
- [Executor Core](./reference/architecture/openframe-client-core/executor-core/executor-core.md) - Platform-neutral contract for running scripts
  - [Executor Unix](./reference/architecture/openframe-client-core/executor-unix/executor-unix.md) - Unix-specific script runner
  - [Executor Windows](./reference/architecture/openframe-client-core/executor-windows/executor-windows.md) - Windows-specific script execution adapter
- [Http Client Factory](./reference/architecture/openframe-client-core/http-client-factory/http-client-factory.md) - Creates the outbound HTTP client for the agent
- [Installation Initial Config Service](./reference/architecture/openframe-client-core/installation-initial-config-service/installation-initial-config-service.md) - Prepares initial configuration during installation
- [Listener Command Core](./reference/architecture/openframe-client-core/listener-command-core/listener-command-core.md) - Command-dispatch runtime for the client agent
  - [Listener Command Handlers](./reference/architecture/openframe-client-core/listener-command-handlers/listener-command-handlers.md) - Converts machine-scoped commands into guarded operations
  - [Listener Command Package Adopt](./reference/architecture/openframe-client-core/listener-command-package-adopt/listener-command-package-adopt.md) - Handles package-adoption commands
  - [Listener Command Package Update](./reference/architecture/openframe-client-core/listener-command-package-update/listener-command-package-update.md) - Accepts package-update commands
  - [Listener Command Restart](./reference/architecture/openframe-client-core/listener-command-restart/listener-command-restart.md) - Coordinates safe client restart
- [Listener Execution](./reference/architecture/openframe-client-core/listener-execution/listener-execution.md) - Inbound execution adapter for remote scripts
- [Listener Remote Access Message](./reference/architecture/openframe-client-core/listener-remote-access-message/listener-remote-access-message.md) - Reacts to remote-access events for a machine
- [Logging Core](./reference/architecture/openframe-client-core/logging-core/logging-core.md) - Process-wide logging bootstrap and observability boundary
  - [Logging Log Parser](./reference/architecture/openframe-client-core/logging-log-parser/logging-log-parser.md) - Converts log lines into structured, serializable entries
  - [Logging Log Rotation](./reference/architecture/openframe-client-core/logging-log-rotation/logging-log-rotation.md) - Manages bounded growth of the client log file
  - [Logging Log Source](./reference/architecture/openframe-client-core/logging-log-source/logging-log-source.md) - File-backed ingestion boundary for the logging pipeline
  - [Logging Metrics](./reference/architecture/openframe-client-core/logging-metrics/logging-metrics.md) - In-process metrics layer for the client
  - [Logging Nats Streaming](./reference/architecture/openframe-client-core/logging-nats-streaming/logging-nats-streaming.md) - Streams client logs to the tenant logging gateway over NATS/WebSocket
  - [Logging Shipping](./reference/architecture/openframe-client-core/logging-shipping/logging-shipping.md) - Asynchronous batching to forward logs to an HTTP endpoint
- [Metrics Init](./reference/architecture/openframe-client-core/metrics-init/metrics-init.md) - Startup entry point for metrics collection
- [Monitoring Permissions](./reference/architecture/openframe-client-core/monitoring-permissions/monitoring-permissions.md) - Periodic permission-health monitor
- [Registration Client](./reference/architecture/openframe-client-core/registration-client/registration-client.md) - HTTP operations for establishing and removing machine registration
- [Remote Access Client](./reference/architecture/openframe-client-core/remote-access-client/remote-access-client.md) - Applies a device-specific remote-access mode override
- [Service Adapter](./reference/architecture/openframe-client-core/service-adapter/service-adapter.md) - Cross-platform interface for installing/starting/stopping/removing the client service
  - [Service Core](./reference/architecture/openframe-client-core/service-core/service-core.md) - Lifecycle boundary for the client daemon
- [System Info](./reference/architecture/openframe-client-core/system-info/system-info.md) - Thread-safe system metrics collector
- [Tool Api Client](./reference/architecture/openframe-client-core/tool-api-client/tool-api-client.md) - Authenticated HTTP adapter to retrieve tool assets

  **Platform Adapters** (`platform-*`)
  - [Platform App Bundle](./reference/architecture/openframe-client-core/platform-app-bundle/platform-app-bundle.md) - macOS bundle metadata inspection
  - [Platform App Close](./reference/architecture/openframe-client-core/platform-app-close/platform-app-close.md) - Process lifecycle operations for stopping/restarting applications
  - [Platform Apps Entry](./reference/architecture/openframe-client-core/platform-apps-entry/platform-apps-entry.md) - Windows Apps & Features registration
  - [Platform Binary Version](./reference/architecture/openframe-client-core/platform-binary-version/platform-binary-version.md) - Reports the semantic version of a client executable
  - [Platform Binary Writer](./reference/architecture/openframe-client-core/platform-binary-writer/platform-binary-writer.md) - Platform-aware file replacement primitive
  - [Platform Chat Channel Macos](./reference/architecture/openframe-client-core/platform-chat-channel-macos/platform-chat-channel-macos.md) - macOS local communication channel for OpenFrame Chat
  - [Platform Chat Channel Windows](./reference/architecture/openframe-client-core/platform-chat-channel-windows/platform-chat-channel-windows.md) - Windows transport for chat tool exchange
  - [Platform Detached Process](./reference/architecture/openframe-client-core/platform-detached-process/platform-detached-process.md) - Platform-specific process-launching primitive
  - [Platform Directories](./reference/architecture/openframe-client-core/platform-directories/platform-directories.md) - Cross-platform filesystem location abstraction
  - [Platform Dmg Extractor](./reference/architecture/openframe-client-core/platform-dmg-extractor/platform-dmg-extractor.md) - Asynchronous service for unpacking macOS DMG files
  - [Platform File Acl](./reference/architecture/openframe-client-core/platform-file-acl/platform-file-acl.md) - Windows-specific filesystem permission helpers
  - [Platform File Lock](./reference/architecture/openframe-client-core/platform-file-lock/platform-file-lock.md) - Windows diagnostics for locked files
  - [Platform Installation Detector](./reference/architecture/openframe-client-core/platform-installation-detector/platform-installation-detector.md) - Identifies whether a tool is already installed as a system service
  - [Platform Machine Info Persistence](./reference/architecture/openframe-client-core/platform-machine-info-persistence/platform-machine-info-persistence.md) - Platform-specific credential store
  - [Platform Os Updates](./reference/architecture/openframe-client-core/platform-os-updates/platform-os-updates.md) - Platform boundary for collecting OS update information
    - [Platform Os Updates Windows Gate](./reference/architecture/openframe-client-core/platform-os-updates-windows-gate/platform-os-updates-windows-gate.md) - Windows OS update eligibility
    - [Platform Os Updates Windows Model](./reference/architecture/openframe-client-core/platform-os-updates-windows-model/platform-os-updates-windows-model.md) - Windows OS update inventory schema
    - [Platform Os Updates Windows Read](./reference/architecture/openframe-client-core/platform-os-updates-windows-read/platform-os-updates-windows-read.md) - Collects Windows OS update inventory
  - [Platform Os Version](./reference/architecture/openframe-client-core/platform-os-version/platform-os-version.md) - Platform-aware OS version/build value object
  - [Platform Permissions](./reference/architecture/openframe-client-core/platform-permissions/platform-permissions.md) - Cross-platform permission management
  - [Platform Powershell](./reference/architecture/openframe-client-core/platform-powershell/platform-powershell.md) - Windows PowerShell executable resolution
  - [Platform Preferences Writer](./reference/architecture/openframe-client-core/platform-preferences-writer/platform-preferences-writer.md) - Translates options into preference key-value pairs
  - [Platform Process Snapshot](./reference/architecture/openframe-client-core/platform-process-snapshot/platform-process-snapshot.md) - Cross-platform process-inspection boundary
  - [Platform System Service](./reference/architecture/openframe-client-core/platform-system-service/platform-system-service.md) - Platform-neutral service lifecycle interface
  - [Platform Tool Updater Core](./reference/architecture/openframe-client-core/platform-tool-updater-core/platform-tool-updater-core.md) - Coordinates tool updates and installation-mode migrations
    - [Platform Tool Updater Gui App](./reference/architecture/openframe-client-core/platform-tool-updater-gui-app/platform-tool-updater-gui-app.md) - GUI-application update strategy
    - [Platform Tool Updater Migration](./reference/architecture/openframe-client-core/platform-tool-updater-migration/platform-tool-updater-migration.md) - Coordinates installation-format migrations
    - [Platform Tool Updater Migration Standard To Gui App](./reference/architecture/openframe-client-core/platform-tool-updater-migration-standard-to-gui-app/platform-tool-updater-migration-standard-to-gui-app.md) - Migrates a tool from Standard to GuiApp model
    - [Platform Tool Updater Service](./reference/architecture/openframe-client-core/platform-tool-updater-service/platform-tool-updater-service.md) - Service-installation update strategy
    - [Platform Tool Updater Standard](./reference/architecture/openframe-client-core/platform-tool-updater-standard/platform-tool-updater-standard.md) - Standard binary replacement strategy
  - [Platform Uninstall](./reference/architecture/openframe-client-core/platform-uninstall/platform-uninstall.md) - Coordinates service removal and cleanup
  - [Platform Update Scripts Macos](./reference/architecture/openframe-client-core/platform-update-scripts-macos/platform-update-scripts-macos.md) - macOS self-update payload
  - [Platform Update Scripts Windows](./reference/architecture/openframe-client-core/platform-update-scripts-windows/platform-update-scripts-windows.md) - Windows self-update PowerShell script template
  - [Platform Updater Launcher Core](./reference/architecture/openframe-client-core/platform-updater-launcher-core/platform-updater-launcher-core.md) - Platform-neutral contract for starting the updater
    - [Platform Updater Launcher Linux](./reference/architecture/openframe-client-core/platform-updater-launcher-linux/platform-updater-launcher-linux.md) - Linux-specific launch adapter
    - [Platform Updater Launcher Macos](./reference/architecture/openframe-client-core/platform-updater-launcher-macos/platform-updater-launcher-macos.md) - macOS self-update process launcher
    - [Platform Updater Launcher Windows](./reference/architecture/openframe-client-core/platform-updater-launcher-windows/platform-updater-launcher-windows.md) - Windows detached updater launcher
  - [Platform User Session Macos](./reference/architecture/openframe-client-core/platform-user-session-macos/platform-user-session-macos.md) - macOS process and session primitives
  - [Platform Windows Cleanup](./reference/architecture/openframe-client-core/platform-windows-cleanup/platform-windows-cleanup.md) - Removes the client binary after process exit
  - [Platform Windows Path Migration](./reference/architecture/openframe-client-core/platform-windows-path-migration/platform-windows-path-migration.md) - One-time repair of the machine-wide Windows `PATH`

  **Models** (wire and persisted data contracts)
  - [Models Agent](./reference/architecture/openframe-client-core/models-agent/models-agent.md) - Persisted configuration record for a client agent
  - [Models Agent Registration](./reference/architecture/openframe-client-core/models-agent-registration/models-agent-registration.md) - Wire model for agent registration
  - [Models Agent Registration Response](./reference/architecture/openframe-client-core/models-agent-registration-response/models-agent-registration-response.md) - Deserialization model for successful registration
  - [Models Agent Token Response](./reference/architecture/openframe-client-core/models-agent-token-response/models-agent-token-response.md) - Model carrying authentication tokens
  - [Models Delivery](./reference/architecture/openframe-client-core/models-delivery/models-delivery.md) - Wire structures and subject naming for delivery outcomes
  - [Models Device Tag](./reference/architecture/openframe-client-core/models-device-tag/models-device-tag.md) - Normalized representation of device tags
  - [Models Download Configuration](./reference/architecture/openframe-client-core/models-download-configuration/models-download-configuration.md) - Platform-aware metadata to download/install artifacts
  - [Models Execution](./reference/architecture/openframe-client-core/models-execution/models-execution.md) - Wire models and execution contracts for commands and scripts
  - [Models Feature Flags](./reference/architecture/openframe-client-core/models-feature-flags/models-feature-flags.md) - Typed feature-toggle model
  - [Models Hostname Report Message](./reference/architecture/openframe-client-core/models-hostname-report-message/models-hostname-report-message.md) - Payload to report a device hostname
  - [Models Initial Configuration](./reference/architecture/openframe-client-core/models-initial-configuration/models-initial-configuration.md) - Installation-time and early-runtime configuration model
  - [Models Installed Tool](./reference/architecture/openframe-client-core/models-installed-tool/models-installed-tool.md) - Durable representation of an installed tool
  - [Models Machine Heartbeat Message](./reference/architecture/openframe-client-core/models-machine-heartbeat-message/models-machine-heartbeat-message.md) - Payload identifying the active heartbeat session
  - [Models Machine Timezone Message](./reference/architecture/openframe-client-core/models-machine-timezone-message/models-machine-timezone-message.md) - Payload reporting a machine's timezone
  - [Models Openframe Client Info](./reference/architecture/openframe-client-core/models-openframe-client-info/models-openframe-client-info.md) - Durable status record for the installed client
  - [Models Openframe Client Update Message](./reference/architecture/openframe-client-core/models-openframe-client-update-message/models-openframe-client-update-message.md) - Payload to request a client binary update
  - [Models Os Info Report Message](./reference/architecture/openframe-client-core/models-os-info-report-message/models-os-info-report-message.md) - Client-side message reporting OS information
  - [Models Os Version Number](./reference/architecture/openframe-client-core/models-os-version-number/models-os-version-number.md) - Value object to parse/compare dotted OS versions
  - [Models Package Adopt](./reference/architecture/openframe-client-core/models-package-adopt/models-package-adopt.md) - Wire model for a package-adoption command
  - [Models Package Adopt Status](./reference/architecture/openframe-client-core/models-package-adopt-status/models-package-adopt-status.md) - Serialized status event after package adoption
  - [Models Package Ref](./reference/architecture/openframe-client-core/models-package-ref/models-package-ref.md) - Canonical package identity for supported package managers
  - [Models Package Update](./reference/architecture/openframe-client-core/models-package-update/models-package-update.md) - Wire contract for a package-update order
  - [Models Package Update Status](./reference/architecture/openframe-client-core/models-package-update-status/models-package-update-status.md) - Wire-level event contract for package-update lifecycle
  - [Models Remote Access Mode](./reference/architecture/openframe-client-core/models-remote-access-mode/models-remote-access-mode.md) - Client-side value object for remote-access overrides
  - [Models Tool Agent Update Message](./reference/architecture/openframe-client-core/models-tool-agent-update-message/models-tool-agent-update-message.md) - Contract describing a tool-agent update and asset updates
  - [Models Tool Connection](./reference/architecture/openframe-client-core/models-tool-connection/models-tool-connection.md) - Relationship between a tool agent and the installed tool
  - [Models Tool Connection Message](./reference/architecture/openframe-client-core/models-tool-connection-message/models-tool-connection-message.md) - Payload published when reporting a tool connection
  - [Models Tool Installation Message](./reference/architecture/openframe-client-core/models-tool-installation-message/models-tool-installation-message.md) - Model for a tool-installation request
  - [Models Tool Installation Result](./reference/architecture/openframe-client-core/models-tool-installation-result/models-tool-installation-result.md) - Response model for a completed tool-installation
  - [Models Tool Uninstall Message](./reference/architecture/openframe-client-core/models-tool-uninstall-message/models-tool-uninstall-message.md) - Deserialization model for a tool-removal request
  - [Models Tool Version Overrides](./reference/architecture/openframe-client-core/models-tool-version-overrides/models-tool-version-overrides.md) - Compile-time lookup table for tool-agent version overrides
  - [Models Update State](./reference/architecture/openframe-client-core/models-update-state/models-update-state.md) - Durable record describing a client update

  **Services** (`services-*`, background workers and run managers)
  - [Services Agent Auth](./reference/architecture/openframe-client-core/services-agent-auth/services-agent-auth.md) - Authenticates a client agent and holds token state
  - [Services Agent Configuration](./reference/architecture/openframe-client-core/services-agent-configuration/services-agent-configuration.md) - Durable local configuration boundary for the agent
  - [Services Agent Registration](./reference/architecture/openframe-client-core/services-agent-registration/services-agent-registration.md) - First-time enrollment and reinstall recovery
  - [Services Agent Session](./reference/architecture/openframe-client-core/services-agent-session/services-agent-session.md) - Process-local session identifier
  - [Services Chat Channel](./reference/architecture/openframe-client-core/services-chat-channel/services-chat-channel.md) - Local request/response bridge for the chat tool
  - [Services Deactivation](./reference/architecture/openframe-client-core/services-deactivation/services-deactivation.md) - Protects an installed client from an unavailable tenant
  - [Services Delivery Results](./reference/architecture/openframe-client-core/services-delivery-results/services-delivery-results.md) - Client-side delivery-result boundary
  - [Services Deregistration](./reference/architecture/openframe-client-core/services-deregistration/services-deregistration.md) - Client-side portion of uninstall cleanup
  - [Services Device Data Fetcher](./reference/architecture/openframe-client-core/services-device-data-fetcher/services-device-data-fetcher.md) - Gathers identity and environment values
  - [Services Execution](./reference/architecture/openframe-client-core/services-execution/services-execution.md) - Client-side execution boundary for remote scripts
  - [Services Feature Flags](./reference/architecture/openframe-client-core/services-feature-flags/services-feature-flags.md) - Manages feature-flag state for the agent
  - [Services Github Download](./reference/architecture/openframe-client-core/services-github-download/services-github-download.md) - Archive download and extraction service
  - [Services Hostname Report Publisher](./reference/architecture/openframe-client-core/services-hostname-report-publisher/services-hostname-report-publisher.md) - Reports the machine's hostname
  - [Services Initial Authentication Processor](./reference/architecture/openframe-client-core/services-initial-authentication-processor/services-initial-authentication-processor.md) - Coordinates the first authentication attempt
  - [Services Initial Configuration](./reference/architecture/openframe-client-core/services-initial-configuration/services-initial-configuration.md) - File-backed storage for required startup configuration
  - [Services Installed Agent Message Publisher](./reference/architecture/openframe-client-core/services-installed-agent-message-publisher/services-installed-agent-message-publisher.md) - Publishes `InstalledAgentMessage`
  - [Services Installed Tools](./reference/architecture/openframe-client-core/services-installed-tools/services-installed-tools.md) - Durable local registry of installed tool agents
  - [Services Last Known Good](./reference/architecture/openframe-client-core/services-last-known-good/services-last-known-good.md) - Durable rollback protection
  - [Services Local Tls Config Provider](./reference/architecture/openframe-client-core/services-local-tls-config-provider/services-local-tls-config-provider.md) - Rustls config for local-CA development connections
  - [Services Log Key](./reference/architecture/openframe-client-core/services-log-key/services-log-key.md) - Manages the per-tenant log-streaming key
  - [Services Machine Heartbeat Publisher](./reference/architecture/openframe-client-core/services-machine-heartbeat-publisher/services-machine-heartbeat-publisher.md) - Sends periodic liveness messages
    - [Services Machine Heartbeat Run Manager](./reference/architecture/openframe-client-core/services-machine-heartbeat-run-manager/services-machine-heartbeat-run-manager.md) - Schedules the periodic heartbeat
  - [Services Machine Id](./reference/architecture/openframe-client-core/services-machine-id/services-machine-id.md) - Stable, locally generated machine identity
  - [Services Machine Timezone Publisher](./reference/architecture/openframe-client-core/services-machine-timezone-publisher/services-machine-timezone-publisher.md) - Reports the machine's IANA timezone
    - [Services Machine Timezone Run Manager](./reference/architecture/openframe-client-core/services-machine-timezone-run-manager/services-machine-timezone-run-manager.md) - Periodically resolves and reports timezone
  - [Services Mesh Self Heal](./reference/architecture/openframe-client-core/services-mesh-self-heal/services-mesh-self-heal.md) - Watches the MeshCentral agent log for failures
  - [Services Nats Connection Manager](./reference/architecture/openframe-client-core/services-nats-connection-manager/services-nats-connection-manager.md) - Owns the long-lived NATS connection
  - [Services Nats Message Publisher](./reference/architecture/openframe-client-core/services-nats-message-publisher/services-nats-message-publisher.md) - Publishing boundary for NATS and JetStream
  - [Services Openframe Client Info](./reference/architecture/openframe-client-core/services-openframe-client-info/services-openframe-client-info.md) - Durable local state for a client installation
  - [Services Openframe Client Update](./reference/architecture/openframe-client-core/services-openframe-client-update/services-openframe-client-update.md) - Coordinates safe self-updating of the client
  - [Services Os Info Report Publisher](./reference/architecture/openframe-client-core/services-os-info-report-publisher/services-os-info-report-publisher.md) - Asynchronous OS info reporting service
  - [Services Os Updates Message](./reference/architecture/openframe-client-core/services-os-updates-message/services-os-updates-message.md) - Serialized report of OS update information
  - [Services Os Updates Report](./reference/architecture/openframe-client-core/services-os-updates-report/services-os-updates-report.md) - Converts a Windows update inventory into the normalized message
    - [Services Os Updates Report Publisher](./reference/architecture/openframe-client-core/services-os-updates-report-publisher/services-os-updates-report-publisher.md) - Serializes and delivers the OS update report
    - [Services Os Updates Report Run Manager](./reference/architecture/openframe-client-core/services-os-updates-report-run-manager/services-os-updates-report-run-manager.md) - Scheduling and delivery loop for Windows OS update inventory
  - [Services Package Manager Adopt](./reference/architecture/openframe-client-core/services-package-manager-adopt/services-package-manager-adopt.md) - Worker for package-adoption orders
  - [Services Package Manager Core](./reference/architecture/openframe-client-core/services-package-manager-core/services-package-manager-core.md) - Platform-neutral vocabulary and detection primitives
  - [Services Package Manager Report Publisher](./reference/architecture/openframe-client-core/services-package-manager-report-publisher/services-package-manager-report-publisher.md) - Reports package-manager and dependency state
    - [Services Package Manager Report Run Manager](./reference/architecture/openframe-client-core/services-package-manager-report-run-manager/services-package-manager-report-run-manager.md) - Schedules recurring package-manager state publication
  - [Services Package Manager State](./reference/architecture/openframe-client-core/services-package-manager-state/services-package-manager-state.md) - Derives a normalized status for a package manager
  - [Services Package Manager Support](./reference/architecture/openframe-client-core/services-package-manager-support/services-package-manager-support.md) - Determines whether a package manager can be used
  - [Services Package Manager Update Gate Core](./reference/architecture/openframe-client-core/services-package-manager-update-gate-core/services-package-manager-update-gate-core.md) - Determines whether a package-manager operation can proceed
    - [Services Package Manager Update Gate Decide](./reference/architecture/openframe-client-core/services-package-manager-update-gate-decide/services-package-manager-update-gate-decide.md) - Decision step for application-backed package updates
  - [Services Package Manager Update Orders](./reference/architecture/openframe-client-core/services-package-manager-update-orders/services-package-manager-update-orders.md) - Durable order book for package-update requests
    - [Services Package Manager Update](./reference/architecture/openframe-client-core/services-package-manager-update/services-package-manager-update.md) - Runs scheduled package-update orders
    - [Services Package Manager Update Status](./reference/architecture/openframe-client-core/services-package-manager-update-status/services-package-manager-update-status.md) - Reports terminal outcomes of package-update requests
  - [Services Registration Processor](./reference/architecture/openframe-client-core/services-registration-processor/services-registration-processor.md) - Coordinates startup registration decisions
  - [Services Remote Access Mode](./reference/architecture/openframe-client-core/services-remote-access-mode/services-remote-access-mode.md) - Carries remote-access preference into the backend
  - [Services Result Outbox Run Manager](./reference/architecture/openframe-client-core/services-result-outbox-run-manager/services-result-outbox-run-manager.md) - Background delivery loop for durable result records
    - [Services Result Store Core](./reference/architecture/openframe-client-core/services-result-store-core/services-result-store-core.md) - Durable, restart-aware storage for execution results
    - [Services Result Store Ledger](./reference/architecture/openframe-client-core/services-result-store-ledger/services-result-store-ledger.md) - Durable delivery-state journal
  - [Services Shared Token](./reference/architecture/openframe-client-core/services-shared-token/services-shared-token.md) - Client-side persistence for the shared authentication token
    - [Services Token Refresh Run Manager](./reference/architecture/openframe-client-core/services-token-refresh-run-manager/services-token-refresh-run-manager.md) - Keeps the access token current
  - [Services Tool Agent Update](./reference/architecture/openframe-client-core/services-tool-agent-update/services-tool-agent-update.md) - Applies remotely requested tool-agent updates
  - [Services Tool Command Params Resolver](./reference/architecture/openframe-client-core/services-tool-command-params-resolver/services-tool-command-params-resolver.md) - Prepares installed-tool command arguments
  - [Services Tool Connection](./reference/architecture/openframe-client-core/services-tool-connection/services-tool-connection.md) - Durable local storage for tool-agent and tool identity
    - [Services Tool Connection Message Publisher](./reference/architecture/openframe-client-core/services-tool-connection-message-publisher/services-tool-connection-message-publisher.md) - Converts a tool connection event into an outbound message
    - [Services Tool Connection Processing Manager](./reference/architecture/openframe-client-core/services-tool-connection-processing-manager/services-tool-connection-processing-manager.md) - Maintains the installed-tool-to-agent relationship
  - [Services Tool Installation](./reference/architecture/openframe-client-core/services-tool-installation/services-tool-installation.md) - Installs, repairs, and reinstalls managed tools
  - [Services Tool Kill](./reference/architecture/openframe-client-core/services-tool-kill/services-tool-kill.md) - Process and service shutdown boundary for tools
  - [Services Tool Ops](./reference/architecture/openframe-client-core/services-tool-ops/services-tool-ops.md) - In-process coordination primitive for tool-agent operations
  - [Services Tool Os Gate](./reference/architecture/openframe-client-core/services-tool-os-gate/services-tool-os-gate.md) - Compatibility gate for downloadable tool assets
  - [Services Tool Restart](./reference/architecture/openframe-client-core/services-tool-restart/services-tool-restart.md) - Guarded restart for an installed tool
  - [Services Tool Run Manager](./reference/architecture/openframe-client-core/services-tool-run-manager/services-tool-run-manager.md) - Supervision layer for installed tools
  - [Services Tool Uninstall](./reference/architecture/openframe-client-core/services-tool-uninstall/services-tool-uninstall.md) - Removes managed tools from a client host
  - [Services Tool Url Params Resolver](./reference/architecture/openframe-client-core/services-tool-url-params-resolver/services-tool-url-params-resolver.md) - Resolves the client server URL inside tool-related paths
  - [Services Update Cleanup](./reference/architecture/openframe-client-core/services-update-cleanup/services-update-cleanup.md) - Post-update housekeeping
  - [Services Update Handler](./reference/architecture/openframe-client-core/services-update-handler/services-update-handler.md) - Boot-time coordinator for client self-updates
  - [Services Update State](./reference/architecture/openframe-client-core/services-update-state/services-update-state.md) - Client-side persistence for self-update state

  **Utilities**
  - [Utils Failure Log Backoff](./reference/architecture/openframe-client-core/utils-failure-log-backoff/utils-failure-log-backoff.md) - In-memory policy to reduce repetitive failure logs
  - [Utils Fs](./reference/architecture/openframe-client-core/utils-fs/utils-fs.md) - Defensive, cross-platform filesystem helpers
  - [Utils In Progress](./reference/architecture/openframe-client-core/utils-in-progress/utils-in-progress.md) - Thread-safe operation-tracking primitive
  - [Utils Latch](./reference/architecture/openframe-client-core/utils-latch/utils-latch.md) - Thread-safe, one-way signal for coordination
  - [Utils Timed Permit Pool](./reference/architecture/openframe-client-core/utils-timed-permit-pool/utils-timed-permit-pool.md) - Bounded async wrapper for blocking work
  - [Utils Version Comparator](./reference/architecture/openframe-client-core/utils-version-comparator/utils-version-comparator.md) - Version-normalization and precedence logic

**Config, Core, Data, and Security Libraries**
- [Openframe Config Core](./reference/architecture/openframe-config-core/openframe-config-core.md) - Shared Spring Cloud Config Server module
- [Openframe Core](./reference/architecture/openframe-core/openframe-core.md) - Shared, framework-level library used by OpenFrame services
- [Openframe Data Device Aspect](./reference/architecture/openframe-data-device-aspect/openframe-data-device-aspect.md) - Keeps device search/analytics projections synchronized with transactional data
- [Openframe Data Mongo Common](./reference/architecture/openframe-data-mongo-common/openframe-data-mongo-common.md) - Shared domain-model and persistence-support module for MongoDB-backed services
  - [Device Documents](./reference/architecture/openframe-data-mongo-common/device-documents.md) - MongoDB document model for tenant-scoped managed devices
  - [Organization And Onboarding](./reference/architecture/openframe-data-mongo-common/organization-and-onboarding.md) - Embedded organization contact model and onboarding vocabularies
  - [Package Catalog And Tenancy](./reference/architecture/openframe-data-mongo-common/package-catalog-and-tenancy.md) - Shared persistence concerns for package catalog and tenancy
  - [Shared Domain Types](./reference/architecture/openframe-data-mongo-common/shared-domain-types.md) - Cross-cutting value types, enumerations, and conversion logic
- [Openframe Data Mongo Reactive](./reference/architecture/openframe-data-mongo-reactive/openframe-data-mongo-reactive.md) - Non-blocking MongoDB repository layer for WebFlux/Reactor services
  - [Mongo Reactive Configuration](./reference/architecture/openframe-data-mongo-reactive/openframe-data-mongo-reactive/mongo_config/mongo_config.md) - Activates Spring Data MongoDB reactive repository scanning
  - [OAuth Repositories](./reference/architecture/openframe-data-mongo-reactive/openframe-data-mongo-reactive/oauth_repositories/oauth_repositories.md) - Reactive persistence for OAuth client documents
  - [Onboarding Repositories](./reference/architecture/openframe-data-mongo-reactive/openframe-data-mongo-reactive/onboarding_repositories/onboarding_repositories.md) - Reactive read and CRUD contracts for onboarding progress
- [Openframe Data Mongo Sync](./reference/architecture/openframe-data-mongo-sync/openframe-data-mongo-sync.md) - Synchronous MongoDB persistence module
  - [Agent Repositories](./reference/architecture/openframe-data-mongo-sync/agent-repositories/agent-repositories.md) - MongoDB persistence access for agent-related data
  - [Assignment Repositories](./reference/architecture/openframe-data-mongo-sync/assignment-repositories/assignment-repositories.md) - Tenant-aware persistence for item assignments
  - [Audit Logging](./reference/architecture/openframe-data-mongo-sync/audit-logging/audit-logging.md) - Records save lifecycle of integrated tool-agent documents
  - [Audit Repositories](./reference/architecture/openframe-data-mongo-sync/audit-repositories/audit-repositories.md) - MongoDB persistence boundary for audit events
  - [Auth Repositories](./reference/architecture/openframe-data-mongo-sync/auth-repositories/auth-repositories.md) - Persistence adapter for authentication-related fields
  - [Connector Repositories](./reference/architecture/openframe-data-mongo-sync/connector-repositories/connector-repositories.md) - MongoDB persistence boundary for connector operational state
  - [Delivery Impl Repositories](./reference/architecture/openframe-data-mongo-sync/delivery-impl-repositories/delivery-impl-repositories.md) - Tenant-aware implementation for delivery state/sequencing
    - [Machine Delivery Repository Impl](./reference/architecture/openframe-data-mongo-sync/delivery-impl-repositories/machine_delivery_repository_impl.md) - Tenant-aware persistence for machine delivery records
    - [Machine Delivery Sequence Repository Impl](./reference/architecture/openframe-data-mongo-sync/delivery-impl-repositories/machine_delivery_sequence_repository_impl.md) - Monotonically increasing delivery sequence numbers
  - [Delivery Repositories](./reference/architecture/openframe-data-mongo-sync/delivery-repositories/delivery-repositories.md) - Tenant-aware persistence boundary for machine delivery work
  - [Device Publishing Repositories](./reference/architecture/openframe-data-mongo-sync/device-publishing-repositories/device-publishing-repositories.md) - Publishing-event and ticket projection views
  - [Device Repositories](./reference/architecture/openframe-data-mongo-sync/device-repositories/device-repositories.md) - Persistence boundary for tenant-scoped device inventory
  - [Email Repositories](./reference/architecture/openframe-data-mongo-sync/email-repositories/email-repositories.md) - MongoDB-backed email and domain blocklist access
  - [Event Repositories](./reference/architecture/openframe-data-mongo-sync/event-repositories/event-repositories.md) - Persistence access for external-application events
  - [Feature Flags Repositories](./reference/architecture/openframe-data-mongo-sync/feature-flags-repositories/feature-flags-repositories.md) - Persistence boundary for tenant-scoped feature-flag overrides
  - [Knowledgebase Repositories](./reference/architecture/openframe-data-mongo-sync/knowledgebase-repositories/knowledgebase-repositories.md) - Persistence contract for browsing knowledge-base items
  - [Machine Service](./reference/architecture/openframe-data-mongo-sync/machine-service/machine-service.md) - Machine-related portion of `openframe-data-mongo-sync`
  - [Mongo Config](./reference/architecture/openframe-data-mongo-sync/mongo-config/mongo-config.md) - MongoDB infrastructure configuration module
  - [Notification Impl Repositories](./reference/architecture/openframe-data-mongo-sync/notification-impl-repositories/notification-impl-repositories.md) - Tenant-aware persistence layer for notification data
  - [Notification Repositories](./reference/architecture/openframe-data-mongo-sync/notification-repositories/notification-repositories.md) - Projection type for notification counts grouped by category
  - [Oauth Repositories](./reference/architecture/openframe-data-mongo-sync/oauth-repositories/oauth-repositories.md) - Persistence boundary for OAuth tokens
  - [Onboarding Repositories](./reference/architecture/openframe-data-mongo-sync/onboarding-repositories/onboarding-repositories.md) - Persistence access for onboarding progress
  - [Organization Publishing Repositories](./reference/architecture/openframe-data-mongo-sync/organization-publishing-repositories/organization-publishing-repositories.md) - Publishes organization changes as tenant-scoped events
  - [Organization Repositories](./reference/architecture/openframe-data-mongo-sync/organization-repositories/organization-repositories.md) - Persistence boundary for organization records
  - [Push Impl Repositories](./reference/architecture/openframe-data-mongo-sync/push-impl-repositories/push-impl-repositories.md) - Custom implementation to register/re-associate push devices
  - [Push Repositories](./reference/architecture/openframe-data-mongo-sync/push-repositories/push-repositories.md) - Persistence contract for push-device registrations
  - [Retry Support](./reference/architecture/openframe-data-mongo-sync/retry-support/retry-support.md) - Observability for Spring Retry protecting MongoDB updates
  - [Rmm Osupdate Repositories](./reference/architecture/openframe-data-mongo-sync/rmm-osupdate-repositories/rmm-osupdate-repositories.md) - Persistence boundary for OS update data
    - [Device Os State](./reference/architecture/openframe-data-mongo-sync/rmm-osupdate-repositories/device_os_state.md) - OS update state for a managed device
    - [Device Os Update History](./reference/architecture/openframe-data-mongo-sync/rmm-osupdate-repositories/device_os_update_history.md) - Historical record of OS update activity
    - [Os Update Catalog](./reference/architecture/openframe-data-mongo-sync/rmm-osupdate-repositories/os_update_catalog.md) - Catalog persistence for OS update data
    - [Os Update Devices](./reference/architecture/openframe-data-mongo-sync/rmm-osupdate-repositories/os_update_devices.md) - Device-association persistence for OS update data
  - [Rmm Policy Repositories](./reference/architecture/openframe-data-mongo-sync/rmm-policy-repositories/rmm-policy-repositories.md) - Persistence boundary for RMM policy, scripts, schedules, executions, software
    - [Package Auto Update Policies](./reference/architecture/openframe-data-mongo-sync/rmm-policy-repositories/package-auto-update-policies.md) - Per-machine package auto-update policies
    - [Package Update State And Action Rollups](./reference/architecture/openframe-data-mongo-sync/rmm-policy-repositories/package-update-state-and-action-rollups.md) - Read-model logic for package-management actions
    - [Script Catalog And Scheduling](./reference/architecture/openframe-data-mongo-sync/rmm-policy-repositories/script-catalog-and-scheduling.md) - Data-access layer for RMM scripts and scheduled executions
    - [Script Execution History](./reference/architecture/openframe-data-mongo-sync/rmm-policy-repositories/script-execution-history.md) - Persistence and query layer for script execution records
  - [Rmm Service](./reference/architecture/openframe-data-mongo-sync/rmm-service/rmm-service.md) - Shared persistence-facing services for RMM workflows
  - [Rmm Software Matching Service](./reference/architecture/openframe-data-mongo-sync/rmm-software-matching-service/rmm-software-matching-service.md) - Correlation layer identifying catalog packages from reported software
    - [Brew Matching](./reference/architecture/openframe-data-mongo-sync/rmm-software-matching-service/brew_matching.md) - Identifies Homebrew formulas, casks, and macOS applications
    - [Package Matchers](./reference/architecture/openframe-data-mongo-sync/rmm-software-matching-service/package_matchers.md) - Common `PackageMatcher` contract and manager-specific adapters
    - [Program Correlation](./reference/architecture/openframe-data-mongo-sync/rmm-software-matching-service/program_correlation.md) - Winget-style catalog search applied to installed programs
  - [Rmm Software Repositories](./reference/architecture/openframe-data-mongo-sync/rmm-software-repositories/rmm-software-repositories.md) - Persistence and aggregation boundary for software inventory
  - [Rmm Software Service](./reference/architecture/openframe-data-mongo-sync/rmm-software-service/rmm-software-service.md) - Software-management and vulnerability-projection portion of the data layer
  - [Sequence Repositories](./reference/architecture/openframe-data-mongo-sync/sequence-repositories/sequence-repositories.md) - MongoDB-backed monotonic counters for named sequences
  - [Ticket Publishing Repositories](./reference/architecture/openframe-data-mongo-sync/ticket-publishing-repositories/ticket-publishing-repositories.md) - Event/projection types propagating ticket-title changes
  - [Ticket Repositories](./reference/architecture/openframe-data-mongo-sync/ticket-repositories/ticket-repositories.md) - Tenant-aware persistence boundary for ticket records
  - [Timetracking Repositories](./reference/architecture/openframe-data-mongo-sync/timetracking-repositories/timetracking-repositories.md) - Tenant-aware persistence boundary for time-entry records
  - [Tool Repositories](./reference/architecture/openframe-data-mongo-sync/tool-repositories/tool-repositories.md) - MongoDB-backed persistence for integrated tool catalog queries
  - [User Publishing Repositories](./reference/architecture/openframe-data-mongo-sync/user-publishing-repositories/user-publishing-repositories.md) - Publishes user changes as tenant-scoped events
  - [User Repositories](./reference/architecture/openframe-data-mongo-sync/user-repositories/user-repositories.md) - MongoDB persistence operations for users and invitations
- [Openframe Data Redis](./reference/architecture/openframe-data-redis/openframe-data-redis.md) - Shared Redis integration: configuration, Spring Cache, and more
- [Openframe Notification Mail](./reference/architecture/openframe-notification-mail/openframe-notification-mail.md) - Provider abstraction and delivery adapter for account/onboarding email
  - [Hubspot Api Email Service](./reference/architecture/openframe-notification-mail/hubspot_api_email_service.md) - HubSpot-backed implementation of the notification mail contract
  - [Smtp Email Service](./reference/architecture/openframe-notification-mail/smtp_email_service.md) - SMTP-backed implementation of the notification mail contract
- [Openframe Security Core](./reference/architecture/openframe-security-core/openframe-security-core.md) - Shared JWT security foundation
- [Openframe Security Oauth](./reference/architecture/openframe-security-oauth/openframe-security-oauth.md) - OAuth 2.0 browser and mobile authentication boundary for the Gateway
- [Openframe Tool Agent Nats Installation](./reference/architecture/openframe-tool-agent-nats-installation/openframe-tool-agent-nats-installation.md) - Injects a Fleet MDM agent registration secret into tool-installation commands
- [Openframe Services](./reference/architecture/openframe-services/openframe-services.md) - Runnable service layer assembling Spring Boot applications
- [Sdk Fleetmdm](./reference/architecture/sdk-fleetmdm/sdk-fleetmdm.md) - Java model layer for exchanging Fleet MDM and osquery metadata

### Diagrams

Visual documentation - View Mermaid diagrams in: `./diagrams/architecture/`

The diagrams mirror the module structure of the Reference docs above (one or more `.mmd` files per module, e.g. `api-controllers.mmd`, `openframe-client-core.mmd`, `rmm-services.mmd`), showing component relationships for each documented module.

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
