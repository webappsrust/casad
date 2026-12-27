# Casad

[![CI](https://github.com/webappsrust/casad/actions/workflows/ci.yml/badge.svg)](https://github.com/webappsrust/casad/actions/workflows/ci.yml) [![Version](https://img.shields.io/badge/version-0.1.0-blue)](Cargo.toml)
[![Release](https://img.shields.io/github/v/release/webappsrust/casad)](https://github.com/webappsrust/casad/releases) [![Docs](https://img.shields.io/badge/docs-repository-blue)](https://github.com/webappsrust/casad/tree/main/docs)
[![License](https://img.shields.io/github/license/webappsrust/casad)](LICENSE.md)

## About

Casad is an open-source, self-hosted replacement for an organization's identity, directory, DNS, email, collaboration, and core IT infrastructure. Server binaries target Linux amd64/arm64 and FreeBSD amd64. The companion CLI and telemetry agent target Linux, macOS, and Windows amd64/arm64, plus FreeBSD amd64.

**Implementation status:** the server provides public pages and health endpoints, guest preferences and sync, agent registration/heartbeat/reporting, signed collection-policy delivery, and protected agent administration pages. The broader identity, user, infrastructure, and production installation scope remains incomplete; do not use it for production identity or infrastructure.

## Features

- Server-rendered health page at `/server/healthz`.
- IDEA-sourced project homepage at `/` and About page at `/server/about`, with current health and implementation status.
- Current implementation help at `/server/help`, with links to the live health interfaces and implementation limits.
- Privacy policy at `/server/privacy` and a versioned JSON mirror populated from the available privacy settings and built-in policy text.
- Built-in Terms of Service at `/server/terms` and matching JSON API at `/api/{api_version}/server/terms` (default version `v1`).
- Built-in security disclosure policy at `/server/security/policy` and matching Markdown API at `/api/{api_version}/server/security/policy` (JSON by default, raw Markdown for text requests).
- Configured DPO contact page at `/server/dpo` and JSON API at `/api/{api_version}/server/dpo`; the address falls back to the public general contact, and the admin address is never shown.
- Guest theme and language preference controls, consent and CCPA settings, reset, and stateless preference sync at `/server/preferences` and `/server/preferences/sync`, with versioned API reads, saves, export, and import. The preference pages and shared error messages are translated; most other page and command output remains English.
- Permanent `/server` redirect to `/server/about`; public stylesheets are embedded in the server binary.
- Themed not-found pages, canonical API 404 responses, and panic-safe server error responses.
- Versioned and unversioned health APIs at `/api/{api_version}/server/healthz` (default version `v1`) and `/api/healthz`.
- Health responses in HTML, JSON, and plain text according to the request's `Accept` header and user agent.
- Optional built-in I2P eepsite using a managed `i2pd` process or configured SAM bridge, with authenticated settings and explicit public-address exposure control.
- Layered YAML configuration from `server.yml`, sorted `server.d/` drop-ins, and `secrets.yml`, with path, port, mode, and HTTP-limit validation.
- A server-rendered first-run setup wizard that creates a pending primary admin, issues one-time profile credentials, configures server and TLS/ACME settings, enrolls TOTP when selected, and activates the account only after required steps complete. Root can start credentials recovery or separately reset the primary admin's MFA with `--maintenance setup`; passkey enrollment and cluster-wide recovery coordination remain unfinished.
- First-run configuration and platform-aware config, data, cache, log, database, and backup directory selection.
- Separate owner-restricted SQLite server and user databases with WAL mode, serialized writes, health probes, and idempotent starter schemas.
- A `--status` check for the local health endpoint and a configurable URL path prefix with `--baseurl`.
- The companion CLI implements API request, interactive terminal, setup/login, configuration, update, and shell completion flows. The public `/api/autodiscover` endpoint identifies the server and publishes checksummed release metadata for operator-provisioned CLI and agent binaries; account authentication, native GUI, and project-specific user/org discovery remain incomplete.
- The companion agent provides registration, status, connection testing, health metrics, buffering, checksum-verified updates, and shared shell integration. The server implements enrollment, reporting, signed policy delivery, and protected agent administration. Package, service, certificate, firewall, and security-event collection remain unavailable.
- `make test` runs shell checks, Rust formatting/lint/dependency checks, all target tests, coverage enforcement, and the Docker-based local-platform musl binary and HTTP smoke checks in `tests/run_tests.sh`. The smoke suite checks server, CLI, and agent help/version/rename behavior, health representations, and operator-token authentication.

## Production

Casad does not yet have a production installation path or published release. Do not deploy this implementation as an identity or infrastructure service.

## Client

The `casad-cli` and `casad-agent` binaries provide client-side flows. The CLI supports `request METHOD PATH [JSON]`, interactive terminal setup/login/status, API-token configuration, update checks, and shell completions; automatic profile selection, account authentication, binary update manifests, and native desktop GUI support remain incomplete. The agent supports enrollment, status, connection tests, health-metric reporting, offline buffering, verified updates, and signed declarative collection-policy validation/application. Server agent APIs and administration pages are available. Unix filesystem collection is limited to metadata from locally approved directories. Package/service/certificate/firewall inventory and security-event reporting are unfinished; these binaries are not production-ready.

## Configuration

The server reads `server.yml`, ordered YAML files in `server.d/`, and `secrets.yml` from its configuration directory. On first run it creates `server.yml` with the configured port; per-start `--port` and `PORT` overrides are not persisted. The default listen address is `[::]`; the default port is a random available port from `64000` through `64999` on a host and `80` in an application container. `--address` and `--port` override the files; `LISTEN` and `PORT` provide deployment overrides. `--config`, `--data`, `--cache`, `--log`, `--backup`, and `--baseurl` set their corresponding paths or route prefix. Agent enrollment, heartbeats, reports, signed instructions, and audit events persist in the local SQLite server database; broader identity and infrastructure features remain incomplete. Remote databases, production logging, backups, services, general authentication, and full administration described in [AI.md](AI.md) are not implemented yet.

## API

| Method | Route | Response |
|--------|-------|----------|
| `GET` | `/[baseurl]/api/{api_version}` | Versioned API root; same public discovery document as `/api/autodiscover` |
| `GET` | `/[baseurl]/` | Server-rendered product homepage sourced from IDEA.md |
| `GET` | `/[baseurl]/server` | Permanent redirect to `/[baseurl]/server/about` |
| `GET` | `/[baseurl]/server/about` | About page sourced from IDEA.md |
| `GET` | `/[baseurl]/api/{api_version}/server/about` | Structured About content in JSON or plain text |
| `GET` | `/[baseurl]/server/help` | Operational help for the currently available server features |
| `GET` | `/[baseurl]/api/{api_version}/server/help` | Current help content in JSON |
| `GET` | `/[baseurl]/server/privacy` | Privacy policy with configured data-handling, cookie, retention, and third-party settings |
| `GET` | `/[baseurl]/api/{api_version}/server/privacy` | Privacy policy data in a standard `{ok, data}` JSON envelope |
| `GET` | `/[baseurl]/server/preferences` | Guest theme, language, consent, CCPA, and reset controls |
| `POST` | `/[baseurl]/server/preferences` | CSRF-protected preference, consent, CCPA, and reset actions |
| `GET` | `/[baseurl]/server/preferences/sync` | HTML sync page or negotiated text/JSON export |
| `POST` | `/[baseurl]/server/preferences/sync` | CSRF-protected additive preference import |
| `GET` | `/[baseurl]/server/preferences/sync/import` | Shared-link import for consented preference cookies |
| `GET` | `/[baseurl]/server/{admin_path}/maintenance` | Read-only maintenance status and recovery guidance; renders a sessionless diagnostic shell when the database prevents session verification |
| `GET` | `/[baseurl]/api/{api_version}/server/preferences` | Guest preference values from cookies |
| `POST` | `/[baseurl]/api/{api_version}/server/preferences` | Strict JSON or form preference save without CSRF |
| `GET` | `/[baseurl]/api/{api_version}/server/preferences/sync` | Stateless preference export |
| `GET` | `/[baseurl]/api/{api_version}/server/preferences/sync/import` | Additive preference import result |
| `GET` | `/[baseurl]/server/terms` | Built-in Terms of Service page |
| `GET` | `/[baseurl]/api/{api_version}/server/terms` | Built-in Terms content in JSON |
| `GET` | `/[baseurl]/server/security/policy` | Built-in coordinated-disclosure policy page |
| `GET` | `/[baseurl]/api/{api_version}/server/security/policy` | Built-in Markdown policy in JSON or raw Markdown for text requests |
| `GET` | `/[baseurl]/server/dpo` | Configured DPO contact page with public general-email fallback |
| `GET` | `/[baseurl]/api/{api_version}/server/dpo` | DPO contact in JSON; `privacy_url` resolves from the request origin and base URL, or is `null` when no public origin can be resolved |
| `GET` | `/[baseurl]/server/healthz` | HTML by default; JSON or readable plain text when requested |
| `GET` | `/[baseurl]/api/{api_version}/server/healthz` | JSON by default; raw plain text via `.txt`, `Accept: text/plain`, or a recognized HTTP tool |
| `GET` | `/[baseurl]/api/{api_version}/server/healthz.txt` | Flat machine-oriented health values |
| `GET` | `/[baseurl]/api/healthz` | Unversioned health alias with the same API formats |

`[baseurl]` is the value configured by `--baseurl` or `server.baseurl`; omit that segment when the value is `/`.

The current server initializes separate local SQLite server and user databases, but reports `maintenance` and returns HTTP `503` while cache, disk, and scheduler checks are unavailable. Replace `YOUR_SERVER` with the address of a running instance. The examples use the default API version `v1` and base URL `/`; configure another version with `server.api_version`:

```bash
curl -q -LSsf https://YOUR_SERVER/server/healthz
curl -q -LSsf -H "Accept: application/json" https://YOUR_SERVER/api/v1/server/healthz
curl -q -LSsf https://YOUR_SERVER/api/v1/server/healthz.txt
```

## Other

### Product requirements

AI.md is the authoritative implementation specification. IDEA.md defines the product and its domain-specific behavior; implementation follows AI.md wherever they differ. TODO.AI.md tracks unfinished project work, while `~/Projects/github/claudemgr/TODO.TEMPLATES.md` is reserved for contradictions inside AI.md.

## Development

Build and Rust validation run inside the required Docker toolchain; do not install Rust on the host. Run the complete current test target with:

```bash
make test
```

The target runs shell checks, Rust formatting and linting, dependency advisory checks, unit tests, coverage enforcement, and local-platform Linux binary/HTTP smoke checks. Runtime build output and caches are stored outside the checkout under the project-scoped temporary directory.

## Disclaimer

This software is provided "as is" without warranty of any kind. Use at your own risk.

- **No Warranty**: The authors are not responsible for damages, data loss, or issues arising from use of this software.
- **Not Professional Advice**: This software does not constitute legal, financial, medical, or other professional advice.
- **Third-Party Services**: If this software connects to external services, their terms apply separately.
- **Security**: No software is guaranteed to be free of vulnerabilities.
- **Production Use**: Evaluate thoroughly before deploying in production environments.

By using this software, you acknowledge that you have read and understood this disclaimer.

## License

MIT — see [LICENSE.md](LICENSE.md).
