# Docker Rules (PART 27)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never put runtime data, volumes, test artifacts, credentials, or generated secrets in an image layer or source checkout.
- Never publish a raw protocol port through a random remap or HTTP reverse proxy; publish it only according to its protocol contract.
- Never rely on an external entrypoint script for application initialization that belongs in the binary.
- Never treat container build success as proof of runtime health or security.

## CRITICAL - ALWAYS DO

- Follow the specified multi-stage image, pinned base, OCI metadata, binary paths, rootfs overlay, user, and health check.
- Keep production, all-in-one, development, and test compose topologies separate with the exact mounts, ports, and resource boundaries.
- Persist configuration and data only through the named volumes and use application-container defaults when appropriate.
- Verify container startup, health, signal shutdown, and volume behavior in the required isolated tests.

## Key rules summary

- Container raw-port mapping preserves the configured host port; internal app HTTP uses the fixed container port specified by AI.md.
- The app initializes itself; overlays contain only build-time service configuration and required support files.
- OCI `org.opencontainers.image.documentation` points to `DOCS_URL` or the provider-specific repository `docs/` path, never the repository root.

For complete details, see AI.md PART 27.
