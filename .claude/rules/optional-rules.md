# Optional Rules (PART 34, 35, 36)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Activate optional PARTs according to AI.md's decision guide and the product needs defined by IDEA.md.
- Never treat external identity federation as domain-password authority or allow public registration against IDEA.md's domain onboarding model.
- Never grant access because a route or UI exists; enforce identity, scope, role, and ownership at every server boundary.
- Never let regular-user, organization, or custom-domain concepts weaken Server Admin or domain-directory authority.

## CRITICAL - ALWAYS DO

- Implement every activated PART completely with its required authentication, authorization, audit, data, API, UI, tests, and documentation.
- Casad's domain-user portal in IDEA.md requires Part 34; preserve authoritative domain identity, private onboarding, and user/device scope requirements.
- IDEA.md excludes general-purpose organizations and custom domains; keep Parts 35 and 36 inactive unless AI.md and IDEA.md are updated.

## Key rules summary

- Part 34 separates always-required Server Admin accounts from optional regular users; its registration mode governs only public registration.
- OIDC/LDAP/SAML onboarding must follow the required first-login confirmation and collision-safe username flow.
- Casad's IDEA.md activates Part 34; preserve the authoritative domain directory and prohibit public self-registration.

For complete details, see AI.md PART 34, 35, 36.
