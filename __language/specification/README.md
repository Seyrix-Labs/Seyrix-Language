# Seyrix language specification outline

## Status and authority

This file is a non-normative outline of topics for future language design. It defines no grammar, keywords, syntax, semantics, diagnostics, ABI, or compatibility guarantees. The `.sey` extension and other established project decisions are recorded in the root README. All language rules remain subject to project-owner agreement.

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

## Open design questions

- Which platforms, architectures, and ABIs are initial targets?
- What syntax and semantic model best meet the project objectives?
- What safety guarantees are mandatory, and how can explicit low-level operations be expressed?
- What memory, resource, and error-handling models should the language provide?
- How should modules, generics, compile-time behavior, and interoperability work?
- Which implementation and backend technologies should be selected, and what evidence should inform that choice?
- Which language and editor compatibility policies should govern future releases?

Questions are prompts for design work, not implied decisions.
