---
name: review
description: Run a full quality-gate review on the current changes using the guard skills, before commit or PR.
---

# Review Changes

Review the current diff / recently changed code${selection}.

Run the quality gate and consolidate the findings:
1. `/clean-code-guard` — naming, SRP, DRY, layering, null-safety, dead code.

## Output
- Group findings by file, each as `file:line — problem — minimal fix`.
- Then propose the concrete edits (do not apply until I confirm).
- End with an overall verdict: **PASS** or **NEEDS WORK**, and the top 3
  things to fix first.
