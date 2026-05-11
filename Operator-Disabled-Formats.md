# Disabled formats — the three-tier system

Block specific input or output formats by extension. Useful when you want to prevent users from producing risky outputs (`.exe`, `.iso`) or accepting risky inputs without removing the format from the engine entirely.

## Where to configure

**Server settings → Disabled formats**.

<!-- SCREENSHOT: /admin/server with the Disabled formats section expanded, showing the 2x3 grid (Disabled inputs / Disabled outputs rows × Globally / Admin+below / User+below columns). -->

You'll see a 2×3 grid: two rows (Disabled inputs, Disabled outputs) × three columns (Globally, Admin+below, User+below).

Each cell takes a **comma-separated extension list with leading dots**:

```
.exe,.dmg,.iso
```

## Three tiers, cascading effect

The tiers compose downward — strictest first:

| Tier | Affects | Override |
|---|---|---|
| **Globally** | Everyone — including super admin | None (hardest block) |
| **Admin+below** | Admin and everyone below them | Super admin can still use |
| **User+below** | User / viewer / pending | Admin + super admin can still use |

A user's effective disabled-list is the **union** of the tiers that apply to them. So a user role:
- Inherits Globally + Admin+below + User+below
- Sees only formats NOT in any of those three cells

A super admin:
- Inherits only Globally
- Sees everything else regardless of the other two columns

## Where the blocks apply

Disabled formats are hidden from:
- The conversion dropdown in the playlist (the "→ format" picker)
- The API: `POST /api/v1/convert` returns 400 if the requested format is in the role's effective disabled set
- The Files tab's "Re-transmute" feature respects the block too

The format is **still in the engine's capability list** — just hidden from users in that role. Toggling the disabled list back to empty makes it available again with no engine restart needed.

## Examples

### Block executable outputs site-wide

```
Disabled inputs   Globally:        (empty)
                  Admin + below:   (empty)
                  User + below:    (empty)
Disabled outputs  Globally:        .exe
                  Admin + below:   (empty)
                  User + below:    .py,.exe
```

- Nobody (super admin included) can produce `.exe` outputs
- Users + viewers also can't produce `.py` outputs
- Admin + super admin can produce `.py` outputs

This is the typical "self-compile is admin-only" configuration.

### Block legacy formats for everyone

```
Disabled inputs   Globally:        .pcx,.tga,.bmp
                  Admin + below:   (empty)
                  User + below:    (empty)
Disabled outputs  Globally:        .pcx,.tga
                  Admin + below:   (empty)
                  User + below:    (empty)
```

Nobody can read `.pcx`/`.tga`/`.bmp` files or write `.pcx`/`.tga` files. Everyone in every role has the same restriction.

### Strict user, lenient admin

```
Disabled inputs   Globally:        (empty)
                  Admin + below:   (empty)
                  User + below:    .pdf,.epub
Disabled outputs  Globally:        (empty)
                  Admin + below:   (empty)
                  User + below:    .pdf,.epub,.docx
```

Users can't read or write documents; admins + super admin still can. Useful for "users do image conversions only; admins do everything."

## Verifying what's disabled for a given role

Sign in as a user in the target role, go to the App page, drop a file, open the destination-format dropdown. Disabled formats are absent.

For a quick audit without signing in as each role, hit the formats API:

```bash
curl https://app.vitriol.rocks/api/v1/formats \
  -H "Authorization: Bearer <api-key-for-target-role>"
```

The JSON response's `outputs` array only contains formats the caller can use.

## Common pitfalls

**Forgot the leading dot** — `exe,iso` doesn't match anything; needs `.exe,.iso`. The form doesn't auto-fix, but the parsing is lenient about whitespace around the commas.

**Disabled at the wrong tier** — typing `.exe` in "User+below" doesn't block admin from producing `.exe`. To block admin too, also add to "Admin+below". To block super admin, add to "Globally".

**Expected the engine to error** — the engine still has the capability internally; only the UI dropdown + API gate respects the block. If you remove the entry, conversions resume immediately without an engine restart.

## Restoring access

Clear the offending tier's cell (delete the extension from the comma list) and click **Save settings**. The format reappears in the dropdown immediately on the next page load.

## Next

→ **[Storage backend (local / S3)](Operator-Storage)** or **[Performance tuning](Operator-Performance)**
