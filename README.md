# Seyrix

Seyrix is a general-purpose, native-compiled programming language inspired by C, C++, C#, and Rust. It prioritizes simplicity, performance, low-level control, and developer productivity. Memory safety is a design objective; its guarantees have not been finalized.

All human-written Seyrix source files use `.sey`. Mandatory C/C++-style header files are not required. Visual Studio Code is the first officially supported editor.

## Project objectives

- Keep the language simple while supporting productive development.
- Support low-level control and prioritize performance.
- Make memory safety a design objective while leaving its guarantees for further design.
- Target native compilation.
- Provide useful developer tooling, beginning with Visual Studio Code support.

These objectives do not imply unapproved language semantics, implementation technologies, platform support, or performance claims.

## Established project decisions

The project owner has established the following:

- Seyrix is a native-compiled programming language inspired by C, C++, C#, and Rust.
- All human-written Seyrix source files use the `.sey` extension.
- Mandatory C/C++-style header files are not required.
- Visual Studio Code is the first officially supported editor.
- The language prioritizes simplicity, performance, low-level control, and developer productivity.
- Memory safety is a design objective; its guarantees are not finalized.
- The standard output calls and required behavior documented in the [language specification](__language/specification/README.md) are approved.
- The high-level primitive type design in the [language specification](__language/specification/README.md), including identical primitive aliases, checked integer arithmetic by default, exact implicit numeric conversions, supported numeric literal forms, IEEE 754 floating-point formats, Unicode-scalar `char`, and UTF-8-encoded `string`, is approved. Unresolved normative details remain open.

These decisions are recorded in [ADR 0001](__language/docs/decisions/0001-language-direction.md), [ADR 0002](__language/docs/decisions/0002-standard-output.md), and [ADR 0003](__language/docs/decisions/0003-primitive-types.md).

## Proposals and open questions

Candidate technologies and ideas include C++23 for compiler implementation, LLVM, CMake, Ninja, a TypeScript VS Code extension, TextMate syntax highlighting, LSP, DAP with LLDB, an `sxc` executable, ownership with deterministic destruction, semantic module resolution, incremental and parallel compilation, and native C interoperability. None of these candidates is finalized by this repository.

The full grammar and semantics, safety guarantees, format-specifier set and validation, interpolation rules, string ownership and behavior beyond UTF-8 encoding, standard prelude behavior, target platforms, ABI, compiler backend, and toolchain dependencies require further design and owner decisions. Numeric literal defaults of `i32` and `f64` remain proposals. See the [language specification](__language/specification/README.md), [architecture overview](__language/docs/architecture.md), [roadmap](__language/docs/roadmap.md), and [decision record process](__language/docs/decisions/README.md).

## Repository layout

- `__extension/` — minimal VS Code extension metadata for `.sey` files.
- `__language/compiler/src/` — future compiler implementation source.
- `__language/stdlib/` — future standard library.
- `__language/runtime/` — future runtime components.
- `__language/tooling/` — future developer tooling.
- `__language/specification/` — approved requirements and open language-design questions.
- `__language/docs/` — architecture, roadmap, and decision records.
- `__language/examples/` — future Seyrix examples as syntax is approved.
- `__language/tests/unit/` and `__language/tests/integration/` — future test suites.
- `__language/benchmarks/` — future benchmark sources and methodology.

## Development status

**Phase 1 — In Progress.** Phase 0 established the repository structure, project documentation, ADR process, and VS Code recognition of `.sey` files. Phase 1.1 high-level primitive type design is approved, alongside the language direction and standard output behavior. Phase 1 overall remains in progress while the remaining architectural decisions are developed with the project owner.

The repository does not yet contain a compiler, runtime, full grammar, standard-library implementation, or benchmark results. The VS Code extension currently registers the `.sey` file extension only. No implementation dependencies have been selected or installed.

Engineering agents should read [AGENTS.md](AGENTS.md) before changing the repository.
