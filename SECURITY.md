# Security policy

Clawser lets AI assistants act in a real browser, so security reports are taken seriously.

**Report a vulnerability:** open a private report via GitHub → Security → "Report a vulnerability". Please don't file public issues for security problems.

**In scope:** the Android app, the Cloudflare relay (`cloud/`) and the Node relay: authentication and OAuth, per-AI permission bypasses, blocked-site bypasses, vault bypasses, prompt-injection paths that trigger actions, and data exposure.

**Built-in protections:** OAuth 2.1 with PKCE, hashed tokens, per-AI read-only/full access, default-blocked sensitive sites, new-site prompts, fingerprint vault, approval for risky actions, http(s)-only navigation for AIs, private-network blocking in the reader, and rate-limited sign-in prompts.
