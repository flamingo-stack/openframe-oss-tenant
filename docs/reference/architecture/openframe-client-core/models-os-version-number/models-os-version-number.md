# Models Os Version Number

The Models Os Version Number module defines the validated, comparable representation of a dotted operating-system version. It is implemented by `OsVersionNumber` in the OpenFrame client library and is consumed at runtime by this repository through the `openframe_agent_lib` artifact.

The type separates two concerns:

- `text` preserves the trimmed version string for display and serialization.
- `parts` stores numeric components for semantic ordering and equality.

The implementation is provided by [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/os_version_number.rs) and is consumed by OpenFrame OSS Tenant through the pinned `openframe_agent_lib` dependency version `v0.0.5`.

## Purpose And Scope

Models Os Version Number accepts versions made exclusively of one or more dot-separated decimal components, such as `10.15.7` or `6.1`. It rejects values that are not dotted numeric versions, including alphabetic suffixes, empty components, and non-ASCII digits.

The type is deliberately small and immutable from the public API perspective. Its principal responsibilities are:

1. Trim surrounding whitespace during parsing.
2. Validate every dotted component.
3. Parse components into unsigned 32-bit integers.
4. Remove redundant trailing zero components from the comparison representation.
5. Preserve the accepted textual form for display and round-trip serialization.
6. Compare versions numerically rather than lexicographically.

It does not implement platform-specific version semantics, prerelease identifiers, build metadata, ranges, or wildcard matching.

## Architecture Overview

The module is a value object at the boundary between textual configuration or wire data and numeric version comparisons.

```mermaid
flowchart LR
    Input["Textual OS Version"] --> Parse["FromStr Parser"]
    Parse --> Validate["Validate Dotted Digits"]
    Validate --> Store["OsVersionNumber"]
    Store --> Display["Display And String Conversion"]
    Store --> Compare["Numeric Ordering"]
    Store --> Serde["Serde String Representation"]
```

### Runtime Context

The implementation resides in the upstream OpenFrame client library rather than in this repository's service modules. OpenFrame OSS Tenant assembles that library into its client-facing runtime. The dependency relationship is:

```mermaid
flowchart TD
    Tenant["OpenFrame OSS Tenant"] --> Client["OpenFrame Client Runtime"]
    Client --> AgentLib["openframe_agent_lib v0.0.5"]
    AgentLib --> Model["OsVersionNumber"]
    Model --> Consumers["OS Version Checks And Reports"]
```

The module tree places Models Os Version Number beside related client models, platform OS-version detection, tool OS gates, and OS-information reporting. Those neighboring modules are not reimplemented here; this module supplies the normalized value used when a caller needs to validate or compare an OS version.

## Core Type

### OsVersionNumber

`OsVersionNumber` is a Rust struct with private storage:

```rust
pub struct OsVersionNumber {
    text: String,
    parts: Vec<u32>,
}
```

The type derives `Debug`, `Clone`, `Serialize`, and `Deserialize`. It also implements `FromStr`, `TryFrom<String>`, `From<OsVersionNumber> for String`, `Display`, `PartialEq`, `Eq`, `PartialOrd`, and `Ord`.

Because the fields are private, callers construct instances through parsing or conversion rather than by directly supplying inconsistent text and numeric parts.

## Parsing And Normalization

Parsing is performed by the `FromStr` implementation. The process is deterministic:

```mermaid
flowchart TD
    Start["Input String"] --> Trim["Trim Surrounding Whitespace"]
    Trim --> Split["Split On Dots"]
    Split --> Validate["Require Nonempty ASCII Digit Components"]
    Validate --> Parse["Parse Each Component As u32"]
    Parse --> TrimZeros["Remove Trailing Zero Parts While More Than One Part Remains"]
    TrimZeros --> Construct["Store Trimmed Text And Numeric Parts"]
    Validate --> Reject["Return Parse Error"]
    Parse --> Reject
```

### Accepted Forms

Examples of accepted values include:

- `10`
- `10.0`
- `10.15.7`
- `  6.1.0  `, which is stored with trimmed text `6.1.0`

Each component must contain at least one ASCII digit. A component such as `01` is accepted and parsed numerically as zero-padded `1`; the original component remains in the preserved display text.

### Rejected Forms

The parser returns an `anyhow::Error` for values such as:

- an empty string, because it contains an empty component;
- `.10` or `10.`, because one component is empty;
- `10..2`, because it contains an empty middle component;
- `10.2beta`, because letters are not ASCII digits;
- `10-2`, because the separator must be a dot;
- values whose numeric component exceeds the range of `u32`.

The error message for format violations identifies the rejected input as a non-dotted OS version. Numeric conversion failures are propagated from the component parse operation.

## Comparison Semantics

Comparison uses the normalized `parts` vector, not the preserved `text` string. Rust's lexicographic vector comparison compares each numeric component in order and then considers vector length.

Trailing zero components are removed while at least one component remains. Consequently, versions that differ only by redundant trailing zeros compare equally:

```rust
use std::str::FromStr;

let short = OsVersionNumber::from_str("10.2")?;
let padded = OsVersionNumber::from_str("10.2.0.0")?;

assert_eq!(short, padded);
```

The original text is still retained independently. Therefore, equality does not imply identical display output: `10.2` and `10.2.0.0` compare equal but display and convert back to their respective trimmed input strings.

The comparison behavior can be summarized as follows:

| Input A | Input B | Comparison Result | Reason |
|---|---|---|---|
| `10.2` | `10.2.0` | Equal | Trailing zero parts are removed |
| `10.2` | `10.3` | Less than | Second numeric component is lower |
| `10.2.9` | `10.2.10` | Less than | Numeric comparison, not text comparison |
| `10.2` | `10.2.1` | Less than | The longer vector has a nonzero additional part |
| `01.2` | `1.2` | Equal | Components compare numerically |

This makes the type appropriate for minimum-version checks and ordered collections, while its textual representation remains suitable for reports and serialization.

## Conversion And Serialization

### String Parsing

`FromStr` accepts a string slice and returns `anyhow::Result<OsVersionNumber>`. `TryFrom<String>` delegates to the same parser, so both construction paths apply identical validation and normalization rules.

```rust
let version: OsVersionNumber = "14.4.1".parse()?;
let version = OsVersionNumber::try_from(String::from("14.4.1"))?;
```

### Display And String Conversion

`Display` writes the preserved trimmed text. Converting an instance into `String` returns that same text. No canonical reformatting is performed after parsing.

```rust
let version: OsVersionNumber = "  14.4.0  ".parse()?;
assert_eq!(version.to_string(), "14.4.0");
```

### Serde Behavior

Serde is configured with `#[serde(try_from = "String", into = "String")]`. This means:

- deserialization first obtains a string and validates it through `TryFrom<String>`;
- serialization converts the value back to its preserved string form;
- invalid serialized input is rejected rather than producing a partially valid model.

The wire representation is therefore a JSON string, not an object containing `text` and `parts`.

```json
"14.4.1"
```

## Component Interaction

The following flow shows how the type participates in a caller's version decision without assuming a particular caller implementation:

```mermaid
sequenceDiagram
    participant Caller
    participant Parser
    participant Version
    participant Decision
    Caller->>Parser: Provide OS version text
    Parser->>Version: Validate and construct
    Version-->>Parser: OsVersionNumber or error
    Parser-->>Caller: Parsed value or failure
    Caller->>Decision: Compare against required version
    Decision->>Version: Use Ord and Eq
    Version-->>Decision: Numeric ordering result
    Decision-->>Caller: Accept or reject version
```

The module itself does not perform reporting, logging, network communication, or remediation. Those responsibilities belong to the surrounding client services that provide input or consume comparison results.

## Error Handling And Invariants

The parser establishes these invariants for every successful value:

- `text` is the input after surrounding whitespace is removed.
- `text` contains one or more dot-separated components.
- Every component consists only of ASCII digits.
- Every component fits in `u32`.
- `parts` contains the numeric interpretation of the components.
- `parts` has at least one element.
- `parts` has no trailing zero when it contains more than one element.

The type uses `anyhow::Error` for parsing failures, allowing callers in the client runtime to propagate or contextualize errors without a custom error enum. Since construction is fallible, callers should treat external configuration, command output, and wire data as untrusted input.

## Operational Considerations

### Version Display Versus Version Identity

Use equality and ordering when determining version identity or eligibility. Use `Display` or `String` conversion when preserving the input form matters for diagnostics or outbound messages. Do not assume the displayed text is canonical: leading zeroes and redundant trailing zeroes are retained.

### Numeric Versus Lexicographic Ordering

Comparing `OsVersionNumber` values avoids common string-ordering errors. For example, `10.2.9` is correctly less than `10.2.10` because the final components are integers.

### Platform-Specific Formats

The accepted grammar is intentionally narrower than some platform version formats. Values containing labels such as `beta`, build metadata, hyphens, or other separators must be transformed by a caller only if that transformation is explicitly part of the caller's contract. Models Os Version Number does not silently discard such information.

## Testing Guidance

Tests for this module should cover the public behavior rather than private fields:

1. Parse a single numeric component.
2. Parse multiple dotted components.
3. Trim surrounding whitespace.
4. Reject empty components and non-digit characters.
5. Reject values that overflow `u32`.
6. Confirm trailing-zero equality.
7. Confirm numeric ordering for multi-digit components.
8. Confirm `Display` and `String` conversion preserve trimmed input.
9. Confirm Serde round trips through a JSON string.
10. Confirm invalid serialized strings fail deserialization.

The upstream source declares a colocated test module at `os_version_number_tests.rs`; the implementation source is the authoritative location for the module and its test association.

## Dependencies And Ownership

| Dependency Or Owner | Role |
|---|---|
| `std::cmp::Ordering` | Supplies ordering results for `Ord` and `PartialOrd` |
| `std::fmt` | Implements `Display` |
| `std::str::FromStr` | Provides string parsing integration |
| `anyhow` | Represents validation and numeric parsing failures |
| `serde` | Provides serialization and deserialization derives and adapters |
| OpenFrame OSS Library | Owns the implementation and publishes the client artifact |
| OpenFrame OSS Tenant | Consumes the client artifact as part of its runtime assembly |

The repository ecosystem records the upstream Maven libraries at version `7.0.11` and the Rust client artifact `openframe_agent_lib` at `v0.0.5`. The source file linked above is from the OpenFrame OSS Library commit supplied for this module documentation.

## Summary

Models Os Version Number is a focused validation and comparison value object. It accepts only dotted ASCII-digit versions, stores numeric components for reliable ordering, preserves trimmed text for presentation and wire compatibility, and treats trailing zero components as insignificant for equality. Its serde adapters ensure that the same rules apply to configuration and message boundaries, while its small API keeps platform-specific policy in the surrounding OpenFrame client services.
