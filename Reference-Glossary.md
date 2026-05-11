# Glossary

Vitriol-specific terminology you'll see in the UI, the docs, and the codebase.

## A

**Active** — a user status meaning "can sign in and use the app." The default after sign-up + email verification.

**Admin** — built-in role. Can manage users at lower tiers, view server settings (read-only), run conversions with Stone + self-compile by default. Subject to daily/rate caps.

**AT Protocol** — Bluesky's underlying federation protocol. Vitriol's Bluesky notification kind uses AT Protocol's `createRecord` XRPC.

**Audit log** — every administrative action writes a row to the `audit_log` table for compliance + debugging. See [Admin → Audit log](Admin-Audit-Log.md).

**Auto-provisioning** — when an admin approves a pending Vitriol user, Vitriol automatically creates a matching user in the configured IdP (currently Authentik only). See [Admin → Auto-provision](Admin-Auto-Provision.md).

## B

**Banned** — user status meaning "permanent lockout, no auto-expiry." Reversible only by an admin clicking Unban.

**Base role** — a custom role's underlying built-in role, defining its capability ceiling. A custom role with `base_role=user` can never grant admin-only capabilities.

**Bearer token** — `Authorization: Bearer <api-key>` HTTP header pattern Vitriol uses for API auth.

**BARC** — Built-in Authorization with Role Customization. The permission model: five built-ins + operator-defined custom-role overlays + per-user grants.

**Bluesky** — decentralized social network using the AT Protocol. One of Vitriol's notification channel kinds.

## C

**Caddy** — popular reverse proxy with automatic TLS. A common front for Vitriol; reads cert files written by Vitriol's cert-pull feature.

**Cert pull** — Vitriol fetches renewed certificates from an external API into `/data/certs/` for the reverse proxy to use. Two modes: webhook (HTTP) or script (bash).

**Channel (notification)** — one configured notification destination (Discord webhook, Slack webhook, Telegram bot, etc.). Multiple channels can be active simultaneously.

**Capability** — a specific permission constant (`use_stone`, `delete_admin`, `view_server_tab`, etc.). Roles grant capabilities; capabilities gate actions.

**CLI** — `web/cli/vitriol_cli.py`, a thin Python wrapper around the HTTP API for scripted conversions.

**Client ID** / **Client Secret** — OAuth2/OIDC credentials. The Client ID is public; the Client Secret authenticates Vitriol to the IdP during token exchange. Stored Fernet-encrypted at rest in Vitriol.

**Coolify** — self-hosted PaaS that deploys Docker containers + reverse-proxies them. Vitriol works well behind Coolify when the `--proxy-headers` flag is on uvicorn (it is, in the shipped Dockerfile).

**Custom role** — operator-defined role overlay on top of a built-in base role. Add capabilities the base would allow; can't grant capabilities the base doesn't allow.

## D

**Daily limit** — per-role conversion cap that resets at UTC midnight. Per-user overrides supersede the role default.

**Delete on download** — retention option: remove a file from disk the moment a user successfully downloads it. Useful for ephemeral conversions.

**Discord webhook** — Discord-side URL that accepts POSTs and rebroadcasts the message into a channel. One of Vitriol's notification kinds.

## E

**Email verification** — clicking the link in a signup email to prove ownership of the email address. Required by default; can be turned off for SMTP-less deployments.

**Entrypoint** — `/entrypoint.sh` inside the container. Runs as root briefly (to chown `/data`), then drops to UID 1000 via `gosu` and execs uvicorn.

**Entra ID** — Microsoft's identity provider (formerly Azure Active Directory). Supported as an OIDC provider.

## F

**Fernet** — symmetric encryption scheme (AES-128-CBC + HMAC-SHA256). What Vitriol uses to encrypt at-rest secrets (SMTP password, OAuth secrets, etc.) with a PBKDF2-derived key from the `SECRET_KEY`.

**Files tab** — UI page (`/files`) showing your conversion outputs still on disk. See [User → Files tab](User-Files-Tab.md).

**Format** — a file type (PNG, PDF, MP3, etc.). Vitriol's engine converts between hundreds of formats.

**Fullchain** — TLS certificate file containing the leaf cert + intermediate CAs. Written by cert-pull to `/data/certs/fullchain.pem`.

## G

**Gotify** — self-hosted push notification server. One of Vitriol's notification kinds.

**gosu** — small tool for dropping privileges in container entrypoints. Used by Vitriol's entrypoint to switch from root → vitriol user.

**Grant (per-user)** — a flag on a user row that adds a capability regardless of role (`stone_enabled`, `self_compile_enabled`).

## H

**Hash (in export)** — SHA-256 of the canonical-JSON payload in a settings export. Import verifies the hash to detect tampering or corruption.

**Healthcheck** — Docker healthcheck endpoint at `/api/v1/health`. Returns `{"status": "ok"}` plus the running version.

**HMAC** — Hash-based Message Authentication Code. Used in cert-pull webhook signing (`X-Vitriol-Signature: sha256=...`).

## I

**IdP** — Identity Provider. The external system that authenticates users (Authentik, Google, Okta, etc.).

**Issuer URL** — the OIDC discovery URL for a provider, of the form `https://<host>/<path>`. Vitriol fetches `<issuer>/.well-known/openid-configuration` to learn the provider's endpoints + signing keys.

## J

**Jinja2** — the templating engine Vitriol uses for HTML pages. Templates live in `web/templates/`.

**Job** — one conversion task. Stored in the `jobs` table with status (queued/running/done/failed/cancelled) + bytes_in/out + filenames.

**JWT** — JSON Web Token. Vitriol uses HS256-signed JWTs for access tokens; the signing key is the `SECRET_KEY`. Refresh tokens are opaque (not JWTs).

## K

**Keycloak** — open-source identity provider from Red Hat. Supported as an OIDC provider.

**Kind (notification)** — one of the 8 supported notification types (discord, slack, ntfy, gotify, telegram, generic_webhook, script, bluesky).

## L

**Limits** — section in server settings for rate caps + max file size + per-role daily conversion caps.

**Linked identity** — an `OAuthIdentity` row tying a Vitriol user to their (provider, sub) pair. Created when a user signs in via SSO.

## M

**Master toggle** — section-level enable/disable for SMTP, Google SSO, GitHub SSO, etc. Lets the operator pause an integration without clearing credentials.

**Migration** — additive column changes that postdate the original `create_all` baseline. Applied by `ensure_schema()` on every boot, idempotent.

## N

**ntfy** — pub-sub push notification service ([ntfy.sh](https://ntfy.sh/)). Public or self-hosted. One of Vitriol's notification kinds.

**Notification channel** — see "Channel (notification)".

**Notify-all** — service function (`services/notifications.notify_all`) that fans a single message out to every enabled channel.

## O

**OAuth Identity** — see "Linked identity".

**OIDC** — OpenID Connect. An identity layer on top of OAuth2. Vitriol speaks OIDC for sign-in (issuer URL + discovery + ID token validation).

**Output retention** — per-role policy for how long converted files stay on disk before automatic cleanup. See [Operator → Output retention](Operator-Output-Retention.md).

## P

**Pandoc** — universal document converter, used by Vitriol's engine for most text-based format conversions.

**Pending** — user status during the approval queue: the user has signed up + verified email but no admin has approved them yet. They see only the "Awaiting approval" screen.

**Per-user grant** — see "Grant (per-user)".

**Permission** — see "Capability".

**Provisioning** — see "Auto-provisioning".

**Public base URL** — the URL users type in their browser. Used for verification email links + SSO redirect URI construction.

**Purelymail** — popular indie SMTP provider. One of the SMTP recipes in the operator docs.

## R

**Rate limit** — per-minute request cap. Both a global setting and per-role/per-user values.

**Recovery** — emergency operator escape hatch via `/data/server_config.json`. Lets you reset the super admin password or clear bad server settings without UI access.

**Refresh token** — long-lived opaque token (in HttpOnly cookie) that lets a user get a new access token without re-entering credentials.

**Retention** — see "Output retention".

**Reverse proxy** — Caddy / Traefik / nginx / etc. — terminates TLS and forwards to Vitriol's `:3825`.

**Role** — the built-in or custom role assigned to a user. Determines effective capabilities.

## S

**SAML** — alternative authentication protocol to OIDC. Authentik supports it; Vitriol doesn't directly (use OIDC instead).

**Saved-secret placeholder** — UI convention: secret fields show `•••••••••••• saved` placeholder when the column has a value, plus a green `✓ saved` badge. Leave blank on save to keep the existing value.

**SCIM** — System for Cross-domain Identity Management. Cross-provider user-provisioning standard. Not currently supported (Vitriol's auto-provision is Authentik-specific); could be added as a new `provision_kind`.

**Script (notification)** — one of the notification kinds. Runs `bash -c '<your script>'` inside the container with the message in `$VITRIOL_MESSAGE`.

**SECRET_KEY** — the master encryption key for at-rest secrets. Lives in `/data/.secret_key`, `vitriol.db`'s `_key_storage` table, and optionally an environment variable.

**Self-compile** — Stone-mode variant that produces `.py` or `.exe` outputs which emit the original file when executed.

**SMTP** — Simple Mail Transfer Protocol. How Vitriol sends email (verification, password reset, admin notifications).

**Slug** — URL-safe identifier. OIDC provider slugs become the callback path fragment (`/api/v1/auth/sso/<slug>/callback`).

**SphereSSL** — self-hosted cert authority by the same author as Vitriol. Cert-pull supports its `certPem`/`certKey` JSON shape.

**SSO** — Single Sign-On. Federated authentication where users sign in via an IdP.

**Stone** — Philosopher's Stone mode. Cross-format byte-preserving conversion where the original file's bytes are hidden inside the output via steganography. See [User → Stone mode](User-Stone-Mode.md).

**Sub** — OIDC "subject" claim. The IdP's stable user identifier, used by Vitriol to match repeated sign-ins.

**Super admin** — singleton built-in role with full permissions. DB-enforced as exactly one row. Cannot be deleted, demoted, or banned.

**Suspended** — user status meaning "temporary lockout with auto-expiry." Reverts to active automatically when the timestamp passes.

## T

**TAR** — `tar`-based archive format. Vitriol supports tar, tar.gz, tar.bz2, tar.xz, tar.zst.

**Tenant** — single instance of an Entra ID or Auth0 deployment. The tenant ID becomes part of the issuer URL.

**Test mode (SSO)** — popup-driven SSO round-trip that verifies the IdP config without creating a Vitriol user account. Triggered by `?test=1` on the start endpoint.

**Tier (disabled formats)** — Globally / Admin+below / User+below. Three cascading layers for blocking specific formats per role.

**Token (Authentik)** — long-lived API credential. Used for auto-provisioning so Vitriol can create Authentik users.

**TOTP** — Time-based One-Time Password. Not currently supported by Vitriol for user 2FA; could be added.

## U

**Unverified** — user status during the email-verification window. Hidden from the admin user list by default; auto-purges after 24 hours.

**Upload chunk size** — internal config: how big a chunk Vitriol reads from the upload stream at a time. Default 1 MB. Doesn't limit file size, just memory pressure during upload.

**uvicorn** — the ASGI server Vitriol runs under. Started with `--host 0.0.0.0 --port 3825 --proxy-headers`.

## V

**Vitriol** — the project. Named for vitriol, the alchemical reagent — symbolizes transformation between different elemental forms (matching the file-conversion theme).

**Verify Round-Trip** — Stone mode option. After conversion, immediately reverse and compare to original. Catches edge cases where the embedding scheme can't perfectly recover bytes.

**Viewer** — built-in role. Read-only — sees the UI but can't run conversions. Has a "Request access" button to escalate.

**Volume** — Docker persistent storage. Vitriol's `/data` directory is the volume mount point.

## W

**WAL** — SQLite Write-Ahead Logging mode. Enabled by default in Vitriol's DB for better concurrent access.

**Webhook** — generic HTTP endpoint that receives messages or data. Vitriol uses webhooks for:
- Outbound notifications (Discord, Slack, etc.)
- Cert-pull (mode 1)
- Generic notification channel kind

## X

**X-Vitriol-Signature** — HTTP header Vitriol adds to cert-pull POST requests, containing `sha256=<hex>` of the body keyed with the shared HMAC secret.

## Z

**ZITADEL** — cloud-native open-source IdP. One of the templates in Vitriol's OIDC catalog.

**zstandard** / **zstd** — fast compression algorithm. Vitriol supports `.tar.zst` archives.

## Next

→ Back to **[Wiki home](Home.md)** or **[Permissions matrix](Reference-Permissions-Matrix.md)**
