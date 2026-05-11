# API reference: Integrations

Multi-row OIDC providers and multi-channel notification webhooks. Both follow the same shape: list / create / patch / delete / (optional test).

All endpoints require super-admin.

## OIDC providers

Multiple OIDC IdPs can be registered simultaneously. Each gets its own button on the sign-in page and its own callback URL fragment.

### List

```http
GET /api/v1/server/oidc-providers
```

```json
[
  {
    "id": 1,
    "slug": "authentik",
    "display_name": "Authentik",
    "issuer": "https://auth.example.com/application/o/vitriol/",
    "client_id": "...",
    "client_secret_set": true,
    "scopes": "openid email profile",
    "enabled": true,
    "last_test_at": "2026-03-01T12:34:56Z",
    "last_test_ok": true,
    "provision_kind": "authentik",
    "provision_on_approve": true,
    "provision_api_token_set": true
  }
]
```

### Create

```http
POST /api/v1/server/oidc-providers
Content-Type: application/json

{
  "display_name": "Authentik",
  "slug": "authentik",
  "issuer": "https://auth.example.com/application/o/vitriol/",
  "client_id": "...",
  "client_secret": "...",
  "scopes": "openid email profile",
  "enabled": true,
  "provision_kind": "authentik",
  "provision_on_approve": true,
  "provision_api_token": "..."
}
```

- `slug` is URL-safe (lowercase, dashes); becomes part of `/api/v1/auth/sso/<slug>/callback`. Auto-derived from `display_name` if omitted.
- `client_secret` is **required** on create (returns 400 if blank).
- `provision_kind` is `"none"` (default) or `"authentik"`. Future kinds (`keycloak`, `scim`, etc.) plug in here.
- `provision_api_token` is the IdP-side admin token used when `provision_on_approve = true` fires the auto-provisioning POST.

Reserved slugs (`google`, `github`, `providers`) are rejected with `400`.

Slug collisions with an existing OIDC row return `409`.

### Update

```http
PATCH /api/v1/server/oidc-providers/{id}
```

All fields optional. `client_secret` and `provision_api_token` follow the saved-secret convention:

- Omit → keep current
- Empty string `""` → clear
- Non-empty → replace

```bash
# Quick toggle on/off
curl -X PATCH https://app.vitriol.rocks/api/v1/server/oidc-providers/1 \
  -H "Authorization: Bearer vit_..." \
  -H "Content-Type: application/json" \
  -d '{"enabled": false}'

# Update the token after Authentik rotation
curl -X PATCH ... -d '{"provision_api_token": "<new-token>"}'
```

### Delete

```http
DELETE /api/v1/server/oidc-providers/{id}
```

Users who previously signed in via this provider keep their accounts (with a now-orphan OAuthIdentity), but can no longer use that button.

### Testing an OIDC provider

The test flow is browser-driven via the SSO start endpoint with `?test=1` — see [Reference-API-Auth → SSO round-trip](Reference-API-Auth). No separate REST endpoint for OIDC testing because the OAuth dance needs a real browser.

The browser-driven test stamps `last_test_at` and `last_test_ok` on the row on success.

### Authentik auto-provisioning

When `provision_kind = "authentik"` and `provision_on_approve = true`:

1. Admin approves a pending Vitriol user
2. Vitriol POSTs to `https://<authentik-host>/api/v3/core/users/` with `{username, name, email, is_active: true}` using `provision_api_token` as bearer
3. Authentik creates the user with no password set
4. User uses Authentik's password-recovery flow to set their own

Per-provider failures don't block the approval — see [Admin → Auto-provisioning](Admin-Auto-Provision) for the full flow.

## Notification channels

Multi-channel admin alert fan-out. Every enabled channel receives a copy of every notification.

### List

```http
GET /api/v1/server/notification-channels
```

```json
[
  {
    "id": 1,
    "kind": "discord",
    "name": "Ops Discord",
    "enabled": true,
    "config": {},
    "secret_set": true,
    "last_test_at": "2026-03-01T12:34:56Z",
    "last_test_ok": true,
    "last_test_error": null
  },
  {
    "id": 2,
    "kind": "ntfy",
    "name": "Self-hosted ntfy",
    "enabled": true,
    "config": {
      "server_url": "https://ntfy.example.com",
      "topic": "vitriol-alerts",
      "auth_kind": "bearer"
    },
    "secret_set": true,
    "last_test_at": null,
    "last_test_ok": null,
    "last_test_error": null
  }
]
```

### Create

```http
POST /api/v1/server/notification-channels
Content-Type: application/json

{
  "kind": "discord",
  "name": "Ops Discord",
  "enabled": true,
  "config": {},
  "secret": "https://discord.com/api/webhooks/..."
}
```

`kind` is one of: `discord`, `slack`, `ntfy`, `gotify`, `telegram`, `generic_webhook`, `script`, `bluesky`.

### Per-kind config schemas

The `config` object and `secret` field shape vary by kind:

| Kind | `config` keys | `secret` |
|---|---|---|
| `discord` | (empty) | webhook URL |
| `slack` | (empty) | webhook URL |
| `ntfy` | `server_url`, `topic`, `auth_kind: 'none'|'bearer'|'basic'` | token or `user:pass` (or empty for `none`) |
| `gotify` | `server_url` | app token |
| `telegram` | `chat_id` | bot token |
| `generic_webhook` | `url`, `method`, `headers_json`, `body_template` (with `{message}`) | optional bearer token (auto-added as `Authorization` header) |
| `script` | `script` (bash body — `$VITRIOL_MESSAGE` in env) | (unused) |
| `bluesky` | `handle`, `server` (default `https://bsky.social`) | app password |

#### Examples

```bash
# Discord
curl -X POST https://app.vitriol.rocks/api/v1/server/notification-channels \
  -H "Authorization: Bearer vit_..." \
  -H "Content-Type: application/json" \
  -d '{
    "kind": "discord",
    "name": "Ops Discord",
    "enabled": true,
    "config": {},
    "secret": "https://discord.com/api/webhooks/..."
  }'

# Slack
curl ... -d '{
  "kind": "slack",
  "name": "#ops-alerts",
  "enabled": true,
  "config": {},
  "secret": "https://hooks.slack.com/services/..."
}'

# ntfy with bearer auth
curl ... -d '{
  "kind": "ntfy",
  "name": "Self-hosted ntfy",
  "enabled": true,
  "config": {
    "server_url": "https://ntfy.example.com",
    "topic": "vitriol-alerts",
    "auth_kind": "bearer"
  },
  "secret": "<your-token>"
}'

# Gotify
curl ... -d '{
  "kind": "gotify",
  "name": "Push gateway",
  "enabled": true,
  "config": {"server_url": "https://gotify.example.com"},
  "secret": "<app-token>"
}'

# Telegram
curl ... -d '{
  "kind": "telegram",
  "name": "Admin chat",
  "enabled": true,
  "config": {"chat_id": "-1001234567890"},
  "secret": "<bot-token>"
}'

# Generic webhook
curl ... -d '{
  "kind": "generic_webhook",
  "name": "Internal router",
  "enabled": true,
  "config": {
    "url": "https://hooks.internal/notify",
    "method": "POST",
    "headers_json": "{\"X-Source\": \"vitriol\"}",
    "body_template": "{\"text\": \"{message}\"}"
  },
  "secret": "<optional-bearer>"
}'

# Script
curl ... -d '{
  "kind": "script",
  "name": "Local logger",
  "enabled": true,
  "config": {
    "script": "echo \"[$(date)] $VITRIOL_MESSAGE\" >> /data/logs/notifications.log"
  }
}'

# Bluesky
curl ... -d '{
  "kind": "bluesky",
  "name": "Status account",
  "enabled": true,
  "config": {"handle": "vitriol-status.bsky.social", "server": "https://bsky.social"},
  "secret": "<app-password>"
}'
```

### Update

```http
PATCH /api/v1/server/notification-channels/{id}
```

```bash
# Quick toggle
curl -X PATCH .../notification-channels/1 ... -d '{"enabled": false}'

# Rotate Discord webhook
curl -X PATCH .../notification-channels/1 ... -d '{"secret": "https://discord.com/api/webhooks/..."}'

# Rename
curl -X PATCH .../notification-channels/1 ... -d '{"name": "#ops-emergency"}'
```

Sending `"secret": ""` (empty string) clears the secret. Omitting `secret` keeps the existing one.

### Delete

```http
DELETE /api/v1/server/notification-channels/{id}
```

### Test

```http
POST /api/v1/server/notification-channels/{id}/test
```

Fires a one-off "Vitriol — test notification." through that channel only.

Returns `{"message": "Test notification sent."}` on success, or `502` with the underlying error class (HTTP status from the target, network timeout, etc.) on failure.

Stamps `last_test_at` + `last_test_ok` + `last_test_error` on the row so the admin UI's per-row pill reflects the outcome.

```bash
curl -X POST https://app.vitriol.rocks/api/v1/server/notification-channels/1/test \
  -H "Authorization: Bearer vit_..."
```

## Triggering notifications programmatically

The fan-out is internal — Vitriol calls `notify_all(db, message)` when admin events happen (new pending user, viewer access request). No external API to fire a custom notification through the channels currently.

If you need that ("send X message to every enabled channel"), the [Script](Notify-Script) channel kind is the workaround — wire a script that calls the other services directly. Or open a feature request.

## Migration from legacy Discord webhook

Older installs had `ServerSettings.discord_webhook_url` as a single field. On first boot after upgrading, Vitriol migrates that value into a row in `notification_channels` named "Discord (migrated)" with the same URL. The legacy column stays in the DB schema (for settings-export back-compat) but is no longer read by the notification fan-out.

## Next

→ **[WebSocket: live job progress](Reference-API-Websocket)**
