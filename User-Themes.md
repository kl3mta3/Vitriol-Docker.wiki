# Themes

Per-user visual themes — pick once in Profile, applies everywhere you're signed in.

## Where to switch

`/profile` → **Theme** section.

<!-- SCREENSHOT: The Theme section on the Profile page showing a row of theme preview cards with the currently selected one highlighted. -->

Each theme is a card with a name and a small preview. Click a card → applies immediately, saves to your account.

## Built-in themes

| Theme | Vibe |
|---|---|
| **Default** (Alchemical) | Purple/blue dark mode with Cinzel display font and alchemical border. The "house style." |
| **Crimson** | Deep red primary accent, gold secondary. Blood-ritual aesthetic. |
| **Verdant** | Emerald green on a near-black forest background, brass secondary accent. |
| **Cobalt** | Deep navy background, ice-blue primary. Cool and minimal. |
| **Parchment** | The only light theme. Warm paper tones, dark ink, purple accent. |
| **Obsidian** | Near-pure black, no gradients, gray accent. Maximally stark. |

The default theme for new accounts is set by the operator in **Server settings → Appearance**. You can override it to any theme you prefer from your Profile page — your choice is stored per-account.

## How themes work

A theme is a CSS variables block. Switching just sets a `data-theme="<name>"` attribute on the page's `<html>` tag, and the CSS variables for that theme take over:

```css
[data-theme="solarized-dark"] {
  --bg: #002b36;
  --ink: #93a1a1;
  --purple: #6c71c4;
  ...
}
```

No page reload needed. The change is instant.

## Per-user persistence

Your theme choice is stored on your user row (`theme` column). It applies on every page you visit while signed in.

If you sign out (or open Vitriol in an incognito window), you get the default theme until you sign in again.

## Server default theme

Operators can set a server-wide default theme under **Server settings → Appearance → Default theme**. This is what every visitor sees before they sign in, and what new accounts start with. Users can change it in their own Profile at any time.

Operators can also disable per-user theme switching entirely (same Appearance section). When that toggle is off, everyone sees the server default and the Profile theme picker is hidden.

## Custom themes (operator-added)

Operators can add their own themes by extending the CSS in `web/static/css/theme.css` and adding the theme ID to the `VALID_THEMES` set in `web/routes/me.py`. After a server restart, the new theme appears in everyone's theme picker.

The CSS structure is the same as the built-ins — define a new `[data-theme="my-brand"]` block overriding the variables you care about.

For one-off operator branding (e.g. "we want the Save button red instead of purple"), this is the cleanest path. For per-user customization beyond the predefined themes, not supported — themes are a curated list.

## Accessibility

The **High Contrast** theme is built for users with low vision or visual processing differences:

- Pure black background, pure white text — maximum contrast ratio
- No decorative gradients, vignettes, or borders
- Larger underline-on-link rendering
- All status pills use both color AND text (not color alone)

If you have specific accessibility needs the built-in themes don't meet, ask the operator to add a custom theme tuned to your needs.

## Browser-level overrides

If you have your own browser-level color overrides (e.g. Dark Reader extension), they layer on top of Vitriol's theme. Usually this works fine; occasionally Dark Reader's auto-inversion conflicts with the dark themes Vitriol ships natively. The fix: tell Dark Reader to disable on `app.vitriol.rocks` since Vitriol already handles dark mode.

## Troubleshooting

**Theme card has no preview** — preview rendering uses inline styles that some browsers strip. The functionality still works; the cards just look plainer.

**Switching themes does nothing** — your `/me` PATCH is failing. Check the browser console for an error. Most likely: your session timed out — refresh and sign in again.

**Theme persists across logouts on shared devices** — yes, by design. Themes are stored per-user, so signing in as a different user picks up *their* theme automatically.

## Next

→ Back to **[Profile settings](User-Profile)** or onward to **[Reference](Reference-Permissions-Matrix)**
