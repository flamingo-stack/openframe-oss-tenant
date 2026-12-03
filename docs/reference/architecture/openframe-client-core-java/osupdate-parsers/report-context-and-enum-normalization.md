# Report Context And Enum Normalization

## Overview

The Report Context And Enum Normalization module is a focused part of the OpenFrame Client operating-system update parser. It provides two complementary responsibilities:

- `ReportingDevice` carries the tenant, organization, machine, platform, and receipt-time context associated with an operating-system report.
- `ReportedEnumParser` converts agent-reported text into Java enum constants while tolerating blank values and enum values introduced by newer agents.

The implementation belongs to the `openframe-client-core` artifact in the OpenFrame OSS Library and runs as part of this repository's OpenFrame Client service. The consumed library version recorded for this repository is `7.0.11`; the documented source snapshot for these components is commit `7a569d782b661df3a80986fb78063b66ec1c244b`.

The module sits beside the pending/update and state/history parsing concerns under the OS update parser area. Those neighboring parsers can use this module's normalized values and report context without duplicating input cleanup or identity metadata handling.

## Responsibilities

### Preserve Report Identity

`ReportingDevice` is an immutable Lombok value object with a builder. It groups the metadata needed to attribute a report to a tenant, organization, and machine:

| Field | Type | Purpose |
| --- | --- | --- |
| `tenantId` | `String` | Identifies the tenant that owns the report. |
| `machineId` | `String` | Identifies the reporting machine. |
| `organizationId` | `String` | Identifies the organization associated with the machine. |
| `platform` | `OsPlatform` | Captures the normalized operating-system platform. |
| `receivedAt` | `Instant` | Records when the report was received. |

The class is annotated with `@Value`, making its fields final and providing value-style accessors and equality semantics. `@Builder` supplies a readable construction path for parser or service code assembling context from an incoming report.

### Normalize Agent-Reported Enums

`ReportedEnumParser` is a Spring `@Component` that provides a generic method:

```java
public <E extends Enum<E>> E parse(Class<E> enumType, String reportedValue)
```

The method accepts an enum type and an agent-provided string. It returns the matching enum constant when the value is recognized and returns `null` when the value is absent or not yet understood by the backend.

This behavior is intentionally forward-compatible. Agents may publish new enum values before the backend is upgraded. An unknown value is therefore treated as an unsupported report value, not as a failed OS report.

## Architecture Overview

The module is small, but it establishes a boundary between external report payloads and internal parser models. Incoming text is normalized at the boundary, while report identity and timing are carried as a separate immutable context object.

```mermaid
flowchart LR
    AgentReport["Agent OS Update Report"] --> Parser["OS Update Parser"]
    Parser --> EnumParser["ReportedEnumParser"]
    EnumParser --> EnumValue["Known Java Enum"]
    EnumParser --> UnknownValue["Null for Blank or Unknown"]
    Parser --> ContextBuilder["ReportingDevice Builder"]
    ContextBuilder --> Context["ReportingDevice"]
    EnumValue --> Downstream["OS Update Processing"]
    Context --> Downstream
    UnknownValue --> Metrics["DeviceOsReportMetrics"]
```

### Component Relationships

| Component | Role | Source |
| --- | --- | --- |
| `ReportingDevice` | Immutable report attribution and timing context. | [ReportingDevice.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportingDevice.java) |
| `ReportedEnumParser` | Generic normalization and tolerant enum conversion. | [ReportedEnumParser.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportedEnumParser.java) |
| `OsPlatform` | Platform enum stored in report context. | Imported by `ReportingDevice`; its definition is outside the supplied component set. |
| `DeviceOsReportMetrics` | Records unknown enum values for observability. | Injected into `ReportedEnumParser`; its definition is outside the supplied component set. |
| OS update parsers | Consume the context and normalized values while parsing pending updates, current state, or update history. | Neighboring modules in the supplied module tree. |

## Report Context Model

The `ReportingDevice` object is deliberately limited to attribution and receipt metadata. It does not contain the complete report payload or parser state. This separation lets downstream processing pass the same context through several parsing stages without mutating it.

```mermaid
classDiagram
    class ReportingDevice {
        +String tenantId
        +String machineId
        +String organizationId
        +OsPlatform platform
        +Instant receivedAt
    }

    class OsPlatform {
        <<enumeration>>
    }

    ReportingDevice --> OsPlatform : identifies platform
```

### Construction Flow

The builder pattern supports assembling context from the envelope or transport metadata before report-specific parsing begins.

```mermaid
flowchart TD
    Input["Incoming report and transport metadata"] --> Tenant["Read tenant identity"]
    Tenant --> Machine["Read machine identity"]
    Machine --> Organization["Read organization identity"]
    Organization --> Platform["Resolve platform"]
    Platform --> Received["Capture received time"]
    Received --> Build["Build ReportingDevice"]
    Build --> ParserStages["Pass immutable context to parser stages"]
```

The supplied implementation does not validate required fields or assign defaults. Validation, field sourcing, and lifecycle ownership remain responsibilities of the code that creates the builder.

## Enum Normalization Pipeline

`ReportedEnumParser.parse` performs the following steps in order:

1. Check whether `reportedValue` is blank using Apache Commons Lang `StringUtils.isBlank`.
2. Return `null` for a blank or null value.
3. Trim leading and trailing whitespace.
4. Convert the value to uppercase with `Locale.ROOT`.
5. Replace spaces with underscores.
6. Replace hyphens with underscores.
7. Resolve the normalized name with `Enum.valueOf`.
8. For an unknown constant, write a debug log, record an unknown-value metric, and return `null`.

```mermaid
flowchart TD
    Start["Reported string"] --> Blank{"Blank?"}
    Blank -->|"Yes"| Missing["Return null"]
    Blank -->|"No"| Trim["Trim whitespace"]
    Trim --> Upper["Uppercase with Locale.ROOT"]
    Upper --> Separators["Convert spaces and hyphens to underscores"]
    Separators --> Lookup["Enum.valueOf"]
    Lookup --> Known{"Known constant?"}
    Known -->|"Yes"| ReturnEnum["Return enum constant"]
    Known -->|"No"| Debug["Debug log unknown value"]
    Debug --> Record["Record unknown-value metric"]
    Record --> Unknown["Return null"]
```

### Normalization Examples

The implementation applies only the transformations shown below. It does not remove punctuation other than spaces and hyphens, perform aliases, or provide fuzzy matching.

| Agent value | Lookup name |
| --- | --- |
| `available` | `AVAILABLE` |
| ` In Progress ` | `IN_PROGRESS` |
| `in-progress` | `IN_PROGRESS` |
| blank or null | No lookup; returns `null` |
| an unrecognized value | Lookup fails; records a metric and returns `null` |

Because conversion uses `Locale.ROOT`, normalization is independent of the host machine's default locale. This avoids locale-sensitive casing differences in service deployments.

## Unknown Values and Observability

Unknown values are expected compatibility events rather than parser failures. The parser handles `IllegalArgumentException` from `Enum.valueOf`, logs the enum type and original reported value at debug level, and invokes `DeviceOsReportMetrics.recordUnknownValue(enumType)`.

This design provides two operational signals:

- The return value prevents an unrecognized agent value from stopping report processing.
- The metric makes backend support gaps visible so new agent values can be reviewed and added to the corresponding enum when appropriate.

The implementation does not expose the normalized intermediate string, preserve the unknown value in the returned object, or throw an exception to the caller.

## Data And Control Flow

The following sequence describes a typical parser interaction without assuming a specific OS update payload schema.

```mermaid
sequenceDiagram
    participant Report as Agent Report
    participant Parser as OS Update Parser
    participant Enum as ReportedEnumParser
    participant Metrics as DeviceOsReportMetrics
    participant Context as ReportingDevice
    Report->>Parser: Provide report fields and identity metadata
    Parser->>Context: Build immutable report context
    Parser->>Enum: Parse enum type and reported text
    alt value is recognized
        Enum-->>Parser: Return enum constant
        Parser->>Context: Associate parsed result with context
    else value is blank or unknown
        Enum->>Metrics: Record unknown enum type when applicable
        Enum-->>Parser: Return null
        Parser->>Context: Continue with absent normalized value
    end
    Parser-->>Report: Continue OS update report processing
```

A blank value does not produce an unknown-value metric because there is no reported value to diagnose. An unknown nonblank value does produce the metric and a debug log.

## Integration With the OS Update Parser Area

The module is a sibling of the pending-and-update parsing and state-and-history parsing modules under the OS update parser hierarchy. Its role is foundational rather than orchestration-oriented:

- Pending/update parsing can use the same report context while interpreting pending update records.
- State/history parsing can use normalized enum values when interpreting device state and historical transitions.
- Higher-level RMM services can receive parser results that retain tenant, organization, machine, platform, and receipt-time attribution.

The supplied components do not include direct callers, tests, or the definitions of `OsPlatform` and `DeviceOsReportMetrics`. Consequently, this documentation describes the explicit contracts visible in the provided source rather than asserting a specific downstream call graph.

## Error-Handling Contract

| Input condition | Behavior | Failure signal |
| --- | --- | --- |
| `null` or whitespace-only text | Return `null`. | None. |
| Recognized text after normalization | Return the matching enum constant. | None. |
| Nonblank unknown text | Log at debug level, record an unknown-value metric, return `null`. | Metric and debug log. |
| Invalid `enumType` or other caller misuse | Not handled by the shown implementation. | Caller/runtime behavior. |

The caller must therefore distinguish between an absent normalized value and a valid enum constant. A `null` result can represent either an omitted agent field or a value newer than the backend.

## Extension And Maintenance Guidance

When adding support for a newly reported enum value:

1. Confirm the agent's wire spelling and whether it maps directly to a Java enum name after trimming, uppercasing, and separator replacement.
2. Add or update the target enum in the owning model module rather than adding special-case aliases to this parser unless an alias is explicitly required.
3. Review the unknown-value metric to determine whether the new value has appeared in production reports.
4. Preserve the tolerant `null` behavior so an agent/backend version skew does not interrupt unrelated report processing.
5. Keep `ReportingDevice` focused on stable attribution metadata; do not use it as a container for mutable parser state.

## Testing Considerations

Tests for this module should cover the observable contract:

- A known lowercase value resolves to the expected enum.
- Leading and trailing whitespace is ignored.
- Spaces and hyphens normalize to underscores.
- Casing is stable regardless of the default JVM locale.
- Null and whitespace-only values return `null` without recording an unknown-value metric.
- Unknown nonblank values return `null`, log at debug level, and record the enum type through `DeviceOsReportMetrics`.
- `ReportingDevice` retains all builder-supplied fields and behaves as an immutable value object.

The supplied code-component metadata reports no visible tests for either definition. Because the code graph has partial coverage, that absence should not be interpreted as proof that no tests exist elsewhere.

## Source And Version Boundary

These components are supplied by the OpenFrame OSS Library rather than defined in this tenant repository. The repository ecosystem records `com.openframe.oss:openframe-client-core` as an upstream library dependency at version `7.0.11`. The source links above point to the exact library commit represented by the provided component code.
