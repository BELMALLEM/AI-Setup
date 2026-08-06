---
name: 'Clean Code & Architecture (global)'
description: 'Cross-project engineering standards: SOLID, layered architecture, DRY, readability, safe edits. Applies to every project.'
applyTo: '**'
---

# Clean Code & Architecture — Global Standards

These rules apply to **all** projects. Project-specific instructions (in a
repository `.github/` folder) always take precedence when they conflict.
See `karpathy.instructions.md` for how to approach a task before writing code.

## Architecture & Design
- Respect layering: **Controller → Service → Repository**. Controllers never
  call repositories directly. Domain logic lives in services; repositories are
  persistence-only.
- Keep methods small and single-purpose (SRP); apply DRY.
- Favour **Open/Closed**: extend behaviour rather than modifying working code.
- Apply design patterns pragmatically, combining with a functional style when
  it improves clarity.

## Readability & Maintainability
- Prioritise simplicity and readability over cleverness for all new code.
- Use declarative naming for variables, methods and anonymous-function
  parameters. Example: `(value => doSomething(value))` — not `(v => ...)`.
- Reuse existing naming and conventions when updating code, for consistency.
- Write concise, declarative doc comments (JavaDoc / TSDoc) for public members.

## Safe changes
- Prefer **surgical, minimal** edits. Do not refactor unrelated code.
- When behaviour must change, prefer extending over rewriting existing code.
- Avoid Sonar code smells; do not introduce lint or compiler warnings.

## Quality gates
- After generating non-trivial code, run the `/clean-code-guard` skill before
  declaring done.
