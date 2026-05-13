# SMTP configuration

Required for:
- Email verification on sign-up (if you want users to confirm their email)
- Password reset links
- Admin notification emails when a user's status changes to pending

If you don't configure SMTP, sign-ups still work but verification emails never arrive — operators have to approve pending users entirely through Discord/Slack/etc. notification webhooks.

## Open the SMTP section

**Server settings → SMTP (verification + admin notifications)**.

<!-- SCREENSHOT: /admin/server with the SMTP section expanded, showing Host, Port, User, Password, From address, STARTTLS checkbox, and the Send test email button. Status pill should show "not configured" before any save. -->

## Required fields

| Field | What goes here |
|---|---|
| **SMTP enabled** | Master toggle. Uncheck to pause without clearing credentials. |
| **Host** | SMTP server hostname (e.g. `smtp.purelymail.com`) |
| **Port** | Usually `587` for STARTTLS, `465` for implicit TLS |
| **User** | The authenticated SMTP username (usually the From address itself) |
| **Password** | SMTP password — *not* your email account password for most providers |
| **From address** | What appears in the email's `From:` header. Must be a verified address for the provider. |
| **STARTTLS** | Check this for port 587. Uncheck for port 465 (which uses implicit TLS instead). |

The `Password` field uses the saved-secret convention: leave blank on Save to keep the existing value, paste a new value to replace. A green `✓ saved` badge appears next to the field when the column has a value stored at rest.

<!-- SCREENSHOT: SMTP section after a successful save, showing the green ✓ saved badge next to the Password field and the "•••••••••••• saved" placeholder text inside the field. -->

## Provider-specific recipes

### Purelymail

1. Sign in to [purelymail.com](https://purelymail.com/) and verify the From address on your domain.
2. **Account Settings → SMTP / IMAP** — generate an SMTP password (separate from your account password).
3. Use these settings:

```
Host:     smtp.purelymail.com
Port:     587
User:     [email protected]
Password: <SMTP password from step 2>
From:     [email protected]
STARTTLS: ✓
```

### Gmail (personal account)

1. Enable 2-step verification on your Google account
2. Visit [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords), create an "App password"
3. Use these settings:

```
Host:     smtp.gmail.com
Port:     587
User:     [email protected]
Password: <16-char app password from step 2>
From:     [email protected]
STARTTLS: ✓
```

### SendGrid

```
Host:     smtp.sendgrid.net
Port:     587
User:     apikey
Password: SG.xxxxxxxx (your SendGrid API key)
From:     [email protected]
STARTTLS: ✓
```

### Mailgun

```
Host:     smtp.mailgun.org
Port:     587
User:     [email protected]
Password: <SMTP password from Mailgun dashboard>
From:     [email protected]
STARTTLS: ✓
```

### Amazon SES

```
Host:     email-smtp.us-east-1.amazonaws.com   (replace region)
Port:     587
User:     <SMTP username from SES → SMTP credentials>
Password: <SMTP password — NOT your AWS secret key>
From:     [email protected]
STARTTLS: ✓
```

## Testing

Type your own email address in the **Send test to** field, click **Send test email**.

<!-- SCREENSHOT: The SMTP test section showing the email field with a sample address typed in and the "Send test email" button. -->

On success, a green message appears: `Test email sent to [email protected].` The section's header pill flips to green **configured**.

<!-- SCREENSHOT: The SMTP section header showing the green "configured" pill after a successful test. -->

On failure, the error includes the exception class so you can diagnose:

| Error text | Likely cause |
|---|---|
| `SMTPAuthenticationError (535): ...` | Wrong password, or 2FA enabled without an app password. |
| `SMTPResponseException (421): ...` | Server temporarily rejecting connection — usually rate limit from too many recent failed auths. Wait 30–60 min. |
| `SMTPConnectTimeoutError` | Network unreachable, firewall blocking outbound :587, or the server is down. |
| `SMTPHeloError` | STARTTLS handshake failure — try the other port (587 ↔ 465) and toggle STARTTLS. |

## Common pitfalls

**"It worked when I tested, now SMTP test fails after redeploy"** — the SECRET_KEY changed and the encrypted password is no longer decryptable. See [Server secret key](Operator-Secret-Key). Re-paste the password.

**"Emails sent to Gmail go to spam"** — your From domain doesn't have SPF/DKIM/DMARC records that authorize this SMTP server. Set up at the DNS level via your provider's onboarding docs.

**"Test email succeeded but real signup emails don't arrive"** — check the container log (`docker logs <container>`) for `SMTP send failed` lines. The full SMTP error is logged there. Most common: the From address differs from what you saved (e.g. trailing whitespace in the field) and the receiving server flags it.

## Email appearance

Vitriol HTML emails automatically reflect your server's branding settings — no extra configuration needed.

| What changes | Where it comes from |
|---|---|
| **Logo** at the top of every email | **Server settings → Branding → Logo** (upload a custom image, or leave as the default Vitriol logo) |
| **Header bar color** | The primary accent color of your configured **Default theme** |
| **Glyph border** above and below the email card | The **Border style** set under Server settings → Appearance |
| **Button color** | Same as the header bar — matches the active theme |

If you change the logo or theme after emails have already been sent, previously delivered emails won't update (they're already in recipients' inboxes), but all future sends will use the new appearance.

> **Note for Gmail users:** Gmail proxies and caches linked images. A logo change takes effect on new sends immediately, but images in already-delivered emails may continue showing the old logo in Gmail's cache for some time. This is a Gmail behavior outside Vitriol's control.

## Disabling SMTP without clearing credentials

Uncheck **SMTP enabled** at the top of the section, click Save settings. Outbound mail is paused — `_send()` returns False with a log line — until you re-enable it. Useful during a maintenance window or while migrating providers.

## Next

→ **[Notification webhooks overview](Operator-Notifications)** — non-email channels for admin alerts
