---
trigger: always_on
---

# AI Rules (PART 0, 1)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never edit `AI.md`; it is read-only and authoritative for implementation.
- Never guess product behavior, values, or security rules; read the relevant PART and ask only when it leaves a product decision unresolved.
- Never rush past cross-references, leave defects only in chat, or claim completion from a successful build alone.
- Never add unrequested features, stubs, placeholders, or unfinished TODO comments.

## CRITICAL - ALWAYS DO

- Follow `SPEC.md` only where it explicitly overrides `AI.md`; keep IDEA.md as the product definition and correct it when it conflicts with AI.md.
- Read the applicable PART before work, preserve existing behavior while aligning implementation, and verify the complete user-visible flow.
- Keep code, tests, IDEA.md, README, API descriptions, and docs synchronized.

## Key rules summary

- Track unfinished product implementation in `TODO.AI.md`; record only contradictions within AI.md in the designated template-issues file.
- Forms and workflows must be complete, secure, and tested; successful compilation is not the definition of done.

For complete details, see AI.md PART 0, 1.
