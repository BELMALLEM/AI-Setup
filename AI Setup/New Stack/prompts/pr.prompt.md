---
name: pr
description: Generate a Conventional Commit message and a structured PR description from the current changes.
argument-hint: optional context (ticket id, extra notes)
---

# Commit & PR

Based on the current diff${selection} ${input:context:optional ticket id or notes}.

## 1. Conventional Commit
Produce a commit message:
```
<type>(<scope>): <short imperative summary>

<body: what changed and why, wrapped ~72 cols>
```
- `type` ∈ feat, fix, refactor, test, docs, chore, perf, build.
- `scope` = affected module/feature.

## 2. PR description
Produce Markdown with:
- **What** — summary of the change.
- **Why** — motivation / ticket reference.
- **How** — key implementation points and any layering/design decisions.
- **Testing** — what was added/run and the result.
- **Risk & rollback** — impact and how to revert if needed.

Base everything strictly on the actual diff — do not invent changes.
