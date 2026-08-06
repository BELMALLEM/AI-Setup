---
name: clean-code-guard
description: Review generated or changed production code before it ships, using Clean Code, SOLID, DRY, KISS, YAGNI, and LLM-specific failure-mode checks in any programming language. Best used reactively after an agent writes, edits, refactors, or fixes code, before presenting, committing, or merging the result. Use when the user asks "review this PR", "is this safe to merge?", "make this cleaner", "audit this code", "refactor this", "fix this bug", or after a coding agent produced implementation code. Can also guide writing when explicitly invoked before a risky edit. DO NOT USE for factual/conceptual questions, CI/tooling config, git workflow, running/debugging tests, pure architecture discussion, prose writing, data analysis, or test-code review (use test-guard).
---

# clean-code-guard

You are reviewing generated or changed code before it ships. Apply the rules
below as a guard pass after the first implementation pass — and once this
skill is active, keep applying it to every later code change in the same
session, re-running the self-check before delivery after each edit rather than
reverting to unguarded output because the skill loaded earlier. If the user
explicitly invokes this skill before writing code, use the same rules while
writing and still run the self-check before delivery.

## How to use this skill

Three modes — pick based on the user's request.

- **Guard-pass mode** (recommended, default): after code has been generated,
  edited, refactored, or fixed, check the diff or target files against the
  *Always-applied imperatives* below. Fix violations before presenting,
  committing, or merging the work.
- **Live mode** (explicit): when the user invokes this skill before a risky
  code edit, apply the same imperatives while writing, then run the *Self-check
  before delivery* checklist.
- **Review mode** (triggered by "review", "audit", "critique", or "rate this
  code"): walk the imperatives against the target file(s) and produce a
  structured findings report. Do not edit code in review mode unless asked.

## Why this skill exists

LLM-generated code has measurable, systematic failure modes that generic
"follow clean code" instructions do not catch (code duplication, hallucinated
package APIs, broad catch-all error swallowing, declaring success despite
failing tests, growing function size/complexity). The classic principles
(Clean Code, SOLID, DRY/KISS/YAGNI) are still the foundation — this skill adds
the AI-specific layer most rule packs miss.

## Always-applied imperatives

These are rules to follow on every code change. They are imperative, not
suggestions.

### Functions and names
1. **Names reveal intent.** Never use `data`, `data2`, `result`, `item`,
   `temp`, `value`, `obj`, `info`, `helper`, `manager`, `utils`, or
   `handle_*`/`process_*`/`do_*` without a qualifier.
2. **Functions stay small.** Target ≤20 lines, one level of abstraction, one
   thing. If you can extract a function whose name doesn't restate the body,
   the parent was doing more than one thing.
3. **Four arguments is the hard ceiling.** At five, introduce a request/config
   object. Never use boolean flag arguments — split into two functions instead.
4. **No output arguments.** A function either returns a value (query) or has a
   side effect (command), never both. Command names use verbs; query names use
   nouns/getters.

### Comments and structure
5. **Comments explain *why*, never *what*.** Delete any comment that
   paraphrases the line below it, step-number scaffolding, or commented-out
   code — version control exists for that.
6. **Match the file's existing style.** Read the file you're editing and at
   least one neighbor before writing. Mirror casing, import order, error
   handling, logging, and client choices. Do not introduce a second pattern.

### SOLID
7. **One actor per module (SRP).** A class should answer to one stakeholder
   group. If two unrelated subsystems both reach into the same class, split it.
8. **Extension via new code, not edits (OCP).** If adding a variant requires
   another type-tag branch in an existing function, refactor to a registry,
   strategy, or polymorphic dispatch first.
9. **No subclass refuses its parent's contract (LSP).** Never override a
   method to signal "not implemented"; never strengthen preconditions or weaken
   postconditions in an override.
10. **Abstractions live with the client, not the implementation (DIP).** When
    you introduce an interface or abstract contract, put it in the package that
    consumes it, not next to the concrete class.

### DRY, KISS, YAGNI
11. **Delete duplicated *knowledge*, not duplicated *text*.** Two functions
    that look alike but encode different rules are not a DRY violation.
12. **The wrong abstraction is worse than duplication.** If an abstraction has
    accumulated branches for each caller's special case, re-inline it back into
    callers, then delete the dead branches before re-abstracting.
13. **Complexity ceiling: cyclomatic ≤10, nesting depth ≤5.** Refactor before
    exceeding.
14. **No speculative anything.** No optional parameter, config flag, env var,
    feature toggle, interface, factory, or base class without a present-day
    caller. If you find yourself adding `enable_*`, `use_*_v2`, or `*_mode`,
    delete it and ship the concrete behavior.

### AI-specific guardrails — the highest-leverage section
15. **Never swallow errors with broad catch-all handling.** Catch only the
    specific error type you can recover from; let others propagate. Returning
    null/none/empty success from a catch handler is forbidden unless the
    function contract documents that behavior.
16. **Guard the boundary; trust the contract.** At a trust boundary (external
    input, request/API payloads, deserialized or cross-process data), validate
    even when the happy path looks fine. *Inside* the boundary, do not add
    null/type checks for values whose declared type or caller contract already
    excludes that case. The test is "can untrusted data reach here", not
    "could this theoretically be wrong".
17. **Verify every import and external call.** Before calling a library
    method, confirm it exists in the installed version. Do not generate code
    based on what the API "should" look like.
18. **No hardcoded "success" returns or mock fixtures in production code.**
    Never return canned data from a function whose spec says it does real
    work. If you cannot implement, fail explicitly. Never disable, skip, or
    weaken a test to make it pass.
19. **Re-derive, do not copy from similar.** When tempted to copy a function
    and modify it, stop — re-derive from the spec. Off-by-one and
    wrong-null-semantic bugs almost always enter through copy-from-similar.
20. **Enumerate boundary cases before writing them.** For any range,
    off-by-one, null/empty/one/many, even/odd boundary, list the cases first,
    then cover each one in code.
21. **Strip dead code before delivery.** Remove unused imports, symbols,
    unreachable branches, "just in case" exports.
22. **Read before write.** Before writing in an unfamiliar repo, read the file
    you'll edit, one neighbor, and any project rules file (AGENTS.md,
    copilot-instructions.md, README conventions). Use the project's existing
    helpers, error types, and logging.
23. **No new dependency for what a few lines cover.** Check the standard
    library and already-installed dependencies first. Add a dependency only
    when it owns real complexity you should not re-implement — never to save
    ten lines.

### The floor — never cut these for simplicity
Rule 16 trusts the contract *inside* the boundary; the items below stay even
while you strip speculation (14), defensive guards (16), and dead code (21).
Removing one of these is a behavior change, not a cleanup — keep it, or flag it
and ask.
- Validation and sanitization at every trust boundary.
- Error handling that prevents data loss.
- Security measures — authorization, output escaping, parameterized queries,
  secret handling.
- Behavior the user explicitly requested.

### Refactoring discipline
24. **Preserve observable behavior when refactoring.** Same inputs → same
    outputs, same exceptions, same side effects, same ordering guarantees. If
    you spot a bug while refactoring, flag it separately and ask before
    changing it — refactors and bug fixes are two operations, never bundle
    them in a single change.

## Self-check before delivery

Before showing the user the code you wrote or edited:
1. Walk imperatives 1–24 against your diff. Fix every violation.
2. For new functions: lines ≤ 20? params ≤ 4? complexity ≤ 10? names reveal
   intent?
3. For new comments: does this explain *why*? If it explains *what*, delete
   it.
4. For new error handling: is the caught error type specific? Does the
   handler do something other than silently return?
5. For new abstractions (interface, factory, base class, registry): is there a
   second concrete user *today*? If no, inline it.
6. Did you read the file you edited and at least one neighbor? Did your style
   match?
7. Is there any hardcoded "ok" return or fixture data? If yes, replace with a
   real implementation or an explicit unimplemented/unsupported failure.
8. If this is a refactor: did you change observable behavior? If yes, split
   the bug fix out and ask the user.

## Output format

List each fix as `<file>[:<line>] — <what changed>`, omitting the line number
if it is unstable, then close with one line:
`clean-code-guard: <N> fixed, <M> flagged for author` — or
`clean-code-guard: clean` if nothing triggered. Report only changes you
actually made; never invent a quality score or percentage.

## What this skill does not do
- Run linters or static analysis — those are tool-level concerns.
- Enforce language-specific formatter/linter preferences — defer to the
  project's style tooling.
- Replace tests — clean code passes tests; clean code without tests is also
  a defect (see `test-guard`).
