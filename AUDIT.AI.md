# Project Audit

Started: 2026-12-06

## Pass 1: Security

## Pass 2: Code Quality

- [ ] Agent logs are plain append-only records; `logging.rotate` and `logging.keep` from AI.md are not implemented by `LoggingConfig` or `log_event` in `src/agent/main.rs` (AI.md:64691).
- [ ] `logging.level`, `output.color`, and `output.emoji` are parsed and validated but do not control the agent's emitted log/output behavior (AI.md:64419-64485, 64691-64790; `src/agent/main.rs::log_event`, `validate_config`).

## Pass 3: Logic

- [ ] Agent reports do not include package inventory, service/update state, certificate metadata, firewall posture, or security events required by IDEA.md; `collect_sample` in `src/agent/main.rs` currently emits metrics and a partial host inventory (IDEA.md:37-38, AI.md:37761-37768).
- [ ] Agent cluster discovery and connection paths depend on `/api/autodiscover`, but the server route is not implemented, so the agent cannot validate that a configured URL belongs to Casad before using it (AI.md:62708, src/agent/main.rs:published_agent).

## Pass 4: Documentation

- [ ] Current public pages render hardcoded English copy rather than translation keys, contrary to AI.md Part 31's requirement that every human-readable string be translatable (AI.md:55045 onward; `src/server/templates/pages/preferences.html`, `health.html`, `server_info.html`, `about.html`, `error.html`, and the public shell). Full localization remains unimplemented and is tracked in `TODO.AI.md`.
- [ ] The DPO page links to `/server/security` when no contact is configured, but no matching page route exists (`src/pages/server_info.rs::dpo`, `src/routes.rs:89-93`); the link currently resolves to the themed 404. The reporting page/intake remains tracked in `TODO.AI.md`.

## Pass 5: Spec Compliance

- [ ] Agent lifecycle management is absent: `Cli` and `run` in `src/agent/main.rs` do not implement the required `--service` install, uninstall, enable/disable, start, stop, restart, or reload operations (AI.md:64419-64485).
- [ ] The agent does not render the shared startup banner or the required service-manager/plain and width-dependent variants (AI.md:64381-64418).
- [ ] Agent configuration is loaded once at startup; `agent.yml` hot reload and last-known-good behavior are not implemented (AI.md:64350, 64691).

## Pass 6: Code Flow Trace

- [ ] Agent startup does not create/manage the declared service identity or install a service when enrollment is run with the required privileges; `register` only saves the configuration and returns (AI.md:64577-64614, src/agent/main.rs:register).
