# Approving pending users

When **Default role on sign-up** is set to **Pending**, new sign-ups land in a moderation queue. They can't sign in or use Vitriol until an admin promotes them to a real role. This page walks through the moderation flow from notification to approval.

## When this matters

- **Default role = Pending**: every new sign-up goes through approval
- **Default role = User / Viewer / custom**: no approval step — users are usable immediately

For closed instances, Pending gives you human-in-the-loop control. For public/demo instances, Viewer or User is more appropriate.

## Notification chain

A new user signs up + verifies their email →
1. Vitriol's `unverified` → `active` transition fires for them
2. Vitriol sends an admin notification email to every admin + super admin with an email address
3. Vitriol fans out a notification webhook message to every enabled channel

The notification message:

```
:hourglass: New pending user **alice** (alice@example.com) awaits approval.
```

<!-- SCREENSHOT: A Discord channel receiving the pending-user notification with the username and email shown. -->

## Spotting them in the Users tab

`/admin/users` — pending users show up with:
- Role pill: amber **PENDING**
- A **Pending — Review** button (instead of the usual Manage button)

<!-- SCREENSHOT: /admin/users page with one pending row visible, showing the amber PENDING pill and the orange "Pending — Review" button. -->

## Reviewing a pending user

Click **Pending — Review**.

<!-- SCREENSHOT: The Pending review dialog showing the user's username, email, verified_at timestamp, sign-up time, and the Approve/Deny buttons. -->

The dialog shows:

- Username
- Email + when it was verified
- Sign-up time
- The requested role (defaults to `user` for pending sign-ups)

You can:
- **Change the role**: pick from the dropdown. Defaults to `user`, but you can elevate to `viewer` or a custom role. Super admin can also approve directly to `admin`.
- **Approve** with the chosen role
- **Deny** (rejects the sign-up — the user gets an email)
- **Cancel** (closes the dialog, leaves them pending)

## Approving

Click **Approve**. The transition:

1. Sets `user.role` to the chosen role
2. Marks the `ApprovalRequest` row as `approved`, recording who approved and when
3. If any OIDC provider has **Auto-provision on approve** enabled, fires the provisioning POST (see [Auto-provisioning](Admin-Auto-Provision.md))
4. Records the action in the audit log
5. The user can now sign in

<!-- SCREENSHOT: A success notification confirming the user has been approved with their new role. -->

The user is **NOT automatically notified** — they have to try signing in (or check back later) to see they're approved. If you want to email them: open their row again, edit, save without changes; this doesn't currently trigger a notification but you can manually email them out-of-band.

## Denying

Click **Deny**. The transition:

1. Marks the `ApprovalRequest` as `denied`
2. The user's account is *deleted* — Vitriol doesn't leave denied accounts in the DB
3. Username + email become available for future sign-ups

A denied user can sign up again (Vitriol doesn't blocklist them). If you want to permanently prevent a specific email from signing up, you'd need to add to a manual deny-list — not currently a built-in feature.

## Auto-cleanup of stale pending users

If a user signs up but never verifies their email, their `unverified` row is purged after 24 hours by the cleanup task. They never enter the pending queue at all.

If they verify but never get approved, they stay pending forever. Use the Users tab + Deny periodically to clean up the queue. Or write a script that approves to Viewer for "yes you're fine but not useful yet" accounts.

## Viewer access requests

Users in the **Viewer** role can use the Profile page's **Request access** button.

<!-- SCREENSHOT: The Profile page Request access section as seen by a Viewer user — showing the explanation and the button. -->

When clicked:
- Vitriol records the request in the `ApprovalRequest` table (status `pending`, but separate from a sign-up-pending entry)
- Admins get the same notification chain (email + webhooks)
- The user keeps their Viewer role until approved

In the Users tab, a Viewer with an outstanding request shows the same **Pending — Review** action button. Approval works the same way as for a fresh sign-up.

## Common pitfalls

**"No notification arrived"** — check that:
- SMTP is configured + tested (the section header pill shows green `configured`)
- At least one notification webhook is enabled (look at the Notification webhooks section pill)
- The user actually verified their email (otherwise the chain doesn't trigger)

**"User is pending but no approval queue button"** — they signed up before the pending-flow was enabled (signup_default_role was something else at the time). Edit their row and change role manually.

**"Approving doesn't seem to do anything"** — refresh the page. The approval is asynchronous on the UI side; the user becomes active immediately but the Users table doesn't always re-fetch.

## Auditing approvals

Every approve/deny action writes an `audit_log` row with the actor, target user, action (`user_approve` or `user_deny`), timestamp, and metadata (`{"role": "user"}` for approves).

`/admin/users` doesn't currently surface the audit log in the UI — query the DB or the API directly if you need to see who approved whom:

```bash
curl https://app.vitriol.rocks/api/v1/audit?action=user_approve \
  -H "Authorization: Bearer <admin-api-key>"
```

(API endpoint for audit log isn't shipped yet — query the SQLite DB directly via `sqlite3 /data/vitriol.db` if you need this today.)

## Next

→ **[Suspending and banning](Admin-Suspending-Banning.md)** or **[Auto-provisioning users to Authentik](Admin-Auto-Provision.md)**
