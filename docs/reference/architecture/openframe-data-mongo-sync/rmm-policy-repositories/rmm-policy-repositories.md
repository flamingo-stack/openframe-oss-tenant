# Rmm Policy Repositories

## Introduction

The Rmm Policy Repositories module is the MongoDB data-access layer behind OpenFrame's RMM (Remote Monitoring & Management) scripting and software-update engine. It lives inside the `openframe-data-mongo-sync` library (artifact `com.openframe.oss:openframe-data-mongo-sync`, consumed by this repository at version `7.0.11` from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)) and is assembled into the running services — `openframe-api`, `openframe-management`, `openframe-stream` and others — wherever that artifact is on the classpath.

All source files documented here come from the `com.openframe.data.repository.rmm` package of the OpenFrame OSS Library and are linked back to their origin with the exact GitHub source reference given in each file's header; they are never linked back to this repository.

The module answers the questions that Spring Data's derived-method repositories cannot express cleanly:

- Which devices currently have an **auto-update policy** enabled for a given piece of software, and how is that policy enabled/updated/disabled in bulk across many machines at once?
- What happened to a **package-update rollout** on one specific device (did it finish, and with what outcome)?
- Which **scripts** and **script schedules** exist for a tenant, paginated, filtered, searched and faceted for the UI's list/filter panels?
- What is the **execution history** of a script — per script, per schedule, or per software action — with cursor-based pagination and live status roll-ups?
- What is the current **aggregate status** of a software install/uninstall/update action across every targeted device?

Because MongoDB's query DSL and Spring Data's aggregation framework cannot express cursor pagination, multi-criteria faceting and compound keyset ordering as derived (`findBy...`) methods, every one of these responsibilities is implemented as a **custom repository**: a small interface plus a `MongoTemplate`-backed implementation.

## Architecture Overview

The module is composed of three closely related repository families, each covering one RMM sub-domain. They all share the same `MongoTemplate` client and the same cursor/keyset pagination conventions, but operate on different MongoDB collections.

```mermaid
flowchart TD
    subgraph consumers["RMM Service Layer (openframe-api / openframe-management / openframe-stream)"]
        RmmServices["RMM Services & Datafetchers"]
    end

    subgraph rmm_policy["Rmm Policy Repositories"]
        direction TB
        subgraph catalog["Script & Schedule Catalog"]
            ScriptRepo["CustomScriptRepository"]
            ScheduleRepo["CustomScriptScheduleRepository"]
        end
        subgraph exec["Execution History"]
            ExecRepo["CustomScriptExecutionRepository"]
            ScheduleExecRepo["CustomScheduleScriptExecutionRepository"]
        end
        subgraph software["Software Auto-Update & Action Tracking"]
            PolicyRepo["CustomPackageAutoUpdatePolicyRepository"]
            DeviceStateRepo["CustomPackageUpdateDeviceStateRepository"]
            ActionAggRepo["SoftwareActionAggregationRepository"]
        end
    end

    subgraph mongo["MongoDB Collections"]
        ScriptsCol[("scripts")]
        SchedulesCol[("script_schedules")]
        ExecutionsCol[("script_executions")]
        PoliciesCol[("package_auto_update_policies")]
        DeviceStateCol[("package_update_device_state")]
        TagAssignCol[("tag_assignments")]
    end

    RmmServices --> ScriptRepo
    RmmServices --> ScheduleRepo
    RmmServices --> ExecRepo
    RmmServices --> ScheduleExecRepo
    RmmServices --> PolicyRepo
    RmmServices --> DeviceStateRepo
    RmmServices --> ActionAggRepo

    ScriptRepo --> ScriptsCol
    ScriptRepo --> TagAssignCol
    ScheduleRepo --> SchedulesCol
    ExecRepo --> ExecutionsCol
    ScheduleExecRepo --> ExecutionsCol
    PolicyRepo --> PoliciesCol
    DeviceStateRepo --> DeviceStateCol
    ActionAggRepo --> ExecutionsCol
```

## How the Pieces Fit Together

A typical "run a script on a schedule" flow touches every sub-domain in this module:

```mermaid
sequenceDiagram
    participant UI as "Admin UI"
    participant Catalog as "Script/Schedule Catalog"
    participant Dispatcher as "Schedule Dispatcher"
    participant ExecRepo as "Execution Repositories"
    participant Agent as "Device Agent"

    UI->>Catalog: Create script, create schedule
    Catalog-->>UI: Script and schedule page results, facets
    Dispatcher->>ExecRepo: saveQueued / saveRunning leaf rows per machine
    Agent->>ExecRepo: Report terminal status (SUCCESS, FAILED, SCRIPT_ERROR)
    UI->>ExecRepo: Fetch Execution History page, facets, device-responded counts
    UI->>Catalog: Fetch Schedule Runs page (per-fire header rollup)
```

For software package auto-updates, the flow is a little different: a policy is enabled once per `(tenant, machine, package)` and then reused to gate future dispatches, while every dispatch result is both recorded as a `script_executions` leaf and rolled up into a `SoftwareActionSummary` for the UI's Software Actions list.

## Repository Responsibilities

The module groups into three repository families, each documented below with the collections it owns and the behaviour its implementation provides.

### Script and Schedule Catalog

Owns the `scripts` and `script_schedules` collections: tenant-scoped, keyset-paginated, filterable and faceted listings that back the Scripts and Script Schedules screens, including shell/platform/author facets and tag-based filtering.

#### Script Catalog

`CustomScriptRepository` and `CustomScriptRepositoryImpl` provide the tenant-scoped script list and its supporting read models. The interface exposes page retrieval, total counts, shell/platform/author facets, sort-field validation and default-sort selection. The implementation:

- Excludes system and software scripts from the managed catalog.
- Hides soft-deleted scripts by default while allowing an explicit status filter to request them.
- Filters by shell, supported platform, creator and tag assignments. Tag filters are resolved through the `tag_assignments` collection for entity type `SCRIPT`.
- Searches script names with escaped, case-insensitive substring regular expressions.
- Uses `_id` or `(sortField, _id)` keysets, including explicit handling for null sort values and stable tie-breaking.

Source: [`CustomScriptRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptRepository.java) and [`CustomScriptRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptRepositoryImpl.java).

#### Script Schedule Catalog

`CustomScriptScheduleRepository` and `CustomScriptScheduleRepositoryImpl` provide the equivalent schedule catalog. They support status, platform, author and `startAt` range filters, name search, total counts and platform/author facets. Schedule ordering has two aggregation-backed special cases:

- **Device count**: looks up `script_schedules_machines_assigned`, computes the assigned-device count, then applies a compound `(deviceCount, _id)` keyset.
- **Start time**: derives a trigger bucket so `DEVICE_ONLINE` schedules, which have no `startAt`, remain consistently ordered; the cursor contains `triggerBucket|startAtMillis|id`.

Other sorts use `(sortField, _id)` keysets, with null values handled explicitly so no rows are skipped at a tie or null boundary.

Source: [`CustomScriptScheduleRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptScheduleRepository.java) and [`CustomScriptScheduleRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptScheduleRepositoryImpl.java).

### Execution History Repositories

Owns per-machine execution leaves and schedule-level run headers in `script_executions` and related collections.

#### Script Execution History

`CustomScriptExecutionRepository` and `CustomScriptExecutionRepositoryImpl` persist one leaf row per machine and execution, then expose history views over those rows. `saveQueued` and `saveRunning` create rows with tenant, execution, script/schedule or software owner, machine, package/software context, timestamps and the initial status.

History queries support three owner modes:

- **Script owner**: matches `scriptId`.
- **Schedule owner**: matches `scheduleId`.
- **Software owner**: matches package manager, package name and software action.

The implementation supports status, initiator, machine, source, test-run and dispatched-time filters; escaped case-insensitive search across execution id, machine id, stdout and stderr; four sortable timestamp/id fields; and facets that omit their own active filter. It also provides primary-read lookups for a machine's execution rows and a `LeafStatusCounts` roll-up that classifies an execution as still in progress, failed or containing script errors.

Source: [`CustomScriptExecutionRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptExecutionRepository.java) and [`CustomScriptExecutionRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptExecutionRepositoryImpl.java).

#### Schedule Run History

`CustomScheduleScriptExecutionRepository` and its implementation query the schedule-level `ScheduleScriptExecution` headers. They provide newest-first or caller-selected pages, inclusive `dispatchedAt` ranges, status subsets, execution-id search, counts, status/initiator facets and cursor encoding. The `countRespondedDevicesByExecutionIds` aggregation reads the `script_executions` leaf collection, groups first by `(executionId, machineId)`, then by execution id, so each device is counted once even when it has multiple script leaves.

Source: [`CustomScheduleScriptExecutionRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScheduleScriptExecutionRepository.java) and [`CustomScheduleScriptExecutionRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScheduleScriptExecutionRepositoryImpl.java).

### Software Auto-Update and Action Tracking

Owns package policy state, per-device package-update state, and cross-collection software-action roll-ups.

#### Package Auto-Update Policies

`CustomPackageAutoUpdatePolicyRepository` and its implementation maintain package auto-update policy state in bulk:

- `enable` performs unordered, distinct-machine upserts keyed by tenant, machine, package manager and package name. It preserves creation metadata and updates policy settings, package metadata, version and actor fields.
- `updateSettings` updates enabled policies for one tenant/software/package and selected machines without changing `lastVersion`.
- `disableBySoftwareId` disables all enabled policies for a tenant/software pair.
- `disableOthersOfSoftware` disables enabled policies that are on another machine, package manager or package, enforcing one active package policy per software on the selected scope.
- `findSoftwareIds` and `findEnabledSoftwareIds` return distinct software identifiers for policy navigation.

Source: [`CustomPackageAutoUpdatePolicyRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomPackageAutoUpdatePolicyRepository.java) and [`CustomPackageAutoUpdatePolicyRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomPackageAutoUpdatePolicyRepositoryImpl.java).

#### Package Update Device State

`CustomPackageUpdateDeviceStateRepository` exposes one conditional transition: `finishInProgress`. Its implementation matches tenant, request, machine and `IN_PROGRESS`, then writes the final `SoftwareActionStatus`, failure message and update time with `updateFirst`. The boolean result is an optimistic concurrency signal: `true` means this caller performed the transition, while `false` means another worker already moved the row or no matching in-progress row existed.

Source: [`CustomPackageUpdateDeviceStateRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomPackageUpdateDeviceStateRepository.java) and [`CustomPackageUpdateDeviceStateRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomPackageUpdateDeviceStateRepositoryImpl.java).

#### Software Action Aggregation

`SoftwareActionAggregationRepositoryImpl` reconciles software-action result documents with their per-machine `script_executions` leaves. Its pipeline:

1. Filters action results by tenant, requested action/kind/package manager and package-name search.
2. Looks up matching execution leaves by tenant and execution id.
3. Groups leaves into distinct responded and waiting machine sets, detects in-progress and unsuccessful leaves, and derives first-dispatched and last-finished timestamps.
4. Reconciles live status with precedence `WAITING`, then `IN_PROGRESS`, then `FAILED`, then `COMPLETED` whenever leaves exist; scheduled rows are excluded from normal list results.
5. Projects a compact `SoftwareActionSummary` with package metadata, counts, status, timestamps and ownership fields.

It supports filtered pages, counts, facets and direct lookup by execution id. Unlike the catalog and history repositories, its list API uses validated offset pagination (`skip` and `limit`) because the sorted result is a derived aggregation rather than a directly paginable document collection.

Source: [`SoftwareActionAggregationRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/SoftwareActionAggregationRepositoryImpl.java).

## Shared Conventions

All repositories in this module follow the same conventions, established by the earliest files in the package and reused throughout:

- **Tenant isolation**: every query is scoped by a mandatory `tenantId` criterion — there is no cross-tenant read path.
- **Keyset / cursor pagination**: instead of `skip`/`limit` offsets, list queries take an opaque cursor (a raw `ObjectId` hex, or a compound `value|id` string for non-`_id` sort fields) representing the boundary row of the previous page. Callers request `limit + 1` rows to detect whether another page follows, and an unusable cursor raises `InvalidCursorException`.
- **Backward pagination**: a `backward` flag flips the effective sort/comparison direction so that paging "before" a cursor returns the rows immediately ahead of it; the caller reverses the result list for display.
- **Facets over filters**: each filterable field exposes a `facet(...)` query that reuses every *other* active filter criterion but drops its own field's constraint, so a dropdown keeps offering every switchable value instead of collapsing to the currently selected one.
- **Soft deletion**: catalog repositories (scripts, schedules) default to excluding `DELETED` status unless the caller explicitly asks for it.
- **`MongoTemplate` over Spring Data derived queries**: every implementation is a plain `@Repository` built directly on `MongoTemplate`, because cursor pagination, compound keysets and multi-stage aggregations cannot be expressed as `findBy...` derived methods.

## Where This Fits In The Platform

This module is one of many repository families bundled inside `openframe-data-mongo-sync`, the Mongo-backed persistence layer published by the OpenFrame OSS Library. The services that assemble this library at runtime — `openframe-api`, `openframe-management` and `openframe-stream` in this repository — expose the RMM scripting, scheduling and software-action features documented here through their respective API, GraphQL and streaming layers. Refer to those services' own documentation for how they wire RMM requests through to this repository layer.
