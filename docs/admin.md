# Administration

The complete Casad administration control plane is not implemented. The
server-rendered first-run wizard at `/server/{admin_path}/setup` creates the
pending primary admin, configures the initial server, enrolls TOTP when chosen,
and activates the account after all required steps are saved. It uses the
one-time setup token until completion and does not create a session. A
credentials-scope recovery token opens a password reset for the existing primary
administrator, revokes its profile tokens and sessions, and discloses one
replacement profile token once. A restore-scope token only records verification
and returns the administrator to sign in with the existing credentials. Both
flows append their authoritative event to `audit.log` before removing the
recovery marker. Cluster-wide recovery marker and claim handling is not yet
implemented.

The root-only `casad --maintenance setup` command starts credentials recovery
after the operator types `credentials` again to confirm, or clears the primary
admin's MFA factors after a separate `mfa` confirmation. The MFA operation
removes TOTP, passkey, and recovery-key records in one users database
transaction, then appends `admin.mfa_recovered` to `audit.log`. It does not
issue a setup token or change the password. The credentials operation issues a
setup token once on the interactive terminal; `casad --maintenance setup-token`
can rotate that token without changing its recovery scope.

The token form is `POST /server/{admin_path}/setup`, paired with
`POST /api/{api_version}/server/{admin_path}/setup/verify`. Credentials recovery
uses the CSRF-protected `POST /server/{admin_path}/setup/recovery` form and
`POST /api/{api_version}/server/{admin_path}/setup/recovery` with a setup-token
Bearer credential.

The current authenticated Server Admin pages include the dashboard at
`/server/{admin_path}`, server information at `/server/{admin_path}/info`, and
agent management at `/server/{admin_path}/agents`. The status endpoint at
`/server/{admin_path}/status` requires an enabled Server Admin session and
returns `running`, `pending_restart`, and `restart_reason` with `private,
no-store` caching. The dashboard displays a restart warning and the changed
setting names while a restart is pending. Protected pages require an enabled
Server Admin session. The information page shows the application
version, build commit and date, Rust version, runtime OS and architecture,
configured mode, and database, cache, disk, and scheduler health states.

The agent area supports listing agents, creating a time-limited enrollment
token, viewing agent details and recent metrics, editing tags, issuing signed
collection policies, regenerating an agent token, and removing an agent after
confirmation. The add and detail pages use CSRF-protected POST forms. Its
paired API is documented in the [API reference](api.md).

The `/server/{admin_path}/admins` page lets an authenticated administrator
create anonymous Server Admin invitations, list invitations they created, and
revoke their own active invitations. The create form is CSRF-protected and
shows the invitation URL once after creation. New invitations expire after
seven days by default; the administrator can choose a future UTC RFC 3339
expiry, a finite use limit from 1 through 100, or an explicitly unlimited
limit. The public `/server/auth/invite/server/{token}` page accepts an invite
and creates an active administrator only when the invitation is valid and the
username and email are unused. Invitation codes are stored only as hashes.
The matching JSON endpoints and response envelopes are listed in the
[API reference](api.md).

The security administration area also provides report review and status
updates at `/server/{admin_path}/security/reports`, editable disclosure policy
and acknowledgment pages, and PGP keypair management. Keypair actions use
separate CSRF-protected forms; PGP rotation and private-key export require
fresh authentication and are audited. If the database is unavailable, these
pages return the shared themed 503 page response instead of a bare text error.

The `/server/{admin_path}/branding` page edits the display name, tagline,
metadata description, logo and favicon references, default theme and accent,
SEO metadata, social cards, and all supported site verification codes. The
page validates provider codes and custom verification tags on save, and the
single-instance configuration reloads without restarting the server. Cluster
mode returns an unavailable response until the shared configuration database
adapter is implemented. Logo, favicon, and
OpenGraph image values may be HTTPS URLs, supported data URIs, or safe local
asset names; the paired API is `GET` and `PATCH
/api/{api_version}/server/{admin_path}/branding`.

The network section includes `/server/{admin_path}/network/i2p` and its paired
API for provider status, `enabled`, `binary`, and `sam_address` settings,
validation, restart, and destination regeneration. `i2p.expose` remains a
separate configuration-only publication control. Status displays the local
I2P address to authenticated administrators even while public surfaces keep it
hidden.

The read-only `/server/{admin_path}/web/well-known` page lists the supported
`/.well-known/*` resources, their tier, source, current availability, content
type, and exact served body. It has no settings or mutation controls. The
paired GET APIs return the metadata and preview one entry by filename; unknown
entries return `404`. `security.txt` is generated from current disclosure
settings, `llms.txt` is generated from current branding and registered API
routes, and `pgp-key.asc` is available only when a public key is configured.

The read-only `/server/{admin_path}/maintenance` page shows active maintenance
status, recovery attempts, operator guidance, and the self-healing retry values.
When the database is unavailable and the session cannot be checked, the route
renders a sessionless diagnostic shell with health details and recovery guidance.
The page has no action or settings form; maintenance clears after self-healing
or an operator restart.

This area does not provide the broader administration described in IDEA.md:
domain setup, users and groups, service roles, deployment readiness, service
configuration, backup and recovery, or production lifecycle management remain
unfinished. See [TODO.AI.md](https://github.com/webappsrust/casad/blob/main/TODO.AI.md)
for the implementation backlog. Do not use this build to manage production
identity or infrastructure.
