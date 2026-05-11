# Notification channel: Discord

Post admin alerts to a Discord channel via a server-side webhook URL. No bot required — Discord webhooks are first-party Discord infrastructure.

## Prerequisites

- A Discord server you have **Manage Webhooks** permission in
- A channel to receive the messages

## Create the webhook in Discord

1. In Discord, open the server you want to use
2. **Server Settings → Integrations → Webhooks → New Webhook**

   <!-- SCREENSHOT: Discord server settings showing the Integrations → Webhooks panel with the New Webhook button highlighted. -->

3. Click the new webhook to edit it. Give it a useful name (e.g. "Vitriol Admin Alerts"), pick the target channel.

   <!-- SCREENSHOT: Discord webhook edit panel showing the Name field, Channel dropdown, and the Copy Webhook URL button. -->

4. Click **Copy Webhook URL**. The URL looks like:

   ```
   https://discord.com/api/webhooks/1234567890/long-secret-token
   ```

5. Save the webhook config in Discord.

## Add the channel in Vitriol

**Server settings → Notification webhooks → + Add channel → Discord card**.

<!-- SCREENSHOT: The catalog dialog with the Discord card highlighted. -->

The form opens with the Discord field set:

<!-- SCREENSHOT: The "Add Discord" dialog showing Channel name field, Enabled checkbox, and the masked Webhook URL field. -->

| Field | Value |
|---|---|
| **Channel name** | A name for *this Vitriol row* (not Discord's). Something like `Ops Discord` or `#admin-alerts`. |
| **Enabled** | Leave checked. |
| **Webhook URL** | Paste the Discord webhook URL from step 4 above. |

Click Save. The row appears in the channels table with **Last test** showing `untested`.

## Test it

Click **Edit** on the new row → click **Test** in the dialog footer.

<!-- SCREENSHOT: Discord channel in your server receiving the "Vitriol — test notification." message. -->

A message arrives in your Discord channel within a second or two: "Vitriol — test notification."

The Vitriol row's **Last test** pill updates to `ok <timestamp>` (green).

## Customizing the appearance

Vitriol posts plain `{content: "..."}` payloads — Discord renders the text with its standard formatting. Markdown works (`**bold**`, `_italic_`, fenced code blocks, etc.).

For richer notifications (embeds, avatars, custom usernames), edit the webhook *in Discord* — you can set the webhook's default avatar and username there. Vitriol's message content stays minimal but the visual presentation is fully controlled by Discord-side settings.

## Multiple Discord channels

Add another row for each channel — you can have:

- "Ops Discord" → posts to `#operations` for admin alerts
- "Customer Discord" → posts to a separate community server
- Etc.

Every enabled row receives a copy of every notification. If you want different *kinds* of events to go to different channels, that's not currently supported — all enabled channels get all events.

## Disabling temporarily

Flip the inline switch in the **Enabled** column of the notifications table. PATCHes immediately, no Save click needed.

<!-- SCREENSHOT: The notifications table with one row's Enabled switch in the off position (gray) and another in the on position (green). -->

## Troubleshooting

**Test fails with "401 Unauthorized"** — webhook URL was revoked or copy-pasted partially. Regenerate the webhook in Discord and re-paste.

**Test fails with "404 Not Found"** — the channel was deleted or the webhook was deleted from Discord. Recreate the webhook and paste the new URL.

**Test succeeds but real notifications don't arrive** — check the Vitriol container log for `vitriol.notifications` lines around the time the trigger event happened. A successful test confirms the wiring; real notifications use the same code path.

**Discord rate-limited my webhook** — Discord limits webhook calls per channel per second. If you're producing very high volumes (unusual), spread across multiple webhooks pointing at different channels.

## Next

→ **[Slack webhook](Notify-Slack.md)** (similar pattern)
