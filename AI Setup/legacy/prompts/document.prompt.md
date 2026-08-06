---
name: document
description: Add or improve declarative doc comments (JavaDoc / TSDoc) for public API of the selected code, without changing behaviour.
argument-hint: file or symbol to document
---

# Document Code

Document: **${input:target:file or symbol}**
${selection}

## Rules
- Add concise, **declarative** doc comments to every public class, method, and
  exported symbol that lacks one.
- Match the language convention: JavaDoc (`@param`, `@return`, `@throws`) or
  TSDoc. Keep descriptions accurate to actual behaviour.
- Explain the **why** where non-obvious; do not restate the code.
- **Do not change any behaviour** — comments and doc only.
- Follow the project's instruction files (legacy vs modern stack differ).
