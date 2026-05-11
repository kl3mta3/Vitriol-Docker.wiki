# Notification channel: Bluesky

Posts admin notifications to Bluesky via the AT Protocol. Useful for public-facing announcement accounts ("@vitriol-status.bsky.social pending user count rising 🚨") or private accounts you follow as an admin.

## Prerequisites

- A Bluesky account
- An **app password** (NOT your real account password) generated at [bsky.app/settings/app-passwords](https://bsky.app/settings/app-passwords)

## Generate the app password

1. Sign in to Bluesky at [bsky.app](https://bsky.app).
2. Settings → Privacy and Security → **App passwords**.

   <!-- SCREENSHOT: Bluesky settings showing the App passwords section with the "Add app password" button. -->

3. Click **Add app password**. Give it a name (e.g. "Vitriol notifications"). Bluesky shows the password *once* — copy it now.

   <!-- SCREENSHOT: The "App password created" dialog showing the password value (mask it before publishing). -->

App passwords are scoped to posting on your behalf; they cannot change your account password or settings. Revoke and rotate them independently of your real password.

## Add the channel in Vitriol

**Server settings → Notification webhooks → + Add channel → Bluesky card**.

Fields:

| Field | Value | Example |
|---|---|---|
| **Channel name** | Memorable label | `Vitriol status bsky` |
| **Handle** | Your Bluesky handle (without leading @) | `vitriol-status.bsky.social` |
| **App password** | From step 3 above | `xxxx-xxxx-xxxx-xxxx` |
| **Server (PDS)** | The personal data server URL | `https://bsky.social` (default) |

<!-- SCREENSHOT: The Add Bluesky dialog showing Channel name, Handle, App password, and Server fields. -->

Save → Edit → Test.

A post appears on your Bluesky feed: "Vitriol — test notification."

<!-- SCREENSHOT: Bluesky feed showing the test post on your account. -->

## Self-hosted PDS

If you're running your own Bluesky PDS, set the Server field to your PDS URL (`https://pds.your-domain.com`). The protocol is the same; only the server changes.

## Character limit

Bluesky posts cap at 300 graphemes. Vitriol truncates the notification text to 280 characters to leave some headroom for unicode normalization. Longer messages are cut off — usernames and emails fit comfortably, so notifications from the standard triggers are never truncated in practice.

## Rate limits

Bluesky enforces post-frequency limits per account (currently ~1700 posts per day). Vitriol's signup-triggered notifications are nowhere near that.

If you accidentally trip a rate limit, Bluesky returns HTTP 429 and Vitriol logs the failure. The notification is dropped — no retry queue.

## Account types

**Public account**: posts are visible to everyone. Use a dedicated account ("vitriol-status") for public status pages.

**Private account / DMs**: Bluesky doesn't support DM-to-app via API yet. If you want admin-only notifications, use a private Bluesky account that only your admin team follows, or pick a different channel kind ([Discord](Notify-Discord.md), [Telegram](Notify-Telegram.md), etc.).

## Troubleshooting

**Test fails with "InvalidLogin"** — wrong handle, wrong app password, or app password revoked. Generate a fresh one in Bluesky settings, paste it in.

**Test fails with "RateLimitExceeded"** — too many auth attempts. Wait a few minutes; the limit clears.

**Test fails with "RecordNotFound"** — usually means the PDS URL is wrong. The default `bsky.social` works for accounts on the main network. For self-hosted PDS or third-party (e.g. Bluesky's hosted appviews), set the PDS URL explicitly.

**Test succeeds but no post on my feed** — refresh your client (mobile app caches aggressively). If still not visible, check [bsky.app](https://bsky.app) directly. The API confirmed acceptance.

## Security notes

App passwords are stored Fernet-encrypted in the database (same convention as every other secret). Revoke the app password from Bluesky's UI if it's ever exposed; Vitriol's test button will fail next, prompting you to paste a fresh one.

## Next

→ Back to **[Notification webhooks overview](Operator-Notifications.md)**, or → **[SSO providers](SSO-Authentik.md)**
