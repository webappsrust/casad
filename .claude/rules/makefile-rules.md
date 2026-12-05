# Makefile Rules (PART 26)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never add Makefile targets beyond the six specified targets.
- Never invoke Cargo directly on the host or write build outputs into the checkout.
- Never let `clean` remove anything outside the prescribed Rust output directories.

## CRITICAL - ALWAYS DO

- Provide `build`, `test`, `release`, `docker`, `clean`, and `help` exactly as specified.
- Use `casjaysdev/rust:latest` with the shared project-scoped Cargo caches.
- Keep CI commands direct; CI workflows do not call Makefile targets.

## Key rules summary

- Resolve project variables from IDEA.md before remote/path fallbacks.
- Keep build and release outputs under `$PROJECT_TMP_DIR/rust/`.

For complete details, see AI.md PART 26.
