# Notification channel: Telegram bot

Vitriol posts to a Telegram chat via a bot you create with [@BotFather](https://t.me/BotFather). Works for one-on-one chats, group chats, and channels.

## Create the bot

1. Open Telegram, search for **@BotFather**, start a chat.

   <!-- SCREENSHOT: Telegram showing the BotFather chat. -->

2. Send `/newbot`. BotFather prompts:
   - **Name** (display name, can have spaces): e.g. `Vitriol Notifier`
   - **Username** (must end in `bot`): e.g. `vitriol_alerts_bot`

3. BotFather responds with the bot's **HTTP API token** — looks like:

   ```
   8123456789:AAH-xxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```

   <!-- SCREENSHOT: BotFather chat showing the response with the token (mask the actual value). -->

   Copy this token — it's the bot's credential.

## Find your chat ID

Telegram's chat IDs aren't shown in the UI directly — you discover them via the bot itself.

### Direct chat (bot DMs you)

1. Find your new bot in Telegram (search the username, e.g. `@vitriol_alerts_bot`)
2. Send it any message (e.g. `/start`)

3. In a browser, visit:
   ```
   https://api.telegram.org/bot<YOUR-TOKEN>/getUpdates
   ```

4. The response is JSON. Look for `"chat":{"id":12345678,...}` — that number is your chat ID.

   <!-- SCREENSHOT: Browser showing the getUpdates JSON response with the chat.id highlighted. -->

### Group chat

1. Add the bot to the group
2. Send any message in the group (mentioning the bot helps wake it up: `@vitriol_alerts_bot hi`)
3. Hit `getUpdates` as above — the chat ID is negative for groups (e.g. `-1001234567890`)

### Channel

1. Add the bot to the channel as an admin (channels require admin status for bots to post)
2. Send a message in the channel
3. `getUpdates` → channel chat ID is also negative

## Add the channel in Vitriol

**Server settings → Notification webhooks → + Add channel → Telegram card**.

Fields:

| Field | Value |
|---|---|
| **Channel name** | Memorable label, e.g. `Ops Telegram` |
| **Bot token** | From BotFather |
| **Chat ID** | From getUpdates |

<!-- SCREENSHOT: The Add Telegram dialog with Channel name, Bot token, and Chat ID fields. -->

Save → Edit → Test.

A message arrives in the target chat: "Vitriol — test notification."

<!-- SCREENSHOT: Telegram chat showing the test message arriving. -->

## Multiple bots / chats

One bot can post to many chats — add one Vitriol channel row per chat ID. Or use multiple bots if you want different display names per channel.

## Troubleshooting

**Test fails with "401 Unauthorized"** — wrong token. Re-copy from BotFather (`/mybots → your bot → API Token`).

**Test fails with "400 Bad Request: chat not found"** — wrong chat ID, or the bot isn't a member of that chat. Re-add the bot, send a message, re-run getUpdates.

**Test fails with "403 Forbidden: bot was blocked by the user"** — the user the bot is supposed to DM has blocked it. Unblock the bot in Telegram, or switch to a group/channel chat.

**Test fails with "403 Forbidden: bot is not a member of the channel"** — for channels, the bot needs to be added with admin privileges. Group/channel admin → Administrators → Add Admin → your bot.

## Notes

Telegram bots can post arbitrary text. Vitriol uses plain text (no Markdown / MarkdownV2 / HTML formatting). If you want rich formatting, use a [Generic webhook](Notify-Generic-Webhook.md) and set the `parse_mode` parameter in your body template.

Telegram rate-limits bots to roughly 30 messages per second across all chats — well above what Vitriol's signup-triggered notifications would ever produce.

## Next

→ **[Generic webhook](Notify-Generic-Webhook.md)** — anything not on the catalog list
