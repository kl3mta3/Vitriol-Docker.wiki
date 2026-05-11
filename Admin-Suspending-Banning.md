# Suspending and banning

Two ways to lock a user out, with different intent and reversal cost.

## Suspending — temporary

A suspension expires automatically after a chosen duration. The user can't sign in until then; afterward, they're back to normal with no admin intervention required.

Use this for:
- Cooling-off periods after policy violations
- "Stop using this until we figure out what happened" while investigating
- Trial expiry on a paid tier (set 30 days, let them lapse)

### Suspending a user

`/admin/users` → click the user → in the edit dialog, find the **Status** section.

<!-- SCREENSHOT: User edit dialog showing the Status section with the Suspend dropdown (24h / 3 days / 7 days / 30 days / custom). -->

Pick a duration:
- **24 hours**
- **3 days**
- **7 days**
- **30 days**

Optional **reason** field (free text, recorded in the audit log + visible in the user's edit dialog later).

Click **Suspend**. The dialog confirms:

<!-- SCREENSHOT: Confirmation showing "User alice suspended until 2026-03-15 12:34 UTC". -->

In the Users table, the user's Status column now shows `suspended` with the expiry tooltip:

<!-- SCREENSHOT: Users table with one row showing the "suspended" status pill and a hover tooltip showing the expiry timestamp. -->

### What the user sees

When a suspended user tries to sign in:

```
403 Account suspended until 2026-03-15T12:34:56Z
```

The `/signin` page surfaces this as: "Account suspended until <date>. Try again later."

### Unsuspending early

Edit the user → Status section → **Unsuspend** button.

<!-- SCREENSHOT: User edit dialog with the Unsuspend button visible for a currently-suspended user. -->

Immediate. The user can sign in right away.

### Auto-expiry

The `_expire_suspension_if_due` middleware runs on every request. When a user's `suspended_until` timestamp passes, status flips back to `active` automatically — no manual action, no scheduled task. The user just signs in successfully on the first attempt after expiry.

## Banning — permanent

A ban has no auto-expiry. The user is locked out until an admin explicitly unbans (or super admin deletes the account).

Use this for:
- Confirmed bad actors
- Test accounts you want disabled but kept for audit
- Account compromise where you can't trust the password anymore

### Banning

Edit the user → Status section → **Ban** button.

<!-- SCREENSHOT: User edit dialog Status section with the Ban button (red) and optional reason field. -->

Optional reason. Click Ban. The user's status flips to `banned`.

### What the user sees

```
403 Account banned
```

No expiry timestamp shown — it's permanent until human intervention.

### Unbanning

Edit the user → **Unban** button (appears when status = banned).

Status flips back to `active`. The user can sign in again.

## Who can suspend/ban whom

| Actor | Target | Can suspend? | Can ban? |
|---|---|---|---|
| Admin | User / Viewer / Pending | ✓ | ✓ |
| Admin | Admin | ✓ (only super_admin per role policy) | ✗ |
| Admin | Super admin | ✗ | ✗ |
| Super admin | Admin | ✓ | ✓ |
| Super admin | User / Viewer / Pending | ✓ | ✓ |
| Super admin | Super admin (themselves) | ✗ | ✗ |

The super admin can't be suspended or banned by anyone — including via the admin UI, API, or recovery flow. There's only one super admin and they're the recovery path of last resort.

Admins can suspend other admins (above their tier hierarchically), but can NOT ban another admin — that requires super admin. This is to prevent two co-admins from getting into a "I ban you, you ban me" deadlock.

## Audit log entries

Suspend/ban/unban write to the audit log:

- `user_suspend` — actor, target, metadata `{"duration_hours": 24, "reason": "..."}`
- `user_unsuspend`
- `user_ban` — actor, target, metadata `{"reason": "..."}`
- `user_unban`

Visible via the API or by querying the DB.

## Reactivating after the user has moved on

Sometimes you suspend/ban and the user just gives up. If you decide to let them back in months later:

1. Unsuspend/unban via the edit dialog
2. Use **Reset credentials** in the edit dialog to set a temporary password
3. Email them out-of-band that they're reinstated + give them the temp password

If the suspension lasted long enough that they've forgotten their password and don't have email access anymore, the [recovery flow](Operator-Recovery.md) doesn't help here — that's super-admin-only. Just delete their account and let them sign up fresh.

## Common pitfalls

**Suspended user can still see the UI** — they can't, but they might have a cached page open. The next API call (which happens on most page actions) gets a 403, and they're effectively kicked out. No browser-side enforcement.

**Banned user comes back via SSO** — Vitriol's SSO callback explicitly rejects banned users with a 403. They can't bypass via "Continue with Google" or similar.

**Want to "shadow ban" — let them think they're signed in but block conversions** — not currently supported. Suspensions/bans are visible (the user gets a 403 + error message). For silent blocks, customize the role: make a custom role that has no `run_conversion` capability and assign them to it.

## Bulk operations

Like the rest of the Users tab, suspend/ban is one user at a time. For bulk operations, hit the API:

```bash
# Suspend a user for 7 days
curl -X POST https://app.vitriol.rocks/api/v1/users/<id>/suspend \
  -H "Authorization: Bearer <admin-api-key>" \
  -H "Content-Type: application/json" \
  -d '{"hours": 168, "reason": "Policy violation"}'

# Ban
curl -X POST https://app.vitriol.rocks/api/v1/users/<id>/ban \
  -H "Authorization: Bearer <admin-api-key>" \
  -H "Content-Type: application/json" \
  -d '{"reason": "Account compromised"}'
```

## Next

→ **[Auto-provisioning users to Authentik](Admin-Auto-Provision.md)** or **[Audit log](Admin-Audit-Log.md)**
