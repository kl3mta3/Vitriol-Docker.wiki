# SSO: Auth0

Hosted IdP from Okta. Free tier covers up to ~7000 active users — popular choice for SaaS-style deployments where you don't want to run your own IdP.

## Prerequisites

- Auth0 account ([auth0.com](https://auth0.com/))
- A tenant created — defaults to `<your-name>.us.auth0.com`, customizable
- Vitriol's **Public base URL** set

## Step 1: Create the application

1. Auth0 dashboard → **Applications → Create Application**

   <!-- SCREENSHOT: Auth0 Applications page with the Create Application button highlighted. -->

2. Fill in:
   - **Name**: e.g. `Vitriol`
   - **Choose application type**: **Regular Web Applications**

   <!-- SCREENSHOT: Auth0 application type picker with "Regular Web Applications" selected. -->

3. **Create**.

## Step 2: Configure URLs

In the new app's **Settings** tab:

| Field | Value |
|---|---|
| **Allowed Callback URLs** | `https://app.vitriol.rocks/api/v1/auth/sso/auth0/callback` |
| **Allowed Logout URLs** | `https://app.vitriol.rocks/signin` (so users land somewhere familiar after sign-out) |
| **Allowed Web Origins** | `https://app.vitriol.rocks` |

<!-- SCREENSHOT: Auth0 application settings page showing the three URL fields filled in. -->

The slug `auth0` matches what you'll use as the Vitriol-side slug.

Scroll down → **Save Changes**.

## Step 3: Get the credentials

Still on the Settings tab, scroll to **Basic Information**:

- **Domain** — e.g. `your-tenant.us.auth0.com` (this is what goes into Vitriol's issuer URL)
- **Client ID** — visible
- **Client Secret** — masked; click the eye icon to reveal

<!-- SCREENSHOT: Auth0 application Basic Information section showing Domain, Client ID, and Client Secret fields (mask the secret). -->

Copy all three.

## Step 4: Add the OIDC provider in Vitriol

**Server settings → SSO providers → + Add OIDC provider → Auth0 card**.

Fields:

| Field | Value |
|---|---|
| **Display name** | `Auth0` |
| **Slug** | `auth0` (matches callback URI) |
| **Issuer URL** | `https://your-tenant.us.auth0.com/` (replace with your domain; trailing slash matters for Auth0) |
| **Scopes** | `openid email profile` |
| **Client ID** | From step 3 |
| **Client secret** | From step 3 |

Save → Test.

<!-- SCREENSHOT: Auth0 Universal Login page as it appears in the test popup. -->

## Connection types

Auth0 supports many "connections" (Google, Facebook, LinkedIn, username+password, SAML, AD, etc.). Vitriol doesn't care which — Auth0 brokers the actual auth and returns a standard OIDC response. Configure connections on the Auth0 side; Vitriol just sees the outcome.

To restrict which connections are available for this app:

- App **Connections** tab → toggle on/off the connections you want exposed for this specific application

## Tenant region in the issuer URL

Auth0's domain format includes the region: `your-tenant.us.auth0.com`, `your-tenant.eu.auth0.com`, etc. Use the exact domain Auth0 assigned to your tenant (visible on the application's Settings page → Basic Information → Domain).

Custom domains (where you've configured `auth.your-company.com` to point at Auth0) work too — set the issuer URL to your custom domain instead.

## Real sign-in

`/signin` shows "Continue with Auth0". Click → Auth0's Universal Login → back to Vitriol signed in.

## Rules and Actions

Auth0 supports running custom code at sign-in time (Rules — legacy, or Actions — modern). You can add claims, block users, modify the email, etc.

Things to keep in mind for the Vitriol integration:

- The `sub` claim should be stable. Don't modify it.
- The `email` claim is used for Vitriol's link-by-email logic. If you rewrite emails via an Action, make sure the result is what you actually want stored in Vitriol.
- Don't add overly-large custom claims — Vitriol doesn't use them and they bloat the access token.

## Troubleshooting

**`Callback URL mismatch`** — the redirect URI Vitriol sends doesn't match what's in the Allowed Callback URLs list. Debug with `?debug=1`.

**`Service not found: <something>`** — typo in the issuer URL. Make sure it has the trailing slash and matches the domain exactly.

**`access_denied: Unauthorized`** — the user's account is blocked in Auth0, or the user belongs to a connection not enabled for this app. Check Auth0 → Users for the user's status.

**Tests succeed but real sign-in shows the universal login chrome** — that's expected; Auth0 always uses its hosted login screen for the auth flow. The "test" version doesn't skip this — it skips Vitriol's account creation step.

## Disabling

Inline toggle in the OIDC providers table, or uncheck **Enabled** in the row's edit dialog. The button on `/signin` disappears immediately.

## Next

→ **[Okta](SSO-Okta.md)** or back to **[SSO Authentik](SSO-Authentik.md)**
