# Casad Implementation Backlog

This file tracks unfinished project implementation work. AI.md is the implementation source of truth; IDEA.md supplies product behavior where AI.md calls for it. Completed items are removed in the same change that completes them.

## Implementation dependency order

1. Cross-check the parsed IDEA API inventory against mounted or explicitly
   resolved handlers before adding endpoints; every declared route must be
   covered by the drift tests. The IDEA API and page table parsers validate
   their inventory syntax, including the standards-protocol method table, and
   the page-route check rejects declared paths that return 404 or methods that
   return 405. API inventory coverage and reverse checks for undeclared mounted
   routes remain unfinished.
2. Complete configuration reload, storage, request-origin resolution, token
   issuance, authorization, rate limiting, and audit attribution before
   implementing protected API operations or exposing them through MCP.
3. Implement each product service's data model, lifecycle provider, and
   compatibility checks before its admin API and paired server-rendered pages.
4. Generate OpenAPI, GraphQL, MCP schemas, and llms.txt from the shared route
   catalog after the catalog, handlers, auth metadata, and response schemas
   agree; then build the themed, vendored API explorer pages.
5. Complete the page registry, shared page shell, translations, and
   progressive-enhancement behavior before the browser conformance and
   accessibility suites.
6. Finish docs, dependency/license checks, CI workflow validation, binary and
   platform tests, and the full AI.md checkpoint after implementation work.

## Foundation

- [ ] Complete the required Rust workspace, server, CLI, and agent layout and every supported platform behavior from AI.md. The `--shell` parser, `#[allow]` rationale, and server/agent `NO_COLOR` plus configured output policy have been implemented; finish the production `expect()` audit and remaining platform behavior. `src/config/mod.rs`, `src/config/bool.rs`, `src/routes/mod.rs`, `src/state.rs`, and `src/errors.rs` now exist; shared boolean parsing stays available through `config::parse_bool()` and `config::is_truthy()`. `src/signal/`, `src/svcmgr/`, `src/handlers/`, `src/models/`, and `src/middlewares/` remain missing, and the route/state/config/error implementations remain incomplete against AI.md. The shared project-scoped temp-directory helper now covers agent staging and tests.
- [ ] Complete configuration, logging, error handling, database, security, API routing, health, metrics, and lifecycle foundations from AI.md Parts 5–15 and 24–25. Boolean configuration now retains per-file candidates so invalid or empty higher-priority values fall through to valid lower layers; mode and output boolean overrides follow the same precedence. Trusted-proxy DNS allow-list resolution and five-minute refresh are implemented; integrate resolved client IPs with access logs, rate limits, blocklists, and GeoIP, and keep the resolver synchronized with live configuration reloads. Test data and agent update staging now use the shared project-scoped, private temporary-directory helper.
- [ ] Implement the current AI.md date/time and database-compatibility checklist: ordinary tests for signed 64-bit epoch values and schema-declared text timestamp round-trips; `tests/database_compatibility.sh` for PostgreSQL, MySQL/MariaDB, MSSQL, SQLite, and libSQL/Turso with the declared mappings and MySQL/MariaDB `DATETIME`; quarterly scheduled CI where supported; and manual-only execution outside normal build/test gates. The application currently has only `src/db/sqlite.rs`; PostgreSQL, MySQL/MariaDB, MSSQL, and libSQL/Turso runtime adapters and compatibility coverage remain unimplemented despite the declared AI.md support. Implement conventional, configurable format selection and routine outcome/failure logging for each declared protocol service without per-request webhooks or operator alerts.
- [ ] Complete and verify the Makefile, Docker build/runtime files, test suite, and required multi-provider CI/CD workflows from AI.md Parts 26–29, applying SPEC.md's server-platform override: Linux amd64/arm64 and FreeBSD amd64 server targets, with the companion CLI and agent on AI.md's seven-platform matrix. The full debug matrix passed via `make build DOCKER_TIMEOUT=7200` on 2026-12-27: Linux AMD64/ARM64 and FreeBSD AMD64 servers, plus the CLI and agent on all seven platforms. The independent license check is wired for GitHub, Gitea, Forgejo, GitLab, and Jenkins and its script passes locally. GitHub, Gitea, and Forgejo release workflow permissions now use a read-only workflow default and grant write access only to the publishing job; the CI policy job checks that invariant and passes under `act`. Add the manual `tests/incus.sh` lifecycle suite (systemd and OpenRC, reboot persistence, Tor and I2P) after service-manager commands exist, and add the `tests/e2e.sh` thirtyfour suite and feature; neither belongs in `make test`. Complete provider parity verification across all build, test, security, release, trigger, permission, cache, and platform-matrix requirements. The standalone `./tests/run_tests.sh` passed on 2026-12-28: it built all three static musl binaries and passed Alpine binary, HTTP health, operator-token, CLI, and agent checks with Cargo output outside the checkout.
- [ ] Keep the MkDocs/ReadTheDocs site, README, API reference, operator guides, and developer docs synchronized with implemented behavior.
- [ ] Complete and verify the required AGENTS.md loader, generated `.claude/rules/` files, and `.claude/memory/MEMORY.md` against AI.md.
- [ ] Add accurate copyright and license notices for every locked dependency to `LICENSE.md`.
- [ ] Resolve dependencies whose crate archives omit `LICENSE`, `COPYING`, and `NOTICE` files using documented source-repository license evidence, or replace/remove them if their licensing cannot be established.

## Web application

- [ ] Implement accessible, responsive, server-rendered pages and progressive enhancement per AI.md Parts 16–17 and 31, including the required registry-driven page-conformance test in CI. The shared themed error shell is implemented and tested for all required status codes; public security acknowledgment storage failures preserve frontend HTML/JSON/text negotiation, security-policy configuration failures use the shared page error response, and security admin pages return the negotiated themed 503 when the database is unavailable. The global metadata registry includes the rendered public pages, login and two-factor routes, setup, branding and SEO settings, authenticated admin dashboard and information pages, maintenance, admin security pages, agent inventory, add, and detail pages when the agent component is declared, and the read-only well-known resources page. That page previews the live `security.txt`, generated `llms.txt`, and configured PGP public key, exposes matching admin bearer APIs, and is documented in the operator and API references. The public `/.well-known/llms.txt` and `/llms.txt` handlers generate branding, route summaries, auth guidance, contacts, optional schemas, and bounded sanitized custom sections per request; they skip operator override files for overlay requests. API route drift and full llms conformance still require verification. Route tests check registered page responses, including the expected unauthenticated two-factor redirect, ensure every IDEA GET page has metadata, and keep POST-only actions out of the rendered-page registry. The admin root now renders its dashboard after setup and redirects recovery sessions to the setup route; the authenticated `/server/{admin_path}/info` page renders version, build, runtime, mode, and dependency-health data using the authenticated no-store response path. Route mounting is still separately declared, and inventory-driven registration, full template page metadata/conformance, and the remaining required pages are unfinished. The authenticated maintenance page and the restricted sessionless maintenance shell render localized diagnostics and recovery guidance in all six shipped languages. The public navigation/footer and homepage, About, health, error, server-info headings, and privacy consent controls use locale keys in all six shipped languages; IDEA-sourced descriptions and product-page copy still need full localization.
- [ ] Complete Help, Terms, Privacy, and DPO against their full configuration and localization contracts. The consent banner now renders on public HTML pages, validates and suppresses for complete consent cookies, and has tested accept/decline forms; opt-in gating, complete schema and hot reload, admin settings and preview, configurable content extension, TLS-aware security text, and full compliance audit details remain. Review privacy copy against actual stored data and retention behavior. Implement `/server/security`, contact and security intake, editable disclosure-policy storage, acknowledgments, researcher reporting, and their paired APIs with required live settings and security controls.
- [ ] Finish overlay networking from AI.md Parts 12 and 32. The I2P provider, reload-aware settings, dedicated loopback ingress, health state, authenticated admin page/API, public hostname exposure gate, and I2P cookie policy are implemented. Remaining work includes the scheduled `i2p_health` task, required real-provider lifecycle and failure-path verification, the startup banner integration, and the Tor provider plus all remaining overlay URL/privacy behavior.
- [ ] Implement Server Admin setup, authentication, MFA, route permissions, audit, and complete browser management for every supported service and role. First-run setup creates a 32-character random token when there is no enabled admin, persists only its SHA-256 hash in an owner-only atomic file, verifies it in constant time, and provides root-only interactive-TTY rotation that preserves recovery markers. `--maintenance setup` initializes missing first-run state and now supports root-confirmed `credentials` and `mfa` recovery scopes; the MFA scope clears the primary admin's available factor rows in one users-database transaction and appends `admin.mfa_recovered`. The web and API wizard persist account, profile-token, configuration, security, TOTP/recovery-key acknowledgment, and TLS/ACME service steps; completion atomically activates the pending admin. Server configuration writes use rollback when a later write fails. Single-instance restore verification and credentials recovery routes, account/session refusal, token replacement, and recovery audit appends are implemented. Cluster recovery is unfinished: the server has no remote database adapter or `srv_cluster_state` store, so shared markers, 60-second claim takeover, and cross-node serialization cannot be enforced. Passkey/WebAuthn, API login and second-factor flows, general audit coverage, route permissions, and admin browser coverage remain unfinished.
- [ ] Implement authenticated domain administration and the Part 34 portal while preserving the domain directory as identity authority and disabling public registration.
- [ ] Implement the IDEA.md route inventory with versioned APIs, paired pages for browser features, OpenAPI and GraphQL coverage, and authorization tests. Build one route catalog that drives route mounting, route-drift checks, OpenAPI/Swagger, GraphQL, MCP schemas, and `llms.txt`. The versioned API root now returns the same discovery envelope as `/api/autodiscover`, has a route parity test, appears in the OpenAPI and GraphQL catalogs, and is documented in README and the API guide. The `### Page routes` inventory now declares the implemented MCP client help page using AI.md's required fields, and its parser validates that schema; implement page-route drift checks against AI.md's template registry, mounted routes, and IDEA.md. The MCP HTML page renders AI.md's eight ordered base section anchors plus a project section, registry-backed tools, accessible copy controls, request-resolved endpoint and alias URLs, and sanitized configured project Markdown with a product-specific fallback. Markdown rendering removes raw HTML and unsafe links. The versioned `/api/{api_version}/server/help/mcp` route returns AI.md's fixed JSON fields, registry-backed tools, absolute MCP and alias URLs, configured project Markdown with a nonempty product-specific fallback, and ignores untrusted forwarded-host headers. Complete the full FQDN/scheme/port resolver, including learned proxy origins, interface IP fallbacks, inferred wildcard domains, and live config reload. Direct `Host` is now used only for configured domains, configured `public_origin`, exposed overlay identities, or the system hostname when no public hostname is configured; arbitrary hosts are no longer reflected. Trusted proxy scheme and port precedence now follows AI.md, and direct requests fall back to the configured listener port. Validate `server.pages.help.mcp`, expose it in admin Pages → Help, and apply it through safe config reload. Expand the mounted Streamable HTTP MCP endpoint beyond its current eight registered public read tools; implement general Bearer token types/scopes, middleware-equivalent dispatch with rate limiting and audit attribution, and OpenAPI-derived tool schemas.

- [ ] Complete the required public SEO files. `/robots.txt`, `/sitemap.xml`,
  split `/sitemap-{n}.xml`, `/feed.xml`, and `/rss.xml` are mounted. Robots
  renders configured allow/deny rules and omits the sitemap directive without
  an origin. Sitemap entries come from public page registry entries, obey the
  crawler rules, exclude admin/auth/account/API/contact/feed/static paths,
  resolve absolute URLs per request, support indexes and split files, return
  404 for unsplit or out-of-range children, sanitize XML and use ETags. The
  empty feeds are correct because IDEA.md defines no public item resource.
  The shared HTML metadata middleware now renders title, localized branding
  description, keywords, author, route-aware robots directives, canonical and
  OpenGraph URLs, Twitter cards, and WebSite JSON-LD. It applies the global
  `seo.noindex` response header and fails closed for unregistered and
  personalized pages. Site-verification tags already validate provider formats,
  omit invalid and empty values, validate custom attributes/content, and escape
  rendered values. The Branding admin page and paired authenticated GET/PATCH
  API are mounted; settings are validated, persisted through safe config
  writes, and reloaded without restart. Uploaded images are content-checked,
  stored atomically under the data directory, and served with safe response
  headers. Remaining work includes full `lastmod` sources for data-backed pages
  and explicit no-origin, split,
  conditional-request, and runtime HEAD coverage. Pages with unknown modification sources
  omit `lastmod`; the HTTP Last-Modified header is omitted when the sitemap
  contains such pages. Keep user profiles and feed items out because
  IDEA.md defines no public profiles or item resource. The feeds use
  request-resolved origins, XML-safe titles, ETags, Last-Modified, and
  `Cache-Control: public, max-age=300`.

## Identity and infrastructure services

## API docs and route catalog

- [ ] Complete API route implementation and keep the three-leg drift check
  across the AI.md template inventory, IDEA inventory, and mounted route
  catalog passing. `api::tests::template_and_idea_api_inventories_match_the_mounted_api_catalog`
  now parses active AI.md API tables and combines them with IDEA routes before
  comparing them with the mounted catalog; parser coverage includes inactive
  optional parts, illustrative tables, inline-code pipes, and agent scope
  expansion. The focused parser tests pass. Latest `make test DOCKER_TIMEOUT=7200` run passed
  shell lint, license verification, formatting, Clippy, advisory, and license
  checks; 318 of 319 library tests passed, and the three binary test suites
  passed. Timestamp precision and all required 64-bit boundary tests pass.
  Coverage did not run because the full inventory test failed. A focused run
  against the current AI.md on 2026-12-29 still fails: declared but unmounted
  groups include user/auth and organization APIs, metrics, admin/domain and
  service management, reports and logs, ACME, DAV, OIDC, SAML, and SCEP routes.
  Implement each endpoint only
  after its request, response, persistence, error, authorization, and audit
  contract is complete. The current catalog includes mounted setup, public,
  preference, health, autodiscovery, binary, MCP, agent, and owner-scoped Server
  Admin invitation routes. Admin invites use hashed tokens, atomic acceptance,
  one-time URL disclosure, server-rendered management and acceptance pages,
  a localized dashboard navigation link, typed API schemas, and documented
  response envelopes. The inventory
  comparison now counts only explicit methods,
  leaving implicit ordinary `HEAD` support to the separate route behavior
  checks while preserving explicit protocol `HEAD` declarations. Unresolved
  agent schemas stay out of OpenAPI. The route contract was checked against
  the current AI.md inventory rules. No AI.md contradiction was found in the
  invite `max_uses` rules; the invite implementation must follow their current
  finite and explicitly requested unlimited-use constraints.
- [ ] Complete the GraphQL schema from catalog-declared public typed reads.
  The code-first async-graphql schema now follows Part 14 field naming for
  `serverAbout`, `serverHelp`, `serverMcpHelp`, `serverTerms`, `serverDpo`,
  `serverSecurityPolicy`, `apiRoot`, `autodiscover`, and `health`. The API root
  and autodiscovery fields share the same response data. Autodiscovery's dynamic
  CLI/agent asset maps are normalized into sorted key/value entry lists with
  typed version and SHA-256 fields. Health checks still lack a specified
  per-check message source; define and implement that message data without
  fabricating diagnostics. Generate and review the SDL snapshot from the
  schema code.
- [ ] Complete API explorer conformance and generated snapshots. The GraphQL
  snapshot was generated from the code-first schema, reviewed, and promoted.
  The embedded OpenAPI snapshot now matches the current catalog after adding
  the five I2P operations and five I2P schemas, plus the read-only well-known
  metadata and preview operations and their schemas; its parity test passes. The
  mounted catalog still does not match the full AI.md/IDEA.md route inventory,
  so regenerate and review snapshots again after the remaining route
  contracts and handlers are complete. Generate new candidates by setting
  `CASAD_API_SNAPSHOT_DIR` to a project-scoped temporary directory and running
  the `graphql::schema::tests::schema_snapshot_matches_the_code_first_schema`
  test in the container-backed `make test` workflow.
  Finish the full
  generated OpenAPI superset parity with the AI.md-template + IDEA.md + mounted
  router inventory. Unimplemented route rows remain unresolved until their
  full contracts and handlers exist. Complete route/API alias parity and page tests, dark/light/
  automatic tool theming, translated page content, mobile layout, and no-JS
  fallback coverage. The pinned Swagger UI and GraphiQL assets are local; record
  and verify the bundled third-party license notices and dependency versions.
- [ ] Complete the security/contact API and action contracts. The browser
  contact submission, public contact descriptor and security overview/thanks
  APIs, disclosure report/policy/thanks pages, and keypair generate/publish/
  rotate/import/delete/export
  routes are mounted. The report-status page intentionally has no API mirror.
  Contact and security OpenAPI schemas are now defined. The administrator PGP
  rotation form and action are now mounted with fresh authentication, the exact
  confirmation phrase, a bounded reason, and success/failure audit attempts.
  Persistent five-per-hour limits now cover PGP import, rotation, deletion, and
  export; private-key export is a fresh-authenticated, audited download with a
  one-per-hour per-actor limit. Atomic audit completion, the remaining admin
  security API routes, and exact
  behavior for other admin forms remain unfinished. `src/security/pgp.rs` provides a
  staged single-instance key rotation transaction, fingerprint-based recovery,
  retired-key cleanup, signed rollover material, durable keyserver backoff
  state, and a retry service. Startup recovers before listening; the running
  lifecycle task retries keyserver publication and removes retired private
  keys; generate, import, and manual Republish use the mode-aware publication
  service. Security
  report confirmation and rotation share the submission lock. Cluster
  keyserver persistence still needs a concrete `srv_cluster_state` adapter
  that performs the specified value-guarded update and reread on CAS loss; the
  local SQLite adapter has no such store. Cluster keypair/app_secrets
  synchronization and use of the remote keyserver-state path also remain
  unfinished.

- [ ] Implement domain directory, Kerberos, LDAP, DNS, DHCP, time, policy, federation, PKI, VPN, SMB/file, print, mail, and groupware capabilities with validated compatibility matrices.
- [ ] Implement service deployment preflight, configuration, lifecycle, observability, backup/restore, update, recovery, and safe migration workflows.
- [ ] Implement the supported collaboration and productivity suite and its versioned app compatibility catalog.
- [ ] Implement clustered deployment, replication, quorum/fencing, failover/failback, and restore validation.

## Client, agent, and security operations

- [ ] Complete Part 33 server and client agent operations, companion CLI, and cross-platform telemetry sources. The server persists encrypted Ed25519 signing material, registers agents, stores heartbeats and reports, issues 24-hour signed `collection_policy` instructions, and provides agent APIs and administration pages. Public `/api/autodiscover` returns project/API versions, filtered public origins, exposed overlay addresses, minimum-version metadata, and checksum-verified operator-provisioned CLI/agent release assets. CLI assets can be downloaded publicly or with a Server Admin token when configured; agent assets require their registered token. The client pins the registration key, polls and verifies sequenced instructions, applies IDEA.md's closed policy body, supports key rollover/revocation, restricts local approved-path metadata, and tests rejection and rotation behavior. The client now validates the embedded `OFFICIAL_SITE`, adopts the autodiscovered API version, and saves that version to its writable profile. Complete remaining CLI/API parity, automatic profile selection, admin/user/org agent scopes, release publishing, required platform/source collectors, retention/cleanup, and end-to-end server-to-agent coverage. The agent still needs the Part 33 shared startup banner, service lifecycle and startup identity handling, config hot reload, configured `log.rotate`/`log.keep` handling, and logging-level behavior; the `output.color`/`output.emoji` settings currently affect status output only. Keep domain login and remote shell/task execution out of the agent.
- [ ] Implement first-party XDR/SIEM, event and metric ingestion, retention, detections, incidents, scoped response approval, and third-party connectors.
- [ ] Implement optional external MDM integrations without shipping mobile apps or agents.
- [ ] Validate security controls, native client interoperability, supported platform behavior, and all public interfaces against AI.md and IDEA.md.

## Completion and verification

- [ ] Complete the remaining browser, platform, service, security, dependency, and CI-provider checks required by AI.md. The latest `make test DOCKER_TIMEOUT=7200` run passed shell lint, license verification, formatting, Clippy, `cargo audit`, and both `cargo deny` checks. Its library suite had 317 passes and one failure: the template/IDEA API inventory contains many routes that are not mounted, including authentication, user/domain APIs, ACME, DAV, OIDC, SAML, and SCEP. The inventory failure stops the combined gate before coverage and `tests/run_tests.sh`; the server (8), CLI (7), and agent (11) test suites passed. The failed gate output contains the complete current missing-route list; resolve routes only with their full request, response, persistence, authorization, and audit behavior. The standalone `tests/run_tests.sh` passed after the TLS fix, including its local-platform static musl build, Alpine binary/health checks, and operator-token requests. The MkDocs site build passed in a Python container with the checkout mounted read-only; documentation content parity remains unfinished. The GraphQL and OpenAPI focused snapshot tests, locale parity, sitemap, and page route tests passed in earlier runs. Full coverage, all-platform builds, remaining CI provider validation, and every AI.md FINAL CHECKPOINT item remain to be verified.
- [ ] Verify every AI.md FINAL CHECKPOINT item and resolve all implementation and documentation drift.
