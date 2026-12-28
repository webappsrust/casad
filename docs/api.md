# API

The current server implements the public pages, guest preferences, health endpoints, unauthenticated server autodiscovery, first-run setup APIs, agent APIs, owner-scoped Server Admin invitations, I2P settings, and the disclosure-report pages and contact submission flow listed below. The product route inventory is in [IDEA.md](https://github.com/webappsrust/casad/blob/main/IDEA.md#api-routes); many product routes remain unavailable.

| Method | Route | Purpose |
|--------|-------|---------|
| `GET` | `/api/{api_version}` | Versioned API root; returns the same public discovery document as `/api/autodiscover` |
| `GET` | `/` | Product homepage rendered from the IDEA.md `### Homepage` content and current health state |
| `GET` | `/server` | Permanent redirect to `/server/about` (includes any configured base URL) |
| `GET` | `/server/about` | Project description and implementation state from IDEA.md |
| `GET` | `/server/security` | Security disclosure overview and configured reporting channels |
| `GET` | `/server/contact` | Accessible report form chooser and type-specific forms |
| `POST` | `/server/contact` | CSRF-protected two-step contact or security report submission |
| `GET` | `/server/security/policy` | Sanitized disclosure policy page |
| `GET` | `/server/security/thanks` | Public security acknowledgments |
| `GET` | `/server/security/report/{tracking_id}` | One-shot security report status page; requires its tracking token |
| `GET` | `/.well-known/security.txt` | RFC 9116 disclosure contacts and policy expiry |
| `GET`, `HEAD` | `/.well-known/llms.txt` | Generated AI discovery document with eligible API routes, contacts, and the request-resolved `/mcp` URL with Server Admin token guidance |
| `GET`, `HEAD` | `/llms.txt` | Alias for `/.well-known/llms.txt` |
| `GET` | `/.well-known/pgp-key.asc` | Configured security report public key, or not found until configured |
| `GET` | `/api/{api_version}/server/{admin_path}/web/well-known` | Server Admin bearer authenticated metadata for supported well-known resources |
| `GET` | `/api/{api_version}/server/{admin_path}/web/well-known/preview/{name}` | Server Admin bearer authenticated exact preview for a supported well-known resource |
| `GET`, `HEAD` | `/feed.xml` | Empty Atom 1.0 feed; Casad has no public item resource |
| `GET`, `HEAD` | `/rss.xml` | Empty RSS 2.0 feed with the same public item set |
| `GET`, `HEAD` | `/robots.txt` | Generated crawler rules from `web.robots.allow` and `web.robots.deny`, with a request-resolved sitemap URL when an origin is available |
| `GET`, `HEAD` | `/sitemap.xml` | Generated sitemap or sitemap index from allowed public page registry entries |
| `GET`, `HEAD` | `/sitemap-{n}.xml` | One split sitemap file; returns 404 while the sitemap is unsplit or when the index is out of range |
| `GET` | `/api/{api_version}/server/about` | Structured About content in a standard `{ok, data}` JSON envelope or plain text |
| `GET` | `/api/{api_version}/server/contact` | Contact form descriptors, per-request CAPTCHA challenge and form token; includes the security form only for a valid `security_id` |
| `POST` | `/api/{api_version}/server/contact` | Two-step review and confirmation for contact and security reports; delivery occurs only on confirmed submission |
| `GET` | `/api/{api_version}/server/security` | Request-resolved disclosure channels, expiry, public-key metadata, and public page URLs |
| `GET` | `/api/{api_version}/server/security/thanks` | Public acknowledgment entries |
| `GET` | `/server/docs/swagger` | Swagger UI for the generated public OpenAPI document; text browsers receive a server-rendered operation list |
| `GET` | `/api/{api_version}/server/swagger` | Generated OpenAPI 3.1 JSON for catalog entries with typed request and response contracts |
| `GET` | `/api/swagger` | Direct alias for the current-version OpenAPI document |
| `GET` | `/server/docs/graphql` | GraphiQL explorer; text browsers receive a GET form and endpoint link |
| `GET`, `POST` | `/api/{api_version}/server/graphql` | GraphQL query endpoint; the code-first schema exposes typed public `serverAbout`, `serverHelp`, `serverMcpHelp`, `serverTerms`, `serverDpo`, `serverSecurityPolicy`, `autodiscover`, and `health` queries |
| `GET`, `POST` | `/api/graphql` | Direct aliases for current-version GraphQL query transport |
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
| `POST` | `/api/{api_version}/server/{admin_path}/admins/invite` | Create an anonymous Server Admin invitation; `max_uses` defaults to 1, accepts 1–100, or 0 for explicitly unlimited use; `expires_at` defaults to seven days and may be null for no expiry; returns the one-time URL in the standard `{ok, data}` envelope |
| `GET` | `/api/{api_version}/server/{admin_path}/admins/invites` | List only invitations created by the authenticated Server Admin; URLs and token hashes are never returned |
| `DELETE` | `/api/{api_version}/server/{admin_path}/admins/invites/{id}` | Revoke the caller's invitation; returns `404` for an invitation owned by another administrator |
| `GET` | `/api/{api_version}/server/auth/invite/server/{token}` | Validate an anonymous Server Admin invitation without disclosing its owner |
| `POST` | `/api/{api_version}/server/auth/invite/server/{token}` | Accept an invitation with `username`, `email`, and `password`; atomically consumes the invitation and creates the active administrator; returns only the username, masked email, and status |
| `GET` | `/server/{admin_path}/admins` | Protected administrator page for the caller's invitations and one-time link creation |
| `POST` | `/server/{admin_path}/admins/invite` | CSRF-protected invitation form action; redirects back with the new URL shown once |
| `POST` | `/server/{admin_path}/admins/invites/{id}/revoke` | CSRF-protected revoke action for the caller's invitation |
| `GET` | `/server/auth/invite/server/{token}` | Public invitation acceptance form; unavailable or invalid invitations do not disclose account data |
| `POST` | `/server/auth/invite/server/{token}` | Public HTML form action that validates policy, creates the administrator, and redirects to sign-in |
| `GET` | `/server/{admin_path}/agents` | Protected agent administration list |
| `GET` | `/server/{admin_path}/agents/add` | Protected agent enrollment form |
| `POST` | `/server/{admin_path}/agents` | CSRF-protected agent enrollment-token creation |
| `GET` | `/server/{admin_path}/agents/{agent_id}` | Protected agent detail and collection-policy form |
| `GET` | `/server/{admin_path}/maintenance` | Read-only maintenance status and recovery guidance; returns a sessionless diagnostic shell when the database prevents session verification |
| `GET` | `/server/{admin_path}/security/reports` | Protected disclosure report list, optionally filtered by status |
| `GET` | `/server/{admin_path}/security/reports/{tracking_id}` | Protected report detail; report content is decrypted in memory and view is audited |
| `POST` | `/server/{admin_path}/security/reports/{tracking_id}` | CSRF-protected status, severity, researcher comment, disclosure date, and CVE update |
| `GET`, `POST` | `/server/{admin_path}/security/policy` | Protected disclosure policy editor and CSRF-protected save/reset |
| `GET`, `POST` | `/server/{admin_path}/security/thanks` | Protected acknowledgment editor and CSRF-protected per-entry update |
| `GET` | `/server/{admin_path}/security/keypair` | Protected public-key status and keypair management page |
| `POST` | `/server/{admin_path}/security/keypair/generate` | Generate a project PGP keypair and publish it to configured keyservers |
| `POST` | `/server/{admin_path}/security/keypair/publish` | Retry pending keyserver publications for the active public key |
| `POST` | `/server/{admin_path}/security/keypair/rotate` | Fresh-authenticated PGP key rotation with typed confirmation and audit |
| `POST` | `/server/{admin_path}/security/keypair/import` | Fresh-authenticated PGP key import with identity review and audit |
| `POST` | `/server/{admin_path}/security/keypair/export` | Fresh-authenticated, audited ASCII-armored private-key download with a one-per-hour limit |
| `POST` | `/server/{admin_path}/security/keypair/delete` | Fresh-authenticated PGP key deletion with typed confirmation and audit |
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
| `GET` | `/api/{api_version}/server/{admin_path}/branding` | Server Admin Bearer token; read the full branding, SEO, theme, and site-verification settings object |
| `PATCH` | `/api/{api_version}/server/{admin_path}/branding` | Server Admin Bearer token; partial nested settings update. Unknown key is `400`, invalid value is `422`, decoded image over 256 KiB is `413`, unavailable cluster config sync is `503`; response contains the updated settings |
| `GET` | `/server/{admin_path}/branding` | Authenticated Server Admin branding and SEO editor |
| `POST` | `/server/{admin_path}/branding` | CSRF-protected branding and SEO save; multipart image upload supported; changes are applied without restart |
| `GET` | `/server/terms` | Built-in Terms of Service page rendered in the shared public shell |
| `GET` | `/api/{api_version}/server/terms` | Built-in Terms content in a standard `{ok, data}` JSON envelope |
| `GET` | `/server/security/policy` | Built-in coordinated-disclosure policy page |
| `GET` | `/api/{api_version}/server/security/policy` | Built-in Markdown policy in a standard `{ok, data}` JSON envelope, or raw Markdown when text is requested |
| `GET` | `/server/dpo` | DPO contact page from `contact.dpo.*`, with `contact.general.email` fallback; never displays the admin address |
| `GET` | `/api/{api_version}/server/dpo` | DPO contact JSON (`name`, `email`, `privacy_url`); the privacy URL resolves from the request origin and base URL, or is `null` when no public origin can be resolved |
| `GET` | `/server/healthz` | Browser-facing health page with JSON and readable text negotiation |
| `GET` | `/healthz` | Optional direct alias to `/server/healthz`, disabled unless `healthz.root.enabled` is true |
| `GET` | `/api/{api_version}/server/healthz` | Versioned health response including `public_ips.ipv4`, `public_ips.ipv6`, and `public_ips.last_checked` when available |
| `GET` | `/api/{api_version}/server/healthz.txt` | Flat, machine-oriented health values |
| `GET` | `/api/healthz` | Unversioned health alias |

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
an origin is trusted. Absolute URL generation accepts direct hosts only from
configured domain or public-origin identities (or the system hostname when
neither is configured). Forwarded host, scheme, and port headers are used only
from a trusted TCP peer; the configured listener port is the fallback.
Trusted-origin learning, inferred wildcard domains, interface-address
fallback, HTTPS listeners, and live URL configuration reload are not
implemented.
The route catalog drives OpenAPI generation and the Swagger page. Contact and
security routes have typed OpenAPI request and response schemas. GraphQL is
code-first and exposes the typed public `serverAbout`, `serverHelp`,
`serverMcpHelp`, `serverTerms`, `serverDpo`, `serverSecurityPolicy`, `apiRoot`,
`autodiscover`, and `health` queries. `apiRoot` returns the same discovery data
as the versioned API root. The GraphQL field names follow the Part 14
operationId mapping. Health checks and statistics are represented as named
entry lists. Autodiscovery release maps are represented as ordered key/value
entry lists, and each value contains its version and SHA-256 checksum.
When no trusted origin resolves,
MCP URLs are root-relative. Personalized preference reads, setup operations,
and unresolved agent contracts are not exposed as GraphQL fields.
The route catalog and tool
set do not yet cover the full IDEA.md API inventory, and full MCP middleware
parity, operation-level rate limiting, and audit attribution remain unfinished.

## Response formats

The frontend health route returns HTML by default, JSON for an explicit `Accept: application/json`, and human-readable text for `Accept: text/plain` or a recognized HTTP tool such as curl. Ordinary API routes return JSON by default, raw text for an explicit `Accept: text/plain` or a recognized HTTP tool, and raw text for `.txt` paths. MCP routes are always JSON and ignore content negotiation. An explicit supported `Accept` value takes priority over user-agent detection on negotiated routes.

The JSON response is a bare health object. Its fields include project metadata, overall status, version/build/runtime values, cluster and feature state, component checks, aggregate request statistics, and `public_ips`. The `public_ips` object reports cached IPv4 and IPv6 addresses when available and the UTC `last_checked` time of the latest refresh attempt. Refresh runs at startup and follows `scheduler.public_ip_refresh.schedule` (default `@every 12h`); setting `scheduler.public_ip_refresh.enabled` to false stops refreshes and retains the cached values. The current build creates separate local SQLite server and user databases, but reports `status: maintenance` and HTTP `503` while cache, disk, and scheduler checks are unavailable. Its maintenance reason is `scheduler_unavailable`; recovery retries are not implemented yet.

The `features.tor.hostname` and `features.i2p.hostname` fields are empty unless the matching service is enabled, healthy, and explicitly allowed for public exposure by `server.tor.expose` or `server.i2p.expose`. I2P is built in and can use a managed `i2pd` process or a configured SAM bridge. Its authenticated settings, validation, restart, and destination-regeneration operations are under `/api/{api_version}/server/{admin_path}/network/i2p`; `i2p.expose` is not editable through that API. Tor service support remains unfinished.

`{api_version}` is read from `server.api_version` and defaults to `v1`. For a
healthy deployed instance, replace `YOUR_SERVER` with its public URL:

```bash
curl -q -LSsf https://YOUR_SERVER/server/healthz
curl -q -LSsf -H "Accept: application/json" https://YOUR_SERVER/api/v1/server/healthz
curl -q -LSsf https://YOUR_SERVER/api/v1/server/healthz.txt
```

General account authentication, complete route-specific error handling, the
remaining public and administrative API routes and GraphQL fields for other
unresolved public reads are not implemented yet.
