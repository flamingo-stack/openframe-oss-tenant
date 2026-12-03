# Banner Printing

The Banner Printing module renders the OpenFrame client startup banner to standard output. It is a deliberately small presentation component: the `print` function emits a blank line, a colored ASCII-art logo, and a trailing blank line. The implementation is provided by the upstream OpenFrame OSS Library and is assembled into the OpenFrame client used by OpenFrame OSS Tenant.

Implementation source: [OpenFrame OSS Library `banner.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/banner.rs).

## Purpose and Scope

Banner Printing has one responsibility: provide a consistent visual identity when the client starts or otherwise chooses to display its banner.

It does not:

- Read configuration or environment variables.
- Contact the gateway, authorization server, or any other service.
- Persist state or write log files.
- Inspect the operating system or terminal capabilities.
- Return a status, result, or error.

Because output is written with Rust's `println!` macro, output failures are not represented in the function's API. Callers invoke the function for its side effect.

## Module Location and Ownership

| Property | Value |
| --- | --- |
| Display name | Banner Printing |
| Upstream source module | `openframe-oss-lib.clients.openframe-client.src.banner` |
| Core component | `print` |
| Language | Rust |
| Output channel | Standard output |
| Return value | Unit (`()`) |
| Inputs | None |
| External services | None |
| Persistent state | None |

The module is a child of the OpenFrame client core in the supplied module tree. Its implementation belongs to the `openframe-oss-lib` client source and is consumed at runtime by the tenant's client application rather than reimplemented in the tenant repository.

## Architecture Overview

Banner Printing sits at the presentation edge of the client. A caller in the client lifecycle invokes `print`; the function expands its compile-time string constants into formatted output and sends each line to standard output.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] -->|"invokes print()"| Banner["Banner Printing"]
    Banner -->|"formatted println! calls"| Stdout["Process Standard Output"]
    Banner --> Constants["ANSI Color Constants"]
    Constants --> Stdout
```

The module has no downstream application dependency. Its only observable effect is terminal output, so it can remain independent of authentication, networking, configuration, metrics, and service management components.

## Core Component

### `print`

The `print` function has the following behavior:

1. Writes an initial empty line.
2. Writes the left portion of the logo using the foreground color stored in `F`.
3. Writes the right-hand wordmark and other highlighted portions using the white, bold style stored in `W`.
4. Restores terminal formatting with `R` at the end of the artwork.
5. Writes a final empty line.

Conceptually, the function behaves like this:

```text
print()
  write blank line
  write colored ASCII-art logo
  write blank line
```

The implementation uses a series of literal `println!` calls instead of constructing a mutable buffer. This preserves the exact spacing and line layout of the artwork and makes the rendered banner deterministic for a given terminal that supports ANSI escape sequences.

## Rendering Constants

The module defines three private string constants:

| Constant | Escape sequence | Role |
| --- | --- | --- |
| `F` | `ESC[38;2;243;87;187m` | Sets a true-color foreground close to magenta or pink. |
| `W` | `ESC[1;37m` | Enables bold white text. |
| `R` | `ESC[0m` | Resets terminal formatting. |

These constants are private implementation details. Callers do not supply colors, and no public configuration controls the palette.

The reset sequence is emitted after the artwork so later terminal output does not inherit the banner's color or bold styling. This is especially important for clients that continue printing diagnostics, status messages, or interactive content after the banner.

## Rendering Flow

```mermaid
sequenceDiagram
    participant C as OpenFrame Client
    participant B as Banner Printing
    participant T as Terminal
    C->>B: Call print()
    B->>T: Write initial blank line
    B->>T: Write logo using foreground color
    B->>T: Write wordmark using bold white style
    B->>T: Write reset sequence
    B->>T: Write final blank line
    B-->>C: Return unit value
```

Each `println!` call contributes one output line and appends a newline. The function does not flush explicitly, so flushing behavior remains the responsibility of the standard output implementation and the surrounding process.

## Data and Control Flow

There is no data transformation or service interaction. The relevant control flow is a straight-line sequence:

```mermaid
flowchart TD
    Start["Caller enters print()"] --> Open["Emit initial newline"]
    Open --> Logo["Emit ASCII-art lines with F"]
    Logo --> Highlight["Emit highlighted text with W"]
    Highlight --> Reset["Emit R terminal reset"]
    Reset --> Close["Emit final newline"]
    Close --> Return["Return ()"]
```

The diagram describes the implementation's observable behavior rather than a network or message-processing workflow.

## Output Composition

The banner is composed from three visual regions:

1. **Leading whitespace** — separates the banner from output printed immediately before it.
2. **Brand artwork** — combines a large left-side emblem with a right-side wordmark. The left artwork primarily uses `F`; selected wordmark lines use `W` and then return to `F`.
3. **Terminal cleanup and trailing whitespace** — `R` resets styles, followed by an empty line that separates subsequent output from the banner.

The source contains the artwork as string literals. Spaces are therefore significant: changing indentation, line length, or the placement of escape sequences changes the rendered result.

## Integration Boundary

The module is integrated below the client lifecycle and above the terminal. It does not own startup sequencing. A higher-level client component decides when the banner should be shown; Banner Printing only performs the rendering once called.

```mermaid
flowchart TD
    Lifecycle["Client Lifecycle"] --> Decision["Banner Display Decision"]
    Decision -->|"display requested"| Print["Banner Printing print()"]
    Decision -->|"display not requested"| Continue["Continue Client Startup"]
    Print --> Output["Standard Output"]
    Output --> Continue
```

This boundary keeps startup presentation separate from operational concerns such as registration, authentication, NATS connectivity, health checks, and service installation. Those concerns belong to other client modules and are not performed by Banner Printing.

## Runtime and Terminal Considerations

### ANSI Support

The banner includes ANSI control sequences for true-color foreground text, bold white text, and style reset. Terminals that support ANSI styles render the intended colors and emphasis. Environments that do not interpret ANSI sequences may display the control characters as literal text or otherwise render the styling imperfectly.

The module does not detect terminal capabilities and does not provide a plain-text mode. Any policy for suppressing or adapting banner output must therefore be implemented by the caller or by a surrounding output layer.

### Standard Output

Output is sent to standard output rather than a structured logging layer. Consequently:

- The banner is intended for human-facing process output.
- It is not a machine-readable protocol.
- It should not be parsed as an operational status signal.
- Its appearance can be affected by output redirection, terminal width, encoding, or ANSI support.

### Concurrency

The function owns no mutable state and does not expose synchronization primitives. If multiple threads or tasks call it concurrently, the ordering of their writes is governed by the standard output implementation and the surrounding process. Callers that require a single, ordered banner should invoke it once during controlled startup.

## Error and Failure Behavior

`print` has no `Result` return type and declares no explicit error path. It performs ordinary standard-output writes through `println!`. The module therefore provides no structured signal for a broken pipe, unavailable output destination, or terminal rendering problem.

Operational code should treat the banner as optional presentation output. Client startup should not depend on the banner communicating readiness, successful authentication, connectivity, or any other business state.

## Testing and Maintenance Guidance

When changing Banner Printing, preserve the following invariants unless the user-facing design intentionally changes:

- Keep the public entry point as a no-argument `print` function.
- Preserve the leading and trailing blank lines unless the surrounding startup layout changes.
- Keep `R` at the end of the artwork so terminal formatting is restored.
- Treat spaces and line breaks in the ASCII art as significant.
- Avoid embedding runtime data, credentials, hostnames, or service status in the banner.
- Keep presentation concerns separate from logging and lifecycle decisions.

A useful verification approach is to run the client in a terminal that supports ANSI colors and confirm the artwork, spacing, color transitions, and post-banner output. When output is captured in a test or redirected to a file, validate the expected line structure separately from terminal color rendering.

## Dependencies and Relationships

Banner Printing has no code-level dependency on the other client-core components listed in the module tree. It does not require configuration, model types, clients, services, listeners, platform adapters, or persistence utilities.

Its runtime relationship is instead architectural:

- The OpenFrame client lifecycle may call Banner Printing as a presentation step.
- The terminal or redirected standard-output destination receives the rendered lines.
- The upstream OpenFrame OSS Library supplies the implementation assembled into the tenant client.

The module should remain small and dependency-free. Adding service calls or configuration lookup would expand its responsibility beyond deterministic banner rendering.

## Summary

Banner Printing is a deterministic Rust presentation utility centered on `print`. It emits a colored OpenFrame ASCII-art banner through standard output, resets terminal formatting, and returns no value. Its implementation is intentionally isolated from client configuration, networking, persistence, and operational state, making it a low-risk startup presentation component with no external service dependencies.
