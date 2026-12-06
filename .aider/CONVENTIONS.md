# Project Conventions (Auto-generated from AI.md)

# AI Rules (PART 0, 1)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never edit `AI.md`; it is read-only and authoritative for implementation.
- Never guess product behavior, values, or security rules; read the relevant PART and ask only when it leaves a product decision unresolved.
- Never rush past cross-references, leave defects only in chat, or claim completion from a successful build alone.
- Never add unrequested features, stubs, placeholders, or unfinished TODO comments.

## CRITICAL - ALWAYS DO

- Follow `SPEC.md` only where it explicitly overrides `AI.md`; keep IDEA.md as the product definition and correct it when it conflicts with AI.md.
- Read the applicable PART before work, preserve existing behavior while aligning implementation, and verify the complete user-visible flow.
- Keep code, tests, IDEA.md, README, API descriptions, and docs synchronized.

## Key rules summary

- Track unfinished product implementation in `TODO.AI.md`; record only contradictions within AI.md in the designated template-issues file.
- Forms and workflows must be complete, secure, and tested; successful compilation is not the definition of done.

For complete details, see AI.md PART 0, 1.

# API Rules (PART 13, 14, 15)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never invent routes, methods, aliases, payload fields, or error codes outside the defined contracts.
- Never leak credentials in URLs, return private health data, or let browser and API authorization differ.
- Never omit HEAD behavior for GET routes or permit a HEAD request to mutate state.
- Never claim TLS, ACME, OpenAPI, GraphQL, or protocol support that is not implemented and verified.

## CRITICAL - ALWAYS DO

- Match the IDEA.md route inventory and AI.md method, versioning, auth, status, envelope, and negotiation rules.
- Validate and bound all request input; return the standard error shape and request identifier.
- Keep health structure and field order canonical, public-safe, and synchronized with its server-rendered page.
- Enforce certificate, TLS, redirect, proxy-trust, and secure-cookie behavior as specified.

## Key rules summary

- Only explicitly specified unversioned standard-protocol endpoints are unversioned; ordinary APIs use the configured API version.
- API behavior must work independently and user-facing capabilities must have a paired authorized browser workflow.

For complete details, see AI.md PART 13, 14, 15.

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

For complete details, see AI.md PART 9, 10, 11, 32.

# Binary Rules (PART 7, 8, 33)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never build or execute Rust binaries on the host; use the specified isolated toolchain.
- Never hand-roll primary argument parsing or alter the prescribed server command/flag set.
- Never make the CLI or agent a domain authentication provider; never give the agent remote shell or arbitrary task execution.
- Never print tokens, credentials, or private data, including in debug/status output.

## CRITICAL - ALWAYS DO

- Use Clap derive, actual executable names for display, and stable project identifiers for paths and User-Agent values.
- Honor `NO_COLOR`, TTY and `TERM=dumb` rules, stdout/stderr contracts, and documented exit codes in every binary.
- Implement the client as required and the agent only for projects whose product requires it; support the exact platform matrices.
- Keep `--status` local-only: query health/SCM as specified and never contact the release service.

## Key rules summary

- The server builds/releases on Linux and BSD per SPEC.md; client and agent target the Part 33 matrix.
- The client handles token precedence, secure credential files, revoked credentials, cluster failover, and server-following updates.

For complete details, see AI.md PART 7, 8, 33.

# CI/CD Rules (PART 28)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never use Dependabot or unpinned third-party actions; never loosen workflow permissions or expose write secrets to untrusted PR code.
- Never allow secret-scan, vulnerability, or workflow-policy failures to pass silently.
- Never claim completion before checking the actual provider CI run after a push.
- Never trigger release publishing without the required branch/tag and integrity preflight.

## CRITICAL - ALWAYS DO

- Ship all required provider workflows with equivalent build, test, security, release, and toolchain checks.
- Use Renovate, least-privilege permissions, immutable action pins, safe checkout behavior, and clear failure messages.
- Run workflow validation and security policy checks when provider files change.
- After pushing, inspect CI, fix failures, and verify the resulting run before reporting completion.

## Key rules summary

- GitHub is the detected remote provider, while GitLab, Gitea, Forgejo, and Jenkins files remain required.
- Release artifacts need checksums, release notes, SBOM, and supported provenance/attestation; never fake signing or attestations.

For complete details, see AI.md PART 28.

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

For complete details, see AI.md PART 5, 6, 12.

# Docker Rules (PART 27)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never put runtime data, volumes, test artifacts, credentials, or generated secrets in an image layer or source checkout.
- Never publish a raw protocol port through a random remap or HTTP reverse proxy; publish it only according to its protocol contract.
- Never rely on an external entrypoint script for application initialization that belongs in the binary.
- Never treat container build success as proof of runtime health or security.

## CRITICAL - ALWAYS DO

- Follow the specified multi-stage image, pinned base, OCI metadata, binary paths, rootfs overlay, user, and health check.
- Keep production, all-in-one, development, and test compose topologies separate with the exact mounts, ports, and resource boundaries.
- Persist configuration and data only through the named volumes and use application-container defaults when appropriate.
- Verify container startup, health, signal shutdown, and volume behavior in the required isolated tests.

## Key rules summary

- Container raw-port mapping preserves the configured host port; internal app HTTP uses the fixed container port specified by AI.md.
- The app initializes itself; overlays contain only build-time service configuration and required support files.

For complete details, see AI.md PART 27.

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

For complete details, see AI.md PART 18, 19, 20, 21, 22, 23.

# Frontend Rules (PART 16, 17)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never make JavaScript necessary for basic workflows; use server-rendered HTML and progressive enhancement.
- Never add inline CSS, inline scripts, inline event handlers, or page-specific lookalikes of shared components.
- Never authorize through hidden controls or render untrusted HTML/Markdown without the specified sanitization.
- Never force `/server/*` card layouts onto the homepage/tool or other page classes.

## CRITICAL - ALWAYS DO

- Model undefined UI details on the closest named AI.md pattern and existing project page; ask only unresolved product questions.
- Use mobile-first responsive layouts, accessible semantic HTML, keyboard support, WCAG AA contrast, themes, and project translation keys.
- Pair user-facing API functionality with an authorized server-rendered page; use native GET/POST forms that work without JavaScript.
- Apply the single in-flight form guard: identical submissions during processing receive the same response; no hidden `submit_id` is used.

## Key rules summary

- The homepage may be the tool itself and render its form/results directly. `/server/*` pages use the public page shell.
- Reuse shared search/results/pagination/stats/tags/progress components and the common CSS/component system.
- POST/GET forms submit once; `app.js` supplies the current accessible busy state until browser-native submission styling exists.

For complete details, see AI.md PART 16, 17.

# Makefile Rules (PART 26)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never add targets beyond the six defined targets or make CI call Makefile targets.
- Never run Cargo on the host or place build/release output in the source tree.
- Never let `clean` delete paths outside the prescribed project Rust output directories.
- Never bypass shell/toolchain safety checks or hide a child command's actual exit status.

## CRITICAL - ALWAYS DO

- Provide exactly `build`, `test`, `release`, `docker`, `clean`, and `help` with their specified responsibilities.
- Resolve project identity from IDEA.md and use `$PROJECT_TMP_DIR/rust/{bin,release}` plus shared project-scoped caches.
- Use the maintained Docker Rust toolchain and prescribed targets, resources, and timeout bounds.
- Keep the test target's lint, security, unit, coverage, binary, and smoke checks complete.

## Key rules summary

- The `test` target runs the full required suite; successful compilation alone is insufficient.
- `release` produces supported platform binaries and integrity manifests exactly as specified.

For complete details, see AI.md PART 26.

# Optional Rules (PART 34, 35, 36)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never activate an optional PART unless SPEC.md explicitly declares it active.
- Never treat external identity federation as domain-password authority or allow public registration against IDEA.md's domain onboarding model.
- Never grant access because a route or UI exists; enforce identity, scope, role, and ownership at every server boundary.
- Never let regular-user, organization, or custom-domain concepts weaken Server Admin or domain-directory authority.

## CRITICAL - ALWAYS DO

- Implement every activated PART completely with its required authentication, authorization, audit, data, API, UI, tests, and documentation.
- Casad SPEC.md activates Part 34; preserve its authoritative domain identity, private onboarding, and user/device scope requirements.
- Keep Parts 35 and 36 inactive unless SPEC.md declares them active.

## Key rules summary

- Part 34 separates always-required Server Admin accounts from optional regular users; its registration mode governs only public registration.
- OIDC/LDAP/SAML onboarding must follow the required first-login confirmation and collision-safe username flow.

For complete details, see AI.md PART 34, 35, 36.

# Project Rules (PART 2, 3, 4)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never change the project license or omit third-party license obligations.
- Never hardcode values that must come from IDEA.md, the actual remote, or derived project metadata.
- Never put runtime state, credentials, build output, or release artifacts in the checkout.
- Never expand the supported server OS boundary beyond Linux/BSD; the CLI and agent use their distinct cross-platform matrix.

## CRITICAL - ALWAYS DO

- Resolve project variables from IDEA.md first, then verified remote metadata, then project paths; keep `internal_name` and `internal_org` stable after first setup.
- Use the required source layout, naming, and platform-specific config/data/cache/log/backup paths.
- Keep generated build and test artifacts under the project-scoped OS temp directory.

## Key rules summary

- Casad is MIT licensed. Check third-party notices and dependency licenses.
- Preserve the product's domain identity and native-client responsibilities when aligning implementation.

For complete details, see AI.md PART 2, 3, 4.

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

- Linux/BSD server support is defined by SPEC.md and the verified compatibility matrix; unsupported actions return the specified exit code and remedy.
- Service scripts obey the output-stream, usage, LSB/OpenRC status-code, timeout, and cleanup contracts.

For complete details, see AI.md PART 24, 25.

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

For complete details, see AI.md PART 29, 30, 31.
