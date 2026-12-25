# CI/CD Rules (PART 28)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never use Dependabot or unpinned third-party actions; never loosen workflow permissions or expose write secrets to untrusted PR code.
- Never allow secret-scan, vulnerability, or workflow-policy failures to pass silently.
- Never claim completion before checking the actual provider CI run after a push.
- Never trigger release publishing without the required branch/tag and integrity preflight.

## CRITICAL - ALWAYS DO

- Ship all required provider workflows with equivalent build, test, security, release, and toolchain checks.
- Use Renovate, least-privilege permissions, immutable action pins, safe checkout behavior, and clear failure messages.
- Run workflow validation and security policy checks when provider files change.
- After pushing, inspect CI, fix failures, and verify the resulting run before reporting completion.

## Key rules summary

- GitHub is the detected remote provider, while GitLab, Gitea, Forgejo, and Jenkins files remain required.
- Release artifacts need checksums, release notes, SBOM, and supported provenance/attestation; never fake signing or attestations.
- OCI documentation metadata uses the configured docs URL or that provider's repository `docs/` fallback, never the repository root.

For complete details, see AI.md PART 28.
