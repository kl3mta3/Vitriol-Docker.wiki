# Notification webhooks — overview

Vitriol fans out admin notifications (new pending user, viewer access requests, etc.) across every enabled channel you've configured. Add as many channels of any kind as you want — they're all independent and a single notification posts to all of them in parallel.

Notifications complement email — email goes to specific admin inboxes, notifications post to shared channels (Discord servers, Slack workspaces, Telegram chats).

## The notifications table

**Server settings → Notification webhooks**.

<!-- SCREENSHOT: /admin/server with the Notification webhooks section expanded, showing the channels table with at least one row (Discord recommended for the screenshot). -->

Each row shows:

- **Name** — operator-set label (e.g. "Ops Discord", "Customer success Slack")
- **Kind** — `discord` / `slack` / `ntfy` / `gotify` / `telegram` / `generic_webhook` / `script` / `bluesky`
- **Enabled** — inline pill-switch toggle, PATCHes immediately, no Save needed
- **Last test** — green `ok <timestamp>` / red `failed <timestamp>` / muted `untested`
- **Edit** button — opens the per-kind configuration dialog

The section header pill counts enabled channels: `3 active` (green), `1 all off` (amber), `none` (red).

## Adding a channel

Click **+ Add channel** at the bottom of the table.

<!-- SCREENSHOT: The "Choose a channel kind" catalog dialog showing the 8 cards in a grid. -->

A catalog opens with one card per supported kind. Pick the one you want. Each card opens the same edit dialog pre-populated with that kind's field set.

## Per-kind pages

Each kind has its own walkthrough:

- **[Discord webhook](Notify-Discord.md)** — most common; post to a channel
- **[Slack webhook](Notify-Slack.md)** — same shape as Discord
- **[ntfy](Notify-ntfy.md)** — push notifications; public ntfy.sh or self-hosted
- **[Gotify](Notify-Gotify.md)** — self-hosted push server
- **[Telegram bot](Notify-Telegram.md)** — bot posts to a chat
- **[Generic webhook](Notify-Generic-Webhook.md)** — arbitrary HTTP endpoint
- **[Script](Notify-Script.md)** — bash one-liner for custom integrations
- **[Bluesky](Notify-Bluesky.md)** — AT Protocol post via app password

## Testing a channel

Open any saved channel via Edit. The dialog has a **Test** button next to Save.

<!-- SCREENSHOT: The notification channel edit dialog with the Test button highlighted. -->

Click Test → Vitriol fires a "Vitriol — test notification." message through that channel only → on success the row's **Last test** pill updates to `ok <timestamp>`.

Test failures show the actual error: HTTP status code from the target server, exception class, etc.

## What triggers a notification?

Current triggers (the fan-out runs on each):

- New pending user signs up and verifies email → "New pending user X awaits approval"
- A Viewer requests an access upgrade → "Viewer X requested access upgrade"

Both messages include the user's username and email so admins can recognize them.

The fan-out runs asynchronously — the user-facing action (signup, request) returns success before all channels finish, so a slow channel doesn't block the user.

## Disabling without deleting

Use the inline pill-switch in the **Enabled** column to pause a channel temporarily. Saved configuration stays intact; turning the switch back on resumes deliveries to that channel. Useful during maintenance windows or when a third-party service is having issues.

## What's not shipped (deferred kinds)

- **Signal** — requires running signal-cli as a sidecar service. Possible but adds significant operational complexity.
- **Twitter/X** — requires the X API's paid tier plus OAuth 2.0 user-context auth, which would need its own auth flow. Worth doing if there's demand.

Both can be added later by implementing one more handler in `web/services/notifications.py`. The schema and UI already generalize across kinds.

## Migration from the old single Discord field

If you had `discord_webhook_url` set in an older Vitriol version, it was automatically migrated to a new row in this table on the first boot after the multi-channel refactor. The row is named `Discord (migrated)` and has the Enabled toggle on by default. Rename it to something clearer (e.g. your channel name) via Edit.

## Next

→ **[SSO providers overview](SSO-Authentik.md)** — federated sign-in setup
