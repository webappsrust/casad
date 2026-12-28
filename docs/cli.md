# Companion CLI

The `casad-cli` companion binary implements API request construction, terminal
setup and login flows, configuration and token persistence, update checks,
health-based cluster discovery, and shell completions. The native desktop GUI
and server name-type discovery for unprefixed `--user NAME` are incomplete.
The public `/api/autodiscover` endpoint identifies the project, API version,
public origins, update requirements, and any verified release assets. The
operator provisions CLI assets in `{data_dir}/cli/` or the configured
`cli.binary_download.dir`, using the release binary names, `version.txt`, and
`sha256.txt`; downloads are public unless
`cli.binary_download.require_auth` is enabled. Agent assets live in
`{data_dir}/agent/` and downloads require the registered agent token. Agent
requests can use an explicit server URL
and enrollment token; automatic profile selection and account authentication
remain incomplete.

The CLI accepts generic API requests in the form:

```sh
casad-cli request GET /api/v1/server/healthz
casad-cli --format json request POST /api/v1/example '{"value":"example"}'
```

These show the command shape and require the requested route. Configure the
server URL explicitly when automatic profile selection is unavailable.

## CLI flags

| Flag | Meaning |
|------|---------|
| `--help`, `-h` | Print help without opening the TUI. |
| `--version`, `-v` | Print version and build details. |
| `--server URL` | Use a server for this run; a verified embedded OfficialSite or saved profile may provide the default. |
| `--token TOKEN` | Use an API token for this run. |
| `--token-file FILE` | Read the token from a file for this run; the token is not saved. |
| `--user NAME` | Select a user or organization context (`@user`, `+org`, or an unprefixed name). |
| `--config NAME` | Select a named or path-based CLI profile. |
| `--format FORMAT` | Select `table`, `json`, or `plain` output; the saved default is `output.format`. |
| `--color auto\|on\|off` | Select terminal color behavior; `NO_COLOR` is respected. |
| `--lang CODE` | Select the output language. |
| `--debug` | Enable debug output. |
| `--update [check\|yes]` | Check for an update, or install it when `yes` is supplied. |
| `--shell completions SHELL` | Print a completion script for bash, zsh, fish, or PowerShell. |
| `--shell init SHELL` | Print an eval-ready wrapper for bash, zsh, fish, sh, dash, ksh, PowerShell, or `pwsh`. |

Only help and version have short forms. The CLI does not have a global
`--output` flag; server maintenance export commands use `--output FILE` for a
separate purpose.

An API token may be provided with `--token`, `--token-file`, `CASAD_TOKEN`, or
`TOKEN`; tokens supplied on the command line or in environment variables are
not copied to the configuration file. `--config` selects a named profile, and
interactive setup/login can save settings with owner-only permissions after
the server passes discovery and authentication checks. General account
discovery and authentication remain incomplete.

With no command, a terminal session opens the interactive TUI for setup, login,
health, help, and quit actions. The server, CLI, and agent share
`--shell completions SHELL` and `--shell init SHELL`: completions support bash,
zsh, fish, and PowerShell; initialization also supports sh, dash, and ksh.

The agent binary supports enrollment, status, connectivity checks, health
metrics, a durable offline buffer, and checksum-verified updates. The server
implements enrollment, report, and signed policy APIs. Neither binary provides
domain login or arbitrary remote command execution. See [AI.md Part 33](https://github.com/webappsrust/casad/blob/main/AI.md#part-33-client--agent)
for the full required contract and current implementation backlog.

The agent validates and applies signed, declarative collection policies and
key rollover/revocation instructions received from its policy endpoint. The
server provides enrollment, report, and policy APIs. With no policy,
the agent collects its configured default sample. A policy may select
`host_health`, `metrics`, `local_users_groups`, and `filesystem_metadata`;
`packages`, `services`, `certificate_metadata`, `firewall`, and
`security_events` are currently reported as unavailable. `host_health`
includes hostname, OS name/version, kernel version, and architecture.
`metrics` includes CPU, memory, disk, network, and load values. The local
user/group inventory is bounded to 512 users and 512 groups, with at most 64
group memberships per user.

Filesystem collection is available on Unix hosts only. The host administrator
must configure canonical directories in `collection.approved_paths`; the
server policy selects their IDs and cannot provide paths. The agent reports
metadata for immediate child entries only, with a 10,000-entry report cap. It
does not read file contents, follow symlinks, recurse, or return configured
absolute paths. An empty source list disables collection while preserving
heartbeats. Collection intervals in signed policies range from 30 to 86,400
seconds.

The agent does not yet install or manage an operating-system service, print
the required startup banner, or collect package, service/update, certificate,
firewall, or security-event inventory. `casad-agent --status` reports the
configured agent state when it has no token; with a token it checks the
configured server health and agent authentication endpoints. It exits
unsuccessfully if either endpoint returns a non-success HTTP status.

## Server maintenance command

`casad --maintenance setup` initializes missing first-run setup state without
replacing server configuration. On an installed server, only root can use it;
the command asks for a recovery scope and requires the scope name to be typed
again. `credentials` starts the browser or API password and profile-token
recovery flow and prints its replacement setup token once. `mfa` clears the
primary admin's TOTP, passkey, and recovery-key records in one users database
transaction, then records `admin.mfa_recovered` in `audit.log`; it issues no
token. Both installed-server actions require an interactive terminal.

The server binary supports `casad --maintenance setup-token` to rotate a
pending first-run or recovery setup token. It requires root and an interactive terminal;
the old token is invalidated before the replacement is printed once. The
command refuses non-terminal output and refuses when setup has no pending token.
The server-rendered web wizard at `/server/{admin_path}/setup` creates the
pending primary admin, issues a one-time profile token, saves first-run
server/security/service settings, and activates the account only after all
required steps complete. TOTP recovery keys must be acknowledged before the
credential becomes active. Setup does not create a login session; after
completion, sign in at `/server/auth/login`. Passkey enrollment is not
implemented yet.
