# Configuration

The server currently loads a limited set of settings. This guide documents the
behavior implemented today; the full configuration contract in [AI.md](https://github.com/webappsrust/casad/blob/main/AI.md)
is still being built.

## Configuration directory

The `--config` flag takes precedence over `CONFIG_DIR`. Without either, Casad
uses the platform default:

| Environment | Default |
|-------------|---------|
| Application container | `/config/casad` |
| Linux system install | `/etc/webappsrust/casad` |
| Linux user install | `~/.config/webappsrust/casad` |
| macOS system install | `/Library/Application Support/webappsrust/casad` |
| macOS user install | `~/Library/Application Support/webappsrust/casad` |
| BSD system install | `/usr/local/etc/webappsrust/casad` |
| BSD user install | `~/.config/webappsrust/casad` |
| Windows | `%APPDATA%\webappsrust\casad` |

Relative paths are resolved from the current working directory. Paths containing
control characters or a parent-directory component are rejected.

## Files and precedence

Casad merges these files, from lowest to highest priority:

1. `server.yml`
2. Visible `*.yml` and `*.yaml` files in `server.d/`, ordered by filename
3. `server.d/cluster.yml` when the configured database driver or URL is remote
4. `secrets.yml`
5. Supported environment overrides
6. Command-line flags

Maps merge recursively. Scalars and lists replace the lower-priority value.
Named LDAP, OIDC, and SAML provider lists merge entries by their `name` field.
The server does not currently watch files for reloads or rewrite existing
configuration files, except that it initializes the operator token in
`secrets.yml` on normal startup.

On first server startup, Casad creates `server.yml` with the configured port
and listen address. Per-start `--port` and `PORT` overrides bind the listener
without being written to the file. The file is created with owner-only
permissions on Unix. A `--status` check does not create the configuration
directory or file.

## Operator token

On normal startup, the server reads the effective `server.token` from the merged
configuration, with `secrets.yml` taking precedence. If the key is missing or
blank, it generates an `adm_` token, stores it in `secrets.yml`, and prints it
once to the console. A valid stored token is reused without printing it again.
The running process caches only the token's
SHA-256 digest and the machine-only
`/api/{api_version}/server/auth/check` endpoint and the MCP endpoint accept it
as a Bearer token. Other API routes do not yet enforce authentication.

A nonblank token with the wrong format is preserved and disables operator-token
authentication. An unreadable or malformed `secrets.yml` is preserved and
prevents token generation; health reports the associated degraded reason. A
`--status` invocation does not initialize or disclose a token.

## Supported server settings

```yaml
server:
  port: "64080"
  address: "[::]"
  mode: production
  api_version: v1
  baseurl: /
  public_origin: ""
  timeout: 30
  tor:
    expose: false
  i2p:
    expose: false
  limits:
    max_body_size: 10MB
    max_active_requests: 128
    read_timeout: 30s
    write_timeout: 30s
    idle_timeout: 120s
```

`port` accepts one nonzero port or an HTTP/HTTPS pair such as `"8080,8443"`.
The current server binds only the first port; HTTPS listener behavior is not
implemented yet. An omitted port chooses an unused port in the range 64000–64999
on a host and port 80 in an application container. The selected host default is
saved on first run.

`server.tor.expose` and `server.i2p.expose` default to `false` and gate public
hostname output. The current server does not provide Tor or I2P service
providers, so enabling either setting does not create or publish an address.

The default listen address is `[::]`. `address` accepts an IPv4 or IPv6 address,
including `[::]` and `::`. The default mode is `production`; config files use
`production`, `development`, or `debug`. The `--mode` flag and `MODE` variable
also accept `prod`, `dev`, and `devel` aliases.

`baseurl` is `/` by default. A safe path such as `/office` prefixes the current
health page, API, and stylesheet routes. Path traversal and unsupported path
characters are rejected.

`server.api_version` defaults to `v1` and selects the single path segment used
by versioned API routes, for example `/api/v2/server/healthz`. It cannot contain
a slash or path traversal; invalid values are ignored with a warning.

`server.public_origin` defaults to empty and is configured in `server.yml` or a
`server.d/` drop-in; there is no `PUBLIC_ORIGIN` environment variable. A set
value must be an absolute origin with a scheme, host, and optional port, without
a path, query, fragment, or user information. Clearnet origins require HTTPS;
HTTP is allowed only for loopback, private, or overlay hosts. Invalid values are
ignored with a warning. The server currently uses this setting for MCP origin
checks; the URL resolver and admin setting page are not implemented yet.

At router startup, comma-separated `DOMAIN` entries are normalized once: an
`http://` or `https://` prefix, path, query, fragment, numeric port, and trailing
dot are removed, and the host is lowercased. Changed entries are logged,
duplicates collapse, and invalid entries are skipped with one warning. The
current server uses these normalized hosts for HTTPS MCP origin checks; the
complete listener-aware URL and own-origin resolver is not implemented yet.

Request limits default to a 10 MB body, a CPU-scaled active-request count, 30
second read and write timeouts, and a 120 second idle timeout. Size and duration
overrides require units, for example `10MB` and `30s`.

Invalid values in files are ignored with a warning and the next lower layer is
used. Unknown settings and full schema validation are not yet handled across
the application.

## Environment and command-line overrides

| Setting | Environment | Flag | Precedence |
|---------|-------------|------|------------|
| Listen address | `LISTEN` | `--address` | Flag, environment, file, default |
| Listen port | `PORT` | `--port` | Flag, environment, file, default |
| Run mode | `MODE` | `--mode` | Flag, environment, file, default |
| Debug output | `DEBUG` | `--debug` | Flag, environment, `MODE=debug`, off |
| Domain hosts | `DOMAIN` | — | Environment, for MCP origin checks |
| Config directory | `CONFIG_DIR` | `--config` | Flag, environment, platform default |
| Data directory | `DATA_DIR` | `--data` | Flag, environment, platform default |
| Cache directory | `CACHE_DIR` | `--cache` | Flag, environment, platform default |
| Log directory | `LOG_DIR` | `--log` | Flag, environment, platform default |
| Backup directory | `BACKUP_DIR` | `--backup` | Flag, environment, writable system location, fallback |
| Database directory | `DATABASE_DIR` | — | Environment, `{data_dir}/db` |

The local SQLite server and user databases are created under `{database_dir}`
with owner-only file permissions and their initial schema. Application features
do not yet use these stores. A remote database driver is not implemented; when a
remote driver or URL is configured, the server logs one error and stays in
maintenance mode instead of silently opening local SQLite files. File logging,
backups, and the remaining `server.yml` settings are not implemented yet.

## Health check

`--status` requests the local JSON health endpoint and exits `0` for a healthy
server or `1` for any other health state. The local database files are created
on startup; the endpoint reports `maintenance` with reason
`scheduler_unavailable` while cache, disk, and scheduler checks are unavailable,
and `--status` writes that reason to stderr. The command uses the selected listen
address, port, base URL, and `server.api_version`. Other service, maintenance,
and update operations are not implemented yet.

## Companion CLI configuration

The CLI uses a separate `cli.yml` file. Its default location is
`~/.config/webappsrust/casad/cli.yml` on Unix-like user installations and
`%APPDATA%\webappsrust\casad\cli.yml` on Windows. `--config PATH` selects a
profile file. Interactive setup and login save a server URL and API token only
after discovery and authentication checks pass. The file is created with
owner-only permissions on Unix, and the CLI refuses to use a cached token when
its file permissions are too broad. The server's `/api/autodiscover` endpoint
provides project, API-version, origin, and update-requirement metadata. Account
authentication remains unavailable, so login cannot complete against this
project server.

Currently implemented CLI settings include `server.primary`, `server.cluster`,
`server.timeout`, `server.retry`, `server.retry_delay`, `auth.token`,
`auth.token_file`, `output.format`, `output.color`, `tui.enabled`,
`display.mode`, and `logging.level`, `logging.file`, `logging.rotate`, and
`logging.keep`. The CLI also reads `CASAD_SERVER_PRIMARY`, `DOMAIN`, `PORT`,
`CASAD_TOKEN`, `TOKEN`, `CASAD_OUTPUT_FORMAT`, `CASAD_OUTPUT_COLOR`,
`CASAD_DEBUG`, and `LANG`. Command-line options take priority over environment
and file values. See the [CLI guide](cli.md) for request and interactive
commands. The complete configurable settings and environment contract from
AI.md Part 33 is not implemented yet.
