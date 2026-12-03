# Notification Dto

The Notification Dto module defines the notification connection item used by the OpenFrame test service. It models one cursor-based result edge: a notification payload in `node` and its pagination position in `cursor`.

The module contains one core component, `NotificationEdge`, from the OpenFrame OSS Library test-service artifact. The source is maintained in the upstream library and consumed by this repository through the `com.openframe.oss:openframe-test-service-core` dependency.

## Module Scope

Notification Dto is a focused data-transfer module rather than a service or persistence component. Its responsibilities are to:

- Represent one notification item returned in a connection-style response.
- Associate a notification payload with a stable pagination cursor.
- Provide convenient Java object construction and accessors through Lombok.
- Tolerate additional response properties during Jackson deserialization.

It does not create notifications, retrieve them, apply notification business rules, or persist notification data.

## Source Component

| Component | Type | Package | Responsibility |
| --- | --- | --- | --- |
| `NotificationEdge` | Java DTO | `com.openframe.test.data.dto.notification` | Carries a notification node and its pagination cursor. |

The implementation is available in the [OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/notification/NotificationEdge.java).

## Architecture Overview

Notification Dto sits at the boundary between notification-oriented API responses and test-service code. A connection response supplies an edge, Jackson materializes it as `NotificationEdge`, and tests can inspect either the notification payload or the cursor without handling raw response maps.

```mermaid
flowchart LR
    ApiResponse["Notification Connection Response"] -->|"JSON edge"| Jackson["Jackson Deserialization"]
    Jackson --> Edge["NotificationEdge"]
    Edge --> Node["Notification Payload"]
    Edge --> Cursor["Pagination Cursor"]
    Edge --> Tests["OpenFrame Test Service"]
```

## Component Structure

`NotificationEdge` is a small wrapper with two fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `node` | `Notification` | The notification represented by this edge. `Notification` is referenced by the DTO but is not declared in the supplied source file. |
| `cursor` | `String` | The opaque position associated with the edge for connection pagination. |

The class is annotated with `@JsonIgnoreProperties(ignoreUnknown = true)`, so fields added to the response that are not represented by this DTO do not prevent deserialization.

```mermaid
classDiagram
    class NotificationEdge {
        -Notification node
        -String cursor
        +NotificationEdge()
        +NotificationEdge(Notification node, String cursor)
        +Notification getNode()
        +void setNode(Notification node)
        +String getCursor()
        +void setCursor(String cursor)
    }

    class Notification {
        <<referenced payload type>>
    }

    NotificationEdge --> Notification : contains
```

## Data Flow

The expected data flow is connection-oriented and read-focused:

1. A notification query or test fixture produces an edge-shaped response.
2. Jackson maps the response fields to `node` and `cursor`.
3. `NotificationEdge` exposes the mapped values through Lombok-generated accessors.
4. Test code uses the node for notification assertions and the cursor for pagination assertions or subsequent requests.

```mermaid
sequenceDiagram
    participant Service as "Test Service"
    participant Jackson as "Jackson"
    participant Edge as "NotificationEdge"
    participant Test as "Notification Test"
    Service->>Jackson: Deserialize notification edge
    Jackson->>Edge: Set node and cursor
    Edge-->>Test: Provide notification payload
    Edge-->>Test: Provide pagination cursor
```

## Generated Java Behavior

The source uses the following Lombok annotations:

| Annotation | Effect |
| --- | --- |
| `@Data` | Generates accessors, mutators, `toString`, `equals`, and `hashCode`. |
| `@Builder` | Provides a builder for constructing an instance. |
| `@NoArgsConstructor` | Provides a no-argument constructor for serialization and framework use. |
| `@AllArgsConstructor` | Provides a constructor accepting `node` and `cursor`. |
| `@JsonIgnoreProperties(ignoreUnknown = true)` | Ignores JSON properties that are not declared by the DTO. |

The effective construction patterns are therefore equivalent to the following usage examples:

```java
NotificationEdge edge = NotificationEdge.builder()
    .node(notification)
    .cursor(cursor)
    .build();
```

```java
NotificationEdge edge = new NotificationEdge(notification, cursor);
Notification notification = edge.getNode();
String cursor = edge.getCursor();
```

The examples describe the Lombok-generated API; the supplied source declares only the fields and annotations.

## Serialization And Deserialization

The DTO follows Jackson's default property mapping for the declared fields:

- A JSON `node` property maps to `NotificationEdge.node`.
- A JSON `cursor` property maps to `NotificationEdge.cursor`.
- Unknown properties are ignored because of `@JsonIgnoreProperties(ignoreUnknown = true)`.
- A no-argument constructor supports framework-driven object creation.

A representative response shape is:

```json
{
  "node": {
    "id": "notification-id"
  },
  "cursor": "opaque-cursor"
}
```

The exact fields of the nested `Notification` object are outside the supplied component and should be documented with the owning notification model rather than inferred here.

## Pagination Model

The pair of `node` and `cursor` fields follows the common connection-edge pattern:

- `node` identifies the result item.
- `cursor` identifies the item's position in the result sequence.
- The cursor should be treated as opaque by consumers. The DTO does not parse, validate, or generate it.
- Paging behavior, page size, direction, and continuation rules belong to the caller or API contract.

```mermaid
flowchart TD
    Request["Notification Page Request"] --> Response["Connection Response"]
    Response --> EdgeOne["NotificationEdge 1"]
    Response --> EdgeTwo["NotificationEdge 2"]
    EdgeOne --> CursorOne["Cursor 1"]
    EdgeTwo --> CursorTwo["Cursor 2"]
    CursorTwo --> Next["Next Page Request"]
```

## Dependencies And Ownership

The module has two kinds of dependencies:

1. **Runtime and compile-time libraries:** Jackson annotations and Lombok provide serialization metadata and generated Java boilerplate.
2. **Domain reference:** `NotificationEdge` refers to a `Notification` type in the same notification DTO package, but the supplied component list contains only `NotificationEdge`. Its exact declaration and fields are therefore not documented as part of this module.

The component belongs to the upstream OpenFrame OSS Library artifact `com.openframe.oss:openframe-test-service-core`, version `7.0.11` in this repository's dependency graph. It is assembled into the OpenFrame test-service functionality consumed by this repository.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] -->|"consumes version 7.0.11"| Artifact["openframe-test-service-core"]
    Artifact --> Edge["NotificationEdge"]
    Edge --> Jackson["Jackson Annotations"]
    Edge --> Lombok["Lombok Generated API"]
```

## Error And Compatibility Characteristics

`NotificationEdge` is intentionally permissive at the JSON boundary:

- Additional response properties do not cause a mapping failure.
- The class does not enforce non-null values for `node` or `cursor`.
- The class does not validate cursor format or notification content.
- Any required-field checks must be performed by the API contract, test assertions, or a higher-level validation component.

This design supports compatibility when the notification response gains fields, while keeping the DTO stable and narrowly scoped.

## Testing Considerations

Consumers testing notification connections should verify the behavior around this DTO rather than its generated boilerplate alone. Useful assertions include:

- A response edge maps its notification payload to `node`.
- The response cursor maps unchanged to `cursor`.
- Additional JSON properties are ignored during deserialization.
- A cursor can be passed unchanged into the next-page request flow.
- A missing or null field is handled according to the surrounding API contract, because this DTO does not declare validation constraints.

The supplied module tree identifies notification-related feature tests in the OpenFrame test-service area, but no test class was included in the core components for this module. Test behavior should therefore be confirmed against the owning test-service implementation rather than inferred from this DTO alone.

## Maintenance Notes

When changing `NotificationEdge`:

- Preserve the JSON property names `node` and `cursor` unless the external response contract changes with it.
- Consider compatibility with Jackson's no-argument construction path.
- Review pagination consumers before changing cursor type or semantics.
- Keep unknown-property tolerance unless strict schema enforcement is an intentional contract change.
- Update the upstream library source and its pinned dependency version together when the DTO is changed there.

## Summary

Notification Dto provides the minimal connection-edge representation needed to carry a notification payload and its pagination cursor through the OpenFrame test service. `NotificationEdge` is a Lombok-backed, Jackson-compatible Java DTO with deliberately limited responsibilities: shape the response, preserve pagination metadata, and remain tolerant of additional response fields.
