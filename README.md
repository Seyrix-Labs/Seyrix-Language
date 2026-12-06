# Seyrix

Seyrix is a new general-purpose language project exploring native compilation, predictable performance, low-level control, modern language features, and memory safety.

The project is in its foundation phase. The repository does not yet define a grammar, keywords, semantics, compiler, runtime, or standard library. The VS Code extension currently registers the `.sey` file extension only.

## Project objectives

- Support low-level hardware control and predictable performance.
- Offer modern syntax and useful developer tooling.
- Make memory safety a design objective while preserving explicit control.
- Have the compiler handle complexity where practical.
- Target native compilation as the intended execution model.

These objectives describe direction, not a completed language specification.

## Established project decisions

The project owner has established the following:

- The language is named Seyrix and its source-file extension is `.sey`.
- Human-written Seyrix source uses the same `.sey` extension.
- Header files are not mandatory.
- The language draws inspiration from C, C++, C#, and Rust.
- Native compilation is the intended execution model.
- VS Code is the first officially supported editor.

## Proposals and open questions

Candidate technologies and ideas include C++23 for compiler implementation, LLVM, CMake, Ninja, a TypeScript VS Code extension, TextMate syntax highlighting, LSP, DAP with LLDB, an `sxc` executable, ownership with deterministic destruction, semantic module resolution, incremental and parallel compilation, and native C interoperability. None of these candidates is finalized by this repository foundation.

Language syntax and semantics, target platforms, ABI, compiler backend, memory and error models, module design, and toolchain dependencies require further design and owner decisions. See the [language specification outline](__language/specification/README.md), [architecture overview](__language/docs/architecture.md), [roadmap](__language/docs/roadmap.md), and [decision record process](__language/docs/decisions/README.md).

## Repository layout

- `__extension/` — minimal VS Code extension metadata for `.sey` files.
- `__language/compiler/src/` — future compiler implementation source.
- `__language/stdlib/` — future standard library.
- `__language/runtime/` — future runtime components.
- `__language/tooling/` — future developer tooling.
- `__language/specification/` — language specification outline and future normative material.
- `__language/docs/` — architecture, roadmap, and decision records.
- `__language/examples/` — future Seyrix examples after syntax is approved.
- `__language/tests/unit/` and `__language/tests/integration/` — future test suites.
- `__language/benchmarks/` — future benchmark sources and methodology.

## Development status

Phase 0 establishes repository structure and project documentation. No compiler, language implementation, syntax rules, or benchmark results are present. No dependencies have been selected or installed as part of this phase.

Engineering agents should read [AGENTS.md](AGENTS.md) before changing the repository.
