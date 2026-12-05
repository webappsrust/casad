# Project Rules (PART 2, 3, 4)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never change the MIT project license or third-party notices without reviewing license obligations.
- Never hardcode project identity values when IDEA.md or the remote provides them.
- Never store runtime configuration, data, logs, or build artifacts in the source tree.

## CRITICAL - ALWAYS DO

- Resolve project variables from IDEA.md first, then the remote, then the path.
- Keep server outputs Linux/BSD-only and CLI/agent outputs within the Part 33 matrix, subject to SPEC.md.
- Use OS-specific paths and stable `internal_name` for persisted data and service identifiers.

## Key rules summary

- Casad is MIT licensed. Preserve required third-party notices in LICENSE.md.
- Runtime files belong in OS paths or the project-scoped temp root during development.

For complete details, see AI.md PART 2, 3, 4.
