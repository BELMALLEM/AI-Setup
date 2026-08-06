---
name: generate-tests
description: Generate unit tests following the team conventions (JUnit 5, Given/When/Then, @Nested, should_when_then naming, @DisplayName).
argument-hint: class or method to test (e.g. "OfferService.applyDiscount")
---

# Generate Unit Tests

Generate unit tests for ${input:target:the class or method to test}${selection}.

Follow these conventions strictly:
- **Framework**: JUnit 5 (JUnit 4 + Mockito only if the target project is on the
  legacy stack — check the project's `.github/copilot-instructions.md`).
- **Structure**: `// Given // When // Then` (or `// Arrange // Act // Assert`).
- **Naming**: `should_expectedResult_when_condition`.
- **Grouping**: use `@Nested` classes to group cases of the same method.
- **Display**: annotate every test with `@DisplayName("…")` describing intent.
- **Coverage**: happy path, edge cases, error/exception paths, boundaries.
- **Assertions**: assert on outcomes; avoid asserting mock internals.
