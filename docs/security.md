# Security

Casad's trust boundaries, sensitive data, threat model, and product security decisions are documented in [IDEA.md](https://github.com/webappsrust/casad/blob/main/IDEA.md#business-logic). AI.md Part 11 defines the required implementation controls.

The current server exposes a public health page and health API. Authentication, authorization, CSRF protection, rate limits, secrets storage, audit logging, and the other product security controls are not implemented yet. The health response reports an unhealthy state because core services are unavailable. The current implementation is not suitable for production or for exposure to untrusted networks.

Report security defects through the project's configured security reporting channel when one is established. Until then, do not include credentials, tokens, personal data, or other sensitive material in public issues or test output.
