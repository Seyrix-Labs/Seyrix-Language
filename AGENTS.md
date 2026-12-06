# Engineering instructions for agents

These instructions apply to work throughout the Seyrix repository.

## Project boundaries

- Preserve existing files and the `__extension/` and `__language/` directory names.
- Keep all human-written Seyrix source files in `.sey` files. This does not prescribe the implementation language for the compiler itself.
- Do not make a compiler, lexer, parser, type system, runtime, standard library, or language semantics decision without project-owner direction.
- Treat technology and architecture items identified as proposals in the README and architecture overview as undecided. Do not infer approval from their presence in a candidate list.
- Keep Phase 0 documentation and editor recognition separate from language implementation.
- Record significant approved architectural choices in `__language/docs/decisions/` with context, alternatives, consequences, and status.

## Engineering practice

- Prioritize correctness, maintainability, security, and measured performance.
- Keep future compiler components modular and testable; avoid premature abstractions and optimizations.
- Do not claim functionality, compatibility, or performance that has not been verified. Do not invent benchmark results.
- Add only dependencies needed for an approved implementation direction.
- Preserve user files and limit changes to the Seyrix project unless the owner explicitly asks otherwise.
- Do not install system packages, publish packages/extensions/repositories, or create Git commits without explicit owner approval.
- Do not alter kernel, firmware, GPU power-management, thermal-protection, or unrelated system settings.
- For any later validation, report exactly what was checked and the result. Do not describe an unrun check as passing.

## Language design authority

The established project decisions and candidate proposals are listed in the root README. Owner-approved requirements in the specification are authoritative within their stated scope; its outline and unresolved questions are non-normative. Significant decisions about syntax, semantics, safety guarantees, ABI, targets, or toolchain require project-owner agreement before they are treated as final.
