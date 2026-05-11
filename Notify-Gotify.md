# Notification channel: Gotify

[Gotify](https://gotify.net/) is a self-hosted push notification gateway with its own iOS/Android apps and web UI. Each notification source ("app") gets its own token; Vitriol uses one app's token to push messages.

## Prerequisites

- Gotify server running (self-host via Docker or whatever you prefer)
- Gotify mobile/desktop app or browser at the Gotify URL, signed in as a user, ready to receive

## Create the Gotify app

1. Sign in to your Gotify web UI as a user.
2. **Apps → Create Application** in the sidebar.
3. Name it (e.g. "Vitriol"). Pick an icon if you want.

   <!-- SCREENSHOT: Gotify "Create Application" dialog with the name field filled in. -->

4. After creation, click the new app row to reveal its **Token**. Copy it.

   <!-- SCREENSHOT: Gotify Apps page showing the newly-created app with the token (partially masked for the screenshot). -->

The token authorizes Vitriol to post messages *as that app* — anyone subscribed to the app sees the notifications.

## Add the channel in Vitriol

**Server settings → Notification webhooks → + Add channel → Gotify card**.

Fields:

| Field | Value | Example |
|---|---|---|
| **Channel name** | Memorable label in Vitriol | `Ops Gotify` |
| **Server URL** | Full URL to your Gotify server, no trailing path | `https://gotify.example.com` |
| **App token** | Copied in step 4 above | `A1B2C3...` |

<!-- SCREENSHOT: The Add Gotify dialog showing Channel name, Server URL, and App token fields. -->

Save, then Edit → Test.

A notification arrives with the title `Vitriol` and the message `Vitriol — test notification.`

<!-- SCREENSHOT: Gotify mobile/web showing the test notification appearing in the message list. -->

## Priority

Vitriol uses a default priority of `5` (medium). Notifications appear in the standard Gotify message list, no special alert.

If you want higher priority for admin alerts (push override on iOS, banner notifications, etc.), edit the `priority` field in `web/services/notifications.py:_send_gotify`. Future versions may expose this as a per-channel field if there's demand.

## Multiple Gotify apps

Each Gotify app gets its own token and shows up separately in Gotify clients. Useful for splitting Vitriol notifications from other systems sharing the same Gotify server:

- App "Vitriol" → Vitriol notifications
- App "Backups" → your backup script
- App "Monitoring" → uptime alerts

Vitriol can write to any of them — add one channel row per app token.

## Self-hosting Gotify

Quick Docker recipe:

```yaml
services:
  gotify:
    image: gotify/server
    ports: ["8080:80"]
    volumes: ["gotify-data:/app/data"]
    environment:
      - GOTIFY_DEFAULTUSER_NAME=admin
      - GOTIFY_DEFAULTUSER_PASS=<your-password>
volumes:
  gotify-data: {}
```

After it starts, sign in to `http://localhost:8080`, change the default password, create your Vitriol app as above.

## Troubleshooting

**Test fails with "401 Unauthorized"** — wrong token. Recreate the app in Gotify, copy the fresh token, re-paste in Vitriol's edit dialog.

**Test fails with "404 Not Found"** — wrong Server URL. Common mistakes: trailing slash, missing `https://`, accidentally pointing at the wrong subdomain. The Server URL should be the *root* of your Gotify install — Vitriol appends `/message?token=...` itself.

**Test succeeds but my mobile device doesn't receive** — the Gotify mobile app needs to be subscribed to your Gotify server URL with valid user credentials. The token authorizes *posting*; receiving is a separate auth path (user login on the mobile app).

## Next

→ **[Telegram bot](Notify-Telegram.md)**
