# Output retention

Controls how long converted output files stay on disk in `/data/outputs/` before being cleaned up. Per-role policy — super admins can keep files forever, users get a tighter cap by default.

## Why it matters

Conversion outputs are stored on the volume. Without a cleanup policy, the volume grows unboundedly. Vitriol's cleanup task runs every 30 minutes and applies the per-role policy below to keep things tidy.

The cleanup deletes the **file on disk**. The job row in the database stays — useful for audit purposes — but the file disappears from the Files tab.

## The retention table

**Server settings → Output retention (per role)**.

<!-- SCREENSHOT: /admin/server with Output retention section expanded, showing the three-row table (Super admin / Admin / User). -->

Each row has four columns:

| Column | What it does | `0` means |
|---|---|---|
| **Max files** | Keep at most N most-recent done files per user in this role | unlimited count |
| **Max age** | Delete files older than this | no time-based cleanup |
| **Unit** | minutes / hours / days for the Max age value | (n/a) |
| **Delete on download** | Remove the file from disk right after a successful download | (n/a) |

The two limits compose: a file is deleted if **either** its age exceeds Max age **or** its position (sorted newest-first) is beyond Max files.

## Default policy

| Role | Max files | Max age | Delete on download |
|---|---|---|---|
| Super admin | 0 (unlimited) | 0 (never) | off |
| Admin | 0 (unlimited) | 30 days | off |
| User | 20 | 24 hours | off |

Super admin keeps everything forever. Admin keeps everything but for max 30 days. Regular user keeps their 20 most-recent files but only for 24 hours.

## Tightening for stricter retention

Example: ephemeral-only conversions where output disappears the moment the user grabs it.

| Role | Max files | Max age | Delete on download |
|---|---|---|---|
| Super admin | 100 | 30 days | ✓ |
| Admin | 50 | 7 days | ✓ |
| User | 5 | 1 hours | ✓ |

With **Delete on download** on, the file vanishes from disk the instant the user clicks download (the response stream completes, then the file is unlinked). The age/count limits still apply as a backstop for files that were never downloaded.

## Loosening for archive-style use

Example: small team using Vitriol as a persistent file converter, expects to find old outputs months later.

| Role | Max files | Max age | Delete on download |
|---|---|---|---|
| Super admin | 0 | 0 | off |
| Admin | 0 | 0 | off |
| User | 0 | 90 days | off |

Super admin + admin keep everything forever. Users keep everything for 90 days.

## How the sweep runs

Every 30 minutes, the cleanup task:

1. Loads the retention policy
2. For each role:
   - Lists all done jobs owned by users in that role, sorted by finish time
   - Age sweep: deletes files where `now - finished_at > max_age` (skipped if max_age = 0)
   - Count sweep: keeps the `max_files` newest, deletes the rest (skipped if max_files = 0)
3. Logs `cleanup: aged=N count-pruned=M` if anything was deleted

Files already deleted (e.g. by a previous "Delete on download" event) are skipped silently.

The cleanup runs as a background task in the FastAPI lifespan — same process as the rest of the app, no separate cron needed.

## Viewing what's retained

End users see their current files in the **Files** tab (`/files`). Each row shows:

- Filename
- Source extension → destination extension
- Size
- Finish time
- Download / Delete buttons

Files that have been cleaned up by retention don't appear here even if the job row still exists in the database. This is intentional — the Files tab is "what's currently retrievable," not full job history.

## Capacity planning

Watch your `/data/outputs/` size. A back-of-the-envelope:

- Average conversion output ≈ 1–10 MB depending on what users feed it
- 100 active users at 50 conversions/day each = 5000 files/day = 5–50 GB/day at the high end

If your volume is 100 GB and you do nothing about retention, you'll fill up in a couple weeks. Pick limits that align with how much storage you've committed.

## Disabling retention entirely

Set all Max files and Max age values to 0 across all roles. The cleanup task still runs but never deletes anything. Files accumulate forever. Suitable only when you have a separate volume-level monitoring + cleanup process.

## Troubleshooting

**Files I expected gone are still there** — check that the cleanup task is running. Logs should show a `cleanup:` line every 30 min. If they're missing, the lifespan task crashed; restart the container.

**Files I expected to keep are missing** — the policy applied. Check the per-role row in the retention table; if the values are tighter than you intended, loosen and Save.

**Disk filling up despite policy** — either you have very high churn (more incoming than outgoing — increase Max age + Max files), the cleanup task is failing silently (check logs for stack traces), or there are files in `/data/outputs/` that aren't tied to any job row (shouldn't happen but possible after a partial DB restore). The last case isn't automatically cleaned; you'd need to `rm` them manually with a script that compares filenames to job rows.

## Next

→ **[Disabled formats](Operator-Disabled-Formats.md)** or **[Settings export & import](Operator-Settings-Export-Import.md)**
