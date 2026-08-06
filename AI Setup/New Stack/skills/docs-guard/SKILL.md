---
name: docs-guard
description: Reactive quality gate that checks documentation and doc-comments for recently changed public code are present, accurate and declarative. Use before committing.
---

# Docs Guard

Review documentation for the **recently changed code**.

## Checklist
- **Public API**: every new/changed public method, class, or exported symbol
  has a concise declarative doc comment (JavaDoc / TSDoc).
- **Accuracy**: comments match the actual behaviour, params, return, thrown
  exceptions — no stale or copy-pasted descriptions.
- **Value, not noise**: no comments that merely restate the code; explain the
  *why* where non-obvious.
- **Signatures**: `@param` / `@return` / `@throws` present and correct where the
  language convention expects them.
- **Project docs**: if behaviour or setup changed, flag any README / usage doc
  that is now out of date.

## Output format
List each gap as `symbol/file — missing or inaccurate doc — suggested text`.
End with a one-line verdict: **PASS** or **NEEDS WORK**.
