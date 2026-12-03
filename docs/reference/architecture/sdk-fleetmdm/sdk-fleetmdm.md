# Sdk Fleetmdm

## Overview

The Sdk Fleetmdm module provides the Java model layer used to exchange Fleet MDM and osquery metadata with OpenFrame services. It is consumed from the `com.openframe.oss:fleetmdm` library at version `7.0.11` and is assembled into the OpenFrame OSS Tenant service.

The module currently exposes three Jackson-compatible data-transfer models:

- `AssignedHost`, which represents the Fleet MDM host identifier associated with an assignment.
- `OsqueryColumnSchema`, which describes one column in an osquery table schema.
- `OsqueryTableSchema`, which describes an osquery table and its columns.

These classes are intentionally data-focused. They do not perform HTTP calls, persistence, validation, authorization, scheduling, or query execution. Service modules consume them as serialized request or response data when integrating Fleet MDM capabilities into the broader OpenFrame platform.

## Module Position in the System

The Sdk Fleetmdm module is an upstream SDK artifact rather than an application service. The tenant services depend on the library artifact, while the model classes provide the typed representation required at integration boundaries.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] -->|"Maven dependency 7.0.11"| FleetSdk["Fleet MDM SDK"]
    FleetSdk --> Assigned["AssignedHost"]
    FleetSdk --> Table["OsqueryTableSchema"]
    Table --> Column["OsqueryColumnSchema"]
    FleetMdm["Fleet MDM API"] -->|"JSON payloads"| Tenant
    Tenant -->|"Jackson mapping"| FleetSdk
```

The model relationship is hierarchical: a table schema contains zero or more column schemas, while an assigned host is an independent identifier model.

## Architecture Overview

```mermaid
classDiagram
    class AssignedHost {
        Long id
    }
    class OsqueryTableSchema {
        String name
        List~String~ platforms
        String description
        List~OsqueryColumnSchema~ columns
        String examples
        String notes
        String url
        boolean evented
        boolean cacheable
    }
    class OsqueryColumnSchema {
        String name
        String type
        String description
        List~String~ platforms
        String notes
        boolean required
        Boolean hidden
        Boolean index
    }
    OsqueryTableSchema "1" --> "0..*" OsqueryColumnSchema : contains
```

## Components

### Assigned Host

`AssignedHost` is a small representation of a Fleet MDM host assignment. Its `id` property is a nullable `Long`, allowing the model to represent the numeric host identifier returned by Fleet MDM.

The class uses Lombok `@Getter` and `@Setter`, so callers interact with the property through generated accessor methods. Jackson maps the JSON field named `id` explicitly through `@JsonProperty("id")`. Unknown JSON properties are ignored through `@JsonIgnoreProperties(ignoreUnknown = true)`, which makes the model tolerant of additional fields introduced by the remote API.

Source: [AssignedHost.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/sdk/fleetmdm/src/main/java/com/openframe/sdk/fleetmdm/model/AssignedHost.java)

### Osquery Column Schema

`OsqueryColumnSchema` describes an individual column exposed by an osquery table. It contains both presentation metadata and query-behavior metadata:

| Property | Type | Purpose |
| --- | --- | --- |
| `name` | `String` | Column name. |
| `type` | `String` | Column data type. |
| `description` | `String` | Human-readable explanation of the column. |
| `platforms` | `List<String>` | Platforms on which the column is available. |
| `notes` | `String` | Additional implementation or usage notes. |
| `required` | `boolean` | Indicates whether the column is required by the schema. |
| `hidden` | `Boolean` | Optional flag indicating whether the column should be hidden. |
| `index` | `Boolean` | Optional flag indicating whether the column is indexed. |

The primitive `required` field has a default value of `false` when absent from input. The nullable `hidden` and `index` fields preserve the distinction between an omitted flag and an explicit `false` value.

The class uses Lombok `@Data`, generating accessors, mutators, equality, hash-code, and string-representation methods. Jackson ignores unknown properties so the SDK can read schema responses that contain fields not yet modeled by this version.

Source: [OsqueryColumnSchema.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/sdk/fleetmdm/src/main/java/com/openframe/sdk/fleetmdm/model/OsqueryColumnSchema.java)

### Osquery Table Schema

`OsqueryTableSchema` is the aggregate model for an osquery table. It identifies the table, describes its availability, and embeds its column definitions.

| Property | Type | Purpose |
| --- | --- | --- |
| `name` | `String` | Table name.
| `platforms` | `List<String>` | Platforms supporting the table.
| `description` | `String` | Human-readable table description.
| `columns` | `List<OsqueryColumnSchema>` | Column definitions belonging to the table.
| `examples` | `String` | Example queries or usage text.
| `notes` | `String` | Additional table-specific notes.
| `url` | `String` | Related documentation or reference URL.
| `evented` | `boolean` | Indicates whether the table supports evented data collection.
| `cacheable` | `boolean` | Indicates whether results can be cached.

The `columns` property creates the primary model relationship in this module. A table schema can contain multiple `OsqueryColumnSchema` objects, allowing callers to render schema documentation, determine platform compatibility, or prepare query-related workflows without handling untyped JSON.

The class uses Lombok `@Data` and Jackson `@JsonIgnoreProperties(ignoreUnknown = true)`. The primitive `evented` and `cacheable` flags default to `false` when absent from a payload.

Source: [OsqueryTableSchema.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/sdk/fleetmdm/src/main/java/com/openframe/sdk/fleetmdm/model/OsqueryTableSchema.java)

## Data Flow

The models are designed for a tolerant JSON boundary. A remote Fleet MDM response is deserialized into the appropriate model, used by tenant-side integration code, and can be serialized again when passed between application layers.

```mermaid
sequenceDiagram
    participant Fleet as Fleet MDM API
    participant Client as OpenFrame Integration
    participant Jackson as Jackson Mapper
    participant Model as Sdk Fleetmdm Models
    Fleet->>Client: Return host or osquery schema JSON
    Client->>Jackson: Deserialize response
    Jackson->>Model: Populate AssignedHost or OsqueryTableSchema
    Model->>Model: Associate table columns
    Model-->>Client: Provide typed data
    Client->>Jackson: Serialize when forwarding or storing data
    Jackson-->>Client: Produce JSON payload
```

## Serialization and Compatibility Behavior

All three models are designed to tolerate additive changes in Fleet MDM payloads:

- `@JsonIgnoreProperties(ignoreUnknown = true)` prevents an unfamiliar response field from failing deserialization.
- JavaBean-style accessors are generated by Lombok and are compatible with standard Jackson property discovery.
- `AssignedHost.id` is explicitly bound to the JSON property `id`.
- Primitive flags such as `required`, `evented`, and `cacheable` use Java defaults when omitted.
- Wrapper flags such as `hidden` and `index` can represent absent values as `null`.

The models do not themselves enforce required fields, allowed platform names, type formats, URL validity, or cross-field consistency. Such policy belongs to the consuming integration or service layer.

## Operational Responsibilities

The Sdk Fleetmdm module has no runtime process of its own. Its operational role is supplied by the tenant services that include the SDK dependency. Consumers are responsible for:

1. Configuring the Fleet MDM endpoint and authentication.
2. Selecting the correct model for each response or request boundary.
3. Handling missing, null, or unknown fields according to application policy.
4. Applying validation before executing queries or presenting schema metadata to users.
5. Managing retries, logging, and transport failures outside these model classes.

## Dependency and Versioning Context

The repository consumes the `com.openframe.oss:fleetmdm` Maven artifact at version `7.0.11`. The source files documented here belong to the OpenFrame OSS Library repository and are linked to their pinned source revision above. Changes to field names or nullability can affect JSON compatibility even when the consuming application source does not change, so SDK upgrades should be tested against representative Fleet MDM payloads.

## Extension Guidelines

When extending the module:

- Preserve existing JSON property names unless a coordinated API migration is intended.
- Prefer wrapper types when an absent value must remain distinguishable from `false` or another primitive default.
- Retain unknown-property tolerance for response models unless strict schema enforcement is explicitly required.
- Add nested models when a payload has a stable structured relationship rather than storing opaque maps.
- Keep transport and business logic outside the model package.
- Add compatibility tests using representative host and osquery schema payloads in the consuming service or SDK test suite.

## Summary

Sdk Fleetmdm is a focused model boundary for Fleet MDM integration. `AssignedHost` carries host identity, `OsqueryTableSchema` represents table-level metadata, and `OsqueryColumnSchema` represents the columns nested within each table. Together, they provide tolerant, typed JSON representations that OpenFrame services can use without coupling Fleet MDM payload handling to unstructured data.