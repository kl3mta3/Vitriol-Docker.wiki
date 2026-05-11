# First-boot wizard & super admin

The first time Vitriol's container boots against an empty `/data` volume, it puts you through a one-time setup wizard. This page covers what happens, what you'll need on hand, and how to recover if something goes wrong.

## Prerequisites

- Vitriol container running (via `docker compose up`, Coolify, or any other Docker host)
- The container reachable in a browser (default port `3825`, or whatever your reverse proxy points at)
- A username, email address, and strong password ready for the super admin account

## What the wizard does

Visit any URL on your Vitriol install while the database is empty — you'll be redirected to `/setup`.

<!-- SCREENSHOT: /setup page on a fresh install, empty database. Capture the centered card with the "Welcome to Vitriol" heading and the four fields (username, email, password, confirm password). -->

The form creates:

- The **super admin user row** — the only account with the `super_admin` role, the only one that can edit server settings, restart the server, or create/delete other admins
- A **default server_settings row** with sensible defaults (sign-up off, no SMTP, no SSO)
- A persistent **`/data/.secret_key`** file plus its mirror in the database — the encryption key for every secret you'll save later

Once you submit the form, Vitriol redirects you to `/signin` with your new account. Sign in.

<!-- SCREENSHOT: /signin page right after setup, with the username + password fields visible. -->

After signing in, the navigation bar at the top shows your username and a red `SUPER_ADMIN` tag.

<!-- SCREENSHOT: Top nav bar showing username + SUPER_ADMIN role tag. Crop to just the nav strip. -->

## After setup — what to do next

The wizard creates a barebones install. To get a real deployment going, work through these pages in order:

1. **[Network & public base URL](Operator-Network.md)** — set the URL users will type
2. **[SMTP configuration](Operator-SMTP.md)** — required for email verification + password resets
3. **[Notification webhooks](Operator-Notifications.md)** — Discord/Slack/etc. for admin alerts
4. **[SSO providers](SSO-Authentik.md)** — Google, GitHub, or any OIDC IdP for federated sign-in
5. **[SSL cert pull](Operator-SSL-Cert-Pull.md)** — only if you're terminating TLS yourself

## Cannot reach /setup?

If you go to `https://your.host/` and don't get redirected to `/setup`, the database already has users. Either:

- This isn't a fresh install — sign in with the credentials you used before.
- Or the volume from a previous deployment is mounted at `/data` and survived. Either reset the volume (loses all data) or use the [recovery flow](Operator-Recovery.md) to reset the super admin password.

## Cannot complete the wizard?

The most common failure modes:

**"Username already exists"** — There's already a super admin. Sign in with that account instead, or use [recovery](Operator-Recovery.md) if you've lost its credentials.

**Page never loads** — The container isn't healthy. Check `docker logs <container>`:
- Look for the `Vitriol web v... started; data dir=/data` line — means the app booted.
- Look for `SECRET_KEY source: ...` — confirms the key resolution path.
- A `VOLUME RESET DETECTED` error means your `/data` volume is mounting but came up empty despite the database file existing — see the [Server secret key](Operator-Secret-Key.md) page for diagnosis.

**Password rejected as too weak** — Vitriol enforces a minimum length (currently 8 characters). The form's error message tells you exactly what to fix.

## I want to skip the wizard

Set these environment variables when bringing the container up:

```bash
VITRIOL_SUPERADMIN_USERNAME=admin
[email protected]
VITRIOL_SUPERADMIN_PASSWORD=<a long random string>
```

On boot, Vitriol creates the super admin from those values and skips `/setup` entirely. Useful for IaC-driven deployments where the credentials live in your secrets manager already.

The env-var path *only* applies on first boot — once a super admin exists, these vars are ignored. To rotate the password later, use the in-app Profile page or the [recovery flow](Operator-Recovery.md).

## Next

→ **[Network & public base URL](Operator-Network.md)**
