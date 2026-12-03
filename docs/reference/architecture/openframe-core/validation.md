# Validation

The Validation module provides reusable input-validation primitives for OpenFrame. It is implemented in the `com.openframe.core.validation` and `com.openframe.core.validation.tool` packages of the `com.openframe.oss:openframe-core` library, consumed by this repository at version `7.0.11`.

The module has two complementary responsibilities:

- Validate email-like values through a Jakarta Bean Validation constraint validator.
- Describe and evaluate tool argument predicates, including text checks and regular-expression matching.
- Generate regular expressions that accept normalized tool arguments without changing the caller's original model or SDK types.

The implementation is intentionally small and framework-friendly. It contains no persistence, network, or messaging behavior. Instead, higher-level API, client, and service modules can use these primitives when validating request DTOs or tool execution arguments.

## Architecture Overview

```mermaid
flowchart LR
    Consumer["OpenFrame Consumer"] --> Email["ValidEmailValidator"]
    Consumer --> Predicates["ToolArgumentValuePatterns"]
    Consumer --> Normalization["ToolArgumentNormalizationPatterns"]
    Email --> Jakarta["Jakarta Validation"]
    Predicates --> Spring["Spring StringUtils"]
    Normalization --> Regex["Java Regex Engine"]
```

`ValidEmailValidator` integrates with Jakarta Validation. The tool-related classes are independent utility types: `ToolArgumentValueKind` defines the portable predicate vocabulary, `ToolArgumentValuePatterns` evaluates that vocabulary, and `ToolArgumentNormalizationPatterns` builds regular expressions for normalized enum and character-class inputs.

## Components

### Valid Email Validator

`ValidEmailValidator` implements `ConstraintValidator<ValidEmail, String>`.

During constraint initialization, it reads the regular-expression value from the `ValidEmail` annotation and compiles that expression into a `java.util.regex.Pattern`. Each validation call then follows this sequence:

1. Reject a `null` value.
2. Match the complete input against the compiled pattern.
3. Return `true` only when the pattern matches.

The validator does not provide a default email expression in the shown implementation. The annotation supplies the policy, which allows different consumers to select an appropriate format. The validator also does not trim or normalize the value before matching, so whitespace behavior is determined by the annotation's expression.

```mermaid
flowchart TD
    Start["Validation Request"] --> NullCheck{"Value is null?"}
    NullCheck -->|"Yes"| Invalid["Return false"]
    NullCheck -->|"No"| Match["Match compiled annotation regex"]
    Match -->|"Matches"| Valid["Return true"]
    Match -->|"Does not match"| Invalid
```

The `ConstraintValidatorContext` parameter is accepted as required by the Jakarta Validation contract but is not used to customize messages or violation paths.

### Tool Argument Value Kind

`ToolArgumentValueKind` is an enum that defines the supported portable value predicates:

| Kind | Meaning |
| --- | --- |
| `NON_NULL` | Declares a non-null predicate category, but is not evaluated by `isMatchingValue` in the shown implementation. |
| `HAS_TEXT` | Requires Spring's `StringUtils.hasText` result to be true. |
| `NOT_TRIM_EMPTY` | Requires the trimmed string not to be empty. |
| `NOT_TRIM_BLANK` | Requires the trimmed string not to be blank. |
| `PATTERN` | Requires the complete string to match a regular expression supplied as the operand. |

The enum keeps validation metadata independent of a model SDK. A caller can persist or transport a kind and evaluate it later without coupling the predicate vocabulary to a particular tool schema.

### Tool Argument Value Patterns

`ToolArgumentValuePatterns` evaluates a `ToolArgumentValueKind` against an operand and a candidate value through `isMatchingValue`.

Its common guard is strict: values are accepted for evaluation only when they are Java `String` instances. Any other value type, including `null`, returns `false` before the selected predicate is applied.

The predicate behavior is:

- `HAS_TEXT` delegates to Spring's `StringUtils.hasText`, rejecting `null`, empty strings, and whitespace-only strings.
- `NOT_TRIM_EMPTY` calls `trim()` and requires a non-empty result. This is a legacy-style whitespace check based on Java `String.trim()`.
- `NOT_TRIM_BLANK` calls `trim()` and requires a non-blank result. This combines trimming with Java's `isBlank()` semantics.
- `PATTERN` treats the operand as a regular-expression string, caches its compiled `Pattern`, and uses `matches()`, which requires the entire candidate value to match.
- Any other enum value reaches the default branch and throws `IllegalArgumentException` because the selected kind is not treated as a text predicate by this method.

The pattern cache is a `ConcurrentHashMap`, so repeated evaluations of the same expression reuse compiled patterns safely across concurrent callers. Invalid regular expressions are not converted into a validation result; `Pattern.compile` propagates its exception when the expression is first encountered.

The class also exposes `ENVIRONMENT_ENTRY`, a complete-match expression for strings containing a non-empty name before the first equals sign and any content after it. In conceptual form, it accepts values such as an environment assignment while rejecting a value beginning with `=`.

```mermaid
flowchart TD
    Input["Candidate value"] --> StringCheck{"Value is a String?"}
    StringCheck -->|"No"| False["Return false"]
    StringCheck -->|"Yes"| Kind["Select ToolArgumentValueKind"]
    Kind --> Text["HAS_TEXT or trim-based check"]
    Kind --> Pattern["Compile or retrieve cached Pattern"]
    Text --> Result["Return predicate result"]
    Pattern --> Result
```

### Tool Argument Normalization Patterns

`ToolArgumentNormalizationPatterns` generates expressions that model normalization behavior without modifying the input. It is a non-instantiable utility class with two public operations.

#### Uppercase Enum Expressions

`uppercaseEnum(List<String> values)` creates a complete-match regular expression for a list of enum values. The generated expression:

- Accepts padding characters from Unicode code points `U+0000` through `U+0020` around the value.
- Accepts case variants that normalize to the supplied values when converted with `Locale.ROOT` uppercase rules.
- Escapes generated source characters so they are interpreted literally by the regex engine.
- Combines multiple choices into one grouped expression.
- Uses an end-of-input guard to prevent a partial match from being accepted.

An empty list produces an expression whose alternatives cannot match, while still retaining the surrounding normalization structure.

#### Lowercase Character-Class Expressions

`lowercaseClasses(String expression)` converts a restricted uppercase-oriented expression into one that accepts lower-case normalization variants. It returns `Optional.empty()` unless the input has both a leading `^` and trailing `$` and its body matches the supported class-expression grammar.

For supported expressions, the method:

1. Expands positive character classes such as `[A-Z]` into explicit accepted source characters.
2. Computes Unicode code points whose `Locale.ROOT` lower-case forms correspond to the accepted ASCII characters.
3. Adds the same trim-padding behavior used by enum expressions.
4. Preserves complete-match semantics with a final end-of-input guard.

The supported grammar is deliberately narrow. It recognizes repeated character classes or escaped dots with optional quantifiers such as `+`, `*`, `?`, and bounded repetition. Unsupported anchors, alternations, negative classes, or other regex constructs are rejected rather than transformed.

```mermaid
flowchart TD
    Expression["Input regex expression"] --> Anchors{"Starts with ^ and ends with $?"}
    Anchors -->|"No"| Empty["Return Optional.empty"]
    Anchors -->|"Yes"| Grammar{"Matches supported class grammar?"}
    Grammar -->|"No"| Empty
    Grammar -->|"Yes"| Expand["Expand positive character classes"]
    Expand --> Normalize["Add ROOT lower-case variants"]
    Normalize --> Padding["Add trim-padding and full-match guards"]
    Padding --> Output["Return normalized regex"]
```

## Data And Control Flow

The module has no stored domain data. Its effective inputs and outputs are validation metadata, strings, enum values, regular expressions, and boolean or optional results.

```mermaid
sequenceDiagram
    participant Caller as "Calling Module"
    participant Validator as "Validation Utility"
    participant Regex as "Java Pattern"
    Caller->>Validator: "Provide value and validation policy"
    alt email validation
        Validator->>Regex: "Match value against annotation regex"
        Regex-->>Validator: "Match result"
        Validator-->>Caller: "Boolean validity"
    else tool predicate
        Validator->>Regex: "Compile or retrieve cached expression"
        Regex-->>Validator: "Complete-match result"
        Validator-->>Caller: "Boolean predicate result"
    else normalization expression
        Validator->>Regex: "Validate supported source grammar"
        Regex-->>Validator: "Expanded character matches"
        Validator-->>Caller: "Normalized expression or empty result"
    end
```

## Integration Boundaries

The Validation module is part of the shared `openframe-core` library and is therefore available to services that consume that library. The provided component set establishes these boundaries:

- Jakarta Validation supplies the `ConstraintValidator` contract used by `ValidEmailValidator`.
- Spring supplies `StringUtils.hasText` for the `HAS_TEXT` predicate.
- Java regular expressions provide matching, escaping, character-class recognition, and compiled-pattern caching.
- Tool argument consumers provide the predicate kind, operand, and candidate value; the Validation module does not discover tool schemas or execute tools itself.

The module should be treated as a pure validation layer. Authentication, API transport, persistence, tool execution, and user-facing error translation remain responsibilities of the consuming module.

## Operational Considerations

### Null And Type Handling

Email validation rejects `null` explicitly. Tool value matching rejects every non-string candidate, including `null`. Consumers that need a separate required-field error should perform or configure that check independently rather than relying on a text predicate to distinguish absence from an invalid string.

### Regular-Expression Compilation

Email expressions are compiled when the validator is initialized. Tool predicate expressions are compiled lazily and cached by their source string. Consequently, malformed expressions fail at initialization or first use rather than returning `false`. Configuration and annotation authors should validate expressions as part of deployment or application startup testing.

### Normalization Scope

Normalization helpers generate acceptance expressions; they do not rewrite values. Callers that need canonical storage or transport values must still perform their own trim or case conversion after validation. The helpers use `Locale.ROOT` to avoid host-locale-dependent case behavior.

### Performance

The normalization class precomputes Unicode case mappings in static maps. This makes later expression generation efficient but can make class initialization more substantial than a simple regex helper. Tool pattern caching avoids recompiling frequently reused expressions and uses a concurrent map suitable for multi-threaded service workloads.

## Source References

The implementation is provided by the pinned `com.openframe.oss:openframe-core` dependency:

- [`ValidEmailValidator`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/validation/ValidEmailValidator.java)
- [`ToolArgumentNormalizationPatterns`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/validation/tool/ToolArgumentNormalizationPatterns.java)
- [`ToolArgumentValueKind`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/validation/tool/ToolArgumentValueKind.java)
- [`ToolArgumentValuePatterns`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/validation/tool/ToolArgumentValuePatterns.java)
