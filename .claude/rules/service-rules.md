# Service Rules (PART 24, 25)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never perform privileged host changes from untrusted input or unrestricted shell commands.
- Never overwrite operator service configuration or data during install, update, or repair.
- Never claim platform support without validating the platform-specific service behavior.

## CRITICAL - ALWAYS DO

- Use the documented privilege transition and native service-manager integration.
- Make installation, upgrade, rollback, and removal idempotent and auditable.
- Preflight prerequisites and report unsupported capabilities before changing the host.

## Key rules summary

- Preserve user changes and service data; require confirmation for destructive migration or replacement.
- Track supported OS behavior in a verified compatibility matrix.

For complete details, see AI.md PART 24, 25.
