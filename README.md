# Caiioo Transparency

This repository publishes the security-critical files from Caiioo's main codebase so that anyone can read, audit, or independently verify the privacy and security claims on [caiioo.ai/trust](https://caiioo.ai/trust).

Caiioo is a powerful, privacy-first workspace with an agentic orchestrator and chat interface that runs across desktop, mobile, browser extensions, and web. Our trust posture is structural — it holds because of how the code is written, not because of what we promise. This repo lets you check that for yourself.

## What's in this repo

A curated subset of files mirrored automatically from our main (private) repository, guarded in CI against schema, claim, and documentation drift:

| File | What it proves |
|---|---|
| `src/auth/connections-manager.ts` | Workspace OAuth tokens (Gmail, Drive, Calendar, Microsoft 365, etc.) are stored encrypted on the user's device, not on our servers. |
| `src/auth/google-oauth.ts` | The shape of the Google login + Workspace-access OAuth flow. |
| `src/providers/openrouter-oauth.ts` | Pure on-device OpenRouter PKCE sign-in across all 7 platforms. Generates `code_verifier` and single-use CSRF `state` locally and exchanges directly with OpenRouter — zero relay custody of BYOK keys. |
| `relay/user-relay.ts` | The relay's WebSocket message bus is end-to-end encrypted (`UserRelay` per-user Durable Object). The relay routes opaque ciphertext between your devices and cannot read it. |
| `relay/api/oauth-token-handler.ts` | The OAuth code-exchange handler is a stateless proxy for providers that require a server-side `client_secret` (Google, Microsoft, Slack, etc.). It attaches the secret, exchanges the code, and returns tokens to the device without persisting Workspace OAuth tokens. |
| `relay/api/crypto.ts` | The encrypt-at-rest primitives: AES-256-GCM with an HKDF-derived key from the server-side Worker secret `PF_TOKEN_SECRET`. |
| `relay/api/openrouter-oauth.ts` | Retired server-side OpenRouter OAuth endpoint (returns `410 Gone` for initiation, callback, `store_key`, and `get_key`; retains only authenticated `delete_key` for legacy row cleanup). |
| `relay/api/provision-user-key.ts` | Encrypt-at-rest write path for Caiioo-owned managed OpenRouter credit keys (`user_provisioned_keys`). |
| `relay/api/openrouter-key-reissue.ts` | Encrypt-at-rest key rotation/reissue path for Caiioo-owned managed OpenRouter credit keys. |
| `relay/api/tinfoil.ts` | Confidential AI (Tinfoil) wallet provisioning and encrypt-at-rest key custody (`tinfoil_wallets`). |
| `relay/db/schema.sql` | The complete, auto-generated consolidated production D1 schema — every live table and column that exists, and by omission every one that doesn't. No columns exist for Workspace OAuth tokens, private conversations, or Workspace data. |
| `ARCHITECTURE.md` | A narrative walk-through of the privacy and security architecture, cross-checked in CI against the mirrored files above. |

## What's NOT in this repo, and why

- **The agentic orchestrator, the side-panel UI, the modes, and the prompts.** These are the product. Open-sourcing them is a separate decision we may revisit later, but they're not what's load-bearing for the privacy claims.
- **Non-security-relevant relay code.** Stripe webhooks, license rotation, billing webhooks, etc. They're proprietary and they don't touch your Workspace data.
- **Internal admin tooling, CI configuration, deploy scripts, secrets management.** Out of scope on principle.
- **The benchmark pipeline, the website, the marketing assets.** Not security-relevant.

If you think a file should be in scope but isn't, open an issue and tell us why.

## How this repo is kept current

A GitHub Action in our private monorepo mirrors the in-scope files and documentation into this repo **once daily** (09:17 UTC), and we also trigger it manually immediately after security-relevant changes. CI runs an automated counter-drift suite (`transparency-drift.test.ts`) on every PR and push to `main` to catch schema drift, unmirrored `encryptAtRest` write paths, broken links, or stale architecture claims before they can reach this repo.

If you have a fix for security-relevant code, please follow the disclosure process in [SECURITY.md](SECURITY.md).

## How to read this repo

The shortest path:

1. Read [ARCHITECTURE.md](ARCHITECTURE.md). It walks the architecture pillar-by-pillar with references into the mirrored files.
2. Cross-check the claims against the actual files, including the complete production D1 table inventory in [relay/db/schema.sql](relay/db/schema.sql).
3. If you want to verify the live behavior, see the "Verify it yourself" section of [caiioo.ai/trust](https://caiioo.ai/trust) — it includes a network-traffic table you can reproduce with Little Snitch, GlassWire, or Wireshark.

## Reporting a security issue

See [SECURITY.md](SECURITY.md). The short version: email `security@caiioo.ai`. We commit to acknowledgement within 2 business days and an initial assessment within 5.

## License

The mirrored code in this repo is licensed under [Apache 2.0](LICENSE). The documentation (`ARCHITECTURE.md`, this `README.md`, `SECURITY.md`, `ACKNOWLEDGMENTS.md`) is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The Apache license here is for the mirrored excerpts. Caiioo's main codebase remains proprietary under separate terms.

## Contact

- Security issues: `security@caiioo.ai`
- General inquiries: `hello@caiioo.ai`
- Website: [caiioo.ai](https://caiioo.ai)
- Trust page: [caiioo.ai/trust](https://caiioo.ai/trust)
