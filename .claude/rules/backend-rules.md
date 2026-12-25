# Backend Rules (PART 9, 10, 11, 32)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never interpolate untrusted values into SQL, shell commands, filesystem paths, HTML, or log fields.
- Never store or emit raw passwords, tokens, private keys, or sensitive user data.
- Never expose private directory/Kerberos services or private cluster details publicly.
- Never use destructive schema migrations or make optional dependencies block server startup.

## CRITICAL - ALWAYS DO

- Use parameterized database operations, split server/user storage as specified, and run idempotent schema setup.
- Hash credentials with Argon2id, enforce scoped authorization, CSRF protections, rate limits, and append-only audit records.
- When a required database is unavailable, serve health in maintenance and retry recovery; preserve service when optional dependencies fail.
- Suppress successful health probes from request logs; keep security events and secrets handling in their prescribed formats.

## Key rules summary

- Valkey/Redis supports cache and clustering; local SQLite is the default, with remote driver and mirror rules controlling cluster behavior.
- Tor auto-enables when its binary is found; I2P is always built in and runtime activation follows container/default rules.
- Install the AWS-LC rustls provider once before building HTTP clients; use the pinned webpki root set and prefer `X25519MLKEM768` where supported.
- Keep protocol-compatible Ed25519 keys and AES-GCM payloads stable when replacing crypto implementations.

For complete details, see AI.md PART 9, 10, 11, 32.
