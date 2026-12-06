# ADR 0003: Primitive type design

- Status: Accepted
- Date: 2026-12-06
- Decision owner(s): Project owner
- Supersedes: None

## Context

Phase 1.1 establishes the high-level primitive type design for Seyrix. These approved requirements provide a basis for later specification and implementation work without selecting compiler, runtime, or ABI details. Several normative details remain explicitly open and are not settled by this record.

## Decision

The following high-level decisions are approved:

1. **Primitive aliases have identical type identity.** Traditional names and explicit-width names refer to the same types:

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

   An alias does not introduce a distinct type or require a conversion.

2. **Integer arithmetic is checked by default.** Integer overflow and underflow must be detected rather than silently wrapping.

3. **Implicit numeric conversions preserve every source value exactly.** An implicit conversion is allowed only when every value representable by the source type can be represented exactly by the destination type. Potentially lossy conversions require explicit developer intent.

4. **Extended integer types are supported.** `i128` is a signed 128-bit integer; `u128` is an unsigned 128-bit integer; `isize` is a signed pointer-width integer; and `usize` is an unsigned pointer-width integer. They follow the approved integer arithmetic and conversion policies.

5. **Numeric literals support the approved formats and context-aware typing.** Supported formats include decimal (`255`), hexadecimal (`0xFF`), binary (`0b11111111`), octal (`0o377`), digit separators (`1_000_000`), and scientific notation (`1.5e3`). Traditional and explicit-width suffixes are supported, including the examples `42u`/`42u32`, `42l`/`42i64`, `42ul`/`42u64`, `3.14f`/`3.14f32`, `3.14d`/`3.14f64`, and `4096usize`.

   The default types `i32` for integer literals and `f64` for floating-point literals when there is no contextual type or explicit suffix are **proposals**, not approved normative rules in this ADR.

6. **Floating-point formats and optimization policy are defined at a high level.** `float`/`f32` uses IEEE 754 binary32, and `double`/`f64` uses IEEE 754 binary64. Strict IEEE 754 floating-point semantics are the default. Fast-math optimizations are supported when explicitly enabled; aggressive floating-point optimizations must not silently become the default.

7. **Character and string representations are defined at a high level.** `char` represents a 32-bit Unicode scalar value; surrogate code points are not valid scalar values. A Unicode scalar is not necessarily a user-perceived character. `string` uses UTF-8 encoding.

This decision approves only the requirements stated above. It does not settle the normative details listed under follow-up work.

## Alternatives considered

- Making traditional aliases distinct types that require conversion was not selected; the approved aliases represent identical types.
- Silent wrapping is not the default for integer overflow or underflow; detection is required by the approved default policy.
- Implicit conversions that may lose exact representability are excluded by the approved conversion rule.
- Aggressive floating-point optimization as an implicit default was not selected; fast-math must be explicitly enabled.
- Other alternatives for the unresolved details below remain open for owner-led specification.

## Consequences

- The type system and later conformance work must treat each alias pair as one type identity.
- Integer overflow and underflow handling must detect the condition, but this decision does not choose how failure is reported or handled.
- Conversion rules must preserve exact representation for every source value when a conversion is implicit; explicit conversion forms and their behavior remain unspecified.
- `isize` and `usize` are pointer-width types, but their type identity across targets, ABI details, and runtime implementation are unresolved.
- The approved literal forms and context-aware typing are requirements; the exact grammar, suffix resolution, and literal inference behavior remain to be specified. The `i32`/`f64` defaults above remain proposals.
- IEEE 754 formats and the default optimization policy are approved, but detailed floating-point behavior and cross-platform guarantees remain open.
- `string` is UTF-8 encoded, but its ownership, allocation, mutability, indexing, normalization, grapheme behavior, invalid UTF-8 handling, and C string interoperability are unresolved.
- This ADR does not authorize implementation of a compiler, runtime, standard library, or editor grammar.

## Follow-up work

Specify the exact failure mechanism and compile-time diagnostics for checked arithmetic; explicit wrapping, saturating, and unchecked operations; explicit cast syntax and conversion failure behavior; floating-point special cases and rounding rules; pointer-width type identity and target-specific ABI behavior; the exact numeric literal grammar, suffix ambiguity resolution, case sensitivity, inference edge cases, and constant evaluation; fast-math syntax, rounding modes, fused operations, floating-point environment, NaN behavior, and cross-platform reproducibility; and the unresolved string behavior listed above.

## Approval and history

Approved by the project owner on 2026-12-06 as the high-level primitive type design for Phase 1.1. Phase 1 remains in progress.
