# Files tab

Your conversion history with one-click re-download. Visible to anyone with the `view_own_files` capability (which is everyone in the default user role and above).

## Opening it

Top nav → **Files**.

<!-- SCREENSHOT: Top nav bar with the Files link highlighted. -->

## What's in there

A list of every conversion output you've produced that's still on disk.

<!-- SCREENSHOT: The Files page (/files) showing the table with columns: source filename, source ext, dest ext, size, when, actions. -->

Columns:

| Column | What it shows |
|---|---|
| **Filename** | The original source filename |
| **Source → Dest** | The conversion direction (e.g. `.pdf → .png`) |
| **Size** | Output file size |
| **When** | Finished timestamp, relative ("3 hours ago") |
| **Actions** | Download / Re-transmute / Delete buttons |

Files that have been cleaned up by retention don't appear here — see [Output retention](Operator-Output-Retention.md) for the policy.

## Actions

### Download

Re-download a previously-converted file. Same content as if you'd downloaded from the playlist row right after conversion. Useful when:
- You forgot to download earlier and the playlist is gone
- You want a fresh copy without re-uploading + re-converting

### Re-transmute

Reopens the conversion in the main playlist with the source file pre-staged. You can:
- Pick a different target format
- Toggle Stone on/off
- Set or change the Stone password
- Run again

The original is still on the server's upload staging, so no re-upload needed — saves time on large files.

<!-- SCREENSHOT: Files tab with the Re-transmute button highlighted, showing a tooltip "Re-convert with a different target format". -->

### Delete

Removes the output file from disk immediately. Frees retention quota. Doesn't delete the job row in the DB (kept for audit), just the file content.

Once deleted, the row disappears from this Files tab (Files = "what's currently retrievable").

There's no undo. The source file might still be on the server's staging area (depending on retention), so you can re-convert if you have the original locally.

## Search & filter

Search box at the top filters by source filename substring (case-insensitive). For more complex filtering, sort by column header (click to toggle ascending/descending).

## Bulk actions

Like the main playlist, the Files tab is currently single-row. For bulk download/delete, use the API:

```bash
# List your files
curl https://app.vitriol.rocks/api/v1/files \
  -H "Authorization: Bearer <your-api-key>"

# Download a specific job's output
curl -O https://app.vitriol.rocks/api/v1/jobs/<job_id>/result \
  -H "Authorization: Bearer <your-api-key>"

# Delete a file
curl -X DELETE https://app.vitriol.rocks/api/v1/files/<job_id> \
  -H "Authorization: Bearer <your-api-key>"
```

## Admin view

Admins with the `view_others_files` capability see **everyone's** files, not just their own. The table includes an extra **Owner** column.

<!-- SCREENSHOT: Files tab as an admin would see it, with the Owner column showing different usernames. -->

The `is_own` flag on each row determines whether the user sees Owner as themselves ("you") or another username.

Admins can:
- Download others' files if they have `download_others_files` capability
- Delete others' files if they have `delete_others_files` capability

For regular users, these capabilities are off — you only see and act on your own files.

## Storage location

Files live in `/data/outputs/` on the server. The filename uses a unique token, so you won't see the human-readable name on disk — it's stored in the DB as a separate `dst_filename` column.

Users don't need to know any of this. The Files tab is the user-facing view; the on-disk filename is internal.

## Why files disappear

The cleanup task ([Output retention](Operator-Output-Retention.md)) runs every 30 minutes and deletes files according to the per-role policy. Default for users:
- Max 20 files (oldest get pruned)
- Max 24-hour age (older than that gets deleted)

If you need long-term storage of converted files, download them locally — Vitriol isn't a cloud storage service.

## Profile / data export

There's no "download all my files" button currently. For end-of-account cleanup or migration:

1. Files tab → download each file individually
2. Or hit `/api/v1/files` and iterate via curl
3. Or use the API key + a shell loop

Future versions may add a "download everything as zip" action.

## Next

→ **[Profile settings](User-Profile.md)** or **[API keys & the CLI](User-API-Keys-CLI.md)**
