# API

The current server implements the public pages, guest preferences, health endpoints, unauthenticated server autodiscovery, first-run setup APIs, agent APIs, protected agent administration pages, and a read-only maintenance page listed below. The product route inventory is in [IDEA.md](https://github.com/webappsrust/casad/blob/main/IDEA.md#api-routes); other routes remain unavailable.

| Method | Route | Purpose |
|--------|-------|---------|
| `GET` | `/` | Product homepage rendered from the IDEA.md `### Homepage` content and current health state |
| `GET` | `/server` | Permanent redirect to `/server/about` (includes any configured base URL) |
| `GET` | `/server/about` | Project description and implementation state from IDEA.md |
| `GET` | `/api/{api_version}/server/about` | Structured About content in a standard `{ok, data}` JSON envelope or plain text |
| `GET` | `/api/autodiscover` | Unversioned public discovery document with project/API versions, public origins, exposed overlay addresses, and checksum-verified CLI/agent release metadata |
| `GET` | `/api/{api_version}/cli/binaries/{filename}` | Stream a checksum-verified CLI release asset; public by default, or requires a Server Admin bearer token when `cli.binary_download.require_auth` is enabled |
| `GET` | `/api/{api_version}/server/auth/check` | Validates the operator Bearer token and returns `{ "kind": "operator" }`; invalid or missing tokens return `401` with `WWW-Authenticate: Bearer` |
| `GET` | `/api/{api_version}/server/{admin_path}/setup` | Read durable first-run step status; requires the setup Bearer token |
| `POST` | `/api/{api_version}/server/{admin_path}/setup/verify` | Verify the setup Bearer token |
| `POST` | `/api/{api_version}/server/{admin_path}/setup/recovery` | Recover the primary admin password and replace all profile tokens; requires a credentials-scope recovery token and returns the new profile token once |
| `POST` | `/server/{admin_path}/setup` | Verify a setup or recovery token; restore scope records verification and redirects to administrator sign in, credentials scope opens the recovery form |
| `POST` | `/server/{admin_path}/setup/recovery` | CSRF-protected password recovery with the hidden setup token and password confirmation; renders the replacement profile token once |
| `POST` | `/api/{api_version}/server/{admin_path}/setup/account` | Create the pending primary admin; the API may generate and disclose its password once |
| `POST` | `/api/{api_version}/server/{admin_path}/setup/token` | Issue a one-time profile token; the API response is its disclosure acknowledgment |
| `POST` | `/api/{api_version}/server/{admin_path}/setup/config` | Save the application title, FQDN, and server mode |
| `POST` | `/api/{api_version}/server/{admin_path}/setup/security` | Save backup-password and two-factor choices |
| `POST` | `/api/{api_version}/server/{admin_path}/setup/totp/setup` | Start setup-scoped TOTP enrollment |
| `POST` | `/api/{api_version}/server/{admin_path}/setup/totp/verify` | Verify TOTP and disclose recovery keys once |
| `POST` | `/api/{api_version}/server/{admin_path}/setup/totp/recovery-keys/ack` | Acknowledge saving recovery keys and activate pending TOTP |
| `POST` | `/api/{api_version}/server/{admin_path}/setup/services` | Save first-run TLS, ACME, and DNS service settings |
| `POST` | `/api/{api_version}/server/{admin_path}/setup/complete` | Activate the primary admin and invalidate the setup token |
| `GET` | `/api/{api_version}/server/{admin_path}/agents` | List agents visible to the Server Admin |
| `POST` | `/api/{api_version}/server/{admin_path}/agents` | Create an agent enrollment token and return it once |
| `POST` | `/api/{api_version}/server/{admin_path}/agents/register` | Registers an agent using an owner-scoped agent token and returns its agent identity and signing key |
| `POST` | `/api/{api_version}/server/{admin_path}/agents/heartbeat` | Authenticated agent heartbeat |
| `POST` | `/api/{api_version}/server/{admin_path}/agents/report` | Authenticated, bounded telemetry report submission |
| `GET` | `/api/{api_version}/server/{admin_path}/agents/policy` | Authenticated retrieval of signed agent instructions |
| `GET` | `/api/{api_version}/server/{admin_path}/agents/agent/binaries/{filename}` | Stream a checksum-verified agent release asset using its registered agent token |
| `GET` | `/api/{api_version}/server/{admin_path}/agents/{agent_id}` | Read an agent visible to the Server Admin |
| `PATCH` | `/api/{api_version}/server/{admin_path}/agents/{agent_id}` | Update agent tags or issue a signed collection policy |
| `DELETE` | `/api/{api_version}/server/{admin_path}/agents/{agent_id}` | Remove an agent and its stored state |
| `POST` | `/api/{api_version}/server/{admin_path}/agents/{agent_id}/token` | Regenerate the agent token and return it once |
| `GET` | `/api/{api_version}/server/{admin_path}/agents/{agent_id}/metrics` | Read bounded recent agent metrics |
| `GET` | `/server/{admin_path}/agents` | Protected agent administration list |
| `GET` | `/server/{admin_path}/agents/add` | Protected agent enrollment form |
| `POST` | `/server/{admin_path}/agents` | CSRF-protected agent enrollment-token creation |
| `GET` | `/server/{admin_path}/agents/{agent_id}` | Protected agent detail and collection-policy form |
| `GET` | `/server/{admin_path}/maintenance` | Read-only maintenance status and recovery guidance; returns a sessionless diagnostic shell when the database prevents session verification |
| `POST` | `/server/{admin_path}/agents/{agent_id}/tags` | CSRF-protected agent-tag update |
| `POST` | `/server/{admin_path}/agents/{agent_id}/policy` | CSRF-protected signed collection-policy issuance |
| `POST` | `/server/{admin_path}/agents/{agent_id}/token` | CSRF-protected token regeneration |
| `POST` | `/server/{admin_path}/agents/{agent_id}/remove` | CSRF-protected agent removal after confirmation |
| `GET` | `/server/help` | Operational help for the current implementation and available health endpoints |
| `GET` | `/server/help/mcp` | MCP connection instructions with registry-backed tools |
| `GET` | `/api/{api_version}/server/help/mcp` | MCP URL, aliases, authentication scheme, registered tools, and project Markdown |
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

Unmatched browser paths return a themed HTML `404`; unmatched `/api/**` paths return the canonical `{ "ok": false, "error": "NOT_FOUND", "message": "..." }` response. Server-side panics are recovered into a safe `500` response. Agent APIs require owner-scoped agent credentials; administration pages require a Server Admin session. The token-check and MCP routes accept only the built-in operator Bearer token.

The operator provisions CLI release files in `{data_dir}/cli/` (or the configured
`cli.binary_download.dir`) and agent release files in `{data_dir}/agent/`.
Each directory contains its binary files, one `version.txt`, and a standard
`sha256.txt` manifest. Discovery and downloads re-check each file's hash;
missing, invalid, oversized, or mismatched assets are omitted or return 404.

The MCP endpoint is mounted at all three paths above. It requires an
`Authorization: Bearer` credential on every request, ignores cookies, rejects
legacy `initialize` handshakes, and accepts protocol revision `2026-07-28`.
`tools/list` and `tools/call` expose the public read operations registered in
the shared API catalog. The current token validator accepts only the Server
Admin `adm_` token; user, organization, and scoped token types are not yet
implemented. Current MCP origin checks accept exact explicit `web.cors`
entries, a validated `server.public_origin`, or HTTPS origins for normalized
`DOMAIN` hosts. It never treats a match with the request `Host` as proof that
an origin is trusted. Listener-aware scheme selection, trusted-proxy origin
learning, and local-interface own-origin resolution are not implemented yet.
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
