# API reference: Auth & SSO

Sign in, sign up, password reset, refresh, sign-out, and the SSO round-trip endpoints.

## Sign in (password)

```http
POST /api/v1/auth/signin
Content-Type: application/json

{ "identifier": "<username or email>", "password": "<password>" }
```

Response:

```json
{ "access_token": "<jwt>", "token_type": "bearer", "expires_in": 900 }
```

Sets two HttpOnly cookies for browser sessions:
- `vitriol_access` (15-minute JWT) at path `/`
- `vitriol_refresh` (30-day opaque token) at path `/api/v1/auth`

The bearer token in the response body is identical to the access cookie — API clients can use either.

**Gates**: blocks `banned` and `unverified` users; respects the `password_signin_enabled` master toggle (super admin always exempted as a recovery escape hatch).

```bash
curl -X POST https://app.vitriol.rocks/api/v1/auth/signin \
  -H "Content-Type: application/json" \
  -c cookies.txt \
  -d '{"identifier": "alice", "password": "..."}'
```

## Sign up

```http
POST /api/v1/auth/signup
Content-Type: application/json

{
  "username": "alice",
  "email": "[email protected]",
  "password": "<at least 8 chars>"
}
```

Behavior depends on server-side toggles:

- `allow_signup = false` → returns `403 Sign-up is disabled`
- `require_email_verification = true` (default) → creates row with status `unverified`, sends verification email. If SMTP fails, the row is rolled back and `503` is returned with a clear explanation.
- `signup_default_role = pending` → also creates an `ApprovalRequest` and notifies admins via email + every enabled notification webhook.

Success body:

```json
{ "message": "Account pending email verification. Check your inbox..." }
```

The exact message varies depending on which flow combination applies.

## Verify email

```http
GET /api/v1/auth/verify?token=<one-time-token>
```

Consumed from the verification email link. Flips `unverified → active` and, for pending users, fires the deferred admin notifications.

The user-facing landing page is at `/verify?token=...` (HTML page) — the link in emails points there, not at this API endpoint directly. The API endpoint is for programmatic consumption.

## Password reset

Two-step flow:

```http
POST /api/v1/auth/password-reset
Content-Type: application/json

{ "identifier": "alice" }    # or email
```

Always returns `200` with a generic message — Vitriol doesn't leak whether the account exists.

The user gets an email with a link to `/reset?token=...`. After they set a new password:

```http
POST /api/v1/auth/password-reset/confirm
Content-Type: application/json

{ "token": "<from-email>", "new_password": "<at least 8 chars>" }
```

## Refresh access token

```http
POST /api/v1/auth/refresh
```

Reads the `vitriol_refresh` cookie, issues a fresh `vitriol_access` cookie + bearer token. Used by `api.js` for transparent re-auth when the access cookie expires mid-session.

No body. Returns the same shape as `/signin`.

## Sign out

```http
POST /api/v1/auth/logout
```

Clears both cookies on the response. The refresh token is also revoked server-side so re-using it after sign-out is impossible.

## Sign-in policy (public)

```http
GET /api/v1/auth/policy
```

Returns what the sign-in / sign-up page should show:

```json
{
  "allow_signup": true,
  "password_signin_enabled": true,
  "providers": [
    {"id": "google", "label": "Continue with Google", "kind": "google"},
    {"id": "authentik", "label": "Authentik", "kind": "oidc"}
  ]
}
```

Public endpoint — no auth needed. Used by `signin.js` and `signup.js` to render the page dynamically.

## SSO provider list (public)

```http
GET /api/v1/auth/sso/providers
```

Just the `providers` array from above, without the policy flags. Useful for embedding "sign in with X" buttons on a third-party site.

## SSO round-trip

These are **browser-driven** — they redirect and set session state. API clients can't usefully call them directly because the OAuth dance requires real consent screens.

### Start

```http
GET /api/v1/auth/sso/{provider}/start
```

`provider` is `google`, `github`, or any registered OIDC slug. Redirects the browser to the IdP's authorization URL.

Two diagnostic query parameters:

- `?test=1` — round-trips through the IdP without creating a user. The callback renders a "Test passed" page showing the IdP-reported `sub` / `email` / `name`.
- `?debug=1` — returns a plain-text page showing the exact `redirect_uri` the server would send. Useful for diagnosing `redirect_uri_mismatch` errors without actually round-tripping.

### Callback

```http
GET /api/v1/auth/sso/{provider}/callback?code=...&state=...
```

The IdP redirects the browser here after authenticating. Vitriol:
1. Exchanges the code for tokens
2. Fetches profile info (`sub`, `email`, `name`)
3. Three-way decision:
   - Existing `OAuthIdentity` for `(provider, sub)` → sign in as the linked user
   - Email matches an existing non-banned user → link the identity to that user, mark email verified, sign in
   - Truly new email → create a fresh account with `signup_default_role` (gated on `allow_signup`)

Returns a `302` to `/` with session cookies set.

## SSO test result page

The `?test=1` short-circuit renders an HTML page at the callback URL with this context:

```
provider:  authentik
kind:      oidc
sub:       a1b2c3d4-...
email:     [email protected]
name:      Alice
```

The page also stamps `last_test_at` and `last_test_ok` on the matching provider row (OIDC) or the corresponding `oauth_<kind>_last_test_*` columns on `server_settings` (Google/GitHub) so the admin UI's per-provider pill reflects the success.

When the popup closes, it posts a message to the opener tab so the OIDC providers table refreshes without a manual reload.

## Errors specific to this surface

| Error | Cause |
|---|---|
| `401 Invalid credentials` | Wrong username/password |
| `403 Account banned` | Tried to sign in as a banned user |
| `403 Please verify your email...` | `require_email_verification` is on and `email_verified_at` is null |
| `403 Password sign-in is disabled` | Master toggle is off and the caller isn't super admin |
| `502 SSO token exchange failed (...)` | Token exchange with the IdP failed — wrong client secret, mismatching redirect URI, etc. |
| `502 SSO profile fetch failed (...)` | Token worked but `/user` or `/userinfo` rejected |
| `400 SSO provider returned no subject id` | The IdP didn't include `sub` in its response (rare, almost always config error) |
| `502 SSO callback failed (...)` | Outer wrapper — any unwrapped exception in the callback. The message tells you which. |

## Next

→ **[Conversions, Jobs, Files](Reference-API-Conversions)**
