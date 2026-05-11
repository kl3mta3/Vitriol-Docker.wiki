# API keys & the CLI

For scripted / programmatic access to Vitriol. Convert files, list your history, manage your account — all over HTTP with curl, a programming language SDK, or the bundled `vitriol` CLI.

## Creating an API key

`/profile` → **API keys** section → **Create new key**.

<!-- SCREENSHOT: Profile API keys section showing the create form (key name field) and the existing keys table. -->

Type a name (e.g. `cli-laptop`, `homelab-backup-script`). Names are for your reference — they don't affect functionality.

Click **Create**. Vitriol shows the key value **once**:

<!-- SCREENSHOT: The newly-created key dialog showing the full key value (mask before publishing) with the Copy button. -->

```
vit_a1b2c3d4_long-random-secret-part
```

The first 8 chars after `vit_` are the **prefix** — visible in the keys table later. The rest is the secret part — only shown once.

**Copy it now**. If you close the dialog without copying, you can't recover the secret. Just create a new key.

## Using the key

Pass it as an `Authorization: Bearer` header:

```bash
curl https://app.vitriol.rocks/api/v1/me \
  -H "Authorization: Bearer vit_a1b2c3d4_..."
```

The key inherits your user's permissions. If you're an admin, the key has admin access. If you're a regular user, the key gates exactly what you can do in the UI.

## What keys can do

Anything your user can do via the UI, scoped to your role's capabilities:

| Action | Endpoint |
|---|---|
| Get your profile | `GET /api/v1/me` |
| List your files | `GET /api/v1/files` |
| Download a job's result | `GET /api/v1/jobs/<id>/result` |
| Submit a conversion | `POST /api/v1/convert` (multipart with file) |
| Delete one of your files | `DELETE /api/v1/files/<id>` |
| Create a new API key | `POST /api/v1/me/api-keys` |
| Revoke an API key | `DELETE /api/v1/me/api-keys/<id>` |

For admins additionally:

| Action | Endpoint |
|---|---|
| List users | `GET /api/v1/users` |
| Approve a pending user | `POST /api/v1/users/<id>/approve` |
| Edit server settings | `PATCH /api/v1/server/settings` |
| Restart server | `POST /api/v1/server/restart` |

See [API endpoints quick-reference](Reference-API.md) for the full list.

## Submitting a conversion via API

```bash
curl -X POST https://app.vitriol.rocks/api/v1/convert \
  -H "Authorization: Bearer vit_..." \
  -F "[email protected]" \
  -F "dst_ext=.png" \
  -F "stone=false" \
  -F "verify_round_trip=false"
```

Response:

```json
{
  "job_id": 42,
  "status": "queued"
}
```

Poll for completion:

```bash
curl https://app.vitriol.rocks/api/v1/jobs/42 \
  -H "Authorization: Bearer vit_..."
```

```json
{
  "id": 42,
  "status": "done",
  "src_filename": "document.pdf",
  "src_ext": ".pdf",
  "dst_ext": ".png",
  "bytes_in": 1234567,
  "bytes_out": 234567,
  "finished_at": "2026-03-01T12:34:56Z"
}
```

Download the output:

```bash
curl -O https://app.vitriol.rocks/api/v1/jobs/42/result \
  -H "Authorization: Bearer vit_..."
```

Or watch progress in real time via WebSocket:

```bash
wscat -c "wss://app.vitriol.rocks/ws/jobs/42?token=vit_..."
```

WebSocket emits JSON events as the conversion progresses (`progress`, `done`, `failed`).

## Stone conversions via API

```bash
curl -X POST https://app.vitriol.rocks/api/v1/convert \
  -H "Authorization: Bearer vit_..." \
  -F "[email protected]" \
  -F "dst_ext=.png" \
  -F "stone=true" \
  -F "password=optional-stone-password" \
  -F "verify_round_trip=true"
```

The Stone-mode flag is `stone=true`. Add `password=...` if you want a per-conversion password. Skip if you want unprotected steganography.

`verify_round_trip=true` runs the reverse conversion server-side as a sanity check — slower but catches errors.

## Self-compile via API

Set `dst_ext=.py` or `dst_ext=.exe` and add `self_compile_target=py` / `self_compile_target=exe`:

```bash
curl -X POST https://app.vitriol.rocks/api/v1/convert \
  -H "Authorization: Bearer vit_..." \
  -F "[email protected]" \
  -F "dst_ext=.exe" \
  -F "stone=true" \
  -F "self_compile_target=exe"
```

Requires `use_self_compile` capability.

## The bundled CLI

Vitriol ships a Python CLI at `web/cli/vitriol_cli.py`. Quick start:

```bash
# Install once (anywhere with Python 3)
pip install httpx click

# Configure
python vitriol_cli.py login --url https://app.vitriol.rocks
# Prompts for your API key, stashes it in ~/.vitriol/config

# Convert
python vitriol_cli.py convert input.pdf -o output.png

# With Stone
python vitriol_cli.py convert input.pdf -o output.png --stone --password 'mypassword'

# List your past jobs
python vitriol_cli.py jobs list

# Cancel an in-flight job
python vitriol_cli.py jobs cancel 42
```

The CLI handles auth + retries + progress display. Internally just wraps the HTTP API.

## Managing your keys

Back at `/profile` → API keys, you see a table of all your keys:

<!-- SCREENSHOT: Profile API keys table showing multiple keys with name, prefix (vit_a1b2c3d4_), last used timestamp, and Revoke buttons. -->

Columns:
- **Name** — what you typed at creation
- **Prefix** — first 8 chars after `vit_`, helps you identify keys without seeing the secret
- **Last used** — when this key last made an API call (updated continuously)
- **Created** — when you created it
- **Revoke** — disable this key immediately

Revoking is immediate — the next API call with that key returns 401.

## Key hygiene

- **Name keys by purpose, not by date** — `cli-laptop` is more useful than `key-2024-12-01`
- **One key per use case** — separate keys for your laptop CLI vs. a CI script vs. a homelab cron. Revoke one if it leaks without breaking the others.
- **Rotate annually** — create a new key, switch your scripts, revoke the old one. Practice helps when an emergency rotation is needed.
- **Don't share keys** — each user gets their own. If a co-worker needs API access, give them an admin-created account with their own keys.

## Security

- Keys are stored **hashed** in the database (SHA-256). The full key value is never recoverable from Vitriol.
- A key has exactly the same permissions as the user it was issued for. If your role gets restricted, the key restricts automatically.
- Keys never expire automatically. Revoke manually if you want a lifetime cap.

## Troubleshooting

**`401 Unauthorized` despite a valid-looking key** — most common: the key was revoked, or you copy-pasted partially. The `vit_<prefix>_<secret>` format is one string with two underscores; copying only `vit_<prefix>` won't work.

**`429 Rate limit exceeded`** — you hit your per-minute or daily cap. The response body says which. Wait, or ask admin to raise your override.

**`403 Forbidden` for an action you expect to work** — your role doesn't have the required capability. UI gates and API gates use the same permission system; if you can't do it via the UI, you can't do it via the API either.

**No keys visible after revoking** — revoked keys don't disappear from the table; they show as struck-through with an "(revoked)" label. The list resets when you create a fresh key.

## Next

→ **[Themes](User-Themes.md)** or back to **[Profile settings](User-Profile.md)**
