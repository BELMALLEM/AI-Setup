# AI Setup

This repository is a personal library of **GitHub Copilot customizations** —
custom instructions, reusable prompts, agent skills, and a custom chat mode —
built to make Copilot behave consistently and correctly across two very
different codebases maintained by the same team: a legacy application and a
modern one.

## The idea behind this setup

Out of the box, Copilot has no knowledge of a project's conventions, tech
stack constraints, or team standards, and it defaults to generic,
"modern-by-default" suggestions. That becomes a real problem when the same
person works on both a Java 8 / Spring 4 legacy system and a Java 21 /
Spring Boot / Angular system: a suggestion that is idiomatic for one is
wrong for the other (e.g. suggesting Java records or `var` in a codebase
that must stay on Java 8).

This setup solves that by externalizing rules and workflows into files that
Copilot reads and applies automatically, so that:

- Copilot **knows the tech stack and constraints** of the project it is
  working in (language version, frameworks, testing style, architecture
  layering) instead of guessing.
- Common workflows (documenting code, explaining code, fixing a bug, writing
  tests, starting a new feature, preparing a PR, refactoring, reviewing) are
  turned into **repeatable, reusable prompts** instead of being re-explained
  in every chat session.
- Quality gates (clean code, documentation accuracy, test quality) are
  encoded as **agent skills** that Copilot can invoke reactively after it
  generates or changes code, instead of relying on the developer to
  remember to ask for a review.
- The two stacks are kept **strictly separated**, so instructions written
  for the modern stack (e.g. "prefer records and `var`") never leak into the
  legacy stack, and vice versa.

## Folder structure

| Folder | Purpose |
|---|---|
| [legacy/](legacy) | Customization for the **legacy** codebase (Java 8 / Spring 4 heavy client). |
| [New Stack/](New%20Stack) | Customization for the **modern** codebase (Java 21 / Spring Boot + Angular v20+). |

Each folder is self-contained; see its own README for details specific to
that stack:
- [legacy/README.md](legacy/README.md)
- [New Stack/README.md](New%20Stack/README.md)

## What these files actually are (this is not a VS Code–only feature)

Everything here follows GitHub's official **Copilot customization**
conventions: plain Markdown files with a small front-matter header. These are
not a VS Code feature — they are part of the GitHub Copilot platform itself,
and are recognized by any Copilot surface that supports repository
customization (GitHub.com, the GitHub CLI, Visual Studio, JetBrains IDEs, and
VS Code alike):

- **`copilot-instructions.md`** — a single root-level file per project,
  automatically added to the context of every Copilot Chat/agent request in
  that project. Documented by GitHub under
  ["Adding repository custom instructions for GitHub Copilot"](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions).
- **`instructions/*.instructions.md`** — additional, narrower instruction
  files that apply only to matching files via an `applyTo` glob pattern in
  their front matter (path-scoped custom instructions).
- **`prompts/*.prompt.md`** — reusable prompt files that codify a specific,
  recurring task (e.g. "generate tests", "review this PR") so it can be
  replayed on demand as a slash command. See GitHub's
  ["Prompt files"](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/prompt-files) documentation.
- **`skills/**/SKILL.md`** — Copilot **agent skills**: self-contained
  capabilities with their own instructions and trigger conditions, which
  Copilot can decide to invoke on its own when the situation matches (for
  example, automatically reviewing generated code for clean-code
  violations). See GitHub's
  ["Extending Copilot coding agent with custom instructions and skills"](https://docs.github.com/en/copilot/how-tos/agents/copilot-coding-agent/extending-copilot-coding-agent-with-skills).
- **`chatmodes/*.chatmode.md`** (New Stack only) — a custom chat mode that
  defines a specialized assistant persona with its own scope and behavior,
  selectable when starting a chat session.

## Usage

Work from the folder matching the codebase you're in. Do not mix them: the
legacy folder intentionally relaxes modern-Java rules that the New Stack
folder enforces, and applying both at once would produce contradictory
guidance.
