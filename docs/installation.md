# Installation

Casad does not yet publish a production-ready server package, container image, or release archive. The binaries built during the test workflow are disposable verification artifacts, not installable releases.

The server currently listens on `127.0.0.1:64080` by default and exposes only its health page and health API. It does not yet configure authentication, data persistence, service supervision, or the infrastructure roles described in IDEA.md. Do not expose this development implementation to an untrusted network or use it for organization identity or infrastructure.

For contributors, the supported validation path is to install Docker and run `make test` from the repository root. The command builds and runs the current server, CLI, and agent checks inside the prescribed Docker toolchains. Installation instructions for Linux and BSD servers and the cross-platform companion binaries will be added when their packaging and service workflows are implemented.
