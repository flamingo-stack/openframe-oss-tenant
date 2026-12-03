# Openframe Data Mongo Sync

## Purpose

Openframe Data Mongo Sync is the synchronous MongoDB persistence module used by OpenFrame OSS Tenant. It is supplied by the OpenFrame OSS Library as `com.openframe.oss:openframe-data-mongo-sync:7.0.11`.

The module provides:

- Spring Data MongoDB configuration and repository infrastructure.
- Tenant-aware MongoDB access.
- Synchronous repositories for devices, users, organizations, tickets, notifications, RMM data, onboarding, OAuth, delivery, and other domain areas.
- Custom MongoDB queries, aggregations, keyset pagination, atomic updates, and state transitions.
- Retry observability and persistence audit logging.
- Publishing and projection adapters that synchronize denormalized read models.

The module is implemented in the upstream [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b) and consumed by this repository at version `7.0.11`.

## Repository Structure

The indexed module source is located at:

`openframe-oss-lib/openframe-data-mongo-sync/src/main/java/com/openframe/data`

The module contains 118 components organized into configuration, repository, service, auditing, and retry areas.

```text
openframe-data-mongo-sync/
└── src/main/java/com/openframe/data/
    ├── mongo-config/
    ├── audit-logging/
    ├── retry-support/
    ├── agent-repositories/
    ├── assignment-repositories/
    ├── device-repositories/
    ├── organization-repositories/
    ├── ticket-repositories/
    ├── user-repositories/
    ├── notification-impl-repositories/
    ├── rmm-policy-repositories/
    ├── rmm-osupdate-repositories/
    ├── rmm-software-repositories/
    ├── delivery-repositories/
    ├── sequence-repositories/
    └── domain-specific repository and service modules
```

## Architecture Overview

Openframe Data Mongo Sync sits between OpenFrame application services and MongoDB. Shared document types and tenant-aware infrastructure are combined with Spring Data repositories and custom `MongoTemplate` implementations.

```mermaid
flowchart LR
    Services["OpenFrame Application Services"] --> Contracts["Repository Contracts"]
    Contracts --> Standard["Spring Data MongoDB Repositories"]
    Contracts --> Custom["Custom MongoTemplate Implementations"]
    Standard --> Tenant["Tenant-Aware MongoDB Infrastructure"]
    Custom --> Tenant
    Tenant --> Mongo["MongoDB Collections"]
    Common["Mongo Common Documents and Domain Types"] --> Contracts
    Config["Mongo Configuration"] --> Standard
    Config --> Custom
```

### Persistence Modes

Mongo Config selects the persistence behavior according to the application configuration:

- Standard synchronous repositories are enabled for non-isolated deployments.
- Tenant-aware repositories and templates are enabled when tenant isolation is active.
- MongoDB auditing, conversion, retry support, and index management are configured centrally.
- Custom implementations apply tenant criteria, platform filters, cursor conditions, and atomic update semantics before accessing MongoDB.

```mermaid
flowchart TD
    Start["Application Startup"] --> Config["Mongo Config Activation"]
    Config --> Conversion["Mongo Conversions and Auditing"]
    Conversion --> Mode{"Tenant Isolation Enabled?"}
    Mode -->|Yes| TenantRepo["Tenant-Aware Repositories"]
    Mode -->|No| StandardRepo["Standard Mongo Repositories"]
    TenantRepo --> Indexes["Index Initialization"]
    StandardRepo --> Indexes
    Indexes --> Ready["Mongo Persistence Ready"]
```

## Core Component Areas

| Component Area | Responsibility |
| --- | --- |
| **Mongo Config** | Configures conversions, auditing, repository mode, tenant-aware templates, retry infrastructure, and MongoDB indexes. |
| **Audit Logging** | Logs the before-save and after-save lifecycle of integrated tool-agent documents. |
| **Retry Support** | Observes Spring Retry operations for optimistic-locking and transient data-access failures. |
| **Device Repositories** | Supports device search, pagination, facets, lifecycle updates, wipe transitions, and software reservations. |
| **Organization Repositories** | Implements organization filtering, search, counting, sorting, and keyset pagination. |
| **User Repositories** | Provides user and invitation filtering, counting, sorting, and cursor-based pagination. |
| **Ticket Repositories** | Handles ticket queries, metrics, pagination, transitions, targeted updates, and optional event publication. |
| **Notification Repositories** | Persists notification settings and read states and provides recipient notification queries. |
| **Delivery Repositories** | Persists machine deliveries, payloads, rollouts, and tenant-scoped delivery sequences. |
| **RMM Policy Repositories** | Stores and queries scripts, schedules, package policies, execution history, and software actions. |
| **RMM OS Update Repositories** | Provides catalog, device eligibility, device state, and update-history persistence. |
| **RMM Software Repositories** | Supports software-title queries and device software and vulnerability aggregations. |
| **Publishing Repositories** | Publishes domain changes and updates denormalized ticket, time-entry, and related read models. |
| **Service Components** | Provides machine version checks, RMM wipe recording, schedule targeting, software handling, and projection services. |

## Data Flow

A typical tenant-scoped read or write follows this path:

```mermaid
sequenceDiagram
    participant Service as Application Service
    participant Repo as Repository Contract
    participant Impl as Repository Implementation
    participant Template as Tenant-Aware Mongo Template
    participant Mongo as MongoDB

    Service->>Repo: Submit query or domain operation
    Repo->>Impl: Delegate custom behavior when required
    Impl->>Template: Apply tenant and domain criteria
    Template->>Mongo: Execute query, aggregation, or update
    Mongo-->>Template: Return document or result
    Template-->>Impl: Map persistence result
    Impl-->>Repo: Return domain data
    Repo-->>Service: Return application result
```

For standard repository operations, Spring Data supplies the implementation directly. Custom repositories use `MongoTemplate` when the operation requires aggregation pipelines, keyset pagination, conditional updates, bulk writes, or explicit read consistency.

## Core Component Documentation

Detailed component documentation is organized under the following module areas:

- **Mongo Config** — configuration, conversions, auditing, repository activation, retry support, and index lifecycle.
- **Audit Logging** — `IntegratedToolAgentChangeLogger` and MongoDB save-event logging.
- **Retry Support** — `OptimisticLockingRetryListener` and retry lifecycle observability.
- **Agent Repositories** — `AgentLogKeyRepository`.
- **Assignment Repositories** — tenant-aware assignment queries and pagination.
- **Device Repositories** — machine inventory queries and state updates.
- **Organization Repositories** — organization query contracts and implementations.
- **Ticket Repositories** — ticket persistence, filtering, pagination, and transitions.
- **User Repositories** — user and invitation persistence operations.
- **Notification Implementation Repositories** — notification reads, read-state writes, and settings updates.
- **RMM Policy Repositories** — package policies, scripts, schedules, execution history, and action rollups.
- **RMM OS Update Repositories** — operating-system update catalog and device state persistence.
- **RMM Software Repositories** — software inventory and vulnerability aggregation.
- **Publishing Repositories** — machine, organization, ticket, and user projection flows.
- **Sequence Repositories** — atomic named counters with isolated and non-isolated implementations.

The corresponding implementation sources are maintained in the verified [Openframe Data Mongo Sync source tree](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync).

## Related Modules

Openframe Data Mongo Sync works with the following adjacent library modules:

- **Openframe Data Mongo Common** — shared MongoDB documents, tenant types, and domain models.
- **Openframe Data Mongo Reactive** — reactive MongoDB access components.
- **Openframe Data Device Aspect** — device-related persistence aspects.
- **Openframe Core** — shared exceptions, utilities, and domain infrastructure.
- **Openframe API Service Core** — application services and API components that consume the repositories.
- **Openframe Management Service Core** — management workflows that use tenant-aware persistence.
- **Openframe Stream Service Core** — stream processing and projection consumers.