# Openframe Management Applications

## Purpose

The Openframe Management Applications module is the executable entry point for the management service in OpenFrame OSS Tenant. It assembles the management service's Spring Boot application context and starts the service process.

The module contains two tenant-specific application components:

- `ManagementApplication`, the Spring Boot bootstrap class.
- `NoAdditionalStreamConfigurationProvider`, a distribution-specific provider that declares that this deployment needs no extra NATS JetStream streams for AI chat or other optional functionality.

The service builds on the OpenFrame OSS Library management, data, and core components. The tenant repository consumes the library artifacts at version `7.0.11`, including the management service core, data access modules, security components, and shared application infrastructure.

## Architectural Role

Openframe Management Applications is a thin composition layer rather than a business-logic module. Most management behavior is supplied by the `openframe-management-service-core` library and its data dependencies. The tenant application contributes the runtime boundary and an explicit stream-configuration policy for this distribution.

```mermaid
flowchart LR
    launcher["ManagementApplication.main()"] --> boot["Spring Boot application context"]
    boot --> management["com.openframe.management components"]
    boot --> data["com.openframe.data components"]
    boot --> core["com.openframe.core components"]
    boot --> stream["NATS stream initialization"]
    stream --> provider["NoAdditionalStreamConfigurationProvider"]
    provider --> empty["No additional stream configurations"]
    management --> service["Management service capabilities"]
    data --> persistence["MongoDB, Redis, Cassandra, and related data infrastructure"]
```

## Application Bootstrap

### Management Application

`ManagementApplication` is the executable Spring Boot entry point. Its `main` method delegates to `SpringApplication.run`, allowing Spring Boot to construct the application context, apply auto-configuration, discover components, and start the management service.

The component scan is intentionally bounded to three package roots:

- `com.openframe.management` for management-service controllers, initializers, schedulers, and services.
- `com.openframe.data` for persistence, repositories, data services, and data configuration.
- `com.openframe.core` for shared platform utilities and infrastructure.

The scan excludes `CassandraHealthIndicator`. This prevents the management application from registering that health indicator, which is important when Cassandra health reporting is not part of this service's runtime responsibility or when the shared data package would otherwise contribute it automatically.

Source: [ManagementApplication.java](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-management/src/main/java/com/openframe/management/ManagementApplication.java)

### Startup Sequence

```mermaid
sequenceDiagram
    participant JVM as "Java process"
    participant App as "ManagementApplication"
    participant Spring as "Spring Boot"
    participant Context as "Application context"
    participant Init as "Management initializers"

    JVM->>App: Invoke main(args)
    App->>Spring: Run ManagementApplication
    Spring->>Context: Scan management, data, and core packages
    Context->>Context: Exclude CassandraHealthIndicator
    Context->>Init: Create configuration and initialization beans
    Init-->>Context: Register runtime infrastructure
    Context-->>Spring: Context ready
    Spring-->>JVM: Management service running
```

## Stream Configuration Policy

### No Additional Stream Configuration Provider

`NoAdditionalStreamConfigurationProvider` implements the library-defined `AdditionalStreamConfigurationProvider` contract and is registered as a Spring component. Its `provide` method returns an immutable empty list using `List.of()`.

This is an intentional deployment policy, not an indication that the management service has no messaging integration. The management service can still use the standard streams created or managed by the library's `NatsStreamConfigurationInitializer`. The provider only says that this tenant distribution contributes no additional stream definitions.

The class documentation explains the distribution-specific reason: this OSS tenant distribution has no AI chat, so it does not add AI-chat JetStream streams beyond the standard initialization path.

Source: [NoAdditionalStreamConfigurationProvider.java](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-management/src/main/java/com/openframe/management/initializer/NoAdditionalStreamConfigurationProvider.java)

```mermaid
flowchart TD
    startup["Management service startup"] --> standard["Standard NATS stream initialization"]
    startup --> extension["Request additional stream configurations"]
    extension --> provider["NoAdditionalStreamConfigurationProvider"]
    provider --> result["Return empty list"]
    standard --> streams["Create or reconcile standard streams"]
    result --> streams
    streams --> ready["Messaging infrastructure ready"]
```

## Runtime Composition

The application composes tenant-local components with reusable library capabilities. The principal runtime layers are:

| Layer | Responsibility | Primary source |
| --- | --- | --- |
| Application bootstrap | Starts Spring Boot and defines component-scan boundaries | Openframe Management Applications |
| Management service | Management controllers, schedulers, initializers, OS-update enrichment, package catalog synchronization, and related operations | `openframe-management-service-core` from OpenFrame OSS Library |
| Shared data layer | Domain documents, repositories, tenant-aware persistence, publishing, and data services | OpenFrame OSS Library data artifacts |
| Shared core layer | Common utilities, validation, serialization compatibility, and shared service contracts | `openframe-core` from OpenFrame OSS Library |
| Messaging and configuration | NATS, Kafka, Redis, MongoDB, and service configuration integration | OpenFrame OSS Library plus tenant deployment configuration |

The application therefore follows this dependency direction:

```mermaid
flowchart TD
    app["Openframe Management Applications"] --> management["Management service core"]
    app --> data["Shared data components"]
    app --> core["Shared core components"]
    management --> data
    management --> core
    data --> mongo["MongoDB persistence"]
    data --> redis["Redis infrastructure"]
    management --> nats["NATS messaging"]
    management --> kafka["Kafka integration"]
```

## Management Capabilities Supplied at Runtime

Although the tenant module itself contains little business logic, the scanned management package and its library implementation provide the service surface used to operate OpenFrame tenants. Based on the supplied management-service components, the runtime includes:

- Management configuration and scheduled-task coordination.
- Integrated-tool and release-version management endpoints.
- Device data resynchronization support for Pinot-backed projections.
- Initialization of agent log keys, registration secrets, integrated-tool agents, NATS stream settings, OpenFrame Client configuration, feature flags, and client-version data.
- Operating-system update enrichment using CISA KEV and Microsoft Security Response Center sources.
- Package catalog synchronization through Brew and Winget catalog fetchers.
- Metrics and fallback scheduling around management jobs.

These capabilities are assembled from the pinned OpenFrame OSS Library artifact `com.openframe.oss:openframe-management-service-core:7.0.11` and the repository's other pinned library dependencies. The application module owns startup composition and distribution policy; it does not duplicate those service implementations.

## Component Interaction

```mermaid
flowchart LR
    boot["ManagementApplication"] --> scan["Component scanning"]
    scan --> mgmt["Management service components"]
    scan --> data["Data and repository components"]
    scan --> shared["Core shared components"]
    mgmt --> init["Startup initializers"]
    mgmt --> sched["Scheduled management jobs"]
    mgmt --> api["Management controllers"]
    init --> config["Client and stream configuration"]
    sched --> enrich["OS update and package catalog enrichment"]
    api --> resync["Device and integrated-tool operations"]
    config --> messaging["NATS and Kafka"]
    enrich --> persistence["Tenant data stores"]
    resync --> persistence
```

## Configuration and Deployment Considerations

### Component-Scan Boundaries

Adding a component under `com.openframe.management`, `com.openframe.data`, or `com.openframe.core` makes it eligible for discovery by this application unless it is excluded by configuration. Components outside these roots require an explicit import or a broader scan and should not be assumed to participate automatically.

The Cassandra health indicator exclusion is part of the application contract. Changes to shared data auto-configuration should be checked against this exclusion so the management service does not unintentionally begin exposing or depending on Cassandra health state.

### Messaging Extensions

To add distribution-specific JetStream streams, a deployment can provide another `AdditionalStreamConfigurationProvider` implementation. The current provider deliberately returns no configurations, so the OSS tenant remains limited to the standard streams established by the shared initialization path.

Any stream extension should preserve the same separation of concerns:

1. The shared initializer owns common stream creation and reconciliation.
2. The provider contributes only distribution-specific stream definitions.
3. The application bootstrap discovers the provider through Spring component scanning.

### External Infrastructure

The management service relies on infrastructure configured outside these two application classes. The repository ecosystem facts identify MongoDB, Redis, Cassandra, Pinot, Kafka, and NATS as deployment-level integrations, while the management application itself supplies the Spring context in which the corresponding library components run.

## Operational Flow

```mermaid
flowchart TD
    deploy["Deploy management service"] --> start["Start JVM"]
    start --> context["Build Spring application context"]
    context --> exclusions["Apply component exclusions"]
    exclusions --> beans["Instantiate management, data, and core beans"]
    beans --> standard["Initialize standard streams and service configuration"]
    standard --> optional["Query additional stream provider"]
    optional --> none["No additional streams for this distribution"]
    none --> serve["Run management controllers and scheduled jobs"]
```

## Extension Points

The module has two practical extension points:

- **Application composition:** Adjust `ManagementApplication` when package roots, auto-configuration, or exclusions need to change.
- **Stream policy:** Implement `AdditionalStreamConfigurationProvider` when a distribution needs stream definitions beyond the shared baseline.

Business features should generally be implemented in the appropriate OpenFrame OSS Library service or data module and then composed by the tenant application. Keeping this module thin reduces divergence between tenant distributions and makes application startup behavior easy to audit.

## Summary

Openframe Management Applications is the management service's executable composition boundary. `ManagementApplication` starts Spring Boot and exposes the management, data, and core package roots while excluding the Cassandra health indicator. `NoAdditionalStreamConfigurationProvider` makes the OSS distribution's messaging policy explicit by contributing no extra JetStream streams. The resulting service delegates most operational behavior to the pinned OpenFrame OSS Library components while retaining a small, auditable tenant-specific bootstrap layer.
