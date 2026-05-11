# Vitriol Wiki

User-facing documentation with step-by-step walkthroughs and screenshots.

**This complements the in-app guide** at `/admin/server/guide` — that guide is the authoritative reference for every server-settings field. The wiki is for journey-based docs: "how do I set up Authentik end-to-end," "how do I create a custom role for beta testers," "how do I run my first conversion."

Pages live as `.md` files in this directory so they version-control alongside the code. They can be published as a GitHub Wiki, an MkDocs site, or rendered inside the app — pick the host that fits your needs.

## How screenshots work

Every page has `<!-- SCREENSHOT: brief description -->` markers where an image should appear. Replace each marker with a markdown image:

```markdown
<!-- SCREENSHOT: /admin/server with all sections collapsed -->
```

becomes

```markdown
![Server settings overview](images/server-settings-overview.png)
```

Keep images under 600 KB each. Crop to the relevant region — full-page screenshots age badly and clutter the wiki.

## Index

### Operator setup (first-time deployment)

- [First-boot wizard & super admin](Operator-First-Boot.md)
- [Network & public base URL](Operator-Network.md)
- [Server secret key](Operator-Secret-Key.md)
- [SMTP configuration](Operator-SMTP.md)
- [Notification webhooks overview](Operator-Notifications.md)
- [SSL cert pull](Operator-SSL-Cert-Pull.md)
- [Output retention policies](Operator-Output-Retention.md)
- [Disabled formats (three-tier system)](Operator-Disabled-Formats.md)
- [Settings export & import](Operator-Settings-Export-Import.md)
- [Recovery from /data/server_config.json](Operator-Recovery.md)

### SSO providers (one page per IdP)

- [Authentik](SSO-Authentik.md) — includes auto-provisioning setup
- [Google](SSO-Google.md)
- [GitHub](SSO-GitHub.md)
- [Microsoft Entra ID (Azure AD)](SSO-Microsoft-Entra.md)
- [Keycloak](SSO-Keycloak.md)
- [Auth0](SSO-Auth0.md)
- [Okta](SSO-Okta.md)

### Notification channels (one page per kind)

- [Discord webhook](Notify-Discord.md)
- [Slack webhook](Notify-Slack.md)
- [ntfy](Notify-ntfy.md)
- [Gotify](Notify-Gotify.md)
- [Telegram bot](Notify-Telegram.md)
- [Generic webhook](Notify-Generic-Webhook.md)
- [Script](Notify-Script.md)
- [Bluesky](Notify-Bluesky.md)

### Admin workflows

- [Managing users](Admin-Managing-Users.md)
- [Creating & assigning custom roles](Admin-Custom-Roles.md)
- [Approving pending users](Admin-Approving-Pending.md)
- [Suspending and banning](Admin-Suspending-Banning.md)
- [Auto-provisioning users to Authentik](Admin-Auto-Provision.md)
- [Audit log & history](Admin-Audit-Log.md)

### End-user guides

- [Converting your first file](User-First-Conversion.md)
- [Philosopher's Stone mode](User-Stone-Mode.md)
- [Self-compile outputs (.py / .exe)](User-Self-Compile.md)
- [Files tab — retention & re-download](User-Files-Tab.md)
- [Profile settings](User-Profile.md)
- [API keys & the CLI](User-API-Keys-CLI.md)
- [Themes](User-Themes.md)

### Reference

- [Permissions matrix](Reference-Permissions-Matrix.md)
- [Supported file formats](Reference-Format-Support.md)
- [API endpoints quick-reference](Reference-API.md)
- [Glossary](Reference-Glossary.md)

---

## Contributing

When the UI changes:

1. Update the matching wiki page's prose.
2. Replace any screenshots that show the changed area.
3. If a screenshot is *still accurate*, leave it — re-shooting unchanged screens just adds churn.
4. The in-app `/admin/server/guide` should stay in sync first (it's the authoritative source); wiki updates can lag a bit but shouldn't lag indefinitely.
