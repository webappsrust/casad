# Casad

Casad is intended to be a self-hosted domain identity and infrastructure platform for Linux and BSD servers, with a browser administration interface, a user portal, a cross-platform companion CLI, and a host telemetry agent. The implementation is not present yet; this repository currently contains product and implementation specifications.

## Install

Casad does not have installable binaries or a runnable server yet. Builds and release downloads will be documented here when the server, CLI, and agent have been implemented and verified for their supported platforms.

## Documentation

- [Product requirements](IDEA.md)
- [Project-specific rules](SPEC.md)
- [Implementation plan](PLAN.md)

## Development

The Rust application, Makefile, container setup, test suites, and CI workflows have not been scaffolded. Follow [AI.md](AI.md) as the implementation specification. The server is limited to BSD and Linux; the companion CLI and agent use the cross-platform targets defined there.

## License

MIT — see [LICENSE.md](LICENSE.md).
