# Audit Conversion

## Overview

The Audit Conversion module provides a MongoDB value converter for audit-oriented JSON text. It transforms a Java map into a deterministic, human-readable JSON string when values are written through Spring Data MongoDB, and reconstructs a map when that string is read.

The module is implemented by `AuditJsonTextConverter` in the OpenFrame OSS Library's `openframe-data-mongo-common` artifact. OpenFrame OSS Tenant consumes that library artifact at version `7.0.11`. The converter is a small persistence boundary: application code supplies structured values, while MongoDB-facing conversion stores or retrieves their JSON-text representation.

Source: [AuditJsonTextConverter.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/audit/AuditJsonTextConverter.java)

## Responsibilities

The Audit Conversion module has four responsibilities:

- Implement Spring Data MongoDB's `MongoValueConverter<Map<String, ?>, String>` contract.
- Convert JSON text into a BSON `Document`, which is returned as a map-compatible value.
- Convert a map into a BSON `Document` through the active `MongoConversionContext`.
- Serialize the document using relaxed JSON with explicit representations for dates, decimal values, and object identifiers.

It does not own audit persistence, repository queries, audit event creation, validation, or schema migration. Those concerns remain outside this converter.

## Position in the Persistence Stack

The converter belongs to the shared MongoDB document-conversion layer supplied by `openframe-data-mongo-common`. It is invoked at the boundary between Spring Data's conversion context and a text-valued MongoDB representation.

```mermaid
flowchart LR
    Application["Audit Values"] --> ConversionContext["MongoConversionContext"]
    ConversionContext --> Converter["AuditJsonTextConverter"]
    Converter --> JsonText["JSON Text"]
    JsonText --> Mongo["MongoDB Field"]
    Mongo --> JsonText
    JsonText --> Converter
    Converter --> MapValue["Map Values"]
```

The converter is therefore format-focused. It relies on the surrounding Spring Data MongoDB infrastructure to decide when conversion is needed and how the resulting string is mapped to a document field.

## Component Structure

The module currently contains one documented component:

| Component | Role |
| --- | --- |
| `AuditJsonTextConverter` | Converts between `Map<String, ?>` values and JSON `String` values for MongoDB conversion. |

The implementation uses the following external types:

| Type | Origin | Purpose |
| --- | --- | --- |
| `Document` | MongoDB BSON API | Parses JSON text and acts as the intermediate document representation. |
| `JsonWriterSettings` | MongoDB BSON API | Defines relaxed JSON output and scalar formatting. |
| `MongoConversionContext` | Spring Data MongoDB | Converts map values into a BSON document using the active mapping configuration. |
| `MongoValueConverter` | Spring Data MongoDB | Defines the read and write conversion contract. |
| `TypeInformation<Document>` | Spring Data | Supplies the target type hint accepted by the conversion context. |
| `Instant` | Java platform | Formats BSON date milliseconds as ISO-8601 text. |

## Conversion Contract

`AuditJsonTextConverter` implements the generic contract:

```java
MongoValueConverter<Map<String, ?>, String>
```

The generic types establish the two sides of the conversion:

- The logical value is a map whose values may have heterogeneous types.
- The stored or transported value is JSON text.

### Read Path

The `read` method accepts JSON text and a `MongoConversionContext`. It parses the text with `Document.parse(json)` and returns the resulting BSON document as the map-compatible result required by the converter contract.

```mermaid
flowchart TD
    JsonInput["JSON String"] --> Parse["Document.parse(json)"]
    Parse --> ParsedDocument["BSON Document"]
    ParsedDocument --> ReadResult["Map<String, ?> Result"]
```

The read context is part of the method signature but is not directly used by the implementation. Parsing is delegated to the BSON document parser, so malformed JSON or input that cannot be represented by `Document` is expected to fail at that boundary.

### Write Path

The `write` method first delegates map conversion to the supplied `MongoConversionContext`:

```java
Document document = context.write(values, NO_TYPE_HINT);
```

The resulting document is then serialized with the module's shared `PLAIN_JSON` settings:

```mermaid
flowchart TD
    MapInput["Map<String, ?>"] --> ContextWrite["context.write(values, null)"]
    ContextWrite --> DocumentValue["BSON Document"]
    DocumentValue --> JsonSettings["Relaxed JSON Settings"]
    JsonSettings --> JsonOutput["JSON String"]
```

Using the conversion context before serialization is important because it preserves Spring Data's configured mapping behavior for nested values and supported MongoDB types. The converter does not manually walk the map.

## JSON Formatting Policy

The static `PLAIN_JSON` configuration uses `JsonMode.RELAXED` and overrides the representation of selected BSON scalar types.

| Value type | Output representation | Reason |
| --- | --- | --- |
| BSON dates | ISO-8601 string generated from epoch milliseconds | Produces readable, portable audit text. |
| BSON `Decimal128` | Plain decimal number from `BigDecimal.toPlainString()` | Avoids scientific notation in serialized values. |
| BSON `ObjectId` | Hexadecimal string | Makes identifiers readable without BSON-specific wrapper syntax. |
| Other supported values | MongoDB relaxed JSON representation | Retains BSON serialization behavior while favoring human readability. |

The date converter creates an `Instant` from the BSON epoch-millisecond value and writes `Instant.toString()`. The decimal converter writes the value as a plain number. The object identifier converter writes `id.toHexString()`.

## Type Hint Behavior

The converter defines:

```java
private static final TypeInformation<Document> NO_TYPE_HINT = null;
```

The `null` type hint is passed to `MongoConversionContext.write`. This tells the context to perform the conversion without supplying an additional target-type hint for `Document`. The design keeps the converter generic and lets the active mapping context determine how the map's contents are materialized.

This is an implementation detail that should remain aligned with the `MongoValueConverter` and Spring Data MongoDB versions used by the consuming application. Changing the target type or introducing a type hint could alter nested-value conversion and persisted JSON output.

## End-To-End Processing Flow

The complete write and read lifecycle can be summarized as follows:

```mermaid
sequenceDiagram
    participant Caller as Application or Mapper
    participant Context as MongoConversionContext
    participant Converter as AuditJsonTextConverter
    participant BSON as BSON Document API
    participant Store as MongoDB Field
    Caller->>Converter: write(map, context)
    Converter->>Context: write(map, null)
    Context-->>Converter: Document
    Converter->>BSON: toJson(PLAIN_JSON)
    BSON-->>Converter: JSON text
    Converter-->>Store: Persist string value
    Store-->>Converter: JSON text
    Converter->>BSON: parse(json)
    BSON-->>Converter: Document
    Converter-->>Caller: Map-compatible value
```

## Data Semantics And Round-Trip Behavior

The converter is intended to preserve the structure of values that the MongoDB mapping context and BSON document model can represent. However, serialization is deliberately configured for readable JSON rather than a lossless BSON interchange format in every possible case.

In particular:

- Dates are emitted as strings, so consumers should interpret ISO-8601 date text according to the audit contract.
- Object identifiers are emitted as hexadecimal strings, so the BSON `ObjectId` wrapper is not retained in the JSON text.
- Decimal values are emitted as JSON numbers using plain decimal notation.
- Nested maps and supported BSON-compatible values are processed by `MongoConversionContext` before serialization.
- The read path parses JSON into a BSON `Document`; the resulting value types follow the BSON parser's interpretation of the text.

Consequently, callers should treat the JSON text as an audit representation and not assume that every value will round-trip with its original BSON-specific type identity.

## Failure Boundaries

The implementation has two primary failure boundaries:

1. **Context conversion failure**: `context.write(values, NO_TYPE_HINT)` may fail when a value cannot be mapped by the active Spring Data MongoDB configuration.
2. **JSON parsing or serialization failure**: `Document.parse(json)` or `Document.toJson(PLAIN_JSON)` may fail when input is malformed or contains unsupported values.

The converter does not catch, translate, or suppress these failures. Error handling is therefore delegated to the calling persistence or mapping layer, which can apply the service's normal logging and retry policy.

## Operational Considerations

### Compatibility

The converter is part of `openframe-data-mongo-common`, an upstream library consumed by OpenFrame OSS Tenant. Changes to its JSON formatting affect persisted audit text and any readers that inspect or process that text. Treat changes to date, decimal, object identifier, or relaxed JSON behavior as a data-format compatibility change.

### Observability

The component contains no logging, metrics, retries, or external I/O. Observability for conversion failures must be supplied by the surrounding MongoDB repository, mapper, or service layer.

### Security And Privacy

The converter serializes every value supplied to `write`. It does not redact fields, remove secrets, or enforce an audit allowlist. Callers must sanitize or select audit values before invoking the conversion path if sensitive data must not be persisted.

## Maintenance Guidance

When modifying this module:

- Preserve the `MongoValueConverter<Map<String, ?>, String>` contract unless all registered conversion paths are updated together.
- Keep the read and write representations mutually understandable.
- Evaluate persisted-data compatibility before changing `PLAIN_JSON` settings.
- Add coverage for dates, `Decimal128`, `ObjectId`, nested values, empty maps, and malformed JSON.
- Verify behavior against the Spring Data MongoDB and MongoDB BSON library versions used by the consuming artifact.
- Document any intentional change from readable audit JSON to a BSON-specific representation.

## Summary

Audit Conversion is a focused adapter between structured audit values and JSON text in the MongoDB persistence pipeline. `AuditJsonTextConverter` delegates structural mapping to Spring Data's conversion context, uses MongoDB's `Document` as the intermediate representation, and applies relaxed JSON formatting with explicit readable representations for dates, decimals, and object identifiers. Its small scope makes it easy to reuse, but its output format is part of the persisted-data contract and should be changed cautiously.
