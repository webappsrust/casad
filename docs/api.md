# API

The current server implements the public homepage, About, Help and MCP help pages, a partial Streamable HTTP MCP endpoint, Privacy, built-in Terms and security disclosure policy pages, the configured DPO contact page, guest theme preferences, and health endpoints. The product route inventory is in [IDEA.md](https://github.com/webappsrust/casad/blob/main/IDEA.md#api-routes); those routes are not yet available unless listed below.

| Method | Route | Purpose |
|--------|-------|---------|
| `GET` | `/` | Product homepage rendered from the IDEA.md `### Homepage` content and current health state |
| `GET` | `/server` | Permanent redirect to `/server/about` (includes any configured base URL) |
| `GET` | `/server/about` | Project description and implementation state from IDEA.md |
| `GET` | `/api/{api_version}/server/about` | Structured About content in a standard `{ok, data}` JSON envelope or plain text |
| `GET` | `/api/{api_version}/server/auth/check` | Validates the operator Bearer token and returns `{ "kind": "operator" }`; invalid or missing tokens return `401` with `WWW-Authenticate: Bearer` |
| `GET` | `/server/help` | Operational help for the current implementation and available health endpoints |
| `GET` | `/server/help/mcp` | MCP connection instructions and current implementation availability |
| `POST` | `/api/{api_version}/server/mcp` | Streamable HTTP MCP endpoint (protocol revision `2026-07-28`) |
| `POST` | `/api/mcp` | Direct alias for the current-version MCP endpoint |
| `POST` | `/mcp` | Root MCP alias |
| `GET` | `/api/{api_version}/server/help` | Current help content in a standard `{ok, data}` JSON envelope |
| `GET` | `/server/privacy` | Public privacy policy populated from `server.privacy` and built-in policy text |
| `GET` | `/api/{api_version}/server/privacy` | Privacy summary, cookie categories, sharing, retention, third-party services, and CCPA applicability |
| `GET` | `/server/preferences` | Guest theme/language, consent, CCPA, and reset controls |
| `POST` | `/server/preferences` | CSRF-protected preferences, consent, CCPA, or reset action |
| `POST` | `/server/consent` | CSRF-protected cookie-consent update |
| `POST` | `/server/ccpa` | CSRF-protected CCPA opt-out or opt-in update |
| `GET` | `/server/preferences/sync` | Sync page with export URL/code; negotiates HTML, plain text, or JSON |
| `POST` | `/server/preferences/sync` | CSRF-protected additive import from the `code` form field |
| `GET` | `/server/preferences/sync/import` | Shared-link import; returns `303` and sets only consented preference cookies |
| `GET` | `/api/{api_version}/server/preferences` | Current guest preferences from cookies |
| `POST` | `/api/{api_version}/server/preferences` | Partial JSON or form save; `400 VALIDATION_FAILED` when no supplied value is valid |
| `GET` | `/api/{api_version}/server/preferences/sync` | Stateless export URL and code |
| `GET` | `/api/{api_version}/server/preferences/sync/import` | Additive import; invalid values do not fail the request |
| `GET` | `/server/terms` | Built-in Terms of Service page rendered in the shared public shell |
| `GET` | `/api/{api_version}/server/terms` | Built-in Terms content in a standard `{ok, data}` JSON envelope |
| `GET` | `/server/security/policy` | Built-in coordinated-disclosure policy page |
| `GET` | `/api/{api_version}/server/security/policy` | Built-in Markdown policy in a standard `{ok, data}` JSON envelope, or raw Markdown when text is requested |
| `GET` | `/server/dpo` | DPO contact page from `server.contact.dpo.*`, with public general-email fallback; never displays the admin address |
| `GET` | `/api/{api_version}/server/dpo` | DPO contact JSON (`name`, `email`, `privacy_url`); the URL is `null` until request-origin resolution is available |
| `GET` | `/server/healthz` | Browser-facing health page with JSON and readable text negotiation |
| `GET` | `/api/{api_version}/server/healthz` | Versioned health response |
| `GET` | `/api/{api_version}/server/healthz.txt` | Flat, machine-oriented health values |
| `GET` | `/api/healthz` | Unversioned health alias |
| `GET` | `/api/healthz.txt` | Unversioned plain-text alias |

Unmatched browser paths return a themed HTML `404`; unmatched `/api/**` paths return the canonical `{ "ok": false, "error": "NOT_FOUND", "message": "..." }` response. Server-side panics are recovered into a safe `500` response. The token-check and MCP routes accept only the built-in operator Bearer token. Other product authentication and validation are not implemented.

The MCP endpoint is mounted at all three paths above. It requires an
`Authorization: Bearer` credential on every request, ignores cookies, rejects
legacy `initialize` handshakes, and accepts protocol revision `2026-07-28`.
`tools/list` and `tools/call` expose the public read operations registered in
the shared API catalog. The current token validator accepts only the Server
Admin `adm_` token; user, organization, and scoped token types are not yet
implemented. Current MCP origin checks accept exact explicit `web.cors`
entries, or HTTPS `DOMAIN` origins when the origin authority matches the
request `Host`; the wildcard CORS fallback does not authorize MCP origins.
Request-origin resolution from trusted-proxy context is not implemented yet.
The catalog and tool set do not yet cover the full IDEA.md API
inventory, and OpenAPI/GraphQL generation, full MCP middleware parity, and
operation-level rate limiting and audit attribution remain unfinished.

## Response formats

The frontend health route returns HTML by default, JSON for an explicit `Accept: application/json`, and human-readable text for `Accept: text/plain` or a recognized HTTP tool such as curl. Ordinary API routes return JSON by default, raw text for an explicit `Accept: text/plain` or a recognized HTTP tool, and raw text for `.txt` paths. MCP routes are always JSON and ignore content negotiation. An explicit supported `Accept` value takes priority over user-agent detection on negotiated routes.

The JSON response is a bare health object. Its fields include project metadata, overall status, version/build/runtime values, cluster and feature state, component checks, and aggregate request statistics. The current build creates separate local SQLite server and user databases, but reports `status: maintenance` and HTTP `503` while cache, disk, and scheduler checks are unavailable. Its maintenance reason is `scheduler_unavailable`; recovery retries are not implemented yet.

The `features.tor.hostname` and `features.i2p.hostname` fields are empty unless the matching service is enabled, healthy, and explicitly allowed for public exposure by `server.tor.expose` or `server.i2p.expose`. This build does not yet provide either overlay service.

`{api_version}` is read from `server.api_version` and defaults to `v1`. For a
healthy deployed instance, replace `YOUR_SERVER` with its public URL:

```bash
curl -q -LSsf https://YOUR_SERVER/server/healthz
curl -q -LSsf -H "Accept: application/json" https://YOUR_SERVER/api/v1/server/healthz
curl -q -LSsf https://YOUR_SERVER/api/v1/server/healthz.txt
```

General account authentication, complete route-specific error handling,
OpenAPI, GraphQL, and the remaining public and administrative API routes are
not implemented yet.
