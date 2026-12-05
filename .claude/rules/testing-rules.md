# Testing Rules (PART 29, 30, 31)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never run Rust builds/tests on the host or execute built binaries directly on the host.
- Never put test data, logs, databases, or generated output in the project checkout.
- Never treat unit-test success as proof that server pages and browser flows work.

## CRITICAL - ALWAYS DO

- Run the Docker toolchain gate and the required binary checks as specified in AI.md.
- Exercise every API and admin route, and use browser tests for server-rendered pages and accessibility.
- Keep ReadTheDocs navigation and translation/accessibility behavior synchronized with the application.

## Key rules summary

- Unit tests live with Rust modules; executable integration tests live in `tests/`.
- Use isolated temp directories and the specified Docker/Incus tier for each check.

For complete details, see AI.md PART 29, 30, 31.
