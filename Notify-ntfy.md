# Notification channel: ntfy

[ntfy](https://ntfy.sh/) is a pub-sub HTTP push notification service. Anyone subscribed to your topic (via the ntfy app, browser, or `curl`) gets the message. Vitriol just POSTs plaintext to `<server>/<topic>`.

## Two flavors

- **Public ntfy.sh** — free, no signup. Anyone who knows your topic name can subscribe. Use a high-entropy topic name (`vitriol-alerts-zX9k3qmN`) instead of `vitriol-alerts` so it isn't guessable.
- **Self-hosted ntfy** — your own server, optionally with auth. Better if your notifications contain sensitive info (usernames, emails of pending users).

## Subscribe before you configure

Install the ntfy mobile app (iOS / Android) or visit the ntfy web UI for the server you'll use. Subscribe to your chosen topic. This is what receives the actual notifications.

<!-- SCREENSHOT: ntfy mobile app showing the "Subscribe to topic" sheet with a topic name typed in. -->

## Add the channel in Vitriol

**Server settings → Notification webhooks → + Add channel → ntfy card**.

<!-- SCREENSHOT: The catalog dialog with the ntfy card highlighted. -->

Fields:

| Field | Value | Example |
|---|---|---|
| **Channel name** | Memorable label in Vitriol | `Ops ntfy` |
| **Server URL** | The ntfy server | `https://ntfy.sh` or `https://ntfy.your-domain.com` |
| **Topic** | The topic users subscribe to | `vitriol-alerts-zX9k3qmN` |
| **Auth** | None / Bearer / Basic | `None` for public ntfy.sh |
| **Token / user:pass** | (auth-dependent) | Empty for `None`; bearer token for `Bearer`; `user:pass` string for `Basic` |

Save, then click Edit → Test.

<!-- SCREENSHOT: ntfy mobile app showing the test notification arriving. -->

## Auth modes

### None (public)

Public ntfy.sh and self-hosted instances with anonymous publishing both work here. No token needed. The downside: anyone who knows the topic name can publish to it, and anyone who guesses it can subscribe.

Pick a topic name with enough entropy that it's not guessable — 16+ random characters.

### Bearer

Some self-hosted ntfy setups use bearer tokens (e.g. when behind an auth proxy). Paste the token in the Token field. Vitriol sends it as `Authorization: Bearer <token>`.

### Basic

Username + password style auth, sent as the `Authorization: Basic <b64(user:pass)>` header. Paste `user:pass` in the Token field — Vitriol parses it and converts.

## Priority, tags, and other ntfy features

Vitriol posts a plain text body with the notification message. ntfy supports rich features via headers (priority, tags, click URL, etc.) but Vitriol's stock handler keeps it simple. If you want priority-tagged notifications, route through a [Generic webhook](Notify-Generic-Webhook.md) instead and set the headers there.

## Troubleshooting

**Test reports "ok" but I don't see the notification** — the test ran successfully on the ntfy server side, but your subscription on the mobile app / browser is stale. Refresh the subscription or re-subscribe.

**Test fails with "403"** — the topic is auth-required on the server side but you didn't configure auth. Either drop auth on the server or set Bearer/Basic credentials in Vitriol.

**Test fails with "411 Length Required"** — extremely unusual; ntfy normally accepts plain bodies. Check the server URL is correct and the topic is reachable.

## Self-hosting tips

If you self-host ntfy, you control the topic namespace, ACLs, and message retention. Useful when:

- Notifications contain user emails or other PII you don't want on ntfy.sh
- You want to require authentication for all subscribers
- You want to retain message history for audit purposes

Configure on the server side using ntfy's `auth-file` directive; the Vitriol side stays the same beyond switching auth from `None` to `Bearer`/`Basic`.

## Next

→ **[Gotify](Notify-Gotify.md)** — alternative self-hosted push gateway
