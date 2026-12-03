# Models Device Tag

The Models Device Tag module defines the normalized representation of device tags used by the OpenFrame client and provides the command-line parsing logic that converts raw `key=value` arguments into grouped tag records. It is implemented in the OpenFrame OSS Library and consumed at runtime by this repository's OpenFrame client.

## Purpose and Scope

The Models Device Tag module has two responsibilities:

- Represent one tag key and all values associated with that key.
- Parse raw command-line tag arguments while rejecting malformed entries and grouping repeated keys.

The module is deliberately small and has no network, filesystem, persistence, or platform-specific behavior. It acts as a boundary model between command-line input and downstream client configuration or registration workflows.

## Ownership and Source

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. The source file is:

[Device Tag source in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/device_tag.rs)

The module is located at `openframe-oss-lib.clients.openframe-client.src.models.device_tag` and contains the following public components:

| Component | Kind | Responsibility |
| --- | --- | --- |
| `DeviceTag` | Struct | Stores one tag key and its associated values. |
| `DeviceTag::parse_from_cli` | Associated function | Converts raw command-line strings into grouped `DeviceTag` values. |

## Data Model

`DeviceTag` is a serializable, clonable, comparable Rust struct with two public fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `key` | `String` | The trimmed tag name. |
| `values` | `Vec<String>` | The trimmed, non-empty values associated with the key. |

The type derives `Debug`, `Clone`, `Serialize`, `Deserialize`, and `PartialEq`. This supports diagnostic output, duplication, wire or configuration serialization, deserialization, and value-based testing.

Conceptually, the model represents a mapping from one tag key to one or more values:

```text
DeviceTag {
    key: "environment",
    values: ["production", "customer-facing"]
}
```

The struct does not enforce a fixed vocabulary for keys or values. Validation is limited to the syntactic rules applied by `parse_from_cli`.

## Parsing Behavior

`DeviceTag::parse_from_cli(raw_tags: Vec<String>) -> Vec<DeviceTag>` accepts a vector of raw strings. Each input is processed independently:

1. The parser searches for the first `=` separator using `split_once`.
2. Inputs without a separator are ignored.
3. The text before the separator is trimmed and treated as the key.
4. The text after the separator is trimmed and treated as the value.
5. Entries with an empty key or empty value are ignored.
6. Valid values are appended to the vector for their key.
7. The accumulated map is converted into a vector of `DeviceTag` records.

```mermaid
flowchart TD
    RawInput["Raw CLI tag arguments"] --> EachTag["Process each argument"]
    EachTag --> Separator{{"Contains '='?"}}
    Separator -->|"No"| Skip["Ignore argument"]
    Separator -->|"Yes"| Trim["Trim key and value"]
    Trim --> NonEmpty{{"Key and value non-empty?"}}
    NonEmpty -->|"No"| Skip
    NonEmpty -->|"Yes"| Group["Append value under key"]
    Group --> Next["Process next argument"]
    Skip --> Next
    Next --> Complete["Return grouped DeviceTag values"]
```

### Accepted Input Shape

A valid input has a non-empty key, an equals sign, and a non-empty value after trimming:

```text
key=value
environment = production
role = technician=primary
```

The third example is valid because only the first equals sign is structural. The value becomes `technician=primary`.

### Repeated Keys

Repeated keys are grouped into one `DeviceTag` record rather than producing multiple records:

```text
Input:
  environment=production
  environment=staging

Output:
  DeviceTag {
      key: "environment",
      values: ["production", "staging"]
  }
```

Values are appended in the order that valid inputs are encountered for a given key.

### Invalid Inputs

The following inputs are ignored:

| Input | Reason |
| --- | --- |
| `environment` | No equals sign. |
| `=production` | Empty key after trimming. |
| `environment=` | Empty value after trimming. |
| `   = production` | Key is empty after trimming. |
| `environment =   ` | Value is empty after trimming. |
| `   ` | No valid key-value pair. |

Invalid entries do not produce an error or partial record. The function returns only successfully parsed tags.

## Processing Architecture

The module uses a two-stage transformation:

- **Accumulation:** A `HashMap<String, Vec<String>>` groups values by trimmed key.
- **Materialization:** Each map entry is converted into a `DeviceTag` struct.

```mermaid
flowchart LR
    CliArgs["CLI arguments"] --> Parser["DeviceTag::parse_from_cli"]
    Parser --> Accumulator["HashMap key to values"]
    Accumulator --> Model["Vec<DeviceTag>"]
    Model --> ClientFlow["OpenFrame client configuration or registration flow"]
```

The parser owns the grouping operation, while downstream components can consume a stable domain model without needing to understand command-line syntax or filtering rules.

## Component Interaction

`DeviceTag` and `parse_from_cli` are tightly coupled but serve different roles. The struct defines the output contract; the associated function defines the input normalization policy.

```mermaid
classDiagram
    class DeviceTag {
        +String key
        +Vec~String~ values
        +parse_from_cli(raw_tags: Vec~String~) Vec~DeviceTag~
    }

    class CliInput {
        +Vec~String~ raw_tags
    }

    CliInput --> DeviceTag : normalized by parser
```

The parser does not call external services or other application modules. Any later use of the resulting model belongs to the client configuration, registration, or device lifecycle layers outside this module.

## Ordering and Determinism

The intermediate collection is a `HashMap`. Consequently, the order of the returned `Vec<DeviceTag>` is not defined by the implementation and should not be treated as meaningful. Consumers that need deterministic ordering should sort the resulting records explicitly by `key` or apply their own ordering policy.

Within an individual key, values are pushed into a `Vec<String>` as valid arguments are processed, so the relative order of values for that key is preserved by the accumulation step.

## Serialization and Equality

Because `DeviceTag` derives `Serialize` and `Deserialize`, it can participate in the OpenFrame client's existing serialization boundaries. The module itself does not prescribe a particular serialized format beyond the field names and Rust data types exposed by the struct.

`PartialEq` enables direct value comparison in tests and in code that needs to determine whether two parsed tag collections contain equivalent records. Equality of the returned vector remains order-sensitive, including the unspecified order of distinct keys produced from the hash map.

## Runtime Data Flow

The typical runtime path is:

1. A caller supplies one or more raw tag arguments.
2. `parse_from_cli` removes surrounding whitespace and filters malformed entries.
3. Repeated keys are collapsed into a single `DeviceTag` with multiple values.
4. The resulting vector is passed to the client workflow that needs device metadata.
5. Downstream code serializes, stores, or transmits the model as appropriate for that workflow.

```mermaid
sequenceDiagram
    participant User as CLI caller
    participant Parser as DeviceTag parser
    participant Map as Tag accumulator
    participant Client as OpenFrame client workflow

    User->>Parser: Provide raw key=value arguments
    Parser->>Map: Group valid trimmed values by key
    Map-->>Parser: Return grouped entries
    Parser-->>Client: Return Vec<DeviceTag>
    Client->>Client: Apply tags to the surrounding workflow
```

## Complexity and Resource Use

For `n` raw arguments, parsing requires one pass through the input and has expected time complexity of `O(n)` plus the cost of string trimming and hashing. If `m` valid values are retained, the output and accumulator require `O(m)` storage, excluding the size of the strings themselves.

Malformed arguments still incur the cost of inspection but do not contribute to retained output storage.

## Integration Considerations

Consumers should account for the following behavior:

- Inputs are syntactically permissive: any non-empty trimmed key and value are accepted.
- There is no duplicate-value removal. Repeating the same `key=value` input produces repeated values.
- There is no error result for malformed input; malformed entries are silently skipped.
- The first equals sign separates key and value, allowing additional equals signs in the value.
- Distinct-key output order is unspecified because accumulation uses a hash map.
- Whitespace around both key and value is removed before storage.

## Testing Focus

The source file includes a dedicated test module at `device_tag_tests.rs`. Tests for this module should verify at least:

- A normal `key=value` pair produces one `DeviceTag`.
- Leading and trailing whitespace is removed.
- Inputs without `=` are skipped.
- Empty keys and values are skipped.
- Repeated keys are grouped into one record.
- Additional equals signs remain part of the value.
- Duplicate values remain duplicated.
- Multiple distinct keys produce equivalent records regardless of hash-map iteration order, when comparing semantically rather than relying on vector order.

## Failure and Edge-Case Handling

The parser is intentionally non-throwing for malformed command-line entries. This makes it tolerant of mixed input, but it also means callers cannot distinguish between an omitted tag and an invalid tag from the return value alone. If a caller needs strict validation or user-facing diagnostics, it must validate the raw arguments before invoking this parser or add a separate validation layer.

An empty input vector returns an empty vector. An input vector containing only malformed entries also returns an empty vector.

## Summary

Models Device Tag provides a compact normalization boundary for device tags in the OpenFrame client. `DeviceTag` stores a key and its values, while `parse_from_cli` trims valid `key=value` arguments, skips malformed entries, and groups repeated keys. Its implementation is isolated, deterministic for per-key value accumulation, and intentionally agnostic about downstream storage or transport.
