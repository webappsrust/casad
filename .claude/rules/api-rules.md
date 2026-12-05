# API Rules (PART 13, 14, 15)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never add unversioned API routes except those explicitly listed in AI.md.
- Never keep legacy route aliases or return credentials in query strings.
- Never make API and browser handlers diverge for documented aliases.

## CRITICAL - ALWAYS DO

- Follow the route inventory in IDEA.md and AI.md, with correct HTTP methods and status codes.
- Use the standard JSON success/error envelopes, content negotiation, and request IDs.
- Enforce TLS and certificate behavior defined by the specification.

## Key rules summary

- Every GET route supports HEAD with matching metadata and no response body or state changes.
- Pair user-facing and admin APIs with their required server-rendered pages.

For complete details, see AI.md PART 13, 14, 15.
