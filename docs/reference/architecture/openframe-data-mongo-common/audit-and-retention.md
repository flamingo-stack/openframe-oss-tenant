# Audit And Retention

The Audit And Retention module provides shared MongoDB persistence behavior for two cross-cutting concerns in OpenFrame: converting audit payloads between Java maps and readable JSON text, and defining the notification-history retention period. It is part of the `openframe-data-mongo-common` library supplied by OpenFrame OSS Library and consumed by this repository at version `7.0.11`.

The module contains two small, deliberately focused components:

- `AuditJsonTextConverter`, a Spring Data MongoDB value converter for audit JSON fields.
- `NotificationRetention`, the canonical 30-day notification-history TTL constant.

The implementation source is maintained in the [OpenFrame OSS Library AuditJsonTextConverter source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/audit/AuditJsonTextConverter.java) and the [OpenFrame OSS Library NotificationRetention source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/notification/NotificationRetention.java).

## Module Scope

Audit And Retention is a common-data module rather than an application service. It does not expose HTTP endpoints, schedule cleanup jobs, or own a MongoDB repository. Instead, it supplies reusable conversion and policy primitives to the MongoDB document and repository layers.

| Component | Responsibility | Runtime boundary |
| --- | --- | --- |
| `AuditJsonTextConverter` | Converts `Map<String, ?>` audit values to JSON text and parses JSON text back to a MongoDB `Document`-compatible map | Spring Data MongoDB conversion pipeline |
| `NotificationRetention` | Publishes the notification-history TTL as seconds | MongoDB TTL-index configuration |

## Architecture Overview

The module sits below the service and repository layers. Audit documents use the converter when values cross the Java-to-MongoDB boundary, while notification repositories or configuration use the shared retention constant when defining the `createdAt` TTL index.

```mermaid
flowchart LR
    Services["OpenFrame Services"] --> Repositories["MongoDB Repositories"]
    Repositories --> Conversion["Spring Data MongoDB Conversion"]
    Conversion --> AuditConverter["AuditJsonTextConverter"]
    Repositories --> RetentionPolicy["NotificationRetention"]
    AuditConverter --> MongoDB["MongoDB Documents"]
    RetentionPolicy --> TTLIndex["Notification createdAt TTL Index"]
    TTLIndex --> MongoDB
```

The repository graph identifies the implementation as an upstream library component. This tenant repository consumes `com.openframe.oss:openframe-data-mongo-common` at version `7.0.11`; the component therefore runs as part of the assembled OpenFrame services that use the shared MongoDB data stack.

## Audit JSON Conversion

### Conversion Contract

`AuditJsonTextConverter` implements Spring Data MongoDB's `MongoValueConverter<Map<String, ?>, String>` contract:

- **Read direction:** accepts JSON text and returns a parsed `Map<String, ?>` through `Document.parse`.
- **Write direction:** accepts a map, delegates nested value conversion to the supplied `MongoConversionContext`, and serializes the resulting MongoDB `Document` as JSON text.
- **Storage representation:** the write path produces a `String`, making the audit value suitable for a text-backed document field.

The converter is intentionally generic about the contents of the map. MongoDB and Spring Data perform the nested value handling, while the converter standardizes the external JSON representation.

### Write Path

```mermaid
sequenceDiagram
    participant Domain as Domain Object
    participant Spring as Spring Data MongoDB
    participant Converter as AuditJsonTextConverter
    participant Context as MongoConversionContext
    participant Document as BSON Document
    participant Store as MongoDB
    Domain->>Spring: Persist audit map
    Spring->>Converter: write(values, context)
    Converter->>Context: write(values, no type hint)
    Context-->>Converter: BSON Document
    Converter->>Document: toJson(PLAIN_JSON)
    Document-->>Converter: Readable JSON text
    Converter-->>Spring: String value
    Spring->>Store: Write audit field
```

The converter passes `null` as the `TypeInformation<Document>` argument when asking the conversion context to write the map. This suppresses an explicit type hint for the intermediate document and keeps the serialized audit value focused on the payload itself.

### Read Path

The read operation is intentionally small:

1. Spring Data supplies the stored JSON string.
2. `AuditJsonTextConverter.read` calls `Document.parse(json)`.
3. The parsed document is returned as a `Map<String, ?>` to the conversion pipeline.

```mermaid
flowchart TD
    StoredText["Stored JSON Text"] --> Parse["Document.parse"]
    Parse --> ParsedDocument["Parsed BSON Document"]
    ParsedDocument --> AuditMap["Map<String, ?>"]
    AuditMap --> Domain["Audit Domain Value"]
```

### Plain JSON Formatting

The converter uses a shared `JsonWriterSettings` instance named `PLAIN_JSON` with relaxed JSON output. It overrides several BSON-specific encodings:

| BSON value | JSON output | Purpose |
| --- | --- | --- |
| Date/time milliseconds | ISO-8601 text produced from `Instant` | Makes timestamps readable and stable for audit consumers |
| BSON `Decimal128` | Plain decimal number from `BigDecimal` | Avoids scientific notation where possible |
| BSON `ObjectId` | Hexadecimal string | Makes identifiers portable as ordinary JSON values |

The date converter uses `Instant.ofEpochMilli(millis).toString()`. Consequently, audit timestamps written by this component are UTC-based ISO-8601 strings rather than MongoDB extended JSON date wrappers.

The decimal converter uses `amount.bigDecimalValue().toPlainString()`, preserving a non-exponential decimal representation. The ObjectId converter uses `id.toHexString()`, which removes BSON-specific wrapper syntax while retaining the identifier value.

## Notification Retention

`NotificationRetention` is a non-instantiable utility class containing the public constant `HISTORY_TTL_SECONDS`:

```java
public static final int HISTORY_TTL_SECONDS = 2_592_000;
```

The value equals 30 days expressed in seconds. Its documented use is the `expireAfterSeconds` value of a MongoDB TTL index on the `createdAt` field for notification history and read states.

```mermaid
flowchart TD
    RetentionConstant["HISTORY_TTL_SECONDS: 2,592,000"] --> TTLConfiguration["MongoDB TTL Index Configuration"]
    TTLConfiguration --> CreatedAt["Notification createdAt Field"]
    CreatedAt --> AgeCheck["MongoDB Evaluates Document Age"]
    AgeCheck -->|"Older than 30 days"| Expire["Document Eligible for Expiration"]
    AgeCheck -->|"Within 30 days"| Keep["Document Retained"]
```

The constant defines the retention policy value; MongoDB performs the eventual expiration. The module does not implement deletion itself, and TTL expiration is subject to MongoDB's normal TTL monitor behavior rather than an exact per-document deletion time.

## Component Interaction

The two components address different persistence concerns but share the same common-data boundary:

```mermaid
classDiagram
    class AuditJsonTextConverter {
        +read(String json, MongoConversionContext context) Map
        +write(Map values, MongoConversionContext context) String
        -PLAIN_JSON JsonWriterSettings
        -NO_TYPE_HINT TypeInformation
    }
    class NotificationRetention {
        +HISTORY_TTL_SECONDS int
    }
    class MongoConversionContext {
        +write(Object value, TypeInformation typeHint) Document
    }
    class MongoDocument {
        +parse(String json) Document
        +toJson(JsonWriterSettings settings) String
    }
    AuditJsonTextConverter ..> MongoConversionContext : delegates nested conversion
    AuditJsonTextConverter ..> MongoDocument : parses and serializes
    NotificationRetention ..> MongoDocument : supplies TTL policy for indexes
```

`AuditJsonTextConverter` is state-free during normal operation. Its formatting configuration is static and immutable, and its conversion methods rely on the conversion context passed by Spring Data. `NotificationRetention` is also stateless and cannot be instantiated because its private constructor prevents accidental use as an object.

## Integration With the Data Layer

Within the broader OpenFrame data stack, this module is expected to be used alongside the MongoDB common, synchronous, reactive, and repository modules shown in the module tree. The integration responsibilities are separated as follows:

- The common-data layer defines document vocabulary and shared policies.
- Spring Data MongoDB conversion invokes `AuditJsonTextConverter` when a mapped audit value crosses the persistence boundary.
- Repository or index configuration applies `NotificationRetention.HISTORY_TTL_SECONDS` to notification-history TTL indexes.
- Application services remain responsible for business operations and should not duplicate either the JSON formatting rules or the 30-day retention value.

This separation keeps retention policy and audit serialization consistent across services that share the library artifact.

## Operational Behavior And Limitations

### Audit Values

- The write path requires a non-null map that can be handled by the supplied `MongoConversionContext`.
- The read path expects valid JSON text accepted by `Document.parse`.
- Invalid JSON is not transformed into a fallback value by this converter; parsing errors propagate to the caller and should be handled by the surrounding persistence operation.
- BSON-specific values are normalized into plain JSON forms. Consumers should not expect MongoDB extended JSON wrappers for dates or ObjectIds.
- The converter does not redact, encrypt, truncate, or otherwise sanitize audit fields. Sensitive-data handling must occur before values reach this converter.

### Notification History

- The policy is a fixed 30-day duration in the published library version.
- Retention only takes effect when a MongoDB TTL index is configured to use the constant and the relevant documents contain a usable `createdAt` value.
- TTL cleanup is asynchronous and should not be treated as an exact deletion deadline.
- Changing the constant changes the shared policy for consumers that compile against the updated library; existing database indexes may require an explicit migration or recreation according to the deployment's index-management strategy.

## Maintenance Guidance

When modifying this module:

1. Preserve the converter's bidirectional type contract: map values in memory and JSON text at the persistence boundary.
2. Keep date, decimal, and ObjectId formatting decisions documented because they affect audit consumers and comparisons.
3. Treat `HISTORY_TTL_SECONDS` as a shared schema policy, not as an arbitrary local configuration value.
4. Verify MongoDB index configuration when changing notification retention.
5. Keep the implementation in the upstream `openframe-data-mongo-common` library aligned with the tenant's pinned dependency version.

## Summary

Audit And Retention centralizes two persistence invariants for OpenFrame:

- Audit maps are serialized as readable, relaxed JSON with explicit handling for timestamps, decimals, and ObjectIds.
- Notification history and read states use a canonical 30-day TTL duration expressed in seconds.

Together, these components allow the surrounding MongoDB data and repository layers to share consistent audit representation and retention behavior without embedding policy details in individual services.
