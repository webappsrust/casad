# Casad Implementation Backlog

This file tracks unfinished implementation work from AI.md and IDEA.md. Completed items are removed in the same change that completes them.

## Foundation

- [ ] Create the Rust workspace and server, CLI, and agent targets using the AI.md layout and platform boundary in SPEC.md.
- [ ] Add configuration, logging, error handling, database, security, API routing, health, metrics, and lifecycle foundations from AI.md Parts 5–15 and 24–25.
- [ ] Add the exact six-target Makefile, Docker build/runtime files, tests, and required multi-provider CI/CD workflows from AI.md Parts 26–29.
- [ ] Add the MkDocs/ReadTheDocs site and keep README, API reference, operator guides, and developer docs synchronized with implemented behavior.
- [ ] Create the required AGENTS.md loader, generated `.claude/rules/` files, and `.claude/memory/MEMORY.md`.

## Web application

- [ ] Implement accessible, responsive, server-rendered pages and progressive enhancement per AI.md Parts 16–17 and 31.
- [ ] Implement Server Admin setup, authentication, MFA, route permissions, audit, and complete browser management for every supported service and role.
- [ ] Implement authenticated domain administration and the Part 34 portal while preserving the domain directory as identity authority and disabling public registration.
- [ ] Implement the IDEA.md route inventory with versioned APIs, paired pages for browser features, OpenAPI coverage, and authorization tests.

## Identity and infrastructure services

- [ ] Implement domain directory, Kerberos, LDAP, DNS, DHCP, time, policy, federation, PKI, VPN, SMB/file, print, mail, and groupware capabilities with validated compatibility matrices.
- [ ] Implement service deployment preflight, configuration, lifecycle, observability, backup/restore, update, recovery, and safe migration workflows.
- [ ] Implement the supported collaboration and productivity suite and its versioned app compatibility catalog.
- [ ] Implement clustered deployment, replication, quorum/fencing, failover/failback, and restore validation.

## Client, agent, and security operations

- [ ] Implement the Part 33 companion CLI and cross-platform telemetry agent, with no domain-login provider or remote shell/task capability.
- [ ] Implement first-party XDR/SIEM, event and metric ingestion, retention, detections, incidents, scoped response approval, and third-party connectors.
- [ ] Implement optional external MDM integrations without shipping mobile apps or agents.
- [ ] Validate security controls, native client interoperability, supported platform behavior, and all public interfaces against AI.md and IDEA.md.

## Completion and verification

- [ ] Complete unit, binary, browser, platform, service, security, dependency, license, and documentation checks required by AI.md.
- [ ] Verify every AI.md FINAL CHECKPOINT item and resolve all implementation and documentation drift.
