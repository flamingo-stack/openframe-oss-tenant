# Models Os Version Number

The Models Os Version Number module defines the value object used by the OpenFrame client to parse, serialize, display, and compare dotted operating-system version numbers. It is implemented by `OsVersionNumber` in the OpenFrame OSS Library and consumed at runtime by the client supplied with OpenFrame OSS Tenant.

The value object keeps both the trimmed source representation and a normalized numeric representation. This lets the client preserve the version text for display and wire serialization while applying numeric ordering and equality semantics for comparisons.

Source implementation: [os_version_number.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/os_version_number.rs)

## Module Context

Models Os Version Number belongs to the `openframe-client-core` model layer. The implementation is part of the `openframe_agent_lib` client artifact provided by OpenFrame OSS Library. In this repository, that library is pinned as `openframe_agent_lib` version `v0.0.5` for Cargo consumption, while the related Maven libraries are pinned to version `7.0.11`.

The module has one core component:

- `openframe-oss-lib.clients.openframe-client.src.models.os_version_number::OsVersionNumber`

The implementation depends on the Rust standard library for ordering, formatting, and string parsing, `anyhow` for fallible validation, and `serde` for string-based serialization and deserialization.

## Responsibilities

Models Os Version Number has four focused responsibilities:

1. **Validate input** as one or more dot-separated, non-empty, ASCII decimal components.
2. **Normalize comparison state** by removing trailing zero components while retaining at least one component.
3. **Preserve presentation state** by retaining the trimmed original text for display and serialization.
4. **Provide value semantics** through equality, ordering, formatting, and Serde conversions.

It does not detect the host operating system, query platform APIs, or decide whether an operating-system update is available. Those concerns belong to higher-level client and platform components.

## Architecture Overview

`OsVersionNumber` is a small boundary object between textual version data and numeric comparison logic. Parsing creates the object, comparison uses normalized parts, and presentation or serialization uses the preserved text.

```mermaid
flowchart LR
    Input["Version text"] --> Parse["FromStr parser"]
    Parse --> Validation["Syntax and numeric validation"]
    Validation --> Value["OsVersionNumber"]
    Value --> Text["Trimmed source text"]
    Value --> Parts["Normalized numeric parts"]
    Parts --> Compare["Equality and ordering"]
    Text --> Display["Display and String conversion"]
    Text --> Serde["Serde string representation"]
```

## Data Model

The struct contains two private fields:

| Field | Type | Purpose |
| --- | --- | --- |
| `text` | `String` | The trimmed input text, retained exactly after surrounding whitespace is removed. |
| `parts` | `Vec<u32>` | Numeric components used by `PartialEq`, `Eq`, `PartialOrd`, and `Ord`. |

The fields are intentionally private. Callers interact with the value through parsing, conversion, formatting, serialization, and comparison traits rather than mutating the representation directly.

### Normalization Rules

Normalization applies only to the comparison vector:

- Components are parsed as unsigned 32-bit integers.
- Trailing zero components are removed while more than one component remains.
- The original trimmed text is not rewritten.
- Leading zeroes in a component are accepted and remain visible in `text`.
- A single zero component is retained, so a valid version always has at least one comparison component.

For example, `1.2.0` compares like `1.2`, but displays and serializes as `1.2.0`. Similarly, `01.002` compares numerically like `1.2`, while its display form remains `01.002`.

## Parsing And Validation Flow

Parsing is implemented by `FromStr` and is also used by `TryFrom<String>` and Serde deserialization.

```mermaid
flowchart TD
    Start["Receive input string"] --> Trim["Trim surrounding whitespace"]
    Trim --> Split["Split on periods"]
    Split --> Check["Check each component"]
    Check --> Decision{{"Non-empty ASCII digits?"}}
    Decision -->|"No"| Reject["Return validation error"]
    Decision -->|"Yes"| ParseNumber["Parse as u32"]
    ParseNumber --> NumberDecision{{"Fits in u32?"}}
    NumberDecision -->|"No"| Reject
    NumberDecision -->|"Yes"| More["Process next component"]
    More --> Check
    More --> Normalize["Remove trailing zero components"]
    Normalize --> Build["Build OsVersionNumber"]
```

### Accepted Input

A valid value contains one or more components separated by periods. Each component must contain at least one ASCII digit. Surrounding whitespace is ignored.

```rust
use std::str::FromStr;

let version = OsVersionNumber::from_str("  10.15.7  ")?;
assert_eq!(version.to_string(), "10.15.7");
```

The parser rejects the following categories:

- Empty input after trimming.
- Empty components, such as `1..2`, `.1`, or `1.`.
- Non-ASCII or non-digit characters, such as `1.2-beta` or `v1.2`.
- Numeric components that exceed the range of `u32`.

The parser returns an `anyhow::Error` for all failures. It does not silently coerce invalid text or substitute a default version.

## Trait And Conversion Contracts

### `FromStr`

`FromStr` is the primary parser. It trims the input, validates every component, parses numeric parts, normalizes trailing zeroes, and returns an `OsVersionNumber` or an error.

### `TryFrom<String>`

`TryFrom<String>` delegates directly to string parsing. This provides the fallible conversion required by Serde and allows owned strings to enter the model without duplicating validation logic.

### `From<OsVersionNumber> for String`

Converting the value into a `String` returns the retained `text` field. The conversion therefore preserves the caller's trimmed presentation, including trailing zero components and leading zeroes.

### `Display`

`Display` writes the retained `text` field. Formatting does not reconstruct the version from numeric parts and therefore does not lose presentation details.

### Equality And Ordering

`PartialEq`, `Eq`, `PartialOrd`, and `Ord` compare the normalized `parts` vector:

- Equality is numeric rather than textual.
- Ordering is lexicographic over the numeric components.
- Trailing zero components do not affect equality or ordering after normalization.
- The type can be used in ordered collections and sorting operations.

```rust
let release: OsVersionNumber = "2.4.0".parse()?;
let equivalent: OsVersionNumber = "2.4".parse()?;
let newer: OsVersionNumber = "2.5".parse()?;

assert_eq!(release, equivalent);
assert!(newer > release);
```

## Serialization Boundary

The Serde declaration uses `try_from = "String"` and `into = "String"`. Consequently, the wire representation is a string rather than an object containing `text` and `parts`.

```mermaid
sequenceDiagram
    participant Wire as "Serialized data"
    participant Serde as "Serde"
    participant Model as "OsVersionNumber"
    Wire->>Serde: "Read version string"
    Serde->>Model: "TryFrom<String>"
    Model-->>Serde: "Validated value or error"
    Serde-->>Wire: "Write retained text as string"
```

Deserialization is validation-bearing: malformed input fails during conversion. Serialization uses the retained trimmed text, so numeric normalization affects comparisons but does not alter the emitted string.

## Comparison Examples

| Input A | Input B | Comparison result | Reason |
| --- | --- | --- | --- |
| `1.2.0` | `1.2` | Equal | Trailing zero components are removed from both comparison vectors. |
| `01.2` | `1.2` | Equal | Components are compared numerically, not textually. |
| `1.2` | `1.10` | Less than | Components are numeric, so `2` is less than `10`. |
| `2` | `1.99` | Greater than | The first component, `2`, is greater than `1`. |
| `1.2.1` | `1.2` | Greater than | The additional non-zero component remains in the comparison vector. |

## Integration Points

The module is a reusable model primitive within the OpenFrame client core. Its likely integration pattern is:

1. A client or platform component obtains an operating-system version as text.
2. The text is parsed into `OsVersionNumber` at a model or serialization boundary.
3. The validated value is carried through client data structures or messages.
4. Consumers compare values using ordinary Rust comparison operators.
5. The value is displayed or serialized using the original trimmed representation.

```mermaid
flowchart TD
    Source["Platform or remote version text"] --> Model["OsVersionNumber parser"]
    Model --> Valid["Validated client model"]
    Valid --> Rules["Version comparison or gating"]
    Valid --> Report["Client report or message"]
    Report --> Wire["String serialization"]
```

The module itself does not define a network subject, persistence format, update policy, or platform-specific version discovery mechanism. It supplies the common validated value used by those higher-level concerns.

## Operational And Maintenance Considerations

- **Do not compare raw strings** when version ordering matters. Raw lexical comparison would incorrectly order values such as `1.10` and `1.2`.
- **Do not assume display text is canonicalized.** Equivalent values can retain different textual forms, such as `1.2` and `1.2.0`.
- **Treat parse failures as input errors.** Invalid values are rejected rather than converted to a fallback.
- **Remember the `u32` boundary.** Every component must fit in an unsigned 32-bit integer.
- **Preserve the trait contract** if extending the type. Equality, ordering, display, and Serde behavior are deliberately split between normalized numeric state and retained presentation state.

## Testing Surface

The source file enables a sibling test module through `os_version_number_tests.rs`. The implementation is therefore designed to be tested at the behavior boundary, especially for:

- Valid dotted versions with one or many components.
- Surrounding whitespace.
- Empty and malformed components.
- Numeric overflow.
- Trailing-zero equivalence.
- Leading-zero equality.
- Numeric ordering.
- Display and `String` conversion.
- Serde round trips and invalid deserialization.

## Summary

Models Os Version Number provides a compact, validated representation of dotted operating-system versions. It combines strict parsing, numeric comparison, stable string serialization, and preserved display text. The separation between `text` and normalized `parts` is the central design decision: callers receive correct version ordering without losing the source representation needed for messages, logs, and wire formats.
