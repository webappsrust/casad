# Casad Implementation Backlog

This file tracks unfinished project implementation work. AI.md is the implementation source of truth; IDEA.md supplies product behavior where AI.md calls for it. Completed items are removed in the same change that completes them.

## Implementation dependency order

1. Add AI.md and page-route inventory parsers and cross-check the parsed IDEA
   API inventory against mounted or explicitly resolved handlers before adding
   endpoints; every declared route must be covered by the drift tests. The
   IDEA API table parser and its syntax checks are implemented.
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

- [ ] Complete the required Rust workspace, server, CLI, and agent layout and every supported platform behavior from AI.md.
- [ ] Complete configuration, logging, error handling, database, security, API routing, health, metrics, and lifecycle foundations from AI.md Parts 5–15 and 24–25. Trusted-proxy DNS allow-list resolution/refresh and integration of resolved client IPs with access logs, rate limits, blocklists, and GeoIP remain unfinished.
- [ ] Complete and verify the six-target Makefile, Docker build/runtime files, test suite, and required multi-provider CI/CD workflows from AI.md Parts 26–29.
- [ ] Keep the MkDocs/ReadTheDocs site, README, API reference, operator guides, and developer docs synchronized with implemented behavior.
- [ ] Complete and verify the required AGENTS.md loader, generated `.claude/rules/` files, and `.claude/memory/MEMORY.md` against AI.md.
- [ ] Add accurate copyright and license notices for every locked dependency to `LICENSE.md`.
- [ ] Resolve dependencies whose crate archives omit `LICENSE`, `COPYING`, and `NOTICE` files using documented source-repository license evidence, or replace/remove them if their licensing cannot be established.

## Web application

- [ ] Implement accessible, responsive, server-rendered pages and progressive enhancement per AI.md Parts 16–17 and 31, including the required registry-driven page-conformance test in CI. The shared themed error shell is implemented and tested for all required status codes. A global metadata registry now describes the 11 currently rendered public pages and a test confirms each is mounted as HTML; route mounting is still separately declared, and inventory-driven registration, full page metadata/conformance, and the remaining required pages are unfinished.
- [ ] Complete Help, Terms, and Privacy against their full configuration and localization contracts. Privacy still needs the consent banner and opt-in gating, complete schema validation and hot reload, admin settings and preview, configurable content extension, TLS-aware security text, and full compliance audit details. Implement `/server/security`, contact and security intake, editable disclosure-policy storage, acknowledgments, researcher reporting, and their paired APIs with required live settings and security controls. Finish DPO API origin resolution and verify its contact settings against the complete configuration contract.
- [ ] Implement Tor/I2P lifecycle providers and reload-aware exposure settings; feed provider state into health and publish public hostnames only when enabled, healthy, and explicitly exposed.
- [ ] Implement Server Admin setup, authentication, MFA, route permissions, audit, and complete browser management for every supported service and role.
- [ ] Implement authenticated domain administration and the Part 34 portal while preserving the domain directory as identity authority and disabling public registration.
- [ ] Implement the IDEA.md route inventory with versioned APIs, paired pages for browser features, OpenAPI coverage, and authorization tests. IDEA.md currently has no required `### Page routes` inventory, which must be added before page-route drift can be verified. Expand the mounted Streamable HTTP MCP endpoint beyond its current seven public read tools; implement general Bearer token types/scopes, origin resolution from trusted-proxy learning, middleware-equivalent dispatch with rate limiting and audit attribution, and OpenAPI-derived tool schemas. The route catalog must also drive OpenAPI and llms.txt.

## Identity and infrastructure services

- [ ] Implement domain directory, Kerberos, LDAP, DNS, DHCP, time, policy, federation, PKI, VPN, SMB/file, print, mail, and groupware capabilities with validated compatibility matrices.
- [ ] Implement service deployment preflight, configuration, lifecycle, observability, backup/restore, update, recovery, and safe migration workflows.
- [ ] Implement the supported collaboration and productivity suite and its versioned app compatibility catalog.
- [ ] Implement clustered deployment, replication, quorum/fencing, failover/failback, and restore validation.

## Client, agent, and security operations

- [ ] Implement the Part 33 companion CLI and cross-platform telemetry agent, with no domain-login provider or remote shell/task capability. Add signed, sequenced, expiring server-to-agent instruction polling, key pinning/rotation/revocation, closed-schema validation, replay protection, and the required rejection/rotation tests against the `collection_policy` body contract in IDEA.md.
- [ ] Implement first-party XDR/SIEM, event and metric ingestion, retention, detections, incidents, scoped response approval, and third-party connectors.
- [ ] Implement optional external MDM integrations without shipping mobile apps or agents.
- [ ] Validate security controls, native client interoperability, supported platform behavior, and all public interfaces against AI.md and IDEA.md.

## Completion and verification

- [ ] Complete unit, binary, browser, platform, service, security, dependency, license, and documentation checks required by AI.md.
- [ ] Verify every AI.md FINAL CHECKPOINT item and resolve all implementation and documentation drift.
