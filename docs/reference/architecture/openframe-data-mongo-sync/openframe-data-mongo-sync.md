# Openframe Data Mongo Sync

## Purpose

Openframe Data Mongo Sync is the synchronous MongoDB persistence module supplied by the OpenFrame OSS Library and consumed by OpenFrame OSS Tenant as:

```text
com.openframe.oss:openframe-data-mongo-sync:7.0.11
```

The module provides the MongoDB infrastructure, repository contracts, custom query implementations, lifecycle listeners, retry support, and data services used by tenant-facing OpenFrame services. Its implementation is maintained in the library dependency rather than in the tenant application source tree.

The module supports:

- Spring Data MongoDB repositories and `MongoTemplate` integrations.
- Shared MongoDB configuration, conversion, auditing, and index management.
- Tenant-aware persistence when tenant isolation is enabled.
- Repository access for devices, users, organizations, tickets, notifications, RMM data, onboarding, OAuth, and other platform domains.
- MongoDB-backed projections and event publishing for denormalized read models.
- Retry observability for transient and optimistic-locking failures.
- Data services for machine state, RMM software, and version decisions.

## Module Location and Ownership

| Item | Value |
|---|---|
| Display name | Openframe Data Mongo Sync |
| Artifact | `com.openframe.oss:openframe-data-mongo-sync` |
| Consumed version | `7.0.11` |
| Source package | `com.openframe.data` |
| Repository path | `openframe-oss-lib/openframe-data-mongo-sync/src/main/java/com/openframe/data` |
| Runtime technology | Java, Spring Boot, Spring Data MongoDB, MongoDB |
| Owning source project | OpenFrame OSS Library |
| Consuming project | OpenFrame OSS Tenant |

OpenFrame OSS Tenant assembles this library into services such as the API, management, client, external API, and stream applications. The tenant repository provides deployment configuration and service packaging; the module's Java implementation is owned by the library dependency.

## Architecture Overview

Openframe Data Mongo Sync forms the persistence boundary between application services and MongoDB. Standard repositories provide conventional CRUD and derived queries, while custom repositories use Spring Data MongoDB templates for dynamic filtering, aggregation, tenant scoping, and keyset pagination.

```mermaid
flowchart LR
    Services["OpenFrame Services"] --> Contracts["Repository Contracts"]
    Contracts --> Standard["Spring Data Repositories"]
    Contracts --> Custom["Custom Repository Implementations"]
    Custom --> Tenant["Tenant-Aware Repository Support"]
    Tenant --> Template["MongoTemplate"]
    Standard --> Mongo["MongoDB"]
    Template --> Mongo
    Config["Mongo Configuration"] --> Standard
    Config --> Custom
    Config --> Mongo
```

The configuration layer establishes converters, auditing, repository scanning, retry behavior, and startup index management. Tenant-aware implementations are activated according to the tenant-isolation configuration.

```mermaid
flowchart TD
    Config["Mongo Config"] --> Conversion["Mongo Conversions"]
    Config --> Repositories["Repository Scanning"]
    Config --> Indexes["Index Management"]
    Config --> Retry["Retry Configuration"]
    Repositories --> Standard["Standard Repositories"]
    Repositories --> TenantAware["Tenant-Aware Repositories"]
    Retry --> Listeners["Retry Listeners"]
    Indexes --> Database["MongoDB Collections"]
    Standard --> Database
    TenantAware --> Database
```

## Data Access Patterns

The module combines several persistence patterns:

- **Repository interfaces** for focused document access and Spring Data query derivation.
- **Custom repository implementations** for dynamic criteria, aggregation pipelines, atomic updates, and cursor pagination.
- **Tenant-aware templates** for applying tenant boundaries consistently to reads and writes.
- **Projection services** for copying changes from source documents into denormalized ticket and time-entry views.
- **Lifecycle listeners** for persistence logging and operational observability.
- **Startup maintenance** for index creation, stale-index cleanup, TTL configuration, and collation-aware indexes.
- **Retry instrumentation** for tracking transient failures and optimistic-locking recovery.

## Core Components Documentation

The module's component documentation is organized around the following areas.

### Configuration and Infrastructure

- **Mongo Config** — Defines synchronous MongoDB infrastructure, conversion rules, repository scanning, tenant-aware operations, retry configuration, and index maintenance.
- **Audit Logging** — Logs the persistence lifecycle of integrated tool-agent documents.
- **Retry Support** — Observes retry attempts, recovery, and exhausted optimistic-locking operations.

### Repository Components

- **Agent Repositories** — Persists and queries agent log-key records.
- **Assignment Repositories** — Provides tenant-aware assignment queries, aggregation, filtering, and keyset pagination.
- **Audit Repositories** — Declares the persistence contract for audit events.
- **Auth Repositories** — Performs focused updates to authentication-user fields.
- **Connector Repositories** — Stores connector alerts, backfill state, checkpoints, and recreation events.
- **Delivery Repositories** — Persists machine delivery records, payloads, rollout batches, and tenant-scoped sequences.
- **Device Repositories** — Queries and updates tenant-scoped machine inventory.
- **Email Repositories** — Persists blocked email addresses and domains and exposes email-policy sources.
- **Event Repositories** — Stores and queries external application events.
- **Feature Flags Repositories** — Reads tenant-scoped frontend feature-flag documents.
- **Knowledgebase Repositories** — Defines queries for folders, articles, hierarchy, archives, and cursor pagination.
- **Notification Repositories** — Provides typed aggregation results for notification categories.
- **Notification Repositories Impl** — Implements tenant-aware notification reads, read-state writes, and settings upserts.
- **Oauth Repositories** — Persists and retrieves OAuth access and refresh tokens.
- **Onboarding Repositories** — Stores tenant-level and user-level onboarding progress.
- **Organization Repositories** — Implements dynamic organization filtering, sorting, and cursor pagination.
- **Push Device Repositories** — Provides persistence operations for user push-device registrations.
- **Push Device Repositories Impl** — Implements tenant-aware push-token registration and reassignment.
- **RMM Policy Repositories** — Supports scripting, software-update, schedule, execution, and policy queries.
- **RMM OSUpdate Repositories** — Provides operating-system update history, catalog, targeting, aggregation, and cursor queries.
- **RMM Software Repositories** — Searches software titles and aggregates device software and vulnerability data.
- **Sequence Repositories** — Allocates monotonically increasing MongoDB-backed sequence values.
- **Ticket Repositories** — Provides tenant-aware ticket filtering, statistics, cursor reads, targeted updates, and outbox integration.
- **Timetracking Repositories** — Queries time entries, calculates statistics, and applies tenant-aware pagination.
- **Tool Repositories** — Searches integrated-tool documents and resolves distinct tool metadata.
- **User Repositories** — Supports user and invitation search, filtering, counting, and cursor pagination.

### Publishing and Projection Components

- **Device Publishing** — Publishes machine events and projects machine changes into ticket data.
- **Organization Publishing** — Publishes organization events and synchronizes organization names on tickets.
- **Ticket Publishing** — Propagates ticket title changes into time-entry documents.
- **User Publishing** — Publishes user changes and synchronizes user names on tickets.

### Service Components

- **Machine Service** — Provides deterministic client-agent version comparisons.
- **RMM Service** — Records device-wipe outcomes and resolves devices targeted by RMM schedules.
- **RMM Software Service** — Projects device software and vulnerability observations and supplies package-manager handlers.
- **RMM Software Matching** — Matches installed software records to package-catalog entries across supported inventory sources.

## Repository Structure

```text
openframe-oss-lib/
└── openframe-data-mongo-sync/
    └── src/main/java/com/openframe/data/
        ├── audit/
        ├── config/
        ├── repository/
        │   ├── agent/
        │   ├── assignment/
        │   ├── audit/
        │   ├── auth/
        │   ├── connector/
        │   ├── delivery/
        │   ├── device/
        │   ├── email/
        │   ├── event/
        │   ├── featureflags/
        │   ├── knowledgebase/
        │   ├── notification/
        │   ├── oauth/
        │   ├── onboarding/
        │   ├── organization/
        │   ├── push/
        │   ├── rmm/
        │   ├── sequence/
        │   ├── ticket/
        │   ├── timetracking/
        │   ├── tool/
        │   └── user/
        └── service/
            ├── machine/
            └── rmm/
```

The repository structure is organized by persistence concern rather than by deploying service. This allows the same MongoDB capabilities to be reused by multiple OpenFrame OSS Tenant applications while keeping domain-specific repository and service responsibilities separate.

## Related Modules

Openframe Data Mongo Sync works with neighboring OpenFrame OSS Library modules:

- **Openframe Data Mongo Common** — Supplies shared MongoDB documents, domain models, enums, and repository support types.
- **Openframe Data Mongo Reactive** — Provides reactive MongoDB access patterns for components that require non-blocking persistence.
- **Openframe Data Device Aspect** — Supplies device-related persistence aspects used by the broader data layer.
- **Openframe Core** — Provides shared validation, policy, and utility contracts used by selected data services.

Together, these modules provide the synchronous MongoDB foundation used by OpenFrame OSS Tenant services.