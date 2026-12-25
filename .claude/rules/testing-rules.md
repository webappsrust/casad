# Testing Rules (PART 29, 30, 31)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never treat compilation or unit tests alone as proof that the application is complete.
- Never place test databases, logs, generated files, or other runtime output in the checkout.
- Never claim a skipped check passed; report skips and enforce opt-in `REQUIRE_*` checks.
- Never ship untranslated interface strings, inaccessible controls, or stale operator documentation.

## CRITICAL - ALWAYS DO

- Follow the required test tiers, supported OS/platform matrices, binary behavior, route/API, browser, security, and documentation checks.
- Run builds/tests in the specified Docker or VM isolation and use project-scoped temporary artifacts.
- Keep MkDocs/ReadTheDocs, API reference, CLI help, configuration, security, and integration docs accurate to actual behavior.
- Embed and validate translation resources for every binary; preserve English fallback, locale parity, RTL, and accessibility requirements.

## Key rules summary

- Rust unit tests live with modules; executable integration tests live under `tests/`.
- Server-rendered pages and no-JavaScript workflows require browser-level verification in addition to API checks.
- `tests/run_tests.sh` runs only Docker checks; Incus, VM, and browser E2E scripts are separate explicit runs.
- E2E coverage is on demand and spans SSR, no-JavaScript, and full-JavaScript tiers; it is not part of the commit gate.

For complete details, see AI.md PART 29, 30, 31.
