# Seyrix architecture overview

## Status

This is an initial map of project concerns, not a finalized compiler architecture. The project is in Phase 1 — In Progress. The repository contains documentation and a VS Code manifest that associates `.sey` files with Seyrix. A limited standard output surface and the high-level primitive type design are approved and documented in the specification; the full grammar and semantics, compiler, runtime, and standard library are not yet implemented or finalized.

## Established direction

Seyrix is a native-compiled programming language inspired by C, C++, C#, and Rust. It prioritizes simplicity, performance, low-level control, and developer productivity. Memory safety is a design objective, but its guarantees have not been finalized. All human-written Seyrix source files use `.sey`; mandatory C/C++-style header files are not required; and Visual Studio Code is the first officially supported editor. The approved standard output forms and behavior and the Phase 1.1 high-level primitive type design are recorded in the language specification. Owner-approved decisions are tracked in ADRs 0001, 0002, and 0003 and summarized in the root README.

## Candidate implementation areas

The repository reserves directories for these areas without fixing their internal designs:

- Compiler source: `__language/compiler/src/`.
- Standard library: `__language/stdlib/`.
- Runtime: `__language/runtime/`.
- Developer tooling: `__language/tooling/`.
- Editor extension metadata: `__extension/`.
- Specification and supporting documentation: `__language/specification/` and `__language/docs/`.
- Examples, tests, and future benchmarks: `__language/examples/`, `__language/tests/`, and `__language/benchmarks/`.

## Technology candidates

C++23, LLVM, CMake, Ninja, TypeScript, TextMate, LSP, DAP, LLDB, and an `sxc` executable are candidates only. Ownership with deterministic destruction, semantic module resolution, incremental and parallel compilation, and native C interoperability are also proposals. This document does not select among them.

## Architecture questions

- What target platforms, object formats, ABIs, and system interfaces should be supported first?
- Which compiler implementation language and backend best satisfy portability, code quality, development cost, and runtime performance goals?
- What are the boundaries between compiler, runtime, and standard library, and which components can remain optional?
- What are the language's safety guarantees and explicit escape hatches?
- How should modules resolve names and dependencies, and what build model follows from that design?
- What diagnostics, editor integration, and debugging capabilities are required for the first useful release?
- What test and benchmark methodology will provide reproducible evidence?
- What output formatting, interpolation, string ownership and indexing behavior, and standard prelude rules should accompany the approved output forms and UTF-8 string encoding?

These questions should be resolved through design work and owner-approved decision records. The roadmap proposes an order for that work without making its outcomes binding.
