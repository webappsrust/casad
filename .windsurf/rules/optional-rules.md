---
trigger: always_on
---

# Optional Rules (PART 34, 35, 36)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never activate an optional PART unless SPEC.md explicitly declares it active.
- Never treat external identity federation as domain-password authority or allow public registration against IDEA.md's domain onboarding model.
- Never grant access because a route or UI exists; enforce identity, scope, role, and ownership at every server boundary.
- Never let regular-user, organization, or custom-domain concepts weaken Server Admin or domain-directory authority.

## CRITICAL - ALWAYS DO

- Implement every activated PART completely with its required authentication, authorization, audit, data, API, UI, tests, and documentation.
- Casad SPEC.md activates Part 34; preserve its authoritative domain identity, private onboarding, and user/device scope requirements.
- Keep Parts 35 and 36 inactive unless SPEC.md declares them active.

## Key rules summary

- Part 34 separates always-required Server Admin accounts from optional regular users; its registration mode governs only public registration.
- OIDC/LDAP/SAML onboarding must follow the required first-login confirmation and collision-safe username flow.

For complete details, see AI.md PART 34, 35, 36.
