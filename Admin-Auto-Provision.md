# Auto-provisioning users to Authentik

When an admin approves a pending user in Vitriol, Vitriol can automatically create a matching user in your Authentik directory — no manual step, no double-entry. This page covers the full lifecycle: setup, daily operation, and recovery.

## Why this exists

Without auto-provisioning, a user signing up via Vitriol's "Sign up with Authentik" button (or via password sign-up while Authentik is your SSO) has no Authentik account yet. They get an "Invalid login" error on the next sign-in attempt because Authentik doesn't know them.

The manual fix is: admin opens Authentik → Directory → Users → Create user → set everything up. Tedious for every new user.

Auto-provisioning automates this — when you click **Approve** in Vitriol, Vitriol POSTs the user data to Authentik's admin API and the user lands ready-to-use.

## Currently supported IdPs

- **Authentik** ✓
- Keycloak, Auth0, Okta, Microsoft Entra: not yet shipped. The schema is generic (a `provision_kind` selector); adding a new kind is one handler function. Ask if you need a specific provider.

## Setup

### 1. Create a service account in Authentik

You need a long-lived token to authorize Vitriol's API calls. Don't use your personal user's token — use a dedicated service account.

1. Authentik admin → **Directory → Users → Create**

   <!-- SCREENSHOT: Authentik Create user form with Username, Name, Email, and "Service Account" checkbox highlighted. -->

   - Username: `vitriol-provisioning`
   - Name: `Vitriol Provisioning`
   - Email: leave blank (service accounts don't need email)
   - Check **Service Account**

2. Save.

### 2. Grant admin permissions

The service account needs to be able to create users in Authentik.

1. Authentik admin → **Directory → Groups → authentik Admins**
2. **Add user → pick `vitriol-provisioning`**

<!-- SCREENSHOT: Authentik Groups page showing the "authentik Admins" group with the service account being added. -->

### 3. Generate the API token

1. Authentik admin → **Directory → Tokens → New token**

   <!-- SCREENSHOT: Authentik Create token dialog showing Identifier, User picker, Intent dropdown, and Expiring toggle. -->

2. Configure:
   - **Identifier**: `vitriol-provisioning-token` (any descriptive name)
   - **User**: `vitriol-provisioning` (the service account)
   - **Intent**: `API access`
   - **Expiring**: leave unchecked (or set a far-future date and remember to renew)

3. **Create**. The token appears in the list. Click the row to reveal the **key** value. Copy it.

   <!-- SCREENSHOT: Authentik tokens list showing the row, with the Show key button revealing the actual key (mask the value before publishing). -->

### 4. Configure in Vitriol

`/admin/server` → **SSO providers** → click the Authentik row → in the edit dialog, expand the **User provisioning** section.

<!-- SCREENSHOT: Vitriol OIDC provider edit dialog showing the User provisioning section expanded with the Auto-provision checkbox + IdP admin API token field. -->

| Field | Value |
|---|---|
| **Auto-provision approved users into this IdP** | Checked |
| **IdP admin API token** | The key copied in step 3 |

The `✓ saved` badge appears next to the token field once you save.

Click **Save**.

## How it runs

When an admin approves a pending user in Vitriol:

1. Vitriol flips the user's role to the approved value (default: `user`)
2. Vitriol marks the `ApprovalRequest` as approved
3. **For each OIDC provider with auto-provision enabled**: POST `<authentik-base>/api/v3/core/users/` with:

   ```json
   {
     "username": "<vitriol-username>",
     "name": "<vitriol-username>",
     "email": "<vitriol-email>",
     "is_active": true
   }
   ```

4. Authentik creates the user
5. Vitriol's audit log records `provision_ok` (or `provision_failed` with the error detail)

**The user has no password set** in Authentik after this. To finish onboarding, they need to:
- Use Authentik's password-recovery flow to set their own (preferred — they're the only one with the new password)
- Or admin sets a temporary password manually in Authentik admin → the user

## Configuring Authentik's password recovery

For the "user sets their own password" flow to work, you need an enrolment-recovery flow attached to your Authentik instance.

1. Authentik admin → **Flows & Stages → Flows → default-recovery-flow** (usually pre-configured)
2. Make sure it's attached to your brand: **Brands → default → Recovery flow**

The user then visits `https://auth.your-domain.com/if/flow/default-recovery-flow/`, enters their email, gets a "set your password" link via Authentik's email (configured separately in Authentik's SMTP settings — Vitriol's SMTP and Authentik's SMTP are independent).

## What happens on failure

If the Authentik API call fails — token expired, network blip, etc. — the Vitriol approval **still completes**. The user becomes active in Vitriol immediately. The failure is recorded in the audit log:

```
provision_failed | actor=admin | target=alice | metadata={"provider": "authentik", "error": "HTTPStatusError: 401 Unauthorized"}
```

The admin can then either:
- Fix the underlying issue (renew the token, fix the network) and re-trigger provisioning manually
- Or just create the Authentik user by hand

### Re-triggering after a fix

Vitriol doesn't currently have a "re-provision this user" button. Workarounds:

- Admin → user edit dialog → demote them back to pending → approve again (re-runs the full chain)
- Or create the Authentik user manually

A future version may add a "Provision now" button per user.

## Multiple OIDC providers with auto-provision

You can enable auto-provision on multiple OIDC providers (currently only Authentik is shippable, but if Keycloak / others get added). The approval fans out to every enabled provider:

- Approve a user → Vitriol creates them in Authentik + Keycloak + ... simultaneously
- Each provider is independent — one failing doesn't block the others

The audit log gets one `provision_ok` / `provision_failed` entry per provider.

## What's pushed and what isn't

Pushed to Authentik:
- Username
- Name (set to the username; no separate display name in Vitriol)
- Email
- is_active = true

NOT pushed:
- Password (intentional — the user sets their own via Authentik's recovery flow)
- Role assignments (Authentik groups are separate from Vitriol roles)
- Per-user grants (Stone, self-compile — those are Vitriol-only concepts)
- Custom role assignments

If you want Authentik to be the source of truth for "is this user enabled," you can disable them in Authentik directly — Vitriol's SSO callback respects Authentik's `is_active` flag and refuses to sign in disabled users.

## Disabling auto-provision

Two ways:
- **Per provider**: uncheck "Auto-provision approved users into this IdP" in the OIDC edit dialog
- **Globally**: uncheck the OIDC provider's main **Enabled** toggle (disables both sign-in AND provisioning)

Disabling provision doesn't delete existing Authentik users — only stops creating new ones on future approvals.

## Security considerations

**Token compromise**: anyone with this token can create arbitrary users in Authentik. Treat it like a root password. If it leaks:
1. Authentik admin → Directory → Tokens → delete the compromised token
2. Generate a fresh one
3. Update in Vitriol's UI

**Audit trail**: every provision attempt writes to Vitriol's audit log AND Authentik's events log (`Events → Logs`). Cross-reference if you suspect unauthorized provisioning.

**Token scope**: Authentik admin tokens have full directory access — you can't scope to "only create users." If your security policy needs scoped tokens, you'd need to put a proxy in front of Authentik that filters API calls. Not currently supported by Vitriol natively.

## Next

→ **[Audit log](Admin-Audit-Log.md)**
