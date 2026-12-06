# Seyrix architecture overview

## Status

This is an initial map of project concerns, not a finalized compiler architecture. The repository currently contains documentation and a VS Code manifest that associates `.sey` files with Seyrix. It does not contain a compiler, runtime, standard library, or language grammar.

## Established direction

Seyrix is intended to be a general-purpose, natively compiled language with low-level control, predictable performance, modern syntax, developer productivity, and memory safety as objectives. Header files are not mandatory. VS Code is the first officially supported editor. These points come from the project owner and are recorded in the root README.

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

These questions should be resolved through design work and owner-approved decision records. The roadmap proposes an order for that work without making its outcomes binding.
