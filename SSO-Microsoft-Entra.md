# SSO: Microsoft Entra ID (Azure AD)

Lets users sign in with a Microsoft Entra ID (formerly Azure Active Directory) account — useful for organizations standardized on Microsoft 365 / Azure for identity. Single-tenant (your org only) or multi-tenant (any Entra ID account).

## Prerequisites

- Access to **portal.azure.com** as a user with permission to register app integrations (typically "Global Administrator" or "Cloud Application Administrator")
- Vitriol's **Public base URL** set
- The **Tenant ID** of the Entra directory you'll be using

## Step 1: Register the application

1. Azure portal → search "Microsoft Entra ID" → open

   <!-- SCREENSHOT: Azure portal search bar with "Microsoft Entra ID" typed in. -->

2. **App registrations → New registration**

   <!-- SCREENSHOT: Microsoft Entra ID overview page with App registrations selected in the left sidebar. -->

3. Fill in:
   - **Name**: e.g. `Vitriol`
   - **Supported account types**: pick one:
     - **Single tenant** — only users in your Entra directory can sign in
     - **Multi-tenant** — any Entra organization's users (typical SaaS)
     - **Multi-tenant + Microsoft accounts** — also accepts personal Microsoft accounts (Hotmail, Outlook.com)
   - **Redirect URI**: pick `Web` from the dropdown, paste `https://app.vitriol.rocks/api/v1/auth/sso/microsoft/callback`
     - The slug `microsoft` is the suggested default — match whatever slug you use in Vitriol below

   <!-- SCREENSHOT: Azure "Register an application" form with all fields filled in. -->

4. **Register**.

## Step 2: Get the IDs

On the app's overview page, note:

- **Application (client) ID** — your client_id
- **Directory (tenant) ID** — used to construct the issuer URL

<!-- SCREENSHOT: Azure app registration overview page with Application (client) ID and Directory (tenant) ID highlighted. -->

For multi-tenant or "common" mode, use `common` as the tenant ID in the issuer URL instead of your specific tenant.

## Step 3: Create a client secret

1. **Certificates & secrets → Client secrets → New client secret**

   <!-- SCREENSHOT: Azure Certificates & secrets page with "New client secret" selected. -->

2. Description: e.g. `Vitriol production`. Expiration: pick the longest acceptable for your security policy (default 6 months).
3. **Add**. The secret value appears once — copy it now. (You'll get the **Value**, NOT the **Secret ID**.)

   <!-- SCREENSHOT: Azure showing the newly-created client secret with its Value column (mask the actual value). -->

## Step 4: Configure permissions

1. **API permissions → Add a permission → Microsoft Graph → Delegated permissions**

2. Check:
   - `openid`
   - `profile`
   - `email`
   - `User.Read` (usually pre-added; lets Vitriol read the signed-in user's profile)

   <!-- SCREENSHOT: Azure API permissions page showing the four scopes added. -->

3. **Grant admin consent** for your tenant (button at the top of the permissions list) so individual users don't see consent prompts.

## Step 5: Add the OIDC provider in Vitriol

**Server settings → SSO providers → + Add OIDC provider → Microsoft Entra ID card**.

<!-- SCREENSHOT: The OIDC catalog dialog with the Microsoft Entra ID card highlighted. -->

The form pre-fills with the Entra issuer URL pattern:

| Field | Value |
|---|---|
| **Display name** | `Microsoft` (button label) |
| **Slug** | `microsoft` (matches the redirect URI you registered) |
| **Issuer URL** | `https://login.microsoftonline.com/<tenant-id>/v2.0` — replace `<tenant-id>` with the Directory (tenant) ID from step 2, OR with `common` for multi-tenant |
| **Scopes** | `openid email profile` |
| **Client ID** | Application (client) ID from step 2 |
| **Client secret** | The Value you copied in step 3 |

Click Save.

## Step 6: Test

Click **Test** on the new Microsoft row.

<!-- SCREENSHOT: Microsoft's login page as it appears in the test popup. -->

Sign in with an Entra account → consent screen if first time → Vitriol's test result page shows the IdP-reported `sub` (Entra GUID), `email`, and `name`.

<!-- SCREENSHOT: Vitriol test success page with kind=oidc, sub (Microsoft GUID format), email, name. -->

The row's **Last test** column updates to `ok <timestamp>`.

## Tenant ID values

- **Specific tenant**: `aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee` (your directory's GUID)
- **Multi-tenant**: `common` (any work or school + personal Microsoft accounts)
- **Organizations only**: `organizations` (any work or school account, no personal)
- **Personal accounts only**: `consumers` (Hotmail / Outlook.com / Live.com)

For most enterprise deployments, use your specific tenant ID. For public SaaS, `common`.

## Real sign-in

On `/signin`, a "Continue with Microsoft" button appears (label matches your Vitriol Display name field).

<!-- SCREENSHOT: /signin showing Continue with Microsoft button. -->

## Troubleshooting

**`AADSTS50011: The redirect URI ... specified in the request does not match`** — you registered a different URI in Azure than Vitriol is using. Open `https://app.vitriol.rocks/api/v1/auth/sso/microsoft/start?debug=1` in a browser → Vitriol prints the exact URI it's sending. Paste that into Azure → App → Authentication → Redirect URIs.

**`AADSTS7000215: Invalid client secret provided`** — wrong secret or it expired. Generate a new one in Azure Certificates & secrets, re-paste in Vitriol.

**`AADSTS65001: The user or administrator has not consented to use the application`** — admin consent wasn't granted (see step 4). Click "Grant admin consent" in Azure API permissions.

**Test succeeds but Vitriol creates duplicate accounts** — email mismatch. Entra emails are case-sensitive in some flows; Vitriol matches case-insensitively. Most often this is because the user has a UPN (`[email protected]`) that differs from their primary email (`[email protected]`).

## Single sign-out (advanced)

Vitriol doesn't currently support OIDC RP-initiated logout — signing out of Vitriol doesn't sign out of Entra. If you need to force re-auth, add `?prompt=login` to the auth URL by editing the OIDC provider's scopes field to include a custom parameter (advanced; usually unnecessary).

## Next

→ **[Keycloak](SSO-Keycloak.md)** or **[Auth0](SSO-Auth0.md)** or **[Okta](SSO-Okta.md)**
