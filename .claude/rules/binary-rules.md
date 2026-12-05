# Binary Rules (PART 7, 8, 33)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never build or run Rust binaries directly on the host; use the specified Docker toolchain or test container.
- Never make the CLI or agent a domain authentication provider or give the agent unrestricted remote execution.
- Never leak tokens, credentials, or private data through command output.

## CRITICAL - ALWAYS DO

- Use Clap for argument parsing and honor the exact binary names and flags in AI.md.
- Preserve distinct server, CLI, and agent responsibilities and target matrices.
- Provide useful `--help` and `--version` behavior without requiring privileges.

## Key rules summary

- The server runs/builds/releases for BSD and Linux only, per SPEC.md.
- CLI and agent follow AI.md Part 33 supported targets; native domain login remains platform-owned.

For complete details, see AI.md PART 7, 8, 33.
