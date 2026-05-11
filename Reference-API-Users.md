# API reference: Users & Custom roles

Admin endpoints for managing the user table + custom role CRUD.

All endpoints require admin or super-admin auth (or a custom role granted the corresponding capability). The exact tier required varies per endpoint and is noted inline.

## Profile / self endpoints

User-facing — anyone can call these for their own account.

```http
GET    /api/v1/me                    # your profile
PATCH  /api/v1/me                    # update email, theme
POST   /api/v1/me/password           # change own password
GET    /api/v1/me/api-keys           # list your API keys
POST   /api/v1/me/api-keys           # create a key (returned once)
DELETE /api/v1/me/api-keys/{id}      # revoke
POST   /api/v1/me/request-access     # Viewer → request upgrade
```

### GET /me

Returns the current user including custom-role overlay info:

```json
{
  "id": 7, "username": "alice", "email": "[email protected]",
  "email_verified_at": "...",
  "role": "user", "status": "active",
  "stone_enabled": false, "self_compile_enabled": false,
  "daily_conversion_limit": null, "rate_limit_per_minute": null,
  "max_file_size_bytes": null,
  "theme": "default",
  "custom_role_id": 3, "custom_role_name": "Beta Tester",
  "has_password": true,
  "created_at": "...", "last_login_at": "..."
}
```

`has_password` lets the profile UI render "Change password" vs "Set password" for SSO-only users.

### PATCH /me

```json
{ "email": "[email protected]", "theme": "obsidian" }
```

Email changes trigger a verification email to the *new* address; the change applies after the user clicks the link.

### Change password

```http
POST /api/v1/me/password
Content-Type: application/json

{
  "current_password": "<existing>",   // omit for SSO-only users
  "new_password": "<at least 8 chars>"
}
```

SSO-only users (no `password_hash`) don't need `current_password` — Vitriol treats the first password-set as initialization.

### Create API key

```http
POST /api/v1/me/api-keys
Content-Type: application/json

{ "name": "cli-laptop" }
```

Response:

```json
{
  "id": 4,
  "name": "cli-laptop",
  "prefix": "a1b2c3d4",
  "key": "vit_a1b2c3d4_long-random-secret",
  "created_at": "..."
}
```

The full `key` is shown **once** here — Vitriol stores only the SHA-256 hash. Lose it and you'll need to create a new key.

### Viewer access requests

```http
POST /api/v1/me/request-access
```

Only callable by Viewer role. Creates an `ApprovalRequest` row and notifies admins via email + every enabled notification webhook.

## User management (admin)

```http
GET    /api/v1/users
POST   /api/v1/users
GET    /api/v1/users/{id}
PATCH  /api/v1/users/{id}
DELETE /api/v1/users/{id}
```

### List

```bash
curl https://app.vitriol.rocks/api/v1/users \
  -H "Authorization: Bearer vit_..."
```

Optional `?include_unverified=1` to surface pending-verification rows (hidden by default since they auto-purge after 24h).

Returns `UserOut[]`:

```json
[
  {
    "id": 7, "username": "alice", "email": "...", "role": "user",
    "status": "active", "suspended_until": null,
    "stone_enabled": false, "self_compile_enabled": false,
    "daily_conversion_limit": null, "rate_limit_per_minute": null,
    "max_file_size_bytes": null,
    "custom_role_id": null, "custom_role_name": null,
    "theme": "default",
    "created_at": "...", "last_login_at": "..."
  }
]
```

### Create

```http
POST /api/v1/users
Content-Type: application/json

{
  "username": "bob",
  "email": "[email protected]",
  "password": "<temp-password>",
  "role": "user"
}
```

`role` can be `user`, `viewer`, or `pending`. Admins can't create other admins — that requires `create_admin` capability (super admin only by default).

### Update

```http
PATCH /api/v1/users/{id}
Content-Type: application/json

{
  "email": "...",
  "role": "user",
  "custom_role_id": 3,
  "stone_enabled": true,
  "self_compile_enabled": false,
  "daily_conversion_limit": 200,
  "rate_limit_per_minute": 60,
  "max_file_size_bytes": 524288000   // 500 MB — requires set_user_file_size_cap
}
```

All fields optional. The PATCH only writes the keys you include.

`max_file_size_bytes` requires the `set_user_file_size_cap` capability — without it, including the field returns `403`. `0` clears the per-user override (falls back to custom-role → server default).

### Delete

```http
DELETE /api/v1/users/{id}
```

Hard delete — cascades to API keys, OAuth identities, jobs, output files.

Restrictions:
- Super admin can't be deleted by anyone
- Admins can only be deleted by super admin
- You can't delete your own account from here (use Profile if/when self-delete ships)

## Moderation

```http
POST /api/v1/users/{id}/suspend
POST /api/v1/users/{id}/unsuspend
POST /api/v1/users/{id}/ban
POST /api/v1/users/{id}/unban
```

### Suspend

```http
POST /api/v1/users/{id}/suspend
Content-Type: application/json

{ "duration": "7d", "reason": "policy violation" }
```

`duration` is `24h`, `3d`, `7d`, or `30d`. `reason` is optional but recorded in the audit log.

Suspended users get `403 Account suspended until <timestamp>Z` on sign-in attempts until the timestamp passes, at which point Vitriol auto-clears the suspension on the next request.

### Ban / unban

```http
POST /api/v1/users/{id}/ban
Content-Type: application/json

{ "reason": "..." }
```

Permanent until manually unbanned. Bans are never auto-expiring.

Tier rules:
- Admin can suspend or ban User / Viewer / Pending
- Admin can suspend other admins (only via super admin in some paths — see [Admin → Suspending/banning](Admin-Suspending-Banning))
- Super admin only can ban admins
- No one can ban the super admin

## Approval queue

```http
POST /api/v1/users/{id}/approve
POST /api/v1/users/{id}/deny
```

### Approve

```http
POST /api/v1/users/{id}/approve
Content-Type: application/json

{ "role": "user" }
```

Promotes a pending user to the chosen role. `role` is `viewer`, `user`, or (super admin only) `admin`.

If any OIDC provider has `provision_on_approve = true`, the approve action also POSTs to that IdP's user-creation API to provision the matching account upstream. Per-provider failures don't block the approval — see [Admin → Auto-provisioning](Admin-Auto-Provision).

### Deny

```http
POST /api/v1/users/{id}/deny
```

Marks the `ApprovalRequest` as denied and **deletes** the user row. The denied user can sign up again later — Vitriol doesn't blocklist denied addresses.

## Per-user grants

Toggle Stone / self-compile on individual user rows:

```http
POST /api/v1/users/{id}/grant-stone
POST /api/v1/users/{id}/revoke-stone
POST /api/v1/users/{id}/grant-self-compile
POST /api/v1/users/{id}/revoke-self-compile
```

No request body. Returns the updated `UserOut`.

These flags OR with the role's defaults — granting Stone on a user-role account makes that one user able to use Stone without giving the entire user role the capability.

Requires `grant_stone` / `grant_self_compile` capability respectively. Both default-granted to admin + super admin.

## Admin password reset

```http
POST /api/v1/users/{id}/reset-credentials
Content-Type: application/json

{ "new_password": "<temp-password>" }
```

Sets a new password on the target account. Useful when:
- User forgot their password and you can't wait for SMTP-based recovery
- Account compromise — set a fresh password and tell them to change it

Requires `reset_other_creds` capability (admins can reset users/viewers/pending; only super admin can reset other admins via `reset_any_creds`).

## Custom roles

Operator-defined role overlays. CRUD via `/api/v1/roles/...`.

```http
GET    /api/v1/roles
POST   /api/v1/roles
PATCH  /api/v1/roles/{id}
DELETE /api/v1/roles/{id}
```

### Create

```http
POST /api/v1/roles
Content-Type: application/json

{
  "name": "Beta Tester",
  "description": "User-tier with Stone access",
  "base_role": "user",
  "stone_enabled": true,
  "self_compile_enabled": false,
  "daily_conversion_limit": 200,
  "max_file_size_bytes": 524288000,
  "can_set_user_file_size_cap": false,
  "can_view_others_files": false
  // ... any other can_* flags ...
}
```

`base_role` is the ceiling: capabilities the base role can't grant are silently ignored. Trying to enable an admin-tier flag (`can_create_user`, `can_ban_user`, etc.) on a `user`-base role returns `400` with the list of offending flags.

`max_file_size_bytes` is the role-level cap. `0` or `null` = inherit from server default. Per-user overrides on individual user rows further override this.

`can_set_user_file_size_cap` lets members of this role change other users' `max_file_size_bytes` — admin-tier capability.

### Update

```http
PATCH /api/v1/roles/{id}
```

Same body shape, all fields optional. Sending `max_file_size_bytes: 0` clears the role-level cap.

Changes take effect immediately for every user assigned to this role.

### Delete

```http
DELETE /api/v1/roles/{id}
```

Users assigned to this role have their `custom_role_id` set to `NULL` — they keep their base role with no overlay.

### Assigning a role to a user

Not a roles-endpoint — done via the user PATCH:

```http
PATCH /api/v1/users/{id}
{ "custom_role_id": 3 }
```

Set `0` or `null` to clear the assignment.

## Audit log

Not currently exposed as a REST endpoint. Query the SQLite DB directly:

```bash
docker exec -it <container> sqlite3 /data/vitriol.db \
  "SELECT * FROM audit_log ORDER BY created_at DESC LIMIT 20;"
```

See [Admin → Audit log](Admin-Audit-Log) for SQL recipes.

## Next

→ **[Server settings](Reference-API-Server)**
