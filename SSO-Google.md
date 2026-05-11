# SSO: Google

Lets users sign into Vitriol with their personal Google account or a Google Workspace account.

## Prerequisites

- A Google Cloud Console project (or willingness to create one — free for OAuth client purposes)
- Vitriol's **Public base URL** already set

## Step 1: Create the OAuth client in Google Cloud Console

1. Visit [console.cloud.google.com](https://console.cloud.google.com/) and select or create a project (top bar dropdown).

   <!-- SCREENSHOT: Google Cloud Console with the project picker dropdown showing the user's project list. -->

2. **APIs & Services → OAuth consent screen**.
   - **User Type**: pick **External** (allows anyone with a Google account; **Internal** restricts to your Workspace domain only)
   - Fill in app name (e.g. `Vitriol`), user support email, developer contact email
   - **Scopes**: add `email`, `profile`, `openid`
   - **Test users**: skip unless your app is unverified — see "publishing the app" below

   <!-- SCREENSHOT: Google Cloud OAuth consent screen wizard, page 1 with App information filled in. -->

   - Save

3. **Credentials → Create credentials → OAuth client ID**.

   <!-- SCREENSHOT: Google Cloud Credentials page with "Create credentials → OAuth client ID" menu open. -->

4. **Application type**: **Web application**.

5. Fill in:
   - **Authorized JavaScript origins**: `https://app.vitriol.rocks` (your Public base URL, no trailing slash)
   - **Authorized redirect URIs**: `https://app.vitriol.rocks/api/v1/auth/sso/google/callback`

   <!-- SCREENSHOT: OAuth client form with Authorized JavaScript origins and Authorized redirect URIs filled in. -->

6. **Create**. A dialog shows your **Client ID** and **Client secret** — copy both immediately. You can also re-copy them from the credentials list later.

   <!-- SCREENSHOT: The "OAuth client created" dialog with Client ID and Client Secret values (mask the secret value before publishing). -->

## Step 2: Add the credentials in Vitriol

**Server settings → SSO providers**.

<!-- SCREENSHOT: The SSO providers section in /admin/server, scrolled to the Google subsection. -->

| Field | Value |
|---|---|
| **Google enabled** | Checked |
| **Google client ID** | From step 6 |
| **Google secret** | From step 6 |

Click **Save settings**.

The green `✓ saved` badge appears next to **Google secret**.

<!-- SCREENSHOT: The Google subsection after save, showing the ✓ saved badge next to Google secret. -->

## Step 3: Test

Click **Test Google sign-in** in the SSO providers section.

A popup opens. If you're not signed in to Google in that browser, Google's account picker appears. After picking an account:

<!-- SCREENSHOT: Google's account picker / consent screen as it appears in the test popup. -->

Vitriol's test result page renders with the IdP-reported `sub`, `email`, `name`:

<!-- SCREENSHOT: The Vitriol SSO test success page with kind=google, sub, email, name. -->

The "Last test" indicator next to the Test button updates to `ok <timestamp>`. The SSO Providers section header pill increments by 1.

## Step 4: Real sign-in

On `/signin`, a "Continue with Google" button now appears below the password form.

<!-- SCREENSHOT: /signin page with the Continue with Google button. -->

Clicking it follows the full SSO flow → returns to `/` signed in. Email-match linking applies: a Google account with `[email protected]` signs into the existing Vitriol user with that email if one exists.

## Publishing the app (for unverified Workspace warnings)

When your OAuth consent screen is in **Testing** mode, only listed test users can sign in. For production use:

1. Cloud Console → OAuth consent screen → **Publishing status → Publish app**
2. If you're using sensitive scopes (none, in Vitriol's case — `email`/`profile`/`openid` are basic), no Google review is needed
3. After publishing, anyone with a Google account can use the button

If you stay in Testing mode, only emails listed under **Test users** can sign in — fine for internal beta, frustrating for end users.

## Workspace-only restriction

To restrict sign-in to a specific Google Workspace domain (e.g. only `@your-company.com`):

- OAuth consent screen → **User Type: Internal** (this option only appears if your Google account is part of a Workspace)

Alternatively, leave it External but post-filter inside Vitriol — set up a custom role and have admin manually approve only the right users. (Vitriol doesn't yet have an "only emails matching this domain may sign up via SSO" filter, but it's on the roadmap.)

## Troubleshooting

**`Error 400: redirect_uri_mismatch`** — the redirect URI Vitriol sends doesn't match what's registered in Google. Open `https://app.vitriol.rocks/api/v1/auth/sso/google/start?debug=1` directly — Vitriol returns a plain-text page showing the exact URI it would send. Paste that into Google Cloud Console → Credentials → your OAuth client → Authorized redirect URIs.

**"Access blocked: This app's request is invalid"** — the OAuth consent screen has wrong scopes registered. Add `email`, `profile`, `openid`.

**Test fails with `502 SSO token exchange failed (...)`** — secret mismatch. Re-copy from Google Cloud Console, re-paste in Vitriol.

**Test succeeds but real sign-in creates a duplicate user** — the email Google reports doesn't match any existing Vitriol user. Either align in Vitriol (admin edits the user's email to match) or accept the duplicate and merge.

## Disabling without clearing credentials

Uncheck **Google enabled** in the SSO providers section, click Save. The "Continue with Google" button disappears from `/signin` without you losing the saved client ID/secret. Re-check to restore.

## Next

→ **[GitHub](SSO-GitHub.md)** or **[Microsoft Entra ID](SSO-Microsoft-Entra.md)**
