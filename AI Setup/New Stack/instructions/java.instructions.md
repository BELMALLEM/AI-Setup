---
name: 'Darwin — Java / Spring Boot'
description: 'Java 21 + Spring Boot 3 conventions for the Darwin back-office and shared modules.'
applyTo: '**/*.java'
---

# Darwin — Java Standards

Stack: **Java 21**, **Spring Boot 3.4**, Spring Cloud, Spring Data JPA,
JUnit 5, Oracle (ojdbc). Maven multi-module (`modules`, `api`, `ui` profiles).

## Modern Java
- Prefer **records** for immutable data carriers (DTOs, value objects).
- Use `var` for local inference when it improves readability.
- Use **switch expressions** and **pattern matching** (`instanceof` / `switch`)
  for concise conditional logic.
- Prefer `Stream`/`Optional` pipelines over manual loops when clearer.

## Null-safety
- Repositories return `Optional<T>` for single-entity lookups.
- Never return null collections — return empty `List`/`Set`.

## Spring conventions
- Layering: `@RestController` → `@Service` → `@Repository`. Controllers never
  inject or call repositories directly.
- Constructor injection only (no field injection).
- Keep transactions in the service layer (`@Transactional`).
- Use `springdoc-openapi` annotations for public REST endpoints.

## Testing (JUnit 5)
- Structure: `// Given // When // Then` (or `// Arrange // Act // Assert`).
- Name methods `should_expectedResult_when_condition`.
- Group cases of the same unit with `@Nested`; annotate every test with
  `@DisplayName("…")`.
- Mock collaborators with Mockito; assert on outcomes, not mock internals.

## Quality
- No Sonar smells, compiler or lint warnings. Keep methods small (SRP), DRY.
- Extend rather than rewrite existing working code.
