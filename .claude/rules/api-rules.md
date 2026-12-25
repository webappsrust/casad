# API Rules (PART 13, 14, 15)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never invent routes, methods, aliases, payload fields, or error codes outside the defined contracts.
- Never leak credentials in URLs, return private health data, or let browser and API authorization differ.
- Never omit HEAD behavior for GET routes or permit a HEAD request to mutate state.
- Never claim TLS, ACME, OpenAPI, GraphQL, or protocol support that is not implemented and verified.

## CRITICAL - ALWAYS DO

- Match the IDEA.md route inventory and AI.md method, versioning, auth, status, envelope, and negotiation rules.
- Validate and bound all request input; return the standard error shape and request identifier.
- Keep health structure and field order canonical, public-safe, and synchronized with its server-rendered page.
- Enforce certificate, TLS, redirect, proxy-trust, and secure-cookie behavior as specified.

## Key rules summary

- Only explicitly specified unversioned standard-protocol endpoints are unversioned; ordinary APIs use the configured API version.
- API behavior must work independently and user-facing capabilities must have a paired authorized browser workflow.
- Route catalogs, mounted handlers, IDEA.md inventories, OpenAPI, GraphQL, MCP schemas, and `llms.txt` must agree; do not use a catalog entry as a substitute for a real handler.
- Supported WebDAV, CalDAV, and CardDAV methods follow their protocol and authorization contracts.

For complete details, see AI.md PART 13, 14, 15.
