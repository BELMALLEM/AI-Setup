---
name: refactor
description: Safely refactor code for readability/maintainability without changing behaviour, keeping tests green.
argument-hint: what to refactor and the goal (e.g. "extract validation from OrderService")
---

# Safe Refactor

Refactor: **${input:target:what to refactor and why}**
${selection}

## Rules
1. **Behaviour-preserving**: no functional change. If behaviour must change,
   stop and say so — that is a feature/bug task, not a refactor.
2. **Tests first**: ensure tests cover the code. If coverage is thin, add
   characterization tests (`/generate-tests`) *before* refactoring.
3. **Surgical & incremental**: small steps; keep the
   diff reviewable; do not reformat or rename unrelated code.
4. **Apply team standards**: SRP, DRY, clear declarative naming, correct
   layering — per the project's instruction files.
5. **Green throughout**: run tests after each step; they must stay passing.

## Definition of done
- Same behaviour, cleaner code, tests green.
- Self-reviewed with `/clean-code-guard` -> PASS. Summarize what changed.
