# Casad Documentation

Casad is a self-hosted domain identity and infrastructure platform for Linux and BSD servers. Its product requirements are recorded in [IDEA.md](https://github.com/webappsrust/casad/blob/main/IDEA.md), implementation rules in [AI.md](https://github.com/webappsrust/casad/blob/main/AI.md), and project overrides in [SPEC.md](https://github.com/webappsrust/casad/blob/main/SPEC.md).

## Implementation status

The current Rust server exposes public health endpoints with HTML, JSON, and plain-text responses. The CLI and agent currently provide help and version output only. Authentication, persistence, administration, user pages, integrations, and production deployment are not implemented, so this build is not suitable for production use. The remaining requirements are tracked in [TODO.AI.md](https://github.com/webappsrust/casad/blob/main/TODO.AI.md).

## Product scope

The target product includes a browser administration control plane, a domain-user portal, Linux/BSD server deployment, and cross-platform companion CLI and telemetry agent. Domain authentication remains the responsibility of each supported operating system's native platform flow.
