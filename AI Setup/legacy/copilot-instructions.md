# GitHub Copilot Instructions: Application_XXXX

## ⚠️ Legacy stack — do not apply modern-Java defaults
Application_XXXX is the **legacy heavy client** ("client lourd Application_XXXX"). The global
clean-code standards still apply, but the **modern Java 21 / Spring Boot / JUnit 5
conventions do NOT** — use the constraints below instead.

## Tech stack
- **Java 1.8** (no records, no `var`, no switch expressions, no pattern matching).
- **Spring Framework 4.3** (classic Spring, **not** Spring Boot).
- **Oracle** (ojdbc8), Hibernate 3.2.
- **UI**: JSP / PrimeFaces (JSF-era).
- **Build**: Maven, single `Application_XXXX` module; assemblies for APP / WebSphere (WAS).
- **Deployment**: Ansible playbooks under `ansible/`.

## Java guidelines (Java 8)
- Use only Java 8 language features: lambdas, streams, `Optional`, the
  `java.time` API. **Do not** use records, `var`, sealed types, text blocks,
  switch expressions, or pattern matching.
- Prefer explicit generic types over inference where Java 8 requires it.
- Keep to the existing project structure and naming when extending code.

## Testing
- **JUnit 4** (`@Test`, `@Before`, `@RunWith`) with **Mockito**.
- Structure tests `// Given // When // Then`; name methods
  `should_expectedResult_when_condition`; use descriptive `@Test` names.
- (`@Nested` and `@DisplayName` are JUnit 5 only — do not use them here.)

## Spring 4 conventions
- XML or annotation configuration as already used in the module — match the
  existing style; do not introduce Spring Boot auto-configuration.
- Keep layering: Controller/Managed-bean → Service → DAO/Repository.

## UI
- PrimeFaces / JSP: follow existing component and backing-bean patterns.

## Change policy
- Favour **surgical, minimal** edits; extend rather than rewrite. This is a
  legacy codebase — avoid large refactors and keep changes low-risk.
- Do not upgrade libraries or language level as part of unrelated changes.
