---
name: explain
description: Explain a file, class, or flow for onboarding — what it does, how it fits the architecture, and where the key logic lives.
argument-hint: file, class, or flow to explain
---

# Explain Code

Explain: **${input:target:the file, class, or flow}**
${selection}

Produce a concise onboarding explanation:
1. **Purpose** — what it does, in 1–2 sentences.
2. **Where it fits** — which layer (Controller / Service / Repository / UI) and
   which module/feature it belongs to.
3. **Key logic** — the important methods/branches and why they exist; call out
   non-obvious decisions.
4. **Dependencies** — what it calls and what calls it (collaborators, entities,
   external services).
5. **Gotchas** — edge cases, side effects, or risks to know before changing it.

Keep it accurate — read the code before answering; do not speculate. Reference
specific symbols and line locations.
