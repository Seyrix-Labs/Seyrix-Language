# ADR 0002: Standard output forms and behavior

- Status: Accepted
- Date: 2026-12-06
- Decision owner(s): Project owner
- Supersedes: None

## Context

The language needs an agreed standard output surface for examples and future specification work. The project owner approved the following forms and required behavior while leaving format validation and several string details unresolved.

## Decision

The approved forms are:

```csharp
string name = "Andrej";
int age = 18;

print("Hello, %s", name);
println("Age: %d", age);
printf($"Hello, {name}");
```

- `print()` supports C-style format specifiers and does not automatically append a newline.
- `println()` supports C-style format specifiers and automatically appends a newline.
- `printf()` supports `$"..."` string interpolation and does not automatically append a newline.
- Standard backslash escape sequences must be supported, including `\n`, `\t`, `\r`, `\\`, and escaped quotation marks such as `\"`.
- `Console.WriteLine()` is not the intended standard output API.

This decision covers the output forms and behavior above. The example declarations do not approve general declaration, type, or initialization syntax.

## Alternatives considered

- `Console.WriteLine()` as the intended standard output API was explicitly not selected.
- The approved surface uses distinct calls for C-style formatting and interpolation, and for output with and without a newline. This ADR does not choose additional output APIs or formatting modes.

## Consequences

- Specification examples may use the approved calls with the stated newline behavior.
- The complete escape-sequence set and precise string literal rules require further specification.
- At the time this ADR was accepted, compile-time format validation, exact supported format specifiers, Unicode encoding, interpolation formatting rules, and standard prelude behavior remained unresolved. ADR 0003 later approved UTF-8 as the encoding for `string`; the other listed details remain unresolved.
- This decision does not settle the implementation or library boundaries behind the output calls.

## Approval and history

Approved by the project owner on 2026-12-06 as part of Phase 1 language design.
