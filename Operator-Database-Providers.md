# Database providers & migration

Switch Vitriol's backing database to PostgreSQL, MySQL, MariaDB, SQL Server, or a different SQLite file — without leaving the admin UI. Includes row-by-row data migration that keeps the source DB online throughout, and one-click SQLite snapshots for backup/export.

## Why it matters

The default SQLite-at-`/data/vitriol.db` works perfectly fine for the typical self-hosted install. It stops working well when:

- You've grown past a handful of concurrent users and want true concurrent writes
- You need point-in-time replication, hot backups, or read replicas
- You're consolidating onto a managed Postgres your ops team already runs
- You want to test Vitriol against a different DB shape before committing

This section lets you describe a target, test it, prepare it (create database + initialize schema), optionally copy your live data over, and then promote it as the next-boot target — all reversibly.

## Where it lives

**Server settings → Database providers**.

<!-- SCREENSHOT: /admin/server with Database providers section expanded, empty state. -->

The section is a table of saved provider rows with a "+ Add provider" button and a one-click "Snapshot current DB" button.

## Key idea: saving a row does NOT switch the database

Adding a provider stores metadata only. The live DB keeps serving every request through every step until you explicitly click **Set as active** AND **Restart server**. Until then, you can:

- Delete the provider row → no consequence
- Run migration into it → no consequence (source DB is read-only during copy)
- Set as active but not restart → no consequence (next boot reads from the active-db file; if it's unreachable, falls back to the original DB)

That's a lot of safety nets. They exist because switching databases is the kind of change that's invisibly easy to get wrong, and the cost of getting it wrong is "the admin UI is unreachable."

## End-to-end flow

### Step 1 — Add provider

Click **+ Add provider**, fill in the template fields, Save:

| Field | Required for | Notes |
|---|---|---|
| **Display name** | all | Free-form, shown in the table |
| **Slug** | all | URL-safe identifier; immutable once saved |
| **Kind** | all | PostgreSQL / MySQL / MariaDB / SQL Server / SQLite |
| **Host, port, user, db_name** | all except SQLite | Standard connection details |
| **Password** | all except SQLite | Encrypted at rest with the server secret key |
| **sslmode** | Postgres only | `disable` / `prefer` / `require` / `verify-ca` / `verify-full` |
| **File path** | SQLite only | Relative paths land under `/data/` |

<!-- SCREENSHOT: Provider edit dialog filled in for a Postgres target. -->

### Step 2 — Test connection

Opens a SQLAlchemy connection to the target and runs `SELECT 1`. Stamps `last_test_ok` on the row. The next action buttons (Create blank DB, Initialize schema, Migrate, Set as active) need this to pass before they're useful.

Common failures:

- **Connection refused** — wrong host/port, firewall, target not running
- **Authentication failed** — wrong credentials, user not allowed from this host
- **Database does not exist** — covered by the next step, ignore this for now
- **SSL required** — set sslmode (Postgres) or add `ssl=true` to extra_args

### Step 3 — Create blank DB

Issues `CREATE DATABASE` against the **server-level** database (`postgres` on Postgres, `mysql` on MySQL/MariaDB, `master` on SQL Server) using the saved credentials. Idempotent — returns 200 if the database already exists.

For SQLite, this just opens the file (which creates it if missing).

The credential you saved must have CREATE DATABASE privilege on the server. If you don't want to grant that, create the database manually with your DBA tools and skip this step — the next step (Initialize schema) doesn't need it.

### Step 4 — Initialize schema

Connects to the target database and runs `Base.metadata.create_all`. Produces every Vitriol table (users, jobs, audit_log, server_settings, etc.) with no rows. Stamps `last_init_at` on the row.

This is what "an empty Vitriol DB at the target" means. After this step, you could `DATABASE_URL`-restart onto the target and you'd have a fresh install with the super admin recreated from env vars.

### Step 5 (optional but recommended) — Try migrate

Click **Try migrate** in the provider's edit dialog. Confirms:

> Copy every row from the running database into this target? The source stays online and read-only access is the only thing happening on it. This can take several minutes on a large DB. Target must be empty.

Click yes. A progress dialog opens immediately and polls `/migrate/status` every 2 seconds:

<!-- SCREENSHOT: Migration progress dialog mid-run with progress bar + per-table breakdown. -->

What it does:

1. Verifies the target is empty (refuses if any table has rows — clean message tells you which)
2. Estimates total rows so the progress bar is meaningful
3. Walks `Base.metadata.sorted_tables` in foreign-key-dependency order (parents before children)
4. For each table: streams rows from the source in 1000-row batches, inserts into target
5. Postgres: temporarily sets `session_replication_role = replica` so FK checks don't reject mid-batch; resets after
6. Stamps the provider row with `last_migrate_at` + status

You can dismiss the dialog while the worker runs — it keeps going in the background. Re-opening the dialog re-attaches to the same status feed.

**Important:** the source DB stays online throughout. Only read-only `SELECT` queries hit it during migration, so the live app keeps serving conversions / sign-ins / everything else. The only thing you should NOT do during migration is click "Restart server" — you'd boot onto a half-populated target.

### Step 6 — Set as active

Click **Set as active** in the provider's edit dialog. Opens a prompt requiring you to type `set active` exactly. Confirming:

1. Writes the resolved URL (with secret) to `/data/active_db.url`
2. Flips `is_active=true` on the provider row, clears it on every other row
3. Audit-logs the action

A **Pending switch** banner appears at the top of the section:

<!-- SCREENSHOT: Pending switch banner showing redacted target URL + Restart server / Cancel pending buttons. -->

The live DB is still the old one — the new URL is just queued for next boot.

### Step 7 — Restart server

Click **Restart server** on the banner. Confirms, then hits `/server/restart`. The container exits and the orchestrator (docker / Coolify / Kubernetes) brings it back up.

On boot, `web/db.py`:

1. Reads `/data/active_db.url`
2. Probes it with `SELECT 1`
3. If reachable → app starts on the new DB
4. If unreachable → logs the failure loudly + falls back to `DATABASE_URL` / SQLite default

The fallback is the key safety guarantee: a misconfigured target never locks you out. You see the old DB on next boot, the banner is still there, and you can either click Cancel pending or fix the target and Restart again.

## Reverting

### Before restart

Click **Cancel pending** on the banner. Deletes `/data/active_db.url` and clears the `is_active` flag. Next restart goes back to `DATABASE_URL` / SQLite default.

### After restart, want the original DB back

The original DB was never written to during the switch — it's a frozen snapshot of pre-switch state. To return:

1. Click Cancel pending (if a switch is queued)
2. Restart server
3. App boots on the original DB. Done.

### After running on the new DB for a while, want the original DB back WITH the new data

The original DB is now stale. You need to copy current state out:

1. Add a provider pointing at the original DB (or use **Snapshot current DB** for a one-click SQLite copy)
2. Initialize schema on it (drop + recreate if it already had data — the migrate step refuses non-empty targets)
3. Try migrate (current DB → original-shape target)
4. Set as active → Restart

This is the same flow as the initial switch but in reverse. The DB Providers section doesn't care about direction.

## Snapshot current DB

The **Snapshot current DB** button at the bottom of the section is a one-click backup:

1. Auto-creates a SQLite provider with slug `snapshot-<UTC-timestamp>` pointed at `/data/vitriol-snapshot-<timestamp>.db`
2. Initializes the Vitriol schema on the new SQLite file
3. Kicks off a migration from the running DB into it
4. Stops short of setting it active

After it completes you have a single-file portable backup. Three useful things to do with it:

- **Keep as a periodic backup** — `scp` it off the host, archive, restore-as-needed
- **Use as a rollback point** — if you've been running on Postgres for a month and suddenly need to go back to SQLite, this is your data-preserving rollback
- **Promote as the active DB** — Edit the snapshot row → Set as active → Restart. The original Postgres / whatever is now the frozen snapshot; the SQLite file is live.

The snapshot is rejected (with HTTP 409) if a migration is already running — only one worker at a time per process.

<!-- SCREENSHOT: Snapshot button at the bottom of the DB Providers section. -->

## What gets migrated

Everything in `Base.metadata.sorted_tables`:

- `users` (including super admin, password hashes, custom-role assignments, per-user overrides)
- `custom_roles`
- `api_keys`
- `oauth_identities`, `oidc_providers`, `notification_channels`
- `email_verification_tokens`, `password_reset_tokens`, `sessions`, `approval_requests`
- `jobs` (including all `src_path` / `dst_path` URIs)
- `conversion_counters`
- `server_settings` (singleton row)
- `audit_log`
- `db_providers` (yes — the table that describes targets gets copied too)

That last one is intentional — after migration, your provider rows + active flag travel with you. If you're moving from SQLite to Postgres, the new Postgres has the SQLite provider row, so reverting is one click away.

## What does NOT get migrated

- **Files on disk** — `/data/uploads/`, `/data/outputs/`, `/data/certs/`, the SQLite WAL sidecar, the secret-key file. These live on the volume, not in the DB. If you're switching hosts/volumes you have to copy those separately.
- **`/data/active_db.url`** — written by Set as active, not by migrate. Otherwise migration would create a loop (writing the target's URL onto the target itself).

## Encrypted-at-rest fields after migration

Every `*_enc` column survives the migration as-is. The values are Fernet-encrypted with the **server's** secret key, which lives at `/data/.secret_key` and is not in the database. So:

- **Moving DBs on the same host** (e.g. SQLite → local Postgres) — no action needed. Secret key file is still at `/data/.secret_key`, all encrypted columns decrypt correctly.
- **Moving DBs to a different host** — you must also copy `/data/.secret_key` to the new host, or all encrypted fields become unreadable. The app shows clear errors on encrypted fields after key mismatch — it never silently corrupts them, but they're effectively gone.

If you forgot to copy the secret key and only realize after migration: copy the original `/data/.secret_key` over, restart. Everything decrypts again.

## Troubleshooting

**"Target has existing rows in: users (5), audit_log (12)"** — the target isn't empty, migrate refuses. To re-migrate: drop and recreate the database (Step 3 — Create blank DB is idempotent, but doesn't drop) or use a different provider pointing at a fresh database. Faster path: SQL `DROP DATABASE foo; CREATE DATABASE foo;` then click Initialize schema → Try migrate again.

**Migration stuck at X% for minutes** — large table. The progress bar's `current: <table>` shows which table is running. Big jobs (mostly the `jobs` table for high-volume installs) can sit at a given % for a while while a single table copies.

**"A migration is already running"** — only one migration at a time per process. Wait for it to finish, then retry.

**"Set as active" stays disabled** — you need both `last_test_ok=true` AND `last_init_at` populated. Test the connection, then Initialize schema, in that order.

**Restart but app comes back on the old DB** — check the boot logs. You'll see one of:

- `Using active_db.url override: <redacted-url>` — target is reachable, you're on the new DB. Refresh the page; the active provider badge should show.
- `active_db.url target unreachable (X: Y); falling back to ...` — target failed the probe. Read the error message; common causes are: target host firewall, wrong credentials (changed since save?), target DB doesn't exist (did you skip Create blank DB?).

**Migration ran but the new DB has fewer rows than the old one** — check the progress dialog's final state for per-table breakdown. Tables not present on the target are skipped silently (logged as a warning). This would only happen if you initialized schema against an older Vitriol version on the target — re-init.

**Encrypted fields corrupt after restart on new DB** — secret-key mismatch. The new host doesn't have `/data/.secret_key` from the old host. Copy it over and restart.

## Performance & timing

Rough copy speeds (single-host, SSD-backed):

| Source size | Time |
|---|---|
| ~10 MB | seconds |
| ~100 MB | tens of seconds |
| ~1 GB | a couple minutes |
| ~10 GB | 15+ minutes |

Bottleneck is usually the target DB's write throughput, not the source reads. Postgres on the same host is fastest; remote Postgres with high latency is slowest. Plan accordingly.

## Next

→ **[Settings export & import](Operator-Settings-Export-Import)** or **[Storage backend](Operator-Storage)**
