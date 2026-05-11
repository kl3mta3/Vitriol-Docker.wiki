# SSO: GitHub

Lets users sign into Vitriol with their GitHub account.

## Prerequisites

- A GitHub account (or org if you want to set this up at the org level)
- Vitriol's **Public base URL** set

## Step 1: Create the OAuth App

GitHub has two kinds of apps:
- **OAuth App** — what Vitriol uses. Simpler, works fine for sign-in.
- **GitHub App** — richer (per-repo permissions, webhooks, etc.). Overkill for SSO; some auth flows differ. Don't pick this one.

1. GitHub: **Settings → Developer settings → OAuth Apps → New OAuth App**.

   <!-- SCREENSHOT: GitHub Settings → Developer settings → OAuth Apps page with the "New OAuth App" button. -->

   For org-scoped apps: navigate to your org first (`github.com/orgs/your-org`), then **Settings → Developer settings → OAuth Apps → New OAuth App**.

2. Fill in:
   - **Application name**: e.g. `Vitriol`
   - **Homepage URL**: `https://app.vitriol.rocks` (your Public base URL)
   - **Authorization callback URL**: `https://app.vitriol.rocks/api/v1/auth/sso/github/callback`
   - **Enable Device Flow**: leave **unchecked** (Vitriol uses standard web flow)

   <!-- SCREENSHOT: GitHub "Register a new OAuth App" form with Application name, Homepage URL, and Authorization callback URL filled in. -->

3. **Register application**.

4. On the app's page, **Generate a new client secret**.

   <!-- SCREENSHOT: GitHub OAuth App detail page with the Client ID visible and the "Generate a new client secret" button highlighted. -->

5. Copy the **Client ID** (always visible) and the **Client secret** (shown once on generation).

## Step 2: Add credentials in Vitriol

**Server settings → SSO providers** → scroll to GitHub subsection.

| Field | Value |
|---|---|
| **GitHub enabled** | Checked |
| **GitHub client ID** | From step 5 |
| **GitHub secret** | From step 5 |

Save. Test as below.

## Step 3: Test

Click **Test GitHub sign-in** in the SSO providers section.

<!-- SCREENSHOT: GitHub OAuth authorization screen showing "Authorize Vitriol" with the requested scopes. -->

GitHub asks the user to authorize Vitriol. After approval:

<!-- SCREENSHOT: The Vitriol SSO test success page with kind=github, sub (numeric GitHub user ID), email, name (GitHub login). -->

The popup shows the test result. The "Last test" indicator next to the Test button updates to `ok <timestamp>`.

## How GitHub scopes work in Vitriol

Vitriol requests `user:email` at sign-in time (not at app registration). This lets Vitriol read the user's primary verified email after they authorize.

If `user:email` isn't granted (rare — would only happen if your OAuth App has a custom scope restriction), Vitriol's GitHub handler falls back: it creates the user account using just the GitHub login and numeric ID, with no email attached. The user can add an email later in their Vitriol profile.

## Real sign-in

On `/signin`, a "Continue with GitHub" button appears once both client ID and secret are saved and the toggle is on.

<!-- SCREENSHOT: /signin page showing the Continue with GitHub button. -->

## Email matching (and a gotcha)

GitHub users often have multiple email addresses configured. Vitriol uses the **primary verified email** (`primary=true, verified=true` in GitHub's `/user/emails` API response).

If your Vitriol user has `[email protected]` as their email, and their GitHub primary email is also `[email protected]`, they get linked to the existing Vitriol account. If the GitHub primary email is something else (e.g. `[email protected]`), Vitriol creates a duplicate Vitriol account.

To avoid duplicates: align the user's primary GitHub email with their Vitriol email before they first sign in via GitHub.

## Org-level OAuth App

If you registered the OAuth App on a GitHub *organization*, the org's admin policies control who can authorize it:

- **Personal user accounts** can always use the app
- **Org members** may need explicit grant from the org admin first

If a user gets a "this app requires organization approval" page on the test popup, the org admin needs to approve the app at **Org settings → Third-party access → OAuth app policy → Approve**.

## Troubleshooting

**`error=redirect_uri_mismatch`** — the callback URL in Vitriol doesn't match what's registered with GitHub. Re-check GitHub OAuth App's "Authorization callback URL". Must be exact (case-sensitive, no trailing slash).

**`error=incorrect_client_credentials`** — wrong client secret. Generate a new one in GitHub, paste into Vitriol. (You can have multiple secrets active simultaneously, so this won't break existing sessions.)

**Test fails with `502 SSO profile fetch failed (RuntimeError): GitHub /user returned 401: ...`** — the access token GitHub returned was rejected when Vitriol tried to use it. Almost always a copy-paste error in the secret. Re-do the credential paste.

**Test succeeds but no email arrives at signup** — your GitHub account has no verified primary email. Add and verify one at github.com/settings/emails, or accept that Vitriol will create users without emails (users can add later in profile).

## Disabling

Uncheck **GitHub enabled**, click Save. Button disappears from `/signin` without losing credentials. Re-check to restore.

## Next

→ **[Microsoft Entra ID](SSO-Microsoft-Entra.md)** or **[Keycloak](SSO-Keycloak.md)**
