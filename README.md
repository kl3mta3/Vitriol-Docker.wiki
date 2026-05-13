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

- [First-boot wizard & super admin](Operator-First-Boot)
- [Network & public base URL](Operator-Network)
- [Server secret key](Operator-Secret-Key)
- [SMTP configuration](Operator-SMTP)
- [Notification webhooks overview](Operator-Notifications)
- [SSL cert pull](Operator-SSL-Cert-Pull)
- [Output retention policies](Operator-Output-Retention)
- [Disabled formats (three-tier system)](Operator-Disabled-Formats)
- [Storage backend (local / S3)](Operator-Storage)
- [Performance tuning](Operator-Performance)
- [Database providers & migration](Operator-Database-Providers)
- [App tips](Operator-Tips)
- [Settings export & import](Operator-Settings-Export-Import)
- [Recovery from /data/server_config.json](Operator-Recovery)

### SSO providers (one page per IdP)

- [Authentik](SSO-Authentik) — includes auto-provisioning setup
- [Google](SSO-Google)
- [GitHub](SSO-GitHub)
- [Microsoft Entra ID (Azure AD)](SSO-Microsoft-Entra)
- [Keycloak](SSO-Keycloak)
- [Auth0](SSO-Auth0)
- [Okta](SSO-Okta)

### Notification channels (one page per kind)

- [Discord webhook](Notify-Discord)
- [Slack webhook](Notify-Slack)
- [ntfy](Notify-ntfy)
- [Gotify](Notify-Gotify)
- [Telegram bot](Notify-Telegram)
- [Generic webhook](Notify-Generic-Webhook)
- [Script](Notify-Script)
- [Bluesky](Notify-Bluesky)

### Admin workflows

- [Managing users](Admin-Managing-Users)
- [Creating & assigning custom roles](Admin-Custom-Roles)
- [Approving pending users](Admin-Approving-Pending)
- [Suspending and banning](Admin-Suspending-Banning)
- [Auto-provisioning users to Authentik](Admin-Auto-Provision)
- [Audit log & history](Admin-Audit-Log)

### End-user guides

- [Converting your first file](User-First-Conversion)
- [Philosopher's Stone mode](User-Stone-Mode)
- [Self-compile outputs (.py / .exe)](User-Self-Compile)
- [Files tab — retention & re-download](User-Files-Tab)
- [Profile settings](User-Profile)
- [API keys & the CLI](User-API-Keys-CLI)
- [Themes](User-Themes)

### Reference

- [Permissions matrix](Reference-Permissions-Matrix)
- [Supported file formats](Reference-Format-Support)
- [API overview](Reference-API)
  - [Auth & SSO](Reference-API-Auth)
  - [Conversions, Jobs, Files](Reference-API-Conversions)
  - [Users & Custom roles](Reference-API-Users)
  - [Server settings](Reference-API-Server)
  - [Database providers](Reference-API-Database)
  - [Integrations: OIDC + Notifications](Reference-API-Integrations)
  - [WebSocket: live job progress](Reference-API-Websocket)
- [Glossary](Reference-Glossary)

---

## Contributing

When the UI changes:

1. Update the matching wiki page's prose.
2. Replace any screenshots that show the changed area.
3. If a screenshot is *still accurate*, leave it — re-shooting unchanged screens just adds churn.
4. The in-app `/admin/server/guide` should stay in sync first (it's the authoritative source); wiki updates can lag a bit but shouldn't lag indefinitely.
