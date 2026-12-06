# ADR 0001: Language direction and project constraints

- Status: Accepted
- Date: 2026-12-06
- Decision owner(s): Project owner
- Supersedes: None

## Context

Phase 1 design established the project's initial language identity, goals, source-file convention, header-file constraint, and first supported editor. These owner-approved points guide later specification and architecture work, but do not select compiler technologies or settle detailed language rules.

## Decision

- Seyrix is a native-compiled programming language inspired by C, C++, C#, and Rust.
- All human-written Seyrix source files use `.sey`.
- Mandatory C/C++-style header files are not required.
- Visual Studio Code is the first officially supported editor.
- The language prioritizes simplicity, performance, low-level control, and developer productivity.
- Memory safety is a design objective, but its guarantees have not been finalized.

## Alternatives considered

- A non-native execution model as the primary model was not selected; native compilation is the approved direction.
- Requiring C/C++-style header files was not selected; such files are not mandatory.
- Naming a different first officially supported editor was not selected; Visual Studio Code is first. This does not decide support for other editors later.

The approval establishes these constraints without documenting a broader technical evaluation of the alternatives.

## Consequences

- Future language and toolchain work should be designed for native compilation and low-level control while also serving simplicity and developer productivity.
- The `.sey` extension applies to all human-written Seyrix source.
- Module declarations, imports, interface organization, and related header replacements remain undecided.
- Memory safety remains a goal, not a defined guarantee; safety rules and escape hatches require further owner approval.
- Naming Visual Studio Code as the first officially supported editor does not approve a grammar, language server, debugger, or extension implementation.
- Compiler implementation language, backend, platforms, ABI, runtime, and standard-library architecture remain open.

## Approval and history

Approved by the project owner on 2026-12-06 as part of Phase 1 design direction.
