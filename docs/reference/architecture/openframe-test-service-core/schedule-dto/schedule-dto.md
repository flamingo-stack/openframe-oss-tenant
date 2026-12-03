# Schedule Dto

## Purpose

The Schedule Dto module defines the serialized data-transfer objects used by the OpenFrame test service to represent script-scheduling data. It is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-test-service-core` and is consumed by this repository through the OpenFrame test service.

The module contains two complementary models:

- `ScheduleDeviceCriteria` describes the device-selection rule attached to a criteria-based schedule.
- `ScriptScheduleEdge` represents one schedule item in a cursor-based connection, pairing a schedule node with its pagination cursor.

Together, these objects provide a stable JSON boundary for schedule-related API responses and test workflows without embedding scheduling behavior or persistence logic in the DTO layer.

## Module Location and Ownership

| Item | Value |
| --- | --- |
| Package | `com.openframe.test.data.dto.schedule` |
| Upstream artifact | `com.openframe.oss:openframe-test-service-core` |
| Consuming service | `openframe/services/openframe-test` |
| Source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) |
| Source revision | `7a569d782b661df3a80986fb78063b66ec1c244b` |

The implementation is maintained in the OpenFrame OSS Library rather than in the tenant repository. Changes to field names, nullability expectations, or JSON compatibility should therefore be coordinated with the upstream artifact and the tests that consume it.

## Architecture Overview

The module is intentionally small and model-focused. Schedule selection data is nested inside a schedule representation, while schedule collections use an edge wrapper for cursor-based traversal.

```mermaid
flowchart TD
    ScheduleData["Schedule Data"] --> Selection["ScheduleDeviceCriteria"]
    ScheduleData --> Edge["ScriptScheduleEdge"]
    Selection --> CriteriaLists["Organization, device type, and OS lists"]
    Edge --> Node["ScriptSchedule node"]
    Edge --> Cursor["Pagination cursor"]
    Edge --> Json["JSON test-service boundary"]
    Selection --> Json
```

No service, repository, scheduler, or validation component is defined in this module. Those responsibilities belong to the surrounding test-service and scheduling flows. The DTOs only describe the data exchanged across those boundaries.

## Data Flow

A typical schedule response or test fixture can carry a schedule node through `ScriptScheduleEdge`. When the schedule uses criteria-based device targeting, the schedule data can additionally contain a `ScheduleDeviceCriteria` value. Jackson serializes and deserializes both objects at the service boundary.

```mermaid
sequenceDiagram
    participant TestService as "OpenFrame Test Service"
    participant EdgeDto as "ScriptScheduleEdge"
    participant CriteriaDto as "ScheduleDeviceCriteria"
    participant JsonMapper as "Jackson Mapper"

    TestService->>EdgeDto: Build schedule edge
    TestService->>CriteriaDto: Attach selection criteria when needed
    EdgeDto->>JsonMapper: Serialize node and cursor
    CriteriaDto->>JsonMapper: Serialize criteria lists
    JsonMapper-->>TestService: JSON schedule payload
```

## Components

### Schedule Device Criteria

Source: [ScheduleDeviceCriteria.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/schedule/ScheduleDeviceCriteria.java)

`ScheduleDeviceCriteria` stores the rule used to select devices for a `CRITERIA` schedule. It has three optional whitelist dimensions:

| Field | Type | Meaning |
| --- | --- | --- |
| `organizationIds` | `List<String>` | Restricts selection to listed organizations. |
| `deviceTypes` | `List<String>` | Restricts selection to listed device types. |
| `osTypes` | `List<String>` | Restricts selection to listed operating-system types. |

The class-level contract defines empty or null lists as having no constraint for that dimension. The value is expected to be null for `SPECIFIC` schedules, where devices are selected explicitly rather than by criteria.

The class uses Lombok annotations for generated boilerplate:

- `@Data` supplies accessors, equality, hash-code, and string representation.
- `@Builder` supports readable fixture and response construction.
- `@NoArgsConstructor` and `@AllArgsConstructor` support mapping and direct construction.
- `@JsonIgnoreProperties(ignoreUnknown = true)` allows deserialization to tolerate additional JSON fields.

The DTO does not enforce whether a list is empty, null, or populated. Schedule-type rules and selection semantics are interpreted by the consuming scheduling or test logic.

### Script Schedule Edge

Source: [ScriptScheduleEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/schedule/ScriptScheduleEdge.java)

`ScriptScheduleEdge` models one item in a cursor-based schedule collection:

| Field | Type | Meaning |
| --- | --- | --- |
| `node` | `ScriptSchedule` | The schedule represented by this edge. |
| `cursor` | `String` | The position token used to continue pagination. |

The `ScriptSchedule` type is defined in the upstream script DTO area, so this class composes schedule-edge transport data without duplicating the schedule model. As with `ScheduleDeviceCriteria`, Lombok supplies constructors, accessors, builder support, equality, and string representation. Jackson is configured to ignore unknown properties during deserialization.

## Serialization Contract

Both DTOs are ordinary Jackson-compatible Java beans. Their public fields are represented through standard property accessors generated by Lombok, and unknown incoming properties are ignored. This makes the models suitable for evolving test-service payloads where producers may add fields before all consumers are upgraded.

The effective JSON shape is conceptually equivalent to the following example. The example is illustrative rather than a required fixture, because the actual `ScriptSchedule` fields are defined outside this module.

```json
{
  "node": {
    "id": "schedule-123"
  },
  "cursor": "cursor-456"
}
```

A criteria value can be represented as follows:

```json
{
  "organizationIds": ["org-1", "org-2"],
  "deviceTypes": ["WORKSTATION"],
  "osTypes": ["WINDOWS"]
}
```

An omitted or null list means that the corresponding selection dimension imposes no constraint, according to the `ScheduleDeviceCriteria` contract. Consumers should preserve that distinction when it has semantic value for schedule construction or assertions.

## Relationships and Boundaries

```mermaid
flowchart LR
    ScheduleEdge["ScriptScheduleEdge"] --> ScheduleNode["ScriptSchedule"]
    ScheduleEdge --> Pagination["Cursor pagination"]
    ScheduleNode --> Criteria["ScheduleDeviceCriteria when schedule type is CRITERIA"]
    Criteria --> Organizations["Organization whitelist"]
    Criteria --> Devices["Device type whitelist"]
    Criteria --> OperatingSystems["OS type whitelist"]
```

The relationships are structural rather than behavioral:

1. `ScriptScheduleEdge` carries a schedule node and its cursor.
2. The schedule node may carry criteria data for criteria-based targeting.
3. `ScheduleDeviceCriteria` stores whitelist values but does not resolve organizations or devices.
4. Pagination is represented by the cursor string but is executed by the surrounding API or test-service logic.

## Usage Guidance

- Use `ScheduleDeviceCriteria` only for criteria-based schedule selection; use the surrounding schedule model for explicit device assignments.
- Treat null and empty criteria lists according to the documented no-constraint behavior rather than assuming they mean an empty device set.
- Preserve `ScriptScheduleEdge.cursor` when traversing schedule collections so subsequent pages can be requested correctly.
- Prefer the builder or mapper-compatible constructors when creating fixtures, depending on whether the object is produced in code or deserialized from JSON.
- Do not add scheduling decisions, device lookups, pagination loops, or persistence operations to these DTOs.

## Compatibility Considerations

The DTOs use `String` values for identifiers and category names, leaving validation and normalization to their consumers. This keeps the transport layer flexible but means callers must validate values when a workflow requires a known organization, device type, operating-system type, or schedule type.

Because unknown JSON properties are ignored, adding producer-side fields is generally backward-compatible for these classes. Renaming existing properties, changing null semantics, or changing the meaning of cursor values is not automatically safe and should be treated as a contract change.

## Summary

Schedule Dto is a transport-only module with two responsibilities: expressing criteria-based device targeting and wrapping script schedules in cursor-aware edges. Its implementation comes from the OpenFrame OSS Library, while the OpenFrame test service supplies the runtime boundary where these models are serialized, deserialized, and asserted. The module deliberately leaves scheduling execution, device resolution, pagination control, and validation to surrounding components.
