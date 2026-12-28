# Development

The repository contains a Rust package for the server, companion CLI, and telemetry agent. Rust compilation and checks must use the `casjaysdev/rust:latest` Docker image; do not install or invoke Rust directly on the host.

Run the current full test target from the repository root:

```bash
make test
```

It runs shell lint and formatting checks, `cargo fmt --check`, Clippy with warnings denied, `cargo audit`, `cargo deny check advisories`, Rust unit tests, the configured line-coverage floor, and the local-platform Linux musl binary/HTTP smoke suite. The smoke suite checks server, CLI, and agent help/version/rename behavior, health representations, and the operator-token endpoint. Full authenticated CLI/agent behavior and Tor health checks remain unfinished. I2P provider lifecycle and the admin settings API are implemented; external-provider integration still needs network-dependent runtime verification. The server includes public contact and disclosure pages, contact submission, disclosure admin pages, and startup and periodic PGP key lifecycle work. A successful run does not mean the product requirements in AI.md and IDEA.md are complete.

## CI provider behavior

GitHub, Gitea, and Forgejo skip branch workflows for documentation-only
changes through workflow path filters; do not add `[skip ci]` to commits for
those providers because it would also suppress the GitHub Pages documentation
build. GitLab honors `[skip ci]` natively. Jenkins uses the SCM Skip plugin to
honor `[skip ci]`, so that plugin must be installed for documentation-only
Jenkins commits to skip provider CI. Local test and lint gates still run for
every commit regardless of provider workflow filters.

The Rust download caches and target directory live under the project-scoped temporary directory defined by the Makefile. Docker must mount Cargo's `registry/` and `git/` caches only; mounting over the image's Cargo or Rustup homes hides the toolchain.

Before changing behavior, follow [AI.md](https://github.com/webappsrust/casad/blob/main/AI.md) as the implementation source of truth and [IDEA.md](https://github.com/webappsrust/casad/blob/main/IDEA.md) for product behavior. Track unfinished project work in `TODO.AI.md`; reserve `~/Projects/github/claudemgr/TODO.TEMPLATES.md` for contradictions within AI.md only.
