# Philosopher's Stone mode

A cross-format conversion mode that hides the original file's bytes inside the converted output. The result looks like a normal file in the target format, but the original can be recovered byte-for-byte by reversing the conversion.

## What this actually does

Standard conversion: PDF → PNG = a PNG rendering of the PDF pages. The original PDF bytes are gone.

Stone conversion: PDF → PNG (with Stone enabled) = a PNG that:
- Looks like a normal PNG when viewed
- But contains the entire original PDF embedded steganographically in the pixel data
- Reverse the conversion (PNG → PDF with Stone), and you get the exact original PDF back, byte-perfect

The conversion preserves file identity across format crossings that would normally be lossy.

## Common use cases

- **Hide payloads in mundane files** — turn a sensitive document into "just a wallpaper image" that anyone can view but only you can decode
- **Embedded archives** — pack a ZIP into an audio file for ad-hoc sharing through media-only channels
- **Tamper detection** — Stone outputs include integrity checksums; modifying the wrapper invalidates the payload

## Prerequisites

Your role must have the `use_stone` capability granted. By default:
- Super admin: granted always
- Admin: granted (configurable)
- User: granted only with per-user override or custom role

If the **Philosopher's Stone** toggle at the top of `/` is greyed out, your role doesn't have it and you need an admin to grant it.

## Turning Stone on

Top bar of the app page: check **Philosopher's Stone**.

<!-- SCREENSHOT: The top bar of /, showing the Philosopher's Stone checkbox checked and the Verify Round-Trip checkbox also visible. -->

A small **🔓 lock** icon appears on every playlist row's controls — that's the per-row password.

<!-- SCREENSHOT: A playlist row with Stone enabled showing the lock icon between the destination dropdown and the Transmute button. -->

## Optional: per-file password

Click the lock icon → a dialog opens:

<!-- SCREENSHOT: The Stone password dialog with the Password field, "Show password" checkbox, and Set/Cancel buttons. -->

If you set a password:
- Anyone trying to reverse the conversion needs the exact same password
- Without the password, the PNG looks like a normal image with no hidden payload

If you leave it blank:
- Anyone can reverse the conversion with no password
- Useful when you just want byte-preservation, not secrecy

The 🔓 icon turns into 🔒 when a password is set.

## Running a Stone conversion

Add a file, pick a target format, click Transmute. The flow is identical to a normal conversion — Vitriol picks up the Stone flag from the toggle.

Stone conversions take **longer** than normal ones (the engine has to embed the original bytes alongside performing the format conversion). A PDF → PNG that normally runs in 2 seconds might take 5–10 seconds with Stone.

The output's file size is larger too — the embedded payload adds bytes. A 2 MB PDF embedded in a PNG might produce a 4 MB PNG.

## Verify Round-Trip

Top bar of `/`: **Verify Round-Trip** checkbox (only available when Stone is on).

<!-- SCREENSHOT: The top bar showing both Philosopher's Stone AND Verify Round-Trip checked. -->

What it does:
1. Vitriol performs the Stone conversion as normal
2. Immediately reverses the conversion in-memory
3. Compares the reversed result to the original input byte-for-byte
4. If they match → conversion succeeded
5. If they differ → the row fails with "Round-trip verification failed"

Use this when correctness matters more than speed. It doubles the conversion time but guarantees you can recover the original.

## Reversing a Stone conversion

The reverse is just another Stone conversion — drop the Stone'd file in, pick the *original* format as the target.

Example:
1. Original: `secret.pdf`
2. Stone-convert PDF → PNG → `secret.png`
3. Later, drop `secret.png` in, with Stone on, pick **PDF** as target, type the password (if used)
4. Get `secret.pdf` back — bit-for-bit identical to the original

## Self-compile (.py / .exe) variant

A special Stone output: turn the original file into an **executable** that emits the original when run.

When converting *to* `.py` or `.exe` with Stone on, you get a runnable script/binary that:
- Has the original bytes embedded
- When executed, writes those bytes to a sibling file (e.g. running `secret.exe` produces `secret.pdf` next to it)

This requires the `use_self_compile` capability — see **[Self-compile outputs](User-Self-Compile.md)**.

## Format pairs that don't work with Stone

Some crossings have no viable embedding path:

- Anything → text-only formats (.txt, .csv) — too little capacity
- Text → tiny binary formats — same reason
- Lossy compression at the target end (.jpg with high compression, .mp3 with low bitrate) — the embedded bytes get destroyed by the compression

If a format pair isn't supported in Stone mode, Vitriol either falls back to a regular conversion silently or fails with "Stone unavailable for this format pair." Test with Verify Round-Trip on if you're not sure.

## Security caveats

**Stone is steganography, not cryptography**. The hidden bytes are obfuscated, not encrypted. If you NEED secrecy:
- Set a password (Stone uses it as part of the embedding scheme)
- Or encrypt the file separately first, then Stone-convert the encrypted file
- Don't rely on Stone alone for "nobody can ever read this"

**The wrapper file might leak metadata** — a 4 MB PNG when normal versions are 50 KB is suspicious. Fit the wrapper to the context.

**Password storage**: per-file passwords aren't stored on the server. Each row keeps its password in browser memory only. If you reload the page mid-session, you'll need to re-enter the password before reverse-conversion.

## Troubleshooting

**Stone conversion succeeds, reverse fails with wrong password** — passwords are case-sensitive. Whitespace counts. Special characters are fine but watch for mojibake if you copy from another app.

**"Round-trip verification failed"** — the format crossing isn't lossless even with Stone (rare). Pick a different target format.

**Stone toggle is greyed out** — your role doesn't have `use_stone`. Ask an admin to grant it (per-user or via a custom role).

## Next

→ **[Self-compile outputs](User-Self-Compile.md)** — Stone's executable variant
