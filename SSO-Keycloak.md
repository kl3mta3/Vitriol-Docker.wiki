# SSO: Keycloak

Self-hosted, Red Hat-maintained identity provider. Roughly the same shape as Authentik — pick whichever one you're already running.

## Prerequisites

- Running Keycloak instance (Docker, Kubernetes, bare metal, or Red Hat-hosted)
- Admin access to a Keycloak realm
- Vitriol's **Public base URL** set

## Step 1: Pick or create a realm

If you don't have one already, **Add realm** in the Keycloak admin's left-rail dropdown. Name it `vitriol` or use an existing shared realm.

<!-- SCREENSHOT: Keycloak admin showing the realm picker dropdown with the "Add realm" option. -->

## Step 2: Create the client

1. In the chosen realm: **Clients → Create client**

   <!-- SCREENSHOT: Keycloak Clients page with the Create client button. -->

2. **General settings** page:
   - **Client type**: `OpenID Connect`
   - **Client ID**: `vitriol` (this is the OIDC `client_id`)
   - **Name**: e.g. `Vitriol`

   <!-- SCREENSHOT: Keycloak Create client wizard step 1 with Client type, Client ID, and Name filled in. -->

3. **Capability config** page:
   - **Client authentication**: **On** (so Keycloak issues a client secret — this is the difference between a "public" and "confidential" client)
   - **Authorization**: leave off (you don't need fine-grained authorization policies, just sign-in)
   - **Standard flow**: checked (this is OAuth2 authorization code)
   - **Direct access grants**: optional, off by default
   - **Service accounts roles**: off

   <!-- SCREENSHOT: Keycloak Create client wizard step 2 with Client authentication On and Standard flow checked. -->

4. **Login settings** page:
   - **Valid redirect URIs**: `https://app.vitriol.rocks/api/v1/auth/sso/keycloak/callback`
     - Replace host; the slug `keycloak` matches what you'll use in Vitriol below

   <!-- SCREENSHOT: Keycloak login settings page with the Valid redirect URI filled in. -->

5. **Save**.

## Step 3: Get the client secret

The new client opens. **Credentials** tab → **Client secret**.

<!-- SCREENSHOT: Keycloak Credentials tab showing the client secret value and the Copy button (mask the actual secret). -->

Copy the secret.

## Step 4: Add the OIDC provider in Vitriol

**Server settings → SSO providers → + Add OIDC provider → Keycloak card**.

<!-- SCREENSHOT: The OIDC catalog dialog with the Keycloak card highlighted. -->

Fields:

| Field | Value |
|---|---|
| **Display name** | `Keycloak` |
| **Slug** | `keycloak` (matches the callback URI) |
| **Issuer URL** | `https://keycloak.your-domain.com/realms/<realm-name>` — replace host and realm |
| **Scopes** | `openid email profile` |
| **Client ID** | `vitriol` (or whatever you set in step 2) |
| **Client secret** | From step 3 |

Save. Test as usual.

## Issuer URL versions

- **Keycloak 17+** (the modern Quarkus-based versions): `https://<host>/realms/<realm>` — no `/auth` prefix
- **Keycloak 16 and older** (WildFly-based): `https://<host>/auth/realms/<realm>` — has the `/auth` prefix

Vitriol's template uses the modern form. If you're on a legacy instance, add `/auth` after the host.

Verify your issuer URL by visiting:
```
https://keycloak.your-domain.com/realms/<realm>/.well-known/openid-configuration
```
The `issuer` field in the JSON is what Authlib will compare against. If it doesn't match what you typed in Vitriol exactly, sign-in fails.

## Test

Click **Test** on the new Keycloak row.

<!-- SCREENSHOT: Keycloak's sign-in page as it appears in the test popup. -->

Sign in with a Keycloak user → Vitriol's test success page renders.

## User management in Keycloak

Vitriol doesn't currently support auto-provisioning to Keycloak (Authentik is the only kind shipped today). For now, you manually create Keycloak users via the admin console (**Users → Add user**) or wire up Keycloak's own [user federation](https://www.keycloak.org/docs/latest/server_admin/#_user-storage-federation) (LDAP / AD / custom SPI).

The link-by-email logic on Vitriol's SSO callback still works: a Keycloak user with email `[email protected]` signing in via Vitriol's "Continue with Keycloak" button gets linked to the existing Vitriol user with that email.

## Realm roles vs Vitriol roles

Keycloak has its own roles system (realm roles, client roles). These are **independent** of Vitriol's role system. A user with Keycloak `admin` role doesn't get Vitriol's `admin` role automatically — Vitriol assigns the role based on its own settings (signup_default_role for new users, or what an admin sets for existing ones).

If you want Keycloak-side role claims to influence Vitriol-side roles, that'd need a custom mapper in Keycloak plus extra logic in Vitriol's SSO callback. Not shipped today.

## Troubleshooting

**`Invalid parameter: redirect_uri`** — your Vitriol-side redirect URI doesn't match what's in Keycloak's "Valid redirect URIs". Check via `/api/v1/auth/sso/keycloak/start?debug=1`.

**`unauthorized_client`** — wrong client ID or the client is set to **Public** (no secret) but Vitriol is sending a secret. Set client authentication to On in Keycloak.

**`invalid_client_credentials`** — wrong client secret. Re-copy from Keycloak Credentials tab.

**Issuer mismatch errors** — typed the wrong issuer URL in Vitriol. Compare what's in Vitriol's form to the `issuer` field of `.well-known/openid-configuration`.

## Next

→ **[Auth0](SSO-Auth0.md)** or **[Okta](SSO-Okta.md)**
