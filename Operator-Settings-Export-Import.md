# Settings export & import

Bundles your entire server-settings configuration into a single JSON file you can stash, version-control, or restore on another install. Optional password encryption protects secrets in the export.

## What's included

The export captures every operator-set value:

- Network: public_base_url
- Limits: rate limits, file size, daily limits
- Sign-up: allow_signup, default role, email verification toggle
- Disabled formats: all six tier×direction cells
- SMTP: host, port, user, password, from, STARTTLS
- Notification webhooks: every channel row (name, kind, config JSON, secret)
- SSO: Google + GitHub credentials, every OIDC provider row (with its provisioning config)
- Server secret key: the active key
- SSL cert pull: mode + URL + auth + script body
- Output retention: per-role policy
- Self-compile defaults: super admin / admin toggles
- Custom roles: every operator-defined role + its capability set
- Password sign-in toggle
- Tips: the `tips_enabled` toggle (individual tip bodies are not exported — they're content, not config)

Not included (intentionally):
- User accounts (sign in as users on the new install separately)
- API keys
- Job history / conversion outputs
- Audit log

## Export

**Server settings → Export…** button (bottom of the page, next to Save settings).

<!-- SCREENSHOT: /admin/server bottom toolbar showing the Export and Import buttons. -->

A dialog opens with two options:

<!-- SCREENSHOT: The Export settings dialog showing the "Encrypt with a password" checkbox and the optional password field. -->

| Option | Effect |
|---|---|
| **Encrypt with a password** (unchecked, default) | File contains plaintext secrets. Treat it like a private key. |
| **Encrypt with a password** (checked) | File is PBKDF2-derived + Fernet AES-128 encrypted. Lose the password = lose the file. Min 8 chars. |

Click **Download**. The browser saves a file named `vitriol-settings-<timestamp>.json`.

## What the file looks like

Unencrypted export (truncated):

```json
{
  "format": "vitriol-settings-v1",
  "exported_at": "2026-03-01T12:34:56Z",
  "vitriol_version": "1.1.1",
  "hash": "sha256:abc123...",
  "encrypted": false,
  "settings": {
    "server_settings": {
      "public_base_url": "https://app.vitriol.rocks",
      "smtp_host": "smtp.purelymail.com",
      "smtp_password": "<plaintext-here>",
      "...": "..."
    },
    "oidc_providers": [],
    "custom_roles": []
  }
}
```

Encrypted export:

```json
{
  "format": "vitriol-settings-v1",
  "exported_at": "2026-03-01T12:34:56Z",
  "vitriol_version": "1.1.1",
  "hash": "sha256:abc123...",
  "encrypted": true,
  "kdf": "pbkdf2-sha256-200000",
  "salt": "<base64>",
  "ciphertext": "<fernet token, base64-urlsafe>"
}
```

The `hash` field is a SHA-256 of the canonical-JSON payload, used by Import to detect tampering.

## Import

**Server settings → Import…** button (bottom of page).

A three-step dialog opens:

### Step 1: pick file

<!-- SCREENSHOT: Import settings dialog step 1 showing the file picker. -->

Browse to your previously-exported JSON. Vitriol verifies the format header. Click **Continue**.

### Step 2: password (if encrypted)

<!-- SCREENSHOT: Import settings dialog step 2 showing the password field. -->

If the file is encrypted, Vitriol prompts. Type the password used at export time. Click **Decrypt**.

Wrong password → "Invalid password" error, retry.

### Step 3: confirm

<!-- SCREENSHOT: Import settings dialog step 3 showing the summary table with public_base_url, allow_signup, SMTP host, OIDC providers count, custom roles count, etc. -->

Vitriol decrypts (if needed), validates the hash, and shows a summary of what's about to be applied:

```
Public base URL:     https://app.vitriol.rocks
Allow signup:        on
SMTP host:           smtp.purelymail.com
SMTP from:           [email protected]
Discord webhook:     configured
Google OAuth:        configured
GitHub OAuth:        configured
OIDC providers:      2 (authentik, google-workspace)
Custom roles:        1 (Beta tester)
```

Review carefully. Click **Apply settings**.

### Replacement semantics

- **Singletons** (server settings, SMTP, Google/GitHub OAuth) are overwritten wholesale
- **OIDC providers**: rows in the import file with matching `slug` replace existing rows; new slugs are added; existing rows not in the file are **left alone**
- **Custom roles**: same — match by name
- **Notification channels**: same — match by name + kind

Imports never delete existing rows. To remove a row, you delete it manually after import.

## Use cases

### Backup before risky changes

Export → save the file → make sweeping changes → if something breaks, import to restore.

### Move to a new host

1. Export from old host (encrypted, with a password)
2. Stand up Vitriol on new host
3. Run the first-boot wizard to create a super admin
4. Import the exported file
5. Re-paste any secrets that came from a different `SECRET_KEY` than the new host has (see warning below)

### Version-control config

Export unencrypted → commit to a git repo with `.gitignore` for the file itself (treat as private). Diff exports over time to see what changed.

Better practice: commit only structural fields (custom roles, retention, notification channel names) and leave secrets out of the repo via the encrypted form.

## Cross-instance secrets warning

Encrypted secrets in the export file (SMTP password, OAuth client secrets, etc.) are encrypted with the **source instance's** `SECRET_KEY`. When you import on a different instance with a different key:

- The secrets are stored in the new DB
- But they can't be decrypted (key mismatch)
- Result: SMTP test fails, SSO doesn't work, etc.

Workaround: after importing, re-paste the affected secrets in their respective forms. The plaintext you paste gets re-encrypted with the new instance's key.

**To avoid this entirely**: set the same `SECRET_KEY` env var on both instances before exporting. Then secrets are interoperable.

## Hash verification

Every export embeds a SHA-256 of its canonical-JSON payload. Import checks the hash before applying — if it doesn't match, "Tampered or corrupted file" error. This catches accidentally edited exports (users opening them in a text editor, fixing a value, and saving) as well as deliberate tampering.

There's no way to update the hash without re-exporting. Don't hand-edit export files.

## Troubleshooting

**"File doesn't look like a Vitriol settings export"** — the `format` field is missing or wrong. You picked the wrong file, or it was edited and the header was lost.

**"Invalid password"** — wrong password for an encrypted export.

**"Tampered or corrupted file"** — the hash doesn't match the payload. The file was edited after export. Re-export and try again.

**Import succeeds but SMTP still fails** — see the "Cross-instance secrets warning" above. Re-paste the password.

## Next

→ **[Recovery from /data/server_config.json](Operator-Recovery)** — emergency lockout flows
