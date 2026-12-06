# Casad

[![License](https://img.shields.io/github/license/webappsrust/casad)](LICENSE.md)

## About

Casad is an open-source, self-hosted replacement for an organization's identity, directory, DNS, email, collaboration, and core IT infrastructure. The server targets Linux and BSD; its companion CLI and telemetry agent are intended to support the platforms listed in [IDEA.md](IDEA.md).

**Implementation status:** the Rust server currently exposes public health endpoints and the CLI and agent binaries currently provide only their help and version output. Authentication, persistence, administration, user pages, integrations, and production deployment are not implemented, so this build is not suitable for production use.

## Features

- Server-rendered health page at `/server/healthz`.
- Versioned and unversioned health APIs at `/api/v1/server/healthz` and `/api/healthz`.
- Health responses in HTML, JSON, and plain text according to the request's `Accept` header and user agent.
- Static Linux musl builds of the server, CLI, and agent in the Docker-based test workflow.

## Production

Casad does not yet have a production installation path or published release. Do not deploy this implementation as an identity or infrastructure service.

## Client

The `casad-cli` and `casad-agent` binaries currently support `--help` and `--version`. Their operational commands are not implemented yet.

## Configuration

The server currently accepts `--address` and `--port`. It listens on `127.0.0.1:64080` by default. The configuration files, generated directories, and other settings described in [AI.md](AI.md) are not implemented yet.

## API

| Method | Route | Response |
|--------|-------|----------|
| `GET` | `/server/healthz` | HTML by default; JSON or readable plain text when requested |
| `GET` | `/api/v1/server/healthz` | JSON by default; raw plain text via `.txt`, `Accept: text/plain`, or a recognized HTTP tool |
| `GET` | `/api/healthz` | Unversioned health alias with the same API formats |

The current server reports `unhealthy` and returns HTTP `503` because its database, cache, disk, and scheduler are not initialized. Replace `YOUR_SERVER` with the address of a running instance:

```bash
curl -q -LSsf https://YOUR_SERVER/server/healthz
curl -q -LSsf -H "Accept: application/json" https://YOUR_SERVER/api/v1/server/healthz
curl -q -LSsf https://YOUR_SERVER/api/v1/server/healthz.txt
```

## Other

### Product requirements

The intended product scope and business rules are in [IDEA.md](IDEA.md). Project-specific requirements are in [SPEC.md](SPEC.md), and the implementation specification is [AI.md](AI.md).

## Development

Build and Rust validation run inside the required Docker toolchain; do not install Rust on the host. Run the complete current test target with:

```bash
make test
```

The target runs shell checks, Rust formatting and linting, dependency advisory checks, unit tests, coverage enforcement, and Linux binary/HTTP smoke checks. Runtime build output and caches are stored outside the checkout under the project-scoped temporary directory.

## Disclaimer

This software is provided "as is" without warranty of any kind. Use at your own risk.

- **No Warranty**: The authors are not responsible for damages, data loss, or issues arising from use of this software.
- **Not Professional Advice**: This software does not constitute legal, financial, medical, or other professional advice.
- **Third-Party Services**: If this software connects to external services, their terms apply separately.
- **Security**: No software is guaranteed to be free of vulnerabilities.
- **Production Use**: Evaluate thoroughly before deploying in production environments.

By using this software, you acknowledge that you have read and understood this disclaimer.

## License

MIT — see [LICENSE.md](LICENSE.md).
