# API endpoints quick-reference

Concise list of every HTTP API surface. For interactive exploration, your install also serves Swagger at `/docs`.

All endpoints are under `/api/v1/`. Authentication: `Authorization: Bearer <api-key>` for API access, or session cookies for browser-driven flows.

## Authentication

| Method | Path | Purpose | Auth |
|---|---|---|---|
| POST | `/auth/signup` | Create new user account | None |
| POST | `/auth/signin` | Username/password sign-in | None |
| POST | `/auth/refresh` | Renew access token via refresh cookie | Cookie |
| POST | `/auth/logout` | Clear session cookies | Cookie |
| GET | `/auth/verify?token=...` | Consume verification token (signup or change-email) | None |
| POST | `/auth/password-reset` | Request password reset email | None |
| POST | `/auth/password-reset/confirm` | Consume reset token, set new password | None |
| GET | `/auth/policy` | Public: allow_signup status + enabled SSO providers | None |
| GET | `/auth/sso/<provider>/start` | Start OAuth/OIDC flow | None |
| GET | `/auth/sso/<provider>/callback` | OAuth/OIDC callback (browser-redirected here) | None |

Add `?test=1` to `/sso/<provider>/start` for test mode (no account created, renders test-result page).

Add `?debug=1` for diagnostic output (shows the exact redirect URI Vitriol will send).

## Profile (self-service)

| Method | Path | Purpose |
|---|---|---|
| GET | `/me` | Get your user profile |
| PATCH | `/me` | Update email or theme |
| POST | `/me/password` | Change your password |
| GET | `/me/api-keys` | List your API keys |
| POST | `/me/api-keys` | Create a new API key (shown once) |
| DELETE | `/me/api-keys/<id>` | Revoke a key |
| POST | `/me/request-access` | (Viewer) request role upgrade |

## Conversions

| Method | Path | Purpose |
|---|---|---|
| GET | `/formats` | List supported formats (filtered by role) |
| POST | `/convert` | Submit a conversion (multipart: file + dst_ext + flags) |
| GET | `/jobs/<id>` | Job status + metadata |
| DELETE | `/jobs/<id>` | Cancel an in-flight job |
| GET | `/jobs/<id>/result` | Stream the output file |
| POST | `/jobs/download-zip` | Bulk download as ZIP |
| WS | `/ws/jobs/<id>?token=...` | Live progress events |

Convert payload:

```bash
curl -X POST /api/v1/convert \
  -H "Authorization: Bearer ..." \
  -F "[email protected]" \
  -F "dst_ext=.png" \
  -F "stone=false" \
  -F "self_compile_target=" \      # 'py' or 'exe' or empty
  -F "password=" \                  # Stone per-file password
  -F "verify_round_trip=false" \
  -F "preserve_animations=true"
```

## Files

| Method | Path | Purpose |
|---|---|---|
| GET | `/files` | List your conversion outputs still on disk |
| DELETE | `/files/<job_id>` | Delete an output file (job row stays for audit) |

Admins with `view_others_files`: GET returns everyone's files; an `is_own: false` flag distinguishes other users' rows.

## Users (admin)

| Method | Path | Purpose |
|---|---|---|
| GET | `/users` | List users (with `?include_unverified=1` to show pending-verification rows) |
| POST | `/users` | Create a user manually |
| GET | `/users/<id>` | Get a specific user |
| PATCH | `/users/<id>` | Update role, email, grants, limits, etc. |
| DELETE | `/users/<id>` | Hard-delete a user (cascade to jobs, keys, etc.) |
| POST | `/users/<id>/suspend` | Suspend with `{"hours": N, "reason": "..."}` |
| POST | `/users/<id>/unsuspend` | Immediate unsuspend |
| POST | `/users/<id>/ban` | Permanent ban |
| POST | `/users/<id>/unban` | Lift ban |
| POST | `/users/<id>/approve` | Approve pending user → role |
| POST | `/users/<id>/deny` | Deny pending user (deletes account) |
| POST | `/users/<id>/reset-credentials` | Set new email/username/temp password |
| POST | `/users/<id>/grant-stone` | Toggle stone_enabled grant |
| POST | `/users/<id>/revoke-stone` | Remove the grant |
| POST | `/users/<id>/grant-self-compile` | Toggle self_compile_enabled grant |
| POST | `/users/<id>/revoke-self-compile` | Remove the grant |

## Roles (admin)

| Method | Path | Purpose |
|---|---|---|
| GET | `/roles` | List custom roles |
| POST | `/roles` | Create custom role |
| PATCH | `/roles/<id>` | Update name, base_role, capabilities |
| DELETE | `/roles/<id>` | Delete custom role (cascade: users on this role lose the overlay) |

## Server settings (super admin)

| Method | Path | Purpose |
|---|---|---|
| GET | `/server/settings` | Read current settings |
| PATCH | `/server/settings` | Update settings |
| POST | `/server/restart` | Restart the container |
| POST | `/server/test-email` | Send test SMTP email |
| POST | `/server/test-discord` | (Legacy) test Discord webhook directly |
| GET | `/server/secret-key` | Reveal current key |
| POST | `/server/secret-key/rotate` | Generate new key, re-encrypt secrets, restart |
| POST | `/server/refresh-certs` | Trigger cert-pull (webhook or script mode) |
| POST | `/server/export` | Settings export (returns JSON envelope) |
| POST | `/server/import` | Settings import |

## OIDC providers (super admin)

| Method | Path | Purpose |
|---|---|---|
| GET | `/server/oidc-providers` | List configured OIDC providers |
| POST | `/server/oidc-providers` | Create new OIDC provider |
| PATCH | `/server/oidc-providers/<id>` | Update |
| DELETE | `/server/oidc-providers/<id>` | Remove |

## Notification channels (super admin)

| Method | Path | Purpose |
|---|---|---|
| GET | `/server/notification-channels` | List channels |
| POST | `/server/notification-channels` | Create channel |
| PATCH | `/server/notification-channels/<id>` | Update channel |
| DELETE | `/server/notification-channels/<id>` | Delete channel |
| POST | `/server/notification-channels/<id>/test` | Fire a one-off test message |

## Health & meta

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/health` | Liveness check (for Docker healthcheck) | None |
| GET | `/docs` | Swagger UI for interactive API exploration | Auth required for protected endpoints |
| GET | `/openapi.json` | OpenAPI spec | None |

## WebSocket: live job progress

```bash
wscat -c "wss://app.vitriol.rocks/ws/jobs/42?token=vit_..."
```

Events:

```json
{"type": "snapshot", "status": "running", "progress": 0.42}
{"type": "progress", "progress": 0.85}
{"type": "warning", "message": "PDF page 3 missing fonts; substituted Helvetica"}
{"type": "done", "bytes_out": 234567}
```

Terminal events (`done` / `failed` / `cancelled`) close the connection.

## Response patterns

**Success**: `2xx` with a JSON body. Conversion submit returns `{job_id}`; most others return the updated resource.

**Validation errors** (`422`): FastAPI's standard format — `{detail: [{loc, msg, type}, ...]}`. The web UI flattens this for display.

**Auth errors** (`401`): missing or invalid bearer token / cookie. Refresh or re-sign-in.

**Permission errors** (`403`): authenticated but lacks the required capability. The detail message names what's needed.

**Not found** (`404`): resource doesn't exist or you don't have permission to see it (some endpoints return 404 instead of 403 to avoid leaking existence).

**Rate limited** (`429`): hit a per-minute or daily cap.

**Server errors** (`5xx`): unexpected. Check `docker logs <container>` for the traceback.

## Versioning

The current API is `v1`. Path prefix `/api/v1/`. Future versions will live at `/api/v2/`. The version is part of the URL, not a header — `Accept` headers don't switch behavior.

## Rate limits

Global limit: configurable via Server settings → Limits → Global rate limit / min.

Per-user limit: per-role default, can be overridden per-user. Header `X-RateLimit-Remaining` shows how many requests are left this minute.

Daily conversion limits are a separate counter — `429` with `Daily limit reached (X/Y)` when hit.

## Next

→ **[Glossary](Reference-Glossary.md)**
