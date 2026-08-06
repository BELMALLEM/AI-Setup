# Legacy — Copilot Configuration

GitHub Copilot customization for **Application_XXXX**, the legacy heavy
client ("client lourd").

## Why this exists

Application_XXXX is stuck on Java 8 and classic Spring 4 for good reasons
(runtime constraints, WebSphere deployment, no appetite for a risky
migration), but Copilot's default behavior is tuned for modern Java. Left
unguided, it will happily suggest records, `var`, switch expressions, or
Spring Boot patterns that simply do not compile or do not fit this project.

The files in this folder pin Copilot to the **actual constraints of this
codebase**: exact language level, framework version, testing framework, and
a strict "minimal, surgical change" policy appropriate for legacy code where
large refactors are risky. They also package the team's routine workflows
(reviewing a PR, fixing a bug, writing tests, documenting code, …) as
reusable prompts, and encode quality checks (clean code, docs, tests) as
skills Copilot applies automatically after writing or changing code.

## Tech stack

- Java 1.8 (no records, `var`, switch expressions, or pattern matching)
- Spring Framework 4.3 (classic Spring, **not** Spring Boot)
- Oracle (ojdbc8), Hibernate 3.2
- JSP / PrimeFaces UI (JSF-era)
- Maven build, Ansible deployment

> ⚠️ Modern Java 21 / Spring Boot / JUnit 5 conventions from the
> [New Stack](../New%20Stack) folder do **not** apply here.

## How Copilot picks these up

These are standard **GitHub Copilot repository customization** files, not a
VS Code–specific mechanism — they work the same way in any Copilot surface
that supports repository customization (GitHub.com, GitHub CLI, Visual
Studio, JetBrains IDEs, VS Code). See GitHub's documentation on
[repository custom instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions),
[prompt files](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/prompt-files),
and [agent skills](https://docs.github.com/en/copilot/how-tos/agents/copilot-coding-agent/extending-copilot-coding-agent-with-skills).

## Contents

| File / folder | Description |
|---|---|
| [copilot-instructions.md](copilot-instructions.md) | Root instructions applied to every Copilot request: tech stack constraints, Java 8 guidelines, JUnit 4 + Mockito testing style, Spring 4 conventions, and a minimal-change policy. |
| [instructions/clean-code.instructions.md](instructions/clean-code.instructions.md) | Clean code / SOLID / DRY rules scoped via `applyTo`. |
| [instructions/karpathy.instructions.md](instructions/karpathy.instructions.md) | Additional style/quality guidance. |
| [prompts/](prompts) | Slash-command prompts: document, explain, fix-bug, generate-tests, new-feature, pr, refactor, review. |
| [skills/clean-code-guard/SKILL.md](skills/clean-code-guard/SKILL.md) | Reactive skill reviewing generated/changed code against Clean Code, SOLID, DRY, KISS, YAGNI. |
| [skills/docs-guard/SKILL.md](skills/docs-guard/SKILL.md) | Reactive skill ensuring documentation stays accurate and up to date. |
| [skills/test-guard/SKILL.md](skills/test-guard/SKILL.md) | Reactive skill validating test quality and coverage for changed code. |

## Key rules to remember

- Favour **surgical, minimal** edits — extend rather than rewrite.
- Do not upgrade libraries or language level as part of unrelated changes.
- Tests use JUnit 4 (`@Test`, `@Before`, `@RunWith`) with Mockito; no
  `@Nested` / `@DisplayName` (JUnit 5 only).
- Keep layering: Controller/Managed-bean → Service → DAO/Repository.
