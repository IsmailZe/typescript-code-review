# Security

## Input Validation
- Is all untrusted input (user data, external APIs, env vars, query params) validated at the entry point?
- Is validation allowlist-based (known-good), not denylist-based (known-bad)?
- Are file paths sanitized to prevent path traversal?

## Authentication & Authorization
- Are all new endpoints/resources protected by the correct auth middleware?
- Is authorization checked at the data level (row-level, object-level), not just the route level?
- Are privilege escalation paths possible (e.g., user can supply their own role)?

## Injection
- **SQL**: are all queries parameterized — no string concatenation into queries?
- **Command**: are shell commands avoided; if unavoidable, are arguments escaped and never user-supplied?
- **XSS**: is user-supplied content escaped before rendering in HTML/JS?
- **SSTI**: are template engines passed untrusted strings directly?
- **Log injection**: are newlines/control chars stripped from user data before logging?

## Sensitive Data Exposure
- Are secrets, tokens, and credentials never hardcoded or logged?
- Is PII excluded from logs, error messages, and stack traces?
- Are responses stripped of internal fields the caller shouldn't see?
- Is data at rest encrypted where required?

## Insecure Deserialization
- Are deserialized payloads from untrusted sources validated against a strict schema before use?
- Is object instantiation from deserialized data avoided (e.g., no `eval`, no class hydration from raw JSON)?

## Cryptography
- Are well-vetted libraries used — no homebrew crypto?
- Are deprecated algorithms avoided (MD5, SHA-1 for integrity, DES, RC4)?
- Are keys and IVs generated with a cryptographically secure RNG?
- Are secrets compared in constant time to prevent timing attacks?

## Dependencies
- Are new dependencies free of known CVEs?
- Are transitive dependency versions pinned or bounded to safe ranges?
- Are removed dependencies fully cleaned up (no orphaned imports)?
