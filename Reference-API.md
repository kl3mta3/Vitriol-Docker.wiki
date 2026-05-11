# API reference — overview

Vitriol exposes an HTTP API at `/api/v1/`. Everything the web UI does is also doable from the API — same authentication, same role gates, same engine.

## Quick links

API surface is split into focused sub-pages so you can find what you need without scrolling:

- **[Auth & SSO](Reference-API-Auth)** — sign in, sign up, refresh, password reset, SSO flow, sign-out
- **[Conversions, Jobs, Files](Reference-API-Conversions)** — `/convert`, job lifecycle, output download, the Files tab
- **[Users & Custom roles](Reference-API-Users)** — admin user management + custom-role CRUD
- **[Server settings](Reference-API-Server)** — settings PATCH, secret key, export/import, test endpoints (SMTP / S3 / Discord), restart, cert pull, storage + performance fields
- **[Database providers](Reference-API-Database)** — provider CRUD, test/create-db/initialize-schema, migration worker + status, snapshot, set-active flow
- **[Integrations: OIDC + Notifications](Reference-API-Integrations)** — multi-row OIDC providers, multi-channel notification webhooks
- **[WebSocket: live job progress](Reference-API-Websocket)** — `/ws/jobs/{id}` event stream

For a curated highlights page aimed at developers evaluating Vitriol, see [vitriol.rocks/api.html](https://vitriol.rocks/api.html).

For machine-generated, always-current API schema, hit `/docs` on your deployment (Swagger UI) or `/openapi.json` (raw spec).

## Authentication

Two paths into the API, depending on how you're calling:

### API key (the normal path for scripts)

Issue a key from your **Profile → API keys** section. Vitriol shows it once on creation as `vit_<prefix>_<secret>`. Pass it as a Bearer token:

```bash
curl https://app.vitriol.rocks/api/v1/me \
  -H "Authorization: Bearer vit_..."
```

The key inherits your user's role and capabilities — admin users issue admin keys; regular users issue user-scoped keys.

### Session cookie (browser-driven UI)

When users sign in via `/signin`, Vitriol sets `vitriol_access` (15 min) and `vitriol_refresh` (30 days) HttpOnly cookies. Browser-driven code paths use those automatically.

API clients can also use cookies — see [Reference-API-Auth](Reference-API-Auth) for the `/auth/signin` flow.

## Response shapes

Every endpoint returns JSON unless documented otherwise (file streaming, etc.). Success responses are the resource directly or a `{"message": "..."}` envelope for actions with no body.

Errors return `{"detail": "<reason>"}`. Validation errors (`422`) use FastAPI's standard `{"detail": [{"loc": [...], "msg": "...", "type": "..."}, ...]}` shape — the web UI flattens this for display.

## HTTP status codes

| Code | Meaning |
|---|---|
| `2xx` | Success — body holds the resource |
| `400` | Bad request — usually means a malformed payload or invalid enum value. Body's `detail` explains. |
| `401` | Missing or invalid token / API key |
| `403` | Authenticated but lacks the required capability |
| `404` | Resource not found, OR caller can't see it (some endpoints return 404 instead of 403 to avoid leaking existence) |
| `409` | Conflict — duplicate username, duplicate email, etc. |
| `413` | Upload exceeds the user's effective `max_file_size_bytes` cap |
| `422` | Pydantic validation error |
| `429` | Rate limit exceeded — per-minute cap or daily conversion quota |
| `502` | Upstream error — SSO IdP failed, SMTP rejected, etc. Body includes the underlying exception class |
| `5xx` | Server error — check container logs for the traceback |

## Rate limits

- **Per-minute request rate** — configurable globally + per-role + per-user. Hit one → `429`.
- **Daily conversion quota** — counter resets at UTC midnight. Hit one → `429` with `Daily limit reached (X/Y)`.
- **Upload size** — three-tier resolution (per-user → custom-role → server default); see [Server settings](Reference-API-Server) for the layered cap.

Super admin has no daily cap and no file-size cap.

## Versioning

Current API is `v1`. Path prefix `/api/v1/`. Future versions live at `/api/v2/`. Version is in the URL, not a header — no `Accept`-header negotiation.

## Next

→ **[Authentication & SSO](Reference-API-Auth)** to get started
