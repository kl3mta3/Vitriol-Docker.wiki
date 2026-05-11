# Profile settings

Your account preferences: email, password, theme, API keys, and access requests for viewers.

## Opening it

Top nav → **Profile**.

<!-- SCREENSHOT: The profile page (/profile) showing the sections: Identity, Theme, Password, API keys, Request access (if viewer). -->

## Identity

| Field | What it does |
|---|---|
| **Username** | Read-only (only admins can rename) |
| **Email** | Editable — changes go through email verification before applying |

### Changing your email

Type the new address, click Save. Vitriol sends a verification link to the **new** address (not your current one). Click the link → the new address replaces the old.

If you don't click within 24 hours, the change times out and your old email stays in place.

<!-- SCREENSHOT: Profile Identity section after changing email, showing a notification "Verification email sent to new@address. Check your inbox." -->

If your current email is unreachable (e.g. you forgot your password to that mailbox), an admin can update it for you via the Users tab.

## Theme

Vitriol ships with several visual themes — the default purple/blue alchemical theme plus operator-defined variants.

<!-- SCREENSHOT: Profile page Theme section showing a row of theme preview cards (Default, Vitriol Dark, Solarized, etc.) with the current selection highlighted. -->

Click a theme card to apply immediately. No save click needed — your selection is persisted as you click.

The theme is per-user, not per-instance — your choice doesn't affect other users.

## Password

Two flavors based on whether you have a password set:

### "Change password" (you have a password)

<!-- SCREENSHOT: Profile Password section for a user with a password, showing the Current password + New password fields and the "Change password" button. -->

Type your current password (for re-auth), type a new one. Both required. Submit.

### "Set password" (SSO-only account)

<!-- SCREENSHOT: Profile Password section for a SSO-only user, showing only the New password field and the "Set password" button with an explanatory hint above. -->

If you signed up via SSO and never set a password, the form shows only the new password field with a hint:

> You signed in via SSO and don't have a password yet. Set one here if you want to also sign in with a username and password.

After setting, you can sign in either via SSO or via username + password. Either path leads to the same account.

## API keys

For scripted / programmatic access to Vitriol. See **[API keys & the CLI](User-API-Keys-CLI.md)** for the full guide.

<!-- SCREENSHOT: Profile API keys section showing a table of existing keys with name + last used time, plus a "Create new key" button. -->

Quick recap:
- Click **Create new key**, name it
- Vitriol shows the key value **once** — copy immediately
- Use it as `Authorization: Bearer vit_...` in API calls
- Revoke any key from the same panel

## Request access (Viewer-only)

If your role is **Viewer**, you can request an upgrade to a more capable role.

<!-- SCREENSHOT: Profile page as a Viewer, showing the "Request access" section with the explanation and the "Request access" button. -->

Click **Request access** → Vitriol notifies admins (email + every enabled notification webhook) → admin reviews from the Users tab → either approves you to the next tier (User, by default) or denies.

The button is hidden for non-Viewer users.

## Connected SSO identities

If you've signed in via SSO at least once, your linked identities appear at the bottom:

<!-- SCREENSHOT: Profile page showing a "Connected sign-in methods" section listing Google, GitHub, or Authentik with the linked email for each. -->

Currently view-only — you can't unlink from the UI. To unlink an SSO identity, contact an admin (they can edit your user row and remove the OAuth identity link).

## Account deletion

There's no "Delete my account" button in the user-facing Profile. Self-service deletion isn't currently supported.

To delete your account: ask an admin to delete you from the Users tab. They can also export your data first (downloads from the Files tab) if you need it.

## Saving changes

The Identity + Email + Theme sections save independently:
- Identity (email): click Save in that section
- Theme: clicks apply instantly
- Password: click the submit button
- API keys: each create/delete action is immediate

Nothing waits on a global Save — every section is independent.

## Troubleshooting

**Verification email never arrives after changing email** — your SMTP isn't configured server-side, or the new address is in a spam folder. Ask the admin to check.

**Theme card has no preview, just a name** — your browser blocked the theme's preview CSS. Refresh the page; the cards should reload.

**"Current password incorrect"** — you mistyped your current password. Note that passwords are case-sensitive.

**Can't request access — the button isn't visible** — you're not a Viewer (anyone else doesn't need to request upgrade), or the role policy has been customized to disable the request flow.

## Next

→ **[API keys & the CLI](User-API-Keys-CLI.md)**
