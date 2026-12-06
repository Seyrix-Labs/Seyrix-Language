# Development roadmap

This roadmap is an initial planning aid. Sequence, scope, and technical choices may change as the project owner resolves design questions. No dates or performance targets are implied.

## Phase 0 — Project foundation

Establish repository structure, project guidance, documentation outlines, an ADR process, and VS Code recognition of `.sey` files. No language implementation is in scope.

## Phase 1 — Requirements and language design

Clarify initial users and target environments. Design and review syntax, type and control-flow behavior, memory/resource safety, error handling, modules, generics, interoperability, and compatibility policy. Record owner-approved decisions before treating them as specification.

## Phase 2 — Toolchain evaluation

Compare implementation-language, backend, build, linking, and testing options against agreed requirements. Use small, disposable evaluation work only after the owner authorizes the design scope. Select technologies through decision records rather than assuming current candidates are final.

## Phase 3 — Compiler foundation

After syntax and implementation direction are approved, define compiler boundaries and build structure. Add focused unit and integration coverage alongside the first authorized implementation work.

## Phase 4 — Core language implementation

Implement the approved language in reviewable increments, with conformance coverage for specified syntax and semantics. Keep runtime and standard-library requirements explicit.

## Phase 5 — Runtime, standard library, and interoperability

Develop only the runtime facilities and library APIs supported by approved language and platform requirements. Establish and test ABI and foreign-function boundaries before relying on them.

## Phase 6 — Developer tooling

Grow VS Code support as compiler interfaces become available. Evaluate syntax highlighting, diagnostics, LSP, debugging, and build integration independently; do not present unavailable capabilities as working.

## Phase 7 — Compatibility, performance, and release readiness

Define conformance and compatibility policy, security review, distribution, and reproducible benchmark methodology. Publish measured results only with documented workloads and environments, after the project owner authorizes release work.

## Progress rule

Phase transitions depend on reviewed requirements and owner-approved decisions. The presence of a directory or candidate technology does not mean that phase or feature has been implemented.
