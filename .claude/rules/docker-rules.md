# Docker Rules (PART 27)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never place runtime volumes or test data in the source checkout.
- Never expose raw protocol services through random remapped ports or HTTP proxying.
- Never bake credentials or generated runtime configuration into images.

## CRITICAL - ALWAYS DO

- Follow the specified multi-stage image, OCI labels, entrypoint, health check, and rootfs overlay rules.
- Keep production, development, and test compose files separate and use project-scoped networks.
- Verify image behavior and health after builds.

## Key rules summary

- Use the production image only for deployment; tests use isolated temp paths and test configuration.
- Bind public web traffic through the documented HTTP/reverse-proxy model.

For complete details, see AI.md PART 27.
