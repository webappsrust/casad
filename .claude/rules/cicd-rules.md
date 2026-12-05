# CI/CD Rules (PART 28)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never use Dependabot or unpinned third-party actions.
- Never allow secret scanning, vulnerability scanning, or workflow-policy failures to pass silently.
- Never claim completion before checking the real CI run after a push.

## CRITICAL - ALWAYS DO

- Maintain equivalent build, test, security, release, and toolchain workflows for all required providers.
- Use Renovate, least-privilege workflow permissions, and required image/action pinning.
- Run workflow policy checks before adding or changing provider workflows.

## Key rules summary

- GitHub is this repository's detected provider; still maintain the required multi-provider files.
- Verify triggered CI after every push and fix failures before reporting completion.

For complete details, see AI.md PART 28.
