# Seyrix language specification

## Status and authority

This document records a limited set of owner-approved requirements and organizes remaining language-design questions. The approved requirements below are established. Other syntax and semantics remain proposals or unresolved questions; examples must not be read as approving rules beyond their stated scope.

## Approved requirements

### Language direction

- Seyrix is a native-compiled programming language inspired by C, C++, C#, and Rust.
- All human-written Seyrix source files use `.sey`.
- Mandatory C/C++-style header files are not required.
- Visual Studio Code is the first officially supported editor.
- The language prioritizes simplicity, performance, low-level control, and developer productivity.
- Memory safety is a design objective. Its guarantees have not been finalized.

### Unresolved primitive type questions

The following high-level primitive type requirements are approved in [ADR 0003](../docs/decisions/0003-primitive-types.md). The outstanding normative details listed later in this document are not settled by this approval.

#### Aliases and extended integers

Traditional and explicit-width names in each row below represent the identical type; using either name does not require conversion.

| Traditional name | Explicit-width name |
| --- | --- |
| `sbyte` | `i8` |
| `byte` | `u8` |
| `short` | `i16` |
| `ushort` | `u16` |
| `int` | `i32` |
| `uint` | `u32` |
| `long` | `i64` |
| `ulong` | `u64` |
| `float` | `f32` |
| `double` | `f64` |

Seyrix also supports `i128` (signed 128-bit), `u128` (unsigned 128-bit), `isize` (signed pointer-width), and `usize` (unsigned pointer-width) integers. These types follow the approved integer arithmetic and numeric conversion policies below.

#### Integer arithmetic and numeric conversions

- Checked integer arithmetic is the default. Integer overflow and underflow must be detected rather than silently wrapping.
- An implicit numeric conversion is permitted only if every value of the source type can be represented exactly by the destination type. Potentially lossy conversions require explicit developer intent.

#### Numeric literals

Approved numeric literal formats include decimal (`255`), hexadecimal (`0xFF`), binary (`0b11111111`), octal (`0o377`), digit separators (`1_000_000`), and scientific notation (`1.5e3`). Numeric literals support context-aware typing and traditional and explicit-width suffixes. Approved examples include:

| Traditional suffix example | Explicit-width suffix example |
| --- | --- |
| `42u` | `42u32` |
| `42l` | `42i64` |
| `42ul` | `42u64` |
| `3.14f` | `3.14f32` |
| `3.14d` | `3.14f64` |

`4096usize` is also an approved suffix example.

**Proposed defaults, not yet normative:** integer literals default to `i32` and floating-point literals default to `f64` when no contextual type or explicit suffix is available. These proposed defaults require resolution as part of the remaining inference specification.

#### Floating-point behavior

- `float`/`f32` uses IEEE 754 binary32; `double`/`f64` uses IEEE 754 binary64.
- Strict IEEE 754 floating-point semantics are the default.
- Fast-math optimizations are supported when explicitly enabled. Aggressive floating-point optimizations must not silently become the default.

#### Characters and strings

- `char` represents a 32-bit Unicode scalar value. Surrogate code points are not valid Unicode scalar values.
- A Unicode scalar is not necessarily equivalent to a user-perceived character.
- `string` uses UTF-8 encoding.

### Standard output

The following standard output forms and behavior are approved:

```csharp
string name = "Andrej";
int age = 18;

print("Hello, %s", name);
println("Age: %d", age);
printf($"Hello, {name}");
```

- `print()` supports C-style format specifiers and does not automatically append a newline.
- `println()` supports C-style format specifiers and automatically appends a newline.
- `printf()` supports `$"..."` string interpolation and does not automatically append a newline.
- Standard backslash escape sequences must be supported, including `\n`, `\t`, `\r`, `\\`, and escaped quotation marks such as `\"`.
- `Console.WriteLine()` is not the intended standard output API.

The declarations in the example provide context for the output calls; this section does not settle declaration or initialization syntax. Compile-time format validation, the exact supported format specifiers, interpolation formatting rules, and standard prelude behavior remain unresolved. The approved UTF-8 string encoding is described under primitive types.

## Topics to specify

1. Goals, scope, and terminology.
2. Source files, encoding, lexical conventions, and comments.
3. Names, scopes, modules, and imports.
4. Declarations, visibility, and initialization.
5. Types, conversions, inference, and compile-time evaluation.
6. Expressions, statements, and control flow.
7. Functions, calls, and callable abstractions.
8. Generic and other abstraction facilities.
9. Value, resource, ownership, borrowing, lifetime, and destruction rules.
10. Error handling and failure behavior.
11. Concurrency and synchronization facilities.
12. Foreign-function interoperability, ABI, and platform interaction.
13. Compilation, linking, execution, and distribution model.
14. Diagnostics and source-location conventions.
15. Conformance, versioning, and compatibility policy.

## Unresolved design questions

### Primitive types and numeric behavior

- What exact mechanism reports checked integer overflow and underflow, and what compile-time diagnostics apply?
- What syntax and behavior should explicit wrapping, saturating, or unchecked integer operations have?
- What explicit cast syntax and conversion failure behavior should be provided?
- What floating-point special cases and rounding rules apply to conversions and operations?
- How is pointer-width type identity defined across targets, and what target-specific ABI and runtime details apply to `isize` and `usize`?
- What is the exact numeric literal grammar, including suffix ambiguity resolution and case sensitivity? How do inference edge cases and constant evaluation work? Should the proposed `i32` and `f64` defaults be approved?
- What syntax enables fast-math, and how do rounding modes, fused operations, the floating-point environment, NaN behavior, and cross-platform reproducibility work?
- What are string ownership, allocation, mutability, indexing, normalization, grapheme handling, invalid UTF-8 handling, and C string interoperability rules?

### Output and string behavior

- Will format strings be validated at compile time, at run time, or by both mechanisms?
- Which exact C-style format specifiers will be supported, and what values may each accept?
- What formatting rules will interpolation support?
- How will standard output calls be exposed through the standard prelude or imports?
- What additional backslash escapes belong in the complete supported set, and what string-literal forms should be supported?

### Core syntax and semantics

- What syntax and semantic model best meet the project objectives beyond the approved output forms?
- Which platforms, architectures, and ABIs are initial targets?
- What declaration and initialization rules should apply, and what inference rules remain beyond the approved context-aware numeric literal typing?
- How should control flow, functions, generics, and compile-time behavior work?

### Safety, resources, and errors

- What memory-safety guarantees are mandatory, and how can explicit low-level operations be expressed?
- What memory, resource, ownership, lifetime, and destruction models should the language provide?
- What error-handling model and failure behavior should the language provide?
- What concurrency and synchronization facilities should be part of the language?

### Modules and interoperability

- How should modules resolve names and dependencies, and what build model follows from that design?
- What interoperability, ABI, and platform interaction facilities are required?

### Toolchain and compatibility

- Which implementation and backend technologies should be selected, and what evidence should inform that choice?
- What compiler, runtime, and standard-library boundaries are needed?
- What diagnostics, editor integration, and debugging capabilities are required for the first useful release?
- Which language and editor compatibility policies should govern future releases?
- What conformance and benchmark methodology will provide reproducible evidence?

These questions are prompts for owner-led design, not implied decisions. Approved requirements and significant future decisions are tracked in the [decision records](../docs/decisions/README.md).
