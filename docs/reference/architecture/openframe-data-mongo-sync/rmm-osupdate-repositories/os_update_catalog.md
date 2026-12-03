# Os Update Catalog

The Os Update Catalog module is the catalog persistence boundary for operating-system update data in OpenFrame. It belongs to the `openframe-data-mongo-sync` repository layer, under the `rmm-osupdate-repositories` area. Its purpose is to store and retrieve the update definitions that can be evaluated for managed devices, while keeping catalog data separate from device state, update history, and device-to-update relationships.

The provided module tree identifies this module but does not include its core component source code. Consequently, this document describes the verified module placement and its architectural responsibility, and labels implementation details that require source inspection rather than inventing class names, fields, indexes, or query behavior.

## Module Placement

The module is a child of the RMM operating-system update repository group:

```mermaid
flowchart TD
    Root["OpenFrame Data Mongo Sync"] --> Rmm["RMM OS Update Repositories"]
    Rmm --> Catalog["Os Update Catalog"]
    Rmm --> Devices["Os Update Devices"]
    Rmm --> State["Device Os State"]
    Rmm --> History["Device Os Update History"]
```

The neighboring modules represent separate persistence concerns:

- **Os Update Catalog** stores the update catalog itself.
- **Os Update Devices** associates devices with operating-system update information.
- **Device Os State** represents the current operating-system state for a device.
- **Device Os Update History** records update-related historical events or outcomes.

Their names establish the repository boundary, but the supplied tree does not provide enough information to assert the exact ownership of a field or the relationships between their documents.

## Responsibilities

The Os Update Catalog module should be treated as the persistence-facing home for catalog records used by the operating-system update workflow. Within the available evidence, its responsibilities are:

1. Define the MongoDB representation of an operating-system update catalog entry.
2. Provide synchronous data access for catalog records through the `openframe-data-mongo-sync` repository layer.
3. Keep catalog persistence distinct from per-device state and update history.
4. Support higher-level RMM or API services without embedding update orchestration in the repository module.
5. Preserve the repository's data-access conventions, including shared Mongo configuration and common domain types supplied by sibling modules in the same artifact.

The module tree does not identify whether the module contains a repository interface, a Mongo document, a mapper, custom query methods, or indexes. Those details should be confirmed from the module's core components before extending or documenting its API.

## Architectural Context

The module is part of the tenant service's Java persistence stack. The repository consumes the OpenFrame data and domain libraries at version `7.0.11`, including the synchronous Mongo data artifact and shared Mongo/domain support. The tenant service also exposes API and client artifacts, but this module is not itself an API endpoint or an update execution service.

```mermaid
flowchart LR
    Api["OpenFrame API Services"] --> Domain["RMM OS Update Domain"]
    Domain --> CatalogRepo["Os Update Catalog Repository"]
    CatalogRepo --> MongoSync["Synchronous Mongo Data Layer"]
    MongoSync --> Mongo["MongoDB"]
    Domain --> DeviceRepo["Os Update Devices Repository"]
    Domain --> StateRepo["Device Os State Repository"]
    Domain --> HistoryRepo["Device Os Update History Repository"]
```

The diagram expresses architectural direction rather than a claim about specific call sites. No core component code was supplied for this module, so concrete callers and method names remain to be verified.

## Data Ownership Model

Operating-system update persistence is divided into four conceptual data sets. This separation reduces the chance that a catalog definition is confused with the state of a particular device.

```mermaid
flowchart TD
    Update["Operating-System Update"] --> CatalogData["Catalog Definition"]
    Update --> DeviceData["Device Association"]
    Update --> CurrentState["Current Device State"]
    Update --> HistoricalState["Update History"]
    CatalogData --> CatalogStore["Os Update Catalog"]
    DeviceData --> DeviceStore["Os Update Devices"]
    CurrentState --> StateStore["Device Os State"]
    HistoricalState --> HistoryStore["Device Os Update History"]
```

### Catalog Definition

Catalog data describes an available or managed operating-system update as a reusable definition. The exact fields are not available in the supplied component set. Likely concerns such as release identity, version, applicability, availability, and lifecycle status must not be assumed until the document model is inspected.

### Device Association

Device association answers which managed devices are related to catalog entries. That concern is represented by the sibling **Os Update Devices** module rather than by this module's name.

### Current Device State

Current state describes what is true for a device now, such as an observed operating-system version or update status. That concern belongs to **Device Os State**.

### Historical State

History records what happened over time. This is represented by **Device Os Update History**, which should remain separate from the current catalog definition.

## Typical Read And Write Flow

The following flow shows how a higher-level update workflow can use the catalog persistence boundary without coupling catalog storage to device execution. It is a conceptual flow based on the module hierarchy, not a source-verified method trace.

```mermaid
sequenceDiagram
    participant Service as Update Service
    participant Catalog as Os Update Catalog
    participant Mongo as MongoDB
    participant Device as Device State Repository
    Service->>Catalog: Request applicable catalog data
    Catalog->>Mongo: Read catalog records
    Mongo-->>Catalog: Return catalog records
    Catalog-->>Service: Return catalog data
    Service->>Device: Read device operating-system state
    Device->>Mongo: Read device state
    Mongo-->>Device: Return device state
    Device-->>Service: Return current state
    Service-->>Service: Evaluate update eligibility
```

A write path should similarly preserve the boundary between catalog maintenance and device execution:

```mermaid
flowchart TD
    Input["Catalog Update Input"] --> Validate["Validate Domain Data"]
    Validate --> Persist["Persist Catalog Record"]
    Persist --> Confirm["Confirm Persistence Result"]
    Confirm --> Consumers["Higher-Level Update Workflow"]
    Consumers --> DeviceState["Read Device Os State"]
    DeviceState --> Decision["Make Update Decision"]
```

The actual validation rules, upsert behavior, transaction scope, and result types are not present in the supplied input and require the module source.

## Persistence Boundary

The Os Update Catalog module should remain focused on durable catalog access. The following concerns belong outside this module unless the source code explicitly demonstrates otherwise:

- Operating-system update scheduling.
- Device eligibility or policy decisions.
- Downloading update packages.
- Executing updates on endpoints.
- Publishing update commands or reports.
- Translating external API requests into domain commands.
- Maintaining device heartbeat or telemetry state.

Those concerns are represented elsewhere in the module tree by client, API, service, and platform modules. Keeping them outside the catalog repository makes catalog access reusable for API reads, background evaluation, reporting, and administrative workflows.

## Dependency Relationships

The module is nested under `openframe-data-mongo-sync`, which is accompanied by shared Mongo and domain modules in the larger repository tree. The verified artifact relationships for this service include the following OpenFrame OSS Library dependencies, all pinned to `7.0.11`:

- `com.openframe.oss:openframe-data-mongo-common`
- `com.openframe.oss:openframe-data-mongo-sync`
- `com.openframe.oss:openframe-core`
- `com.openframe.oss:openframe-api-lib`

The catalog module's exact direct dependency set is not available from the empty core-component section. The repository placement indicates that shared persistence conventions should be preferred over introducing module-local infrastructure.

```mermaid
flowchart LR
    CatalogModule["Os Update Catalog"] --> SyncArtifact["OpenFrame Data Mongo Sync"]
    SyncArtifact --> CommonArtifact["OpenFrame Data Mongo Common"]
    SyncArtifact --> CoreArtifact["OpenFrame Core"]
    CatalogModule --> DomainTypes["Shared RMM Domain Types"]
    SyncArtifact --> MongoDb["MongoDB"]
```

## Query And Consistency Considerations

Because no implementation code was supplied, the following are review questions rather than assertions about current behavior:

- Which field or combination of fields uniquely identifies a catalog entry?
- Are catalog writes inserts, replacements, or upserts?
- Which queries are required by update evaluation and API search?
- Are uniqueness and lookup indexes declared with the document or managed elsewhere?
- Does the module return domain objects, persistence documents, optional values, or collections?
- Is soft deletion or catalog deactivation supported?
- Are tenant or organization boundaries encoded in every lookup?
- What consistency guarantees are required when catalog data changes while eligibility is being evaluated?

These questions are especially important because the service is multi-tenant and the surrounding tree contains organization, device, RMM policy, and package repository areas.

## Tenant And Security Boundaries

The repository belongs to the tenant service and must preserve tenant isolation. Catalog queries and writes should use the same tenant or organization scoping conventions as the surrounding RMM repositories. The supplied module tree does not expose the relevant key names or enforcement mechanism, so a maintainer should verify the shared domain and repository components before adding a new query.

Authorization should be enforced by the service or API layer that invokes the repository. The catalog persistence module should not be treated as a substitute for endpoint authorization, organization membership checks, or administrative policy validation.

## Failure Handling And Observability

The module's source is not present, so its exception types and logging behavior cannot be documented precisely. When maintaining it, verify how the surrounding synchronous Mongo repositories handle:

- Connection failures and transient database errors.
- Missing catalog entries.
- Duplicate identifiers or uniqueness violations.
- Malformed persisted documents.
- Serialization and deserialization failures.
- Tenant-scope mismatches.

Logging should avoid exposing tenant-sensitive data or embedding complete catalog documents in error messages. Metrics and retry decisions should remain consistent with the shared Mongo repository conventions rather than being independently defined in one catalog module.

## Testing Strategy

A complete test suite for the Os Update Catalog module should cover the following layers, using the repository's established test infrastructure:

1. **Document mapping tests** verify that catalog fields serialize and deserialize correctly.
2. **Repository contract tests** verify required lookups, persistence operations, empty results, and duplicate behavior.
3. **Tenant-isolation tests** verify that a query cannot return another tenant's catalog records.
4. **Index and uniqueness tests** verify the constraints required by the catalog identity.
5. **Integration tests** verify behavior against the supported MongoDB version and configuration.
6. **Regression tests** verify compatibility with the neighboring device, current-state, and history repositories.

The module tree does not list test components, so no existing test class or fixture should be inferred from this document.

## Extension Guidance

Before adding a catalog field or query:

1. Inspect the module's actual document and repository components.
2. Confirm whether the field belongs to the catalog, device association, current state, or history boundary.
3. Reuse shared identifiers and domain types from the data-common layer.
4. Confirm tenant scoping and index requirements.
5. Check callers in the RMM update services and API data-access layer.
6. Add persistence and integration coverage before changing production behavior.
7. Document any migration required for existing MongoDB records.

Avoid placing update execution, scheduling, package downloading, or endpoint-specific behavior in this module.

## Related Module Documentation

The parent module documentation is available at [RMM OS Update Repositories](rmm-osupdate-repositories.md). The module tree also identifies **Os Update Devices**, **Device Os State**, and **Device Os Update History** as sibling persistence areas, but their documentation files were not provided or verified in this run, so no links to them are included.

## Source Coverage Note

This document was generated from the supplied module tree and ecosystem metadata. The `CORE_COMPONENT_CODES` section contained no source components for Os Update Catalog. Class names, method signatures, collection names, indexes, exact fields, caller identities, and runtime routes therefore require confirmation from the module's implementation before being treated as public API documentation.
