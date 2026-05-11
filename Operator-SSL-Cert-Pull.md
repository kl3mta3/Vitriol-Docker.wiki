# SSL cert pull

Vitriol's container doesn't terminate TLS — that's the reverse proxy's job. But Vitriol can fetch renewed certificates from a cert API and drop them into `/data/certs/` for the proxy to pick up. Two modes cover most cert-management workflows.

## Why this exists

Most self-hosters run Vitriol behind Caddy / Traefik / nginx, which handle their own ACME / Let's Encrypt renewal. In those cases you don't need this feature.

Use cert pull when:

- You're using a centralized cert authority that doesn't push (e.g. SphereSSL, internal PKI)
- Your reverse proxy doesn't speak ACME and needs cert files in a known location
- You want a single Vitriol-managed source of truth for cert renewal in your environment

## Where the certs land

`/data/certs/fullchain.pem` + `/data/certs/privkey.pem` — both written by either mode below. Your proxy reads from this volume mount.

## Mode 1: Webhook

Vitriol makes an HTTP request to your cert API, parses JSON out of the response, writes the two PEM files.

### Configuration

**Server settings → SSL cert pull → Mode: Webhook**.

<!-- SCREENSHOT: SSL cert pull section in /admin/server with Mode dropdown set to Webhook and all the webhook fields visible. -->

| Field | What it does |
|---|---|
| **Webhook URL** | Where Vitriol POSTs/GETs to fetch the certs |
| **HTTP method** | `GET` for most cert APIs, `POST` for ones expecting a request body |
| **Auth header name** + **value** | Static-header auth, e.g. `X-Api-Key: abc123`. Takes precedence over HMAC if both are set. |
| **HMAC shared secret** | POST-only. Vitriol HMACs the request body with this and sends as `X-Vitriol-Signature: sha256=<hex>` |
| **Response cert field** | JSON key in the response that holds the fullchain PEM. Default `fullchain`. |
| **Response key field** | JSON key holding the private key PEM. Default `privkey`. |

### Auto-renewal

**Auto-renew every N days**: 0 = manual only, N > 0 = background scheduler reruns the pull every N days. Typical:
- `7` for Let's Encrypt (90-day certs, renew 14 days before expiry)
- `30` for longer-lived certs from internal PKIs

The scheduler runs hourly and checks if the last successful pull is older than N days; if so, it triggers a fresh pull.

### Example — Vitriol's own webhook format

If you're writing the cert API yourself:

```
POST <your-webhook-url>
Content-Type: application/json
X-Vitriol-Signature: sha256=<hmac of body using shared secret>

{"action": "pull-certs"}

→ Response (200):
{
  "fullchain": "-----BEGIN CERTIFICATE-----\n...\n",
  "privkey":   "-----BEGIN PRIVATE KEY-----\n...\n"
}
```

### Example — SphereSSL

[SphereSSL](https://github.com/kl3mta3/sphere-ssl) is a self-hosted cert distribution server. Setup:

```
Mode:                  Webhook
Webhook URL:           https://spheressl.example.com/api/cert/<your.host>
HTTP method:           GET
Auth header name:      X-Api-Key
Auth header value:     <your-spheressl-api-key>
Response cert field:   certPem
Response key field:    certKey
Auto-renew every:      7 days
```

SphereSSL uses different JSON keys than Vitriol's default (`certPem` instead of `fullchain`, `certKey` instead of `privkey`). The response field overrides let you adapt to any naming convention.

### If Cloudflare Access sits in front of your cert API

Add a CF Access bypass policy for the cert-pull path:

1. Cloudflare Zero Trust → Access → Applications → your app → Edit
2. Add a policy: action **Bypass**, include **Path** containing `/api/cert/` (or whatever your endpoint path is)
3. Save

Vitriol's webhook call won't include CF Access JWTs (it can't — there's no identity), so the bypass is required for the endpoint to reach your origin.

## Mode 2: Script

Some cert APIs don't fit a clean GET/JSON shape — multi-step flows, file-based outputs, custom auth chains. Mode 2 runs a bash script you paste in.

### Configuration

**Server settings → SSL cert pull → Mode: Script**.

<!-- SCREENSHOT: SSL cert pull section with Mode dropdown set to Script and the textarea visible. -->

The script:
- Runs as the container's `vitriol` user (UID 1000, non-root)
- Has `bash`, `curl`, `jq`, and the engine binaries available
- Gets `$VITRIOL_CERT_DIR` pointing at `/data/certs/`
- Must write `fullchain.pem` and `privkey.pem` into that directory
- Has a 5-minute hard timeout
- Exit code: 0 = success, anything else = failure (last stderr line shown in UI)

### Example — SphereSSL via script

```bash
#!/usr/bin/env bash
set -euo pipefail

API_KEY='your-spheressl-api-key'
DOMAIN='your.host'
URL="https://spheressl.example.com/api/cert/$DOMAIN"

RESPONSE=$(curl -fsSL -H "X-Api-Key: $API_KEY" "$URL")
echo "$RESPONSE" | jq -r .certPem > "$VITRIOL_CERT_DIR/fullchain.pem"
echo "$RESPONSE" | jq -r .certKey > "$VITRIOL_CERT_DIR/privkey.pem"
```

Same outcome as Mode 1 above but as a shell script — useful if you want to add logging, post-processing, or multi-step API flows.

### Example — multi-step cert API

```bash
#!/usr/bin/env bash
set -euo pipefail

# Step 1: authenticate
TOKEN=$(curl -fsSL -X POST https://cert-api/login \
  -d 'user=vitriol&pass=secret' | jq -r .token)

# Step 2: trigger a new issuance (some APIs need this for ACME-style re-issue)
curl -fsSL -X POST https://cert-api/issue \
  -H "Authorization: Bearer $TOKEN" \
  -d "domain=your.host"

# Step 3: fetch
curl -fsSL "https://cert-api/cert/your.host/fullchain" \
  -H "Authorization: Bearer $TOKEN" > "$VITRIOL_CERT_DIR/fullchain.pem"

curl -fsSL "https://cert-api/cert/your.host/privkey" \
  -H "Authorization: Bearer $TOKEN" > "$VITRIOL_CERT_DIR/privkey.pem"
```

## Triggering a pull manually

Click **Pull certs now** at the bottom of the SSL section.

<!-- SCREENSHOT: The Pull certs now button at the bottom of the SSL cert pull section. -->

The page shows the last-run timestamp + status pill: green `last: ok`, red `last: failed`, or empty if never run.

Or via the API:

```bash
curl -X POST https://app.vitriol.rocks/api/v1/server/refresh-certs \
  -H "Authorization: Bearer <admin-api-key>"
```

## Reverse proxy reload

Writing the cert files is half the job — your proxy needs to notice and reload. Options:

**Caddy**: re-reads certs automatically when the files change (inotify-based). Nothing extra needed.

**nginx**: send `SIGHUP` to the nginx process after Vitriol writes. Wrap your pull in a script and append:
```bash
docker kill --signal=HUP my-nginx
```

**Traefik**: file provider watches the cert path; reloads on change. Configure with `watch = true`.

## Troubleshooting

**Pull succeeds but proxy serves the old cert** — proxy didn't reload. See above section.

**Webhook test fails with `415 Unsupported Media Type`** — your endpoint expects a different `Content-Type` than Vitriol sends. Switch to Script mode for full control of headers.

**Auto-renewal doesn't run** — check the container log for `Auto cert pull:` lines. The scheduler logs every wakeup. If it's wakening but not firing, check that **Auto-renew every** is > 0.

**Script exits 0 but no PEM files appear** — your script needs to actually write to `$VITRIOL_CERT_DIR`. Add a `ls -la "$VITRIOL_CERT_DIR"` at the end of the script during debugging; output appears in the UI status pill.

## Next

→ **[Output retention](Operator-Output-Retention.md)** or **[Disabled formats](Operator-Disabled-Formats.md)**
