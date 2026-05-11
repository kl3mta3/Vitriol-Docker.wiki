<div align="center">

# Vitriol-User Wiki

</div>

<p align="center">
<em>Visita Interiora Terrae Rectificando Invenies Occultum Lapidem</em>
</p>

<p align="center">
  <img src="[https://github.com/kl3mta3/Vitriol-Docker/blob/main/resources/icons/logo-256.png](https://github.com/kl3mta3/Vitriol-Docker/blob/main/resources/icons/logo-256.png)" alt="Vitriol" width="160"/>
</p>

<p align="center">
<em>Visit the interior of the earth; by rectification you will find the hidden stone.</em>
</p>

---

<p align="center">
  <em>Self-hostable web port of <a href="https://github.com/kl3mta3/Vitriol">Vitriol</a> — file converter with Philosopher's Stone steganographic mode, plus user accounts, role-based access, and an HTTP API.</em>
</p>

![License](https://img.shields.io/badge/license-ELv2-orange?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?style=flat-square&logo=fastapi&logoColor=white)
![Repo size](https://img.shields.io/github/repo-size/kl3mta3/Vitriol-Docker?style=flat-square)
![Last commit](https://img.shields.io/github/last-commit/kl3mta3/Vitriol-Docker?style=flat-square)
![Stars](https://img.shields.io/github/stars/kl3mta3/Vitriol-Docker?style=flat-square)
![Image size](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fghcr-badge.egpl.dev%2Fkl3mta3%2Fvitriol-docker%2Fsize&label=image%20size&style=flat-square&color=2496ED)

---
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

Start with **[First-boot wizard & super admin](Operator-First-Boot)**, then work through the operator setup pages in order.

## I'm an admin managing users

See **[Managing users](Admin-Managing-Users)** and **[Creating & assigning custom roles](Admin-Custom-Roles)**.

## I'm a user just trying to convert a file

See **[Converting your first file](User-First-Conversion)**.

## Full index

See [README.md](README) for the complete page list.
