# Storage backend (local / S3)

Where Vitriol stores uploaded sources and converted outputs. Local disk is the default; an S3-compatible endpoint is an explicit, gated opt-in.

## Why it matters

By default every byte the user uploads and every byte the engine produces lands in `/data/uploads/` and `/data/outputs/` on the container's persistent volume. That's perfect for the typical self-host: one container, one volume, one host. It stops being perfect when:

- You've outgrown the host's disk and need elastic storage
- You're running Vitriol across multiple environments and want shared storage
- You want offsite-replicated storage (B2, R2, S3) for resilience
- You want fine-grained access control on the file objects themselves

For all of those, point Vitriol at an S3-compatible bucket. Local stays the safe default — flipping is a deliberate, two-step decision.

## Where it lives

**Server settings → Storage**.

<!-- SCREENSHOT: /admin/server with Storage section expanded, backend = Local. -->

The section shows:

- **Active backend** badge — the readout of what's writing files right now (`Local disk (/data)` or `S3 (bucket)`).
- **S3 fields** — Endpoint URL, Bucket, Region, Access key, Secret key, Path prefix, Force path-style URLs. These save with the regular Save settings button but **do not** change the active backend.
- **Test connection** button — runs `head_bucket` against the saved credentials.
- **Activate S3** button — disabled until Test passed. Requires a typed confirmation.

## The two-step activation flow (intentional safety)

Filling in S3 fields and clicking Save does **not** change anything. Activation is a separate, gated decision:

1. **Fill in the fields and Save** — the credentials are persisted (secret encrypted at rest with the server's secret key). Active backend stays Local.
2. **Test connection** — opens an S3 HEAD request against the bucket. Stamps `s3_last_test_at`/`s3_last_test_ok`. The Activate S3 button stays disabled until this succeeds.
3. **Activate S3** — opens a confirmation dialog. Type `enable s3` exactly to confirm. The dialog explains: *"New uploads and conversion outputs will go to the configured S3 bucket from this moment forward. Files already on local disk remain downloadable until they hit their retention window — this switch does not move or delete them."*

After step 3 the Active backend badge flips to `S3 (bucket)` and new conversions start writing there immediately — no restart needed (the storage backend is cache-invalidated on every settings PATCH).

## Reverting to local

A **Revert to local** button appears once S3 is active. It opens the same confirmation modal with phrase `use local`. After revert, files left in the bucket remain downloadable as long as the credentials are still valid — only new writes go back to `/data/`.

The URI-scheme dispatch makes this possible: every Job row remembers whether its file was written under `file://` or `s3://`, so the right backend handles each download regardless of what's "active" now.

## Endpoint examples

| Provider | Endpoint URL | Region | Path-style |
|---|---|---|---|
| **AWS S3** | (blank) | `us-east-1` (or your bucket's region) | off |
| **MinIO** | `https://minio.example.com` | `us-east-1` (anything works) | **on** |
| **Backblaze B2** | `https://s3.us-east-005.backblazeb2.com` | `us-east-005` (matches URL) | off |
| **Cloudflare R2** | `https://<account-id>.r2.cloudflarestorage.com` | `auto` | off |
| **Wasabi** | `https://s3.<region>.wasabisys.com` | matches region in URL | off |
| **DigitalOcean Spaces** | `https://<region>.digitaloceanspaces.com` | matches region in URL | off |

The Path prefix is optional — set it to `vitriol/` (or similar) if you're sharing the bucket with other apps and want a namespace.

<!-- SCREENSHOT: Storage section configured for MinIO with Test connection result visible. -->

## How conversions flow with S3 active

The conversion engine (`app/core/router.py`) only understands local `pathlib.Path` inputs, so the service layer round-trips through a tempdir:

1. Upload arrives → staged to a local tempfile (so we can enforce max-file-size mid-stream) → pushed to S3 → Job row stores `s3://bucket/uploads/...`.
2. Worker starts → downloads the source from S3 into `/tmp/vitriol-job-XXXX/src.ext` → runs the engine on local files → uploads the result back to S3 → Job row's `dst_path` becomes `s3://bucket/outputs/...`.
3. Cleanup of the tempdir happens automatically when the job finishes.

A local backend skips the round-trip entirely — files stay on disk for the full lifecycle.

## What gets stored where

- **Encrypted at rest** — your S3 secret key (Fernet-encrypted in the database using the server secret key). Same treatment as SMTP / OAuth / OIDC client secrets.
- **Plaintext in DB** — endpoint URL, bucket, region, access key, path prefix, force-path-style flag. Same as the public side of every other integration.

Rotating the server secret key re-encrypts the saved S3 secret in place — no operator action needed.

## Capacity & cost considerations

- **Bandwidth** — every conversion downloads the source from S3 and uploads the result back. For high-volume installs, prefer keeping S3 in the same region as the host.
- **Egress** — downloading completed conversions hits the bucket's egress allowance. R2 has free egress; B2 / S3 charge for it. For a heavy-traffic install, calculate accordingly.
- **Listings** — Vitriol doesn't list the bucket (every Job row carries its full URI), so the per-1000-LIST charges S3 ones tend to dominate small-bucket bills are zero here.
- **Lifecycle rules** — Vitriol's own retention policy deletes objects via `DeleteObject` calls. You can layer S3-side lifecycle rules on top for belt-and-suspenders, but they're not required.

## Troubleshooting

**Activate S3 stays disabled** — Test connection hasn't succeeded yet. Open the section, click Test connection, watch the result text. Common causes: wrong endpoint URL, wrong region, bucket doesn't exist, credentials missing `s3:HeadBucket` permission.

**Test passes but uploads fail** — the test only checks bucket reachability. Uploads also need `s3:PutObject`. Add the missing permission on the IAM policy or bucket policy.

**MinIO uploads return 403** — Force path-style URLs must be **on** for MinIO. AWS uses virtual-hosted-style by default; MinIO doesn't support it.

**Old files are no longer downloadable after switching** — they still are; the URI-scheme dispatch routes `file://` URIs back to local disk regardless of the active backend. If you're seeing 410 Gone errors on old files, check that `/data/outputs/` still has them on disk (retention cleanup may have aged them out).

**Switched to S3 and now files are missing on next deploy** — check that your hosting platform actually persists named volumes across redeploys. Some Coolify configurations rebuild the volume on every redeploy, which wipes `/data/`. The fix is on the platform side, not in Vitriol.

## Next

→ **[Performance tuning](Operator-Performance)** or **[Database providers](Operator-Database-Providers)**
