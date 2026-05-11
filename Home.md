# Vitriol — User Wiki

Welcome. This wiki has step-by-step walkthroughs with screenshots covering every flow in Vitriol — from first-boot setup, through SSO and notification integrations, to day-to-day use of conversions and the files tab.

Looking for a one-screen reference instead? The **in-app guide** at `/admin/server/guide` documents every field on the server-settings page. This wiki is for the longer journeys: "Set up Authentik end-to-end," "Create a custom role for beta testers," "Run my first conversion."

## What is Vitriol?

A self-hosted multi-user file converter. Drag-drop documents, images, audio, and 3D models; pick a target format; download. Includes:

- **Philosopher's Stone mode** — cross-format byte-preserving conversions, original recoverable from the output
- **Self-compile mode** — produces `.py` or `.exe` outputs that emit the original payload when run
- **BARC permissions** — five built-in roles plus operator-defined custom roles, per-user grant overrides
- **SSO** — Google, GitHub, and any OIDC provider (Authentik, Keycloak, Auth0, Okta, Entra, etc.)
- **Notifications** — Discord, Slack, ntfy, Gotify, Telegram, generic webhook, bash script, Bluesky

## I'm setting up Vitriol for the first time

Start with **[First-boot wizard & super admin](Operator-First-Boot.md)**, then work through the operator setup pages in order.

## I'm an admin managing users

See **[Managing users](Admin-Managing-Users.md)** and **[Creating & assigning custom roles](Admin-Custom-Roles.md)**.

## I'm a user just trying to convert a file

See **[Converting your first file](User-First-Conversion.md)**.

## Full index

See [README.md](README.md) for the complete page list.
