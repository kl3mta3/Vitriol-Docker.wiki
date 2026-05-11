# Network & public base URL

The single most important field on the server-settings page. Get this right before configuring SSO or email — both depend on it.

## Where users actually hit your server

Vitriol's container listens on `0.0.0.0:3825` internally. The public address depends on your orchestrator:

- **Coolify** — domain is set on the Coolify resource; Coolify's reverse proxy terminates TLS and forwards to `:3825`.
- **Direct `docker compose up`** — the `ports:` line in `docker-compose.yml` decides what's exposed on the host. Default `3825:3825`.
- **Reverse proxy (Caddy / Traefik / nginx)** — point it at the container's `:3825`.

The container itself does not terminate TLS. Front it with something that does, or run it behind Cloudflare.

## Setting the public base URL

Sign in as super admin, go to **Server settings**, open the **Network** section.

<!-- SCREENSHOT: /admin/server with the Network section expanded, showing the Public base URL field. -->

Type the URL users type in their browser, including the scheme:

```
https://app.vitriol.rocks
```

Click **Save settings** at the bottom of the page.

This value is used in:

- **Verification emails** — the "click this link to verify" URL
- **Password reset emails** — same
- **SSO redirect URIs** — built as `<public_base_url>/api/v1/auth/sso/<provider>/callback`
- **Notification messages** that include a back-link to the admin UI

## What happens if it's wrong

**Wrong scheme** (`http://` when users use `https://`): OAuth callback URLs won't match what's registered with your IdP. Sign-in via Google/GitHub/Authentik fails with `redirect_uri_mismatch`.

**Wrong host** (`localhost:3825` left over from dev): verification emails will ship links nobody outside your machine can reach.

**Trailing slash** (`https://app.vitriol.rocks/`): Vitriol strips it automatically on save. Either form works.

## Verifying it took effect

1. Save the field
2. Refresh the page
3. Open the **SSO providers** section — the redirect-URI preview at the top should now show your real host:

   ```
   https://app.vitriol.rocks/api/v1/auth/sso/<slug>/callback
   ```

<!-- SCREENSHOT: SSO providers section showing the redirect URI preview with the configured public base URL. -->

If the preview still says `https://YOUR_HOST/...`, the field didn't save — most likely the Save button wasn't clicked.

## Container vs orchestrator confusion

A common mistake: setting Public base URL to `http://localhost:3825` because that's what works on your machine, then deploying. Users hit `https://app.vitriol.rocks` but emails ship `http://localhost:3825` links.

The rule: **Public base URL = what users type, not what the container hears**. If users reach you through a Coolify domain or a reverse proxy, your container is listening on `:3825` internally but that's not the URL you put here.

## Next

→ **[Server secret key](Operator-Secret-Key.md)** — understand the encryption key before saving any secrets

Or skip ahead to:

→ **[SMTP configuration](Operator-SMTP.md)**
