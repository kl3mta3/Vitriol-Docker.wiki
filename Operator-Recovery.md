# Recovery from `/data/server_config.json`

Emergency escape hatch for two specific lockouts:

1. **You lost the super admin's password** and can't reach the in-app password change flow.
2. **You set a bad value** (typo'd `allowed_origin` historically, broken Public base URL, etc.) that locks you out of the admin UI.

The recovery flow is "drop a JSON file in `/data/`, restart the container, the file's contents are applied and the file is wiped." Used carefully it's a clean rescue. Misused it's a way to nuke your install — read the whole page before running it.

## Where to drop the file

Inside the container's persistent volume at `/data/server_config.json`. How you do that depends on your hosting:

- **`docker compose` direct** — `docker exec -it <container> sh`, then `vi /data/server_config.json`, or `docker cp ./server_config.json <container>:/data/server_config.json` from the host.
- **Coolify / similar PaaS** — use the platform's file browser or shell-into-container option to write the file at the volume root.
- **Bind-mount volumes** — write the file directly on the host path that's bound to `/data`.

## Super admin credential reset

```json
{
  "super_admin_recovery": {
    "username": "newname",
    "email": "[email protected]",
    "password": "newpassword"
  }
}
```

What each key does:

- **`username`** — renames the super admin (omit to leave the username unchanged)
- **`email`** — sets/replaces the super admin's email (use `null` or omit to leave unchanged)
- **`password`** — sets a new password using Vitriol's normal argon2id hashing

All three are optional individually. Most common is just `password`:

```json
{
  "super_admin_recovery": {
    "password": "the-new-password-you-want"
  }
}
```

The reset also clears any active suspension on the super admin row and sets status to `active`, so even a banned/suspended super admin comes back.

## Server-settings reset

For lockouts that aren't credential-related:

```json
{
  "server_recovery": {
    "allowed_origin": null,
    "public_base_url": null
  }
}
```

Currently supported keys (anything else is ignored):

- `allowed_origin` — legacy Host-header lock, retired in current builds. The bootstrap auto-clears any stale value on every boot, so you rarely need to set this manually.
- `public_base_url` — useful if you typo'd it and emails / SSO callbacks are now wrong
- `ssl_cert_pull_webhook_url` — clear or reset the cert-pull endpoint
- `ssl_cert_pull_auto_days` — clear the auto-renew interval

`null` clears the column; a string value sets it.

## Combined block

You can do both at once:

```json
{
  "super_admin_recovery": {
    "password": "fresh-password"
  },
  "server_recovery": {
    "public_base_url": "https://app.vitriol.rocks"
  }
}
```

## What happens on restart

1. Container boots
2. Lifespan runs `apply_recovery_config(db)` after the standard bootstrap
3. Each block is parsed and applied; failures are logged but don't crash startup
4. Applied blocks are **deleted from the file** (the file itself stays; the keys are wiped)
5. If both blocks were the entire file content, the file ends up as `{}`

<!-- SCREENSHOT: Container log lines showing "Applied super_admin_recovery from server_config.json" — capture from `docker logs <container>` -->

The deletion is intentional: leaves no copy of the new password on disk after it's applied. You only need to type it once.

## Verifying it worked

Watch the container log after restart:

```
INFO Applied super_admin_recovery from server_config.json
INFO server_recovery: set public_base_url = 'https://app.vitriol.rocks'
```

If you see the log lines, the reset took effect. Sign in immediately with the new credentials.

If you see nothing, double-check:
- File path is exactly `/data/server_config.json` (lowercase, no extension typo)
- File contains valid JSON (run it through a JSON validator if unsure)
- File is readable by UID 1000 (the `vitriol` user inside the container)

## Things that can go wrong

**JSON parse error** — Vitriol logs `server_config.json is not valid JSON` and skips the file (file stays intact for retry). Fix syntax, restart.

**No super admin exists** — `super_admin_recovery` requires an existing super admin row. On a totally fresh install, complete the `/setup` wizard first, then use recovery for password resets.

**File deleted but secrets are now garbage** — you used recovery to reset super-admin password but the underlying issue was a SECRET_KEY change. The password reset works, but every encrypted DB column is still unreadable. Sign in with the new password and re-paste SMTP / OAuth / OIDC credentials.

**Permission denied writing the file** — the volume's filesystem permissions don't let you write at the root. On most Docker setups, you'll need to `docker exec` in (`-u root` if you're using a non-root mount) or temporarily relax the volume's owner.

## Security notes

Anyone who can write to `/data/` inside your container can take over the super admin. That's by design — recovery is meant for the operator who has shell access to the host. If you're in a shared environment where this is a threat, lock down host-side access to the volume directory.

The file's contents stay in volume snapshots, backups, and logs until rotated. Treat the recovery JSON the same way you'd treat a `.env` file — never commit it, delete the source after applying.

## Next

→ **[Settings export & import](Operator-Settings-Export-Import.md)** — non-emergency backup/restore for ongoing operations
