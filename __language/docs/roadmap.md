# Development roadmap

This roadmap is an initial planning aid. Sequence, scope, and technical choices may change as the project owner resolves design questions. No dates or performance targets are implied.

## Phase 0 — Project foundation

Completed: establish repository structure, project guidance, documentation outlines, an ADR process, and VS Code recognition of `.sey` files. No language implementation was in scope.

## Phase 1 — Requirements and language design — In Progress

Record approved language direction, standard output requirements, and high-level primitive type design; clarify initial users and target environments; and design and review remaining syntax, type and control-flow behavior, memory/resource safety, error handling, modules, generics, interoperability, and compatibility policy. The owner-approved decisions are recorded in ADRs 0001, 0002, and 0003. Phase 1 remains in progress until the project owner has approved the remaining architectural decisions.

### Phase 1.1 — Primitive type design — Approved (high-level decisions)

ADR 0003 approves the primitive type aliases and extended integer types, checked integer arithmetic by default, exactness-preserving implicit numeric conversions, numeric literal formats and context-aware typing, IEEE 754 binary32/binary64 with strict semantics by default and explicit fast-math, and `char` as a Unicode scalar value with UTF-8 `string` encoding. Normative details remain open as listed in the language specification. The proposed `i32` and `f64` defaults for uncontextualized numeric literals are not normative requirements.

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

Phase transitions depend on reviewed requirements and owner-approved decisions. The presence of a directory or candidate technology does not mean that phase or feature has been implemented. Phase 1 cannot close until the project owner approves its remaining architectural decisions.
