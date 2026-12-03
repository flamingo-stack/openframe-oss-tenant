# Models Device Tag

The Models Device Tag module defines the normalized representation of a device tag and the parser used to convert command-line tag arguments into that representation. It is implemented in the OpenFrame client Rust library and runs as part of the client distributed by OpenFrame OSS Tenant.

The module is intentionally small: it performs syntactic parsing and grouping, while higher-level client services decide how the resulting tags are persisted, transmitted, or applied to a device.

## Module Scope

Models Device Tag contains two public elements:

- `DeviceTag`, a serializable value object with a tag key and one or more values.
- `parse_from_cli`, a parser that accepts raw `key=value` arguments and returns grouped `DeviceTag` values.

The implementation is supplied by the OpenFrame OSS Library source file [`device_tag.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/device_tag.rs). In this repository, the module is consumed through the OpenFrame client artifact rather than reimplemented locally.

## Role In The Client

Device tags are a boundary model between command-line input and the rest of the client. Raw arguments arrive as independent strings, while the normalized model groups values that share a key.

```mermaid
flowchart LR
    CliArgs["Raw CLI tag arguments"] --> Parser["parse_from_cli"]
    Parser --> Tags["Vec<DeviceTag>"]
    Tags --> Config["Client configuration or registration flow"]
    Config --> Services["Higher-level client services"]
```

The module does not perform network calls, read configuration files, contact NATS, or enforce an application-specific tag vocabulary. Those responsibilities belong to the client configuration, registration, and service layers that consume the model.

## Data Model

### Device Tag

`DeviceTag` is a public Rust struct with two fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `key` | `String` | The trimmed tag name. |
| `values` | `Vec<String>` | The non-empty, trimmed values associated with the key. |

The struct derives `Debug`, `Clone`, `Serialize`, `Deserialize`, and `PartialEq`. These derives provide the following behavior:

- **Debugging:** instances can be formatted for diagnostics.
- **Cloning:** a tag can be copied as an owned value.
- **Serialization:** tags can be represented in the wire or persisted formats selected by the surrounding client code.
- **Deserialization:** compatible serialized tag data can be reconstructed.
- **Equality:** tests and callers can compare complete tag values.

The model has no custom constructor, no custom serializer, and no domain-level validation beyond the filtering performed by `parse_from_cli`.

## Parsing Behavior

`DeviceTag::parse_from_cli` accepts `Vec<String>` and returns `Vec<DeviceTag>`. Each input string is processed independently:

1. The parser searches for the first `=` using `split_once`.
2. Inputs without `=` are ignored.
3. The portion before the first `=` becomes the key and the remainder becomes the value.
4. Both portions are trimmed.
5. An entry is ignored when its key or value is empty after trimming.
6. Valid entries are grouped by key.
7. Repeated keys append additional values to the same `DeviceTag`.

```mermaid
flowchart TD
    Start["Read next raw tag"] --> Split{"Contains first equals sign?"}
    Split -->|"No"| Skip["Ignore input"]
    Split -->|"Yes"| Trim["Split and trim key and value"]
    Trim --> Valid{"Key and value are non-empty?"}
    Valid -->|"No"| Skip
    Valid -->|"Yes"| Group["Append value under key"]
    Skip --> More{"More inputs?"}
    Group --> More
    More -->|"Yes"| Start
    More -->|"No"| Result["Return grouped DeviceTag values"]
```

### Accepted And Rejected Inputs

The parser accepts whitespace around either side of the first separator and preserves additional equals signs as part of the value.

| Raw input | Result |
| --- | --- |
| `department=finance` | Key `department`, value `finance`. |
| ` department = finance ` | Key `department`, value `finance`. |
| `label=west=primary` | Key `label`, value `west=primary`. |
| `department=finance` followed by `department=remote` | One key `department` with values `finance` and `remote`. |
| `department=` | Ignored because the value is empty. |
| `=finance` | Ignored because the key is empty. |
| `department` | Ignored because there is no separator. |
| `   ` | Ignored because there is no valid key-value pair. |

The parser does not reject unknown key names, duplicate values, or values containing additional equals signs. It also does not report malformed inputs to the caller; invalid entries are silently skipped.

## Grouping And Ordering

Internally, parsing uses a `HashMap<String, Vec<String>>`. This has two important consequences:

- Values for a repeated key are appended in the order the valid inputs are processed.
- The order of the resulting `DeviceTag` entries is not guaranteed, because the final vector is produced by iterating over a hash map.

Consumers should therefore treat the tag collection as key-oriented data and should not rely on the order of distinct keys in the returned vector. If deterministic output is required for display, snapshots, or a protocol with ordering requirements, the consumer should sort the returned entries explicitly.

```mermaid
flowchart LR
    First["department=finance"] --> Map["Keyed accumulation"]
    Second["department=remote"] --> Map
    Third["region=west"] --> Map
    Map --> Department["DeviceTag: department, values finance and remote"]
    Map --> Region["DeviceTag: region, values west"]
```

## Component Interaction

The two public components have a direct relationship:

```mermaid
classDiagram
    class DeviceTag {
        +String key
        +Vec~String~ values
        +parse_from_cli(Vec~String~ raw_tags) Vec~DeviceTag
    }
    DeviceTag ..> DeviceTag : creates grouped values
```

`parse_from_cli` is an associated function rather than an instance method. Callers do not need to construct a placeholder `DeviceTag`; they provide the raw argument vector and receive owned normalized models.

## End-To-End Processing Flow

The module's expected position in a client startup or registration path is shown below. The downstream steps are architectural context; Models Device Tag itself ends after producing the normalized vector.

```mermaid
sequenceDiagram
    participant Cli as CLI boundary
    participant Parser as Models Device Tag
    participant Config as Client configuration
    participant Reg as Registration or service layer
    Cli->>Parser: Provide raw key=value arguments
    Parser->>Parser: Split, trim, validate, and group
    Parser-->>Cli: Return Vec<DeviceTag>
    Cli->>Config: Store or pass normalized tags
    Config->>Reg: Supply tags to the selected client flow
```

## Complexity And Ownership

For `n` raw arguments, parsing performs one pass over the input and uses hash-map accumulation. Subject to string allocation and hashing costs, the operation is expected to be approximately `O(n)` in the number of arguments. The returned models own their keys and values, so they remain valid after the input vector is dropped.

The parser owns the normalization policy described above. Callers own the policy for:

- deciding whether tags are required;
- validating business-specific key names;
- handling duplicate values;
- ordering tags for deterministic output;
- persisting tags in client configuration; and
- publishing or transmitting tags to a server.

## Integration Considerations

When integrating Models Device Tag with another client component, keep these behaviors in mind:

- Pass each command-line tag as a separate string in `key=value` form.
- Do not expect malformed entries to produce an error; they are discarded.
- Use the first equals sign as the delimiter when documenting accepted values.
- Treat values as trimmed strings, not as typed numbers, booleans, or lists.
- Do not depend on the order of distinct keys in the returned vector.
- Apply domain validation after parsing if the application requires an allowlist or stricter syntax.
- Serialize the resulting `DeviceTag` values using the surrounding client contract rather than assuming a custom wire format in this module.

## Testing And Verification

The source file declares a dedicated test module at `device_tag_tests.rs`. Tests for this module should verify at least:

- valid `key=value` parsing;
- trimming of keys and values;
- grouping of repeated keys;
- preservation of additional equals signs in values;
- skipping of missing separators;
- skipping of empty keys and values; and
- equality and serialization behavior of `DeviceTag`.

Because the output order of distinct keys is hash-map-dependent, tests should compare grouped content without assuming a stable order unless the test sorts the result first.

## Dependency And Ownership Boundary

Models Device Tag is part of the OpenFrame client code supplied by the OpenFrame OSS Library. OpenFrame OSS Tenant runs that client as part of its broader service deployment and publishes the client-related Maven and Cargo artifacts listed by the repository build. The module itself has no direct dependency on the tenant's Java services or data stores; its direct implementation dependencies are Rust serialization support and the standard library's hash-map collection.

This boundary keeps tag parsing reusable across client entry points while leaving tenant-specific handling to the layers that consume the normalized model.
