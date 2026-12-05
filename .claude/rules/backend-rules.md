# Backend Rules (PART 9, 10, 11, 32)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never interpolate untrusted input into SQL, shell commands, paths, or HTML.
- Never store raw passwords, tokens, or private keys.
- Never expose internal directory protocols or private node addresses publicly.

## CRITICAL - ALWAYS DO

- Use parameterized queries, transactions, bounded inputs, and explicit error handling.
- Apply authentication, authorization, rate limits, and audit logging at the backend boundary.
- Keep overlay services optional and ensure core server behavior works without them.

## Key rules summary

- Use the specified database defaults and schema lifecycle; do not perform destructive migrations.
- Hash credentials and keep all security-sensitive state scoped and auditable.

For complete details, see AI.md PART 9, 10, 11, 32.
