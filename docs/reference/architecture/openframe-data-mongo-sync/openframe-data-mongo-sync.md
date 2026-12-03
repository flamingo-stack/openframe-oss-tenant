# Openframe Data Mongo Sync

## Purpose

Openframe Data Mongo Sync is the synchronous MongoDB persistence module used by OpenFrame services. The OpenFrame OSS Tenant consumes `com.openframe.oss:openframe-data-mongo-sync` at version `7.0.11`.

The module provides:

- Spring Data MongoDB configuration and repository scanning.
- Shared MongoDB document mappings and custom conversions.
- Tenant-aware persistence for isolated deployments.
- Repository contracts and implementations for OpenFrame domain data.
- Cursor pagination, filtering, aggregation, and atomic updates.
- Audit, retry, index, migration, and time-to-live support.
- Publishing projections that synchronize denormalized data across collections.

The module is implemented in the OpenFrame OSS Library and consumed by this repository as a Maven dependency.

## Architecture Overview

Openframe Data Mongo Sync sits between OpenFrame application services and MongoDB. Spring configuration selects the appropriate repository mode, while repository implementations translate domain operations into MongoDB queries, updates, and aggregation pipelines.

```mermaid
flowchart LR
    Services["OpenFrame Services"] --> Contracts["Repository Contracts"]
    Contracts --> Standard["Spring Data MongoDB Repositories"]
    Contracts --> Custom["Custom Repository Implementations"]
    Custom --> Tenant["Tenant-Aware Mongo Template"]
    Standard --> Mongo["MongoDB"]
    Tenant --> Mongo
    Config["Mongo Sync Configuration"] --> Standard
    Config --> Custom
    Publishing["Publishing and Projection Components"] --> Mongo
    Retry["Retry Listener"] --> Custom
```

## Repository Structure

The module is represented in the shared library at:

`openframe-oss-lib/openframe-data-mongo-sync/src/main/java/com/openframe/data`

It contains 118 indexed components organized into configuration, repository, service, publishing, and operational areas.

```mermaid
flowchart TD
    Root["Openframe Data Mongo Sync"] --> Config["Mongo Sync Configuration"]
    Root --> Repositories["Repository Components"]
    Root --> Publishing["Publishing Repositories"]
    Root --> Services["Mongo-Backed Services"]
    Root --> Operations["Operational Components"]

    Repositories --> Domain["Domain Repository Groups"]
    Domain --> Devices["Devices and Assignments"]
    Domain --> Users["Users and Authentication"]
    Domain --> Tickets["Tickets and Time Tracking"]
    Domain --> Rmm["RMM and Software"]
    Domain --> Notifications["Notifications and Events"]

    Publishing --> Projections["Event Projections"]
    Publishing --> Events["Aggregate Events"]

    Services --> Machine["Machine Services"]
    Services --> RmmServices["RMM Services"]

    Operations --> Retry["Retry Listener"]
    Operations --> Sequences["Sequence Repositories"]
    Operations --> Auditing["Audit and Change Logging"]
```

## Core Components Documentation

### Mongo Sync Configuration

**Mongo Sync Config** provides the module foundation. It configures:

- Conditional MongoDB activation and auditing.
- Custom conversions for UTC-stable dates and Decimal128 values.
- Synchronous repository scanning.
- Tenant-aware MongoDB operations.
- Startup index creation and migration cleanup.
- Selected TTL policies.
- Spring Retry enablement.

The configuration supports both shared and tenant-isolated repository modes.

### Repository Components

The repository layer contains domain-specific persistence components for:

- **Agent Repositories** — Agent log-key lookup and existence checks.
- **Assignment Repositories** — Tenant-aware assignment queries, counts, aggregation, and pagination.
- **Audit Repositories** — Persistence of audit events.
- **Auth User Repositories** — Targeted authentication-user updates.
- **Connector Repositories** — Connector alerts, backfills, checkpoints, and recreation events.
- **Delivery Repositories** — Machine delivery payloads, state transitions, rollouts, retries, and sequences.
- **Device Repositories** — Machine inventory queries, aggregation, pagination, and atomic state updates.
- **Email Repositories** — Blocked email address and domain policies.
- **Event Repositories** — External application event queries.
- **Feature Flags Repositories** — Tenant-specific frontend feature-flag overrides.
- **Knowledgebase Repositories** — Folder and article search, counts, and cursor pagination.
- **Notification Repositories** — Tenant-scoped notification retrieval, read state, and settings.
- **OAuth Repositories** — OAuth token persistence and token-based lookup.
- **Onboarding Repositories** — Tenant and user onboarding progress.
- **Organization Repositories** — Organization filtering, search, counts, and pagination.
- **Push Device Repositories** — Push-token registration and tenant-aware token management.
- **RMM Policy Repositories** — Policies, scripts, scheduled runs, package state, and software actions.
- **RMM OS Update Repositories** — Operating-system update history, device queries, and aggregations.
- **RMM Software Repositories** — Software inventory, vulnerability, and device rollups.
- **Sequence Repositories** — Atomic tenant-local or shared sequence counters.
- **Ticket Repositories** — Tenant-aware ticket queries, metrics, pagination, and targeted updates.
- **Time Tracking Repositories** — Tenant-scoped time-entry queries and reporting.
- **Tool Repositories** — Integrated-tool filtering, search, sorting, and distinct-value queries.
- **User Repositories** — User and invitation search, counts, filtering, and cursor pagination.

### Publishing and Projection Components

Publishing components maintain denormalized data and propagate aggregate changes:

- **Device Publishing Repositories** synchronize machine names and ticket ownership.
- **Organization Publishing Repositories** publish organization changes and update ticket projections.
- **Ticket Publishing Repositories** publish ticket events and synchronize time-entry titles.
- **User Publishing Repositories** publish user changes and update ticket user-name projections.

These components use tenant-scoped event data and reconciliation logic to detect and repair projection drift.

### Supporting Services

The module also includes supporting services that operate alongside the repositories:

- **Machine Service** provides client-version compatibility checks.
- **RMM Service** records device-wipe outcomes and resolves schedule-targeted devices.
- **RMM Software Service** handles package-manager instructions and software projections.
- **RMM Software Matching Service** correlates installed software with package catalogs across Windows and macOS.
- **Integrated Tool Agent Logger** records persistence lifecycle information for integrated tool-agent documents.
- **Retry Listener** observes retryable optimistic-locking and transient data-access failures.

## Data Flow

A typical tenant-aware persistence operation follows this path:

```mermaid
sequenceDiagram
    participant Service as OpenFrame Service
    participant Repo as Repository Component
    participant Template as Tenant-Aware Mongo Template
    participant Mongo as MongoDB

    Service->>Repo: Submit domain query or update
    Repo->>Template: Build tenant-scoped operation
    Template->>Mongo: Execute query, update, or aggregation
    Mongo-->>Template: Return persisted data
    Template-->>Repo: Map MongoDB documents
    Repo-->>Service: Return domain result
```

## Tenant Isolation

When tenant isolation is enabled, repository implementations use tenant-aware support and templates to apply the active tenant boundary to queries, updates, and aggregations. This keeps tenant filtering at the persistence boundary and avoids requiring every caller to manually add tenant predicates.

Non-isolated deployments can use shared repository implementations where supported, while tenant-isolated deployments select tenant-aware implementations through conditional configuration.

## Related Module Documentation

For detailed component documentation, consult the following sections in the module documentation set:

- Mongo Sync Config
- Agent Repositories
- Assignment Repositories
- Device Repositories
- Delivery Repositories
- Notification Repositories
- Organization Repositories
- RMM Policy Repositories
- RMM OS Update Repositories
- RMM Software Repositories
- Ticket Repositories
- User Repositories
- Publishing Repositories
- Retry Listener
- Sequence Repositories
- RMM Software Matching Service