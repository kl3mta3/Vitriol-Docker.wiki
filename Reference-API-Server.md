# API reference: Server settings

Super-admin endpoints for the global config: settings GET/PATCH, secret key, export/import, test endpoints, restart, cert pull.

All endpoints require the super-admin role unless noted. Custom roles can grant `restart_server` to admins; `edit_server_settings` is super-admin only at the ceiling.

## Settings GET/PATCH

```http
GET /api/v1/server/settings
```

Returns the entire `ServerSettings` row. Sensitive columns are returned as `*_set` booleans, never as plaintext:

```json
{
  "global_rate_limit_per_minute": 600,
  "max_file_size_bytes": 104857600,
  "default_user_daily_limit": 50,
  "default_user_rate_limit": 30,
  "default_admin_daily_limit": 500,
  "default_admin_rate_limit": 120,
  "disabled_input_formats_json": "[]",
  "disabled_output_formats_json": "[\".exe\"]",
  "allow_signup": true,
  "signup_default_role": "pending",
  "signup_default_custom_role_id": null,
  "require_email_verification": true,
  "password_signin_enabled": true,

  "smtp_enabled": true,
  "smtp_host": "smtp.purelymail.com",
  "smtp_port": 587,
  "smtp_user": "[email protected]",
  "smtp_from": "[email protected]",
  "smtp_use_tls": true,
  "smtp_password_set": true,
  "smtp_last_test_at": "2026-03-01T12:34:56Z",
  "smtp_last_test_ok": true,

  "oauth_google_enabled": true,
  "oauth_google_client_id": "...",
  "oauth_google_secret_set": true,
  "oauth_google_last_test_at": "...",
  "oauth_google_last_test_ok": true,
  "oauth_github_enabled": false,
  "oauth_github_client_id": null,
  "oauth_github_secret_set": false,

  "public_base_url": "https://app.vitriol.rocks",
  "super_admin_can_self_compile": true,
  "admin_can_self_compile": true,

  "output_retention": {
    "super_admin": {"max_files": 0, "max_age": 0, "age_unit": "days", "delete_on_download": false},
    "admin":       {"max_files": 0, "max_age": 30, "age_unit": "days", "delete_on_download": false},
    "user":        {"max_files": 20, "max_age": 24, "age_unit": "hours", "delete_on_download": false}
  },

  "ssl_cert_pull_mode": "webhook",
  "ssl_cert_pull_webhook_url": "...",
  "ssl_cert_pull_webhook_method": "GET",
  "ssl_cert_pull_webhook_header_name": "X-Api-Key",
  "ssl_cert_pull_webhook_header_value_set": true,
  "ssl_cert_pull_webhook_secret_set": false,
  "ssl_cert_pull_response_cert_field": "fullchain",
  "ssl_cert_pull_response_key_field": "privkey",
  "ssl_cert_pull_script": null,
  "ssl_cert_pull_auto_days": 7,
  "ssl_cert_pull_last_run_at": "...",
  "ssl_cert_pull_last_status": "ok"
}
```

The `output_retention` object is returned parsed; on PATCH you can send the same shape (the server JSON-encodes it for storage).

### PATCH /server/settings

Partial update — include only the keys you want to change. Unset fields stay at their current value.

```bash
# Toggle allow_signup
curl -X PATCH https://app.vitriol.rocks/api/v1/server/settings \
  -H "Authorization: Bearer vit_..." \
  -H "Content-Type: application/json" \
  -d '{"allow_signup": true, "signup_default_role": "pending"}'

# Change the default max upload size to 500 MB
curl -X PATCH ... -d '{"max_file_size_bytes": 524288000}'
```

#### Master enable toggles

These pause integrations without clearing credentials:

```bash
# Disable password sign-in entirely (super admin still exempted)
curl -X PATCH ... -d '{"password_signin_enabled": false}'

# Pause SMTP
curl -X PATCH ... -d '{"smtp_enabled": false}'

# Hide Google sign-in button without clearing client_id/secret
curl -X PATCH ... -d '{"oauth_google_enabled": false}'

# Same for GitHub
curl -X PATCH ... -d '{"oauth_github_enabled": false}'
```

#### Saved-secret fields

Secret fields (`smtp_password`, `oauth_google_client_secret`, `oauth_github_client_secret`, `ssl_cert_pull_webhook_secret`, `ssl_cert_pull_webhook_header_value`) follow the saved-secret convention:

- Omit the field → keep existing value
- Set to non-empty string → replace
- Set to empty string `""` → clear

The GET response's `*_set` booleans tell you whether the column currently has a value.

#### Disabled formats

The three-tier disabled-format columns are JSON arrays of extensions (with leading dots):

```json
{
  "disabled_input_formats": [".pdf"],
  "disabled_output_formats": [".exe"],
  "disabled_admin_input_formats": [],
  "disabled_admin_output_formats": [".py"],
  "disabled_user_input_formats": [],
  "disabled_user_output_formats": [".exe", ".py"]
}
```

PATCH replaces the whole array per field — to add a format, GET the current value, append, PATCH.

#### Output retention

```json
{
  "output_retention": {
    "super_admin": {"max_files": 0, "max_age": 0, "age_unit": "days", "delete_on_download": false},
    "admin":       {"max_files": 100, "max_age": 7, "age_unit": "days", "delete_on_download": false},
    "user":        {"max_files": 20, "max_age": 24, "age_unit": "hours", "delete_on_download": true}
  }
}
```

`age_unit` is `minutes`, `hours`, or `days`. `0` for `max_files` or `max_age` disables that bound.

#### Storage backend

```json
// Save the S3 config (does NOT activate — that's a separate action).
{
  "s3_endpoint_url": "https://minio.example.com",
  "s3_bucket": "vitriol-prod",
  "s3_region": "us-east-1",
  "s3_access_key": "AKIA...",
  "s3_secret_key": "wJalrXUt...",     // write-only — never returned by GET
  "s3_path_prefix": "vitriol/",
  "s3_force_path_style": true
}

// Activate (or revert) — done as a separate PATCH so it's a deliberate flip.
// The UI requires a typed-phrase confirmation before sending this.
{ "storage_backend": "s3" }      // flip on
{ "storage_backend": "local" }   // flip off
```

PATCH always invalidates the cached backend so the next conversion picks up the new config without a restart. The empty string in `s3_secret_key` clears the saved value; `null` (or omitting it) leaves it alone.

GET surfaces an `s3_secret_key_set` boolean instead of the cleartext value (same pattern as SMTP / OAuth secrets). The `s3_last_test_at` / `s3_last_test_ok` columns let the UI show a sticky "last test result" pill.

#### Performance

```json
{
  "max_concurrent_conversions": 6,     // 1..16, clamped at the route
  "streaming_safety_divisor": 3        // 2..8, clamped
}
```

`max_concurrent_conversions` requires a restart (`ThreadPoolExecutor` isn't resizable in the stdlib). `streaming_safety_divisor` is pushed into the engine via `app.core.config.set_safety_divisor()` immediately — next conversion sees the new value.

## Test endpoints

### SMTP

```http
POST /api/v1/server/test-email
Content-Type: application/json

{ "to": "[email protected]" }
```

Sends one test email through the current SMTP settings. `to` is optional — falls back to `smtp_from` if blank.

On failure returns `502 SMTP delivery failed (<ExceptionClass>): <message>` with the underlying exception class — handy for distinguishing 535 (bad credentials) from 421 (rate-limited) from timeout (network).

Stamps `smtp_last_test_at` and `smtp_last_test_ok` on the settings row regardless of outcome.

### S3 storage

```http
POST /api/v1/server/test-s3
```

Runs `head_bucket` against the saved S3 credentials. Returns 200 with `{"message": "S3 connection ok."}` on success or 502 with the underlying boto3 error on failure. Stamps `s3_last_test_at` / `s3_last_test_ok` on the settings row regardless of outcome.

Required before the **Activate S3** button unlocks — the UI gates activation on `s3_last_test_ok=true`. Backend gates the test on having bucket + access key + saved secret.

Cache-invalidates the active storage backend so the next conversion picks up freshly-saved config without a restart.

### Discord (legacy)

```http
POST /api/v1/server/test-discord
```

Tests the legacy singleton `discord_webhook_url` field. For new installs, use the per-channel test under [Reference-API-Integrations](Reference-API-Integrations) instead — Discord is now one channel kind among 8, managed via the multi-channel API.

## Server secret key

The encryption key for at-rest secrets (SMTP password, OAuth client secrets, OIDC secrets, etc.).

### Reveal

```http
GET /api/v1/server/secret-key
```

```json
{ "secret_key": "K7s9pQ2v..." }
```

Returns the current resolved key. Useful when copying to an env var or another deployment.

⚠ Treat this response like a root password. Don't log it, don't share it.

### Rotate

```http
POST /api/v1/server/secret-key/rotate
```

Generates a new key safely:

1. Decrypts every encrypted column with the old key (in memory)
2. Mints a fresh key
3. Re-encrypts every secret with the new key
4. Persists the new key to file + DB
5. Restarts the container

All active sessions are invalidated — everyone signs in again on next request.

Refuses to run if any encrypted column can't be decrypted with the current key (defensive — would otherwise corrupt those secrets). The error response names which field is broken.

## Settings export / import

Backup, version-control, or migrate config across instances.

### Export

```http
POST /api/v1/server/export
Content-Type: application/json

{ "password": null }    # or a passphrase to encrypt the file
```

Returns the full settings envelope as JSON:

```json
{
  "format": "vitriol-settings-v1",
  "exported_at": "...",
  "exported_by": "MasterLocke",
  "vitriol_version": "1.1.1",
  "hash": "sha256:...",
  "payload": { ... }
}
```

With a password, the format flips to `vitriol-settings-v1-encrypted`:

```json
{
  "format": "vitriol-settings-v1-encrypted",
  "kdf": {"algorithm": "pbkdf2-sha256", "salt": "...", "iterations": 200000},
  "hash": "sha256:...",
  "payload_encrypted": "<base64 fernet blob>"
}
```

The `hash` is over the canonical-JSON payload — Import verifies it to detect tampering.

### Import

Two-step: validate, then apply.

```http
POST /api/v1/server/import
Content-Type: application/json

{
  "envelope": { ... the full export object ... },
  "password": "...",     // required if envelope is encrypted
  "confirm": false       // first call: returns a summary
}
```

`confirm: false` returns:

```json
{
  "summary": {
    "public_base_url": "...",
    "allow_signup": true,
    "smtp_host": "...",
    "oidc_provider_count": 2,
    "oidc_slugs": ["authentik", "google-workspace"],
    "custom_role_count": 1,
    "custom_role_names": ["Beta Tester"]
  }
}
```

`confirm: true` applies the settings. Existing OIDC providers / custom roles / notification channels with matching slugs/names are **replaced**; others left alone.

⚠ Imported encrypted secrets are encrypted with the *source instance's* SECRET_KEY. If the importing instance has a different key, secrets won't decrypt — re-paste them after import.

## Other server actions

### Restart

```http
POST /api/v1/server/restart
```

Sends `SIGTERM` to the uvicorn process; the orchestrator restarts the container. Requires `restart_server` capability.

### SSL cert pull (manual trigger)

```http
POST /api/v1/server/refresh-certs
```

Triggers the cert-pull flow (webhook or script mode, depending on `ssl_cert_pull_mode`) and writes the resulting PEM files into `/data/certs/`. See [Operator → SSL cert pull](Operator-SSL-Cert-Pull) for setup.

Returns `{"message": "Cert pull succeeded."}` on success or 502 with the underlying error on failure.

## Healthcheck (public)

```http
GET /api/v1/health
```

```json
{ "status": "ok", "version": "1.1.1" }
```

No auth required. Used by Docker healthcheck + external monitors.

## Next

→ **[Database providers API](Reference-API-Database)** or **[OIDC providers + Notification channels](Reference-API-Integrations)**
