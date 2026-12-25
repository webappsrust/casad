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

The current authenticated Server Admin area is limited to managing agents at
`/server/{admin_path}/agents`. It requires an enabled Server Admin session.

The agent area supports listing agents, creating a time-limited enrollment
token, viewing agent details and recent metrics, editing tags, issuing signed
collection policies, regenerating an agent token, and removing an agent after
confirmation. The add and detail pages use CSRF-protected POST forms. Its
paired API is documented in the [API reference](api.md).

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
