# SSO: Okta

Enterprise IdP, popular for large organizations. The Okta-side configuration is similar to Auth0; the issuer URL is the main difference.

## Prerequisites

- Okta admin access to your org (Okta Workforce, Customer Identity, or Developer org)
- Vitriol's **Public base URL** set

## Step 1: Create the application

1. Okta admin → **Applications → Applications → Create App Integration**

   <!-- SCREENSHOT: Okta admin showing Applications page with the Create App Integration button. -->

2. Sign-in method: **OIDC - OpenID Connect**. Application type: **Web Application**.

   <!-- SCREENSHOT: Okta "Create a new app integration" dialog showing OIDC-OpenID Connect selected and Web Application as the type. -->

3. **Next**.

## Step 2: Configure the app

| Field | Value |
|---|---|
| **App integration name** | `Vitriol` |
| **Logo** (optional) | Upload your favicon if you want it on the Okta dashboard |
| **Grant type** | **Authorization Code** (default — leave the others off) |
| **Sign-in redirect URIs** | `https://app.vitriol.rocks/api/v1/auth/sso/okta/callback` |
| **Sign-out redirect URIs** | `https://app.vitriol.rocks/signin` (optional, for cleaner UX after signing out) |
| **Controlled access** | Pick "Allow everyone in your organization to access" for org-wide, or "Limit access to selected groups" for restricted |

<!-- SCREENSHOT: Okta application configuration page with the redirect URIs filled in. -->

**Save**.

## Step 3: Get the credentials

The created app's **General** tab shows:

- **Client ID** — visible
- **Client Secret** — click the eye icon to reveal

<!-- SCREENSHOT: Okta application General tab showing Client ID and Client Secret in the Client Credentials section (mask the secret). -->

Note your **Okta domain** — the URL at the top of the admin console (e.g. `your-org.okta.com` or `your-org-admin.okta.com`). For the issuer URL, use the **non-admin** domain: `https://your-org.okta.com` (no `-admin`).

## Step 4: Add the OIDC provider in Vitriol

**Server settings → SSO providers → + Add OIDC provider → Okta card**.

| Field | Value |
|---|---|
| **Display name** | `Okta` |
| **Slug** | `okta` (matches callback URI) |
| **Issuer URL** | `https://your-org.okta.com/oauth2/default` (the "default" authorization server) |
| **Scopes** | `openid email profile` |
| **Client ID** | From step 3 |
| **Client secret** | From step 3 |

Save → Test.

## Custom authorization servers

Okta supports custom authorization servers beyond the "default" one. If your org uses a custom auth server (e.g. for tighter scope control), the issuer URL becomes:

```
https://your-org.okta.com/oauth2/<custom-auth-server-id>
```

The auth server ID is visible under **Security → API → Authorization Servers** in the Okta admin.

## OAuth2 vs OIDC

Okta uses the OIDC dance for sign-in: Vitriol receives an ID token (JWT) plus an access token, validates the ID token against Okta's JWKS, and reads claims from it. No additional REST call needed in most cases.

If `userinfo` claims are missing (rare; only happens with stripped-down custom auth servers), Vitriol falls back to calling Okta's `/oauth2/.../userinfo` endpoint with the access token.

## Group claims (advanced)

To pass Okta group membership into Vitriol claims:

1. Okta admin → **Security → API → Authorization Servers → default → Claims → Add Claim**
2. Name: `groups`. Include in token type: `ID Token`. Value type: `Groups`. Filter: regex matching your groups.

Vitriol currently doesn't act on group claims — they're available in the OIDC response but the SSO callback just reads `sub`, `email`, and `name`. Group-based role assignment is on the roadmap; for now, set roles manually after first sign-in.

## Real sign-in

`/signin` shows "Continue with Okta". Clicking it follows Okta's sign-in flow → returns to Vitriol signed in.

## Troubleshooting

**`redirect_uri does not match a registered uri`** — typo in the Sign-in redirect URIs field on Okta. Compare to what Vitriol sends via `?debug=1`.

**`invalid_client_credentials`** — wrong secret. Re-copy from Okta General tab.

**Test reaches Okta but the user can't sign in (gets "access denied")** — user isn't in the access group for this app. Okta admin → Application → Assignments → add the user or their group.

**Issuer URL mismatch** — make sure you used the non-admin Okta domain (e.g. `your-org.okta.com`, not `your-org-admin.okta.com`). Custom auth server? Use that path instead of `/oauth2/default`.

## Disabling

Inline toggle in the Vitriol OIDC providers table.

## Next

→ Back to **[SSO Authentik](SSO-Authentik.md)** or onward to **[Operator SSL cert pull](Operator-SSL-Cert-Pull.md)**
