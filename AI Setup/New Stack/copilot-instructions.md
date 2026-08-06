# GitHub Copilot Instructions

## Overview
This project uses:
- Java 21
- Spring Boot
- Spring Data JPA
- Junit 5
- Angular v20+
- Oracle DB

## Guidelines for Copilot

### Java
- Use modern features:
    - Prefer records for immutable data classes.
    - Use var for local inference when it improves readability.
    - Use switch expressions for concise conditional logic.
    - Use pattern matching (instanceof / switch) where appropriate.
- Null-safety:
    - Repositories return Optional<T> for single-entity lookups.
    - Do not return null collections; return empty lists/sets.
- Unit Tests:
    - Follow [//Act //Arrange] or [//Given //When //Then] structures for Tests
    - Use @Nested class when testing multiple cases of the same code
    - Follow should_when_then pattern for naming test methods
    - Use @DisplayName("xxx") to name tests for easy monitoring


### Angular
- Strict TypeScript, ESLint.
- RxJS: prefer pipeable operators; avoid nested subscribe; use async pipe when possible.
- Encourage usage of modern features and methods introduced in Angular v20+
- Avoid using deprecated methods or code writing style according to specified angular version
- Use Signals when possible for cleaner state and variables management


### Architecture & Clean Code
- Follow best practices; avoid Sonar code smells.
- Prioritise simplicity, readability and maintanability for new code
- Controller -> Service -> Repository; controllers never call repositories directly.
- Domain logic stays in services; repositories are persistence-only.
- Keep methods small and single-purpose (SRP); apply DRY.
- Apply patterns pragmatically; combine with functional style when helpful.
- Write declarative JavaDocs for generated methods
- Use declarative naming for anonymous functions' local parameters
  Example: use (value => doSomething(value)) instead of (v => doSomething(v))
- Encourage Open-to-extension/Close-to-modification for new code
- Avoid editing or updating existing code and when needed think of extending it
- Use variables and methods existing naming when updating code for cleaner integrity
