# Audit log

Every administrative action in Vitriol writes a row to the `audit_log` table — who did what, to whom, when, with what metadata. Useful for compliance, debugging "wait who approved this?", and detecting unauthorized changes.

## What gets logged

| Action | Triggered by | Metadata |
|---|---|---|
| `signin` | User signing in | — |
| `signup` | Self-service sign-up (allow_signup) | `{"role": "viewer"}` |
| `signup_unverified` | Sign-up before email verification | `{"role": "pending"}` |
| `verify_email` | User clicks verification link | — |
| `password_reset_confirm` | Password reset link consumed | — |
| `self_update` | User edits their own profile | — |
| `self_password_change` | User changes own password | — |
| `user_approve` | Admin approves pending user | `{"role": "user"}` |
| `user_deny` | Admin denies pending user | — |
| `user_suspend` | Admin suspends a user | `{"duration_hours": 24, "reason": "..."}` |
| `user_unsuspend` | Admin manually unsuspends | — |
| `user_ban` | Admin bans a user | `{"reason": "..."}` |
| `user_unban` | Admin unbans | — |
| `user_create` | Admin creates user manually | `{"role": "user"}` |
| `user_delete` | Admin deletes a user | — |
| `user_update` | Admin edits another user | — |
| `creds_reset` | Admin resets another user's password | — |
| `server_settings_update` | Server settings PATCH | — |
| `secret_key_rotate` | Server secret key regenerated | — |
| `oidc_provider_create` | New OIDC provider added | `{"slug": "authentik"}` |
| `oidc_provider_update` | OIDC provider edited | `{"id": 1, "slug": "..."}` |
| `oidc_provider_delete` | OIDC provider deleted | `{"id": 1}` |
| `notification_channel_create` | New notification channel | `{"kind": "discord", "name": "..."}` |
| `notification_channel_update` | Channel edited | — |
| `notification_channel_delete` | Channel deleted | — |
| `notification_channel_test` | Test fired | `{"ok": true}` or `{"error": "..."}` |
| `smtp_test` | SMTP test sent | `{"to": "..."}` |
| `provision_ok` / `provision_failed` | Auto-provision attempt | `{"provider": "authentik"}` or +error |
| `server_restart` | Restart triggered | — |
| `request_access` | Viewer requests upgrade | — |

This is not exhaustive — new actions are added as features ship.

## Where the log lives

In the `audit_log` table of `vitriol.db`. There's no admin UI for it yet (planned).

Until the UI ships, you can:

### Query via SQL

```bash
docker exec -it <container> sqlite3 /data/vitriol.db
```

```sql
-- Last 50 actions
SELECT created_at, action, actor_user_id, target_user_id, metadata_json
FROM audit_log
ORDER BY created_at DESC
LIMIT 50;

-- All actions by a specific actor (e.g. admin user_id=2)
SELECT created_at, action, target_user_id, metadata_json
FROM audit_log
WHERE actor_user_id = 2
ORDER BY created_at DESC;

-- All actions against a specific target
SELECT created_at, action, actor_user_id, metadata_json
FROM audit_log
WHERE target_user_id = 17
ORDER BY created_at DESC;

-- Approvals in the last week
SELECT created_at, actor_user_id, target_user_id, metadata_json
FROM audit_log
WHERE action = 'user_approve'
  AND created_at > datetime('now', '-7 days')
ORDER BY created_at DESC;
```

### Cross-reference with usernames

```sql
SELECT
  al.created_at,
  al.action,
  u_actor.username AS actor,
  u_target.username AS target,
  al.metadata_json
FROM audit_log al
LEFT JOIN users u_actor ON u_actor.id = al.actor_user_id
LEFT JOIN users u_target ON u_target.id = al.target_user_id
ORDER BY al.created_at DESC
LIMIT 100;
```

## Retention

The audit log **never auto-deletes**. Every action since the install was created is still there. For long-running instances this can grow large — at typical admin activity (~10 actions/day) you'd hit 10k rows after 3 years, which SQLite handles fine but won't be fast to scan without indices.

If you need to trim:

```sql
-- Delete everything older than 1 year
DELETE FROM audit_log WHERE created_at < datetime('now', '-1 year');

-- Vacuum to reclaim the disk space
VACUUM;
```

## Why no UI yet

The audit log is currently a developer-facing diagnostic surface. The shape — flat table, JSON metadata column, actor + target user IDs — is optimized for queries, not for human browsing.

When the UI ships, it'll likely:
- Default to the last 50 actions across all users
- Filter by actor / target / action / time range
- Export to CSV for compliance reporting
- Highlight high-risk actions (deletes, role changes, secret-key rotations) in red

Until then, drop into SQL or build your own dashboard against the `audit_log` table.

## What's not logged

- **User-facing actions** that don't change state (viewing pages, downloading files)
- **Conversions** (those go in the `jobs` table, not audit_log)
- **Sign-out** (not currently logged; could be added)
- **API key creation/deletion by the owner** (logged via `self_update`, but without specific metadata)

Conversions specifically are in `jobs` — query that table for "what did user X convert and when":

```sql
SELECT created_at, src_filename, src_ext, dst_ext, status, bytes_in, bytes_out
FROM jobs
WHERE user_id = 17
ORDER BY created_at DESC;
```

## External SIEM integration

If you want to ship audit events to an external SIEM (Splunk, Elastic, Datadog, etc.):

- Tail `/data/vitriol.db`'s `audit_log` table with a separate process
- Or set up a [Script notification channel](Notify-Script.md) that emits to syslog and trigger it after every audit event (not currently automatic — would need a code change to make every audit.log() call also fire a notification)

Easiest current path: nightly cron job that exports `audit_log` rows newer than the last run via `sqlite3` and ships them to your SIEM.

## Next

→ Back to **[Managing users](Admin-Managing-Users.md)** or onward to **[End-user conversions](User-First-Conversion.md)**
