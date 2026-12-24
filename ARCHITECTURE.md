# Caiioo Architecture: A Verification Walkthrough

This document explains, in plain prose, how Caiioo handles your Workspace OAuth tokens, your Workspace data, your BYOK AI keys, and the messages that pass through our infrastructure. Each claim is anchored to specific mirrored files in this repository and cross-checked in CI so you can verify it yourself.

The high-level picture:

> **Caiioo is built around the principle that the workspace should run next to your data, not the other way around.** Your Workspace OAuth tokens and BYOK provider keys are stored encrypted on your device. Your Workspace data — emails, calendar events, Drive files — flows directly from your device to Google or Microsoft. Our infrastructure is not in the data path. The relay we do operate is end-to-end encrypted on its message bus and runs as a separate, runtime-isolated Cloudflare Durable Object per user.

The rest of this document walks through that picture, explains the parts of it that are subtle, and is honest about the caveats.

---

## Pillar 1: Workspace OAuth tokens and BYOK keys live on your device, not on our servers

When you connect a Google or Microsoft account in Caiioo, you'll see the provider's standard OAuth consent screen. From a user's perspective, this looks identical to authorizing any other AI tool. The architectural difference is what happens to the resulting tokens.

**The proof, in code:** [`src/auth/connections-manager.ts`](src/auth/connections-manager.ts) is the module responsible for OAuth connections to external services (Gmail, Drive, Calendar, Microsoft 365, etc.). The `OAuthConnection` record — including `accessToken` and `refreshToken` fields — is persisted through the local storage adapter. There is no code path in this file that writes those fields to a central database or transmits them to our infrastructure for storage. The storage adapter is platform-aware: it uses Keychain on Apple platforms, Android Keystore on Android, encrypted local storage on desktop, and the browser's extension storage in the extension.

**Bring-your-own OpenRouter key (pure on-device PKCE):** [`src/providers/openrouter-oauth.ts`](src/providers/openrouter-oauth.ts) runs OpenRouter one-click sign-in (`connectOpenRouterPKCE`) strictly on your device across all 7 platforms (iOS, Android, macOS, Windows, Linux, browser extensions, and web). Your device generates the PKCE `code_verifier` and single-use CSRF `state`, strictly verifies the returned `state`, and exchanges the authorization code directly against `https://openrouter.ai/api/v1/auth/keys` — never through the Caiioo relay. The legacy server-side route at [`relay/api/openrouter-oauth.ts`](relay/api/openrouter-oauth.ts) has been permanently retired (`410 Gone`, `OPENROUTER_OAUTH_RETIRED`), keeping only authenticated `delete_key` so older installs can purge any legacy row.

**What happens when the agent reads your inbox:** the agentic orchestrator pulls the Bearer token from the on-device storage adapter and makes an API call from your device directly to `gmail.googleapis.com` (or the equivalent endpoint for the relevant service). Caiioo's infrastructure is not in that request path. You can verify this by running a network monitor — see the network-traffic table on [caiioo.ai/trust](https://caiioo.ai/trust).

---

## Pillar 2: The relay's message bus is end-to-end encrypted

When Caiioo components on different devices need to coordinate — your browser extension talking to your desktop app, your phone talking to a desktop, the side-panel UI invoking a tool that runs natively on macOS — they do so through a relay we host at `relay.caiioo.ai`. The relay is the rendezvous point that lets your devices find each other across networks.

**The proof, in code:** [`relay/user-relay.ts`](relay/user-relay.ts) is the Cloudflare Durable Object that handles WebSocket connections. The file's own header documentation states:

> *"User Relay Durable Object — Manages WebSocket connections for a single user. Routes messages between the user's server(s) and client devices. Supports multiple server connections with priority-based primary election. Handles E2E encrypted messages (opaque to relay) and key exchange."*

The handlers for the `'ENCRYPTED'` message type (search the file for `'ENCRYPTED'`) route ciphertext without inspecting or decrypting payloads. Key exchange between your devices happens through the relay envelope (`key_exchange`), while the relay never holds, requests, or sees the symmetric session key your devices derive. From the relay's perspective, every subsequent message is opaque ciphertext. It can route messages to the right destination, but it cannot decrypt them.

**What this rules out:** an attacker who compromises the relay infrastructure (or, hypothetically, compels us to surveil) cannot read the contents of the messages flowing through it, because the relay is not architecturally able to.

---

## Pillar 3: The relay is single-tenant per user, by construction

Caiioo's relay is built on Cloudflare Durable Objects. Each user gets their own `UserRelay` instance — a separate, runtime-isolated piece of compute and storage (and optional Teams organizations use a separate per-org `OrgRelay` Durable Object). There is no shared multi-tenant database holding every user's live session state, because there is no multi-tenant database at all in that role.

**The proof, in code:** [`relay/user-relay.ts`](relay/user-relay.ts) defines `class UserRelay extends DurableObject`. Cloudflare's DO runtime guarantees one isolated instance per object ID. Different users have different object IDs (derived from the user identifier in the routing layer), and instances do not share memory, storage, or compute. This is enforced by Cloudflare's runtime, not by application-level access control.

**What this rules out:** lateral movement from one compromised user's session to any other user's data. There is no shared backing store to pivot through.

---

## Pillar 4: Caiioo-held service credentials are encrypted at rest

For users who opt into Caiioo's **included / managed AI credits** (OpenRouter managed keys, CometAPI wallet, or Confidential AI via Tinfoil) rather than bringing their own key, we hold *Caiioo-owned* operational service credentials in D1 so we can meter usage against our provider accounts without requiring the user to manage API keys. The distinction matters: these are operational service credentials provisioned by Caiioo for managed-credit metering, not your Workspace OAuth tokens or BYOK keys.

Because they are still credentials, we encrypt them at rest.

**The proof, in code:** [`relay/api/crypto.ts`](relay/api/crypto.ts) implements `encryptAtRest()` and `decryptAtRest()` using AES-256-GCM with an HKDF-derived key from the server-side secret `PF_TOKEN_SECRET`. The random 12-byte IV is encoded alongside the ciphertext as `base64url(iv).base64url(ciphertext)`; `isEncryptedAtRest()` detects that shape so the code can distinguish encrypted values from pre-migration plaintext.

**Where encryption happens on the live write paths:**
- [`relay/api/provision-user-key.ts`](relay/api/provision-user-key.ts) and [`relay/api/openrouter-key-reissue.ts`](relay/api/openrouter-key-reissue.ts) call `encryptAtRest(..., env.PF_TOKEN_SECRET)` before writing Caiioo-provisioned OpenRouter credit keys into `user_provisioned_keys`.
- [`relay/api/tinfoil.ts`](relay/api/tinfoil.ts) calls `encryptAtRest(..., env.PF_TOKEN_SECRET)` before writing managed Confidential AI keys into `tinfoil_wallets`.
- [`relay/api/openrouter-oauth.ts`](relay/api/openrouter-oauth.ts) previously wrote into `pf_service_keys` and is now permanently retired (`410 Gone`, `OPENROUTER_OAUTH_RETIRED`); only authenticated `delete_key` remains so older installs can remove any legacy row.

**Where the claim is annotated in the schema:** [`relay/db/schema.sql`](relay/db/schema.sql) is auto-generated from all checked-in D1 migrations (and checked for drift in CI) and carries encryption-at-rest annotations above `pf_service_keys`, `provisioned_keys`, `user_provisioned_keys`, `tinfoil_wallets`, and `organization_api_keys`.

**What this rules out:** a Caiioo employee with D1 console access, or an attacker who gains D1 read access, cannot recover those service credentials without *also* compromising the Worker-side `PF_TOKEN_SECRET`. The secret lives only as a Cloudflare Worker secret and never enters D1, the mirror, or any code path that writes to disk.

**What this does NOT claim:** encryption-at-rest is not a substitute for careful access control, and it does not protect a managed service key in memory while the Worker is proxying a managed-credit call. It is a defense-in-depth measure against raw database exfiltration.

---

## What is and isn't in our central database

We operate a central database (Cloudflare D1) for the operational state that genuinely needs to be central. Honesty matters here.

**The proof, in code:** [`relay/db/schema.sql`](relay/db/schema.sql) is the complete consolidated production schema — every live table and column that exists, verified automatically against our migrations in CI. You can read it end-to-end in a few minutes.

The database stores:

- **Account identity & sessions:** email, password hash (if using password login), social-login subject IDs (Google/Apple/Microsoft), passwordless email OTP hashes (`email_auth_codes`), linked device metadata (`device_links`), token revocation/rotation families (`revoked_tokens`, `token_families`), and email preferences (`email_suppression`, `lifecycle_email_sends`).
- **Billing, licenses, promotions & referrals:** Stripe customer/subscription IDs, licenses, credit purchases, provider promotions, and referral attribution/ledger tables.
- **Managed AI credit wallets & Caiioo-owned provider keys:** wallet balances/ledgers for Caiioo's managed credits (`cometapi_*`, `tinfoil_*`, `keenable_usage`, `guest_trial_wallets`, `user_credit_preferences`) and encrypted-at-rest Caiioo-provisioned service keys (`user_provisioned_keys`, `provisioned_keys`, plus legacy `pf_service_keys` awaiting cleanup).
- **Teams & organizations (optional):** organization membership, invites, seat counts, domain verification, and team-shared encrypted keys (`organizations`, `organization_members`, `organization_invites`, `organization_api_keys`).
- **Opt-in published shares (optional):** metadata for Slates or threads that a user explicitly chooses to publish via a public or recipient-restricted share link (`shares`, `restricted_shares`, `restricted_share_recipients`).
- **Opt-in inbound messaging webhook routes (optional):** routing metadata (`messaging_webhook_routes`) used only if you configure WhatsApp/Telegram/Slack inbound bridges.
- **Community Hub, OTA release ledger & operational metadata:** public Hub package listings/ratings (`hub_packages`, `hub_ratings`), OTA publish sequence ledger (`ota_publishes`), terms-change monitor hashes (`terms_monitor_sources`), anonymous opt-in telemetry (`usage_events`), legacy mobile bug reports (`bug_reports`), and security audit logs (`audit_logs`, backed by SQLite triggers on tier/staff privilege changes).

The database **does not** store:

- Your Workspace OAuth tokens (Gmail, Calendar, Drive, Microsoft 365). Those live on your device only.
- Your BYOK AI provider API keys (Anthropic, OpenAI, Google AI, xAI, OpenRouter PKCE, etc.). Those live on your device only.
- Your private conversation histories or attachments. Conversations live in your local storage (and optional end-to-end encrypted personal sync); the only exceptions are snapshots you explicitly choose to publish via `shares` / `restricted_shares`.
- Your Workspace data (emails, calendar events, Drive files). Those are read directly from Google/Microsoft to your device, never passing through our infrastructure.
- The plaintext contents of any message that flows through the WebSocket relay. The relay sees ciphertext only.

A breach of our central database would expose account/billing identity, audit logs, managed-wallet ledgers, opt-in share metadata, and encrypted managed-service-key ciphertexts. It would not yield Workspace OAuth tokens, BYOK API keys, private conversations, or Workspace data, because those are not in there to take.

---

## The honest caveats

This is a different threat model, not a magic shield. The qualifiers we'd rather you hear from us than discover.

### The OAuth code-exchange briefly touches our relay (for `client_secret` providers)

Google (and Microsoft, GitHub, Slack) require the OAuth `client_secret` to be presented at the token-exchange step. That secret cannot be shipped in client code, so our stateless relay attaches the `client_secret` and forwards your authorization code to the provider in exchange for the access and refresh tokens. The tokens come back through the relay and are immediately returned to your device for storage. They are not persisted in our infrastructure.

**The proof, in code:** [`relay/api/oauth-token-handler.ts`](relay/api/oauth-token-handler.ts) is the relay-side handler. It accepts the authorization code from the device, calls the provider's token endpoint with the `client_secret`, and returns the token response to the device without persisting Workspace OAuth tokens to D1. (For Caiioo's Slack app specifically, it records only the non-secret Slack workspace/bot identifiers needed to prove webhook-route ownership — never the Slack OAuth tokens.) The `client_secret` itself lives only as a Cloudflare Worker secret.

**Why this is the way it is:** every native Google-integrated app you've ever used has a server component for this same reason. It's a provider OAuth constraint, not a Caiioo design choice. Where a provider does *not* require a client secret — such as OpenRouter PKCE ([`src/providers/openrouter-oauth.ts`](src/providers/openrouter-oauth.ts)) — we run the token exchange directly from your device with zero relay involvement.

### Custom OAuth endpoints let you bypass our OAuth client entirely

Caiioo supports configuring custom OAuth endpoints (BYOA). A user willing to provision their own OAuth client in Google Cloud Console (or Microsoft Entra) can avoid Caiioo's OAuth client and our relay's exchange step altogether. Once configured, the auth flow is between your device and Google/Microsoft with Caiioo nowhere in the loop.

### Device compromise still matters

If your laptop or phone is compromised, your local tokens are compromised. Our architecture moves the attack surface from "vendor's central vault" to "your endpoint." That is a smaller and more defensible surface — there is no centralized target whose compromise scales to thousands of users — but it is not zero. Standard endpoint hygiene (full-disk encryption, OS up to date, trusted extensions) still applies.

### Login-tier "Sign in with Google / Apple" is identity-only

If you sign into Caiioo itself with Google or Apple, that flow is identity-only and creates a Basic connection scoped to your account. It does not grant the AI access to your inbox, calendar, or Drive unless you separately connect those Workspace scopes.

### Supply-chain attacks on Caiioo itself are still conceivable

A compromised update channel could in principle ship code that exfiltrates tokens from your device. We mitigate this with code signing and notarization on every platform we ship — Apple notarization on macOS and iOS, Google Play Protect on Android, Microsoft signing on Windows, and Chrome Web Store / Edge Add-ons review processes for the extension — plus cryptographic verification of signed OTA bundles. We do not claim this risk is zero; we claim it is materially smaller and harder to exploit at scale than a central SaaS token vault.

---

## Threat model summary

| Scenario | Outcome under Caiioo's architecture |
|---|---|
| An attacker breaches our central database | Yields account identity, billing/wallet ledgers, audit logs, opt-in share metadata, and encrypted managed-service-key ciphertexts. Does **not** yield Workspace OAuth tokens, BYOK API keys, private conversations, or Workspace data, because those aren't stored centrally. |
| An attacker compromises our relay | Can disrupt service availability. Cannot read the WebSocket message contents (E2E ciphertext only). Cannot pivot to read another user's live session (per-user DO isolation). |
| An attacker compromises one user's Durable Object | Cannot use that compromise to access any other user's live session. No shared live-session backing store between users. |
| Compelled disclosure (subpoena, NSL, etc.) | We can produce account identity, billing/wallet records, audit logs, and opt-in public share metadata. We cannot produce Workspace tokens, BYOK keys, private conversation content, or Workspace data, because we don't have them. We cannot decrypt message bus traffic, because we don't hold the keys. |

The architecture does not protect against:

- A compromise of the user's device.
- A compromise of our update/release pipeline that ships a malicious client.
- Mistakes by the user (e.g., installing untrusted browser extensions that act on the same data).
- Bugs we haven't found yet. (See [SECURITY.md](SECURITY.md) for how to report them.)

---

## Cross-references to live verification

The companion blog post — [Not in the middle: why a Context AI–style breach against Caiioo would yield nothing useful](https://caiioo.ai/blog/not-in-the-middle-vercel-context-ai-breach) — includes a network-traffic table that shows what you'd see in Little Snitch, GlassWire, or Wireshark while using Caiioo normally.

The trust page at [caiioo.ai/trust](https://caiioo.ai/trust) has an interactive data-flow diagram that visualizes the same architecture.

---

## Found something this document doesn't address?

Open an issue, or for security-relevant questions, follow the disclosure process in [SECURITY.md](SECURITY.md). We treat both seriously.
