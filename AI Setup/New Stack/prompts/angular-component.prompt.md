---
name: angular-component
description: Create a modern Angular v20+ standalone component using Signals, modern control flow, and RxJS best practices.
argument-hint: component name and purpose (e.g. "offer-list showing active offers")
---

# New Angular Component

Create: **${input:component:component name and purpose}**.

Only for the Angular front-end (e.g. `darwin-ui-v3`). Follow the project's
`angular.instructions.md`.

## Requirements
- **Standalone** component; modern control flow (`@if`, `@for`, `@switch`).
- **Signals** for state and derived values (`signal`, `computed`, `input()`,
  `output()`); avoid manual change detection.
- **RxJS**: pipeable operators, `async` pipe in the template, no nested
  `subscribe`, no manual unsubscribe where the async pipe suffices.
- **Strict TypeScript**, ESLint-clean, no `any`.
- Keep the component thin — put logic in a service; declarative naming for
  callback params (`(value => ...)`).

## Deliverables
- Component `.ts`, template, and styles matching the sub-project's structure.
- A minimal spec covering rendering and key interactions.
- Self-review against `/clean-code-guard`.
