---
name: 'Darwin — Angular UI'
description: 'Angular v20+ conventions for the darwin-ui-v3 front-end and its sub-projects.'
applyTo: 'darwin-ui-v3/**/*.ts'
---

# Darwin — Angular Standards

Stack: **Angular v20+**, Angular Material, TypeScript (strict), ESLint, RxJS.
Sub-projects live under `darwin-ui-v3` (parametrage-remise-offre-ui,
gestion-couts-ui, calend-factu, choix-sessions-ui, comparaison-offres,
miroir-catalogue-ui, admin-ui).

## Language & tooling
- **Strict TypeScript**; respect ESLint. No `any` unless truly unavoidable.
- Favour modern Angular v20+ APIs; **avoid deprecated** methods and patterns.

## State & reactivity
- Use **Signals** for component state and derived values where possible.
- RxJS: prefer **pipeable operators**; avoid nested `subscribe`; use the
  **async pipe** in templates instead of manual subscription/unsubscription.
- Prefer standalone components and the modern control-flow syntax
  (`@if`, `@for`, `@switch`).

## Style
- Declarative naming for variables and callback params:
  `(value => doSomething(value))`, not `(v => ...)`.
- Keep components thin; move logic into services.
- Reuse existing naming and structure of the sub-project when extending code.
