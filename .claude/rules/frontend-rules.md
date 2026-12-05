# Frontend Rules (PART 16, 17)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never use client-side rendering for core pages or require JavaScript for basic workflows.
- Never put inline CSS, style blocks, or inline event handlers in templates.
- Never expose admin capabilities based only on hidden UI controls.

## CRITICAL - ALWAYS DO

- Render HTML on the server; use progressive enhancement and mobile-first responsive layouts.
- Support dark, light, and system themes with design tokens and accessible contrast.
- Pair every browser-facing capability with a working API and authorized server-rendered workflow.

## Key rules summary

- Use semantic HTML, keyboard navigation, minimum touch targets, and distinct loading/empty/error/success states.
- Use native forms and browser controls before JavaScript enhancements.

For complete details, see AI.md PART 16, 17.
