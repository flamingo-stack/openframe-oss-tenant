# Sdk Fleetmdm

## Overview

Sdk Fleetmdm is the tenant repository's Java-facing model boundary for Fleet MDM data supplied by the OpenFrame OSS Library. The module contains three Jackson-compatible data-transfer models used to represent assigned hosts and osquery table metadata:

- `AssignedHost` identifies a Fleet MDM host by its numeric identifier.
- `OsqueryTableSchema` describes an osquery table and its supported platforms, columns, documentation, and runtime characteristics.
- `OsqueryColumnSchema` describes an individual table column, including its type, platform availability, indexing, visibility, and whether it is required.

The implementation is supplied by the pinned `com.openframe.oss:fleetmdm` artifact at version `7.0.11`; this repository consumes the artifact rather than defining the classes locally. The source files are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/sdk/fleetmdm/src/main/java/com/openframe/sdk/fleetmdm/model).

## Purpose and Scope

Sdk Fleetmdm provides a deliberately small, forward-compatible model layer for integrations that exchange Fleet MDM and osquery metadata. Its responsibilities are limited to:

1. Mapping JSON properties into Java objects through Jackson.
2. Exposing mutable model properties through Lombok-generated accessors.
3. Preserving compatibility when Fleet MDM adds fields that the current client does not yet model.
4. Capturing the relationship between an osquery table and its ordered collection of column definitions.

The module does not contain HTTP clients, persistence, validation rules, scheduling, or Fleet MDM request orchestration. Those concerns belong to the consuming service or to other OpenFrame OSS Library modules.

## Architecture Overview

The module is a leaf model dependency. Fleet MDM JSON is deserialized into these models, after which consuming OpenFrame services can use the normalized representation in device, inventory, reporting, or management workflows.

```mermaid
flowchart LR
    FleetMdm["Fleet MDM JSON"] --> Jackson["Jackson Deserialization"]
    Jackson --> Host["AssignedHost"]
    Jackson --> Table["OsqueryTableSchema"]
    Table --> Column["OsqueryColumnSchema"]
    Host --> Consumers["OpenFrame Consuming Services"]
    Table --> Consumers
    Column --> Consumers
```

### Model Relationships

`OsqueryTableSchema` owns a list of `OsqueryColumnSchema` values. The table model describes table-level metadata, while the column model describes the schema of each field. `AssignedHost` is independent of the osquery schema models and represents the host identity returned by Fleet MDM.

```mermaid
classDiagram
    class AssignedHost {
        +Long id
    }
    class OsqueryTableSchema {
        +String name
        +List~String~ platforms
        +String description
        +List~OsqueryColumnSchema~ columns
        +String examples
        +String notes
        +String url
        +boolean evented
        +boolean cacheable
    }
    class OsqueryColumnSchema {
        +String name
        +String type
        +String description
        +List~String~ platforms
        +String notes
        +boolean required
        +Boolean hidden
        +Boolean index
    }
    OsqueryTableSchema "1" *-- "0..*" OsqueryColumnSchema : contains
```

## Components

### AssignedHost

Source: [AssignedHost.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/sdk/fleetmdm/src/main/java/com/openframe/sdk/fleetmdm/model/AssignedHost.java)

`AssignedHost` is a minimal response model containing the Fleet MDM host identifier:

- `id` is a nullable `Long` mapped explicitly from the JSON property `id`.
- Lombok `@Getter` and `@Setter` provide property accessors.
- Jackson `@JsonIgnoreProperties(ignoreUnknown = true)` allows newer Fleet MDM responses to include fields not represented by this version of the SDK.

The model is appropriate when a Fleet MDM response needs to communicate host assignment identity without coupling the consumer to the full host resource representation.

### OsqueryTableSchema

Source: [OsqueryTableSchema.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/sdk/fleetmdm/src/main/java/com/openframe/sdk/fleetmdm/model/OsqueryTableSchema.java)

`OsqueryTableSchema` represents table-level osquery metadata:

| Property | Type | Meaning |
| --- | --- | --- |
| `name` | `String` | Table name. |
| `platforms` | `List<String>` | Platforms on which the table is available. |
| `description` | `String` | Human-readable table description. |
| `columns` | `List<OsqueryColumnSchema>` | Column definitions belonging to the table. |
| `examples` | `String` | Example queries or usage guidance. |
| `notes` | `String` | Additional table-specific notes. |
| `url` | `String` | External documentation or reference URL. |
| `evented` | `boolean` | Whether the table supports event-based collection. |
| `cacheable` | `boolean` | Whether table results can be cached. |

The class uses Lombok `@Data`, which supplies accessors, mutators, equality, hash-code, and string representation methods. Unknown JSON fields are ignored so the model remains tolerant of additive Fleet MDM schema changes.

### OsqueryColumnSchema

Source: [OsqueryColumnSchema.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/sdk/fleetmdm/src/main/java/com/openframe/sdk/fleetmdm/model/OsqueryColumnSchema.java)

`OsqueryColumnSchema` represents one field in an osquery table:

| Property | Type | Meaning |
| --- | --- | --- |
| `name` | `String` | Column name. |
| `type` | `String` | Fleet MDM or osquery-reported column type. |
| `description` | `String` | Human-readable column description. |
| `platforms` | `List<String>` | Platforms that expose the column. |
| `notes` | `String` | Additional column-specific guidance. |
| `required` | `boolean` | Whether the column is required by the schema. |
| `hidden` | `Boolean` | Optional visibility flag. |
| `index` | `Boolean` | Optional indexing flag. |

The primitive `required` field has a default value of `false` when absent. `hidden` and `index` are boxed `Boolean` values, allowing the deserializer to distinguish `false` from an omitted value when the upstream payload does not specify those flags.

## Data Flow

A typical consumption path begins with a Fleet MDM payload and ends with a service-level operation such as host selection or schema presentation.

```mermaid
sequenceDiagram
    participant Fleet as "Fleet MDM"
    participant Client as "OpenFrame Client"
    participant Jackson as "Jackson Mapper"
    participant Service as "Consuming Service"

    Fleet->>Client: Return host or osquery metadata JSON
    Client->>Jackson: Deserialize response
    Jackson-->>Client: AssignedHost or OsqueryTableSchema
    Client->>Service: Provide typed model
    Service->>Service: Select host or inspect table columns
```

## Serialization and Compatibility Behavior

All three models are designed for tolerant JSON deserialization:

- `@JsonIgnoreProperties(ignoreUnknown = true)` prevents additive upstream fields from causing deserialization failures.
- `AssignedHost.id` uses `@JsonProperty("id")` to make the wire-name mapping explicit.
- `OsqueryTableSchema.columns` establishes the nested table-to-column relationship.
- Lombok-generated methods avoid hand-written boilerplate while retaining ordinary Java bean-style access.

The models do not enforce required-field validation, normalize platform names, or validate URLs and type strings. Consumers that need those guarantees must apply validation at their own boundary.

## Integration in OpenFrame OSS Tenant

Sdk Fleetmdm is consumed as part of the tenant's OpenFrame OSS Library dependency set. The tenant publishes service artifacts such as the OpenFrame API, client, management, stream, and gateway services, while the Fleet MDM SDK supplies shared model types used by the assembled runtime.

The module has no independently recorded downstream consumers in the repository ecosystem snapshot. Its operational relevance comes from its inclusion in the shared library dependency graph and from the services that use Fleet MDM data elsewhere in the OpenFrame stack.

## Operational Considerations

- **Version alignment:** Keep the model expectations aligned with `com.openframe.oss:fleetmdm:7.0.11` unless the tenant dependency is intentionally upgraded.
- **Forward compatibility:** Unknown fields are ignored, which protects deserialization from additive API changes but also means new fields are silently unavailable to consumers until the model is updated.
- **Nullability:** `id`, collection properties, strings, and boxed flags may be absent or null in incoming payloads. Consumers should handle incomplete responses explicitly.
- **Schema interpretation:** `required`, `hidden`, and `index` describe upstream metadata; they are not runtime database constraints enforced by this module.
- **Source ownership:** The implementation is in the OpenFrame OSS Library, so changes to these models should be reviewed and released there before updating the tenant's pinned dependency.

## Summary

Sdk Fleetmdm is a compact, Jackson-compatible model boundary between Fleet MDM payloads and OpenFrame services. `AssignedHost` carries host identity, while `OsqueryTableSchema` and `OsqueryColumnSchema` preserve table and column metadata for osquery-aware workflows. The module intentionally remains free of transport and business logic, making it reusable across the tenant's service layer while remaining tolerant of additive Fleet MDM response fields.
