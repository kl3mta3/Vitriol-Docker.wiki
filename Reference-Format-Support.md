# Supported file formats

What the engine can read and write. This list is generated from the format handlers — for the live list as your server sees it, hit `GET /api/v1/formats` (auth required).

## How the dropdown decides what to show

The destination-format dropdown for a given source file shows the **intersection** of:

1. What the engine can convert *from* this source extension
2. The output formats the engine can write
3. Minus the formats disabled by [the tiered Disabled formats system](Operator-Disabled-Formats.md) for the user's role

So a `.pdf` source might offer 30 target formats for an admin and 15 for a regular user (because some are user-disabled).

## Categories

### Documents (pandoc engine)

**Read**: bib, biblatex, bits, creole, csljson, dbk, djot, dokuwiki, enl, fb2, haddock, ipynb, jats, jira, man, mediawiki, muse, opml, org, ris, rst, t2t, tex, textile, tikiwiki, twiki, typ, vimwiki

**Write**: adoc, ansi, beamer, bib, biblatex, context, csljson, dbk, djot, dokuwiki, dzslides, fb2, haddock, icml, ipynb, jats, jira, man, markua, mediawiki, ms, muse, opml, org, revealjs, rst, s5, slideous, slidy, tei, tex, texi, textile, typ, xwiki, zimwiki

Plus the common ones via separate handlers:

**Documents (binary)**: pdf (read/write), docx, odt, rtf (most read+write)
**Markdown family**: md, markdown (full read+write)
**Plain text**: txt, csv, tsv

### Images

Read+write via Pillow with extensions enabled:
- Standard: jpg, jpeg, png, gif, bmp, tiff, ico, webp
- Modern: avif (via pillow-avif-plugin), heic/heif (via pillow-heif), jxl (via pillow-jxl-plugin)
- Legacy: pcx, tga, dds, ppm, pgm, pbm, xbm, xpm

Read-only:
- icns (Apple icon)
- iim (IPTC)
- spider, dcx, gbr (specialized)

### Audio

Via ffmpeg:
- Lossy: mp3, aac, ogg, opus, wma, m4a
- Lossless: wav, flac, aiff, alac, ape
- Tracker: mod, s3m, xm, it (limited support)

### Video

Via ffmpeg:
- Containers: mp4, mov, mkv, webm, avi, flv, m4v, mpg, mpeg
- Modern codecs: hevc/h265, av1 (encode requires ffmpeg build with libaom — included in the container)
- Older codecs: h264, vp9, vp8

### 3D models

Via assimp:
- Read: obj, stl, fbx, dae, gltf, glb, 3ds, ply, blend, x3d, off, ms3d, lwo, lws, b3d, ase, ifc, q3o, ndo
- Write: obj, stl, dae, gltf, glb, ply, 3mf, x

Coverage is broader for read than write — assimp imports many legacy formats but exports a smaller set.

### Fonts

Via fonttools + brotli:
- ttf ↔ otf ↔ woff ↔ woff2

### Archives

Via py7zr + zstandard + stdlib:
- zip, 7z, tar, tar.gz, tar.bz2, tar.xz, tar.zst
- gz, bz2, xz, zst (single-file compression)

### Structured data

- json ↔ yaml ↔ toml ↔ xml (via PyYAML, tomli-w, native json/xml)
- parquet ↔ csv ↔ json (via pyarrow)

### Self-compile outputs (Stone only)

Targets: `.py`, `.exe`

Inputs: anything the engine reads — produces a script/binary that emits the original when run. See [Self-compile outputs](User-Self-Compile.md).

## Format aliases recently removed

For dropdown sanity, several alias extensions were removed in favor of canonical ones. The functionality is unchanged — just one extension per format:

- `.asciidoc` → use `.adoc`
- `.latex` → use `.tex`
- `.bibtex` → use `.bib`
- `.docbook` → use `.dbk`
- `.typst` → use `.typ`
- `.wiki` → use `.mediawiki`
- `.texinfo` → use `.texi`
- `.1` / `.2` / `.3` / `.5` / `.7` / `.8` (man-page section numbers) → use `.man`
- `.bbcode` — removed entirely (pandoc has no real BBCode writer; was silently emitting ANSI escape codes under a misleading extension)

If a user has files with the old aliases, they should rename — Vitriol auto-detects the format from content where possible, but the dropdown only offers the canonical extensions.

## Querying the live list

```bash
curl https://app.vitriol.rocks/api/v1/formats \
  -H "Authorization: Bearer <api-key>"
```

Response:

```json
{
  "inputs": [".png", ".jpg", ".pdf", "..."],
  "outputs": [".png", ".jpg", ".pdf", "..."],
  "targets_for": {
    ".png": [".jpg", ".webp", ".avif", "..."],
    ".pdf": [".png", ".jpg", ".docx", "..."],
    "...": "..."
  }
}
```

`targets_for` is the per-source map the dropdown uses — what each source extension can convert *to*.

The list returned is already filtered for your role's [disabled formats](Operator-Disabled-Formats.md), so it reflects what you can actually do.

## Adding new formats (developers only)

If you're extending Vitriol with a new format handler:

1. Add a handler module under `app/format_handlers/`
2. Register read/write extensions in `app/core/router.py`
3. Add a docs blurb here for users

The engine's router is the single source of truth — both the desktop and web apps consult it.

## Stone-mode caveats

Not every read/write pair is viable in Stone mode (the byte-preserving steganography mode). Stone needs enough "capacity" in the wrapper to embed the original:

- ❌ Lossy compression with low bitrate (heavily-compressed JPG, low-bitrate MP3) — embedded bytes get destroyed by the compression
- ❌ Tiny formats (.ico, .icns) — capacity is too small
- ❌ Plain text targets (.txt, .csv) — no embedding scheme that survives editing

Stone-enabled pairs are the same UI dropdown — if Stone is on and you pick a non-viable pair, the conversion either falls back to regular conversion silently or fails with "Stone unavailable for this pair."

## Next

→ **[API endpoints quick-reference](Reference-API.md)** or **[Glossary](Reference-Glossary.md)**
