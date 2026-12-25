# Feature Rules (PART 18–23)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never leak message content, credentials, personal data, or private configuration into email, notifications, metrics, logs, or backups.
- Never run unbounded scheduler tasks, fetch arbitrary request-supplied URLs, or block startup on an optional feed/dataset/upstream.
- Never claim backup, restore, update, or delivery success without validating the resulting state.
- Never register datasets or third-party upstreams as critical health dependencies.

## CRITICAL - ALWAYS DO

- Implement email auto-detection and TLS verification, deterministic notifications, and scheduled work with bounded retries and observable status.
- Preserve last known good data on refresh failures; report noncritical data failures without making the app unhealthy.
- Verify backup manifests, encryption, restore safety, checksums, and recovery before reporting success.
- Stage and validate updates, preserve rollback capability, and honor channel/defer policies.

## Key rules summary

- GeoIP, metrics, backup/restore, and update operations follow their exact privacy, retention, failure, and CLI/API contracts.
- The scheduler is in-process; external cron is not used.
- Backup encryption uses the shared AES-256-GCM envelope; unreadable encrypted credentials fail closed.

For complete details, see AI.md PART 18, 19, 20, 21, 22, 23.
