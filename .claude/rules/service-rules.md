# Service Rules (PART 24, 25)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never run privileged host changes from untrusted input or unrestricted shell commands.
- Never overwrite operator service configuration, user data, or an existing service definition without the specified safe update behavior.
- Never claim platform support without validating that platform's native service manager and lifecycle.
- Never drop privileges before all root-only directory, ownership, and privileged-bind work is complete.

## CRITICAL - ALWAYS DO

- Use the documented privilege transition, identity checks, PID lifecycle, native service management, and graceful shutdown sequence.
- Make install, upgrade, rollback, disable, and removal idempotent; preflight and report blockers before mutation.
- Preserve existing data and user modifications, and keep service actions auditable.

## Key rules summary

- Linux/BSD server support is defined by AI.md and its verified compatibility matrix; unsupported actions return the specified exit code and remedy.
- Service scripts obey the output-stream, usage, LSB/OpenRC status-code, timeout, and cleanup contracts.
- Setup-token rotation stores only a SHA-256 hash and reports success only after the one-time plaintext disclosure succeeds on an interactive TTY.

For complete details, see AI.md PART 24, 25.
