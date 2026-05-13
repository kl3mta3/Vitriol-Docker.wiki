# App tips

Tips are short text lines shown randomly below the status bar on the main conversion page. Each page load picks a different tip. They're a lightweight way to surface format hints, keyboard shortcuts, or just a bit of personality for your users.

<!-- SCREENSHOT: The main app page showing a small italic tip line below the "Ready." status bar. -->

## Enable / disable

**Server settings → Tips → Show tips on the app page** checkbox.

When unchecked, the tip line disappears for all users. Your tip list is preserved — re-enabling brings it back.

## Managing tips

Open **Server settings → Tips**. The section lazy-loads when you expand it.

### Add a tip

Type in the text area at the bottom of the list (max 500 characters) and click **Add**. The new tip appears immediately.

### Edit a tip

Click any existing tip text. The row switches into edit mode — a textarea pre-filled with the current text. Make your changes, then:

- Click **Save** — or press **Ctrl+Enter** — to save.
- Click **Cancel** — or press **Escape** — to discard.

### Delete a tip

Click the **✕** button on the right side of any tip row. No confirmation — the row is removed immediately and the list refreshes.

### Clear all tips

Click **Clear all** (red, bottom-left of the tip list). A confirmation dialog appears. Confirm to delete every tip at once.

> **Tip:** after a Clear all, if you restart the container Vitriol will re-seed the default tips (the built-in list shipped with the install). If you want a permanently empty list, clear, then add at least one placeholder, or leave the list empty and disable tips entirely.

## Default tips

On first boot, Vitriol seeds the tips table with a built-in list of conversion-themed one-liners so the feature works out of the box. You can edit, delete, or replace these freely — they're just regular rows.

## Bulk import / export

For managing a large tip list outside the UI:

### Export

Click **Export JSON**. Downloads `vitriol-tips.json`:

```json
{
  "tips": [
    "Hiding things in plain byte.",
    "We GIF a damn about conversions.",
    "..."
  ]
}
```

### Import

1. Click **Import JSON** and pick a `.json` file in the same format as above.
2. Optionally check **Replace existing on import** to wipe the current list before inserting. Leave it unchecked to append.

Invalid lines (blank after trimming, or over 500 chars) are silently skipped. The UI shows a count of how many were added.

## What gets exported with Settings export

The **tips_enabled** toggle (on/off) is included in the Settings export/import snapshot. The individual tip bodies are not — they're treated as content, not configuration, and importing settings won't wipe or replace your tip list on the target install.

## Next

→ **[Settings export & import](Operator-Settings-Export-Import)** — snapshot your full server config
