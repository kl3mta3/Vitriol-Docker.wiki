# Notification channel: Slack

Post admin alerts to a Slack channel via an incoming webhook. No bot required.

## Prerequisites

- Slack workspace admin permissions (or someone willing to install an app for you)
- A target channel for the messages

## Create the incoming webhook

1. Visit [api.slack.com/apps](https://api.slack.com/apps) and **Create New App → From scratch**.
2. Name it (e.g. "Vitriol Notifications"), pick your workspace.

   <!-- SCREENSHOT: Slack "Create an app" dialog with "From scratch" selected and the name + workspace fields. -->

3. In the app's settings, **Features → Incoming Webhooks → toggle on**.
4. Scroll to the bottom, click **Add New Webhook to Workspace**.
5. Pick the channel you want the messages to go to. Approve.

   <!-- SCREENSHOT: Slack channel-picker dialog asking which channel the webhook should post to. -->

6. Copy the **Webhook URL** that's now shown. Looks like:

   ```
   https://hooks.slack.com/services/T00000000/B00000000/long-secret-token
   ```

## Add the channel in Vitriol

**Server settings → Notification webhooks → + Add channel → Slack card**.

<!-- SCREENSHOT: The catalog dialog with the Slack card highlighted. -->

Fields:

| Field | Value |
|---|---|
| **Channel name** | Anything memorable, e.g. `#ops-alerts` |
| **Enabled** | Leave checked |
| **Webhook URL** | Paste from step 6 |

Save. Open the row's Edit dialog and click **Test**.

<!-- SCREENSHOT: Slack channel receiving the "Vitriol — test notification." message. -->

## Slack vs Discord — same shape, different payloads

Vitriol auto-detects the kind and ships the right JSON envelope. Discord uses `{content: "..."}`, Slack uses `{text: "..."}`. You don't have to do anything different on the Vitriol side — both kinds just need a webhook URL and a name.

## Slack formatting

Slack supports its own [mrkdwn](https://api.slack.com/reference/surfaces/formatting#basics) flavor (similar but not identical to standard Markdown):

- `*bold*` — bold (note: single asterisk, not double)
- `_italic_` — italic
- `` `code` `` — inline code
- `<https://url|label>` — labeled link

Vitriol's notification text uses safe characters — usernames, emails, and short status descriptions — so formatting differences between Slack and Discord rarely matter. If you need richer formatting, post-process via a custom integration in the [Generic webhook](Notify-Generic-Webhook.md) kind.

## Multiple Slack workspaces

Add one row per workspace. Every enabled row receives every notification.

## Troubleshooting

**Test fails with "no_service"** — the webhook URL is malformed or the webhook was deleted. Recreate it via the Slack app settings.

**Test fails with "channel_not_found"** — the channel was deleted or archived. Pick a different channel and re-add the webhook.

**Test fails with "invalid_payload"** — rarely happens with Vitriol's stock payload. If you see this, check the Vitriol container log for the actual request body and compare to Slack's expected schema at api.slack.com/messaging/webhooks.

## Next

→ **[ntfy](Notify-ntfy.md)** (push notifications, public or self-hosted)
