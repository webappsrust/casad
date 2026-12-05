# Optional Feature Rules (PART 34, 35, 36)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never implement an optional part unless `SPEC.md` activates it.
- Never treat external web federation as domain-password authority or allow public registration when IDEA.md excludes it.
- Never grant organization or custom-domain behavior merely because a route or UI exists.

## CRITICAL - ALWAYS DO

- Implement activated optional parts completely and follow their full authorization/data rules.
- Part 34 is REQUIRED for Casad by SPEC.md; preserve domain identity authority and the product scope in IDEA.md.
- Keep Parts 35 and 36 inactive unless SPEC.md declares them required.

## Key rules summary

- Scope Part 34 to Casad's authenticated domain-user portal and administration requirements.
- Do not infer additional capabilities from the activation of Part 34.

For complete details, see AI.md PART 34, 35, 36.
