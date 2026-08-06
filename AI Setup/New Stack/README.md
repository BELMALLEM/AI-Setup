# New Stack — Copilot Configuration

GitHub Copilot customization for the **modern** project stack: Java 21 /
Spring Boot backend with an Angular v20+ frontend.

## Why this exists

This is the greenfield/modernized stack, so unlike the [legacy](../legacy)
client, the goal here is the opposite: push Copilot to actually **use**
modern language and framework features (records, `var`, switch expressions,
pattern matching, Signals, RxJS pipeable operators) instead of falling back
to outdated patterns out of habit, while still enforcing clean architecture
(Controller → Service → Repository), null-safety, and modern testing style
(JUnit 5, `@Nested`, `@DisplayName`).

The folder also adds a custom **chat mode** ("Dev+") on top of the usual
instructions/prompts/skills: a craftmanship-oriented developer persona that
first detects which part of the stack a request concerns (backend
language/framework, frontend framework, real-time notifications, database)
and answers only in the matching section, keeping responses focused instead
of dumping generic advice.

## Tech stack

- Java 21, Spring Boot, Spring Data JPA, JUnit 5
- Angular v20+ (strict TypeScript, RxJS, Signals)
- Oracle DB

> ⚠️ These modern conventions do **not** apply to the
> [legacy](../legacy) heavy client, which targets Java 8 / Spring 4.

## How Copilot picks these up

These are standard **GitHub Copilot repository customization** files, not a
VS Code–specific mechanism — they work the same way in any Copilot surface
that supports repository customization (GitHub.com, GitHub CLI, Visual
Studio, JetBrains IDEs, VS Code). See GitHub's documentation on
[repository custom instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions),
[prompt files](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/prompt-files),
and [agent skills](https://docs.github.com/en/copilot/how-tos/agents/copilot-coding-agent/extending-copilot-coding-agent-with-skills).
Custom chat modes are a chat-mode-file feature that some Copilot surfaces
(such as VS Code) support for selecting a specialized assistant persona.

## Contents

| File / folder | Description |
|---|---|
| [copilot-instructions.md](copilot-instructions.md) | Root instructions applied to every Copilot request: modern Java features (records, `var`, switch expressions, pattern matching), null-safety, JUnit 5 test style, Angular/RxJS/Signals guidance, and clean architecture rules. |
| [chatmodes/dev+.chatmode.md](chatmodes/dev+.chatmode.md) | "Dev+" custom chat mode — a craftmanship-focused developer profile that routes requests to the right section (Backend: Java/Spring, PHP, generic; Frontend: Angular, React, Vue, generic; real-time notifications; databases: SQL, HQL, Liquibase). |
| [instructions/angular.instructions.md](instructions/angular.instructions.md) | Angular-specific conventions, scoped via `applyTo`. |
| [instructions/java.instructions.md](instructions/java.instructions.md) | Java-specific conventions, scoped via `applyTo`. |
| [instructions/clean-code.instructions.md](instructions/clean-code.instructions.md) | Clean code / SOLID / DRY rules. |
| [instructions/karpathy.instructions.md](instructions/karpathy.instructions.md) | Additional style/quality guidance. |
| [prompts/](prompts) | Slash-command prompts: angular-component, document, explain, fix-bug, generate-tests, new-feature, pr, refactor, review. |
| [skills/clean-code-guard/SKILL.md](skills/clean-code-guard/SKILL.md) | Reactive skill reviewing generated/changed code against Clean Code, SOLID, DRY, KISS, YAGNI. |
| [skills/docs-guard/SKILL.md](skills/docs-guard/SKILL.md) | Reactive skill ensuring documentation stays accurate and up to date. |
| [skills/test-guard/SKILL.md](skills/test-guard/SKILL.md) | Reactive skill validating test quality and coverage for changed code. |

## Key rules to remember

- Java: prefer records, `var`, switch expressions, and pattern matching where
  appropriate; repositories return `Optional<T>` and never null collections.
- Tests: Given/When/Then or Arrange/Act structure, `@Nested` for grouped
  cases, `should_when_then` naming, `@DisplayName` for readability.
- Angular: strict TypeScript, ESLint, pipeable RxJS operators, async pipe,
  Signals for state management, no deprecated APIs.
- Architecture: Controller → Service → Repository; domain logic in services;
  keep methods small (SRP), apply DRY, prefer extension over modification.
