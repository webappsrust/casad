# Configuration Rules (PART 5, 6, 12)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never commit runtime-generated configuration or secrets.
- Never silently accept invalid configuration or expose secrets in logs or responses.
- Never change restart-required settings as if they took effect immediately.

## CRITICAL - ALWAYS DO

- Validate configuration and required values before serving requests.
- Apply the documented precedence across defaults, files, environment, and flags.
- Expose supported server settings through the admin interface and document their effects.

## Key rules summary

- Keep user-editable configuration, application data, logs, and backups in their distinct OS locations.
- Use safe defaults and report invalid or unsupported configuration clearly.

For complete details, see AI.md PART 5, 6, 12.
