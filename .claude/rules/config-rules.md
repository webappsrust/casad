# Configuration Rules (PART 5, 6, 12)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never commit runtime-generated configuration, secrets, or credentials.
- Never log secret values or silently discard invalid configuration.
- Never make restart-required settings appear active before their documented transition.
- Never stop startup for an invalid setting or parse failure when the specification requires fallback and degraded operation.

## CRITICAL - ALWAYS DO

- Apply defaults, files, environment overrides, and CLI flags in the exact precedence specified for that setting.
- Validate and normalize values, report the source/key without exposing values, and retain the last known-good configuration where required.
- Keep config, data, cache, logs, database, and backup paths distinct and apply restrictive permissions to sensitive files.
- Expose supported settings through the documented admin workflow and explain restart behavior.

## Key rules summary

- Boolean values use the complete truthy/falsy set defined in AI.md; malformed values fall back safely.
- File layers merge according to their map/list and provider-list rules; `secrets.yml` cannot override module-owned non-secret settings.
- Randomness uses `rand` `SysRng` with the required `sys_rng` feature; never replace it with an insecure fallback.
- Keep encrypted settings in the `enc:v1:` AES-256-GCM format and migrate plaintext inputs atomically to `secrets.yml`.

For complete details, see AI.md PART 5, 6, 12.
