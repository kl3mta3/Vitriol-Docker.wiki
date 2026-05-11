# Notification channel: Script

Runs `bash -c '<your script>'` inside the container with the notification text in `$VITRIOL_MESSAGE`. Use this for anything HTTP can't easily express:

- Multi-step flows (call API A, parse response, call API B)
- Local-only tooling that's reachable from the container but not externally
- Pre-processing the message before sending (rewriting, truncating, format conversion)
- Logging to a file inside `/data/logs/` for audit purposes

## Add the channel in Vitriol

**Server settings → Notification webhooks → + Add channel → Script card**.

<!-- SCREENSHOT: The Add Script dialog showing the Channel name field, Enabled checkbox, and the multi-line Script body textarea. -->

Fields:

| Field | Value |
|---|---|
| **Channel name** | Memorable label, e.g. `Local logger` |
| **Script body** | A bash script. `$VITRIOL_MESSAGE` is set to the notification text. |

## Environment

The script runs as the container's `vitriol` user (UID 1000), not root. Pre-installed tools:

- `bash`, `curl`, `jq`, `ca-certificates`
- Standard coreutils (`cat`, `grep`, `sed`, `tr`, etc.)
- `python3` (the same Python the app uses)
- `ffmpeg`, `assimp-utils`, `pandoc` — engine dependencies

You **cannot** install new packages at runtime — `apt-get` / `pip install` will fail because the user isn't root. If you need additional tools, extend the Dockerfile and rebuild.

## Examples

### Post to a local logger

```bash
#!/usr/bin/env bash
echo "[$(date -u +%Y-%m-%dT%H:%M:%SZ)] $VITRIOL_MESSAGE" >> /data/logs/notifications.log
```

The file persists in the volume. Tail it from outside the container.

### Multi-step API call

```bash
#!/usr/bin/env bash
set -euo pipefail

# Step 1: get an access token
TOKEN=$(curl -fsSL -X POST https://my-auth/token \
  -d 'grant_type=client_credentials' \
  -d 'client_id=vitriol' \
  -d 'client_secret=<paste>' \
  | jq -r .access_token)

# Step 2: send the notification
curl -fsSL -X POST https://my-api/notify \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "$(jq -nc --arg msg "$VITRIOL_MESSAGE" '{event:"vitriol", msg:$msg}')"
```

### Send to multiple endpoints in parallel

```bash
#!/usr/bin/env bash
curl -fsSL --data-urlencode "text=$VITRIOL_MESSAGE" https://service-a/notify &
curl -fsSL -X POST https://service-b/notify -H 'Content-Type: text/plain' -d "$VITRIOL_MESSAGE" &
wait
```

The `&` plus `wait` runs both calls in parallel; the script exits after both complete.

### Rewrite the message before sending

```bash
#!/usr/bin/env bash
# Strip emoji from the front
CLEAN=$(echo "$VITRIOL_MESSAGE" | sed 's/^:[^:]*: //')
curl -fsSL --data-urlencode "msg=$CLEAN" https://my-api/notify
```

## Timeout

Hard cap: **15 seconds**. If the script doesn't exit by then, Vitriol kills it and marks the channel as failed with `Script timed out after 15s`. Don't put long-running operations here.

## Exit code

- `0` = success; channel stamped `last_test_ok = true`
- Anything else = failure; the last 200 chars of stderr (or stdout if stderr is empty) are recorded in `last_test_error`

Use `set -e` (exit on error) so a curl 4xx doesn't get silently ignored — `curl -f` returns non-zero on HTTP errors, but only if `set -e` is on does the script propagate the failure.

```bash
#!/usr/bin/env bash
set -euo pipefail  # exit on error, undefined var, pipe failure — recommended
```

## Testing

Edit → Test. The script runs once with `$VITRIOL_MESSAGE="Vitriol — test notification."`. Output is captured and shown:

- Success: green pill, no message shown
- Failure: red pill, last 200 chars of script output as the error

<!-- SCREENSHOT: A successful Script channel test showing the green ok pill in the channel row. -->

## What you can't do

- **No `sudo`** — non-root user
- **No `apt-get install`** — runtime install isn't allowed
- **No interactive prompts** — script has no stdin
- **No background processes that outlive the script** — anything still running at the 15s timeout gets SIGKILLed

## Security notes

The script is stored in the database as plaintext (in `config_json`). Treat it like any other Vitriol configuration: visible to anyone with super-admin access to `/admin/server`.

If you embed secrets directly in the script (e.g. hard-coded API tokens), they're stored unencrypted. Better practice: put the secret in the Vitriol-side "Bearer token" field of a [Generic webhook](Notify-Generic-Webhook.md) where it's Fernet-encrypted at rest, and use the Generic webhook instead.

Bash scripts have full filesystem access within the container (subject to UNIX permissions). They can read `/data/vitriol.db`, write to `/data/`, and exfil to any reachable network. The threat model here assumes you trust whoever has super-admin access to the server-settings page.

## Next

→ **[Bluesky](Notify-Bluesky.md)**
