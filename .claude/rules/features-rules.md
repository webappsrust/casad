# Feature Rules (PART 18–23)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never leak secrets or sensitive message content through notifications, metrics, logs, or backups.
- Never run unbounded scheduled work or fetch arbitrary request-supplied remote URLs.
- Never claim backup or update success without verifying the resulting state.

## CRITICAL - ALWAYS DO

- Implement scheduled work with bounded retries, timeouts, and observable outcomes.
- Protect backup data and provide tested restore workflows.
- Apply configured abuse controls and keep public health/metrics responses free of private data.

## Key rules summary

- Integrate email, notifications, scheduler, GeoIP, metrics, backup/restore, and updates only as specified.
- Document provider and data-source failures and preserve last known good data where required.

For complete details, see AI.md PART 18, 19, 20, 21, 22, 23.
