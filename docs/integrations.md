# Integrations

Casad does not yet integrate with the directory, mail, DNS, client-platform,
or external identity providers described in [IDEA.md](https://github.com/webappsrust/casad/blob/main/IDEA.md).
The domain directory remains the planned authority for domain identity;
external identity federation must not replace it.

## Model Context Protocol

The server has a partial Streamable HTTP MCP endpoint for public read
operations. It is available at `/api/{api_version}/server/mcp`, `/api/mcp`,
and `/mcp`; the versioned route defaults to `v1`. The endpoint currently
exposes the registered About, Help, Privacy, Terms, DPO, security-policy, and
health reads through `tools/list` and `tools/call`. See the [API reference](api.md)
and the server's `/server/help/mcp` page for the current connection details.

Every MCP request requires the Server Admin Bearer token. The current service
does not support user, organization, or scoped tokens, and it does not treat
browser cookies as authentication. An `Origin` is accepted when it exactly
matches a configured non-wildcard `web.cors` entry or `server.public_origin`, or
when it is an HTTPS origin for a normalized `DOMAIN` host. `DOMAIN` entries are
cleaned once at router startup: the scheme, path, query, fragment, numeric port,
and trailing dot are removed, and the host is lowercased. MCP origin checks
never compare an `Origin` with the request `Host`; the wildcard CORS default
does not authorize MCP origins. Listener-aware scheme selection, own-origin
resolution through trusted proxies and local interface addresses, per-operation
rate limiting, audit attribution, and the full IDEA.md API-derived tool catalog
are not implemented.

## Other protocols and providers

No external identity federation, native client association, webhook, mail,
DNS, or device-management integration is currently available. The public
`/api/autodiscover` endpoint provides server and API version metadata, public
origins, exposed overlay addresses, update requirements, and checksummed CLI
and agent release manifests. Operators provision the files under
`{data_dir}/cli/` and `{data_dir}/agent/`; the server validates the manifest
and file hash before publishing or serving a binary. CLI downloads are public
unless `cli.binary_download.require_auth` is enabled. Agent downloads require
the registered agent token.
The first-party agent enrollment, heartbeat, report, and signed-policy APIs
are implemented, and the Server Admin agent pages can issue credentials and
manage collection policies. Account-auth APIs remain unavailable, so the
companion CLI's login workflow does not complete end to end with this server.
The agent can connect when given an explicit server URL and enrollment token.
Implemented integrations will be documented here with protocol, supported
versions, configuration, trust boundaries, and failure behavior.
