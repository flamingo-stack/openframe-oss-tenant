# Openframe Services

Openframe Services is the runnable service layer for the OpenFrame OSS Tenant distribution. It assembles Spring Boot applications from the shared OpenFrame OSS Library and starts the tenant-facing API, authorization, client, configuration, external API, gateway, management, and stream-processing services.

The module is an application composition layer rather than a single library. Each service has its own executable entry point, component-scan boundary, configuration, and deployment unit. Together, the services expose HTTP and WebSocket capabilities, process Kafka and NATS traffic, coordinate tenant data in MongoDB and Redis, and integrate with Cassandra, Pinot, and supporting FleetMDM and MeshCentral installations.

## Purpose and Scope

Openframe Services provides:

- Executable Spring Boot applications for the OpenFrame platform.
- Explicit component scanning for shared API, data, security, notification, Kafka, and service-core packages.
- Authentication and authorization entry points for users, tenants, clients, and agents.
- A gateway boundary for browser, API, authorization, and WebSocket traffic.
- Internal and external API surfaces for device management, RMM operations, tickets, knowledge base content, integrations, and reporting.
- Management initialization and scheduled enrichment functions.
- Kafka-based event processing, including the generic `logs.events` topic.
- A distribution-specific JetStream extension point that declares no additional AI-chat streams.

The implementation is primarily composed from the pinned OpenFrame OSS Library artifacts at version `7.0.11`. The tenant repository publishes service artifacts such as `com.openframe:openframe-api`, `com.openframe:openframe-gateway`, and `com.openframe:openframe-stream`, all at `1.0.0-SNAPSHOT` in the indexed ecosystem metadata.

## Architecture Overview

The services are independently startable Spring Boot applications. They share cross-cutting libraries, data access, security, and messaging infrastructure, while each application limits scanning to the packages it needs.

```mermaid
flowchart LR
    Client["Browser or OpenFrame Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Auth["Authorization Server"]
    Gateway --> Api["Internal API"]
    Gateway --> External["External API"]
    Gateway --> ClientSvc["Client Service"]
    Gateway --> Frontend["OpenFrame Frontend"]
    Api --> Data["Shared Data and Domain Libraries"]
    External --> Data
    ClientSvc --> Data
    Management["Management Service"] --> Data
    Stream["Stream Service"] --> Kafka["Kafka"]
    Stream --> Data
    Api --> Kafka
    ClientSvc --> Nats["NATS and JetStream"]
    Management --> Nats
    Data --> Mongo["MongoDB"]
    Data --> Redis["Redis Cluster"]
    Data --> Cassandra["Cassandra"]
    Data --> Pinot["Apache Pinot"]
```

### Service Boundaries

| Service | Executable entry point | Primary responsibility | Notable composition behavior |
| --- | --- | --- | --- |
| API | `com.openframe.api.ApiApplication` | Internal platform API for tenant, device, agent, organization, and RMM operations | Scans API, data, core, notification, and Kafka packages |
| Authorization Server | `com.openframe.authz.OpenFrameAuthorizationServerApplication` | Login, OAuth/OIDC, tenant discovery, registration, SSO, and password flows | Enables service discovery and scans authorization, core, data, and notification packages |
| Client | `com.openframe.client.ClientApplication` | Agent/client-facing controllers, listeners, delivery processing, and client scheduling | Scans client, data, core, security, and Kafka producer packages; excludes the Cassandra health indicator |
| Config Server | `com.openframe.config.ConfigServerApplication` | Centralized Spring configuration service | Uses Spring Boot auto-configuration without an application-level component-scan override |
| External API | `com.openframe.external.ExternalApiApplication` | Customer and integration-facing REST API | Scans external API, data, core, API, and Kafka packages |
| Gateway | `com.openframe.gateway.GatewayApplication` | HTTP routing, authentication filters, WebSocket and NATS proxying | Scans gateway, core, data, and security packages |
| Management | `com.openframe.management.ManagementApplication` | Initialization, scheduled catalog and OS-update enrichment, and management operations | Scans management, data, and core packages; excludes the Cassandra health indicator |
| Stream | `com.openframe.stream.StreamApplication` | Kafka stream consumption and event transformation | Enables Kafka and scans stream, data, and Kafka producer packages |

## Runtime Service Composition

The application entry points deliberately define their dependency boundaries through `@ComponentScan`. This keeps shared library capabilities available without requiring every service to load every controller, listener, or infrastructure component.

```mermaid
flowchart TD
    Boot["Spring Boot Application"] --> Scan["Component Scan Boundary"]
    Scan --> ApiBoundary["API and GraphQL Components"]
    Scan --> AuthBoundary["Authorization and Security Components"]
    Scan --> ClientBoundary["Agent Client Components"]
    Scan --> DataBoundary["Mongo, Redis, Cassandra, and Domain Components"]
    Scan --> MessagingBoundary["Kafka and NATS Components"]
    Scan --> ManagementBoundary["Schedulers and Initializers"]
    Scan --> GatewayBoundary["Gateway Filters and WebSocket Components"]
```

### Shared Library Assembly

The runtime services consume the following major OpenFrame OSS Library capabilities:

- `openframe-api-service-core`: internal controllers, data fetchers, authentication configuration, GraphQL scalar configuration, and API initialization.
- `openframe-authorization-service-core`: authorization-server configuration, tenant filters, login and registration controllers, SSO discovery, password reset, and dynamic client registration.
- `openframe-client-core`: client controllers, agent registration, NATS and JetStream listeners, delivery results, package management, RMM results, metrics, and scheduling.
- `openframe-external-api-service-core`: customer, device, integration, knowledge base, log, ticket, and tool controllers.
- `openframe-gateway-service-core`: gateway filters, WebSocket relay and access controls, NATS subject validation, and proxy controllers.
- `openframe-management-service-core`: tenant initialization, agent configuration, package catalog synchronization, OS-update enrichment, and management schedulers.
- `openframe-stream-service-core`: Kafka configuration, event deserializers, tenant-aware validation, Debezium handlers, RMM handlers, software handlers, and generic message processing.
- `openframe-data-mongo-common`, `openframe-data-mongo-sync`, and `openframe-data-mongo-reactive`: tenant-aware documents, repositories, conversions, indexes, retries, and reactive persistence.
- `openframe-data-redis`: cache and Redis client configuration.
- `openframe-security-core` and `openframe-security-oauth`: JWT security, OAuth support, forwarded-header handling, and redirect resolution.
- `openframe-core` and `openframe-notification-mail`: shared validation, utility, email, and notification capabilities.

These artifacts are consumed at the pinned Maven version `7.0.11`. The Rust `openframe_client` artifact is also published by the tenant repository, while the Java services are the primary runtime units described here.

## Service Details

### API Service

`ApiApplication` starts the internal OpenFrame API and logs `Starting OpenFrame API` before delegating to `SpringApplication.run`. Its scan boundary includes:

- `com.openframe.api` for API controllers, data fetchers, DTOs, validation, and processors.
- `com.openframe.data` for tenant-aware Mongo repositories and domain documents.
- `com.openframe.core` for shared validation, Jackson, email, and utility support.
- `com.openframe.notification` for notification and email integration.
- `com.openframe.kafka` for event and producer integration.

The API library exposes platform operations including agent credentials and registration, device and organization administration, invitations, knowledge base access, force actions, and RMM operations. The service relies on shared data repositories and the configured MongoDB, Redis, Cassandra, Kafka, NATS, and Pinot endpoints.

Source: [ApiApplication.java](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-api/src/main/java/com/openframe/api/ApiApplication.java)

### Authorization Server

`OpenFrameAuthorizationServerApplication` starts the authorization service and enables Spring Cloud service discovery. Its shared scan boundary supports:

- Authorization server chains, security, sessions, tenant filtering, and dynamic client registration.
- Login, invitation registration, password reset, SSO discovery, SSO login, and tenant discovery.
- Core email and validation behavior.
- Data repositories for users, tenants, registered clients, and onboarding state.
- Notification services used by authentication and registration workflows.

The authorization server is routed by the gateway under the `/sas/**` path according to the indexed tenant configuration.

Source: [OpenFrameAuthorizationServerApplication.java](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-authorization-server/src/main/java/com/openframe/authz/OpenFrameAuthorizationServerApplication.java)

### Client Service

`ClientApplication` is the server-side client and agent integration service. Its scan boundary includes client controllers, listeners, data access, shared core functionality, security, and Kafka producers.

The client library composition covers:

- Agent authentication, registration, and lifecycle processing.
- Client feature flags and configuration.
- Machine heartbeat, hostname, operating-system, timezone, and installed-agent events.
- Delivery dispatch and delivery result processing.
- Package adoption, package update status, retries, and failure handling.
- RMM command, script, device-online, and JetStream result listeners.
- Tool installation, connection, update, restart, and uninstall workflows.
- Scheduling, metrics, and device lifecycle services.

The application excludes `CassandraHealthIndicator` from component scanning. This is an explicit service-level choice that prevents the client service from loading that Cassandra health contribution while retaining the rest of the shared data package.

Source: [ClientApplication.java](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-client/src/main/java/com/openframe/client/ClientApplication.java)

### Config Server

`ConfigServerApplication` is the smallest application entry point. It starts Spring Boot configuration-server behavior through auto-configuration and does not declare an application-level component scan.

The config service is assembled with the shared configuration core, including logging configuration exposure, configuration-server setup, and Git-cache repair support. It provides the configuration foundation used by the other service deployments.

Source: [ConfigServerApplication.java](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-config/src/main/java/com/openframe/config/ConfigServerApplication.java)

### External API Service

`ExternalApiApplication` starts the customer-facing and integration-facing API. It scans both the external API package and the internal API package because external operations reuse API-domain services and data contracts.

The external API library provides controllers for:

- Customers and organizations.
- Devices, tags, filters, and device logs.
- Integrations and tools.
- Knowledge base articles, folders, attachments, and tags.
- Tickets, assignments, attachments, filters, and ticket operations.

It also includes OpenAPI configuration, external Jackson configuration, and tool-proxy HTTP client configuration.

Source: [ExternalApiApplication.java](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-external-api/src/main/java/com/openframe/external/ExternalApiApplication.java)

### Gateway Service

`GatewayApplication` starts the edge routing service. It scans gateway, core, data, and security packages, allowing the gateway to enforce authentication and proxy traffic while using shared tenant and security infrastructure.

The gateway library provides:

- API-key authentication and client-upgrade gate filters.
- Client-version metrics.
- HTTP route and integration controllers.
- Secured WebSocket handling and proxy-session cleanup.
- Remote-session caps and relay-access watching.
- Tool-agent and tool-API WebSocket proxy URL filtering.
- NATS control-line validation, subject filtering, publish validation, subscribe validation, and JetStream consumer authorization.

The configured gateway routes are:

| Path | Destination |
| --- | --- |
| `/sas/**` | Authorization server |
| `/api-docs/**` | External API documentation |
| `/api/**` | Internal API |
| `/clients/**` | Client service |
| `/**` | OpenFrame frontend |

Source: [GatewayApplication.java](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-gateway/src/main/java/com/openframe/gateway/GatewayApplication.java)

### Management Service

`ManagementApplication` starts management initialization and scheduled maintenance. Its scan boundary includes management, data, and core packages and excludes `CassandraHealthIndicator`, matching the client service's explicit health-indicator policy.

Management responsibilities supplied by the shared library include:

- Initializing agent log keys, registration secrets, integrated tools, client configuration, feature flags, and client versions.
- Creating and configuring NATS streams.
- Synchronizing package catalogs from Brew and Winget sources.
- Enriching OS-update data from CISA KEV and Microsoft Security Response Center sources.
- Parsing Windows release metadata and publishing enrichment metrics.
- Resynchronizing device data with Pinot.
- Managing integrated tools and release versions.
- Running fallback publication and other scheduled maintenance tasks.

#### Distribution-Specific Stream Extension

`NoAdditionalStreamConfigurationProvider` implements the shared `AdditionalStreamConfigurationProvider` contract and returns an empty list. This distribution therefore adds no optional AI-chat JetStream streams beyond the streams created by the shared `NatsStreamConfigurationInitializer`.

```mermaid
flowchart TD
    Management["Management Service"] --> Initializers["Shared Initializers"]
    Initializers --> BaseStreams["Base NATS Streams"]
    Initializers --> Extension["Additional Stream Providers"]
    Extension --> NoStreams["No Additional Streams"]
    Management --> Catalog["Package Catalog Synchronization"]
    Management --> Updates["OS-Update Enrichment"]
    Management --> PinotSync["Device Pinot Resynchronization"]
```

Source: [ManagementApplication.java](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-management/src/main/java/com/openframe/management/ManagementApplication.java) and [NoAdditionalStreamConfigurationProvider.java](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-management/src/main/java/com/openframe/management/initializer/NoAdditionalStreamConfigurationProvider.java)

### Stream Service

`StreamApplication` enables Kafka and starts the stream-processing service. It scans stream components, shared data components, and Kafka producers.

The stream service consumes and interprets event streams through the shared stream core, including:

- Kafka and Kafka Streams configuration.
- Debezium event validation and message handling.
- Tenant-aware event validation.
- FleetMDM, MeshCentral, integrated-tool, audit, remote-session, and OS-update deserializers.
- RMM command and script execution handlers.
- Device software and Fleet host resolution handlers.
- Loki log event handling.

#### Generic Logs Event Consumption

`LogsEventListener` is enabled only when `openframe.oss-tenant.kafka.topics.inbound.logs-events.name` is configured. It listens to the configured topic with consumer group `openframe-oss-logs-events-group`, reads the concrete event type from the `message-type` Kafka header, and delegates the payload to `GenericJsonMessageProcessor`.

A single topic can therefore carry multiple log event types. Processing failures are caught and logged by the listener so the failure is visible without escaping the listener method.

```mermaid
sequenceDiagram
    participant Kafka as "Kafka logs.events Topic"
    participant Listener as "Logs Event Listener"
    participant Processor as "Generic JSON Message Processor"
    participant Data as "Shared Data Handlers"

    Kafka->>Listener: Payload plus message-type header
    Listener->>Listener: Log received event type
    Listener->>Processor: Process Debezium message and type
    Processor->>Data: Dispatch to concrete handler
    Data-->>Processor: Processing result
    Processor-->>Listener: Return or raise processing error
    Listener-->>Kafka: Log failure when processing raises
```

Source: [StreamApplication.java](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-stream/src/main/java/com/openframe/stream/StreamApplication.java) and [LogsEventListener.java](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-stream/src/main/java/com/openframe/stream/listener/LogsEventListener.java)

## Data and Messaging Topology

The indexed tenant configuration identifies the following shared runtime dependencies:

- MongoDB for primary tenant and device documents.
- Redis Cluster for caching and distributed state.
- Cassandra for selected data and health integrations.
- Pinot controller and broker for analytical device data and resynchronization.
- Kafka for inbound and outbound event processing.
- NATS for client messaging and JetStream workflows.
- FleetMDM and MeshCentral services for endpoint and remote-management integration.

```mermaid
flowchart TD
    Api["API"] --> Mongo["MongoDB"]
    External["External API"] --> Mongo
    Auth["Authorization Server"] --> Mongo
    Client["Client Service"] --> Mongo
    Management["Management"] --> Mongo
    Api --> Redis["Redis Cluster"]
    Auth --> Redis
    Client --> Nats["NATS JetStream"]
    Management --> Nats
    Stream["Stream Service"] --> Kafka["Kafka Topics"]
    Api --> Kafka
    Client --> Kafka
    Management --> Pinot["Pinot"]
    Stream --> Cassandra["Cassandra"]
    Client --> Fleet["FleetMDM and MeshCentral"]
    Gateway["Gateway"] --> Auth
    Gateway --> Api
    Gateway --> External
    Gateway --> Client
```

## Startup and Event Flows

### HTTP Request Flow

1. A browser, OpenFrame client, or integration sends a request to the gateway.
2. Gateway filters apply API-key, client-version, upgrade, and security policies.
3. The gateway routes the request to the authorization server, internal API, external API, client service, or frontend according to the configured path.
4. The receiving Spring Boot service resolves shared controllers and domain services within its component-scan boundary.
5. Shared repositories and messaging components persist or publish the resulting state changes.

### Agent and Device Flow

1. An agent authenticates or registers through client-facing APIs and authorization services.
2. The client service processes registration, configuration, heartbeat, machine-information, tool, package, and RMM messages.
3. Data and status changes are persisted through tenant-aware repositories.
4. Kafka and NATS publishers distribute results, commands, and state changes.
5. Stream and management services consume events for projections, enrichment, reporting, and operational workflows.

### Management Flow

1. The management service starts shared initialization components.
2. Initializers create required tenant, agent, client, tool, and messaging configuration.
3. The base NATS streams are created by the shared stream initializer.
4. The tenant-specific additional-stream provider returns no optional streams.
5. Schedulers synchronize package catalogs, enrich OS-update data, and maintain derived data sources.

## Deployment and Delivery

The repository publishes Maven service artifacts for the API, authorization server, client, configuration, external API, gateway, management, stream, and test modules. The release workflow builds container images for the eight runtime services:

- `openframe-api`
- `openframe-authorization-server`
- `openframe-client`
- `openframe-config`
- `openframe-external-api`
- `openframe-gateway`
- `openframe-management`
- `openframe-stream`

The tenant Helm deployment consumes these images alongside the frontend, FleetMDM, and MeshCentral images. The release workflow also publishes the tenant application chart to the configured OCI registry. Deployment orchestration is represented through Argo CD application manifests for platform services, data sources, and tenant services.

## Operational Considerations

- Configure the logs-events topic property before expecting `LogsEventListener` to be active.
- Preserve the `message-type` Kafka header for generic logs events; the listener uses it to select the concrete event type.
- Review component-scan changes carefully because adding a package can load controllers, health indicators, schedulers, or infrastructure that were intentionally excluded.
- Keep service configuration aligned with the gateway route destinations and Kubernetes service names.
- Ensure MongoDB, Redis, Kafka, NATS, Cassandra, and Pinot endpoints are available before starting services that depend on them.
- Treat the management service as a startup and maintenance coordinator: its initializers and schedulers can create streams, seed configuration, synchronize catalogs, and enrich update data.
- Use the shared library version pinned by the tenant build. The indexed ecosystem records OpenFrame OSS Library dependencies at `7.0.11`.

## Source Components

The current module's executable and composition components are:

- `ApiApplication`
- `OpenFrameAuthorizationServerApplication`
- `ClientApplication`
- `ConfigServerApplication`
- `ExternalApiApplication`
- `GatewayApplication`
- `ManagementApplication`
- `NoAdditionalStreamConfigurationProvider`
- `StreamApplication`
- `LogsEventListener`

The service behavior implemented by these entry points is intentionally complemented by the shared OpenFrame OSS Library components listed throughout this document. This separation lets the tenant distribution select service composition and deployment behavior without duplicating the core domain, API, security, persistence, and messaging implementations.
