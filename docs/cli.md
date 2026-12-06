# Companion CLI

The `casad-cli` companion binary implements API request construction, terminal
setup and login flows, configuration and token persistence, update checks,
health-based cluster discovery, and shell completions. The native desktop GUI
and server name-type discovery for unprefixed `--user NAME` are incomplete.
The current Casad server does not expose the required `/api/autodiscover`
endpoint, so the CLI rejects it as a server and its request, setup, login,
update, and cluster flows cannot yet work end to end with this server.

The CLI accepts generic API requests in the form:

```sh
casad-cli request GET /api/v1/server/healthz
casad-cli --output json request POST /api/v1/example '{"value":"example"}'
```

These show the command shape only; they require a server that implements the
AI.md autodiscovery contract and the requested route.

An API token may be provided with `--token`, `--token-file`, `CASAD_TOKEN`, or
`TOKEN`; tokens supplied on the command line or in environment variables are
not copied to the configuration file. `--config` selects a named profile, and
interactive setup/login can save settings with owner-only permissions after
the server passes discovery and authentication checks. The current server does
not yet meet those checks.

With no command, a terminal session opens the interactive TUI for setup, login,
health, help, and quit actions. The server, CLI, and agent share
`--shell completions SHELL` and `--shell init SHELL`: completions support bash,
zsh, fish, and PowerShell; initialization also supports sh, dash, and ksh.

The agent binary supports enrollment, status, connectivity checks, health
metrics, a durable offline buffer, and checksum-verified updates. The server
does not yet implement the required enrollment, report, and release APIs, so
those flows are not currently usable end to end. Neither binary provides
domain login or arbitrary remote command execution. See [AI.md Part 33](https://github.com/webappsrust/casad/blob/main/AI.md#part-33-client--agent)
for the full required contract and current implementation backlog.

The current agent sample includes CPU, memory, aggregate disk and network
counters, load averages, OS and kernel details, hostname, architecture, and
process count. It also includes a bounded inventory of local user and group
names and IDs. It does not yet collect the product-required package,
service/update, certificate, or firewall inventory. The agent also
does not yet install or manage an operating-system service, print the required
startup banner, or apply server collection policies. `casad-agent --status`
reports the configured agent state when it has no token; with a token it checks
the configured server health and agent authentication endpoints. It exits
unsuccessfully if either endpoint returns a non-success HTTP status.
