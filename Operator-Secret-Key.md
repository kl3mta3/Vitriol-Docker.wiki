# Server secret key

The single encryption key that protects every secret you'll save in Vitriol — SMTP password, OAuth client secrets, OIDC client secrets, IdP admin tokens, SSL webhook secrets. Lose this key and every encrypted column in the DB becomes unreadable. Vitriol works hard to keep this from happening.

## Where the key lives

Vitriol resolves the key on every boot from up to three locations, in priority order:

1. **`SECRET_KEY` environment variable** (or `VITRIOL_SECRET_KEY`) — wins over everything else when set
2. **`/data/.secret_key` file** — auto-created on first boot
3. **`_key_storage` row inside `vitriol.db`** — automatic fallback if the dotfile is missing

If both file and DB row exist, they're kept in sync so either can recover from the other being lost. The container logs which source it used on every boot:

```
vitriol.config: SECRET_KEY source: /data/.secret_key (fingerprint=a3f29b81)
```

The 8-char fingerprint is a SHA-256 prefix — safe to log, can't be reversed. Same fingerprint across two boots = same key, same secrets decryptable.

## Viewing the key from the UI

**Server settings → Server secret key** section.

<!-- SCREENSHOT: /admin/server with the Server secret key section expanded, showing the masked field. -->

Click **Reveal** to decrypt and display the current key inline. Click **Copy** to put it on the clipboard.

<!-- SCREENSHOT: Same section after clicking Reveal, with the key visible. Black out / blur the actual value before publishing — this is sensitive. -->

## When to use the env var

Two cases warrant setting `SECRET_KEY` as an env var instead of letting Vitriol auto-generate:

**Case 1: You're restoring from backup.** You have a `vitriol.db` from another deployment and want secrets to decrypt cleanly. Copy the original key into the env var; on next boot Vitriol uses it.

**Case 2: You want deterministic behaviour across volume rebuilds.** If your hosting layer ever rebuilds the persistent volume (some PaaS configurations do this on certain redeploys), the env var ensures the key never changes regardless of what happens to `/data/`.

For ordinary single-host deployments, **leave it unset**. The dual-storage fallback handles container restarts and most volume issues automatically.

## Regenerating the key

Use this when you suspect the key has been exposed (e.g., a `vitriol.db` snapshot leaked alongside the host).

**Server settings → Server secret key → Regenerate**.

<!-- SCREENSHOT: The Regenerate button in the Server secret key section, with hover state showing it's destructive (red). -->

What happens:

1. Vitriol decrypts every encrypted column with the **old** key (in memory)
2. Generates a fresh key
3. Re-encrypts every secret with the new key
4. Writes the new key to both `/data/.secret_key` and the DB row
5. Restarts the container

All active sessions are invalidated — everyone signs in again on next request.

<!-- SCREENSHOT: A success notification or modal confirming "Secret key rotated. Server restarting — sign in again in a few seconds." -->

## Recovery scenarios

### Symptom: SMTP test fails with "Authentication Failed" right after a redeploy

The key changed between when the password was saved and when the SMTP test reads it. Re-paste the SMTP password in **Server settings → SMTP** and Save. The test should pass.

This also means **every other encrypted secret in the DB is now garbage** — OAuth client secrets, OIDC client secrets, etc. Re-paste each one.

To prevent recurrence:
- Set `SECRET_KEY` env var (see above)
- Or investigate why `/data/` isn't persistent on your host

Check container logs for the fingerprint line on two consecutive boots. If the fingerprint differs, the key changed. If it's the same, the issue is elsewhere.

### Symptom: Container won't start with "VOLUME RESET DETECTED" in logs

This message is emitted when `vitriol.db` exists but `/data/.secret_key` is missing AND the DB has no `_key_storage` row. It means your volume came up partially populated — the DB survived but the keyring didn't.

Resolution:
1. Vitriol auto-generates a new key on this path (the only safe option)
2. Every encrypted column in the DB is now un-decryptable
3. Re-paste every saved secret via the UI

To prevent: set the `SECRET_KEY` env var so this case can't happen.

### Symptom: I want to copy this install to another host

1. Read the key via the **Reveal** button
2. On the new host, set `SECRET_KEY=<that value>` in the orchestrator env
3. Copy `/data/vitriol.db` (and any other `/data/*` files like `/data/outputs/`, `/data/uploads/`) to the new host's volume
4. Boot the new host — secrets decrypt because the key matches

## Security note

The encryption-at-rest model assumes the key lives outside the DB file. With Vitriol's DB fallback enabled, an attacker who gets `vitriol.db` also gets the key — meaning encryption mostly protects against "I accidentally shared a partial export" rather than "someone stole my DB."

If your threat model requires true at-rest protection, set `SECRET_KEY` as an env var (so it's not in the DB file), put the DB on an encrypted disk, and don't share DB snapshots without scrubbing.

## Next

→ **[SMTP configuration](Operator-SMTP.md)**
