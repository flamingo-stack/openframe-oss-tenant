# Sdk Fleetmdm

## Overview

The Sdk Fleetmdm module is the Java model layer for the Fleet MDM integration used by OpenFrame. It is delivered by the `com.openframe.oss:fleetmdm` artifact at version `7.0.11`, which this repository consumes from the OpenFrame OSS Library.

The module defines three Jackson-compatible data-transfer models:

- `AssignedHost`, which identifies a Fleet-managed host by numeric ID.
- `OsqueryColumnSchema`, which describes one column exposed by an osquery table.
- `OsqueryTableSchema`, which describes an osquery table and its columns.

These classes are intentionally focused on representation rather than orchestration. The provided module components do not define HTTP endpoints, persistence, scheduling, authentication, or Fleet API clients. Those concerns belong to consuming services and the upstream Fleet MDM SDK implementation.

## Ownership and Dependency Context

The source code documented here is maintained in the OpenFrame OSS Library rather than in this repository. OpenFrame OSS Tenant consumes it as a Maven dependency:

| Item | Value |
| --- | --- |
| Artifact | `com.openframe.oss:fleetmdm` |
| Version | `7.0.11` |
| Source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) |
| Source package | `com.openframe.sdk.fleetmdm.model` |
| Local role | Shared SDK models consumed by tenant services |

The model classes are useful at integration boundaries where JSON returned by Fleet MDM or osquery is converted into typed Java objects. Unknown JSON properties are ignored, allowing the tenant services to tolerate response fields added by Fleet or by a newer SDK payload.

## Architecture Overview

The Sdk Fleetmdm module is a small model boundary. A Fleet MDM payload is deserialized into one of the model types, and consuming OpenFrame services can then inspect host identity, table metadata, and column metadata without coupling their code directly to untyped JSON.

```mermaid
flowchart LR
    FleetPayload["Fleet MDM or osquery JSON"] --> Jackson["Jackson deserialization"]
    Jackson --> AssignedHost["AssignedHost"]
    Jackson --> TableSchema["OsqueryTableSchema"]
    TableSchema --> ColumnSchema["OsqueryColumnSchema"]
    AssignedHost --> Consumer["OpenFrame consuming service"]
    TableSchema --> Consumer
    ColumnSchema --> Consumer
```

The dependency direction is one-way: consumers depend on the SDK model artifact, while the model classes do not depend on tenant application services.

```mermaid
flowchart TD
    Tenant["OpenFrame OSS Tenant"] --> Artifact["fleetmdm 7.0.11"]
    Artifact --> Models["Sdk Fleetmdm models"]
    Models --> Host["AssignedHost"]
    Models --> Table["OsqueryTableSchema"]
    Models --> Column["OsqueryColumnSchema"]
```

## Model Components

### Assigned Host

`AssignedHost` represents a host assignment record with one JSON-mapped property:

| Property | Java type | JSON name | Meaning |
| --- | --- | --- | --- |
| `id` | `Long` | `id` | Numeric identifier of the assigned host |

The class uses Lombok `@Getter` and `@Setter`, so accessors are generated at compile time. Jackson `@JsonProperty("id")` makes the wire name explicit. `@JsonIgnoreProperties(ignoreUnknown = true)` means additional response properties do not fail deserialization.

`AssignedHost` is a minimal identity model. It does not validate whether the ID exists and does not contain host status, platform, enrollment, or assignment metadata.

Source: [AssignedHost.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/sdk/fleetmdm/src/main/java/com/openframe/sdk/fleetmdm/model/AssignedHost.java)

### Osquery Column Schema

`OsqueryColumnSchema` describes one column in an osquery table schema.

| Property | Java type | Purpose |
| --- | --- | --- |
| `name` | `String` | Column name |
| `type` | `String` | Column data type as reported by osquery |
| `description` | `String` | Human-readable column description |
| `platforms` | `List<String>` | Platforms on which the column is available |
| `notes` | `String` | Additional column-specific notes |
| `required` | `boolean` | Whether the column is required |
| `hidden` | `Boolean` | Optional visibility flag |
| `index` | `Boolean` | Optional indexing flag |

The class uses Lombok `@Data`, providing getters, setters, `equals`, `hashCode`, and `toString`. The primitive `required` field defaults to `false` when omitted from JSON. The wrapper fields `hidden` and `index` can remain `null`, preserving the distinction between an omitted flag and an explicit `false` value.

Source: [OsqueryColumnSchema.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/sdk/fleetmdm/src/main/java/com/openframe/sdk/fleetmdm/model/OsqueryColumnSchema.java)

### Osquery Table Schema

`OsqueryTableSchema` describes an osquery table and its available columns.

| Property | Java type | Purpose |
| --- | --- | --- |
| `name` | `String` | Table name |
| `platforms` | `List<String>` | Platforms supported by the table |
| `description` | `String` | Human-readable table description |
| `columns` | `List<OsqueryColumnSchema>` | Column definitions belonging to the table |
| `examples` | `String` | Example usage or query text |
| `notes` | `String` | Additional table-level notes |
| `url` | `String` | Related documentation URL supplied by the payload |
| `evented` | `boolean` | Whether the table supports evented collection |
| `cacheable` | `boolean` | Whether the table supports cached results |

The `columns` property creates the principal relationship in the module: a table contains zero or more `OsqueryColumnSchema` values. Jackson resolves the nested objects using the same model package, with no custom deserializer shown in the provided source.

The `evented` and `cacheable` fields are primitive booleans and therefore default to `false` when omitted. This is different from nullable metadata fields, which remain `null` when no value is supplied.

Source: [OsqueryTableSchema.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/sdk/fleetmdm/src/main/java/com/openframe/sdk/fleetmdm/model/OsqueryTableSchema.java)

## Data Relationships

The models form two independent payload shapes. `AssignedHost` carries host identity, while `OsqueryTableSchema` aggregates column metadata. No direct association between an assigned host and an osquery table is declared by these classes.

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

## Serialization Behavior

All three classes use `@JsonIgnoreProperties(ignoreUnknown = true)`. This provides forward compatibility for payloads that contain fields not represented by the current SDK version. The classes expose conventional bean properties for Jackson serialization and deserialization.

The source shows the following serialization conventions:

1. `AssignedHost.id` is explicitly mapped to the JSON property `id`.
2. The osquery schema fields use their Java field names as JSON property names because no alternate names are declared.
3. Lists represent repeated values such as supported platforms and table columns.
4. Primitive booleans represent non-nullable defaults in the Java model.
5. Boxed booleans preserve an absent-value state for optional metadata flags.

No validation annotations, custom constructors, custom serializers, or custom deserializers are present in the documented classes. Consumers should apply business validation after deserialization if an operation requires a non-null host ID, table name, or column name.

## Typical Processing Flow

The models support a read-oriented integration flow. The exact Fleet MDM request and response endpoints are not defined by the provided module components, so this flow describes only the model boundary rather than a particular route.

```mermaid
sequenceDiagram
    participant Source as "Fleet MDM or osquery source"
    participant Client as "Consuming OpenFrame service"
    participant Jackson as "Jackson mapper"
    participant Model as "Sdk Fleetmdm model"

    Source->>Client: Return JSON payload
    Client->>Jackson: Deserialize response
    Jackson->>Model: Construct typed model
    Model-->>Client: Expose host or schema data
    Client->>Client: Apply service-specific validation and processing
```

## Compatibility Considerations

### Unknown Fields

Because unknown properties are ignored, adding fields to an upstream Fleet MDM response should not by itself break deserialization. This behavior can also hide unexpected spelling or contract changes, so consumers that require strict schema enforcement should perform explicit checks at the service boundary.

### Nullability and Defaults

The model types use a mixture of nullable references, primitive values, and boxed values:

- Reference fields such as `name`, `description`, `url`, and `columns` may be `null` when absent.
- Primitive booleans such as `required`, `evented`, and `cacheable` default to `false` when absent.
- Boxed booleans such as `hidden` and `index` can represent `true`, `false`, or `null`.
- `AssignedHost.id` is a nullable `Long`; absence is distinguishable from numeric zero.

Consumers should avoid assuming that every descriptive field is populated merely because deserialization succeeded.

### Collection Handling

`platforms` and `columns` are represented as lists. The model definitions do not show normalization, deduplication, ordering guarantees, or immutable collection wrappers. Any such policy must be implemented by the consuming service.

## Scope and Non-Responsibilities

The Sdk Fleetmdm module provides data structures only. Based on the supplied components, it does not provide:

- Fleet MDM transport or HTTP client behavior.
- Authentication, token management, or tenant selection.
- Query execution or osquery scheduling.
- Host assignment workflows.
- Persistence or caching.
- Validation beyond Jackson field mapping and Lombok-generated accessors.
- Controller, command-line, or service lifecycle integration.

This separation allows OpenFrame services to evolve integration workflows independently from the stable representation of Fleet and osquery metadata.

## Maintenance Notes

When extending the module, preserve the existing wire-compatibility approach unless a deliberate contract change is required:

- Keep JSON property names aligned with the upstream payload.
- Consider whether new booleans should be primitive or boxed based on whether omission has semantic meaning.
- Retain unknown-property tolerance for additive upstream changes unless strict rejection is intentional.
- Add nested model types when a payload has a stable structure rather than exposing untyped maps.
- Keep transport and workflow behavior outside the model package.

The documented source is pinned to the OpenFrame OSS Library revision represented by the links above. If the dependency version changes, re-check field names, nullability, annotations, and source links against the new revision.
