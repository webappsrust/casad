# Binary Rules (PART 7, 8, 33)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never build or execute Rust binaries on the host; use the specified isolated toolchain.
- Never hand-roll primary argument parsing or alter the prescribed server command/flag set.
- Never make the CLI or agent a domain authentication provider; never give the agent remote shell or arbitrary task execution.
- Never print tokens, credentials, or private data, including in debug/status output.

## CRITICAL - ALWAYS DO

- Use Clap derive, actual executable names for display, and stable project identifiers for paths and User-Agent values.
- Honor `NO_COLOR`, TTY and `TERM=dumb` rules, stdout/stderr contracts, and documented exit codes in every binary.
- Implement the client as required and the agent only for projects whose product requires it; support the exact platform matrices.
- Keep `--status` local-only: query health/SCM as specified and never contact the release service.

## Key rules summary

- The server builds/releases on Linux and BSD per AI.md; client and agent target the Part 33 matrix.
- The client handles token precedence, secure credential files, revoked credentials, cluster failover, and server-following updates.
- A client without GUI support maps detected GUI mode to TUI when a terminal exists and returns `gui_unavailable` for explicit GUI mode.
- Agent listener flags and environment variables exist only when IDEA.md declares an inbound listener.

For complete details, see AI.md PART 7, 8, 33.
