# Administration

The complete Casad administration control plane is not implemented. The current
server does provide a limited Server Admin area for managing agents at
`/server/{admin_path}/agents`. It requires an enabled Server Admin session.

The agent area supports listing agents, creating a time-limited enrollment
token, viewing agent details and recent metrics, editing tags, issuing signed
collection policies, regenerating an agent token, and removing an agent after
confirmation. The add and detail pages use CSRF-protected POST forms. Its
paired API is documented in the [API reference](api.md).

This area does not provide the broader administration described in IDEA.md:
domain setup, users and groups, service roles, deployment readiness, service
configuration, backup and recovery, or production lifecycle management remain
unfinished. See [TODO.AI.md](https://github.com/webappsrust/casad/blob/main/TODO.AI.md)
for the implementation backlog. Do not use this build to manage production
identity or infrastructure.
