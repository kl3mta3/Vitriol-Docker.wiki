# Converting your first file

The hello-world flow: drag a file in, pick a target format, get the converted file back.

## What Vitriol can convert

A lot. Documents, images, audio, video, 3D models, fonts, archives, code, configuration files. The dropdown on each row is the authoritative list — if it's there, it's supported.

Some highlights:
- **Documents**: PDF ↔ DOCX, ODT, RTF, HTML, Markdown, EPUB, LaTeX, AsciiDoc, and dozens more via pandoc
- **Images**: PNG ↔ JPG ↔ WEBP ↔ AVIF ↔ HEIC ↔ JXL plus most legacy formats (TGA, PCX, BMP, etc.)
- **Audio**: WAV ↔ MP3 ↔ FLAC ↔ AIFF ↔ OGG (and Stone-encoded crossings like image↔audio)
- **Video**: MP4, MOV, MKV, WEBM via ffmpeg
- **3D models**: OBJ ↔ STL ↔ FBX ↔ PLY ↔ COLLADA via assimp
- **Archives**: ZIP ↔ 7z ↔ TAR (various compression flavors)
- **Configuration**: JSON ↔ YAML ↔ TOML ↔ XML

The conversion engine is the same one in the desktop Vitriol app, so anything documented there works here.

## The interface

After signing in, you land on `/` — the main app.

<!-- SCREENSHOT: The main app page (/) showing the top brand bar, the drop zone, an empty playlist, the bulk action buttons, and the toggles at the top right. -->

Four sections:

1. **Top bar** — Vitriol logo, Philosopher's Stone toggle, Verify Round-Trip toggle
2. **Drop zone** — big rectangle in the center. Drag files in or click to browse.
3. **Playlist** — once you add files, each one gets a row here
4. **Bulk actions** — Transmute All, Transmute Selected, Download Selected, Remove Selected, Clear Playlist

## Adding a file

Two ways:
- **Drag-and-drop** from your file explorer into the drop zone
- **Click** the drop zone to open a file picker

<!-- SCREENSHOT: The app page mid-drag, showing a file hovering over the drop zone with the dotted border highlighted. -->

Once a file is added, a row appears in the playlist:

<!-- SCREENSHOT: A playlist row showing: checkbox, filename, source extension (.png), arrow, destination dropdown (empty), Transmute button, X button. -->

The row shows:

| Element | What it is |
|---|---|
| ☑ checkbox | For bulk selection |
| **Filename** | The original file's name |
| **.png** (or whatever) | Source extension, auto-detected |
| **→** | Conversion arrow |
| **Dropdown** | Target format — pick from compatible options for this source type |
| 🔓 lock icon | Stone-mode password (only when Stone is on) |
| **Status glyph** | · idle, … running, ✓ done, ✗ failed |
| **Transmute** button | Start the conversion for just this row |
| **×** | Remove this row from the playlist |

## Picking a destination format

Click the dropdown next to the source extension. The list contains every format the engine can convert **from this source type** to.

<!-- SCREENSHOT: The destination dropdown opened, showing the available target formats for a .png source (jpg, webp, avif, heic, gif, bmp, tiff, ico, etc.). -->

If your role has any [disabled formats](Operator-Disabled-Formats.md), they're hidden from the list automatically.

## Running the conversion

Three options:

1. **Per-row Transmute button** — converts just that row
2. **Transmute Selected** button — converts every row with a ticked checkbox
3. **Transmute All** — converts every row regardless of selection

<!-- SCREENSHOT: A playlist with three rows, mid-conversion: row 1 shows status glyph ✓ (done), row 2 shows … with a progress bar filling, row 3 shows · (queued). -->

The status glyph cycles:
- **·** (idle / queued)
- **…** with a progress bar (running)
- **✓** (done)
- **✗** (failed — hover for error)

The progress bar fills as bytes process through the engine. Most conversions take 1–10 seconds; large files (multi-GB video) take longer.

## Downloading the result

When a row hits **✓ done**, the Transmute button changes to **Download**.

<!-- SCREENSHOT: A done playlist row showing the green ✓ status glyph and the Download button replacing Transmute. -->

Click it → the file downloads with the new extension and your browser's default download behavior.

Or use **Download Selected** at the bottom to grab multiple done rows as a zip.

## Re-transmute

If you want to convert the same source to a different target without re-uploading:

<!-- SCREENSHOT: A done row showing both the Download button and a smaller "↻ Re-transmute" button. -->

Click **↻ Re-transmute** → the row's destination dropdown becomes editable again. Pick a new format, click Transmute. The source file is reused from server-side staging.

## Conversion limits

Your role has a **daily conversion cap** (default: 50 for users, 500 for admins, unlimited for super admin). When you hit it:

```
429 Daily limit reached (50/50).
```

The Transmute button on every row goes amber **At daily cap**. Wait until UTC midnight (when the counter resets) or ask an admin to raise your per-user override.

## Errors

Common failure modes:

| Symptom | Cause |
|---|---|
| **✗ Failed** with "Format not supported" | The engine doesn't have a path from this source ext to this dest ext. Try a different target. |
| **✗ Failed** with "File too large" | Exceeded the server's max file size (default 100 MB). |
| **✗ Failed** with "Daily limit reached" | Hit your role's daily cap. |
| **Status stuck on …** | Engine is processing — large file or slow format. Wait it out (or click X to cancel). |
| **Row disappears mid-conversion** | Browser refresh — Vitriol persists the playlist across reloads, but a hard refresh sometimes clears in-flight rows. Re-add. |

The status glyph hover-tooltip shows the full error for failures.

## Bulk shortcuts

- **Clear Playlist** — wipes all rows (after confirming)
- **Remove Selected** — wipes just the checked ones
- **Select All** — none built-in but click the checkbox in any row's header, or use Shift-click to range-select

## What about Stone mode?

That's a richer feature with its own page → **[Philosopher's Stone mode](User-Stone-Mode.md)**.

## Where do the files go after?

Conversion outputs are stored on the server in `/data/outputs/`. Visible to you via:
- The playlist (until you refresh or remove the row)
- The Files tab — see **[Files tab](User-Files-Tab.md)**

Files get cleaned up per your role's retention policy — usually within a day or two for regular users. Download what you need, don't rely on Vitriol as long-term storage.

## Next

→ **[Philosopher's Stone mode](User-Stone-Mode.md)** or **[Files tab](User-Files-Tab.md)**
