# Ai Dto

## Purpose

The Ai Dto module is a compact set of Java data-transfer objects used by the OpenFrame test service to describe AI conversation data, contextual references, assistant ownership, and paginated dialog results. It belongs to the `com.openframe.oss:openframe-test-service-core` artifact supplied by OpenFrame OSS Library and is exercised by this repository through the `openframe-test` service.

The module is intentionally contract-oriented. Its classes use Lombok to provide construction and value-access boilerplate, while Jackson annotations make responses tolerant of schema evolution and keep optional fields out of serialized payloads where appropriate.

## Module Location and Ownership

The implementation is maintained in OpenFrame OSS Library rather than in this repository:

- Artifact: `com.openframe.oss:openframe-test-service-core`
- Package: `com.openframe.test.data.dto.ai`
- Consuming service: `openframe-test`
- Source revision represented by the supplied components: `7a569d782b661df3a80986fb78063b66ec1c244b`

The source files are linked below at their verified upstream locations:

- [AskOption](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ai/AskOption.java)
- [ContextItemReference](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ai/ContextItemReference.java)
- [ContextItemType](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ai/ContextItemType.java)
- [DialogEdge](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ai/DialogEdge.java)
- [MessageOwner](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/ai/MessageOwner.java)

## Architecture Overview

The module separates AI dialog transport concerns into four roles:

1. **Prompt disambiguation** — `AskOption` represents alternatives offered when an AI interaction requires a choice.
2. **Context addressing** — `ContextItemReference` and `ContextItemType` identify domain objects that enrich a prompt.
3. **Dialog pagination** — `DialogEdge` wraps one dialog result with its cursor for cursor-based traversal.
4. **Assistant attribution** — `MessageOwner` records the assistant type and, when available, the resolved model and provider metadata.

```mermaid
flowchart LR
    ContextType["ContextItemType enum"] --> ContextRef["ContextItemReference"]
    ContextRef --> Prompt["AI prompt context"]
    Ask["AskOption"] --> Prompt
    Prompt --> Dialog["DialogResponse"]
    Owner["MessageOwner"] --> Dialog
    Dialog --> Edge["DialogEdge"]
    Edge --> Page["Cursor paginated dialog result"]
```

`DialogResponse` and `MessageDataType` are referenced by the supplied source comments and fields but are not part of the Ai Dto component set documented here. They are therefore treated as external contract types rather than described as local implementations.

## Core Components

### AskOption

`AskOption` models one choice offered alongside an AI message whose data type is an ASK. It contains:

- `label` — the short, user-facing name of the alternative.
- `description` — additional information that explains the alternative.

The class provides generated getters, setters, equality, hash code, and string representation through Lombok `@Data`. `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor` support fixture creation and deserialization-friendly construction. `@JsonIgnoreProperties(ignoreUnknown = true)` allows the test service to read payloads that contain fields introduced by a newer producer.

The class is useful in failure analysis: an automated test can inspect the alternatives presented by the AI router and determine whether an ambiguous prompt caused the interaction to stop.

### ContextItemReference

`ContextItemReference` identifies one domain object supplied as additional AI context. It contains:

- `type` — a `ContextItemType` value describing the referenced domain category.
- `id` — the identifier of the referenced object.

The class uses `@JsonInclude(JsonInclude.Include.NON_NULL)`, so absent values are omitted from serialized JSON. This keeps optional context compact and avoids presenting explicit `null` properties to an API or test assertion.

A context reference enriches prompt text; it does not determine the execution target machine. The execution target is resolved from the dialog's ticket according to the source contract documentation.

### ContextItemType

`ContextItemType` is the closed vocabulary for context references. Its values are:

| Value | Meaning |
| --- | --- |
| `DEVICE` | A managed device or machine. |
| `SCRIPT` | A script definition or script-related object. |
| `TICKET` | A support ticket. |
| `ORGANIZATION` | An organization or tenant-level object. |
| `USER` | A user identity. |
| `KB_ARTICLE` | A knowledge-base article. |
| `POLICY` | A policy object. |
| `QUERY` | A query or query-derived context item. |
| `SCHEDULED_SCRIPT` | A scheduled script definition or execution context. |

Using an enum prevents arbitrary type strings from entering the test contract and gives callers a stable vocabulary for constructing and asserting context payloads.

### DialogEdge

`DialogEdge` represents one element in a cursor-based dialog connection. It contains:

- `cursor` — the pagination cursor associated with the element.
- `node` — the `DialogResponse` represented by the edge.

The shape is compatible with connection-style APIs in which a response is returned as a list of edges rather than as an unwrapped list of nodes. Like `AskOption`, it ignores unknown JSON properties so additional connection metadata can be introduced without breaking existing test deserialization.

### MessageOwner

`MessageOwner` records who or what produced an AI message. It contains:

- `type` — a `MessageOwnerType` value identifying the owner category.
- `model` — the model identifier resolved for the reply, such as `gpt-5.5`, when the owner is an assistant.
- `modelName` — a display name for the resolved model.
- `providerName` — the provider associated with the model.

The model, display-name, and provider fields are assistant-specific according to the source comment. They are populated from assistant settings when the message is saved, so consumers should not assume that every owner type has meaningful values for all three fields.

## Data Flow

The typical relationship among these DTOs is:

```mermaid
sequenceDiagram
    participant Test as "AI test"
    participant Service as "OpenFrame test service"
    participant API as "Dialog API"

    Test->>Service: Build context references and ask expectations
    Service->>API: Request or read dialog data
    API-->>Service: Dialog response with owner and context
    Service-->>Test: DialogEdge with cursor and node
    Test->>Test: Inspect AskOption values and MessageOwner metadata
```

The DTOs do not perform network calls, persistence, pagination, prompt assembly, or AI routing. They provide the typed boundary used by those higher-level test-service components.

## Serialization and Compatibility

The module uses two Jackson compatibility strategies:

- `@JsonIgnoreProperties(ignoreUnknown = true)` on `AskOption`, `DialogEdge`, and `MessageOwner` makes consumers forward-compatible with additional response fields.
- `@JsonInclude(JsonInclude.Include.NON_NULL)` on `ContextItemReference` suppresses null properties when the object is serialized.

The source does not define explicit property-name annotations. JSON property names therefore follow the Java field names under the default Jackson configuration, including `modelName` and `providerName`.

## Construction Patterns

The DTO classes are designed for both deserialization and test fixture construction. A representative fixture can be assembled with Lombok builders:

```java
ContextItemReference context = ContextItemReference.builder()
    .type(ContextItemType.TICKET)
    .id("ticket-id")
    .build();

AskOption option = AskOption.builder()
    .label("Restart the service")
    .description("Restart after validating the current process state")
    .build();
```

The example illustrates the contract shape only. The supplied components do not prescribe identifier formats, required fields, validation rules, or a particular API endpoint.

## Contract Boundaries and Invariants

- A `ContextItemReference` identifies context; it does not select the machine on which an operation runs.
- `ContextItemType` values are the only supported categories for context references in this module.
- `DialogEdge.node` is a `DialogResponse`, so dialog content remains encapsulated in the broader dialog contract.
- `AskOption` is specifically meaningful for an ASK-style message and should not be interpreted as a general-purpose menu model.
- `MessageOwner.model`, `MessageOwner.modelName`, and `MessageOwner.providerName` are assistant-oriented metadata and may be absent or irrelevant for other owner types.
- Unknown JSON fields are tolerated only on the classes carrying `@JsonIgnoreProperties`; callers should not infer the same behavior for every related contract type.

## Testing and Maintenance Guidance

When changing this module or its consuming tests:

1. Preserve enum names unless the corresponding producer and all assertions are updated together.
2. Treat serialized field names as compatibility-sensitive because no explicit alternate names are declared.
3. Add fields in a backward-compatible way where possible; the ignore-unknown annotations allow older consumers to read newer payloads.
4. Keep context semantics separate from execution-target semantics.
5. Verify cursor behavior at the `DialogEdge` boundary rather than assuming that the node list is returned directly.
6. When adding assistant metadata, document whether it is populated for all owner types or only assistant messages.

## Summary

Ai Dto provides the typed Java contracts needed to test AI-driven dialog behavior. `AskOption` captures disambiguation choices, `ContextItemReference` and `ContextItemType` describe prompt context, `DialogEdge` models cursor-based dialog results, and `MessageOwner` preserves assistant attribution. Together they form a small serialization layer that keeps AI test assertions explicit while remaining tolerant of additive response changes.
