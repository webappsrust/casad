# Casad Implementation Backlog

This file tracks unfinished project implementation work. AI.md is the implementation source of truth; IDEA.md supplies product behavior where AI.md calls for it. Completed items are removed in the same change that completes them.

## Implementation dependency order

1. Add AI.md and page-route inventory parsers and cross-check the parsed IDEA
   API inventory against mounted or explicitly resolved handlers before adding
   endpoints; every declared route must be covered by the drift tests. The
   IDEA API and page table parsers validate their inventory syntax, and the
   page-route check rejects declared paths that return 404 or methods that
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

- [ ] Complete the required Rust workspace, server, CLI, and agent layout and every supported platform behavior from AI.md. The `--shell` parser, `#[allow]` rationale, and server/agent `NO_COLOR` plus configured output policy have been implemented; finish the production `expect()` audit and remaining platform behavior. The shared project-scoped temp-directory helper now covers agent staging and tests.
- [ ] Complete configuration, logging, error handling, database, security, API routing, health, metrics, and lifecycle foundations from AI.md Parts 5–15 and 24–25. Trusted-proxy DNS allow-list resolution and five-minute refresh are implemented; integrate resolved client IPs with access logs, rate limits, blocklists, and GeoIP, and keep the resolver synchronized with live configuration reloads. Test data and agent update staging now use the shared project-scoped, private temporary-directory helper.
- [ ] Complete and verify the six-target Makefile, Docker build/runtime files, test suite, and required multi-provider CI/CD workflows from AI.md Parts 26–29. Complete provider parity verification across all build, test, security, release, trigger, permission, cache, and platform-matrix requirements.
- [ ] Keep the MkDocs/ReadTheDocs site, README, API reference, operator guides, and developer docs synchronized with implemented behavior.
- [ ] Complete and verify the required AGENTS.md loader, generated `.claude/rules/` files, and `.claude/memory/MEMORY.md` against AI.md.
- [ ] Add accurate copyright and license notices for every locked dependency to `LICENSE.md`.
- [ ] Resolve dependencies whose crate archives omit `LICENSE`, `COPYING`, and `NOTICE` files using documented source-repository license evidence, or replace/remove them if their licensing cannot be established.

## Web application

- [ ] Implement accessible, responsive, server-rendered pages and progressive enhancement per AI.md Parts 16–17 and 31, including the required registry-driven page-conformance test in CI. The shared themed error shell is implemented and tested for all required status codes. A global metadata registry now describes the 11 currently rendered public pages and a test confirms each is mounted as HTML; route mounting is still separately declared, and inventory-driven registration, full page metadata/conformance, and the remaining required pages are unfinished. The public navigation/footer and homepage, About, health, error, server-info headings, and privacy consent controls use locale keys in all six shipped languages; IDEA-sourced descriptions and product-page copy still need full localization.
- [ ] Complete Help, Terms, and Privacy against their full configuration and localization contracts. The consent banner now renders on public HTML pages, validates and suppresses for complete consent cookies, and has tested accept/decline forms; opt-in gating, complete schema and hot reload, admin settings and preview, configurable content extension, TLS-aware security text, and full compliance audit details remain. Review privacy copy against actual stored data and retention behavior. Implement `/server/security`, contact and security intake, editable disclosure-policy storage, acknowledgments, researcher reporting, and their paired APIs with required live settings and security controls. Finish DPO API origin resolution and verify its contact settings against the complete configuration contract.
- [ ] Implement Tor/I2P lifecycle providers and reload-aware exposure settings; feed provider state into health and publish public hostnames only when enabled, healthy, and explicitly exposed.
- [ ] Implement Server Admin setup, authentication, MFA, route permissions, audit, and complete browser management for every supported service and role. The admin login template currently posts to `/server/auth/login`, which is not mounted; implement the setup/login/session flow and test successful, rejected, and unauthenticated requests.
- [ ] Implement authenticated domain administration and the Part 34 portal while preserving the domain directory as identity authority and disabling public registration.
- [ ] Implement the IDEA.md route inventory with versioned APIs, paired pages for browser features, OpenAPI and GraphQL coverage, and authorization tests. Build one route catalog that drives route mounting, route-drift checks, OpenAPI/Swagger, GraphQL, MCP schemas, and `llms.txt`. The `### Page routes` inventory now declares the implemented MCP client help page using AI.md's required fields, and its parser validates that schema; implement page-route drift checks against AI.md's template registry, mounted routes, and IDEA.md. The MCP HTML page renders AI.md's eight ordered base section anchors plus a project section, registry-backed tools, accessible copy controls, request-resolved endpoint and alias URLs, and sanitized configured project Markdown with a product-specific fallback. Markdown rendering removes raw HTML and unsafe links. The versioned `/api/{api_version}/server/help/mcp` route returns AI.md's fixed JSON fields, registry-backed tools, absolute MCP and alias URLs, configured project Markdown with a nonempty product-specific fallback, and ignores untrusted forwarded-host headers. Complete the full FQDN/scheme/port resolver, including learned proxy origins, hostname/IP fallbacks, and listener-aware schemes; validate `server.pages.help.mcp`, expose it in admin Pages → Help, and apply it through safe config reload. Expand the mounted Streamable HTTP MCP endpoint beyond its current eight registered public read tools; implement general Bearer token types/scopes, middleware-equivalent dispatch with rate limiting and audit attribution, and OpenAPI-derived tool schemas.

## Identity and infrastructure services

- [ ] Implement domain directory, Kerberos, LDAP, DNS, DHCP, time, policy, federation, PKI, VPN, SMB/file, print, mail, and groupware capabilities with validated compatibility matrices.
- [ ] Implement service deployment preflight, configuration, lifecycle, observability, backup/restore, update, recovery, and safe migration workflows.
- [ ] Implement the supported collaboration and productivity suite and its versioned app compatibility catalog.
- [ ] Implement clustered deployment, replication, quorum/fencing, failover/failback, and restore validation.

## Client, agent, and security operations

- [ ] Complete Part 33 server and client agent operations, companion CLI, and cross-platform telemetry sources. The server persists encrypted Ed25519 signing material, registers agents, stores heartbeats and reports, issues 24-hour signed `collection_policy` instructions, and provides agent APIs and administration pages. Public `/api/autodiscover` returns project/API versions, filtered public origins, exposed overlay addresses, minimum-version metadata, and checksum-verified operator-provisioned CLI/agent release assets. CLI assets can be downloaded publicly or with a Server Admin token when configured; agent assets require their registered token. The client pins the registration key, polls and verifies sequenced instructions, applies IDEA.md's closed policy body, supports key rollover/revocation, restricts local approved-path metadata, and tests rejection and rotation behavior. The client now validates the embedded `OFFICIAL_SITE`, adopts the autodiscovered API version, and saves that version to its writable profile. Complete remaining CLI/API parity, automatic profile selection, admin/user/org agent scopes, release publishing, remaining supported platform/source collectors, retention/cleanup, and end-to-end server-to-agent coverage. Keep domain login and remote shell/task execution out of the agent.
- [ ] Implement first-party XDR/SIEM, event and metric ingestion, retention, detections, incidents, scoped response approval, and third-party connectors.
- [ ] Implement optional external MDM integrations without shipping mobile apps or agents.
- [ ] Validate security controls, native client interoperability, supported platform behavior, and all public interfaces against AI.md and IDEA.md.

## Completion and verification

- [ ] Complete unit, binary, browser, platform, service, security, dependency, license, and documentation checks required by AI.md.
- [ ] Verify every AI.md FINAL CHECKPOINT item and resolve all implementation and documentation drift.
