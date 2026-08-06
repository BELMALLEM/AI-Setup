---
name: new-feature
description: Scaffold a new feature end-to-end respecting layered architecture (Controller → Service → Repository) and the project's stack conventions.
argument-hint: what the feature does (e.g. "list active offers for a customer")
---

# New Feature

Implement: **${input:feature:describe the feature}**.

Follow the project's `.github/copilot-instructions.md` and scoped
`*.instructions.md` for the exact stack (do not assume Java version or framework
— read them first).

## Steps
1. **Understand first**: restate the goal, then read the
   relevant existing entities, services, and controllers so the new code matches
   current patterns and naming. Verify assumptions before writing code.
2. **Design the slice** across layers:
   - **Repository**: persistence only; single-entity lookups return `Optional<T>`;
     never return null collections.
   - **Service**: all domain logic and transactions here.
   - **Controller**: thin; delegates to the service; never touches repositories.
   - **DTO / model**: use the immutable style the project supports.
3. **Implement** with minimal, surgical changes — extend existing code rather
   than rewriting it. Reuse existing naming conventions.
4. **Tests**: add unit tests via `/generate-tests` (happy path, edges, errors).
5. **Docs**: add concise doc comments on new public members.

## Definition of done
- Layering respected, build compiles, tests pass.
- Self-reviewed with `/clean-code-guard` → PASS.
- Summarize the files changed and why.
