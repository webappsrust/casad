# Makefile Rules (PART 26)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never add targets beyond the six defined targets or make CI call Makefile targets.
- Never run Cargo on the host or place build/release output in the source tree.
- Never let `clean` delete paths outside the prescribed project Rust output directories.
- Never bypass shell/toolchain safety checks or hide a child command's actual exit status.

## CRITICAL - ALWAYS DO

- Provide exactly `build`, `test`, `release`, `docker`, `clean`, and `help` with their specified responsibilities.
- Resolve project identity from IDEA.md and use `$PROJECT_TMP_DIR/rust/{bin,release}` plus shared project-scoped caches.
- Use the maintained Docker Rust toolchain and prescribed targets, resources, and timeout bounds.
- Keep the test target's lint, security, unit, coverage, binary, and smoke checks complete.

## Key rules summary

- The `test` target runs the full required suite; successful compilation alone is insufficient.
- `release` produces supported platform binaries and integrity manifests exactly as specified.
- Static musl settings are release-only; debug, test, Clippy, and coverage commands must not inherit `+crt-static` flags.

For complete details, see AI.md PART 26.
