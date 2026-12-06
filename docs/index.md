# Casad Documentation

Casad is a self-hosted domain identity and infrastructure platform for Linux and BSD servers. [AI.md](https://github.com/webappsrust/casad/blob/main/AI.md) is the authoritative implementation specification; [IDEA.md](https://github.com/webappsrust/casad/blob/main/IDEA.md) defines the product and domain-specific behavior, subject to AI.md where the files differ.

## Implementation status

The public Help page at `/server/help` documents the current health interfaces, available pages, maintenance responses, and production-readiness limit; `/api/{api_version}/server/help` returns the same structured content (`v1` by default). Guest theme and language preferences, consent controls, reset, and stateless sync are available under `/server/preferences`; browser writes use CSRF and same-origin checks.

The current Rust server renders the IDEA-sourced homepage and About page, a privacy policy and JSON mirror populated from available settings, built-in Terms and coordinated-disclosure policy content, a configured DPO contact page and JSON API, public health endpoints in HTML, JSON, and plain text, limited layered YAML configuration, initial local SQLite server and user stores, and a partial Streamable HTTP MCP service with seven registered public read tools. MCP currently accepts only the operator Bearer token; account and scoped-token authentication, the complete route-derived tool catalog, OpenAPI and llms.txt generation, and rate-limit/audit parity remain unfinished. Basic cookie-consent and CCPA actions exist; policy administration and full settings validation remain unfinished. The DPO contact uses `server.contact.dpo.*`, falls back only to the public general contact, and never exposes the admin address. The DPO API returns `privacy_url: null` because safe per-request origin resolution is not implemented yet. The companion CLI has request, setup/login, terminal UI, update-check, configuration, and shell-completion flows; the agent has enrollment, health-metric, buffering, and update flows. The server does not yet expose `/api/autodiscover` or the required agent endpoints, so neither companion currently works end to end with this server. The health endpoints report maintenance while cache, disk, and scheduler checks are unavailable. The server `--status` command checks local health. Application persistence, administration, the rest of the page inventory, infrastructure integrations, and production installation are not implemented, so this build is not suitable for production use. Remaining implementation is tracked in [TODO.AI.md](https://github.com/webappsrust/casad/blob/main/TODO.AI.md).

## Product scope

The current browser UI includes guest theme and language preference controls, consent and CCPA settings, and stateless preference sync. Six locale catalogs are embedded, the page shell, preference pages, and shared error messages are localized, and the CLI and agent send the selected language to the server. Most other page copy and all CLI/agent output remain English, so full translation coverage is unfinished. The route and configuration inventory is also incomplete; the target product includes a browser administration control plane, a domain-user portal, Linux/BSD server deployment, and cross-platform companion CLI and telemetry agent. Domain authentication remains the responsibility of each supported operating system's native platform flow.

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
- Layered YAML configuration and separate local SQLite stores.
- Companion CLI and telemetry-agent client flows; server-side APIs remain
  incomplete, so neither binary currently works end to end with this server.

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
- [ReadTheDocs site](https://webappsrust-casad.readthedocs.io)

## License

Casad is licensed under the MIT License. See the repository's
[LICENSE.md](https://github.com/webappsrust/casad/blob/main/LICENSE.md).
