# Validation Primitives

Validation Primitives is the validation-focused portion of the OpenFrame Core library used by OpenFrame OSS Tenant. It provides small, reusable Java building blocks for two recurring concerns:

- validating email strings with a caller-supplied regular expression; and
- validating and normalizing tool argument values without coupling the validation layer to a model SDK.

The module is implemented in the upstream `com.openframe.oss:openframe-core` artifact. OpenFrame OSS Tenant consumes that library at version `7.0.11`. The source files documented here are from the upstream OpenFrame OSS Library.

## Scope And Responsibilities

Validation Primitives deliberately contains predicates and regular-expression construction utilities rather than application-specific request handling. Its responsibilities are:

1. Compile and apply the regular expression configured by a `ValidEmail` constraint annotation.
2. Classify portable tool-argument predicates through `ToolArgumentValueKind`.
3. Evaluate text predicates and cached regular expressions through `ToolArgumentValuePatterns`.
4. Generate regular expressions that project trimming and case normalization over enum-like values and supported character-class expressions through `ToolArgumentNormalizationPatterns`.

It does not own controller validation, persistence, tool execution, or a model SDK. Those layers can consume these primitives and decide how validation failures are reported.

## Architecture Overview

The module is a compact library boundary with one email validator and a three-part tool-argument validation subsystem. The validator receives its matching rule from the annotation. The tool subsystem separates predicate vocabulary, predicate execution, and normalization-pattern generation.

```mermaid
flowchart LR
    Annotation["ValidEmail Constraint"] --> EmailValidator["ValidEmailValidator"]
    EmailValidator --> EmailPattern["Compiled Email Pattern"]
    ValueKind["ToolArgumentValueKind"] --> ValuePatterns["ToolArgumentValuePatterns"]
    ValuePatterns --> CachedPatterns["Concurrent Pattern Cache"]
    Normalization["ToolArgumentNormalizationPatterns"] --> GeneratedRegex["Generated Normalization Regex"]
    ValuePatterns --> GeneratedRegex
    ToolInput["Tool Argument Input"] --> ValuePatterns
    EmailInput["Email Input"] --> EmailValidator
```

## Component Inventory

| Component | Role | Main Behavior |
| --- | --- | --- |
| `ValidEmailValidator` | Jakarta Bean Validation adapter | Compiles the regex from `ValidEmail` during initialization and matches complete input strings. |
| `ToolArgumentValueKind` | Predicate vocabulary | Names supported value checks: nullness, text, trimmed emptiness, trimmed blankness, and regular-expression matching. |
| `ToolArgumentValuePatterns` | Predicate evaluator | Accepts a predicate kind, optional operand, and value; evaluates supported string predicates and caches compiled patterns. |
| `ToolArgumentNormalizationPatterns` | Regex generator | Builds case- and whitespace-normalizing expressions for enum values and supported character-class expressions. |

## Email Validation

### `ValidEmailValidator`

`ValidEmailValidator` implements `ConstraintValidator<ValidEmail, String>`. Its lifecycle has two stages:

1. `initialize` reads `constraintAnnotation.regex()` and compiles it into a `Pattern`.
2. `isValid` rejects `null` and otherwise returns the result of `pattern.matcher(value).matches()`.

Because `matches()` is used rather than a substring search, the supplied expression must describe the complete accepted value. The validator does not trim input, apply a default email expression, or convert case. Those policies belong to the `ValidEmail` annotation configuration or the caller.

```mermaid
sequenceDiagram
    participant BeanValidation as "Bean Validation"
    participant Validator as "ValidEmailValidator"
    participant Annotation as "ValidEmail Annotation"
    participant Pattern as "Compiled Pattern"
    BeanValidation->>Validator: initialize constraint
    Validator->>Annotation: read regex()
    Annotation-->>Validator: regex text
    Validator->>Pattern: compile regex
    BeanValidation->>Validator: isValid value
    alt value is null
        Validator-->>BeanValidation: false
    else value is non-null
        Validator->>Pattern: matches complete value
        Pattern-->>Validator: boolean result
        Validator-->>BeanValidation: result
    end
```

### Validation Semantics

| Input condition | Result |
| --- | --- |
| `value` is `null` | `false` |
| `value` matches the configured pattern in full | `true` |
| `value` does not match the configured pattern in full | `false` |
| The configured expression is invalid | Pattern compilation fails during initialization |

The validator does not customize `ConstraintValidatorContext`; no custom violation message or property path is produced by this class.

## Tool Argument Predicate Model

### `ToolArgumentValueKind`

`ToolArgumentValueKind` is an enum that describes portable predicates independently of any tool or model SDK. Its values are:

- `NON_NULL`: declared as part of the predicate vocabulary, but not evaluated by the current `ToolArgumentValuePatterns` switch implementation.
- `HAS_TEXT`: requires Spring's `StringUtils.hasText` to accept the string.
- `NOT_TRIM_EMPTY`: requires `text.trim().isEmpty()` to be false.
- `NOT_TRIM_BLANK`: requires `text.trim().isBlank()` to be false.
- `PATTERN`: applies a regular expression supplied as the operand.

The enum is intentionally descriptive. Evaluation policy is implemented separately, which allows callers to transport or store predicate kinds without importing a model-specific type.

### `ToolArgumentValuePatterns`

`ToolArgumentValuePatterns.isMatchingValue(kind, operand, value)` first requires `value` to be a Java `String`. Any other value type returns `false`, including `null`. It then evaluates the predicate selected by `kind`.

```mermaid
flowchart TD
    Start["Receive Kind, Operand, And Value"] --> StringCheck{"Value Is A String?"}
    StringCheck -->|"No"| Reject["Return False"]
    StringCheck -->|"Yes"| Select["Select Predicate Kind"]
    Select --> HasText["HAS_TEXT: Spring hasText"]
    Select --> TrimEmpty["NOT_TRIM_EMPTY: trim Is Not Empty"]
    Select --> TrimBlank["NOT_TRIM_BLANK: trim Is Not Blank"]
    Select --> PatternMatch["PATTERN: Compile Or Reuse Regex"]
    HasText --> Result["Return Predicate Result"]
    TrimEmpty --> Result
    TrimBlank --> Result
    PatternMatch --> Result
```

#### Predicate Evaluation Details

- `HAS_TEXT` delegates to `org.springframework.util.StringUtils.hasText`. It is intended to reject `null`, the empty string, and strings with no text according to Spring's definition. The initial type check means the method itself receives only a `String` for this branch.
- `NOT_TRIM_EMPTY` rejects a string whose `trim()` result is empty. It uses Java's `String.trim()` behavior, not a Unicode-aware blank check.
- `NOT_TRIM_BLANK` rejects a string whose `trim()` result is blank according to `String.isBlank()`.
- `PATTERN` casts `operand` to `String`, compiles that expression if it is not already cached, and applies `matches()` to the input. The expression therefore has to match the complete string.
- Any unsupported enum value reaches the default branch and throws `IllegalArgumentException` with the message `Not a text predicate: <kind>`. This currently includes `NON_NULL`.

### Pattern Cache

The class stores compiled expressions in a static `ConcurrentHashMap<String, Pattern>`. `computeIfAbsent` ensures that repeated validations for the same expression reuse the compiled `Pattern` rather than compiling it for every value.

The cache is process-local and unbounded in this implementation. Callers that obtain expressions from untrusted or highly variable sources should avoid creating uncontrolled pattern cardinality and should validate or constrain the expressions before passing them to this utility.

### Built-In Environment Entry Pattern

`ToolArgumentValuePatterns.ENVIRONMENT_ENTRY` is the constant:

```text
^[^=][\s\S]*=[\s\S]*$(?![\s\S])
```

It describes an environment-style entry with a non-empty first character before the first equals sign and any content after the equals sign, including line terminators. The pattern rejects an entry beginning with `=` and requires an equals sign somewhere in the value. It is exposed for callers that need a reusable expression; the predicate evaluator does not apply it automatically.

## Normalization-Pattern Generation

### Design Goal

`ToolArgumentNormalizationPatterns` builds regular expressions that accept normalized equivalents while preserving the accepted grammar supplied by a caller. The class documents this as projecting trim and `Locale.ROOT` case normalization from existing enum names and class patterns.

It does not normalize an input string directly. Instead, it returns a regex that can be used by a later matcher.

### `uppercaseEnum`

`uppercaseEnum(List<String> values)` converts a list of enum-like values into an anchored expression that:

1. permits leading and trailing characters in the range from null through space;
2. accepts each value through case alternatives derived from `Locale.ROOT` uppercasing; and
3. permits equivalent Unicode code points whose root-uppercase form maps to the same ASCII sequence.

The generated expression is wrapped in a non-capturing choice and uses an end-of-input guard after `$`. An empty input list produces a choice that cannot match, because the internal `groupChoices` helper emits `(?!)` when there are no alternatives.

```mermaid
flowchart LR
    EnumValues["Enum Value List"] --> WordBuilder["Build Case Alternatives"]
    WordBuilder --> RootMap["Locale.ROOT Uppercase Preimages"]
    RootMap --> EnumRegex["Anchored Enum Regex"]
    InputText["Candidate Text"] --> EnumRegex
    EnumRegex --> EnumResult["Full Match Result"]
```

### `lowercaseClasses`

`lowercaseClasses(String expression)` accepts only a narrow regular-expression grammar:

- the expression must start with `^` and end with `$`;
- the body must match the supported `CLASS_EXPRESSION` form; and
- positive character classes are expanded into alternatives based on `Locale.ROOT` lowercase preimages.

If the expression is outside that grammar, the method returns `Optional.empty()`. If it is accepted, the returned expression adds the same trim-padding behavior used by `uppercaseEnum` and retains complete-input matching semantics.

Supported expressions are composed from positive character classes such as `[A-Z]`, escaped dots, and the quantifiers supported by `CLASS_EXPRESSION`: `+`, `*`, `?`, and bounded forms such as `{2}` or `{2,}`. The implementation does not claim to transform arbitrary Java regular expressions.

### Unicode Preimage Construction

At class initialization, the utility constructs two maps:

- `UPPERCASE`, mapping an ASCII uppercase result to the code points that become that result under `Locale.ROOT` uppercasing; and
- `LOWERCASE`, mapping an ASCII lowercase result to the code points that become that result under `Locale.ROOT` lowercasing.

Only normalized values that are non-empty and entirely ASCII are retained. Surrogate handling prevents invalid standalone surrogate values from being treated as ordinary code points. The generated alternatives are escaped as Unicode sequences before they are inserted into a regex.

This approach makes case normalization explicit and locale-stable, but it also means class initialization performs a full code-point scan. The cost is paid once per class loader, while generated expressions can be reused by callers.

## End-To-End Processing Flows

### Email Constraint Flow

```mermaid
flowchart TD
    Constraint["Constraint Annotation"] --> Initialize["Initialize Validator"]
    Initialize --> Compile["Compile Configured Regex"]
    Compile --> Candidate["Receive Candidate Email"]
    Candidate --> NullCheck{"Candidate Is Null?"}
    NullCheck -->|"Yes"| Invalid["Invalid"]
    NullCheck -->|"No"| Match["Apply Complete Match"]
    Match --> Decision{"Regex Matches?"}
    Decision -->|"Yes"| Valid["Valid"]
    Decision -->|"No"| Invalid
```

### Tool Argument Flow

```mermaid
sequenceDiagram
    participant Caller as "Tool Validation Caller"
    participant Kind as "ToolArgumentValueKind"
    participant Evaluator as "ToolArgumentValuePatterns"
    participant Cache as "Pattern Cache"
    participant Regex as "Java Pattern"
    Caller->>Evaluator: isMatchingValue(kind, operand, value)
    Evaluator->>Evaluator: verify value is String
    Evaluator->>Kind: select predicate
    alt predicate is PATTERN
        Evaluator->>Cache: lookup expression
        Cache->>Regex: compile on cache miss
        Regex-->>Cache: compiled pattern
        Cache-->>Evaluator: reusable pattern
        Evaluator->>Regex: matches complete value
    else predicate is text predicate
        Evaluator->>Evaluator: apply text operation
    end
    Evaluator-->>Caller: boolean result
```

### Normalization Flow

```mermaid
flowchart TD
    Expression["Existing Regex Or Enum Values"] --> Grammar["Validate Supported Shape"]
    Grammar -->|"Unsupported"| Empty["Return Optional Empty"]
    Grammar -->|"Supported"| Expand["Expand Case Preimages"]
    Expand --> Padding["Add Trim Padding"]
    Padding --> Anchors["Add Full-Input Anchors"]
    Anchors --> Output["Return Generated Regex"]
```

## Dependency And Integration Boundaries

Validation Primitives has a small dependency surface:

- `ValidEmailValidator` depends on Jakarta Validation interfaces and Java regular expressions.
- `ToolArgumentNormalizationPatterns` depends on Lombok for the private value type and on Java collections, streams, locale, and regular-expression APIs.
- `ToolArgumentValuePatterns` depends on Spring's `StringUtils.hasText`, Java regular expressions, and a concurrent map.
- `ToolArgumentValueKind` has no runtime dependency beyond the Java language.

```mermaid
flowchart LR
    Jakarta["Jakarta Validation"] --> Email["ValidEmailValidator"]
    JavaRegex["Java Regex API"] --> Email
    JavaRegex --> ValuePatterns["ToolArgumentValuePatterns"]
    Spring["Spring StringUtils"] --> ValuePatterns
    JavaCollections["Java Collections And Streams"] --> Normalization["ToolArgumentNormalizationPatterns"]
    Lombok["Lombok"] --> Normalization
    ValueKind["ToolArgumentValueKind"] --> ValuePatterns
```

The module is library code rather than a deployable service. At runtime, application modules use its classes as part of their own validation and tool-processing paths. The primitives do not open network connections, access databases, publish messages, or manage configuration files.

## Operational Characteristics

### Thread Safety

- `ValidEmailValidator` stores its compiled pattern after initialization. Jakarta Validation providers generally initialize validators before use; the class itself does not synchronize initialization.
- `ToolArgumentValuePatterns.PATTERNS` is a `ConcurrentHashMap`, so concurrent pattern lookup and insertion are supported.
- Java `Pattern` instances are safe for concurrent matching, which makes cached instances suitable for concurrent callers.
- `ToolArgumentNormalizationPatterns` exposes only static methods and immutable static lookup maps after class initialization.

### Failure Modes

| Situation | Behavior |
| --- | --- |
| Null email value | Returns `false`. |
| Invalid email regex | Pattern compilation fails during validator initialization. |
| Non-string tool value | Returns `false`. |
| Unsupported text predicate | Throws `IllegalArgumentException`. |
| Non-string pattern operand for `PATTERN` | Fails with a `ClassCastException` during operand casting. |
| Invalid pattern operand | Pattern compilation fails and the expression is not cached. |
| Unsupported normalization expression | Returns `Optional.empty()`. |
| Empty enum value list | Produces a non-matching choice expression. |

### Security And Resource Considerations

Regular expressions are supplied by configuration or callers and are executed with Java's backtracking regex engine. Expressions should therefore be trusted or constrained to avoid excessive evaluation time. The pattern cache also retains every distinct expression for the lifetime of the class loader; callers should avoid using unbounded user-controlled expressions as cache keys.

The normalization generator narrows accepted expression forms for `lowercaseClasses`, which reduces transformation ambiguity but is not a general regex security boundary. It should be paired with caller-level input and expression validation when expressions originate outside trusted configuration.

## Testing Guidance

Tests for consumers of this module should cover both predicate semantics and lifecycle behavior:

- email values that match, fail to match, and are `null`;
- invalid configured email expressions;
- non-string, empty, whitespace-only, and text-bearing tool values;
- differences between `NOT_TRIM_EMPTY` and `NOT_TRIM_BLANK` for Unicode whitespace;
- pattern matches that require complete-string behavior;
- repeated pattern evaluation to exercise cached compilation;
- `NON_NULL` and invalid operands as explicit failure cases;
- uppercase enum alternatives, padding, case variants, and an empty value list;
- accepted and rejected `lowercaseClasses` grammars; and
- Unicode code points whose root-case mappings produce ASCII alternatives.

## Source References

- [`ValidEmailValidator.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/validation/ValidEmailValidator.java)
- [`ToolArgumentNormalizationPatterns.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/validation/tool/ToolArgumentNormalizationPatterns.java)
- [`ToolArgumentValueKind.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/validation/tool/ToolArgumentValueKind.java)
- [`ToolArgumentValuePatterns.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-core/src/main/java/com/openframe/core/validation/tool/ToolArgumentValuePatterns.java)

## Summary

Validation Primitives provides focused, reusable validation mechanics for OpenFrame Core. `ValidEmailValidator` adapts configurable regular expressions to Jakarta Bean Validation. `ToolArgumentValueKind` and `ToolArgumentValuePatterns` provide portable text predicates with cached regex evaluation. `ToolArgumentNormalizationPatterns` generates locale-stable expressions for case and padding normalization within a deliberately constrained grammar. Together, these components keep validation policy close to the reusable library boundary while leaving application-specific error handling and orchestration to consuming modules.
