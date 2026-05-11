# Self-compile outputs (.py / .exe)

Turn any input file into an executable that produces the original file when run. Useful for distributing data through channels that only accept binaries, or making "single-click extraction" packages for non-technical recipients.

## What it produces

Pick `.py` or `.exe` as the target format with **Philosopher's Stone** mode on. Vitriol produces a runnable file that:

- For `.py` — a Python script. Run `python output.py` → it writes the original input file alongside itself.
- For `.exe` — a Windows PE executable. Double-click or `./output.exe` → it writes the original input file alongside itself.

The output is fully standalone — no external dependencies, no separate decoder utility needed. The `.exe` runs on any Windows machine; the `.py` runs anywhere Python 3 is installed.

## Prerequisites

- `use_stone` capability (required — self-compile is built on Stone)
- `use_self_compile` capability (an extra layer on top of Stone)

By default, the matrix is:
- **Super admin**: both granted always
- **Admin**: both granted (configurable in Server settings → Self-compile defaults)
- **User**: neither granted — needs per-user override or a custom role

If you don't see `.py` or `.exe` in the destination dropdown when Stone is on, you don't have self-compile.

## How to use

1. Top bar: **Philosopher's Stone** checked (required)
2. Drag in your input file (any format)
3. Pick `.py` or `.exe` as the destination

   <!-- SCREENSHOT: A playlist row with Stone on, source = .pdf, destination dropdown opened showing .py and .exe options highlighted. -->

4. Optionally click the 🔓 lock icon to set a password
5. Click Transmute

The conversion takes longer than a regular Stone conversion — building the executable from scratch adds 5–15 seconds depending on size.

When done, click Download → you get `original-filename.py` or `original-filename.exe`.

## Running the .py output

```bash
python original-filename.py
```

It writes `original-filename.<ext>` (the original) in the current working directory.

If you set a password, the script prompts:

```
$ python secret.py
Stone password: ********
Wrote secret.pdf (2,341,820 bytes)
```

## Running the .exe output

Just double-click it in Windows Explorer, or:

```cmd
secret.exe
```

Same behavior — writes the original next to itself. If password-protected, prompts on the command line.

The `.exe` is built with a tiny self-extractor stub (~100 KB overhead). The total file size is `original size + stub + Stone metadata`.

<!-- SCREENSHOT: Windows file explorer showing both secret.exe and the extracted secret.pdf in the same folder after running. -->

## .py vs .exe — which to pick

| Choose `.py` if | Choose `.exe` if |
|---|---|
| Recipient has Python installed | Recipient is on Windows, no Python |
| You want them to inspect/audit the script | "Just works" matters more than transparency |
| Smaller output (no stub overhead) | Larger output OK in exchange for double-click execution |
| Cross-platform (works on Linux/macOS too) | Windows-only |

**Caveat for .exe**: Windows SmartScreen and antivirus tools sometimes flag the output as suspicious (a small executable that writes files = textbook malware signature). Educate recipients before they get the alert.

## Security warnings

**Self-compile produces native executables.** Treat the outputs the same way you'd treat any binary from an untrusted source. The recipient should:
- Inspect the `.py` source if they have any doubt
- Run the `.exe` in a sandbox / VM first for unfamiliar payloads
- Verify the original file's hash after extraction matches what you expected

**You can't extract the original without running the code.** This is the whole point of self-compile — by design, there's no "open this in 7-Zip" path. If you need a simple wrapper, use Stone with a regular format target instead.

**Vitriol explicitly blocks `.py ↔ .exe` Stone conversions** at the engine level. You can convert *into* `.py` or `.exe` from another format, but you can't convert `.py → .exe` or `.exe → .py` with Stone — that would let attackers re-wrap executable payloads endlessly. Without Stone, a `.py → .exe` conversion still works (it just bundles the script into an executable, no hidden data), but Stone mode is blocked for that specific pair.

**Don't grant self-compile to untrusted users.** A user with self-compile can produce executables hosted on your server. Auditors will care; spam mitigation will care.

## Format support

Inputs: **anything** the engine can read.
Outputs: just `.py` and `.exe` (the two self-extractor variants).

You can't self-compile to anything else.

## Troubleshooting

**`.py` and `.exe` not in the dropdown** — either Stone isn't enabled (check the toggle), your role doesn't have `use_stone`, or your role doesn't have `use_self_compile`. Talk to an admin.

**`.exe` flagged by Windows Defender** — see the SmartScreen note above. The stub is unsigned; signing requires a code-signing cert which isn't something Vitriol can do for you. If you control the recipient's machine, add an exclusion. If you don't, use `.py` instead.

**Output doesn't run / can't find original** — verify the password if you set one. Check the working directory — the script writes to wherever you launched it from, not necessarily where the script lives.

**Round-trip verification failed** — your input file has an extension Vitriol can't perfectly recover through the embedding step. Rare. Try a different output (regular Stone PNG instead of `.exe`).

## Next

→ **[Files tab](User-Files-Tab.md)** — finding past conversions
