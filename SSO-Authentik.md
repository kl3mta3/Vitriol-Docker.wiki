# SSO: Authentik

[Authentik](https://goauthentik.io/) is a self-hosted, open-source identity provider. If you're running it already as your central IdP, this guide walks through wiring Vitriol as an OAuth2/OpenID Connect application against it — plus the optional auto-provisioning flow that creates Authentik users automatically when admins approve pending sign-ups.

## Prerequisites

- A running Authentik instance, reachable at a public URL (e.g. `https://auth.kennethlasyone.org`)
- Admin access to Authentik
- Vitriol's **Public base URL** already set (the redirect URI depends on it)

## Step 1: Create the application in Authentik

1. Sign in to Authentik admin
2. **Applications → Create with wizard**

   <!-- SCREENSHOT: Authentik admin showing Applications → Create with wizard menu option. -->

3. **Application** step:
   - **Name**: e.g. `Vitriol-Web`
   - **Slug**: e.g. `vitriol-web` (lowercase, dashes — this becomes part of the issuer URL)

   <!-- SCREENSHOT: Authentik wizard step 1 with Name and Slug fields filled. -->

4. **Choose a Provider** step:
   - Pick **OAuth2/OpenID Provider**

   <!-- SCREENSHOT: Authentik wizard step 2 with OAuth2/OpenID Provider card highlighted. -->

5. **Configure Provider** step:
   - **Authorization flow**: `default-provider-authorization-implicit-consent` (auto-approves on every sign-in) or `default-provider-authorization-explicit-consent` (prompts the user once per app to approve)
   - **Client type**: `Confidential`
   - **Redirect URIs**: `https://app.vitriol.rocks/api/v1/auth/sso/authentik/callback`
     - Replace `app.vitriol.rocks` with your Vitriol Public base URL
     - Use slug `authentik` here unless you plan to set a different slug in Vitriol (covered below)
   - **Signing key**: leave as the default RS256 self-signed cert

   <!-- SCREENSHOT: Authentik wizard step 3 with all the OAuth2 provider fields filled. -->

   - **Client ID** and **Client Secret** are auto-generated. Copy them now or use the "Copy" buttons later.

6. **Configure Bindings** step: skip (leave empty). All Authentik users will be able to use the app. To restrict by group, come back later and add a group binding.

7. **Review and Submit**.

## Step 2: Add the OIDC provider in Vitriol

**Server settings → SSO providers → + Add OIDC provider**.

<!-- SCREENSHOT: The catalog dialog with the Authentik card highlighted. -->

Click the **Authentik** card. The form opens pre-filled:

<!-- SCREENSHOT: The OIDC provider form pre-populated from the Authentik template, showing the placeholder issuer URL. -->

Replace the placeholders:

| Field | Value |
|---|---|
| **Display name** | `Authentik` (button label users see) |
| **Slug** | `authentik` (matches the redirect URI you registered) |
| **Issuer URL** | `https://auth.kennethlasyone.org/application/o/vitriol-web/` (replace host and app slug) |
| **Scopes** | `openid email profile` (the default) |
| **Enabled** | Checked |
| **Client ID** | From Authentik wizard step 5 |
| **Client secret** | From Authentik wizard step 5 |

The trailing slash on the Issuer URL **matters** for some Authentik versions. Vitriol normalizes it on save either way.

Click **Save**. The row appears in the OIDC providers table.

<!-- SCREENSHOT: The OIDC providers table now containing the Authentik row with the Enabled toggle on. -->

## Step 3: Verify the issuer URL

Before testing the SSO flow, open this URL in a browser to confirm Authentik's discovery document is reachable:

```
https://auth.kennethlasyone.org/application/o/vitriol-web/.well-known/openid-configuration
```

You should see JSON with `issuer`, `authorization_endpoint`, `token_endpoint`, etc. The `issuer` field in that JSON is what Authlib compares against — if it doesn't match exactly what you typed in Vitriol's form, sign-in fails with a verification error.

## Step 4: Test sign-in

Click **Test** on the Authentik row in the OIDC providers table.

<!-- SCREENSHOT: The OIDC providers table with the Test button on the Authentik row highlighted. -->

A popup opens. If you're not signed in to Authentik in that browser, you'll see the Authentik sign-in screen. After authenticating:

<!-- SCREENSHOT: The Vitriol SSO test success page showing provider=authentik, kind=oidc, sub, email, name fields. -->

You see Vitriol's test result page with the IdP's reported `sub`, `email`, and `name`. **No account is created** in test mode — this just proves the round-trip works.

Click **Close**. The popup closes and the OIDC table's **Last test** column updates to `ok <timestamp>` (green).

## Step 5: Real sign-in

On the Vitriol sign-in page (`/signin`), a "Continue with Authentik" button now appears below the password form.

<!-- SCREENSHOT: /signin page showing the "Continue with Authentik" button alongside the password form. -->

Sign in via Authentik → if your Authentik account's email matches an existing Vitriol user, Vitriol links the SSO identity to that user and signs you in as them. If no match, Vitriol creates a new user with the configured `signup_default_role` (gated on the `allow_signup` toggle).

## Optional: Auto-provision Vitriol users into Authentik

When an admin approves a pending Vitriol user, Vitriol can automatically create a matching user in Authentik so their first "Continue with Authentik" click works without pre-creating them by hand.

### Create the service-account token

1. Authentik admin → **Directory → Users**
2. Create a new user named `vitriol-provisioning` (or any name). Set it to **Service Account**.
3. **Directory → Groups → authentik Admins → Add User → pick `vitriol-provisioning`**. The token needs admin permissions to create users.
4. **Directory → Tokens → New token**:
   - **Identifier**: `vitriol-provisioning-token`
   - **User**: `vitriol-provisioning`
   - **Intent**: API access

   <!-- SCREENSHOT: Authentik "Create token" dialog showing identifier, user picker, and intent fields. -->

5. Copy the generated key (shown once).

### Enable in Vitriol

In the Vitriol OIDC providers table, click **Edit** on the Authentik row. Expand **User provisioning**.

<!-- SCREENSHOT: The OIDC provider edit form with the User provisioning section expanded. -->

- Check **Auto-provision approved users into this IdP**
- Paste the token in **IdP admin API token**
- Save

### How it works

1. A user signs up in Vitriol, role = Pending
2. The user verifies their email
3. An admin opens `/admin/users`, clicks the pending row, clicks **Approve → user**
4. Vitriol POSTs to `https://auth.kennethlasyone.org/api/v3/core/users/`:
   ```json
   {
     "username": "<their-vitriol-username>",
     "name": "<their-vitriol-username>",
     "email": "<their-email>",
     "is_active": true
   }
   ```
5. The user lands in Authentik's directory with no password set
6. They use Authentik's password-recovery flow to set their own password
7. From then on, they sign in via "Continue with Authentik"

### Per-provision failures

If the Authentik API call fails (token revoked, network blip, etc.), the Vitriol approval still completes — the admin sees the user become active. The provision failure is recorded in Vitriol's audit log so the admin can manually create the Authentik-side account.

## Troubleshooting

**Test fails with `502 SSO token exchange failed (...)`** — Vitriol couldn't exchange the auth code for an access token. Most common: client secret in Vitriol doesn't match what Authentik has. Copy the secret again from Authentik (Applications → Providers → your provider → Edit → Client Secret).

**Test redirects to Authentik but never comes back** — redirect URI mismatch. Open `https://app.vitriol.rocks/api/v1/auth/sso/authentik/start?debug=1` directly — Vitriol returns a plain-text page showing the exact redirect URI it would send. Copy that into Authentik's "Redirect URIs" field verbatim.

**Test succeeds in popup but the real sign-in flow creates a duplicate account** — your Vitriol user's email doesn't match the Authentik user's email. Either align the emails (in Authentik, edit the user, set email = the Vitriol user's email) or accept the duplicate and merge later (admin → delete the duplicate, then "Continue with Authentik" again, which will link to the surviving account once the duplicate is gone).

**Auto-provision fails with `401 Unauthorized`** — token expired or revoked. Generate a fresh token in Authentik, paste into Vitriol.

**Auto-provision fails with `400 Bad Request: {"username":["Already exists"]}`** — the user already exists in Authentik with that username. They can just sign in directly via "Continue with Authentik."

## Next

→ **[Google](SSO-Google.md)** or back to **[Notification webhooks](Operator-Notifications.md)**
