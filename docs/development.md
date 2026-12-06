# Development

The repository contains a Rust package for the server, companion CLI, and telemetry agent. Rust compilation and checks must use the `casjaysdev/rust:latest` Docker image; do not install or invoke Rust directly on the host.

Run the current full test target from the repository root:

```bash
make test
```

It runs shell lint and formatting checks, `cargo fmt --check`, Clippy with warnings denied, `cargo audit`, `cargo deny check advisories`, Rust unit tests, the configured line-coverage floor, and the Linux musl binary/HTTP smoke suite. Current server pages include the product overview, Help, Terms, and the built-in disclosure policy; a successful run does not mean the product requirements in IDEA.md are complete.

The Rust download caches and target directory live under the project-scoped temporary directory defined by the Makefile. Docker must mount Cargo's `registry/` and `git/` caches only; mounting over the image's Cargo or Rustup homes hides the toolchain.

Before changing behavior, follow [AI.md](https://github.com/webappsrust/casad/blob/main/AI.md) as the implementation source of truth and [IDEA.md](https://github.com/webappsrust/casad/blob/main/IDEA.md) for product behavior. Track unfinished project work in `TODO.AI.md`; reserve the parent repository's `TODO.SERVER.md` for contradictions within AI.md only.
