# Managing users

The `/admin/users` tab is mission control for accounts: see who exists, what they're doing, change roles, grant capabilities, suspend, ban, delete.

## Permissions

Visible to anyone with the `view_users_tab` capability (default: super_admin + admin). Hidden from regular users.

Specific actions inside the tab have their own permission gates — see the [Permissions matrix](Reference-Permissions-Matrix.md) for the full grid.

## The users table

<!-- SCREENSHOT: /admin/users page showing the search box, total count, and the users table with columns: username, email, role, status, stone, sc, actions. -->

Columns:

- **Username** — sortable, click the header to sort A→Z / Z→A
- **Email** — sortable
- **Role** — colored pill (red super_admin, blue admin, green user, amber pending, gray viewer, purple if custom)
- **Status** — `active` / `suspended` / `banned` / `unverified`
- **Stone** — ✓ if Stone capability granted (either via role or per-user grant)
- **SC** — ✓ if self-compile capability granted
- **Manage** — button opens the edit dialog

The search box filters by username or email. The total count next to the search reflects matches.

## Hidden users

Pending users in the `unverified` status (signed up but haven't clicked the verification email yet) are **hidden by default**. They auto-purge after 24 hours. To see them anyway: append `?include_unverified=1` to the URL — useful when debugging why a user can't sign in.

## Edit dialog

Click **Manage** on any row.

<!-- SCREENSHOT: User edit dialog showing the username (read-only), email, role dropdown, custom role dropdown, status section, per-user grants section. -->

### What you can change

| Field | Editable by |
|---|---|
| **Username** | Super admin only — others can't see this field |
| **Email** | Any admin (for their tier — admins can't edit super admin) |
| **Role** | Admin can demote/promote within user/viewer/pending. Super admin can also grant admin. |
| **Custom role** | Any admin who has `view_users_tab` |
| **Status** | Admin can suspend/ban users; only super admin can suspend admins |
| **Stone enabled** | Admin (super admin always has Stone) |
| **Self-compile enabled** | Admin (per the Self-compile defaults page) |
| **Daily conversion limit** | Per-user override of the role default. Empty = use role default. |
| **Rate limit per minute** | Per-user override of the role default. Empty = use role default. |

### Saving

Click **Save** at the bottom of the dialog. Changes take effect immediately — no Apply step, no reload required.

<!-- SCREENSHOT: User edit dialog showing a success notification after Save. -->

## Bulk actions (none currently)

There's no multi-select / bulk action in the Users tab. Each row is edited individually. If you need bulk operations, drop into the API:

```bash
# List users
curl https://app.vitriol.rocks/api/v1/users \
  -H "Authorization: Bearer <admin-api-key>"

# Update one user
curl -X PATCH https://app.vitriol.rocks/api/v1/users/<id> \
  -H "Authorization: Bearer <admin-api-key>" \
  -H "Content-Type: application/json" \
  -d '{"role": "viewer"}'
```

## Creating a user manually

**Create User** button at the top of the tab.

<!-- SCREENSHOT: The Create User dialog showing username, email, password, role fields. -->

Useful when you don't want self-sign-up or need to provision someone before they exist in your IdP. The user gets an immediate account; you give them the password out-of-band.

The Create User dialog respects the same role-tier rules as the edit dialog — an admin can create users and viewers but not admins.

## Deleting a user

**Delete** button in the edit dialog (red, bottom-left).

<!-- SCREENSHOT: User edit dialog with the Delete button highlighted. Make sure the confirmation dialog is captured too if possible. -->

Hard delete — the user row, their API keys, their OAuth identities, their job history all go. The conversion *output files* on disk also go (cascade via the `jobs` relationship).

A confirmation dialog asks "Delete user X? This cannot be undone."

Restrictions:
- **Super admin** can't be deleted by anyone, including themselves
- **Admin** can only be deleted by super admin
- **You** can't delete your own account from the Users tab (would leave you signed in as a ghost)

## Suspending vs banning

Different durations + recovery paths. Covered in detail in **[Suspending and banning](Admin-Suspending-Banning.md)**.

## Resetting another user's credentials

Useful when a user forgets their password and you don't want to wait for them to use the email-based reset flow (or your SMTP is broken).

In the edit dialog, **Reset credentials** button (only visible to admins/super-admin with `reset_other_creds` capability).

<!-- SCREENSHOT: User edit dialog showing the Reset credentials button. -->

Type a new temporary password. The user can sign in with it once and immediately change it from their profile.

Super admin can reset any user including admins; admins can only reset users below their tier (i.e., regular users, not other admins, unless the actor is super admin).

## Approving pending users

If signup_default_role is `pending`, new sign-ups appear in the table with role `pending` and a special **Pending — Review** button on their row.

See **[Approving pending users](Admin-Approving-Pending.md)** for the full flow.

## Filtering & sorting

- Search box: substring match on username OR email, case-insensitive
- Column header click: toggles sort A→Z / Z→A / unsorted on that column

The Users tab is intentionally minimal. For complex reporting (e.g. "users active in the last 7 days", "users with > 100 conversions this month"), hit the API or query the DB directly.

## Next

→ **[Creating & assigning custom roles](Admin-Custom-Roles.md)**
