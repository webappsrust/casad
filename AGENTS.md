# Project SPEC

Project: Casad
Role: Efficient loader for AI.md

⚠️ **THIS FILE IS AUTO-LOADED EVERY CONVERSATION. FOLLOW IT EXACTLY.** ⚠️

## Purpose

- `AI.md` is the implementation source of truth; never edit it.
- `IDEA.md` defines this project's product behavior and business logic.
- Follow `SPEC.md` only for project-specific contracts and overrides that AI.md permits.
- For full requirements, read the relevant parts of `AI.md` before changing code.
- Keep implementation, tests, IDEA.md, README.md, and docs synchronized.

## First Turn

1. Read the `.claude/rules/*.md` files relevant to the task.
2. Check current repository state and preserve all existing changes.
3. Verify requirements against the current `AI.md`, `IDEA.md`, and code.
4. Continue implied implementation work without asking whether to proceed.

## Decisions

- Never guess product behavior, security rules, names, or values. Read the specification; ask only when a material decision is unspecified.
- Do not add unrequested features, placeholders, stubs, or unfinished TODO comments.
- Track unfinished project work in `TODO.AI.md`; it describes only unfinished work.
- Record contradictions within `AI.md` only in the parent template-issues file. Do not use it for project implementation gaps.
- AI.md and its permitted project overrides win over global tool instructions when they conflict.

## Before Changes

1. Read the relevant AI.md part and follow its cross-references.
2. Preserve existing behavior while aligning its implementation with the spec.
3. Check the AI.md FINAL CHECKPOINT items relevant to the work.
4. Add tests for behavior changes and verify the complete user-visible flow.
5. Update paired APIs, accessibility, and docs whenever the feature requires them.

## Product Constraints

- Casad is a self-hosted identity and infrastructure platform; use IDEA.md for its product scope.
- Keep the domain directory authoritative for domain identity.
- Do not add public self-registration, generic application organizations, paywalls, or premium tiers.
- Never provide remote shell or unrestricted remote task execution through the companion agent.
- Keep secrets out of logs and responses; validate inputs and enforce authorization server-side.

## Implementation Rules

- Use the required Rust workspace and container-only build workflow from AI.md.
- Keep the server rendered with Askama; pages must be accessible and mobile responsive.
- Use progressive enhancement; JavaScript is only for capabilities HTML and CSS cannot provide.
- Follow AI.md for supported platforms, binaries, configuration, APIs, services, and deployment.
- Do not claim production readiness until the required service, security, and lifecycle workflows exist.

## Verification and Completion

- Run the tests, lint, builds, and documentation checks required by AI.md.
- Fix failures and verify changes against the relevant FINAL CHECKPOINT items.
- A successful build alone does not mean the project is complete.
- Keep README.md and operator/developer docs accurate about implemented behavior.
- Do not report completion while required work, failing checks, or unexplained drift remains.

## Project References

- Product behavior: `IDEA.md`
- Implementation requirements: `AI.md`
- Unfinished implementation tasks: `TODO.AI.md`
- AI.md template issues: `~/Projects/github/claudemgr/TODO.TEMPLATES.md`
- Generated Claude rules: `.claude/rules/`
