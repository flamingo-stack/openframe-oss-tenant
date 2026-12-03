# Model Os Version Number

The Model Os Version Number module defines a strict, comparable representation of dotted operating-system version numbers for the OpenFrame client. It preserves the version text supplied by the caller while maintaining a normalized numeric form for equality and ordering.

The implementation is provided by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is used at runtime by the `openframe-client` component of OpenFrame OSS Tenant. The source file is [os_version_number.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/os_version_number.rs).

## Module Role

`OsVersionNumber` is a value type with four responsibilities:

- Validate that an input is a dotted sequence of non-negative decimal integers.
- Convert each numeric segment to a `u32` value.
- Normalize trailing zero segments for semantic comparison.
- Preserve the trimmed input text for display and string serialization.

The type is intentionally small and has no operating-system-specific parsing rules. It does not identify a platform, interpret marketing names, or resolve vendor-specific version formats. Its contract is limited to numeric dotted versions such as `10.15.7` or `22.04`.

## Source Location and Ownership

| Item | Value |
| --- | --- |
| Owning library | OpenFrame OSS Library |
| Runtime artifact | `openframe_agent_lib` |
| Client area | `clients/openframe-client` |
| Source module | `models::os_version_number` |
| Core type | `OsVersionNumber` |
| Tenant dependency version | `openframe_agent_lib` `v0.0.5` |

The type is assembled into the tenant's OpenFrame client through the upstream library rather than implemented in the tenant repository itself.

## Architecture Overview

The module has one public value type and several standard Rust conversion and comparison traits. Parsing creates both the presentation value and the comparison value; later operations use the appropriate representation for their purpose.

```mermaid
flowchart LR
    Input["String or str input"] --> Parse["FromStr validation"]
    Parse --> Text["Trimmed original text"]
    Parse --> Parts["Normalized numeric parts"]
    Text --> Value["OsVersionNumber"]
    Parts --> Value
    Value --> Display["Display and String conversion"]
    Value --> Serde["Serde string representation"]
    Value --> Compare["Equality and ordering"]
```

## Core Data Model

`OsVersionNumber` contains two private fields:

| Field | Type | Purpose |
| --- | --- | --- |
| `text` | `String` | The trimmed input retained for display and serialization. |
| `parts` | `Vec<u32>` | Numeric segments used for equality and ordering. |

The fields are private, so callers interact with the type through parsing, conversion, formatting, serialization, and comparison traits rather than by constructing an arbitrary internal state.

```mermaid
classDiagram
    class OsVersionNumber {
        -String text
        -Vec~u32~ parts
        +from_str(text: str) Result
        +try_from(text: String) Result
        +into_string() String
        +display() String
        +eq(other: OsVersionNumber) bool
        +cmp(other: OsVersionNumber) Ordering
    }
```

## Parsing and Validation

The `FromStr` implementation is the canonical construction path. It applies the following sequence:

1. Trim leading and trailing whitespace from the input.
2. Split the trimmed value on `.`.
3. Reject any empty segment.
4. Reject any segment containing a non-ASCII digit.
5. Parse every segment as `u32`.
6. Remove trailing zero segments while more than one segment remains.
7. Store the trimmed text and normalized numeric parts.

A successful parse therefore guarantees that every stored part is a valid unsigned 32-bit integer and that the parts contain no redundant trailing zeroes except when the version consists of a single zero segment.

```mermaid
flowchart TD
    Start["Receive version text"] --> Trim["Trim whitespace"]
    Trim --> Split["Split on periods"]
    Split --> Validate["Validate each segment"]
    Validate --> Decision{{"All segments nonempty ASCII digits?"}}
    Decision -->|"No"| Error["Return parsing error"]
    Decision -->|"Yes"| Parse["Parse segments as u32"]
    Parse --> Overflow{{"All segments fit u32?"}}
    Overflow -->|"No"| Error
    Overflow -->|"Yes"| Normalize["Remove redundant trailing zeroes"]
    Normalize --> Construct["Construct OsVersionNumber"]
```

### Accepted Input Shape

The accepted grammar is effectively:

```text
version := digits ('.' digits)*
digits  := one or more ASCII characters in the range 0 through 9
```

Examples of valid input include:

- `1`
- `1.2`
- `10.15.7`
- `22.04.0`
- `  14.2  `, which is stored as `14.2` after trimming

Examples of rejected input include:

- an empty string
- `.1` or `1.`
- `1..2`
- `1.2-beta`
- `v1.2`
- values with a numeric segment larger than `u32::MAX`

The parser does not accept signs, wildcards, labels, build metadata, or other semantic-version extensions.

## Normalization Semantics

Normalization affects comparison only indirectly through the `parts` field. The original trimmed spelling remains in `text`.

For example, the input `10.15.0.0` produces:

| Representation | Value |
| --- | --- |
| Stored `text` | `10.15.0.0` |
| Stored `parts` | `[10, 15]` |
| Display result | `10.15.0.0` |

This design separates presentation from identity. Consequently, versions with redundant trailing zeroes compare as equal while retaining their original spelling when displayed.

```mermaid
sequenceDiagram
    participant Caller
    participant Parser
    participant Version
    Caller->>Parser: Parse "10.15.0.0"
    Parser->>Parser: Trim and split segments
    Parser->>Parser: Parse numeric values
    Parser->>Parser: Remove trailing zero segments
    Parser-->>Caller: OsVersionNumber
    Caller->>Version: Display
    Version-->>Caller: "10.15.0.0"
    Caller->>Version: Compare with "10.15"
    Version-->>Caller: Equal
```

Leading zeroes are not removed from `text`, but they do not affect numeric comparison. For example, `01` and `1` have equivalent numeric parts even though their display strings differ.

## Conversion and Serialization

The type implements the following conversion paths:

- `FromStr` parses `&str` into `Result<OsVersionNumber>`.
- `TryFrom<String>` delegates to the string parser.
- `From<OsVersionNumber> for String` returns the stored trimmed text.
- `Display` writes the stored trimmed text.

Serde integration is configured with `#[serde(try_from = "String", into = "String")]`. This means serialized values use their string form, while deserialization first obtains a `String` and then applies the same validation as ordinary parsing. Invalid serialized values therefore fail during deserialization rather than creating a partially valid object.

```mermaid
flowchart LR
    RawText["&str"] --> FromStr["FromStr"]
    OwnedText["String"] --> TryFrom["TryFrom<String>"]
    FromStr --> Version["OsVersionNumber"]
    TryFrom --> Version
    Version --> StringOut["String"]
    Version --> DisplayOut["Display text"]
    JsonText["Serde string value"] --> Deserialize["Deserialize"]
    Deserialize --> TryFrom
    Version --> Serialize["Serialize"]
    Serialize --> JsonText
```

## Comparison Behavior

`PartialEq`, `Eq`, `PartialOrd`, and `Ord` all operate on `parts`, not on `text`.

Comparison is lexicographic comparison of the numeric vectors. This gives the following behavior:

| Version pair | Result | Reason |
| --- | --- | --- |
| `1` and `1.0` | Equal | Trailing zeroes are removed from the longer representation. |
| `1.2` and `1.10` | `1.10` is greater | Numeric segment `10` is greater than `2`. |
| `2` and `10` | `10` is greater | Numeric comparison is used instead of text comparison. |
| `1.0.1` and `1.0` | `1.0.1` is greater | The first differing normalized vector is greater. |
| `01` and `1` | Equal | Both normalize to the numeric part `[1]`. |

This behavior is suitable for OS version gates and capability checks where numeric ordering is required. It must not be treated as full semantic-version precedence because prerelease identifiers and build metadata are rejected rather than interpreted.

## Component Interaction

The type is a foundational model component rather than a service. Its direct interaction surface is trait-based:

```mermaid
flowchart TD
    ParsePath["Input parsing"] --> Model["OsVersionNumber"]
    Model --> FormatPath["Formatting and string conversion"]
    Model --> SerializationPath["Serde serialization and deserialization"]
    Model --> EqualityPath["Equality"]
    Model --> OrderingPath["Ordering"]
    EqualityPath --> VersionRules["Numeric normalized parts"]
    OrderingPath --> VersionRules
```

The supplied module tree places this model alongside other OpenFrame client models, including OS information reporting and platform OS-version functionality. The `OsVersionNumber` source itself contains no service orchestration, network access, persistence, logging, or platform calls. Those concerns remain outside this value type and should be documented with their respective components when their source is available.

## Error Handling

Parsing returns `anyhow::Error`. The parser emits a descriptive error for values that do not match the dotted numeric format, including empty segments and non-digit characters. Numeric conversion errors are propagated when a segment cannot fit in `u32`.

Callers should treat a parsing failure as invalid input and avoid constructing fallback values by bypassing the parser. Because the fields are private, the normal APIs preserve the validation invariant.

## Complexity and Runtime Characteristics

For an input containing `n` characters and `k` dotted segments:

- Parsing is linear in the input size, `O(n)`.
- Trailing-zero normalization is linear in the number of removed segments, bounded by `O(k)`.
- Equality and ordering are `O(min(k1, k2))` in the common case.
- Display and conversion to `String` expose the already stored text.

The type stores both the presentation string and the numeric vector. This modest duplication avoids reparsing during comparisons while preserving the caller's normalized spelling.

## Testing Considerations

The adjacent test module is included through the conditional `#[path = "os_version_number_tests.rs"]` declaration. Tests for this module should cover at least:

- Valid single-segment and multi-segment versions.
- Whitespace trimming.
- Empty segments and empty input.
- Non-ASCII or non-digit characters.
- Numeric overflow beyond `u32`.
- Removal of trailing zeroes.
- Preservation of display and serialized text.
- Equality of equivalent numeric forms such as `1` and `1.0`.
- Numeric, rather than lexical, ordering.
- Serde rejection of invalid strings.

## Operational Guidance

Use `OsVersionNumber` when a value must be both validated and compared numerically. Keep the original text when presenting diagnostics or reports, because formatting intentionally preserves non-semantic details such as leading zeroes and trailing zeroes.

Do not use this type for version strings that contain prefixes, suffixes, prerelease labels, or build metadata. Such values do not satisfy the module's strict dotted-integer contract and should be handled by a parser with a different, explicitly documented grammar.

## Summary

`OsVersionNumber` is a strict, serializable Rust value type for dotted OS version numbers. It validates input once, stores numeric parts for reliable comparison, normalizes redundant trailing zeroes for semantic equality, and preserves trimmed source text for display and wire serialization. Its implementation comes from the OpenFrame OSS Library and is consumed by the OpenFrame client runtime in OpenFrame OSS Tenant.
