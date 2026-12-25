# Installation

Casad does not yet have a supported production installation path or a published
release. Domain authentication and the infrastructure services required by
IDEA.md are not implemented. The server persists current agent enrollment,
policy, and report data in local SQLite databases and provides limited agent
administration, but product-wide identity and infrastructure persistence is
incomplete. Do not use this build for organization identity or production
infrastructure.

## Development verification

Install Docker, then run the prescribed project gate from the repository root:

```bash
make test
```

The gate checks shell scripts, Rust formatting and Clippy, dependency
advisories, library tests and coverage, then builds the Linux binaries and runs
their smoke checks in containers. It is the current contributor verification
path, not an installation procedure.

## Current server behavior

The server listens on `[::]` and selects a random available port between 64000
and 64999 on a host. In an application container, it defaults to `[::]:80`.
`PORT` and `LISTEN` override these defaults. The first server run creates
`server.yml` in the platform configuration directory. See
[Configuration](configuration.md) for the current directory and override
rules.

The server currently provides a homepage, About, Help, Privacy, built-in
Terms, DPO contact, and security disclosure policy pages; guest theme and
language preferences, consent controls and stateless sync; themed error pages;
embedded public stylesheets; health interfaces in HTML, JSON, and plain text;
basic configuration loading; startup directory selection; and initialization
of separate SQLite databases with starter schemas. Agent enrollment,
heartbeats, reports, signed instructions, and audit events persist in the server
database; the broader identity and infrastructure features do not yet use these
stores. TLS, service-manager integration,
privilege dropping, authentication, backups, packages, and production
installation are still under implementation. The `make test` gate runs shell
checks, Rust formatting and linting, dependency checks, all target tests,
coverage enforcement, and container-based binary and HTTP smoke checks.

The companion CLI and agent binaries have client-side request, setup, health,
telemetry, buffering, and update flows, but the server-side APIs they require
are incomplete. They are not ready for production use. See the [CLI guide](cli.md)
for the supported client commands.
