# Casad Documentation

Casad is a self-hosted domain identity and infrastructure platform with server binaries for Linux amd64/arm64 and FreeBSD amd64. Its companion CLI and telemetry agent target Linux, macOS, and Windows amd64/arm64, plus FreeBSD amd64. [AI.md](https://github.com/webappsrust/casad/blob/main/AI.md) is the authoritative implementation specification; [IDEA.md](https://github.com/webappsrust/casad/blob/main/IDEA.md) defines the product and domain-specific behavior, subject to AI.md where the files differ.

## Implementation status

The first-run setup wizard creates a pending primary admin, issues one-time
profile credentials, configures server and TLS/ACME settings, supports setup-
scoped TOTP enrollment, and activates the admin only after required steps are
complete. Root can start credentials recovery or separately clear the primary
admin's MFA factors; passkey enrollment and cluster-wide recovery coordination
are unfinished.

The public Help page at `/server/help` documents the current health interfaces, available pages, maintenance responses, and production-readiness limit; `/api/{api_version}/server/help` returns the same structured content (`v1` by default). Guest theme and language preferences, consent controls, reset, and stateless sync are available under `/server/preferences`; browser writes use CSRF and same-origin checks.

The current Rust server renders public pages and health endpoints, layered configuration, local SQLite stores, and a partial Streamable HTTP MCP service. It also implements agent enrollment, heartbeat and report APIs, signed collection-policy delivery, protected agent administration pages, and public `/api/autodiscover` metadata, and generated `/llms.txt` discovery from eligible API routes. MCP currently accepts only the operator Bearer token; account and scoped-token authentication, the complete route-derived tool catalog, full OpenAPI and llms.txt conformance, and rate-limit/audit parity remain unfinished. The DPO API resolves `privacy_url` from the request origin and configured base URL when an origin is available, and returns `null` only when no public origin can be resolved. The companion CLI has request, setup/login, terminal UI, update-check, configuration, and shell-completion flows; binary update manifests and account authentication remain incomplete. The agent supports bounded Unix filesystem metadata collection from locally approved directories; other listed telemetry sources remain unavailable. The health endpoints report maintenance while cache, disk, and scheduler checks are unavailable. The server `--status` command checks local health. The rest of the product page inventory, infrastructure integrations, and production installation are not implemented, so this build is not suitable for production use. Remaining implementation is tracked in [TODO.AI.md](https://github.com/webappsrust/casad/blob/main/TODO.AI.md).

## Product scope

The current browser UI includes guest theme and language preference controls, consent and CCPA settings, and stateless preference sync. Six locale catalogs are embedded, the page shell, preference pages, and shared error messages are localized, and the CLI and agent send the selected language to the server. Most other page copy and all CLI/agent output remain English, so full translation coverage is unfinished. The route and configuration inventory is also incomplete; the target product includes a browser administration control plane, a domain-user portal, Linux/FreeBSD server deployment, and cross-platform companion CLI and telemetry agent. Domain authentication remains the responsibility of each supported operating system's native platform flow.

## Quick Start

Casad does not yet have a supported user installation or production deployment.
For contributor verification, install Docker and run `make test` from the
repository root. This checks the current implementation; it does not install
or start a production service.

## Features

- Server-rendered homepage, About, Help, Privacy, Terms, disclosure-policy, and DPO
  contact pages, with JSON APIs for the documented public pages.
- Guest theme and language preferences, consent controls, reset, and stateless sync; web writes use CSRF and same-origin validation.
- Public health endpoints in HTML, JSON, and plain text.
- Optional built-in I2P eepsite with managed `i2pd` or configured SAM, an authenticated administration page, and explicit public-address exposure control.
- Empty Atom and RSS feeds for installations with no public item resource; both
  resolve absolute URLs per request and return cache validators.
- Layered YAML configuration and separate local SQLite stores.
- Companion CLI flows and telemetry-agent enrollment/report/policy APIs; general
  account discovery and authentication remain incomplete.

## Documentation

- [Installation status](installation.md)
- [Configuration](configuration.md)
- [API reference](api.md)
- [CLI](cli.md)
- [Administration](admin.md)
- [Security](security.md)
- [Integrations](integrations.md)
- [Development](development.md)
- [Translation](translating.md)

## Links

- [Source repository](https://github.com/webappsrust/casad)

## License

Casad is licensed under the MIT License. See the repository's
[LICENSE.md](https://github.com/webappsrust/casad/blob/main/LICENSE.md).
