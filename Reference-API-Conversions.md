# API reference: Conversions, Jobs, Files

The conversion lifecycle from submission to download, plus the Files-tab management endpoints.

## Supported formats

```http
GET /api/v1/formats
```

Returns the filtered list of formats this caller can use. Filtering reflects the user's role plus the [tiered disabled-formats system](Operator-Disabled-Formats):

```json
{
  "inputs": [".png", ".jpg", ".pdf", "..."],
  "outputs": [".png", ".jpg", ".pdf", "..."],
  "targets_for": {
    ".png": [".jpg", ".webp", ".avif", "..."],
    ".pdf": [".png", ".jpg", ".docx", "..."]
  }
}
```

`targets_for` is the per-source map the conversion dropdown uses — what each source extension can convert *to*.

For Stone-mode targets, the keys include a `+stone` suffix:

```json
{ "targets_for": { ".png+stone": [".jpg", ".wav", "..."], ".png": [...] } }
```

Stone capability gates whether Vitriol returns the `+stone` keys at all.

## Submit a conversion

```http
POST /api/v1/convert
Content-Type: multipart/form-data
```

Form fields:

| Field | Type | Required | Notes |
|---|---|---|---|
| `file` | file | yes | The upload. Streamed to disk. |
| `dst_ext` | string | yes | Target extension with leading dot, e.g. `.png` |
| `stone` | bool | no | `true` enables Philosopher's Stone mode. Requires `use_stone` capability. |
| `self_compile_target` | enum | no | `py` or `exe` — produces self-extracting executable. Requires Stone + `use_self_compile` capability. |
| `password` | string | no | Stone per-file password. Empty = no password. |
| `verify_round_trip` | bool | no | After convert, run inverse and compare bytes. Stone-only. |
| `preserve_animations` | bool | no | For image-format conversions that support animation. Default `true`. |

Response (queued immediately, conversion runs async in the background):

```json
{
  "id": 42,
  "status": "queued",
  "user_id": 7,
  "src_filename": "report.pdf",
  "src_ext": ".pdf",
  "dst_ext": ".png",
  "stone": false,
  "created_at": "2026-03-01T12:34:56Z"
}
```

```bash
curl -X POST https://app.vitriol.rocks/api/v1/convert \
  -H "Authorization: Bearer vit_..." \
  -F "[email protected]" \
  -F "dst_ext=.png" \
  -F "stone=true" \
  -F "verify_round_trip=false"
```

### Stone with password

```bash
curl -X POST https://app.vitriol.rocks/api/v1/convert \
  -H "Authorization: Bearer vit_..." \
  -F "[email protected]" \
  -F "dst_ext=.png" \
  -F "stone=true" \
  -F "password=my-stone-passphrase"
```

The password is stored *only* on the resulting blob's metadata — it's not persisted on the server.

### Self-compile (.py / .exe)

```bash
curl -X POST https://app.vitriol.rocks/api/v1/convert \
  -H "Authorization: Bearer vit_..." \
  -F "[email protected]" \
  -F "dst_ext=.exe" \
  -F "stone=true" \
  -F "self_compile_target=exe"
```

Output is a runnable PE executable that writes the original PDF when run. See [User → Self-compile outputs](User-Self-Compile) for the user-facing flow.

### Errors

| Code | Reason |
|---|---|
| `403` | `run_conversion` capability missing (Viewer role), or `use_stone`/`use_self_compile` missing for those flags |
| `400 Input/output format ... is disabled for your role` | Hit a [tiered Disabled formats](Operator-Disabled-Formats) entry |
| `413` | Upload exceeded the effective `max_file_size_bytes` (see [Server settings](Reference-API-Server) for the layered cap) |
| `429` | Daily limit or per-minute rate limit exceeded |

## Job status

```http
GET /api/v1/jobs/{id}
```

```json
{
  "id": 42,
  "status": "done",
  "src_filename": "report.pdf", "src_ext": ".pdf", "dst_ext": ".png",
  "dst_filename": "report.png",
  "stone": true,
  "bytes_in": 1234567, "bytes_out": 234567,
  "progress": 1.0,
  "warnings": [],
  "error": null,
  "started_at": "2026-03-01T12:34:56Z",
  "finished_at": "2026-03-01T12:34:58Z"
}
```

`status` is one of: `queued` / `running` / `done` / `failed` / `cancelled`.

`progress` is a float `0.0` to `1.0` while running. Live progress over WebSocket is the more efficient pattern — see [WebSocket reference](Reference-API-Websocket).

### List jobs

```http
GET /api/v1/jobs
```

Returns this caller's job history, newest first. Admins with `view_others_files` get everyone's.

```bash
curl https://app.vitriol.rocks/api/v1/jobs?limit=20 \
  -H "Authorization: Bearer vit_..."
```

### Cancel

```http
DELETE /api/v1/jobs/{id}
```

Cancels a running job. Returns `{"message": "Job cancelled."}`. Already-done jobs return `400`.

## Download conversion output

```http
GET /api/v1/jobs/{id}/result
```

Streams the output file with proper `Content-Disposition`. The browser saves it with the original filename + new extension.

```bash
curl -O -J https://app.vitriol.rocks/api/v1/jobs/42/result \
  -H "Authorization: Bearer vit_..."
```

If the server's retention policy has **Delete on download** on for this user's role, the file is unlinked from disk after the response stream completes (the job row stays for audit).

Access:
- Own files: always
- Others' files: requires `download_others_files` capability

### Bulk download as zip

```http
POST /api/v1/jobs/download-zip
Content-Type: application/json

{ "ids": [42, 43, 44] }
```

Streams a single zip archive containing every requested job's output. IDs the caller can't access are silently skipped.

```bash
curl -X POST https://app.vitriol.rocks/api/v1/jobs/download-zip \
  -H "Authorization: Bearer vit_..." \
  -H "Content-Type: application/json" \
  -d '{"ids": [42, 43, 44]}' \
  -o conversions.zip
```

## Files

The Files tab's underlying API — "what conversion outputs are still on disk for this user."

```http
GET /api/v1/files
```

Returns done jobs whose output files still exist (subject to the per-role retention policy). Filtered by the caller's `view_own_files` / `view_others_files` capability:

```json
[
  {
    "id": 42, "user_id": 7, "owner_username": "alice",
    "src_filename": "report.pdf", "src_ext": ".pdf", "dst_ext": ".png",
    "dst_filename": "report.png",
    "bytes_out": 234567,
    "finished_at": "2026-03-01T12:34:56Z",
    "created_at": "2026-03-01T12:34:50Z",
    "is_own": true
  }
]
```

Optional `?limit=N` (default 500, max 2000).

### Delete a file

```http
DELETE /api/v1/files/{job_id}
```

Removes the output file from disk. Job row stays in the DB for audit. Requires `delete_others_files` to delete someone else's file (own files always allowed).

## End-to-end script

A complete convert-and-download loop:

```bash
HOST="https://app.vitriol.rocks"
KEY="vit_..."

# 1. submit
JOB=$(curl -s -X POST "$HOST/api/v1/convert" \
  -H "Authorization: Bearer $KEY" \
  -F "[email protected]" \
  -F "dst_ext=.png" \
  -F "stone=true" | jq -r .id)

# 2. poll until terminal
while true; do
  STATUS=$(curl -s "$HOST/api/v1/jobs/$JOB" -H "Authorization: Bearer $KEY" | jq -r .status)
  case "$STATUS" in
    done|failed|cancelled) break ;;
  esac
  sleep 1
done

# 3. fetch
[ "$STATUS" = "done" ] && curl -O -J "$HOST/api/v1/jobs/$JOB/result" \
  -H "Authorization: Bearer $KEY"
```

For real-time progress without polling, switch step 2 to a WebSocket — see [Reference-API-Websocket](Reference-API-Websocket).

## Next

→ **[Users & Custom roles](Reference-API-Users)**
