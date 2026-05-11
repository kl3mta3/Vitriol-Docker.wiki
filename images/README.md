# Wiki images

Screenshots for the [Vitriol wiki](../). Pages reference these via relative
links like `![alt](images/filename.png)`.

## Conventions

- **Filename**: lowercase, hyphen-separated, descriptive of what's in the
  shot — `smtp-section-expanded.png`, `authentik-wizard-step-3.png`,
  `notify-discord-channel-receiving-test.png`.
- **Prefix by page topic** so the folder sorts naturally:
  - `operator-*` for operator setup pages
  - `sso-<provider>-*` for SSO walkthroughs
  - `notify-<kind>-*` for notification channels
  - `admin-*` for admin workflows
  - `user-*` for end-user pages
- **Format**: PNG for UI screenshots (lossless, small for solid colors).
  JPG only if the image contains photos or complex gradients.
- **Crop to the relevant region** — full-page screenshots age fast and
  bloat the repo. Capture only the section being discussed.
- **Resolution**: 1× or 2× retina is fine; the wiki rendering will scale
  down. Don't upload anything wider than 1600 px.
- **Size**: aim for ≤600 KB per file. Pass new shots through
  [ImageOptim](https://imageoptim.com/) (Mac) or
  [TinyPNG](https://tinypng.com/) (web). Typical drop is 80–90 %.

## Sensitive content

Vitriol screenshots will often show admin UI with real values. Before
publishing:

- **Blur** or **black-box** any of these that aren't intentional examples:
  - SMTP passwords (the field shows `••••••••` placeholders by design,
    but if you reveal one accidentally, redact)
  - API keys (`vit_...` values)
  - Client secrets in OIDC/OAuth config
  - User emails (unless they're your own admin-account address you're
    OK showing)
  - The full reveal of the Server secret key
  - Tokens in URLs (`/auth/verify?token=...`, OAuth `state=...`)
- **Fingerprints** of the secret key (`fingerprint=a3f29b81`) are safe
  to show — they're SHA prefixes, can't be reversed.

## Replacing markers

Each wiki page has `<!-- SCREENSHOT: brief description -->` markers
indicating where an image goes. Replace each marker with:

```markdown
![Alt text describing the image](images/filename.png)
```

The alt text matters for screen readers and for cases where the image
fails to load. Use the same description as the marker, e.g.:

```markdown
<!-- SCREENSHOT: /admin/server with the SMTP section expanded -->
```

becomes

```markdown
![SMTP section expanded on /admin/server](images/smtp-section-expanded.png)
```

## Tools for capturing

- **Windows**: Snipping Tool (`Win+Shift+S`), or [ShareX](https://getsharex.com/) for power-user scripted captures
- **macOS**: `Cmd+Shift+4` for region, `Cmd+Shift+5` for the screenshot toolbar
- **Cropping**: any image editor. macOS Preview's Tools → Adjust Color can mute background colors if a screenshot looks too saturated.

## When to re-shoot vs leave a stale image

Re-shoot when:
- The UI element being shown has moved, changed shape, or been renamed
- A new related feature is now visible in the same region and worth showing
- The image is the only documentation of a flow that's now broken

Leave alone when:
- The screenshot accurately shows what the page describes, even if other
  parts of the UI have changed
- The cosmetic changes are theme-only (light/dark variant, color tweaks)

Stale screenshots are worse than no screenshots, but constant re-shooting
is also expensive — apply judgment.
