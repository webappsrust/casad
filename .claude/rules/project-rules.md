# Project Rules (PART 2, 3, 4)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never change the project license or omit third-party license obligations.
- Never hardcode values that must come from IDEA.md, the actual remote, or derived project metadata.
- Never put runtime state, credentials, build output, or release artifacts in the checkout.
- Never expand the supported server OS boundary beyond Linux/BSD; the CLI and agent use their distinct cross-platform matrix.

## CRITICAL - ALWAYS DO

- Resolve project variables from IDEA.md first, then verified remote metadata, then project paths; keep `internal_name` and `internal_org` stable after first setup.
- Use the required source layout, naming, and platform-specific config/data/cache/log/backup paths.
- Keep generated build and test artifacts under the project-scoped OS temp directory.

## Key rules summary

- Casad is MIT licensed; account for every locked dependency in `LICENSE.md`.
- Linux server binaries use static musl builds; clients and agents follow their separate Part 33 platform matrix.
- Rustls uses the specified AWS-LC provider and hybrid post-quantum group; verify every supported static target.
- Preserve the product's domain identity and native-client responsibilities when aligning implementation.

For complete details, see AI.md PART 2, 3, 4.
