---
name: test-guard
description: Reactive quality gate that verifies tests for recently changed code are meaningful, well-named and complete. Use after writing code or tests and before committing.
---

# Test Guard

Review tests covering the **recently changed code** and report gaps.

## Checklist
- **Coverage of behaviour**: happy path, edge cases, error/exception paths, and
  boundary values — not just the trivial case.
- **Structure**: each test follows `// Given // When // Then` (or
  `// Arrange // Act // Assert`).
- **Naming**: methods follow `should_expected_when_condition`.
- **Grouping**: related cases grouped with `@Nested`; each test has a clear
  `@DisplayName("…")`.
- **Assertions**: assert on outcomes, not implementation details; one logical
  assertion focus per test.
- **Isolation**: no order dependence, no shared mutable state, deterministic.
- **No false confidence**: flag tests that assert nothing meaningful or only
  re-assert the mock.

## Output format
List missing or weak tests as `behaviour — why it matters — suggested test`.
End with a one-line verdict: **PASS** or **NEEDS WORK**.
