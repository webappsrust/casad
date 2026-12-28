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
| Windows user process | `%APPDATA%\webappsrust\casad` |
| Windows Administrator | `%ProgramData%\webappsrust\casad` |

Relative paths are resolved from the current working directory. Paths containing
control characters or a parent-directory component are rejected.

The server uses separate data, cache, and log roots. Windows defaults depend on
whether the process is running with an Administrator token:

| Windows process | Data | Cache | Logs | Backup fallback |
|-----------------|------|-------|------|-----------------|
| Administrator | `%ProgramData%\webappsrust\casad\data` | `%ProgramData%\webappsrust\casad\cache` | `%ProgramData%\webappsrust\casad\logs` | `%ProgramData%\webappsrust\casad\data\backup` |
| User | `%LocalAppData%\webappsrust\casad` | `%LocalAppData%\webappsrust\casad\cache` | `%LocalAppData%\webappsrust\casad\logs` | `%LocalAppData%\Backups\webappsrust\casad` |

When `%ProgramData%\Backups\webappsrust\casad` is writable, it is used for
backups for either process type. The backup fallback column applies when that
shared directory cannot be written.

## Files and precedence

Casad merges these files, from lowest to highest priority:

1. `server.yml`
2. Visible `*.yml` and `*.yaml` files in `server.d/`, ordered by filename
3. `server.d/cluster.yml` in Cluster Mode
4. `secrets.yml`
5. Supported environment overrides
6. Command-line flags

Maps merge recursively. Scalars and lists replace the lower-priority value.
Named LDAP, OIDC, and SAML provider lists merge entries by their `name` field.
The server does not currently watch files for reloads or rewrite existing
configuration files, except that it initializes the operator token in
`secrets.yml` on normal startup.

Boolean settings accept the case-insensitive truthy and falsy values listed in
the configuration contract, including `true`/`false`, `yes`/`no`, `on`/`off`,
`enable`/`disable`, and `1`/`0`. An empty or invalid value in a higher-priority
file layer is ignored so the next lower-priority layer supplies the setting.
Invalid values produce a warning that identifies the file, line, and key
without including the supplied value. `MODE`, `DEBUG`, `CASAD_OUTPUT_COLOR`,
and `CASAD_OUTPUT_EMOJI` follow the same fallback rule for their lower-priority
setting.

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

## At-rest encryption and agent signing keys

Normal startup initializes the 32-byte AES-256-GCM key at
`security.encryption_key` in `secrets.yml` and its integer companion
`security.encryption_key_version`. The key is standard base64 and stays in the
owner-only secrets file. `security.encryption_key_version` is metadata and is
stored as a plain integer. Config writes that encrypt other secret values use
this same key.

The Ed25519 agent signing seed is stored at `agents.signing_key` in
`secrets.yml`, encrypted as an `enc:v1:` value with `security.encryption_key`.

## First-run setup token

When the user database has no enabled Server Admin, normal startup creates a
32-character hexadecimal setup token and writes only its SHA-256 hash to
`setup_token.txt` with owner-only file permissions. The plaintext is shown once
only when stdout is an interactive terminal. A non-interactive startup leaves
the token pending without printing it.

`casad --maintenance setup` also initializes missing first-run state without
replacing existing configuration. On an installed server, root can select
`credentials` to start the one-time browser or API recovery flow, or `mfa` to
clear the primary admin's MFA records and append `admin.mfa_recovered` to the
audit log. Installed-server recovery requires an interactive terminal and a
typed scope confirmation. The command never accepts a recovery token.

Root can rotate a pending token from an interactive terminal with
`casad --maintenance setup-token`. Rotation replaces the hash before printing
the new token and invalidates the previous token. The command refuses
non-interactive output and refuses when no token file is pending. It retains
the selected recovery scope when rotating a recovery token. The wizard
is available at `/server/{admin_path}/setup`. It stores a pending primary
admin, issues a one-time profile API token, saves the title, FQDN, mode,
security choices, and TLS/ACME settings, then activates the admin only after
all required steps complete. TOTP remains pending until the recovery-key
acknowledgment. Configuration updates roll back earlier writes when a later
setting cannot be saved. Completion sends the browser to
`/server/auth/login` without creating a session. Passkey enrollment and
cluster-wide recovery coordination are not implemented yet.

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
hostname output. The I2P provider is built in. `i2p.enabled` defaults off on
bare metal and in a VM and on in an application container. When enabled, the
server uses a detected `i2pd` binary, then a configured SAM bridge; with no
provider, it continues without an eepsite. Destination keys and the local
hostname are stored under `{data_dir}/i2p/site/`. The authenticated I2P admin
page controls the provider and restart lifecycle. Tor service support remains
unfinished.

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
ignored with a warning. It contributes an own-host identity for request origin
checks and Host validation. It does not replace the per-request scheme or host
when generating page links. The admin setting page and live reload are not
implemented yet.

At router startup, comma-separated `DOMAIN` entries are normalized once: an
`http://` or `https://` prefix, path, query, fragment, numeric port, and trailing
dot are removed, and the host is lowercased. Changed entries are logged,
duplicates collapse, and invalid entries are skipped with one warning. Direct
request `Host` values are used in absolute URLs only when the host matches a
configured `DOMAIN` entry, `server.public_origin`, or an exposed overlay
identity; when neither public hostname setting is configured, the system
hostname may be used. An arbitrary untrusted `Host` is never copied into an
absolute URL. Forwarded host, scheme, and port values are considered only when
the TCP peer matches `server.trusted_proxies`. The current resolver handles the
configured listener port and proxy scheme/port precedence, but trusted-origin
learning, inferred wildcard domains, local-interface address fallbacks, HTTPS
listeners, and live configuration reload are not implemented.

The generated AI discovery files are always served at `/.well-known/llms.txt`
and `/llms.txt`. Their optional controls are:

```yaml
web:
  llms:
    include_endpoints: true
    include_schemas: false
    custom_sections: []
```

Custom sections are appended in order. Each item has `title` (1–80 characters)
and Markdown `content` (at most 4096 characters); at most ten are rendered.
HTML is escaped, and links are limited to HTTPS or relative destinations. An
operator file at `{data_dir}/web/.well-known/llms.txt` replaces the generated
body for clearnet requests. Tor and I2P requests always use the generated
body. The generated MCP line uses the request-resolved `/mcp` alias and names the
operator `server.token` or an admin API token required by this server.

Request limits default to a 10 MB body, a CPU-scaled active-request count, 30
second read and write timeouts, and a 120 second idle timeout. Size and duration
overrides require units, for example `10MB` and `30s`.

Invalid values in files are ignored with a warning and the next lower layer is
used. Unknown settings and full schema validation are not yet handled across
the application.

## Public DPO contact settings

The DPO page and JSON API read contact values from the top-level `contact:`
tree in `server.yml` or a `server.d/` drop-in:

```yaml
contact:
  dpo:
    name: "Privacy Officer"
    email: "privacy@example.org"
  general:
    email: "contact@example.org"
```

`contact.dpo.name` is optional. The DPO page and API use a valid
`contact.dpo.email`; when it is missing or invalid, they use a valid
`contact.general.email`. They never publish `contact.admin.email`. The API's
`privacy_url` is absolute and includes the configured `server.baseurl` when the
request origin resolves; otherwise it is `null`. The security reporting
contact is configured with `contact.security.email`; the public disclosure
surfaces and contact/security report workflow are implemented, with remaining
security API, authorization, audit, and cluster requirements tracked in the
project backlog.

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
with owner-only file permissions and their initial schema. Agent enrollment,
heartbeats, reports, signed instructions, and audit events use the server
database; broader identity and infrastructure features remain incomplete. A
remote database driver is not implemented; when a remote driver or URL is
configured, the server logs one error and stays in maintenance mode instead of
silently opening local SQLite files. File logging, backups, and the remaining
`server.yml` settings are not implemented yet.

## Crawler rules

`/robots.txt` is generated for every request from `web.robots.allow` and
`web.robots.deny`. The defaults are `/` and `/api` for `Allow`, with no
`Disallow` entries. Entries must begin with one slash and cannot contain
control characters. The response includes an absolute `Sitemap:` URL only
when the request's origin resolves; it never emits a relative sitemap URL.
The rules are advisory crawler guidance and do not grant or restrict API
access.

```yaml
web:
  robots:
    allow:
      - /
      - /api
    deny: []
```

Sitemap generation uses the same rules and excludes authenticated, admin,
contact, API, feed, and static file paths. It resolves every sitemap URL from
the current request origin. `seo.sitemap.max_urls` controls the number of URLs
per file and cannot exceed the sitemap protocol limit of 50,000. When the
limit is exceeded, `/sitemap.xml` becomes an index and `/sitemap-{n}.xml`
serves the child files. Set `seo.sitemap.include_images: true` to include the
configured OpenGraph image when it has a public HTTPS or same-origin URL.

```yaml
seo:
  sitemap:
    max_urls: 50000
    include_images: false
```

## Search metadata

HTML pages receive a title from `branding.title` and the localized
`branding.tagline`, separated by `seo.title_separator`. The configured
`branding.description` supplies page descriptions; `seo.keywords` and
`seo.author` add their matching tags. The public page registry determines
which pages receive `index,follow`; other pages receive `noindex,nofollow`.
Setting `seo.noindex: true` applies `noindex,nofollow` to every response and
adds the matching `X-Robots-Tag` header.

Canonical and OpenGraph URLs use the request's accepted origin and route path.
An absolute HTTPS `seo.canonical` value replaces the request origin while
retaining the path. OpenGraph and Twitter tags are controlled by
`seo.opengraph.enabled` and `seo.twitter.enabled`; `seo.og_image` accepts an
HTTPS URL, a supported data URI, or a file name in `{data_dir}/assets/`.
Local asset names have no path components and are served from the branding
asset route. Each image is limited to 256 KiB. SVG branding files reject
scripts, event-handler attributes, foreign objects, and external references.
The page shell also emits WebSite JSON-LD. Empty optional
values are omitted. `seo.meta_tags` supports up to 20 validated, escaped
name/content pairs and ignores names that duplicate generated tags.
`seo.verification` emits only non-empty values that match each provider's
format. Custom verification entries require exactly one of `name` or
`property`, plus non-empty content of at most 256 characters; invalid entries
are omitted.

The authenticated Branding page and its JSON API write each setting to the
configuration layer that supplies it. Branding and SEO changes are hot
reloaded and are visible without a server restart in single-instance mode.
Cluster writes require the shared configuration database adapter, which is not
implemented yet. The page also accepts
multipart logo, favicon, and OpenGraph image uploads; uploaded files are
stored under `{data_dir}/assets/` with private file permissions.

```yaml
branding:
  title: Casad
  tagline: Self-hosted identity and infrastructure
  description: An open-source identity and infrastructure platform.
seo:
  title_separator: " - "
  keywords: []
  author: ""
  canonical: ""
  noindex: false
  meta_tags: {}
  verification:
    google: ""
    bing: ""
    yandex: ""
    baidu: ""
    pinterest: ""
    facebook: ""
    custom: []
  opengraph:
    enabled: true
  twitter:
    enabled: true
```

## Health check

The optional root-level health alias is disabled by default. Set
`healthz.root.enabled: true` in the merged server configuration to serve
`/healthz` through the same handler and HTML/JSON/text negotiation as
`/server/healthz`; the alias does not redirect. Leave it unset or false to
return the standard themed `404` for `/healthz`.

`--status` requests the local JSON health endpoint and exits `0` for a healthy
server or `1` for any other health state. The local database files are created
on startup; the endpoint reports `maintenance` with reason
`scheduler_unavailable` while cache, disk, and scheduler checks are unavailable,
and `--status` writes that reason to stderr. The command uses the selected listen
address, port, base URL, and `server.api_version`. Other service, maintenance,
and update operations are not implemented yet.

When the server has an active maintenance state and an administrator session
can be verified, `/server/{admin_path}/maintenance` shows the status, recovery
attempts, operator guidance, and the configured self-healing retry interval
and maximum attempts. The values are read-only on this page; maintenance is
cleared by successful self-healing or an operator restart, not by a page
toggle. When the database is unavailable and the session cannot be verified,
the same route returns a sessionless, read-only diagnostic shell with only
health maintenance details, recovery guidance, and a fixed notice when the
administrator contact address is unavailable.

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
