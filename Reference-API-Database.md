# API reference: Database providers

Operator-defined alternative database targets (PostgreSQL, MySQL, MariaDB, SQL Server, SQLite). Test, prepare, copy data into, and promote a new DB — all from API calls. See [Operator → Database providers](Operator-Database-Providers) for the end-to-end walkthrough; this page is the endpoint reference.

All endpoints require super-admin.

## Provider CRUD

### List

```http
GET /api/v1/server/db-providers
```

```json
[
  {
    "id": 1,
    "slug": "prod-postgres",
    "display_name": "Production Postgres",
    "kind": "postgres",
    "config": {
      "host": "db.internal",
      "port": 5432,
      "user": "vitriol",
      "db_name": "vitriol",
      "sslmode": "require"
    },
    "secret_set": true,
    "last_test_at": "2026-05-01T12:34:56Z",
    "last_test_ok": true,
    "last_init_at": "2026-05-01T12:35:10Z",
    "is_active": false,
    "last_migrate_at": "2026-05-01T12:38:22Z",
    "last_migrate_status": "ok",
    "created_at": "2026-04-30T08:00:00Z"
  }
]
```

`config` is kind-specific. See the table below.

| Kind | `config` shape | Notes |
|---|---|---|
| `postgres` | `host, port, user, db_name, sslmode` | sslmode: `disable / prefer / require / verify-ca / verify-full`. Port defaults to 5432. |
| `mysql` | `host, port, user, db_name` | Port defaults to 3306. |
| `mariadb` | `host, port, user, db_name` | Same shape as mysql. |
| `mssql` | `host, port, user, db_name` | Port defaults to 1433. |
| `sqlite` | `db_path` | Relative paths land under `/data/`; absolute paths used as-is. |

`extra_args` is also accepted on any kind — an object whose key/value pairs are appended as query-string parameters on the SQLAlchemy URL.

### Create

```http
POST /api/v1/server/db-providers
Content-Type: application/json

{
  "slug": "prod-postgres",
  "display_name": "Production Postgres",
  "kind": "postgres",
  "config": {
    "host": "db.internal",
    "port": 5432,
    "user": "vitriol",
    "db_name": "vitriol",
    "sslmode": "require"
  },
  "secret": "the-password"
}
```

Slug is immutable once saved (so file-based references like `is_active` flags stay stable). 409 if the slug already exists.

`secret` is write-only and stored Fernet-encrypted with the server secret key.

### Update

```http
PATCH /api/v1/server/db-providers/{id}

{
  "display_name": "Production Postgres (replica)",
  "config": { "host": "db-replica.internal" }
}
```

`config` is fully replaced when present — to change one field, send the full object. `secret`: `null` (omitted) leaves it alone, `""` clears it, non-empty string replaces it.

### Delete

```http
DELETE /api/v1/server/db-providers/{id}
```

If the row was the active target (`is_active=true`), the `/data/active_db.url` flag file is *not* automatically deleted by the row deletion — call `POST /active/clear` to clear the pending switch before deleting if you also want to cancel the queued boot.

## Connection lifecycle

Each of these operates on one provider row. All four log to the audit table.

### Test connection

```http
POST /api/v1/server/db-providers/{id}/test
```

Opens a SQLAlchemy connection and runs `SELECT 1`. Stamps `last_test_at` / `last_test_ok`. Returns 200 with the updated provider on success; **400** with the exception class + message on failure (e.g. `OperationalError: connection refused`).

Required before `set-active` is allowed — the route refuses with 400 *"Test the connection first."* until `last_test_ok=true`.

### Create blank database

```http
POST /api/v1/server/db-providers/{id}/create-db
```

Issues `CREATE DATABASE` against the **server-level** database (`postgres` / `mysql` / `master`) using the saved credentials. Idempotent — returns 200 even if the database already exists (audit metadata records `"note": "already exists"`).

SQLite: opens + closes the file so it materializes on disk.

The saved credentials must have CREATE DATABASE privilege. If the operator chooses to create the database manually with their DBA tools, skip this and go straight to `initialize-schema`.

Invalid `db_name` values (anything outside `[A-Za-z0-9_-]`) are rejected with 400 — `CREATE DATABASE` doesn't accept bind parameters so we whitelist the identifier shape.

### Initialize schema

```http
POST /api/v1/server/db-providers/{id}/initialize-schema
```

Connects to the target database and runs `Base.metadata.create_all`. Produces every Vitriol table empty. Stamps `last_init_at`.

Required before `set-active` and `migrate` — both refuse with 400 *"Initialize the schema on the target first."* until `last_init_at` is set.

### Set as active

```http
POST /api/v1/server/db-providers/{id}/set-active
```

1. Refuses with 400 if `last_test_ok` is falsy or `last_init_at` is null.
2. Builds the resolved URL (including secret) from the provider's `config + secret`.
3. Sets `is_active=false` on every other row (atomic in a single UPDATE), `is_active=true` on this one.
4. Writes the resolved URL to `/data/active_db.url`.
5. Audit-logs `db_provider_set_active` with the slug + kind.

**No effect until the operator restarts the server.** On reboot, `web/db.py` reads the file. If the target is unreachable, the boot falls back to `DATABASE_URL` / SQLite and logs loudly — the operator is never locked out by a misconfigured target.

The UI gates this with a typed-phrase confirmation (`set active`). The API has no such gate — caller is responsible for the human-in-the-loop step. A future revision could add `?confirm=set+active` to mirror the UI.

### Active-state inspection

```http
GET /api/v1/server/db-providers/active/state
```

```json
{
  "pending": true,
  "target_redacted": "postgresql+psycopg2://vitriol:***@db.internal:5432/vitriol",
  "active_provider_id": 1,
  "active_provider_name": "Production Postgres"
}
```

Used by the UI to render the *"Pending switch — restart to apply"* banner. The password is redacted to `***` for display.

### Clear pending switch

```http
POST /api/v1/server/db-providers/active/clear
```

Deletes `/data/active_db.url` (if present) and clears `is_active` on every row. Always returns 200; safe to call even when there's no pending switch.

Reversible cleanup path — the original DB stays running, so cancelling a pending switch is zero-consequence as long as you do it before the restart.

## Migration

The migration worker copies every row from the **currently running** DB into the target. Source is read-only throughout. Only one migration runs per process at a time.

### Start

```http
POST /api/v1/server/db-providers/{id}/migrate
```

Returns immediately with the initial status (state=`running`) and spawns a background thread. Refuses with:

- **400** if `last_test_ok` is falsy or `last_init_at` is null
- **400** with details listing tables-with-rows if the target isn't empty
- **409** if another migration is already running on this process

```json
{
  "state": "running",
  "provider_id": 1,
  "started_at": "2026-05-01T12:38:00Z",
  "finished_at": null,
  "current_table": null,
  "tables_done": 0,
  "tables_total": 0,
  "rows_copied": 0,
  "rows_total": 0,
  "percent": 0.0,
  "per_table": {},
  "error": null
}
```

### Status (poll)

```http
GET /api/v1/server/db-providers/migrate/status
```

Returns the same singleton state across all callers — there's only one migration at a time per process. Poll every ~2 s while a migration is in flight:

```json
{
  "state": "running",
  "provider_id": 1,
  "started_at": "2026-05-01T12:38:00Z",
  "finished_at": null,
  "current_table": "jobs",
  "tables_done": 14,
  "tables_total": 18,
  "rows_copied": 48230,
  "rows_total": 62100,
  "percent": 77.66,
  "per_table": {
    "users": {"copied": 12, "total": 12},
    "custom_roles": {"copied": 3, "total": 3},
    "jobs": {"copied": 47800, "total": 61500},
    "audit_log": {"copied": 415, "total": 600}
  },
  "error": null
}
```

States:

- `idle` — no migration has run since process start
- `running` — worker active; keep polling
- `done` — successfully copied every row; `finished_at` set
- `failed` — error path; `error` field has the exception class + message

On completion the provider row's `last_migrate_at` + `last_migrate_status` are stamped so the badge survives a page reload (and survives the next poll returning `state=idle` once a fresh migration is started).

### What gets copied

Everything in `Base.metadata.sorted_tables` — every Vitriol table, walked in foreign-key-dependency order (parents → children) so FK constraints hold during insert. Postgres: `session_replication_role = replica` is set for the transaction so partial-batch FK checks don't reject mid-copy; SQLite doesn't enforce FKs by default so it's a no-op.

What does **not** get copied:

- Files on disk (`/data/uploads/`, `/data/outputs/`, `/data/certs/`)
- The server secret key (`/data/.secret_key`) — must be copied manually if you're moving hosts
- `/data/active_db.url` — set by `set-active`, never by migrate

## Snapshot

One-click SQLite backup of the running DB.

```http
POST /api/v1/server/db-providers/snapshot
```

Atomically:

1. Generates a unique slug `snapshot-<UTC-timestamp>` and a target file at `/data/vitriol-snapshot-<timestamp>.db`.
2. Creates a `DbProvider` row with kind=`sqlite` and pre-stamps `last_test_ok=true`, `last_init_at=<now>` (since both succeeded inline).
3. Runs `Base.metadata.create_all` against the new SQLite file.
4. Kicks off the migration worker pointing at the new file.

Returns the new provider row immediately; UI opens the same migration progress dialog used by `Try migrate`.

Refuses with 409 if a migration is already running. Rolls back the provider row if schema init fails (so the table stays clean).

The resulting file is a portable single-file backup you can `scp` off the host. Promote it to active by calling `set-active` on the snapshot row + restart — useful for rolling back from Postgres to SQLite while keeping recent data.

## Audit events

| `action` value | Triggered by |
|---|---|
| `db_provider_create` | `POST /db-providers` |
| `db_provider_update` | `PATCH /db-providers/{id}` |
| `db_provider_delete` | `DELETE /db-providers/{id}` |
| `db_provider_test` | `POST /{id}/test` |
| `db_provider_create_db` | `POST /{id}/create-db` |
| `db_provider_init_schema` | `POST /{id}/initialize-schema` |
| `db_provider_set_active` | `POST /{id}/set-active` |
| `db_provider_clear_active` | `POST /active/clear` |
| `db_provider_migrate_start` | `POST /{id}/migrate` |
| `db_provider_snapshot` | `POST /snapshot` |

`metadata_json` carries the relevant fields (`id`, `slug`, `kind`, error string on failures). `target_user_id` is always null — these aren't user-actions, they're operator-actions on infrastructure.

## Next

→ **[Server settings](Reference-API-Server)** or **[Operator → Database providers walkthrough](Operator-Database-Providers)**
