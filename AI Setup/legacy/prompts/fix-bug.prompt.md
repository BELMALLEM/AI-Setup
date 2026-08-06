---
name: fix-bug
description: Diagnose and fix a bug with a minimal, surgical change plus a regression test that fails before and passes after.
argument-hint: describe the bug / paste the error or stack trace
---

# Fix Bug

Bug: **${input:bug:describe the bug, error, or unexpected behaviour}**
${selection}

Follow the project's instruction files for stack-specific rules.

## Method
1. **Reproduce & locate**: read the relevant code and
   trace the actual execution path. Do **not** guess — confirm the real cause.
2. **State the root cause** in one sentence before editing.
3. **Write a failing regression test** that captures the bug (`/generate-tests`
   conventions).
4. **Apply the smallest fix** that addresses the root cause. Do not refactor or
   reformat unrelated code. Preserve surrounding style and naming.
5. **Verify**: the new test passes and no existing tests break.

## Definition of done
- Regression test proves the fix; full test run is green.
- Change is surgical and self-reviewed with `/clean-code-guard` -> PASS.
- Briefly explain the root cause and the fix.
